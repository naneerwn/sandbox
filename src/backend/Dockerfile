# --- СТАДИЯ 1: TEST (Тестирование) ---
FROM golang:1.22-alpine AS test
WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY . .

RUN CGO_ENABLED=0 go test ./...

FROM test AS builder

RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /app/server ./cmd/api/


FROM alpine:3.24

WORKDIR /app

RUN apk --no-cache add ca-certificates

COPY --from=builder /app/server .

EXPOSE 8081
CMD ["./server"]