FROM golang:1.27.5

RUN go install github.com/sqlc-dev/sqlc/cmd/sqlc@v1.32.0

WORKDIR /src/

CMD ["sh", "-lc", "/go/bin/sqlc generate -f /src/sqlc/sqlc.yaml"]
