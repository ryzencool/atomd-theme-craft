# Craft for atomd

[简体中文](README.zh-CN.md)

Craft-style: a soft grey frosted window, white page cards with rounded corners, pill tabs on the window, and near-black ink. Note titles and headings are bold and compact, code blocks sit in a light framed box.

![Craft, light](previews/light.png)

![Craft, dark](previews/dark.png)

## Install

In atomd, open **Settings → Community plugins**, find **Craft theme** and choose **Install**. Then pick **Craft** under **Settings → General → Theme**. It follows the system's light and dark mode.

A theme only changes colours, the window frame (sidebar, tab bar, page cards) and the look of note elements. It runs no code and asks for no permissions.

## Manual installation

1. Download `plugin.nshpkg` from [Releases](https://github.com/ryzencool/atomd-theme-craft/releases/latest).
2. In **Settings → Community plugins**, turn on **Developer mode** and install the file.

## Make your own

Copy this repository, change `themes/craft.json` (the keys are in the [theming guide](https://atomd.ai/docs/dev/theming)), and give the plugin its own `id` in `manifest.json` and `nsh.json`.

Craft is a trademark of its owner; this theme is not affiliated with it.

## License

MIT
