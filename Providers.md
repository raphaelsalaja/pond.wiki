Providers connect the models your [fish](Fish) use. Pond doesn't bundle a chat model or run one in the cloud. Use your own API key, a model server you run, or a Codex or Claude Code subscription signed in on your computer.

## Set it up

1. Open **Settings → Providers**.
2. Click **Add Provider** and pick one.
3. Paste your API key and click **Save API Key**, or click **Connect** for a local provider or subscription.

The provider shows **Connected**. Turn it off with its switch, or remove it.

## Which providers

| Kind | Providers |
| --- | --- |
| Cloud Providers | Anthropic, OpenAI, Google, xAI, Azure, Mistral, Groq, Cohere, Together, Fireworks, DeepInfra, Cerebras, Perplexity, Baseten, DeepSeek, OpenCode Go, OpenRouter |
| Local Providers | Apple Intelligence on a Mac, Ollama, LM Studio |
| Subscriptions | Codex, Claude Code |

### Local providers

Ollama and LM Studio connect to the server on your computer. Change **API Base URL** if yours runs somewhere else:

| Provider | Default address |
| --- | --- |
| Ollama | `http://127.0.0.1:11434/v1` |
| LM Studio | `http://127.0.0.1:1234/v1` |

Apple Intelligence uses the model built into macOS, so nothing leaves your Mac. It can search and read your library, but it can't propose changes.

### Subscriptions

Sign in to the tool's own command line first, then click **Connect**. Run the line for your subscription:

```bash
codex login
claude auth login
```

Requests count against your plan. Text and library tools work. For image and file attachments, use a provider that can see images.

## Models

**Settings → Models** lists every model your providers offer, with its price per million input and output tokens and its context size. Uncheck a model to hide it from model pickers.

## Personalization

**Settings → Personalization** gives every fish context about you:

| Setting | What it does |
| --- | --- |
| About You | Your interests, work, or context you want your fish to know |
| Response Instructions | Your preferred tone, language, and level of detail |

Leave either empty to add nothing.

## FAQ

<details>
<summary><strong>Where does Pond keep my API keys?</strong></summary>

On your computer, encrypted with your system's secure storage. Pond never uploads them.

</details>

<details>
<summary><strong>Does Pond read my Codex or Claude Code sign-in?</strong></summary>

No. Pond runs the official tool on your computer and never reads or copies its tokens. Codex needs a ChatGPT sign-in saved to a file, and on Windows that takes Developer Mode. If Codex keeps its sign-in in your system keychain, Pond shows you how to make a file-based one. The tool's own tools, MCP servers, and customizations stay off while Pond uses it.

</details>

<details>
<summary><strong>Does removing Codex or Claude Code sign me out?</strong></summary>

No. It disconnects Pond only. Sign out in the tool itself.

</details>

<details>
<summary><strong>The model picker is empty</strong></summary>

Connect a provider first. If you hid models in **Settings → Models**, check them again.

</details>
