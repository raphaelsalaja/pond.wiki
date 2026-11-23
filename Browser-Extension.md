The Pond extension saves pages, links, images, videos, and screenshots from your browser into the library you have open. It talks to Pond on your computer through the browser's native messaging, so Pond needs to be running. Nothing passes through a Pond server.

## Why use it

Most of what you save starts in a browser tab. The extension saves it in one click, or with the site's own buttons on sites like X and Instagram. [Connecting an Account](Connect-an-Account) in Sources also needs it, because that's how Pond receives your signed-in session.

## Set it up

1. Install the extension for your browser:
   - [Chrome Web Store](https://chromewebstore.google.com/detail/ghigndnldiagchoaifgndleogpkendbc) for Chrome, Arc, Brave, and Edge
   - [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/desktop%40pond.so/) for Firefox and Zen
   - Safari 18 or later on macOS: the extension comes with Pond. Turn it on in Safari Settings → Extensions.
2. Open Pond once so the extension can find it.

In Pond, click the Pond logo in the sidebar to open the Help menu, and choose **Browser Extension** to see all three.

## Use it

Click the Pond icon in the toolbar to open the panel:

| Command | Shortcut |
| --- | --- |
| **Save Page** | ⌥⇧S |
| **Save Images** | ⌥⇧I |
| **Capture Region** | ⌥⇧R |
| **Capture Visible Area** | None |
| **Capture Full Page** | None |

⌥⇧P opens the panel. Your browser lets you change these in its extension shortcuts page.

Right-click a page, link, image, or video for **Save Page**, **Save Link**, **Save Image**, **Save Video**, and the capture commands. Hold ⌥ while you right-click an image or link to save it without the menu.

On supported sites, saving a post with the site's own button saves it to Pond too, such as bookmarking a post on X. Each site has a switch under **Sources** in the extension's settings.

When **Ask Where to Save** is on, a card asks for a name, description, rating, tags, folders, and fish before saving. Press ⌘Return to save.

New Saves from the extension go to the [Inbox](Inbox) unless you turn off **Captures** in Settings → Library.

## Settings

In Pond, open **Settings → Browser Extension**. Every browser with the extension picks up changes the next time you open it or save.

| Setting | What it does | Default |
| --- | --- | --- |
| Toolbar Button | **Open Panel**, or **Save Page** to save the page without the panel | Open Panel |
| Theme | **Match Library**, **System**, **Light**, or **Dark** | Match Library |
| Show Confirmations | Shows a notice on the page after saving. Off flashes a badge instead | On |
| Ask Where to Save | Asks for a name, rating, tags, and folders | On |
| Alt-Right-Click to Save | Saves an image or link when you right-click it holding ⌥ | On |
| Screenshot Format | PNG keeps text sharp, and JPEG is smaller | PNG |
| Full Resolution | Saves every pixel on a high-density display | On |
| Sources | A switch for each supported site, plus **Include Likes** where it applies | On |

## FAQ

<details>
<summary><strong>It says "Pond isn't running"</strong></summary>

Open Pond on your computer with a library open, then try again. If it still can't connect, open Pond once more so it can register with your browser, and restart the browser.

</details>

<details>
<summary><strong>Which other browsers work?</strong></summary>

Pond registers its connection for Chromium browsers beyond the store list, such as Vivaldi and Dia, and for Snap and Flatpak browsers on Linux. Install the Chrome Web Store version in those.

</details>

<details>
<summary><strong>What if I save something that's already in Pond?</strong></summary>

The notice says **Already in Pond**. Click **Open** on it to go to the Save you have.

</details>

<details>
<summary><strong>Safari doesn't show the extension</strong></summary>

Open Safari Settings → Extensions and turn on Pond. It needs Safari 18 or later. A build you made yourself also needs **Allow Unsigned Extensions** in Safari's Developer settings.

</details>
