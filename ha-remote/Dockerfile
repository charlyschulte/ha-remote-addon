# The builder runs on the build machine and cross-compiles for the target
# platform, so building the armv7/aarch64 images does not need QEMU for Go.
FROM --platform=$BUILDPLATFORM golang:1.22-alpine AS builder
ARG TARGETOS
ARG TARGETARCH
ARG TARGETVARIANT
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY *.go ./
RUN GOARM="${TARGETVARIANT#v}" CGO_ENABLED=0 GOOS="${TARGETOS:-linux}" GOARCH="${TARGETARCH}" \
    go build -trimpath -ldflags="-s -w" -o /bin/agent .

FROM alpine:3.20
COPY --from=builder /bin/agent /usr/local/bin/agent
COPY --chmod=755 run.sh /run.sh
ENTRYPOINT ["/run.sh"]
