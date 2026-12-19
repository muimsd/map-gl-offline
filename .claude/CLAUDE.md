# CLAUDE.md

This file provides guidance for Claude (AI assistant) when working with this codebase.

## Project Overview

**map-gl-offline** is a TypeScript library for offline map storage with MapLibre GL JS / Mapbox GL JS. It enables comprehensive offline storage of vector/raster tiles, sprites, styles, fonts (glyphs), and entire map regions.

## Tech Stack

- **Language**: TypeScript
- **Build**: Rollup, Vite
- **Testing**: Jest with fake-indexeddb
- **Linting**: ESLint + Prettier
- **Storage**: IndexedDB via `idb` library
- **UI**: Tailwind CSS (build-time only)

## Project Structure

```
src/
├── index.ts              # Main entry point, public API exports
├── managers/             # High-level managers (OfflineMapManager)
├── services/             # Core business logic services
│   ├── tileService.ts    # Tile downloading and storage
│   ├── styleService.ts   # Style management
│   ├── regionService.ts  # Region CRUD operations
│   ├── cleanupService.ts # Storage cleanup and analytics
│   └── ...
├── storage/
│   └── indexedDbManager.ts  # IndexedDB initialization and migrations
├── types/                # TypeScript type definitions
├── ui/                   # UI components and controls
│   ├── offlineManagerControl.ts  # MapLibre/Mapbox control
│   ├── components/       # Reusable UI components
│   ├── managers/         # UI state managers
│   └── translations/     # i18n (en, ar)
└── utils/                # Utility functions and constants
```

## Key Architectural Decisions

### Region Storage
Regions are stored inside `styles.regions[]` array, NOT in a separate `regions` table. The `regions` IndexedDB store is deprecated and only kept for migration purposes.

```typescript
// Correct: regions inside styles
const style = await db.get('styles', styleId);
const regions = style.regions; // Array of regions

// Wrong: don't use the regions store directly
// await db.get('regions', regionId); // Deprecated
```

### Offline style patching
`patchStyleForOffline` runs on the *stored* style every time `addRegion` is called, so it must stay idempotent:
- It stashes each source's upstream `tiles` / `maxzoom` once under `__originalTiles` / `__originalMaxzoom` (`null` = none) and always patches from those. `tileService.extractTileSources` plans downloads from the stashed values; never plan from a patched style's `idb://` tiles or capped `maxzoom`.
- All `idb://` URLs are keyed by **styleId** (tiles, glyphs, sprites and models are stored per style). Region-keyed URLs break once that region is deleted. The fetch handlers resolve a style key with one keyed read before falling back to the legacy region-id scan.
- `maxzoom` is capped at the deepest region on the style (`addRegion`), and `deleteRegion` re-patches for the regions that remain.

### Flattened imports and sprites
`resolveImports` flattens a style's `imports`. With a single sprite in total it stays a plain string. With several, it becomes a MapLibre array sprite: each string-sprite import gets its import id as the sprite id, and that import's layers' image references (`icon-image`, `*-pattern`) are prefixed `importId:` (`combineSprites` / `prefixImageValue` in `importResolver.ts`), because array-sprite images outside `default` only resolve as `{id}:{name}`. Mapbox GL only accepts a string `sprite`, so a merged array sprite renders with MapLibre only.

### Database Version
Current DB version is **4**. Migrations are handled in `src/storage/indexedDbManager.ts`. When on-disk version > supported version, `dbPromise` throws `OfflineMapDBVersionError` (not raw `DOMException`); consumers can call `resetOfflineMapDB()` to recover.

v4 adds the `models` store for 3D model assets (Mapbox Standard trees / wind turbines). Stored entries are keyed `{styleId}::model::{modelName}` with ArrayBuffer data, served back via `idb://{styleId}/model/{name}` URLs in the fetch handler.

### Tile Keys
Tiles are keyed as: `{styleId}:{sourceId}:{z}:{x}:{y}.{extension}`

Use `createTileKey()` from `src/utils/tileKey.ts` for consistent key generation.

