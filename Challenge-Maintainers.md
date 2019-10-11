⚠️ _This section is still under construction and may be partially incomplete or outdated. Please open an issue if you need help._ ⚠️

## Introduction

A Pathwar challenge is composed of:

* the challenge: container images, archives, binaries, ...
* metadata: container labels, configuration files, ...

This document describes the specifications to create an image.

If you plan to create your first challenge, we strongly encourage you to look at examples as a source of inspiration.

## Philosophy

Creating a new challenge should be as simple as possible and maintaining an existing one should be even more simple.

That's why we try to have multiple opinionated "drivers" that will match most common ecosystems:

* A web+database challenge backed by Docker+docker-compose
* A reverse-engineering challenge consisting of a binary or its sources + build instructions
* A shell challenge consisting

We plan to add more drivers later in order to support more advanced use-cases, including advanced networking, specific-hardware, etc. (First ideas are: k8s, VMs, hardware, lambdas, etc) 

## Docker images

The most common way of creating a challenge for Pathwar is by creating Docker images.

The minimal amount of modifications to make an existing image "pathway-ready" are:

* Adding an `on-init` hook that will path the challenge at runtime to put a unique passphrase.
* Define the exposed port types (HTTP, SSH, TCP, ...)

You can get a look at this minimal example: https://github.com/pathwar/pathwar/tree/master/challenge/example/hello-world

### Running and testing

1. Install `pathwar.land` cli
2. Run `pathwar.land hypervisor run mychallenge`

**Bonus:** You should try to make your challenge working out of the box by using standard `docker run` or `docker-compose up` commands.

I.e., `docker run -p 80:80 mychallenge`

### Building

We encourage you to configure (or ask us to configure) automated builds on Docker hub.

If it's not possible for you, open an issue to describe your constraints so we can find an alternative solution.

## Examples

* Official examples: https://github.com/pathwar/pathwar/tree/master/challenge/example/
* Official challenges:
  * https://github.com/pathwar/pathwar/tree/master/challenges/
  * https://github.com/pathwar?utf8=%E2%9C%93&q=challenge-+OR+level-&type=source&language=
* Public challenges (including official, community, WIP):
  * By looking the code for a specific label: https://github.com/search?q=%22land.pathwar.challenge%22&type=Code
  * By looking for repos with the `pathwar` topic: https://github.com/topics/pathwar?o=desc&s=updated