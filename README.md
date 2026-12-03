# Hinno

<p align="center"><img src="assets/penguin.gif" alt="A small penguin" width="320"></p>

- Check out [smaller-avatars](https://github.com/HinnoNguyen/smaller-avatars) (used by this theme)

Rounded [system24](https://github.com/refact0r/system24) panels in deep navy, with the Monaspace font, smaller text and an optional background picture. Everything is tinted from one base color.

![Hinno theme preview](assets/preview.jpg)

> **Classic Discord only.** Hinno is a CSS theme for the regular desktop app with [Vencord](https://vencord.dev). It does not work in **Discord Phoenix**, the new Rust desktop client: Phoenix doesn't draw its interface with CSS, so no CSS theme can style it.

## Features

- system24's separated, labelled panels (nav, channels, chat, members, user, input), but with rounded corners.
- One base color (`#212430` by default). Every shade of panels, menus and inputs is mixed from it.
- Optional background picture behind the whole app, showing through see-through panels.
- [Monaspace](https://monaspace.githubnext.com) fonts: pick Neon, Argon, Xenon, Radon or Krypton, or go back to Discord's own font.
- Smaller text, with separate sizes for chat messages, the left column and profile bios.
- Chat avatars shrink together with the text, using [smaller-avatars](https://github.com/HinnoNguyen/smaller-avatars).
- A wider search bar, smaller panel labels and Discord's own loading screen.

## Screenshots

Direct messages, with the background picture showing between the panels (the conversation is blurred for privacy):

![Hinno theme: direct messages](assets/preview-dms.jpg)

## Install

1. Download [`Hinno.theme.css`](Hinno.theme.css).
2. In Vencord, open Settings → Themes → *Open Themes Folder* and put the file there.
3. Enable **Hinno** in the Themes tab.

Don't enable system24 at the same time. Hinno already loads it.

## Settings

Open `Hinno.theme.css` in a text editor. All settings are at the top, each with a short explanation. The ones you'll most likely want:

| Variable | Default | Description |
| --- | --- | --- |
| `--hinno-color` | `#212430` | Base color. Every shade follows it. |
| `--hinno-accent` | `#89b4fa` | Links, mentions, selected items, panel border on hover. |
| `--hinno-background` | `none` | Background picture, e.g. `url(https://i.imgur.com/...)`. |
| `--hinno-background-opacity` | `0.4` | How strongly the picture shows. |
| `--hinno-panel-opacity` | `65%` | How much the panels cover the picture. `100%` = solid. |
| `--hinno-font` | `"Monaspace Argon"` | Interface font. |
| `--hinno-font-size` | `13px` | Base text size. Discord's is `16px`. |
| `--hinno-chat-font-size` | `14px` | Chat message text size. |
| `--hinno-radius` | `14px` | Panel corner roundness. `0px` = square like system24. |

After saving, press Ctrl+R in Discord to see the change.

If Discord feels slow, set `--hinno-background` to `none` and `--hinno-panel-opacity` to `100%`.

## Credits

- Layout: [system24](https://github.com/refact0r/system24) by refact0r, built on [midnight-discord](https://github.com/refact0r/midnight-discord), also by refact0r.
- Avatars: [smaller-avatars](https://github.com/HinnoNguyen/smaller-avatars).
- Font: [Monaspace](https://monaspace.githubnext.com) by GitHub Next (SIL Open Font License), served by jsDelivr.
- Background art in the screenshots: by [kazari_tayu](https://x.com/kazari_tayu/status/1684955355540037632). The artwork is not included in this repository, and all rights belong to the artist.

## License

[MIT](LICENSE). This covers the CSS in this repository only, not the artwork above.