### Region Download Pipeline
`OfflineMapManager.downloadRegion(region, options?)` is the primary programmatic entry point. It runs the full pipeline (style → sprites → glyphs → models → tiles → metadata) with per-phase `onProgress`. `loadRegion` is an alias.

`addRegion` only stores region metadata and patches the style's URLs to `idb://`. It does **not** fetch tiles, sprites, or glyphs. Most callers want `downloadRegion`.

Per-source zoom levels come from `sourceZoomRange()` (`src/utils/tileRange.ts`) — both the extra-coordinate step and the per-source filter in `tileService.downloadTiles` must use it. A source whose `maxzoom` is below `region.minZoom` still needs its `maxzoom` tiles (the renderer overzooms them); never default a source's `minzoom` to `region.minZoom` in a filter, which empties that range.

Whether a stored tile belongs to a region is decided in one place: `tileBelongsToRegion()` (`src/utils/tileRange.ts`), i.e. inside the region's bounds at a zoom `sourceZoomRange` gives the tile's source. `getRegionSize`, `deleteRegion`'s tile pruning and MBTiles export all use it; don't reintroduce ad-hoc bbox or zoom checks. `getTileRangeAtZoom` clamps to the tile grid (tilebelt wraps longitude 180 to x = 0).

Tile downloads probe each source with 3 representative tiles (start/middle/end) before committing the full plan; sources with majority-404 (sparse-for-this-region) are skipped. Disable via `tileOptions: { probeSourcesBeforeDownload: false }`.

### Config-driven styles (Mapbox Standard)
The live `mapbox/standard` style is flat (no `imports`) and switches features with `["config", key]` visibility backed by `schema` defaults. `findInactiveSources` (`src/utils/styleConfig.ts`) reports sources only hidden layers or unused iconsets need, and `downloadTiles` skips them (`skipInactiveSources`). Styles without `schema`/`imports` are never filtered. `DownloadRegionOptions.styleConfig` writes values into the stored style's `schema` defaults, so one edit drives both the download plan and what renders. A known-sparse source a feature needs is kept and not probed.

`npm run check:mapbox-standard` compares the live style and installed renderer with a baseline and flags what's new. Run it when Mapbox changes the style or `mapbox-gl` is bumped.

### Mapbox tile endpoints and runtime assets
- Keep `/raster/v1/` tile URLs and add an `sku` (`rewriteMapboxCdnTileUrl`). Never rewrite them to `/v4/`: the DEM there is a 256px palette PNG with wrong elevations, not the 514px RGB tile `tileSize: 514` expects.
- Plan tiles from the TileJSON variant the renderer uses (`selectTileJsonVariant`). The base and meshopt tilesets hold different data: the base `3dbuildings` tile over central Dubai is empty, so the base alone loses its 3D buildings.
- Mapbox GL fetches decoders from api.mapbox.com while rendering (Draco, meshopt, RTL text, procedural buildings). `MAPBOX_RUNTIME_ASSETS` (`src/sw/shared.ts`) lists them; `cacheMapboxRuntimeAssets` stores them in the Cache API and the SW serves them. Paths are versioned, so a `mapbox-gl` bump can need new entries.

### Glyph serving
Current Mapbox GL fetches each font of a stack separately and merges client-side (`fontstackCompositing: 'client'`); older versions request the comma-joined stack. So download **each font individually**, including `text-font` fallbacks like `Arial Unicode MS`. Handlers skip empty ranges (`isEmptyGlyphRange`) and answer a missing range with an **empty 200, never a 404**: one failed range makes the renderer drop all labels in that tile.

When testing offline rendering, don't rely on Chrome's offline emulation (it missed worker fetches here). Relaunch with `--host-resolver-rules="MAP * ~NOTFOUND, EXCLUDE localhost"`, and let 3D models settle before judging a screenshot.

