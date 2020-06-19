⚠️ _This section is still under construction and may be partially incomplete or outdated. Please open an issue if you need help._ ⚠️

## Pathwar Platform (golang)

### Install

Requirements: `make`, `git`, `go>=1.13`

1. clone the repo and cd into it
2. `cd ./go/`
3. `make install`
4. this command builds and installs the `pathwar` binary in `$(GOPATH)/bin`; make sure to have `$(GOPATH)/bin` somewhere in your `$PATH`

note: if you plan to update protobuf files, you will also need `docker`.

### Run `pathwar server` (HTTP+gRPC API)

1. `cd ./go/`
2. `make local-api`
3. this command starts a `mysql` server within docker and a `pathwar engine server`

### Run `pathwar agent`

1. `cd ./go/`
2. `make local-agent`
3. this command starts a default `agent` that will connect to the local api and spawn all the challenge containers

### Flush local database
1. `cd ./go/`
2. `make mysql.flush`
3. this command down mysql database and flush it

### Run `pathwar compose`

You need to have `docker` and `docker-compose` installed. Also you need to have an account on dockerhub and have it logged via `docker login` command.

```console
moul@fwrz:~ $ pathwar compose -h
USAGE
  pathwar [global flags] compose [sso flags] <subcommand> [flags] [args...]

SUBCOMMANDS
  prepare
  up
  ps
  down
moul@fwrz:~ $ pathwar compose prepare -prefix=yourdockerhublogin/ ./pathwar/challenges/web/training-sqli/ > training-sqli-dev.yml
[...]
moul@fwrz:~ $ pathwar compose up ./training-sqli-dev.yml
[...]
moul@fwrz:~ $ pathwar compose ps
[...]
```

### Run `pathwar hypervisor`

*to be defined*

## Pathwar Frontend

*to be defined*

## Attach Delve debugger

### Install dlv

`go get github.com/go-delve/delve/cmd/dlv`

### Fix ptrace permission

`echo 0 > /proc/sys/kernel/yama/ptrace_scope`

### Compile and run api (same for agent) with debug symbols
`clear; make local-api GO_INSTALL_OPTS='-gcflags="all=-N -l" -v`

### Attach headless server to process

**API**

`dlv attach --headless=true --listen=:2345 --api-version=2 $(ps aux | grep pathwar | grep -v "grep" | grep -v "pathwar.net" | grep api | awk '{ print $2 }')`

**Agent**

`dlv attach --headless=true --listen=:2345 --api-version=2 $(ps aux | grep pathwar | grep -v "grep" | grep -v "pathwar.net" | grep agent | awk '{ print $2 }')`

### Configure vscode
```
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Launch remote",
      "type": "go",
      "request": "attach",
      "mode": "remote",
      "port": 2345,
      "host": "192.168.208.145"
    }
  ]
}
```
Replace the ip with the one of the host of the dlv and feel free to use a different port than 2345 (don't forget to set the same port in the dlv attach command)