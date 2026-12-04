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
    <td><a href="https://github.com/user-attachments/assets/05f1cea9-4ced-4ea7-80b3-8b78ba4bc033"><img width="400" alt="Home" src="https://github.com/user-attachments/assets/05f1cea9-4ced-4ea7-80b3-8b78ba4bc033" /></a></td>
    <td><a href="https://github.com/user-attachments/assets/8e1c1657-f9f4-4a37-97d4-0f6a88c34b27"><img width="400" alt="Library" src="https://github.com/user-attachments/assets/8e1c1657-f9f4-4a37-97d4-0f6a88c34b27" /></a></td>
    <td><a href="https://github.com/user-attachments/assets/abef6826-deb7-4c18-bae4-290775f6f801"><img width="400" alt="Anime Entry" src="https://github.com/user-attachments/assets/abef6826-deb7-4c18-bae4-290775f6f801" /></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/user-attachments/assets/db8e716c-ffbd-4917-b6f6-94652a39faf7"><img width="400" alt="Episodes" src="https://github.com/user-attachments/assets/db8e716c-ffbd-4917-b6f6-94652a39faf7" /></a></td>
    <td><a href="https://github.com/user-attachments/assets/b0767772-ac1b-464d-91ac-0781dcd07f4b"><img width="400" alt="Torrents" src="https://github.com/user-attachments/assets/b0767772-ac1b-464d-91ac-0781dcd07f4b" /></a></td>
    <td><a href="https://github.com/user-attachments/assets/bd847ae5-a37c-4b8d-9e84-bdee4ead3d6c"><img width="400" alt="Schedule" src="https://github.com/user-attachments/assets/bd847ae5-a37c-4b8d-9e84-bdee4ead3d6c" /></a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/user-attachments/assets/512fa7fa-3df8-4b38-a4b0-e74204afffc6"><img width="400" alt="Settings" src="https://github.com/user-attachments/assets/512fa7fa-3df8-4b38-a4b0-e74204afffc6" /></a></td>
    <td></td>
    <td></td>
  </tr>
</table>

## Installation

1. Open Seanime in your browser or Seanime Denshi.
2. Go to **Settings > User Interface > CSS > Custom CSS**.
3. Copy the entire contents of [`seanime-light-theme-override.css`](seanime-light-theme-override.css) and paste it into the Custom CSS text area.
4. Save settings -- the light theme applies instantly.

## Reporting Issues

If you encounter a bug or visual glitch, please [open an issue](https://github.com/ahmed/Seanime-Light-Mode/issues/new?template=bug_report.md) on GitHub. Include your Seanime version (found in Settings > About) and a screenshot of the problem so it can be resolved quickly.

## License

[CC0-1.0](LICENSE)