### Stored style state that must survive re-patching
- `StyleEntry.originalModels` keeps each model's upstream URL (`stashOriginalModels`, once). After every `patchStyleForOffline` on a stored entry, call `restoreUnstoredModels` so models that aren't in the `models` store keep their real URLs, and the models phase plans from the stash.
- `StyleEntry.styleConfig` records values callers set through `styleConfig`. `carryOverRegions` re-applies them, along with regions' `extraSources` (`injectExtraSources`), when a style is downloaded again.
- `downloadRegion` cleans up on any failure from the tile phase on, including a `signal` abort (`cleanUpFailedDownload`): it restores the config, prunes tiles no region uses, and removes a style it created or one deleted mid-download.

### Missing tiles
Moving outside a saved region is normal, so a missing tile must stay quiet. The `addProtocol` handler's error carries `status: 404`, because MapLibre only skips its console error for that status. Only the start of a download error decides whether it's a 404: the rest includes the URL, whose coordinates or token can contain `404`.

### `OfflineRegionOptions.expiry`
`expiry` is an **absolute timestamp** (ms since epoch), matching the type doc. `addRegion` stores it verbatim. If omitted, it defaults to `Date.now() + 30 days`. Do not add `Date.now()` to caller-supplied values — that was a pre-0.6.0 bug that corrupted real timestamps.

### Region cleanup semantics
`cleanupExpiredRegions()` is intentionally **age-based**: it deletes regions last updated more than 30 days ago (`performCleanup({ maxAge: 30 })`) and does not read `region.expiry`. This is the documented, maintainer-confirmed behaviour — don't "fix" it to use `expiry`. `forceCleanupExpiredRegions()` is the expiry-based variant.

### Region dedup
`addRegion` upserts by `region.id` (not bounds). Two regions sharing bounds with distinct ids both persist; repeated id → replaced in place (`created` preserved, `updated` refreshed).

Region ids are only unique **within a style**, so always pass `styleId` to `deleteRegion(regionId, styleId)` when you know it (every internal caller does). Style keys come from the style's `id`/`name`, which unrelated styles can share: `resolveStyleKey` in `styleService.ts` never reuses a key held by a style from a different URL, and `carryOverRegions` keeps a style's regions when it's downloaded again. Don't write a style entry without going through both.

### Resource-Key Boundaries
Font/glyph/sprite keys are `styleId:…` (single colon). For deletion/cleanup, use `resourceKeyBelongsToStyle(key, styleId)` from `src/services/regionService.ts`, not ad-hoc `startsWith`, to avoid collisions with sibling styles like `abc_def`.

### Import Aliases
All source files use the `@/` path alias (mapped to `src/*` in tsconfig.json). Use `@/` imports instead of relative paths (`../`):

```typescript
// Correct
import { loadStyles } from '@/services/styleService';

// Wrong
import { loadStyles } from '../services/styleService';
```

