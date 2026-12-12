# Install

## Requirements

- macOS 14 or later. So far it has been tested only on macOS 27 with Apple silicon.
- Command Line Tools with Swift 6: `xcode-select --install`. Xcode is not needed.

## Build and install

```bash
git clone https://github.com/oliverwiemers/zeigmal.git
cd zeigmal
scripts/install.sh
```

The script builds the app, replaces `/Applications/Zeigmal.app` and starts it. To build without installing, run `scripts/build-app.sh`; the app is then in `build/`.

## Allow Input Monitoring

macOS lets an app see keys from other apps only with your permission.

1. On first start Zeigmal opens its settings. Click **Open Input Monitoring**.
2. Turn on Zeigmal in the list.
3. If macOS does not offer to restart the app, click **Restart Zeigmal** in the settings.

The pointer and click highlights work without this permission.

## Update

```bash
git pull
scripts/install.sh
```

The app has no signing certificate, so macOS ties the permission to one exact build. After an update you have to allow Input Monitoring again. The install script resets the old entry, because it would still look switched on without working.

If you have a code signing certificate in your keychain, the permission survives updates:

```bash
CODESIGN_IDENTITY="Name of your certificate" scripts/install.sh
```

## Remove

1. Quit Zeigmal and move it from `/Applications` to the Trash.
2. If you added your own shortcut names, also move the folder `Zeigmal` from `~/Library/Application Support` to the Trash.
3. Reset the settings and the permission:

```bash
defaults delete xyz.wiemers.zeigmal
tccutil reset ListenEvent xyz.wiemers.zeigmal
```
