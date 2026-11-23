Library Health checks your files, previews, and downloads, and tells you what needs fixing. It changes nothing until you choose a repair. Open **Settings → Library Health**, or choose **Library Health** from the **New** menu's **Library** submenu.

## Check your library

Click **Check Library**. Pond reads every file, so it can take a while on a large library. You can cancel and keep the last results.

Each area shows **Healthy**, **Needs Repair**, or **Not Checked**:

| Area | What Pond checks |
| --- | --- |
| Original Files | Each original file matches its saved size and checksum |
| Save Records | Each Save's stored record can be read and matches the library index |
| Library Index | Every Save folder on disk is in the index, and every indexed Save has a folder |
| File Names | File names every computer can store |
| Thumbnails | Thumbnails that are missing, damaged, or out of date |
| Video Posters | A poster image for each video |
| On-Device Processing | [Processing](Processing) that stopped before it finished |
| Downloads | Saves still downloading, waiting, or stopped |

## Fix problems

Click an area to see the Saves it affects and what Pond found. Each one names its **Next Step**:

- **Repair** or **Retry** fixes it from this page.
- **Rescan Library** adds missing folders back to the index.
- Some problems need you to fix them outside Pond, like restoring a folder from a [backup](Backups). Pond says so.

## Debug report

**Export Debug Report** saves a report of the latest check, with counts and Save IDs but no titles or file paths. Attach it when you [report a bug](Troubleshooting#report-a-bug).

## FAQ

<details>
<summary><strong>A Save's folder is gone from disk</strong></summary>

Restore the folder from a backup, or move the Save to Trash.

</details>

<details>
<summary><strong>Thumbnails look wrong or blank</strong></summary>

Check the library, then repair **Thumbnails**. You can also choose **Repair Library → Repair Thumbnails** from the **Library** submenu of the **New** menu.

</details>
