# Spark node image: Fuse's Nethermind build with Spark's current chainspec.
#
# Build and push from this folder (see README.md):
#   docker buildx build --platform linux/amd64 \
#     -t fusenet/node:nethermind-v1.36.2-v6.0.4 --push .
#
# The base is pinned to the image Spark nodes ran before this change, so the
# chainspec is the only difference.
ARG BASE_IMAGE=fusenet/node:nethermind-v1.36.2@sha256:89d2d5f6cb80a01d46b8153b306166ce1d30d4eee14ab174ea292721786e4a28
FROM ${BASE_IMAGE}

# Nethermind loads chainspec/spark.json from a copy built into its binary and
# ignores a file of that name on disk. So the chainspec gets a name Nethermind
# has no built-in copy of, and the spark, spark_validator and spark_archive
# configs are pointed at it. The build fails if any of them isn't.
COPY spark.json /nethermind/chainspec/fuse-spark.json
RUN cd /nethermind/configs \
    && sed -i 's#"chainspec/spark.json"#"chainspec/fuse-spark.json"#' spark.json spark_validator.json spark_archive.json \
    && test "$(grep -l '"chainspec/fuse-spark.json"' spark.json spark_validator.json spark_archive.json | wc -l)" -eq 3
