### Usage

Browser doesn't support HTTP/2 which is used by gRPC so it needs Envoy proxy to convert HTTP/1 to HTTP/2 request to the backend.

### Command
- ```docker-compose up``` Run Envoy proxy

### Repository
- [grpc-stock-trading-vite-client](https://github.com/johnnyn2/grpc-stock-trading-vite-client) : Browser frontend
- [grpc-stock-trading-envoy](https://github.com/johnnyn2/grpc-stock-trading-envoy) : Envoy Proxy
- [grpc-stock-trading-server](https://github.com/johnnyn2/grpc-stock-trading-server) : gRPC backend server
- [grpc-stock-trading-client](https://github.com/johnnyn2/grpc-stock-trading-client) : gRPC service client
