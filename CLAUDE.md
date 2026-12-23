# CLAUDE.md

Personal media server (robust backend) + ultra-light Netflix-like web client.

The server handles transcoding, metadata and subtitles; the client is a thin Preact shell streaming HLS. SQLite for all persistence, FFmpeg for media processing. Each subsystem is its own directory under `server/src/`.

## Development

```bash
npm run dev            # tsx watch
npm run build          # tsc
npm run typecheck      # tsc --noEmit
npx vitest run <file>  # tests for what you changed (`npm run test` is the full suite)
```

## Patterns

- Config is loaded at startup via `loadConfig()` and passed to modules.
- Wrap all JSON parsing in try/catch.
- **Every ffmpeg/ffprobe spawn is time-bounded**: timeout + `isProcessAlive`-gated
  kill; `probe.ts` is the reference shape. The scan pipeline awaits these
  in-line, so one unbounded child strands a folder at `scan_status='scanning'`
  forever.
- **Never signal a child without `isProcessAlive()`** (`process-liveness.ts`, a
  dependency-free module so scanner/metadata/streaming can all use it without
  import cycles; re-exported from `streaming/transcoder.ts`).
  `ChildProcess.killed` only records that a signal was _sent_, so it is false for
  a reaped child too: killing on `!killed` targets a PID the kernel may have
  reassigned to an unrelated process. This applies in tests as well, where the
  version of this bug that reached CI lived.
- **`file_path` is the library's identity key** (thumbs, rescan lookup,
  empty-trash prune all key on it), so discovery must be deterministic:
  `discover.ts` walks real paths as canonical and follows symlinks only when
  they point outside the library root. A global visited-set here once made an
  alias race its real directory by readdir order; the loser's rows were
  pruned, cascading watch progress/likes/playlists. Cycle guards on a walk
  whose path is identity must be ancestor-chain, never global.
- **Thumbnails are keyed by sha256(file_path) prefix, never by row id**:
  `media_items.id` is a plain rowid and SQLite recycles it after DELETE, so an
  id-keyed disk cache re-attaches a deleted item's frame to new media.
- **Thumbnail HTTP caching is content-addressed, not revalidated**: clients
  send `?v=<updated_at>` and versioned responses are `immutable`, so a
  recycled/reclassified id arrives under a new URL. Per-fetch revalidation was
  tried (r1) and crawls, because it scales per tile per page load. The bare
  (unversioned) URL keeps no-cache as the fallback. Every ThumbImg call site
  must pass `version`.
- **`group_title`/`group_sort_title`/`group_position`** carry folder grouping
  for non-episode rows; `group_sort_title` must stay in lockstep with the
  `sort_title` normalization (`normalizeSortTitle`) or the browse COALESCE
  interleave breaks.
- **Destructive branches get their own, more lenient gate**: the short-sample
  filter is strict on INSERT (only grouped/episode files are exempt) but
  lenient on the rescan DELETE branch (any numbered file is spared). A
  shared predicate tightened for insert quality once turned the delete branch
  into automatic data loss.
- **View-triggered rescan** (`/library/categories/:slug/refresh`): per-folder
  cooldown is in-process on purpose (error folders must honor it too); a
  category's folders scan sequentially; the client poll is time-boxed, not
  attempt-capped, and its settle refetch always runs when polling ends.
- **Startup failures must be fatal**: `index.ts` flips `listening` after
  `app.listen`, and the uncaught-exception guards exit 1 while it is false.
  Without that a boot failure logs and then exits 0, which every supervisor
  reads as a clean stop.
- The library health report (`ai/health.ts`, batched `fs.access`) and direct
  play (`streaming/direct.ts`, `stat()`) check files asynchronously so they do
  not block the event loop; keep them that way.
- Federation `last_seen` writes are debounced to 1/min to avoid write
  amplification.
- The recommender batches genre lookups and pre-filters in SQL; no full table
  scans.
- Subtitle inserts and library folder deletes run in transactions.
