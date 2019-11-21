## Pathwar Platform (golang)

### Install

Requirements:

* `make`
* `git`
* `go>=1.13`

Run:

1. clone the repo and cd into it
2. `cd ./go/`
3. `make install`
4. this command builds and installs the `pathwar` binary in `$(GOPATH)/bin`; make sure to have `$(GOPATH)/bin` somewhere in your `$PATH`

### Run `pathwar server` (HTTP+gRPC API)

1. `cd ./go/`
2. `make run`
3. this command starts a `mysql` server within docker and a `pathwar engine server`

## Run `pathwar compose`

You need to have `docker` and `docker-compose` installed.

```console
moul@fwrz:~ $ pathwar compose -h
USAGE
  pathwar [global flags] compose [sso flags] <subcommand> [flags] [args...]

SUBCOMMANDS
  prepare
  up
  ps
  down
moul@fwrz:~ $ pathwar compose prepare ./go/src/pathwar.land/challenges/web/training-sqli/ > training-sqli-dev.yml
Building mysql
Step 1/4 : FROM            mysql:5.7
[...]
Successfully built 2e5588856cee
Successfully tagged pathwar/training-sqli:front
moul@fwrz:~ $ pathwar compose up ./training-sqli-dev.yml
Creating network "pwcompose059822231_default" with the default driver
Creating training-sqli.mysql.2dba5d.default ... error
[...]
```

## Run `pathwar hypervisor`

*coming soon*