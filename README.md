# Finality Quick Start

This is the smallest example project for building a Finality plugin with
`finality-gradle`. The plugin is carried as a JAR in `libs/`, so this project
does not depend on the plugin source tree or a remote Maven repository.

## Build

From this directory, run:

```sh
./gradlew packagePlugin
```

The plugin archive is created at:

```text
build/plugins/quick-start-1.0.0.jar
```

The JAR contains compiled plugin classes, `manifest.json`, and `patch.json` at
the archive root. Classes annotated with `team.rainfall.lumipatch.Mixin` are
added to `patch.json` automatically; no `mixins` list is required in
`build.gradle`. Explicit entries in `finality.mixins` are still supported.

The source entry point is [QuickStartPlugin.java](src/main/java/example/finality/QuickStartPlugin.java).
The example [QuickStartMixin.java](src/main/java/example/finality/QuickStartMixin.java)
demonstrates automatic discovery. The `lumipatch-desktop` API JAR is kept in
`libs/` so the example can be built independently.
