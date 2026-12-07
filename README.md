# Prompt Enhancer

Start a message with `\prompt` and your AI assistant first sharpens your request, then answers it. Your intent stays the same.

Plain text only: no code, no dependencies, no paid service. MIT licensed.

## Quick Start

1. Copy the contents of `prompt-enhancer.plugin.md` (or the Ultra-Compact Version if space is limited).
2. Paste it into your assistant's custom or system instructions (see Installation).
3. Start a message with `\prompt`.

## Usage

| You type | You get |
|---|---|
| `\prompt make this email politer but keep it short: send me the file today` | Only the improved email |
| `\prompt \show explain recursion to me like im new to coding` | The enhanced prompt first, then the answer |
| `explain recursion` | A normal response (no trigger, no change) |

## Why Free and Open Source

Better prompting should not depend on a paywall or a single vendor. The rules are public, so changes can be reviewed. The MIT License lets anyone use, change, and share them.

## Installation

Use the full `prompt-enhancer.plugin.md`. If space is limited, use the Ultra-Compact Version. Menu names, limits, and plan availability can change.

| Platform | Where to paste |
|---|---|
| ChatGPT | Custom instructions or project instructions |
| Claude | Personal preferences or a project's instructions |
| Gemini | Custom instructions or a Gem's instructions |
| Copilot | Custom instructions; for repositories, `.github/copilot-instructions.md` |
| API | System or developer instruction |
| Local models | System prompt field of your app or runtime |

If none is available, paste the compact version at the start of a chat. `plugin.json` is descriptive metadata, not a native package for any platform.

## Testing After Install

Behavior varies by model. Check that:

1. `\prompt` + a request returns only the result.
2. `\prompt \show` + a request shows the enhanced prompt, then the answer.
3. A message without `\prompt` gets a normal reply.
4. Names, numbers, and constraints survive the rewrite.

For the full set of cases, see [intent-preservation tests](tests/intent-preservation.md).

## Privacy

Prompt Enhancer collects and sends nothing itself. Your AI provider's privacy terms still apply.

## Contributing

Contributions are welcome: platform adapters, translations, meaning-preservation tests, accessibility and privacy reviews, and documentation.

Open an issue or pull request and:
- Explain the change.
- Keep the plugin under 500 words where possible.
- Add no dependencies or paid requirements.
- Add or update a test for any behavior change.
- Report which model you tested.

Please be respectful.

Repository: https://github.com/buildwith-vaibhav/prompt-enhancer

## License

MIT License. Copyright (c) 2026 Vaibhav Tiwari. See [LICENSE](LICENSE).
