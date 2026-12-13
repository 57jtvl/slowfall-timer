# Slowfall Timer

Client-side Fabric mod that shows how long your opponent's Slow Falling lasts.
Works on Minecraft 1.21 - 1.21.11 and 26.1 - 26.3, needs Fabric API.

## Usage
When one of your arrows hits a player while you're carrying Slow Falling arrows, a countdown
starts (30s for the extended arrow, 11s for the normal one). In a 1v1 a totem pop stops it,
and you get a sound and message when it runs out.

Type `/sft` to move the timer. Drag it, scroll to resize, and it snaps to the grid.

## Which jar do I need?

| Jar                       | Minecraft versions        |
|---------------------------|---------------------------|
| `...+1.21-1.21.4.jar`     | 1.21 to 1.21.4            |
| `...+1.21.5.jar`          | 1.21.5                    |
| `...+1.21.6-1.21.8.jar`   | 1.21.6 to 1.21.8          |
| `...+1.21.9-1.21.11.jar`  | 1.21.9 to 1.21.11         |
| `...+26.1-26.1.2.jar`     | 26.1 to 26.1.2            |
| `...+26.2-26.3.jar`       | 26.2 and 26.3             |

## Building
You need JDK 25.

- Every jar: run `build-all.bat`, the jars end up in `jars/`
- One jar: `gradlew build -Pmc=1.21` (use the version on the left in `releases.properties`)
- On GitHub: push the repo and the Actions tab builds every jar

`releases.properties` says which versions share a jar. Versions can only share one if they use
the same folders in `src/compat`, and the build refuses ranges that don't. A version that isn't
listed there gets a jar of its own.

The author name in `fabric.mod.json` comes from `brand_name` in `gradle.properties`.

## Source layout
`src/main` is the code that is the same for every version. Minecraft's client code changed
a lot over these releases, so the parts that differ are in `src/compat`, one folder per
feature and one subfolder per range of versions:

| Folder          | What it does                                                 |
|-----------------|--------------------------------------------------------------|
| `arrow-hit`     | Recognises the "arrow hit a player" packet                   |
| `canvas`        | Drawing text and rectangles                                  |
| `client-entry`  | Mod entry point, HUD hook and the `/sft` command             |
| `editor-screen` | The screen for moving the timer (mouse input differs a lot)  |
| `screen-opener` | Opening a screen (26.x only)                                 |

`build.gradle` picks the right subfolder for the version you're building. When a new
Minecraft version breaks something, add a new subfolder for it, update `compatFolders` in
`build.gradle`, and start a new line in `releases.properties`.
