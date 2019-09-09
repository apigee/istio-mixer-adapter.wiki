### Building a local docker image of adapter

    cd /grpc-server
    CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -a -installsuffix cgo -o apigee-adapter .
    docker build -t apigee-adapter -f Dockerfile .

Use image: apigee-adapter:latest

