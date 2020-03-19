⚠️ _This section is still under construction and may be partially incomplete or outdated. Please open an issue if you need help._ ⚠️

`pathwar` is a cli (command-line interface) tool mostly used by Pathwar developers.

## Install

1. Install and configure `go` on your system
2. `go get pathwar.land/go/cmd/pathwar`

## Usage

See usage by running `pathwar -h`

## `pwinit`

`pwinit` is injected into docker containers when using `pathwar compose` or `pathwar agent` commands.

It is used as an _entrypoint_ that prepares a challenge to be compatible with Pathwar engine.

## `pwcompose`
Prepare a challenge for local testing:
```pathwar compose prepare --no-push path/to/challenge```

Start a challenge from prepared yml file:
```pathwar compose up path/to/challenge.yml```

Prepare and start a challenge for local testing:
```pathwar compose up --force-recreate <(pathwar compose prepare --no-push path/to/challenge)```