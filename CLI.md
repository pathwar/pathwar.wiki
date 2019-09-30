`pathwar` is a cli (command-line interface) tool mostly used by Pathwar developers.

## Install

1. Install and configure `go` on your system
2. `go get pathwar.land/go/cmd/pathwar`

## Usage

See usage by running `pathwar -h`

## `pwlevel`

`pwlevel` is injected into docker containers when using `pathwar compose` or `pathwar hypervisor` commands.

It is used as an _entrypoint_ that prepares a level in a safe way.