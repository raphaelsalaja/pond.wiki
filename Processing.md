Processing adds details to your Saves on your computer: captions, text read from images, transcripts, and the data behind search by meaning and look-alike matching. Nothing leaves your Mac or PC, and each detail is its own switch.

## Set it up

Open **Settings → Processing**. Turn on the details you want. Pond downloads each model the first time you need it, then works through your library in the background. **Processing Status** at the top of the page shows progress.

First-run setup turns on **Semantic Search** and **Text in Images** for a new library. Everything else starts off.

## Settings

| Setting | What it does | Needs |
| --- | --- | --- |
| Semantic Search | Ranks Saves by meaning, including unlabeled photos. See [Semantic Search](Semantic-Search) | |
| Image Understanding | The model that writes captions and reads text: **Built-In Model**, or **Local Runtime Model** through Ollama or LM Studio | |
| Image Captions | Describes each image, after a large one-time download | |
| Text in Images | Makes text in screenshots and photos searchable | |
| Transcription | Transcribes video and audio | |
| Visual Similarity | Matches a Save or a dropped picture. See [Visual Similarity](Visual-Similarity) | |
| Style Labels | Labels styles like minimalist or vintage | Visual Similarity |
| Sensitive Content | Checks images and sampled video frames | |
| Blur Sensitive Thumbnails | Blurs thumbnails with a likely-sensitive result | Sensitive Content |
| Generated Titles | Fills empty titles without overwriting your edits | Image Captions or Text in Images |
| Suggested Tags | Suggests tags from your library for you to apply | Semantic Search |

## Use a local runtime

To caption images with a model you run yourself:

1. Install [Ollama](https://ollama.com) or [LM Studio](https://lmstudio.ai) and download a vision model.
2. Set **Image Understanding** to **Local Runtime Model**.
3. Choose your app under **Local Runtime**.
4. Paste the model name under **Local Model**, as Ollama or LM Studio lists it.

## FAQ

<details>
<summary><strong>My computer gets warm while Pond processes</strong></summary>

Processing a large library takes a while the first time. Turn off the details you don't need to finish sooner.

</details>

<details>
<summary><strong>Do I need an API key?</strong></summary>

No. Processing runs on your computer. API keys are only for [Fish](Fish).

</details>
