Pond checks your [Sources](Sources) and [Watches](Watches) for new Saves on a schedule you set. By default that's every 12 hours, while Pond is open. You can also fetch any source by hand.

## Settings

Open **Settings → Schedule**:

| Setting | What it does | Default |
| --- | --- | --- |
| Fetch on Launch | Checks every unpaused source once each time Pond opens | Off |
| Use a Schedule | Fetches automatically at the times you choose. Set a start date, how often, a time, and which days | On, every 12 hours |

Each source can follow that schedule or its own. Open the source's **Schedule** page:

| Setting | What it does | Default |
| --- | --- | --- |
| Automatic Fetching | Off fetches this source only when you ask | On |
| Fetch Interval | **Default** follows Settings. Or choose from **Every Hour** to **Every Week** | Default |

## Fetch by hand

**Fetch All** on the Sources page checks every source now. A source's **Schedule** page has more:

| Command | What it does |
| --- | --- |
| **Fetch New Saves** | Checks for posts saved since the last fetch |
| **Fetch Older Saves** | Walks your whole history instead of stopping early |
| **Fetch Save Details** | Reads text, authors, and dates again for every Save from this source |
| **Fetch Original Media** | Deletes the media on every Save from this source and downloads it again. Pond asks first |

## How Pond paces itself

Pond spaces out requests to each site, slows down when a site asks it to, and stops when a site shows a check like a captcha. A source that's slowing down shows **Paused**, and one that needs you shows **Expired**. If a site warns you about automated activity, turn off **Use a Schedule** and fetch less often.

## FAQ

<details>
<summary><strong>Does Pond fetch while it's closed?</strong></summary>

No. Fetching runs while Pond is open, including in the background with **Keep Running When Closed** or **Launch in Background** in [Preferences](Preferences).

</details>

<details>
<summary><strong>Fetch Older Saves brought back things I deleted</strong></summary>

It walks everything you've saved on the site, so it can import Saves you deleted in Pond. Normal and scheduled fetches skip them.

</details>
