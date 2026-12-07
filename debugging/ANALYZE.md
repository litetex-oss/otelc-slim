```bash
docker run --rm -it -v %cd%:/work -w /work -p 8080:8080 alpine:3
apk add go --repository=https://dl-cdn.alpinelinux.org/alpine/edge/community
GOEXPERIMENT=jsonv2 go install github.com/Zxilly/go-size-analyzer/cmd/gsa@latest
export PATH=$PATH:$(go env GOPATH)/bin

gsa --web otelcol-slim
```