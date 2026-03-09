# R2 Wrangler Leak Repro

This project gives you a minimal Cloudflare Worker backed by an R2 bucket plus a Bun load generator that hammers it with a configurable mix of `GET` and `PUT` requests.

## Files

- `src/index.js` exposes `PUT /objects/:key` and `GET /objects/:key`.
- `load.config.json` controls how many operations run, how many key groups exist, and how large each keyspace is.
- `scripts/r2-load.ts` seeds the bucket, runs the load, and prints latency buckets over time.

## Install

```bash
pnpm install
```

## Run locally

Start the Worker in one terminal:

```bash
pnpm dev
```

Run the Bun load script in another terminal:

```bash
pnpm load
```

Or override a few knobs without editing the config file:

```bash
bun run scripts/r2-load.ts run --config load.config.json --get 100000 --put 50000 --concurrency 128 --report-every 1000
```

The load runner prints rolling window stats every `reportEveryMs` milliseconds, including:

- completed operations
- per-operation throughput
- average latency
- p50 and p95 latency
- latency histogram buckets for the current window

## Tune the repro

Edit `load.config.json`:

- `operations.get` / `operations.put`: exact number of requests to send
- `concurrency`: in-flight request count
- `keyGroups`: distinct key families with a `count` and weighted traffic share
- `putPayloadBytes`: payload size for each write
- `putBodyMode`: `bytes` for known-length bodies or `stream` to omit `Content-Length`
- `putChunkBytes`: chunk size used when `putBodyMode` is `stream`
- `latencyBucketsMs`: latency histogram boundaries used in the live output

Example key groups:

- `hot`: tiny keyspace that gets hit repeatedly
- `warm`: medium keyspace
- `cold`: large keyspace that spreads requests across many keys

## Seed only

```bash
pnpm load:seed
```

## Using a real R2 bucket instead of local state

Local `wrangler dev` uses local R2 state by default, which is useful for reproducing Wrangler-local issues. If you also want to point local dev at a real bucket:

1. Create the bucket:

   ```bash
   pnpm wrangler r2 bucket create r2-wrangler-leak-bucket
   ```

2. Uncomment `remote = true` in `wrangler.toml`
3. Run `pnpm dev` again

If your goal is proving a local Wrangler memory leak or CPU bottleneck, keep the default local mode first.
# wrangler-r2-latency
