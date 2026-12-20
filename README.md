# cyberdream for Firefox

A dark, high-contrast Firefox theme in the [cyberdream](https://github.com/scottmckendry/cyberdream.nvim)
palette. The active tab is marked with a green outline and a grey fill. It
works with both horizontal and vertical tabs.

It is a plain static theme: one `manifest.json`, no scripts, no permissions.

## Palette

| Role                           | Color     |
| ------------------------------ | --------- |
| Window, toolbar, menus         | `#16181a` |
| Address bar, sidebar           | `#111214` |
| New tab cards                  | `#1e2124` |
| Borders                        | `#3c4048` |
| Active tab background          | `#242627` |
| Text and icons                 | `#ffffff` |
| Address bar text               | `#7b8496` |
| Accent (active tab outline, focus) | `#5eff6c` |
| Selected address bar result    | `#213b26` |
| Selected sidebar item          | `#264b2c` |

## Install

Install it from
[addons.mozilla.org](https://addons.mozilla.org/firefox/addon/cyberdream-green/),
where it is listed as **cyberdream green**.

### Try it from source

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on…** and pick `manifest.json`.

The theme stays until Firefox is restarted.

### Build the package

```sh
zip -j cyberdream.xpi manifest.json
```

Release builds of Firefox only install signed add-ons, so a package you build
yourself has to be signed through
[addons.mozilla.org](https://addons.mozilla.org/developers/) under your own
add-on ID before it can be installed from `about:addons`.

## Optional extras

A theme can only set colors. The `extras/` folder holds optional stylesheets
for what it cannot reach:

- `cyberdream-chrome.css` – the corner radius of the interface (tabs, address
  bar, menus) and a darker hover color for tabs.
- `cyberdream-content.css` – the same corner radius on built-in pages such as
  the settings.
- `cyberdream-glass.css` – translucent toolbars and vertical tab strip on
  Linux/Wayland, with an opaque backdrop for webpages and video.

The two corner-radius styles use `--cd-radius` (10px) from the top of the
file. Set it to `0px` for square corners.

They are not part of the add-on. To use them:

1. Set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true` in
   `about:config`.
2. Open `about:support`, find **Profile Directory** and create a `chrome`
   folder inside it.
3. Copy both files into that `chrome` folder.
4. Put `@import url("cyberdream-chrome.css");` at the very top of
   `chrome/userChrome.css` and `@import url("cyberdream-content.css");` at the
   very top of `chrome/userContent.css`. Create the files if they do not exist.
5. Restart Firefox.

The corner-radius styles were written against Firefox 160. The extras use
Firefox internals and may need updating after a browser release.

### Optional glass on Linux/Wayland

1. Enable `toolkit.legacyUserProfileCustomizations.stylesheets` and
   `widget.transparent-windows` in `about:config`.
2. Copy `extras/cyberdream-glass.css` into the profile's `chrome` directory.
   Add `@import url("cyberdream-glass.css");` to `chrome/userChrome.css` with
   the other imports, before any style rules.
3. Keep Firefox at full window opacity in your compositor. On Niri 26.04 or
   newer, the following rule enables blur behind the translucent parts. Put it
   after any general opacity or blur rules.

   ```kdl
   window-rule {
       match app-id=r#"(?i)(^|\.)firefox$"#
       opacity 1.0
       draw-border-with-background false
       background-effect {
           blur true
           xray false
       }
   }
   ```

4. Restart Firefox. Adjust `--cd-glass-tint` in the stylesheet to change how
   much of the blurred background shows through.

The glass stylesheet is designed for Firefox 162's interface. It applies to
the browser chrome and leaves fullscreen windows to Firefox's default styles.
The signed theme and the `userContent.css` extras can be used independently.

## Customizing

All colors live in the `theme.colors` table of `manifest.json`. To change the
active tab highlight, edit `tab_line` (outline) and `tab_selected`
(background). The keys are documented on
[MDN](https://developer.mozilla.org/docs/Mozilla/Add-ons/WebExtensions/manifest.json/theme).

## Credits

Colors come from [cyberdream.nvim](https://github.com/scottmckendry/cyberdream.nvim)
by Scott McKendry (MIT).

## License

[MIT](LICENSE)
