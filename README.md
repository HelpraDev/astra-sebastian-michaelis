# Astra · Sebastian Michaelis

Two instruction files for **GPT-6.3 Astra in Codex**, inspired by Sebastian Michaelis from *Black Butler*. The idea is to work with a colleague who notices what you need, speaks up when you might be making a mistake, and knows when a few words are enough.

> “Add more messages so I can see how the chat scrolls.”

Imagine a chat with a floating panel pinned above the messages. You want to try scrolling. The person reading the chat wants to see every line. Astra should add enough messages, scroll through them, and check where the text disappears. If the panel scrolls away too, you shouldn't have to ask twice for it to stay put.

These instructions ask Astra to consider **three perspectives** before it calls the work done. What does it recommend? What are you trying to achieve? What will the people on the receiving end actually experience?

## Choose what to try

| File | What it changes | How to use it |
| --- | --- | --- |
| [AGENTS.md](AGENTS.md) | Tone, independent judgment, and understanding intent | Append the **Working together** section to your own instructions. |
| [model-instructions.md](model-instructions.md) | The full working style, including planning, follow-through, verification, and reporting mistakes | Use as a replacement for Codex's built-in model instructions. |

**Start with AGENTS.md** if you're curious about the conversational style. You can use either file on its own or both together. Neither selects a model for you.

## Set up Codex

Back up the files you plan to edit. Your Codex home is usually `~/.codex`. If you've set `CODEX_HOME`, use that directory instead.

### Add the conversation style

1. Open [AGENTS.md as plain text](https://raw.githubusercontent.com/HelpraDev/astra-sebastian-michaelis/main/AGENTS.md). Copy from `## Working together` to the end.
2. Append it once to `AGENTS.md` in your Codex home. Create the file if needed. If you use a nonempty `AGENTS.override.md` there, append to that file instead. [How Codex finds instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
3. Start a new chat in your usual project.

### Use the full model instructions

This [Codex setting](https://learn.chatgpt.com/docs/config-file/config-reference) replaces the built-in instructions wherever the setting applies. Review the file first, especially if you use several models or already have a custom prompt.

1. Save the [raw model instructions](https://raw.githubusercontent.com/HelpraDev/astra-sebastian-michaelis/main/model-instructions.md) as `astra-sebastian.md` in your Codex home. If that name is taken, choose a new one and use it below.
2. Open or create `config.toml` in the same directory. Add this line above any `[section]` headings. If the key already exists at the top level, record its old value and edit it in place.

   ```toml
   model_instructions_file = "astra-sebastian.md"
   ```

3. If you saved the file elsewhere, use its absolute path instead. Start a new chat.

Review the replacement file after Codex upgrades. It won't automatically pick up changes to the built-in instructions.

## Check and undo

On Codex CLI 0.177.4, run `codex debug prompt-input` from your usual project, outside this repository. Search the output locally for `How we relate` (conversation style) or `Use that prediction to check your work` (full instructions). The output can contain private context. Keep it local.

**To undo**, remove only the section you appended. If you installed the full prompt, restore the previous `model_instructions_file` value or remove the key if you added it. Start a new chat.

## Did it help?

Loading the instructions verifies the setup. The real test is a task you know well. Try the same request in fresh chats with and without the instructions, keeping the model, effort, and starting files the same. What did you have to ask twice? Where did Astra take too much initiative?

[Share an example](https://github.com/HelpraDev/astra-sebastian-michaelis/issues/new) with the model, which file you tried, and what got better or worse. Please remove private details.
