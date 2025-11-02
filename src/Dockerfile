FROM golang:1.22

WORKDIR /app
COPY . .

RUN go mod tidy
RUN go build -o Excalibur .

EXPOSE 8080
CMD ["./Excalibur"]