The published types are one bundled `dist/index.d.ts` from `rollup-plugin-dts`, given `tsconfig.build.json` so it resolves the `@/` aliases. It must import only packages, never a relative or `@/` path: an extensionless relative specifier in this `"type": "module"` package breaks `moduleResolution: node16/nodenext`, where exports go missing and `OfflineMapManager` becomes `any` (issue #88). Every package it imports must be a `dependency`, so don't let public types reference an optional peer (no `implements IControl` from `maplibre-gl`) or a dev-only `@types` package. `npm run check:types`, run by `npm run build`, enforces all of this and compiles a consumer under nodenext, node16 and bundler. Don't reintroduce a per-file `tsc --emitDeclarationOnly` step that writes over the bundle.

### OfflineMapManager class shape
The class uses class/interface declaration merging — every method from the `*Management` module interfaces is attached at runtime via `Object.assign(this, this.modules)` in the constructor. Adding a new method to a `*Management` interface makes it automatically available on `OfflineMapManager` with no edits to `src/managers/offlineMapManager/index.ts`.

### Import/Export is MBTiles-only
`OfflineMapManager.exportRegionAsMBTiles(regionId, options?)` / `importRegion({ file, format: 'mbtiles', ... })` are the public surface. No JSON or PMTiles paths — they were removed in 0.8.0 once we confirmed JSON produced non-standard files and the PMTiles impl was fake. Invariants for the MBTiles writer in `src/services/importExportService.ts`:

- Vector tiles (`pbf`/`mvt`) are gzipped on export via `CompressionStream('gzip')` — idempotent on already-gzipped bytes. On import they're gunzipped so the offline fetch handler keeps serving raw PBF. Raster tiles pass through untouched.
- `tile_row` is flipped to TMS on export and back to XYZ on import via `flipY(y, z) = (2^z - 1) - y`.
- For vector exports, the `json` metadata row is required by QGIS / tippecanoe / maplibre-native. `buildVectorJsonMetadata` derives `vector_layers` from the offline style's sources (populated by `styleService`'s TileJSON expansion) and filters by the source ids that actually contributed tiles.
- `type` metadata is `baselayer` for vector, `overlay` for raster.
- Export is scoped: when a style holds several regions, `exportTiles` keeps only tiles inside the region's bounds/zooms (`isTileInRegion` in `src/utils/tileRange.ts`, the same range math the download pipeline uses). A sole region exports all its style's tiles — imported regions' bounds come from MBTiles metadata and can be tighter than the tiles.
- One source per file: MBTiles has one tile per z/x/y, so `selectSingleSource` keeps `options.sourceId` or the source with the most tiles. Never write multiple sources into one `tiles` table — they overwrite each other.
- `parseMBTiles` validates the SQLite magic header (`"SQLite format 3"`) and the presence of `metadata` / `tiles` tables up front, so a non-MBTiles file renamed to `.mbtiles` gets a clear error instead of a cryptic one from sql.js.

`sql.js` is dynamically imported so it only ships with bundles that call MBTiles code. Default wasm source is jsDelivr; override with `configureSqlJs({ wasmUrl })` or `configureSqlJs({ wasmBinary })`. Tests use `wasmBinary` from `node_modules/sql.js/dist/sql-wasm.wasm` and polyfill `CompressionStream` / `DecompressionStream` from `node:stream/web` in `tests/setup.ts`.

## Common Commands

```bash
npm test              # Run all tests
npm run lint          # Run ESLint
npm run typecheck     # Run TypeScript compiler check
npm run build         # Build the library
npm run dev           # Start Vite dev server
```

## Testing

- Tests use `fake-indexeddb` for IndexedDB simulation
- Test files are in `tests/` directory, mirroring `src/` structure
- Always clear relevant stores in `beforeEach`:
  ```typescript
  beforeEach(async () => {
    const db = await dbPromise;
    await db.clear('styles');
    await db.clear('tiles');
    // Don't clear 'regions' - it's deprecated
  });
  ```

## Code Style

- Use Prettier for formatting (auto-runs on commit)
- Avoid non-null assertions (`!`) - use proper null checks
- Prefer `const` over `let`
- Use async/await over `.then()` chains (except in IndexedDB upgrade transactions)
- Use `@/` path alias for all imports (not relative `../` paths)
- No emojis in code unless explicitly requested

## Important Files

| File | Purpose |
|------|---------|
| `src/index.ts` | Public API exports |
| `src/storage/indexedDbManager.ts` | DB initialization & migrations |
| `src/utils/constants.ts` | All magic numbers and config |
| `src/types/database.ts` | IndexedDB schema types |
| `src/services/cleanupService.ts` | Storage size calculations |
| `src/utils/tileKey.ts` | Tile key generation (`createTileKey`, `parseTileKey`) |
| `src/utils/formatting.ts` | XSS prevention (`escapeHtml`) |

### UI theme
`src/styles/style.css` themes the shipped UI by remapping Tailwind's scales in `@theme` (`blue-*` is the magenta accent, `gray-*` the spruce neutrals), so components keep their ordinary utility classes. Keep surfaces flat: no gradients or glass. Inside map control groups, a flat background needs `!bg-*`, because the renderers' `ctrl-group button` rule sets it transparent. The shipped CSS must never fetch a font: Barlow only loads in the demo (`@fontsource/barlow`), and the theme falls back to system fonts. The demo's own page styles live in `src/styles/demo.css`.

