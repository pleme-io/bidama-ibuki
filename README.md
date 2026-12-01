# bidama-ibuki

ibuki (息吹): breath of life — the plane an app docks into, as pure decisions: the five structural classes (crystal, strand, airlock, nomad, synod) with their ceilings, a docking check of a shape against the reach `blue lock` recorded, the airlock frame (the meet of two ceilings without the disk), the Flash token bucket (16384 B/s, MTU 1280), the Tide LEDBAT controller (RFC 6817, collapse at 2 ms, configurable off), and a Strand: a last-writer-wins map whose every transition is a hash-linked record of its input root, output root, op hash and cells written

ibuki (息吹): a blue bidama: breath of life — the plane an app docks into, as pure decisions

## Use

In a project's Bluefile:

```
source("bidama-ibuki", "github:pleme-io/bidama-ibuki", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("ibuki", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/ibuki/ibuki.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/ibuki` with its history.
