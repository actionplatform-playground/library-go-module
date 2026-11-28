# library-go-module

## Install

```bash
go get github.com/actionplatform-playground/library-go-module
```

## Usage

```go
import "github.com/actionplatform-playground/library-go-module"

library_go_module.Hello("ana") // "hello, ana"
```

## Develop

```bash
go test ./...
go vet ./...
gofmt -l .
```

Lint config: `.code_quality/.golangci.yml` (`golangci-lint run -c .code_quality/.golangci.yml`).
