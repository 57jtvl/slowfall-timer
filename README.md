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
