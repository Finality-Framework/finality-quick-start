# Finality Quick Start

## Purpose

This is the smallest example project for building a Finality plugin with
`finality-gradle`. It demonstrates an entry point plugin and a Mixin class.
When available, it uses the sibling `finality-gradle` and `finality-loader2` directories as Gradle
included builds. Gradle builds the packaging plugin from source and resolves
the executable loader JAR, which includes Lumipatch, for compilation. At
runtime the host supplies the loader and Lumipatch. A standalone checkout
uses the bundled JARs in `libs/`.

## Build

From this directory, run:

```sh
./gradlew packagePlugin
```

The plugin archive is written to `build/plugins/quick-start-1.0.0.jar`. It
contains the compiled plugin classes, `manifest.json`, and `patch.json` at the
archive root. Classes annotated with `team.rainfall.lumipatch.Mixin` are added to
`patch.json` automatically.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
