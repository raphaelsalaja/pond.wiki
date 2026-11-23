Search and save to Pond from Alfred on macOS. The workflow talks to Pond over its [Local API](Local-API) on `127.0.0.1`, so nothing leaves your Mac.

## Set it up

You need macOS, Alfred 5 with the Powerpack, and Pond running with a library open.

1. In Pond, open **Settings → Local API** and create a token with **Search Saves** and **Add and Edit Saves** access.
2. Build the workflow from a clone of the Pond repository, then double-click `apps/alfred/dist/Pond.alfredworkflow` to install it:

   ```bash
   pnpm --filter @pond/alfred pack:workflow
   ```

3. Paste the token into **Pond Token** in the workflow's configuration.

## Use it

| Keyword | What it does |
| --- | --- |
| `pond <query>` | Searches your Saves. With no query, it shows what you saved last |
| `psave <url>` | Saves a link and shows a notification. Also a Universal Action on links |

In `pond` results, ↵ opens the link, ⌘↵ opens the Save in Pond, and ⌥↵ copies the link. Saves without a web link open in Pond.

## FAQ

<details>
<summary><strong>"The token can't search" or "The token can't save"</strong></summary>

The token is missing an access. Create one in **Settings → Local API** with both **Search Saves** and **Add and Edit Saves**, and paste it into the workflow.

</details>

<details>
<summary><strong>How do I remove it?</strong></summary>

Delete the workflow in Alfred, then revoke its token in **Settings → Local API**.

</details>
