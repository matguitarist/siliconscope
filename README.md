# SiliconScope

> [Version française](README.fr.md)

A native Mac app that shows which of your apps still run through Rosetta — and finds
the Apple Silicon versions you could install instead.

**[Download SiliconScope](https://github.com/matguitarist/siliconscope/releases/latest/download/SiliconScope.dmg)** · macOS 14 or later (updates itself with Sparkle).

- **Installed Apps**: every app in /Applications and ~/Applications (and any
  folder you add), marked Intel, Universal or Apple Silicon, read straight
  from each program's Mach-O header.
- **Apple Silicon versions**: for every Intel-only app, SiliconScope asks
  Homebrew's cask list, the app's own Sparkle update feed and the App Store
  whether a native version exists, with the download page and the
  `brew install --cask` command.
- **Running Processes**: what macOS is translating with Rosetta right now.
- **Log**: every scan and check, with its source.

CrossOver launchers for Windows programs are recognised and labelled.

## Build

Requires Xcode and [XcodeGen](https://github.com/yonaskolb/XcodeGen):

```sh
xcodegen generate
xcodebuild -project SiliconScope.xcodeproj -scheme SiliconScope build
```
