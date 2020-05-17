```
zaraki@ubuntu:~/development/pathwar/go$ make install
mkdir -p out
GOOS=linux GOARCH=amd64 go build -mod=readonly -o out/pwinit-linux-amd64 ./cmd/pwinit
build pathwar.land/v2/go/cmd/pwinit: cannot load home/zaraki/development/pathwar/go/pkg/pwinit/packrd: import lookup disabled by -mod=readonly
Makefile:25: recipe for target 'out/pwinit-linux-amd64' failed
make: *** [out/pwinit-linux-amd64] Error 1
```

Try to clean go generated files by running command
`git clean -fxd`