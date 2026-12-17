# Anyblob Light

A CSS theme for Anytype Desktop 0.58.0. It includes Dark Mode+, an amber favorite star, balanced Kanban cards, sidebar and calendar alignment fixes, and a space banner. It hides tab, link and object hover previews.

![Space banner](theme/blob-space-banner.png)

## Install

1. [Download the ZIP](https://github.com/PainterFlow/anyblob-light/archive/refs/heads/main.zip) and extract it. In Anytype, select Dark Mode and open **File > Open > Work Folder**.
2. Back up any existing `custom.css`. Copy both files inside `theme` directly into the work directory. Avoid saving settings in the old BlobUI app because it can overwrite the CSS.
3. Open `custom.css` in a text editor. Set `--header-image` to the full file URL of the PNG you copied. Anytype inserts the CSS into the app window, so relative paths resolve against the app. For example, on Windows use `url("file:///C:/Users/YOUR_NAME/AppData/Roaming/anytype/blob-space-banner.png")`. Use your actual path with forward slashes.
4. Save, enable **File > Apply Custom CSS**, then reload with Ctrl+R or Cmd+R.

## Customize

Edit the first `:root` block and reload. Set `--blob-accent` to a hex color for controls, focus rings and selections. Selections use a translucent tint so text stays readable. Choose installed fonts for `--blob-font` and `--blob-code-font`. You can also change the star color, board width and banner height. Replace `blob-space-banner.png` with your own PNG to change the image.

## Credits

Adapted from BlobUI dev at `e194514` for [Anytype Desktop v0.58.0](https://github.com/anyproto/anytype-ts/tree/v0.58.0). BlobUI - original author Adrian Orlik. See [LICENSE](LICENSE) and [COPYING](COPYING).
