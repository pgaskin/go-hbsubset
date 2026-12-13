FROM golang:1.26-trixie AS base

ARG WASI_SDK_VERSION=35
ARG BINARYEN_VERSION=134.a

ARG WASI_SDK_CHECKSUM=sha256:92848e3c1e3ba924d88489232ab916af7e7ff143ae9dd5f0e437ee0ba4e88d72
ARG BINARYEN_CHECKSUM=sha256:1d36402f83ccef82f7d53ed5cc4a1f55b73b4e9e141e469397cdcdc33d46f6dd

ARG WASI_SDK_URL=https://github.com/WebAssembly/wasi-sdk/releases/download/wasi-sdk-${WASI_SDK_VERSION}/wasi-sdk-${WASI_SDK_VERSION}.0-x86_64-linux.tar.gz
ARG BINARYEN_URL=https://github.com/WebAssembly/binaryen/releases/download/version_${BINARYEN_VERSION}/binaryen-version_${BINARYEN_VERSION}-x86_64-linux.tar.gz

FROM base AS wasi-sdk
ADD --checksum=${WASI_SDK_CHECKSUM} ${WASI_SDK_URL} ./wasi-sdk.tar.gz
RUN mkdir /opt/wasi-sdk && tar -C /opt/wasi-sdk --strip-components=1 -xf wasi-sdk.tar.gz

FROM base AS binaryen
ADD --checksum=${BINARYEN_CHECKSUM} ${BINARYEN_URL} ./binaryen.tar.gz
RUN mkdir /opt/binaryen && tar -C /opt/binaryen --strip-components=1 -xf binaryen.tar.gz

FROM base AS wasm2go-version
COPY --link Makefile /
RUN grep -oE 'WASM2GO_VERSION\s*:=\s*[a-fv0-9.]+$' /Makefile | grep -oE '[a-fv0-9.]+$' > /wasm2go-version.txt

FROM base AS wasm2go
COPY --link --from=wasm2go-version /wasm2go-version.txt /
RUN GOBIN=/ go install -trimpath -v github.com/ncruces/wasm2go@$(cat /wasm2go-version.txt)

FROM base AS sdk
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y make
COPY --link --from=wasi-sdk /opt /opt
COPY --link --from=binaryen /opt /opt
COPY --link --from=wasm2go /wasm2go /usr/local/bin/
ENV PATH="/opt/wasi-sdk/bin:/opt/binaryen/bin:$PATH"

FROM base AS download
WORKDIR /build/src
COPY --link download.go /build/src/
RUN go run download.go

FROM sdk AS build
WORKDIR /build

COPY --link --from=download /build/src/harfbuzz/ /build/src/harfbuzz/
COPY --link Makefile exports.txt wrapper.cc constgen.go /build/src/
RUN mkdir -p /build/internal && make -j"$(nproc)" -Csrc all WASM2GO=wasm2go

FROM scratch
COPY --link --from=build /build/internal/ /internal/
