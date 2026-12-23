# AGENTS.md

Notes for anyone, human or AI agent, changing this code. `README.md` covers playing the game, its controls and
what the tests check; this file covers how the code is put together and the rules that keep it working.

## What this is

A bomb-collecting platform game in the style of Tecmo's 1984 arcade game Bomb Jack, in C# on .NET 10 and Avalonia
12, drawn with Avalonia's `DrawingContext`. One self-contained executable per platform (Windows, macOS and Linux,
x64 and ARM). Everything in it is original: the graphics are drawn in code, and the sounds and music are
synthesised by `tools/make_sounds.py`.

## Commands

```bash
dotnet build AVABombJack.slnx         # the SDK version is in global.json (10.0.400 or later)
dotnet test AVABombJack.slnx          # every test runs headless: no window opens
dotnet run --project src/AVABombJack  # play it; --no-audio for silence
BOMBJACK_SHOTS=$PWD/Images dotnet test tests/AVABombJack.Tests --filter ScreenshotTests   # refresh the README's pictures
BOMBJACK_PROBE=1 dotnet test tests/AVABombJack.Tests --filter PilotProbe   # how the computer player gets on, for tuning
python3 tools/make_sounds.py          # rebuild src/AVABombJack/Sounds (standard-library Python only)
```

The probe prints its findings to the test output; `BOMBJACK_PROBE=lazy` for a jumper that just hops about.

`Directory.Build.props` sets `TreatWarningsAsErrors`, nullable reference types and implicit usings for every
project: a warning fails the build, so keep it at zero.

## Layout

- `src/AVABombJack/Engine/`: the game, with no Avalonia drawing in it.
  - `GameEngine.cs` runs the states (title, demonstration, play, pause, high scores) and steps the game;
    `GameEngine.Play.cs` plays a round: the jumper, bombs, enemies, coins and the bonus.
  - `Entities.cs` has `Controls`, `Field` (the screen and the fixed step), the round layouts and the things that
    move.
  - `ShipPilot.cs` is the computer jumper, used by the demonstration and the tests.
  - `InputHandler.cs` (keys) and `ControllerManager.cs` (SDL2 gamepads) produce `Controls`.
  - `HighScoreTable.cs`, `InitialsEntry.cs` and `SoundManager.cs` do what their names say.
- `src/AVABombJack/Views/`: `GameCanvas` (split over `GameCanvas.cs` and `GameCanvas.Draw.cs`) draws the frame and
  runs the 60 Hz timer.
- `src/AVABombJack/Audio/`: the OpenAL Soft audio engine, shared with the author's other AVA games.
- `src/AVABombJack/Sounds/`: the WAV files that `tools/make_sounds.py` writes.
- `tests/AVABombJack.Tests/`: xUnit v3 with `Avalonia.Headless.XUnit`.
  - `GameplayTests` play rounds from a seed; `ScreenshotTests` render frames; `PilotProbe` only runs when
    `BOMBJACK_PROBE` is set.
- `Images/`: the README's screenshots.

## Rules that keep it working

- **Fixed steps.** `GameEngine.Update` feeds the frame time into fixed 1/60 s ticks (`Field.Step`),
  independent of the frame rate, so tests can play whole games deterministically from a seed. Draw
  random numbers from the engine's `_rng` (a `Random` made from the game's seed), never from
  `Random.Shared`.
- **Engine first, drawing second.** Gameplay belongs in `Engine/`, where tests can reach it without a window.
  `Views/` only reads the engine and draws it.
- **Input goes through `InputHandler`.** There is no up/down `dy`: `Controls` holds `Dx` (-1 left, +1 right),
  `Down` (drop faster) and `Jump` (Up on the keys or the d-pad is a jump). Test new controls through `InputHandler`,
  not by setting `Controls` directly.
- **SDL under one lock.** `ControllerManager` starts, polls and stops SDL only inside `lock (Sdl)`. The tests
  create many handlers in parallel, and unlocked SDL calls corrupt its heap.
- **Audio.** OpenAL Soft through Silk.NET. `Directory.Build.targets` swaps in the official Windows `soft_oal.dll`
  from `Audio/native/`, which needs no Visual C++ runtime. In a virtual machine `OpenAlConfig` writes a larger
  mixing period to `ALSOFT_CONF` so the sound doesn't break up.
- **Tests never touch the player's files.** High scores live in the app-data folder (`AVABombJack`); tests load
  the table from a temporary folder and set `Silent` on the engine.
- **The icon** is drawn in `src/AVABombJack/Assets/AppIcon.svg` (and `AppIcon-small.svg`, simpler shapes for 16 to 24 px).
  `Assets/make-icons.sh` renders them into `AppIcon.ico` (the .exe's `ApplicationIcon`, and the window's `Icon`),
  `AppIcon.png` and `AppIcon.icns`; commit what it writes. A new window needs `Icon="/Assets/AppIcon.ico"`. On macOS
  the build (`build.yml`, on a `macos-15` runner; the rest on Linux) puts the program in `AVABombJack.app` with
  `AppIcon.icns` and `packaging/macos/Info.plist`, then `codesign --force --sign -` seals the whole bundle ad hoc and
  `codesign --verify --deep --strict` checks it; the arm64 build must start there (`--version`). There's no developer
  ID or notarization, so users click **Open Anyway** in System Settings › Privacy & Security, with
  `xattr -dr com.apple.quarantine AVABombJack.app` as the fallback (README, `packaging/release-install.md`). On Linux,
  `install-desktop` (`Desktop/DesktopEntry.cs`, run by `Program` before any window) writes
  `~/.local/share/applications/avabombjack.desktop` and the PNG; its `StartupWMClass` is the window's X11 class, the
  assembly name `AVABombJack`. The icon is original art: never the original game's logo, lettering or characters.
- **One self-extracting file.** Publish with both `IncludeNativeLibrariesForSelfExtract` and
  `IncludeAllContentForSelfExtract`: the second makes `AppContext.BaseDirectory` the folder it unpacks to, where
  Silk.NET looks for OpenAL, SDL2 is found and the sounds are read. CI checks with `tools/check_single_file.py`.
- **The version** is `<Version>` in `src/AVABombJack/AVABombJack.csproj`; `--version` (or `-v`) prints `AVABombJack <version>` and CI checks
  it, and the macOS build writes it into `Info.plist`.

## Making a change

- Add or update tests with every gameplay change. `dotnet test` must pass, with no warnings.
- If the change shows on screen, refresh the screenshots with the command above, and look at them.
- Update `README.md` (features, controls, the test list) to match.
- New sounds go into `tools/make_sounds.py`, not as hand-edited WAV files.

## CI and releases

`.github/workflows/build.yml` builds and tests every push. It then publishes self-contained single-file builds for
win-x64/x86/arm64, linux-x64/arm64/arm and osx-x64/arm64 (the macOS ones on a `macos-15`
runner, as a sealed `.app`), and checks each is one file and that it starts (`--version`). A tagged release's notes
start with `packaging/release-install.md`. Every run keeps the builds as workflow artifacts for a day.
Only pushes to `main` replace the assets of the `latest` pre-release, and a `v*` tag makes a proper release.
