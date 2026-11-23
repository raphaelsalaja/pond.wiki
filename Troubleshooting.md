Fixes for the problems people hit most, grouped by where they show up. If yours isn't here, [report a bug](#report-a-bug).

## Install and updates

<details>
<summary><strong>Windows says "Windows protected your PC"</strong></summary>

The installer isn't code-signed yet. Choose **More info**, then **Run anyway**. See [Install Pond](Install-Pond).

</details>

<details>
<summary><strong>The AppImage won't start on Ubuntu</strong></summary>

Ubuntu 23.10 and later restrict the sandbox the AppImage needs. Install the `.deb` instead, or run the AppImage with `--no-sandbox`.

</details>

<details>
<summary><strong>Pond didn't update</strong></summary>

Updates install when Pond quits. Click the Pond logo at the bottom of the sidebar and choose **Check for Updates**, or check that **Automatic Updates** is on in [Preferences](Preferences#updates).

</details>

## Saving

<details>
<summary><strong>The extension says it can't reach Pond</strong></summary>

Open Pond, then try again. Pond must have opened at least once since you installed it. See [Browser Extension](Browser-Extension).

</details>

<details>
<summary><strong>A link saved without the full page</strong></summary>

Check **Archive Web Pages Automatically** in [Storage](Storage#web-pages).

</details>

<details>
<summary><strong>A Save is stuck downloading</strong></summary>

Open [Downloads](Downloads) with **G then D** to see its status. **Downloads** in [Library Health](Library-Health) lists stopped downloads, with **Retry** and **Retry All**.

</details>

## Sources

<details>
<summary><strong>A Source says Expired</strong></summary>

The site signed Pond out. Click **Sign In Again** on the Source. See [Connect an Account](Connect-an-Account#sign-in-again).

</details>

<details>
<summary><strong>New posts aren't coming in</strong></summary>

Pond fetches on a schedule, every 12 hours by default. Click **Fetch All** to fetch now, and check your [Fetch Schedule](Fetch-Schedule). Closing the window can stop fetching unless **Keep Running When Closed** is on in [Preferences](Preferences#window).

</details>

<details>
<summary><strong>Some posts were skipped</strong></summary>

A filter on the Source left them out. Loosen it in [Source Filters and Folders](Source-Filters-and-Folders), and the next fetch picks them up.

</details>

## Library

<details>
<summary><strong>Pond says Library Not Found</strong></summary>

The library folder moved, or its drive isn't connected. Reconnect the drive, or open the library from its new place. See [Libraries](Libraries).

</details>

<details>
<summary><strong>Saves are missing after I changed files in Finder</strong></summary>

Choose **Library → Rescan Library** (⇧⌘R). Then run **Check Library** in [Library Health](Library-Health).

</details>

<details>
<summary><strong>Thumbnails are blank or wrong</strong></summary>

Run **Check Library** in [Library Health](Library-Health) and repair **Thumbnails**.

</details>

## Search and Fish

<details>
<summary><strong>Search can't find text I can see in an image</strong></summary>

Turn on **Text in Images** in [Processing](Processing) and give Pond time to read your library.

</details>

<details>
<summary><strong>The fish model picker is empty</strong></summary>

Connect a model in [Providers](Providers). If you hid models, check them again in **Settings → Models**.

</details>

<details>
<summary><strong>A routine didn't run</strong></summary>

Routines run only while Pond is open. See [Routines](Routines).

</details>

## Report a bug

1. Choose **Help → Export Debug Report** and save the file. It holds your app version, system, and the latest [Library Health](Library-Health) check. It leaves out your Saves, file paths, links, passwords, and logs.
2. Choose **Help → Report an Issue** to open [GitHub Issues](https://github.com/raphaelsalaja/pond/issues).
3. Say what you did, what you expected, and what happened. Attach the debug report.

If someone asks for logs, choose **Help → Show Logs in Finder**, or **Show Logs in File Explorer** on Windows and Linux. Check them for anything private before you share.
