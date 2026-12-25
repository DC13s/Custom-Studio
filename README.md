# Game Studio

Make a 3D game on Windows, then export it as a single `.exe` that anyone can run.

> **This project is AI-generated.** I came up with the ideas, tested it and asked for changes. AI wrote most of the code. Because it was made with AI, I've made it open source: look at it, learn from it, fix it, or build something new with it.

## Download

Get the latest version from the [Releases page](../../releases). There is nothing to install.

| File | What it is |
| --- | --- |
| `GameStudio.exe` | Build, test and export games |

It needs Windows 10 or 11 (64-bit). The file isn't signed, so Windows may show a warning the first time you open it.

## Make a game in four steps

1. Open `GameStudio.exe` and pick a template or an empty map.
2. Build your world and add characters, objects and scripts.
3. Press **F5** to play it.
4. Choose **File > Export as an .exe game**.

Exported games are saved in `Documents\Game Studio\Exports`. Players don't need the studio.

**Good to know:** anyone with Game Studio can open an exported game as an editable project. Don't put passwords or anything private in a game you share.

## What's inside

- 10 templates, plus generated landscapes with villages, castles and caves
- Tools for terrain, grass, roads, buildings and painting the ground
- Grass you can draw yourself, with your own textures
- Over 7,500 free models, and import for formats such as `glb`, `fbx` and `obj`
- Characters, animation, cutscenes, quests, weather and lighting
- Ready-made effects to place, such as fire, explosions, smoke and magic
- Scripts in Luau, in a style close to Roblox
- Characters that can talk using an AI model (GGUF) running on your own computer

## Build it yourself

You need Node.js, Go and Python 3.

```sh
npm install
sh build.sh
```

This makes `GameStudio.exe`.

| Folder or file | What it holds |
| --- | --- |
| `parts/` | The windows, panels and menus |
| `ui/` | The engine: drawing, physics, characters, effects, scripts |
| `library/` | The model library |
| `*.go` | The Windows program around it |

Edit the files in `parts/`, not `ui/app.js`. The build writes that file again every time.

The full manual is in [GUIDE.md](GUIDE.md).

## Known limits

- This is a hobby project written by AI. **Bugs are expected**, so save often and keep backups.
- It only runs on Windows.
- Big maps, ray tracing and heavy smoke need a good graphics card. You can lower the quality in Settings.

## Contributing

Bug reports, fixes and ideas are welcome. For a bug, open an issue and say what you did, what you expected and what happened instead. A screenshot helps.

AI-written contributions are fine too. Please test them first.

## License and credits

The code is open source.

Game Studio uses work by other people, including three.js, Rapier, CodeMirror, wllama, llama.cpp and EZ-Tree, and models by Kenney, Quaternius and Kay Lousberg. Those parts keep their own licenses.

Not affiliated with or endorsed by Roblox.
