FROM --platform=$BUILDPLATFORM golang:1.27.5-alpine@sha256:8a75a689dd0c842764e6df05ff6d8a06fd2c2824f3668352f747bef28e6b39fa AS builder

ARG TARGETOS
ARG TARGETARCH
ARG TARGETVARIANT
# use a git tag or `git describe --tags` output, for example "v2.0.0"
ARG WATCHTOWER_VERSION=dev

RUN apk add --no-cache \
    ca-certificates \
    tzdata

WORKDIR /watchtower
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH GOARM=${TARGETVARIANT#v} \
    go build -o /out/watchtower \
    -ldflags "-s -w -X github.com/shouyupedia/watchtower/internal/meta.Version=$WATCHTOWER_VERSION" .

FROM scratch
LABEL "com.centurylinklabs.watchtower"="true"

COPY --from=builder \
    /etc/ssl/certs/ca-certificates.crt \
    /etc/ssl/certs/ca-certificates.crt
COPY --from=builder \
    /usr/share/zoneinfo \
    /usr/share/zoneinfo

EXPOSE 8080

COPY --from=builder /out/watchtower /

HEALTHCHECK CMD [ "/watchtower", "--health-check"]

ENTRYPOINT ["/watchtower"]
