# 🦊 EveningFox

A custom Firefox theme with two styles: **Nova** and **Legacy**

## > editions

| Edition    | Style                                                 | Compatibility             |
| ---------- | ----------------------------------------------------- | ------------------------- |
| **Nova**   | Dark indigo interface, lavender tabs, cyan highlights | Designed for Firefox 157+ |
| **Legacy** | Original translucent pink interface                   | Classic Firefox UI        |

### Nova (Firefox 157+)

![EveningFox Nova preview](./assets/md-nova.png)

### Legacy (Classic Firefox)

![EveningFox Legacy preview](./assets/md.png)

## > installation

1. Open `about:config` and set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
2. Open `about:support` _next_ **Profile Folder** _next_ **Open Folder**.
3. Copy the `chrome` folder from **`nova/`** or **`legacy/`** into your Firefox profile. Choose one edition; back up any existing `chrome`
   folder first.
4. Fully restart Firefox.

## > customize

- **Background:** replace the GIF included with your chosen edition, or change the image path in `userContent.css`:
  `background-image: url(...)` in Nova, `background: ... url(...)` in Legacy.
- **Colors:** edit the `--ef-*` variables in `userChrome.css` and `userContent.css`.

## > uninstall

Remove EveningFox's `chrome` folder from your Firefox profile and restart Firefox.

## > questions?

[Open an issue](https://github.com/fxhxyz4/EveningFox/issues).

## > license

[GNU GPL v3](./LICENSE.md)
