A fish is a chat character that knows your library. Ask it to find Saves, sum up a folder, or tidy your tags. It proposes changes, and nothing changes until you apply them. Pond doesn't bundle a chat model: a fish uses a provider you connect, with your own key or a model you run.

Your first fish is **Koi**. Make as many more as you like, each with its own name, instructions, and the folders or tags it can see.

## Set it up

1. Connect a model in [Providers](Providers).
2. Press **G then F**, or click **Fish** in the sidebar.
3. Ask Koi something in the **Ask about your Saves** field.

To make another fish, right-click the **Fish** section in the sidebar and choose **New Fish**.

## Use it

- **Attach Saves**: right-click Saves and choose **Fish → Add to Chat**, or click **Add → Add Saves** in the chat. Attach up to 200 Saves and 10 files.
- **Follow citations**: replies number the Saves they used. Hover a number to see the sentence it supports. **Consulted Saves** lists everything the fish read.
- **Pick a model**: the model menu in the message box switches models for this chat. **Manage Models** opens [Providers](Providers).
- **Review changes**: when a fish proposes edits, like new tags or a folder move, they wait under the reply. Choose **Apply** or **Dismiss**, one at a time or all at once, and **Undo** afterward if you change your mind.

## Edit a fish

Right-click a fish and choose **Edit Fish**:

| Field | What it does |
| --- | --- |
| Name | Up to 40 characters |
| Species and Color | How it looks in the sidebar |
| Instructions | How it talks, what it cares about, and what it should never touch |
| Model | The model it uses. **Default Model** follows your chat default |
| Routines | Standing work it runs. See [Routines](Routines) |
| Reads | The **Folders** and **Tags** it can see. **Any Folder** and **Any Tag** mean your whole library |

The profile's **Activity** tab lists its routine runs.

## Organize your fish

Right-click a fish for **Open Chat**, **Pin**, **Move To**, and **Delete**. Pinned fish sit above the list. **New Section** groups fish under a heading. Deleting a fish deletes its conversation, and your Saves stay put. You can't delete Koi.

## Works with

- [Routines](Routines) for work that runs on its own
- [Model Context Protocol](Model-Context-Protocol) to give fish tools from servers you run
- [Personalization](Providers#personalization) for **About You** and **Response Instructions**, context every fish gets

## FAQ

<details>
<summary><strong>Does a fish send my library to the cloud?</strong></summary>

Only to the provider you choose, and only what it reads to answer you. With Ollama, LM Studio, or Apple Intelligence, everything stays on your computer. Your keys stay on your computer too.

</details>

<details>
<summary><strong>My fish can read my library but won't change anything</strong></summary>

Apple Intelligence can search and read your library, but it can't propose changes. Connect another provider for edits.

</details>

<details>
<summary><strong>Where did Assistant go?</strong></summary>

Assistant is now Fish. Your Assistant chats belong to your first fish.

</details>
