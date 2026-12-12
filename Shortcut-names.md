# Shortcut names

Zeigmal shows a name next to a shortcut if a keymap contains it. The built-in keymaps cover macOS, Finder, browsers, terminals, VS Code (also VSCodium, Cursor and Windsurf) and Obsidian.

## Add your own

1. In the settings, open **Apps & Names** and click **Open Keymap Folder**. On first use it contains an example.
2. Add a file that ends in `.json`.
3. Click **Reload**. Lines that cannot be read are listed there.

```json
{
  "apps": ["com.microsoft.VSCode"],
  "shortcuts": {
    "shift+cmd+p": "Command Palette",
    "cmd+k cmd+s": "Keyboard Shortcuts",
    "f2": "Rename Symbol"
  }
}
```

- `apps` takes bundle identifiers. `"*"` stands for every app. This command prints the identifier of an app:

  ```bash
  osascript -e 'id of app "Safari"'
  ```

- Names for one app win over names for every app. Your own files win over the built-in ones.

## Writing keys

Join keys with `+`. Separate the steps of a two-step shortcut with a space.

| Kind | Names |
|---|---|
| Modifiers | `cmd`, `shift`, `opt` or `alt`, `ctrl` |
| Editing | `return`, `enter`, `tab`, `space`, `delete` (⌫), `forwarddelete` (⌦), `esc` |
| Arrows and pages | `left`, `right`, `up`, `down`, `home`, `end`, `pageup`, `pagedown` |
| Function keys | `f1` to `f20` |
| Plus key | `plus` |

Any other key is written as the character it types, for example `cmd+/`. Both ways of writing a shifted key work: ⇧⌘7 on a German keyboard matches `shift+cmd+7` and `cmd+/`.

Names for new apps are welcome as a pull request. The built-in files are in `Resources/Keymaps`.
