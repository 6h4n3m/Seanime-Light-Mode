# Seanime Light Mode

A custom CSS override that brings a full light theme to [Seanime Denshi](https://github.com/5rahim/seanime) (Web UI). It remaps all of Seanime's dark-mode-only color tokens, surfaces, and component styles to clean light equivalents without touching the underlying app code.

## Features

- Warm cream/paper light-mode color scheme designed to minimize glare and eye strain
- Overrides for all major UI components: buttons, badges, alerts, inputs, selects, switches, modals, drawers, context menus, tabs, and more
- Media entry headers, episode cards, media card hover popups, and torrent search rows (including hover and selection states) styled for light backgrounds
- Media player and manga reader stay dark where appropriate, while code blocks and editors match the warm paper palette
- Calendar, date picker, and popover surfaces fully themed
- Works with Seanime's built-in Custom CSS setting -- no extensions or forks required

## Gallery

<table>
  <tr>
    <td><a href="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/home.png"><img width="400" alt="Home" src="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/home.png" /></a></td>
    <td><a href="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/discover.png"><img width="400" alt="Discover" src="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/discover.png" /></a></td>
    <td><a href="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/my-lists.png"><img width="400" alt="My Lists" src="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/my-lists.png" /></a></td>
  </tr>
  <tr>
    <td><a href="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/episodes.png"><img width="400" alt="Anime Entry &amp; Episodes" src="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/episodes.png" /></a></td>
    <td><a href="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/torrent-search.png"><img width="400" alt="Torrent Search" src="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/torrent-search.png" /></a></td>
    <td><a href="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/search.png"><img width="400" alt="Advanced Search" src="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/search.png" /></a></td>
  </tr>
  <tr>
    <td><a href="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/schedule.png"><img width="400" alt="Schedule" src="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/schedule.png" /></a></td>
    <td><a href="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/auto-downloader.png"><img width="400" alt="Auto Downloader" src="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/auto-downloader.png" /></a></td>
    <td><a href="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/settings.png"><img width="400" alt="Settings" src="https://raw.githubusercontent.com/6h4n3m/Seanime-Light-Mode/assets/screenshots/settings.png" /></a></td>
  </tr>
</table>

## Installation

Open Seanime in your browser or Seanime Denshi, go to **Settings > User Interface > CSS > Custom CSS**, and choose one of the methods below before clicking **Save**.

### Option 1: Import via jsDelivr (Recommended)

Paste the `@import` rules below (omit the second line if you don't want the optional typography override):

```css
@import url("https://cdn.jsdelivr.net/gh/6h4n3m/Seanime-Light-Mode@2/seanime-light-theme-override.css");
@import url("https://cdn.jsdelivr.net/gh/6h4n3m/Seanime-Light-Mode@2/seanime-typography-override.css");
```

- **Versioning:** `@2` automatically tracks the latest `2.x.x` release. You can also pin an exact release tag (e.g. `@2.0.3`) for immutable caching, or use `@master` for the latest commit.
- **Caching:** Mutable refs (`@2`, `@master`) are cached on jsDelivr for up to ~12 hours. Query strings (like `?v=2`) do **not** bust jsDelivr's CDN cache—change the `@version` tag in the URL or clear it via the [jsDelivr Purge Tool](https://www.jsdelivr.com/tools/purge).

### Option 2: Local Assets via Symlinks (Offline / Live Editing)

Seanime serves its own `assets` directory at `/assets/`, which lets you load the stylesheets directly from a local clone of this repo with zero copy-pasting and instant reloads after edits:

1. Symlink (or copy) the stylesheets into Seanime's `assets` directory (typically `~/.config/Seanime/assets/` on Linux):
   ```bash
   ln -s "/path/to/Seanime-Light-Mode/seanime-light-theme-override.css" ~/.config/Seanime/assets/
   ln -s "/path/to/Seanime-Light-Mode/seanime-typography-override.css" ~/.config/Seanime/assets/
   ```
2. Paste the `@import` rules into Seanime's Custom CSS text area:
   ```css
   @import url("/assets/seanime-light-theme-override.css");
   @import url("/assets/seanime-typography-override.css");
   ```
   *(If you use Seanime Denshi where the page origin differs from the server URL, use the full server URL such as `http://127.0.0.1:43211/assets/...`.)*

### Option 3: Manual Copy & Paste

1. Copy the entire contents of [`seanime-light-theme-override.css`](seanime-light-theme-override.css) and paste it into the Custom CSS text area.
2. *(Optional)* Paste the contents of [`seanime-typography-override.css`](seanime-typography-override.css) directly below it.
3. Save settings -- the light theme applies instantly.

### Typography Override (Optional)

[`seanime-typography-override.css`](seanime-typography-override.css) is an optional companion stylesheet that prioritizes **Literata** for headings, **Ubuntu** for UI text, and **Berkeley Mono Variable** for monospace and code editor surfaces, while preserving Seanime's built-in font stacks as fallbacks.

## Reporting Issues

If you encounter a bug or visual glitch, please [open an issue](https://github.com/6h4n3m/Seanime-Light-Mode/issues/new?template=bug_report.md) on GitHub. Include your Seanime version (found in Settings > About) and a screenshot of the problem so it can be resolved quickly.

## License

[CC0-1.0](LICENSE)
