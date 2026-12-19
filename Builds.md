# Builds

Since 2026-12-18, `main` is the Paper 26.4.1 build.
The 1.21.8 build moved to the [`1.21.8`](https://github.com/kwangsoo-assemble/CHextension_CHPaper_quadaFork/tree/1.21.8) branch.
The README is kept identical on both branches.

| | 26.4.1 (`main`) | 1.21.8 (`1.21.8` branch) |
|---|---|---|
| Version | `0.4.4.4+26.4.1` | `0.4.4.2` |
| Based on | - | upstream `master` `b6eea66` |
| CommandHelper | [CommandHelper quadaFork](https://github.com/kwangsoo-assemble/MCplugin_CommandHelper_quadaFork) `3.3.5.3` | 3.3.5-SNAPSHOT, build 649 or later (`AbstractGenericEvent` API) |
| Server | Paper 26.4.1 (`paper-api 26.4.1.build.72-alpha`) | Paper-based 1.20.4+ (in use: Purpur 1.21.8) |
| Java | 25 | build with 21 (source `release 16`) |
| Release tags | `v<version>+26.4.1`, "Latest" on `main` | `v<version>`, no suffix |

## What differs on 26.4.1

- Functions and events are the same as in the 1.21.8 build.
- It is built against the CommandHelper quadaFork `3.3.5.3`.
- `minimessage()` uses the fork's text rules.
  MiniMessage tags work, and `§` codes also work.

## Building the 26.4.1 build (`main`)

Install the fork's full jar as `com.sk89q:commandhelper:3.3.5.3:full`.
Then run `./mvnw package` with a Java 25 JDK.

## Building the 1.21.8 build (`1.21.8` branch)

The Maven Wrapper is included, so no separate Maven install is needed (JDK 21).

CommandHelper is not on a public Maven repository.
So install the full jar from Jenkins into your local Maven repository once.
The jar goes in `libs/`, and it is not committed.

```
.\mvnw.cmd install:install-file "-Dfile=libs/commandhelper-3.3.5-SNAPSHOT-full.jar" "-DgroupId=com.sk89q" "-DartifactId=commandhelper" "-Dversion=3.3.5-SNAPSHOT" "-Dclassifier=full" "-Dpackaging=jar"
```

Download: https://letsbuild.net/jenkins/job/CommandHelper/lastSuccessfulBuild/artifact/target/commandhelper-3.3.5-SNAPSHOT-full.jar

```
.\mvnw.cmd package
```

The output is `target/chpaper-<version>.jar`.
Put it in the server's `plugins/CommandHelper/extensions/`.
Remove any old CHPaper jar first, because both would load.
