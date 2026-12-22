# Chat Colors for Orca

![Chat Colors theme preview](images/cover.png)

A collection of 8 Orca application themes (5 dark, 3 light) with high-contrast colors for agent chats and softer, readable diff cards.

## Themes

### Dark
- **Monokai Pro Deep + chat colors** (`#222024`) — deeper Monokai Pro base with forest-green diff highlights and a cool teal user bubble (`#1a3c4d`).
- **Monokai Pro Midnight + chat colors** (`#1a181c`) — darker midnight variant of Monokai Pro.
- **Catppuccin Macchiato + chat colors** (`#24273a`) — soft indigo-slate dark palette.
- **Tokyo Night + chat colors** (`#1a1b26`) — deep blue-night palette.
- **One Dark Pro + chat colors** (`#21252b`) — classic cool charcoal palette.

### Light
- **Latte + chat colors** (`#eff1f5`) — Catppuccin Latte light palette.
- **One Light + chat colors** (`#fafafa`) — crisp neutral light palette.
- **Monokai Light + chat colors** (`#f7f5f8`) — warm-tinted light palette with magenta/green accents.

## Usage note

Disable **Settings → Appearance → Chat → Match terminal interface**. When that option is enabled, Orca overrides `--chat-*` and `--text-link` tokens with `initial`.

> Fenced ```` ```diff ```` blocks inside chat messages use Orca's built-in `dark-plus` / `light-plus` syntax themes. The `--diff-added*` and `--diff-removed*` colors apply to diff cards, Source Control, and diff viewers.

## Install

Install from Git URL in Orca:

```sh
orca plugin install https://github.com/thanthanhan93/orca-chat-colors-theme.git
```

## Develop

```sh
orca plugin validate .
orca plugin dev watch .
```

## License

MIT
