# Copyright 2026 The kpt Authors
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#      http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

# Build from the repository root, because the module depends on ../api:
#   docker build -f wrapper-server/Dockerfile .
#
# Porch function pods use a copy-wrapper-server init container as UID/GID 65532 and
# run: install -m 0555 /wrapper-server /wrapper-server-tools/wrapper-server
# The binary below must be world-readable (0555), not 0500 owned by another UID.

ARG GO_VERSION=1.26
ARG ALPINE_VERSION=3
# Registry mirror for Docker Hub images, e.g. --build-arg DOCKERHUB_MIRROR=mirror.example.com
ARG DOCKERHUB_MIRROR=docker.io

FROM --platform=$BUILDPLATFORM ${DOCKERHUB_MIRROR}/golang:${GO_VERSION} AS build
ARG TARGETOS
ARG TARGETARCH
# Optional Go module proxy and checksum database settings
ARG GOPROXY
ARG GOSUMDB
# Version reported by the binary, e.g. v1.2.3
ARG VERSION=unknown
WORKDIR /src

COPY api api
COPY wrapper-server wrapper-server
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    cd wrapper-server && CGO_ENABLED=0 GOOS=${TARGETOS} GOARCH=${TARGETARCH} \
    go build -trimpath -ldflags "-s -w -X main.version=${VERSION}" -o /out/wrapper-server .

# The binary is statically linked, so it can also be copied into other images.
FROM ${DOCKERHUB_MIRROR}/alpine:${ALPINE_VERSION}
RUN addgroup -g 10001 nonroot && \
    adduser -D -G nonroot -u 10001 nonroot
COPY --from=build --chown=nonroot:nonroot --chmod=555 /out/wrapper-server /wrapper-server
USER nonroot:nonroot
ENTRYPOINT ["/wrapper-server"]
