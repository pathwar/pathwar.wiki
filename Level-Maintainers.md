⚠️ _This section is still under construction and may be partially incomplete or outdated. Please open an issue if you need help._ ⚠️

## Introduction

A Pathwar level is a composed of:

* the level: container images, archives, binaries, ...
* metadata: container labels, configuration files, ...

This document describes the specifications to create an image.

If you plan to create your first level, we strongly encourage you to look at examples as a source of inspiration.

## Philosophy

Creating a new level should be as simple as possible and maintaining an existing one should be even more simple.

That's why we try to have multiple opinionated "drivers" that will match most common ecosystems:

* A web+database level backed by Docker+docker-compose
* A reverse-engineering level consisting of a binary or its sources + build instructions
* A shell level consisting

We plan to add more drivers later in order to support more advanced use-cases, including advanced networking, specific-hardware, etc. (First ideas are: k8s, VMs, hardware, lambdas, etc) 

## Docker images

The most common way of creating a level for Pathwar is by creating Docker images.

The minimal amount of modifications to make an existing image "pathway-ready" are:

* Adding an `on-init` hook that will path the level at runtime to put a unique passphrase.
* Define the exposed port types (HTTP, SSH, TCP, ...)

You can get a look at this minimal example: https://github.com/pathwar/pathwar/tree/master/level/example/hello-world

### Running and testing

1. Install `pathwar.land` cli
2. Run `pathwar.land hypervisor run mylevel`

**Bonus:** You should try to make your level working out of the box by using standard `docker run` or `docker-compose up` commands.

I.e., `docker run -p 80:80 mylevel`

### Building

We encourage you to configure (or ask us to configure) automated builds on Docker hub.

If it's not possible for you, open an issue to describe your constraints so we can find an alternative solution.

## Examples

* Official examples: https://github.com/pathwar/pathwar/tree/master/level/example/
* Official levels:
  * https://github.com/pathwar/pathwar/tree/master/level/
  * https://github.com/pathwar?utf8=%E2%9C%93&q=level-&type=source&language=
* Public levels (including official, community, WIP):
  * By looking the code for a specific label: https://github.com/search?q=%22land.pathwar.level%22&type=Code
  * By looking for repos with the `pathwar` topic: https://github.com/topics/pathwar