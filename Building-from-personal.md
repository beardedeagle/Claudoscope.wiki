`personal` is this fork's working branch: upstream `master` plus every change made on this fork, whether or not upstream has merged it yet. `master` stays an exact copy of upstream. These steps build `personal` and install it in place of the released app.

## Requirements

- macOS 14.0 (Sonoma) or later on Apple Silicon, same as the released app
- Xcode, with its command line tools
- [XcodeGen](https://github.com/yonaskolb/XcodeGen): `brew install xcodegen`

## Build

```bash
git clone git@github.com:beardedeagle/Claudoscope.git
cd Claudoscope
git switch personal

swift test         # optional: run the test suite
xcodegen generate  # writes Claudoscope.xcodeproj (gitignored)

xcodebuild -project Claudoscope.xcodeproj -scheme Claudoscope -configuration Debug \
  -derivedDataPath .build-xcode \
  CODE_SIGN_IDENTITY=- CODE_SIGN_STYLE=Manual DEVELOPMENT_TEAM= OTHER_CODE_SIGN_FLAGS= \
  build
```

The app lands in `.build-xcode/Build/Products/Debug/Claudoscope.app`.

`project.yml` signs with upstream's Developer ID team, which only the upstream maintainer has. The `CODE_SIGN_IDENTITY`, `CODE_SIGN_STYLE`, `DEVELOPMENT_TEAM` and `OTHER_CODE_SIGN_FLAGS` overrides switch that to an ad-hoc signature so the build works on any Mac.

## Install

If the released app came from Homebrew, remove it first so Homebrew isn't managing the app at that path:

```bash
brew uninstall --cask claudoscope
```

Then quit the running app, swap in the new build, and launch it:

```bash
osascript -e 'tell application id "com.claudoscope.app" to quit'
ditto .build-xcode/Build/Products/Debug/Claudoscope.app /Applications/Claudoscope.app.new
codesign --verify --deep --strict /Applications/Claudoscope.app.new
rm -rf /Applications/Claudoscope.app
mv /Applications/Claudoscope.app.new /Applications/Claudoscope.app
open /Applications/Claudoscope.app
```

Copying to a `.new` bundle and swapping it in keeps files from the old build from mixing into the new one.

## Updating

```bash
git switch personal
git pull
```

Then repeat the build and install steps.

## Things to know

- **In-app updater:** when upstream ships a new release, Claudoscope offers to "Download and Install" it. That puts the official release over this build and drops anything in `personal` that upstream hasn't merged. Skip it, or turn off automatic checks in Settings > Updates, and rebuild from `personal` instead.
- **Permissions:** the ad-hoc signature changes with every build, so macOS may ask again for notification or automation permission after a reinstall.
- **MCP server:** if Claude Code uses Claudoscope's MCP server, it runs `/Applications/Claudoscope.app/Contents/MacOS/claudoscope-mcp`, which this build includes at the same path. Run `/mcp` in Claude Code to reconnect after reinstalling.
- **Debug build:** these steps produce a Debug build, which is what's been tested. It isn't optimized like the released app.
