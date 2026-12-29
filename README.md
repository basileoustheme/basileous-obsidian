# Basileous for Obsidian

Dark and light [Basileous](https://basileous.com) colour theme for [Obsidian](https://obsidian.md). One theme holds both variants, so it follows Obsidian's own light and dark setting.

![Basileous Dark](images/dark.png)

![Basileous Light](images/light.png)

- Solid surfaces and square corners, on desktop and phone
- Covers the editor, reading view, code, callouts, graph, canvas and Bases
- Note text, code and callouts meet WCAG AA contrast in both variants
- No remote assets and no `!important`, so your CSS snippets still win

## Install

### From Obsidian

Once the theme is listed: open **Settings → Appearance → Themes → Manage**, search for **Basileous**, and choose **Install and use**.

### Manually

1. Download `manifest.json` and `theme.css` from the [latest release](https://github.com/basileoustheme/basileous-obsidian/releases/latest).
2. Put both files in `<your vault>/.obsidian/themes/Basileous/`.
3. Restart Obsidian and pick **Basileous** in **Settings → Appearance → Themes**.

Or clone it straight into your vault:

```sh
git clone https://github.com/basileoustheme/basileous-obsidian "<your vault>/.obsidian/themes/Basileous"
```

### Dark, light or automatic

Set **Settings → Appearance → Base color scheme** to **Dark**, **Light** or **Adapt to system**.

## Accent colour

The accent is blood by default. If you pick your own under **Settings → Appearance → Accent color**, the theme uses it. The reset button brings blood back.

## Palette

| Name      | Used for | Dark      | Light     |
|-----------|----------|-----------|-----------|
| Stain     | Background | `#150c0d` | `#f8f3f3` |
| Foreground | Text | `#eee6e8` | `#1c1415` |
| Oxblood   | Selection | `#3f1820` | `#f2d0d6` |
| Blood     | Accent, heading 1, keywords | `#ff4d6d` | `#d6234a` |
| Ember     | Heading 2, parameters | `#ff8a4c` | `#b84a0a` |
| Gold      | Heading 3, strings, highlights | `#ffd166` | `#946500` |
| Absinthe  | Heading 4, functions, inline code | `#a6f26b` | `#3f7d08` |
| Glacier   | Heading 5, internal links, types | `#4de8e0` | `#087a75` |
| Amethyst  | Heading 6, constants | `#b48cff` | `#7c4ddb` |
| Sapphire  | External links, properties | `#6cb6ff` | `#1c66cc` |
| Rose      | Tags, list markers, operators | `#ff6ac1` | `#c2288a` |

Every colour is set once, at the top of `theme.css`.

## License

[MIT](LICENSE)
