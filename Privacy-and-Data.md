Pond is local-first. Your library, search index, and settings live on your computer. There's no Pond account, no Pond cloud, and no usage tracking. Read the full [privacy policy](https://github.com/raphaelsalaja/pond/blob/main/docs/privacy.md).

## What stays on your computer

| What | Where |
| --- | --- |
| Your library | `~/Pond/My Pond.pond` on a Mac, `C:\Users\<you>\Pond\My Pond.pond` on Windows, or wherever you put it |
| Search index and library settings | Inside the library folder |
| App settings and logs | `~/Library/Application Support/pond` on a Mac, `%APPDATA%\Pond` on Windows |
| API keys and tokens | Your system's secure storage: Keychain on a Mac, DPAPI on Windows |
| Your fish and their chats | Inside the library folder |

The browser extension talks to Pond on your computer directly. Nothing passes through a Pond server, because there isn't one.

## What leaves your computer

Pond only reaches the network for things you ask it to do:

| When | Where it goes |
| --- | --- |
| You save a link or fetch a [Source](Sources) | The site you're saving from, signed in with your own browser session |
| You turn on a [Processing](Processing) detail | A one-time model download. After that, processing runs offline |
| A [fish](Fish) answers with a cloud provider | That provider, with what the fish reads to answer you. Local providers stay on your computer |
| Pond checks for updates | GitHub Releases |
| You choose **Search by Image** with an outside site | That site, with the image |

## FAQ

<details>
<summary><strong>Does Pond store my passwords for other sites?</strong></summary>

No. Most [Sources](Connect-an-Account) use the session from your own browser. Keys you paste for sites like mymind stay in your system's secure storage.

</details>

<details>
<summary><strong>How do I delete everything?</strong></summary>

Quit Pond and delete the library folder and the app settings folder listed above. Then remove the app.

</details>
