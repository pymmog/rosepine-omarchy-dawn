# Omarchy Rosé Pine Dawn

Rosé Pine **Dawn** for [Omarchy](https://omarchy.org/). The palette in `colors.toml` matches Omarchy’s built-in [Rosé Pine](https://github.com/omacom/omarchy/blob/quattro/themes/rose-pine/colors.toml) theme (Dawn / light).

## Installation

Install from the theme picker (**Appearance → Themes → Install**) or run:

```bash
omarchy theme install https://github.com/pymmog/rosepine-omarchy-dawn.git
omarchy theme set rosepine-omarchy-dawn
```

On **Omarchy 4**, a theme installed from git supplies `colors.toml` and colour-only overrides; Omarchy generates the rest from [`default/themed/*.tpl`](https://github.com/omacom/omarchy/tree/quattro/default/themed). That includes **Neovim** (aether from the palette) and **VS Code** (`vscode-theme.json`), not `neovim.lua` / `vscode.json` shipped in the repo. See [Omarchy theming](https://github.com/omacom/omarchy/blob/quattro/docs/theming.md).

This repo keeps a hand-tuned **`btop.theme`**; other apps use the generated configs unless you add more colour-only files.

![preview](./preview.png)