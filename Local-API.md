The Local API lets scripts and apps on your computer read and edit your library over HTTP while Pond is open. [Raycast](Raycast), [Alfred](Alfred), and the [`pond` command](Command-Line) use it. It listens only on your computer, so nothing else on your network can reach it.

```text
http://127.0.0.1:41610/api/v2
```

## Set it up

1. Open **Settings → Local API** and click **New Token**.
2. Name it after the tool that will use it, such as `Alfred workflow`.
3. Choose its **Access**, then copy the token. Pond won't show it again, so treat it like a password.

| Access | What it lets the tool do |
| --- | --- |
| Search Saves | Search and read your Saves, files, and folders |
| Export Files | Export converted copies and compress images |
| Add and Edit Saves | Add Saves, edit tags, folders, notes, and ratings, and use Trash |

Give each tool its own token, so you can revoke one without breaking the others.

## Use it

Send the token as a Bearer header. This reads your library's name and counts:

```bash
curl -H "Authorization: Bearer $POND_TOKEN" \
  http://127.0.0.1:41610/api/v2/library/info
```

This saves a link:

```bash
curl -X POST -H "Authorization: Bearer $POND_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com"}' \
  http://127.0.0.1:41610/api/v2/enqueue
```

For JavaScript and TypeScript, install the [`pond-api`](https://www.npmjs.com/package/pond-api) client. The [full API reference](https://github.com/raphaelsalaja/pond/blob/main/docs/api.md) lists every route.

## The Local API Token

Raycast uses a second token that reaches every route. Copy it from **Settings → Preferences → Integrations → Raycast**. **Rotate Token** replaces it, and tools using the old one stop working until you give them the new one.

## FAQ

<details>
<summary><strong>Requests fail with "unauthorized"</strong></summary>

The token is missing, wrong, or revoked. Make a new one in **Settings → Local API**.

</details>

<details>
<summary><strong>Requests fail with "forbidden"</strong></summary>

The token doesn't have that access. Make a new token with the access the tool needs.

</details>

<details>
<summary><strong>Requests fail to connect</strong></summary>

Pond must be open. The API stops when you quit Pond.

</details>

<details>
<summary><strong>Can I save from Shortcuts without a token?</strong></summary>

Yes. Use a `pond://save` link. See [Save Links](Save-Links).

</details>
