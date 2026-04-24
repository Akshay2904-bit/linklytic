# -------- Builder --------
FROM golang:1.21.3 AS builder

WORKDIR /src

COPY go.mod go.sum ./
RUN go mod download

COPY . .

RUN CGO_ENABLED=0 GOOS=linux go build -o /url-shortener ./services/main/cmd/url-shortener

COPY build/wait-for-it.sh /wait-for-it.sh
RUN chmod +x /wait-for-it.sh


# -------- Runtime --------
FROM debian:bookworm-slim

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        netcat-openbsd \
        ca-certificates && \
    update-ca-certificates && \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /url-shortener /url-shortener
COPY --from=builder /wait-for-it.sh /wait-for-it.sh

COPY services/main/config/ /config/

RUN useradd -m appuser
USER appuser

ENTRYPOINT ["/wait-for-it.sh", "clickhouse", "9000", "--"]
CMD ["/url-shortener"]