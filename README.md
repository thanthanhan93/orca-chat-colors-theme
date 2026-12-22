# Chat Colors for Orca

![Chat Colors theme preview](images/cover.png)

Two Orca application themes with distinct, accessible colors for agent chats:

- **Monokai Pro + chat colors** (dark) — warm charcoal base (`#2d2a2e`) inspired by Monokai Pro and `better-markdown-preview`, with deep code blocks (`#18161a`), a cool teal user message bubble (`#1f4557`), crisp green/red diff tints, and matching TextMate `tokenColors`.
- **Latte + chat colors** (light) — Catppuccin Latte base (`#eff1f5`) with purple bold (`#8839ef`), crimson inline code (`#b8103a`), and blue links (`#1a5ad9`).

## Usage note

Disable **Settings → Appearance → Chat → Match terminal interface**. When that option is enabled, Orca overrides `--chat-*` and `--text-link` tokens with `initial`.

> Fenced ```` ```diff ```` blocks inside chat messages use Orca's built-in `dark-plus` / `light-plus` syntax themes. The `--diff-added*` and `--diff-removed*` colors apply to diff cards, Source Control, and diff viewers.

## Dark chat tokens

| Token | Value | Role |
| --- | --- | --- |
| `--background` | `#2d2a2e` | Main app background |
| `--chat-user-message` | `#1f4557` | User message bubble |
| `--chat-bold-foreground` | `#ffd866` | Bold text |
| `--chat-muted-foreground` | `#c4c0ca` | Muted chat text |
| `--chat-inline-code` | `#472a35` | Inline code background |
| `--chat-inline-code-foreground` | `#ff7597` | Inline code text |
| `--chat-inline-code-border` | `rgba(255, 97, 136, 0.42)` | Inline code border |
| `--chat-code-block` | `#18161a` | Code block background |
| `--chat-selection` | `#2b5561` | Selection background |
| `--chat-selection-foreground` | `#ffffff` | Selection text |
| `--text-link` | `#78dce8` | Link base color |
| `--diff-added` | `#a9dc76` | Added diff text |
| `--diff-removed` | `#ff7597` | Removed diff text |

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
