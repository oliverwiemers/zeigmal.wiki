# Development

Zeigmal is a Swift package without dependencies. It builds with the Command Line Tools alone.

| Folder | Content |
|---|---|
| `Sources/ZeigmalCore` | Keyboard layouts, keymaps, grouping and settings, without any UI |
| `Sources/Zeigmal` | Event tap, overlay windows, menu and settings window |
| `Resources/Keymaps` | Built-in shortcut names |
| `Tests` | Tests for `ZeigmalCore`, including real German and US layouts |
| `docs/wiki` | This documentation. `scripts/publish-wiki.sh` copies it to the GitHub wiki. |

## Commands

```bash
scripts/test.sh
scripts/build-app.sh
scripts/install.sh
```

To draw the overlay and the settings into PNG files:

```bash
"$(swift build --show-bin-path)/Zeigmal" --render /tmp/zeigmal
```

## How a key gets on screen

1. `KeyTap` receives the key code from macOS.
2. `KeyTranslator` turns it into a `Press` using the active keyboard layout, including dead keys.
3. `KeyStream` decides whether it is typing or a shortcut, counts repeats, follows two-step shortcuts and looks up the name.
4. `KeyOverlay` draws the lines in a transparent window that lets clicks through.

Mouse events come from `NSEvent` monitors, which need no permission.

## Good to know

- Views must not use `@State`. In current SDKs it is a macro whose plugin only ships with Xcode. State lives in the `@Observable` class `Settings`.
- `scripts/test.sh` passes the folder of the test macros explicitly, because the Command Line Tools do not always find them.