### One renderer per page
MapLibre GL 6 stamps a non-configurable `_classRegistryKey` onto the built-in `Set` and `Error`. Mapbox GL 3.34 reads that property when serializing worker messages, throws on `.omit`, and its map stays blank. So `src/main.ts` must not statically import either renderer: each tab imports its own on demand, and switching tabs reloads the page.

## Commit Conventions

- Use conventional commits: `feat:`, `fix:`, `chore:`, `refactor:`, `docs:`
- Do NOT include Claude Code watermark in commits
- Keep commits focused and atomic

## Documentation

Guides live in `docs/docs/guides/`. `npm run check:docs` compiles every `ts` example in the docs and README against `src/`, using the names it declares in `AMBIENT`. It can't check behaviour, so try recipes in a browser, and look at the rendered page: admonitions need the `:::note[Title]` form, or they print as raw text while the site still builds.

## Upgrading dependencies

- Confirm the test count, not just the exit code. Jest once printed a Watchman crash and exited 0 without running a test, so `test:ci` passes `--no-watchman`.
- Unit tests don't cover the demo's runtime, so `npm run check:demo` (also a CI job) builds the demo and checks both tabs draw, judging rendered pixels because a blank Mapbox map logged nothing. It covers Streets and Standard at the default view, so also look at any other behaviour a bump could affect.
- A CI job builds each app in `examples/` against the `map-gl-offline` published on npm. Bump that dependency there only after the version is published, never in the release PR, or `npm ci` fails.
- `DEFAULT_WASM_URL` in `sqlJsLoader.ts` pins a `sql.js` version; keep it equal to the installed one.
- `overrides` in `package.json` and `docs/package.json` force patched majors of transitive packages whose parents pin vulnerable versions. Drop an entry once the parent's own range allows a patched version. Test docs overrides on Node 20 (Netlify's version), with `DOCUSAURUS_SSG_WORKER_THREAD_COUNT=3` so the build really uses `tinypool`.
- TypeScript 7 is blocked until `ts-jest` and `typescript-eslint` support it.

## Things to Avoid

