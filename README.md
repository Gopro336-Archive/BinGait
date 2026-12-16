# BinGait — Repository Archive

Historical archive preserving `BinGait` across its original base repository and subsequent community fork.

> **Note:** The default `main` branch contains a clean single-commit snapshot of **`v1`** (the final revision in this archive). Both the original base repository and the preserved fork are stored with their full, unaltered commit histories in the branches listed below.

---

## Repository Timeline

* **Base — [`fork-base`](../../tree/fork-base)** · *Original Base (`zzurio`)*
  │ Foundational repository from which the fork in this archive originated.
  │
* **Version 1 — [`v1`](../../tree/v1)** · *Final Revision 01 (`yunusborazan` — Current `main`)*
  Preserved fork with its full commit history, mirrored as the clean snapshot on `main`.

# BinGait
Tool to diassemble java class files created by [x4e](https://github.com/x4e/).

## Usage
To run BinGait, run `java -jar target/bingait-shadow.jar` and BinGait will launch.

If you would like to create your own plugin for BinGait, check out my [example BinGait plugin](https://github.com/zzurio/BinGait-Example-Plugin).

## Plugins

You can find a zip file containing all the integrations and plugins for BinGait in the releases tab.

## Building

Run `gradlew build` in the BinGait repository. Once the comamnd has completed, your built jar will be located at`builds/libs`.
