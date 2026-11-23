Search, save, and organize your library from Raycast on macOS. The extension talks to Pond over its [Local API](Local-API) on your Mac, so nothing leaves your machine.

## Set it up

You need macOS, Raycast, and the latest version of Pond.

1. Install the Pond extension for Raycast. Its source and build steps live in [`apps/raycast`](https://github.com/raphaelsalaja/pond/tree/main/apps/raycast).
2. In Pond, open **Settings → Preferences**, then choose **Copy Token** under **Integrations → Raycast**.
3. Run any Pond command in Raycast and paste the token into **Local API Token**.

Keep Pond running while you use it. **Launch at Login** and **Launch in Background** in [Preferences](Preferences) keep it ready without a window. Leave **Local API URL** at `http://127.0.0.1:41610/api/v2` unless you changed the port.

## Use it

| Command | What it does |
| --- | --- |
| **Search Saves** | Search by keywords, or by meaning with ⌘⇧B. Filter by source, folder, tag, saved view, or Trash |
| **Search Media** | Browse your images and videos as a grid, with Quick Look |
| **Search Tags** | Find a tag and see its Saves |
| **Search Folders** | Find a folder by its full path and see what's inside |
| **Search Saved Views** | Open a saved view or smart folder |
| **Open Random Save** | Rediscover something you saved |
| **Save URL** | Save a link with tags and a folder, then follow Pond as it captures it |
| **Quick Save** | Save without a form, from your selection, browser tab, or clipboard |
| **Save Current Tab** | Save the page open in Safari, Chrome, Arc, Brave, Edge, Chromium, or Vivaldi |
| **Save Clipboard URL** | Save the link on your clipboard |
| **Switch Library** | Switch Pond to one of your recent libraries |
| **Open Library** | Bring Pond to the front |

Each Save in **Search Saves** has actions to open it, Quick Look it with ⌘Y, copy its link or file, edit tags with ⌘T, add it to a folder with ⌘L, write a note with ⌘E, and move it to the Trash with ⌃X.

In Raycast AI, mention `@pond`, as in `@pond find my typography references from Are.na`. Every change asks you first.

## FAQ

<details>
<summary><strong>"Token not accepted"</strong></summary>

Copy the token again from **Settings → Preferences → Integrations → Raycast**. Rotating it in Pond replaces the old one.

</details>

<details>
<summary><strong>Save Current Tab fails</strong></summary>

macOS needs to let Raycast control your browser. Allow it in **System Settings → Privacy & Security → Automation**, or use **Save Clipboard URL**.

</details>

<details>
<summary><strong>"Pond needs an update"</strong></summary>

Install the latest Pond. See [Install Pond](Install-Pond).

</details>

<details>
<summary><strong>Does Raycast AI see my Saves?</strong></summary>

When you use Raycast AI, tool results go to the model you chose in Raycast. That can include titles, notes, and text from your Saves. Searching and saving without AI stays on your Mac.

</details>
