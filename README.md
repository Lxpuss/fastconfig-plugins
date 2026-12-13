# FastConfig plugins

Optional parts of FastConfig, a free Windows gaming utility. The base app
ships without them; players add them from **Library > Plugins** inside FastConfig.

## Plugins

| Folder | What it adds |
|---|---|
| `fortnite/` | Fortnite graphics with each preset, rendering mode, Epic Games Launcher start and account switcher, key presets, your Fortnite keys in the crosshair and on-screen key overlays. |

FastConfig is not affiliated with or endorsed by Epic Games. Fortnite is a trademark of Epic Games, Inc.

## How FastConfig installs a plugin

- It downloads one file only: the release asset `fortnite-<version>.zip` of the release tagged `v<version>` in this
  repository. The address is built into the app. There is no remote list.
- The app also has the SHA-256 of that exact file built in. A download, or a file chosen with **Install from file**,
  that does not match is refused and nothing is written.
- It is unpacked to `<FastConfig folder>\plugins\<id>\`. Only `.ps1`, `.json`, `.md` and `.txt` entries are accepted,
  and none may point outside that folder.

## Layout

```
fortnite/
  plugin.json    id, name and description (EN / FR), version, the scripts to load
  core/*.ps1     logic, loaded with the app's core
  app/*.ps1      pages and controls, loaded with the app's window code
```

The scripts run inside FastConfig (Windows PowerShell 5.1) and use its functions: they do not run on their own.

## Releasing

The zip is produced by the FastConfig build (`tools\Build-Exe.ps1`, or `tools\Build-Plugin.ps1` alone) and is
reproducible from the same sources.

1. Build FastConfig. The build writes `dist\plugins\fortnite-<version>.zip` and puts its SHA-256 into that build of the app.
2. Create a release tagged `v<version>` here and attach **that same zip file**.
3. Only then publish the FastConfig build that expects it.

Changing any file of a plugin changes the SHA-256: the app has to be built again with it. Never replace the asset of a
release that is already out.

Free to use. Re-uploading or reselling it is not permitted. No open-source license applies to it.
