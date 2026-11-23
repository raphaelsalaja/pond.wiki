The Model Context Protocol (MCP) works in two directions. Apps like Cursor, Claude, and Codex can search your library through Pond. And your [fish](Fish) can call tools from MCP servers you run. Everything runs on your computer. Pond doesn't host a public MCP address.

## Connect an app to Pond

1. Open **Settings → Model Context Protocol**.
2. Under **Agents**, pick your app: Claude Code, Cursor, OpenAI Codex, Gemini CLI, Claude Desktop, VS Code, or Other.
3. Follow its steps. Cursor and VS Code have an **Add to Cursor** or **Add to VS Code** button. Command-line apps get a line to paste in your terminal.

For Claude Code, the line looks like this on a Mac:

```bash
claude mcp add --scope user pond -- /Applications/Pond.app/Contents/MacOS/Pond --mcp
```

To add Pond by hand, put this in your app's MCP config:

```json
{
  "mcpServers": {
    "pond": {
      "command": "/Applications/Pond.app/Contents/MacOS/Pond",
      "args": ["--mcp"]
    }
  }
}
```

On Windows the command is the installed `Pond.exe`, by default in `C:\Users\<you>\AppData\Local\Programs\Pond\`.

## Choose what apps can do

| Setting | What it lets connected apps do | Default |
| --- | --- | --- |
| Search Saves | Search and read your Saves and folders | On |
| Open in Pond | Open a Save or filter your library in Pond | On |
| Export Files | Export converted copies and compress images | On |

## Tools for Fish

Give your fish tools from MCP servers you run.

1. Under **Tools for Fish**, click **Add Server**.
2. Name it, then choose **Command** and fill in **Command**, **Arguments** (one per line), and an optional **Working Folder**. Or choose **URL** and paste its address.
3. Add any **Secrets** it needs. Pond keeps them in your keychain and passes them to commands as environment variables, or to URLs as headers.
4. Click **Test Connection**, then **Tools** to choose each tool's access: **Ask First**, **Run Without Review**, or **Off**.

A server connects when a fish needs it.

## FAQ

<details>
<summary><strong>The app can't find Pond</strong></summary>

Check the command path in your config matches where Pond is installed. On a Mac, that's usually `/Applications/Pond.app`.

</details>

<details>
<summary><strong>Does the app need a token?</strong></summary>

No. Pond runs as a local server only for apps on your computer, and the switches above control what they can do.

</details>
