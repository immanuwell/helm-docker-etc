
FROM golang:1.23-bookworm AS builder

RUN useradd --system --uid 1000 builder
USER builder

WORKDIR /src

COPY --chown=builder:builder go.mod go.sum ./
RUN --mount=type=cache,target=/home/builder/.cache/go-build \
    --mount=type=cache,target=/go/pkg/mod \
    go mod download

COPY --chown=builder:builder . .

ENV CGO_ENABLED=0 GOOS=linux GOARCH=amd64
RUN --mount=type=cache,target=/home/builder/.cache/go-build \
    --mount=type=cache,target=/go/pkg/mod \
    go build \
      -trimpath \
      -ldflags="-s -w" \
      -o /out/app ./cmd/server

FROM debian:bookworm-slim AS runtime

RUN useradd --system --uid 10001 --create-home appuser \
    && apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY --from=builder /out/app /app/app

USER appuser

ENV PORT=8080 \
    GIN_MODE=release

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD curl -fsS "http://127.0.0.1:${PORT}/healthz" || exit 1

ENTRYPOINT ["/app/app"]

