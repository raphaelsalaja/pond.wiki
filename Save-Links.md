A `pond://save` link saves a web page to Pond from anywhere that can open a link: Apple Shortcuts, a launcher, a script, or a bookmarklet. Pond saves in the background and shows a notification, without opening a window.

## Use it

```text
pond://save?url=https%3A%2F%2Fexample.com&tags=posters,type
```

| Parameter | Required | Meaning |
| --- | --- | --- |
| `url` | Yes | The page to save, URL-encoded. Pond accepts only `http` and `https` links |
| `tags` | No | Comma-separated tag names |
| `folder` | No | A folder id. Right-click a folder, choose **Copy Folder Link**, and use the part between `pond://folder/` and `?` |

Pond must be running with a library open.

## Save from the Share menu on Mac

1. Create a shortcut in Shortcuts and turn on **Show in Share Sheet**. Set it to receive **URLs**.
2. Add **URL Encode** with **Shortcut Input**.
3. Add **Text** with `pond://save?url=` followed by the **URL Encoded Text** variable.
4. Add **Open URLs** with that text.

## Save the front Safari tab

1. Add **Get Current URL from Safari**.
2. Add **URL Encode**, **Text**, and **Open URLs** as above.
3. Give the shortcut a keyboard shortcut in its details.

## Save with tags or into a folder

Add `&tags=` or `&folder=` to the end of the text:

```text
pond://save?url=<URL Encoded Text>&tags=reading&folder=01J8Z3
```

## Other Pond links

| Link | Opens |
| --- | --- |
| `pond://inbox` | The [Inbox](Inbox) |
| `pond://folder/<id>` | A folder, from **Copy Folder Link** |
| `pond://item/<id>` | One Save |
| `pond://view/<id>` | A saved view or smart folder |
| `pond://search?q=<query>` | The library with that search |
| `pond://settings/<page>` | A Settings page, such as `pond://settings/storage` |

## FAQ

<details>
<summary><strong>Nothing happens when I open the link</strong></summary>

Check that Pond is running with a library open and that the `url` is encoded. Pond accepts up to 20 saves a minute from links, so a site you allowed to open `pond://` can't flood your library.

</details>

<details>
<summary><strong>Do Saves from links go to the Inbox?</strong></summary>

Yes, when **Captures** is on in **Settings → Library**. It's on by default.

</details>
