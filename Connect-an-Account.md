Connecting an Account lets Pond import what you've saved on a site. You sign in on the site in your own browser, and the [Browser Extension](Browser-Extension) hands that session to Pond. Your password never goes to Pond, and your session stays on your computer.

## Set it up

1. Install the [Browser Extension](Browser-Extension) in the browser you sign in with.
2. In Pond, open **Sources**, click **New**, choose **New Source**, and pick the site.
3. Pond opens the site's sign-in page in your browser. Sign in there.
4. Pond finishes the connection on its own and says **{Site} is connected**.
5. For sites with choices, Pond opens **Filters** next. Pick what to import, then click **Start Import**. Nothing syncs until you do.

### Bluesky

Bluesky connects with your handle, such as `you.bsky.social`, and no sign-in. Pond reads your public likes. Bookmarks are private, so to import those, open **Filters** and sign in to bsky.app.

### mymind

mymind connects with an access key. Click **Open mymind Extensions** to make one, then paste its **Key ID** and **Key Secret** and click **Connect**. Pond imports cards you save after you connect. For older cards, use **Import mymind Export** or [Import from Other Apps](Import-from-Other-Apps).

## Sign in again

When a site signs you out, the source shows **Expired** and Pond shows **{Site} needs a sign-in**. Open the source's **Connection** page and choose **Sign In Again**. For mymind, choose **Reconnect** to replace the key. Your import start date stays the same.

## Disconnect

Open **Connection** and choose **Disconnect**. Pond signs out and stops syncing. Saves already in your library stay.

## FAQ

<details>
<summary><strong>"Pond hasn't heard from its extension yet"</strong></summary>

Open the extension in the browser you signed in with, and check it can reach Pond. If you use more than one browser profile, install the extension in the profile you sign in with.

</details>

<details>
<summary><strong>"Signed out of {Site}"</strong></summary>

The extension found a browser profile that isn't signed in to the site. Sign in there, or add the extension to the profile you use.

</details>

<details>
<summary><strong>Can I connect more than one account on the same site?</strong></summary>

Yes. Add each one with **New Source**. Give them a nickname under **General** to tell them apart.

</details>

<details>
<summary><strong>Does connecting sign me out in my browser?</strong></summary>

No. Pond copies the session into its own storage. You stay signed in in your browser.

</details>
