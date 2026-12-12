# Troubleshooting

## No keys appear

1. Is **Show Keystrokes** on in the menu?
2. Does the menu say **Allow Keystrokes…**? Then the permission is missing. See [Install](Install#allow-input-monitoring).
3. Does the menu say that keystrokes are paused? Then some app has secure input on. Leave the password field or quit that app.
4. Are you typing normal text? The default shows shortcuts only. Choose **Everything I Type** in the menu.
5. Is the app on the list under **Apps & Names**?

## The permission is on, but nothing happens

The entry probably belongs to an older build. Reset it, restart Zeigmal and allow it again:

```bash
tccutil reset ListenEvent xyz.wiemers.zeigmal
```

## The overlay is missing in a recording

If you record a single window, other windows are left out, and the overlay is one of them. Record the whole display or an area of it.

## A global shortcut does nothing

Another app may use the same keys. Choose different ones in the settings.

## Media keys do not appear

Volume, brightness and playback keys are not supported.
