# Spark node image

`spark.json` is the chainspec Spark validators run. The `Dockerfile` adds it to
Fuse's Nethermind image as `chainspec/fuse-spark.json` and points the `spark`,
`spark_validator` and `spark_archive` configs at it.

It can't simply replace `chainspec/spark.json`: Nethermind loads that name from a
copy built into its binary and ignores a file on disk with the same name.

## What this chainspec adds to the one in `fusenet/node:nethermind-v1.36.2`

- 2-second blocks from 25 Nov 2026 11:00 UTC (timestamp `1795604400`):
  `"stepDuration": {"0": "5", "1795604400": "2"}`.
- Nine EIPs at the same moment (`0x6b06bfb0`): 7702, 2537, 7623, 7951, 7939,
  7825, 7823, 7883 and 7934.
- The current Spark bootnodes (`40.160.4.239`, `40.160.4.143`).
- A single validator, `0x379e81df…`, for blocks 6,910,123–6,925,000 in place of
  the contract set from block 6,910,121. All 14,878 blocks in that range were sealed
  by `0x379e81df…`, so this matches the chain's history.

## Tags

Tags are `nethermind-v<nethermind version>-v<fuse version>`, e.g.
`nethermind-v1.36.2-v6.0.4`. The validator app reports the last `x.y.z` in the tag
on chain (`6.0.4` → `6000004`), so the Fuse version must go up with every new image,
even when only the chainspec changes.

## Build and push

```bash
cd nethermind/spark
docker buildx build --platform linux/amd64 -t fusenet/node:nethermind-v1.36.2-v6.0.4 --push .
```

Then update `SPARK_DOCKER_IMAGE_NM_CLIENT` in `Version` and `nethermind/quickstart.sh`.
Nodes run with Docker Compose take the tag from `NETHERMIND_DOCKER_IMAGE_TAG` in their `.env`.

Nodes that set `NETHERMIND_INITCONFIG_CHAINSPECPATH` (the Spark validators mount
their own `chainspec/chainspec.json` this way) keep loading that file, because the
environment variable overrides the config. Remove the variable and the mount to use
the chainspec in the image.
