FROM golang:1.16

WORKDIR /usr/src/app

EXPOSE 8080

COPY go.mod go.sum ./
RUN go mod download

COPY . .

RUN go build

CMD ["./server"]
