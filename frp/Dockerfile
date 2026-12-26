FROM --platform=$BUILDPLATFORM node:22-alpine AS source

WORKDIR /src
RUN apk add --no-cache curl
ARG VERSION
RUN curl -fsSL --retry 3 -o /tmp/frp.tar.gz \
        "https://github.com/fatedier/frp/archive/refs/tags/v${VERSION#v}.tar.gz" && \
    tar -xzf /tmp/frp.tar.gz --strip-components=1

# Build both embedded dashboards once. Older releases ship their own assets.
RUN if [ -f web/package-lock.json ]; then \
        cd web && npm ci --no-audit --no-fund && \
        npm run build --workspace frps && npm run build --workspace frpc && \
        rm -rf node_modules; \
    fi

FROM --platform=$BUILDPLATFORM golang:1.26-alpine AS builder

WORKDIR /src
RUN apk add --no-cache make git libcap
COPY --from=source /src/ ./
RUN go mod download

# Keep the original config paths and mounts working with TOML releases.
RUN mkdir /config && cp conf/frp* /config/ && \
    cd /config && \
    for app in frps frpc; do \
        if [ ! -f "$app.ini" ]; then ln -s "$app.toml" "$app.ini"; fi; \
    done

ARG TARGETOS
ARG TARGETARCH
ARG TARGETVARIANT
RUN if [ "$TARGETARCH" = arm ]; then export GOARM="${TARGETVARIANT#v}"; fi && \
    GOOS="$TARGETOS" GOARCH="$TARGETARCH" make build && \
    setcap cap_net_bind_service+ep bin/frps && \
    setcap cap_net_bind_service+ep bin/frpc

FROM alpine:3

COPY --from=builder /src/bin/frps /src/bin/frpc /usr/bin/
COPY --from=builder /config/ /etc/

CMD ["/usr/bin/frps", "-c", "/etc/frps.ini"]