1. Writing to the deprecated `regions` store
2. Using `async/await` inside IndexedDB `upgrade` callbacks (use IDBRequest callbacks) — and hand those helpers the raw transaction via `unwrap(transaction)` from `idb`. On idb's wrapper, `get()`/`getAll()` return Promises, so `request.onsuccess` never fires and the migration silently does nothing.
3. Adding `db.clear('regions')` in new tests
4. Hardcoding DB version numbers (use `DB_VERSION` constant)
5. Treating `region.expiry` as a duration — it's an absolute timestamp (ms since epoch)
6. Using `addRegion` to download tiles — it's metadata-only; use `downloadRegion`
7. `startsWith(styleId + '_')` for resource cleanup — use `resourceKeyBelongsToStyle()`
8. Using the old `getXxxStatistics` names on `ResourceService` — they were renamed to `getXxxStats` in 0.6.0
9. Referencing `exportRegionAsJSON` or `exportRegionAsPMTiles` — both were removed in 0.8.0. MBTiles is the only supported format; use `exportRegionAsMBTiles` / `importRegion({ format: 'mbtiles' })`.
10. Skipping the gzip step for vector tiles in MBTiles output — QGIS/tippecanoe will reject the file. `gzipBytes` in `importExportService.ts` is idempotent, so it's safe to always call.
11. Exporting vector tiles without populating `metadata.json` — QGIS can't resolve `vector_layers` without it. `buildVectorJsonMetadata` derives the value from the offline style.
12. Hand-writing raw `"start-end"` glyph ranges — `GLYPH_CONFIG.COMPREHENSIVE_RANGES` is generated from `GLYPH_COVERAGE_SPANS` in `constants.ts`. Glyph servers only accept 256-aligned blocks (`k*256`–`k*256+255`); strict ones (MapTiler) reject anything else with HTTP 400. To extend coverage, add a Unicode span — never an output range.
13. Closing GitHub issues without explicit instruction — never run `gh issue close`, and never use auto-closing keywords (`Fixes #NN`, `Closes #NN`, `Resolves #NN`) in commit messages or PR descriptions, since those auto-close the issue on merge. The maintainer closes issues themselves. Leave fixed issues open and say they're ready to close; reference issues with non-closing forms (`Refs #NN`, `Re #NN`, or plain `#NN`). Only close when explicitly told to.
14. Typing `OfflineManagerControl`'s public/`IControl` surface with a renderer-specific `Map` — the control supports both MapLibre and Mapbox GL. `onAdd` takes the structural `ControlMap` so the class stays assignable to *both* libraries' `IControl` (callers need no cast). Keep public control signatures renderer-agnostic; `src/main.ts` adds the control to a Mapbox map cast-free as the compile-time guard.
15. Typing a public-surface `accessToken` as just `string` — match upstream Mapbox GL's `accessToken: string | null` so callers can pass `mapboxgl.accessToken` directly without a cast. All public types (`OfflineRegionOptions`, `DownloadRegionOptions`, `StyleDownloadOptions`, `OfflineManagerControlOptions`, manager methods, and any internal pass-through types they hit) widen to `string | null`. Treat `null` as omitted — every consumer already uses `||`/`??` to coerce, so no runtime change is needed when widening a new surface.
16. Passing `mapLib: mapboxgl` to `OfflineManagerControl` in Mapbox GL JS v3 examples — Mapbox GL v3 has **no** `addProtocol`/`removeProtocol`, so it doesn't satisfy the `MapLibProtocol` shape and TypeScript will reject it. Omit `mapLib` entirely for Mapbox; the library falls back to the Service Worker path (registered automatically when no mapLib is provided) for offline tile serving. Only pass `mapLib` for MapLibre GL (`mapLib: maplibregl`), where `addProtocol` exists and lets the `idb://` scheme work inside web workers too.
17. Trying to "fix" or suppress 404s from `mapbox.indoor-v3`, `mapbox.mapbox-landmark-pois-v1`, or `mapbox.procedural-buildings-v1` at the fetch / logging layer — you can't. Browsers log all non-2xx network responses at the protocol layer before JS sees the response; no fetch wrapping suppresses that. Instead, drop these three sources from the download plan *before* any request is issued, unless a switched-on config feature needs them (see "Config-driven styles"). The allowlist lives in `MAPBOX_STANDARD_SPARSE_TILESETS` (`src/utils/constants.ts`) and the matcher in `urlReferencesKnownSparseTileset` (`src/services/tileService.ts`) handles all three URL forms (`mapbox://<id>`, resolved `/v4/<id>.json`, resolved `/v4/<id>/{z}/{x}/{y}`). To add a newly-discovered sparse tileset, extend the constant — don't try to detect sparseness dynamically. Copy tileset ids verbatim from the live style (`GET /styles/v1/mapbox/standard`): the landmark-POI one is `mapbox.mapbox-landmark-pois-v1` with a doubled `mapbox` segment, and since the matcher is delimiter-anchored, an approximate id silently never matches. `tests/services/tileService.test.ts` pins all three.
18. Adding a runtime dependency to the UMD `external` list — `dist/index.umd.js` is what the docs point CDN users at, and a CDN page has no module resolver. `idb`, `@mapbox/tilebelt`, `i18next` and the `@turf/*` packages publish no UMD global, so externalizing one produces a bundle that loads and then fails at the first call into it. `rollup.config.js` builds UMD from its own config whose `umdExternal` allows only `mapbox-gl` / `maplibre-gl` / `sql.js`; `scripts/check-umd.mjs` (wired into `build:lib`) fails the build otherwise. `sql.js` stays external because it's ~1.5 MB and lazily imported — `getSqlJs()` falls back to the `initSqlJs` global for CDN pages.
19. Putting a test under `tests/dist/`, or any file in a folder named `demo/` — the root `.gitignore` has bare `dist/` and `demo/` rules, so anything there is silently untracked. Demo source lives in `src/sheet/`. Built-artifact tests live in `tests/bundle/` and must skip themselves when `dist/` is absent (`existsSync` + `describe.skip`), since `npm run validate` runs the suite before `npm run build`.
