# Privacy

An app that can show your keys can also read them. This is what Zeigmal does with them.

- **It only listens.** It cannot change or block keys, because it uses a listen-only event tap.
- **It stores nothing you type.** Keys are in memory until the line fades. Only your settings are saved.
- **It sends nothing.** There is no network code, no update check and no statistics.

## Passwords

While a password field is active, macOS turns on secure input and no app receives the keys through an event tap. Zeigmal shows nothing then, and its menu says that keystrokes are paused.

This protects only fields that turn on secure input. A script in a terminal that asks for a password may not do so. If **Everything I Type** is on, such a password would be visible on screen.

To be safe:

- Keep the default, which hides normal typing.
- Press ⌃⌥⌘K before you enter a password in a terminal.
- Add apps you never want to show under **Apps & Names**. 1Password, Bitwarden, KeePassXC, Passwords and Keychain Access are already there.
