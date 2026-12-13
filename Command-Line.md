The `pond` command searches, saves, and organizes your library from a terminal, a script, or a local agent. It talks to Pond through the [Local API](Local-API) and opens Pond if it isn't running.

## Set it up

1. The `pond` command isn't on npm yet. It comes in the next release. Until then, install it from the repository:

   ```bash
   git clone https://github.com/raphaelsalaja/pond.git && cd pond
   pnpm install
   cd packages/cli
   pnpm build && pnpm pack
   npm install --global ./pond-cli-*.tgz
   ```

2. Copy the token from **Settings → Preferences → Integrations → Raycast**, or make one in **Settings → Local API**.
3. Authorize the command and check it can reach Pond:

   ```bash
   pond auth authorize --token <token>
   pond doctor
   ```

## Use it

```bash
pond saves search typography --md
pond saves get <id> --json
pond download https://example.com
pond folders list --table
```

Pipe in a list of links, one per line, to save them all:

```bash
printf '%s\n' https://example.com https://example.org | pond download --stdin
```

Run `pond help` or `pond <command> --help` for every command. Commands cover saves, folders, tags, sources, downloads, conversions, duplicates, views, import, export, and Trash.

## Good to know

- Data goes to stdout and progress to stderr. Add `--json` or `--md` to get output a script or agent can read.
- Commands that delete or change a lot show a preview first. In a script, pass `--yes` to confirm.

## FAQ

<details>
<summary><strong>pond doctor can't connect</strong></summary>

Open Pond, then run `pond auth authorize --token <token>` again with a fresh token.

</details>
