# -------- Builder --------
FROM golang:1.21.3 AS builder

WORKDIR /src

# Better caching (important)
COPY go.mod go.sum ./
RUN go mod download

COPY . .

# Static binary
RUN CGO_ENABLED=0 GOOS=linux go build -v -o alias-gen services/alias-gen/cmd/alias-gen/main.go

# Copy script
COPY build/wait-for-it.sh /wait-for-it.sh
RUN chmod +x /wait-for-it.sh


# -------- Runtime --------
FROM debian:bookworm-slim

# Install only what you need
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        netcat-openbsd \
        ca-certificates && \
    update-ca-certificates && \
    rm -rf /var/lib/apt/lists/*

# Copy binary + script
COPY --from=builder /src/alias-gen /alias-gen
COPY --from=builder /wait-for-it.sh /wait-for-it.sh

# Copy config
COPY services/alias-gen/config/ /config/

# Run as non-root (important)
RUN useradd -m appuser
USER appuser

ENTRYPOINT ["/wait-for-it.sh", "postgres", "5432", "PostgreSQL", "--"]
CMD ["/alias-gen"]