# Astra · Sebastian Michaelis

Custom instructions for **GPT-6.3 Astra in Codex**, inspired by Sebastian Michaelis from *Black Butler*.

They ask Astra to think one step ahead, speak up when it disagrees, and see what you build through the eyes of the people who’ll use it.

## Installation

Use either option or both. Back up your files first. If you’ve set `CODEX_HOME`, use it in place of `~/.codex`.

### Conversation style

Append the [Working together](AGENTS.md#working-together) section to `~/.codex/AGENTS.md`. Keep your existing instructions. If you use `AGENTS.override.md` there, append to that file instead.

### Full model instructions

To replace Codex’s built-in model instructions, save [model-instructions.md](https://raw.githubusercontent.com/HelpraDev/astra-sebastian-michaelis/main/model-instructions.md) as `~/.codex/astra-sebastian.md`. Add or update this line at the top of `~/.codex/config.toml`, before any section headings.

```toml
model_instructions_file = "astra-sebastian.md"
```

**Start a new chat** after either change.
