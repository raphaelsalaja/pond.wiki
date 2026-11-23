Move what you've collected elsewhere into Pond: an Eagle library, a mymind export, browser bookmarks, or the data export a site like X or Instagram gives you. Pond reads the files on your computer and adds each item as a Save.

## Use it

Choose **File → Import**, or click **New** in the library toolbar and open **Import**:

| Command | What to choose |
| --- | --- |
| **Import Eagle Library** | An Eagle library folder. Pond keeps its folder tree and thumbnails |
| **Import mymind** | Your mymind export folder, from mymind's **Export my mind**. It holds a `cards.csv` file |
| **Import Bookmarks** | A bookmarks HTML export from any browser, or a Chromium `Bookmarks` file |
| **Import Data Export** | The archive from X, Instagram, TikTok, Reddit, or Google Takeout. A zip, or on macOS the unzipped folder too |
| **Import Pond Package** | A package exported from another Pond library |

The **New** menu has a few more:

- **Import Eagle Package**
- **Import Legacy Library**: exports from ArtStation, Huaban, Pixave, and Inboard

## Data exports

Pond works out which site an export came from by the files inside, so **Import Data Export** covers all of them. It reads only these files and never opens the media in the archive.

| Site | Files Pond reads | What imports |
| --- | --- | --- |
| X | `data/like.js`, `data/like-part1.js`, and later parts | Liked posts, without dates |
| Instagram | `saved_posts.json`, `saved_collections.json`, `liked_posts.json` | Saved and liked posts and reels, with the date you saved or liked them |
| TikTok | `user_data_tiktok.json` or `user_data.json` | Favorite Videos as saved, and your Like List as liked, with dates |
| YouTube (Google Takeout) | `YouTube and YouTube Music/playlists/*.csv` | Each playlist as a folder of saved videos, and Liked videos as liked, with dates |
| Reddit | `saved_posts.csv`, `post_votes.csv` | Saved posts, and upvoted posts as liked, without dates |

X leaves bookmarks out of its archive, so [connect your X Account](Connect-an-Account) to sync them. Reddit saved comments are skipped. Dates and folders apply only to Saves this import creates.

Each Save then captures through its [Source](Sources) like a pasted link. Instagram and TikTok Saves finish capturing once you connect an Account for that site.

## Eagle libraries

Choose the unpacked Eagle `.library` folder. Pond keeps:

- Every visible original and attachment, under Eagle's file names
- Eagle's `{filename}_thumbnail.png` thumbnails, separate from the originals
- Title, source URL, annotation, tags, width, and height
- The folder tree, with each folder's Saves, color, and order

Pond skips deleted items and password-protected folders, since Eagle doesn't share those until you unlock them. When it finishes, Pond reports how many items it imported, skipped, and couldn't import. See [Supported File Formats](Supported-File-Formats) for how Pond previews each kind of file.

## Why use it

Importing once brings everything across. To keep pulling in new saves from a site as you make them, connect it as a [Source](Sources) instead, or as well.

## Settings

Imported Saves stay out of the [Inbox](Inbox) so a large import doesn't bury it. To send them there, turn on **Imports** in **Settings → Library**.

## FAQ

<details>
<summary><strong>What's the difference between Import mymind and connecting mymind?</strong></summary>

**Import mymind** reads an export, so it brings in everything you had. A connected mymind [Source](Connect-an-Account#mymind) only imports cards you save after you connect. Use both to get your history and keep up.

</details>

<details>
<summary><strong>Does importing an Eagle library change it?</strong></summary>

No. Pond copies what it needs into your Pond library and leaves the Eagle library as it was.

</details>

<details>
<summary><strong>Will importing the same Eagle library twice make duplicates?</strong></summary>

No. Pond remembers each Eagle item's id and skips the ones it already has.

</details>

<details>
<summary><strong>Should I import an Eagle library or an Eagle package?</strong></summary>

The library, to move everything. An Eagle package holds only the items you picked and leaves out tag groups. Use **Import Eagle Package** when you want only those items.

</details>

<details>
<summary><strong>Can I export back out?</strong></summary>

Yes. **File → Export** has **Export Files**, **Export Converted Files**, **Export Eagle Package**, **Export Pond Package**, and **Export to CSV**.

</details>
