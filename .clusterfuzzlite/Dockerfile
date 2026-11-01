# Copyright 2026 Alexander Paul Wansiedler
# SPDX-License-Identifier: Apache-2.0

# ClusterFuzzLite builds the fuzz targets inside the OSS-Fuzz base image, which
# ships clang with libFuzzer and the sanitizer runtimes. That image builds as
# root by design - the tooling writes to $SRC and $OUT - and it compiles and
# exits rather than running as a service. NOSONAR
# Pinned by digest, for the same reason as the CI image: v1 is a moving tag.
FROM gcr.io/oss-fuzz-base/base-builder:v1@sha256:1f9cf74bc3d7029b528494542f9d9851b256dceed38d3f420989434dc5ae0760

# Only what the targets need. A recursive copy of the whole workspace would pull
# in .git and anything else lying around the checkout.
COPY src/nav_utils/include $SRC/perfect_ros2_atomic_package/src/nav_utils/include
COPY src/nav_utils/src $SRC/perfect_ros2_atomic_package/src/nav_utils/src
COPY src/nav_utils/fuzz $SRC/perfect_ros2_atomic_package/src/nav_utils/fuzz
COPY .clusterfuzzlite/build.sh $SRC/build.sh

WORKDIR $SRC/perfect_ros2_atomic_package
