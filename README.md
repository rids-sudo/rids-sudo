# Spec-First Web Builder

A skill for AI assistants that stops them from writing website or app code too early. When a request is vague, the assistant asks one question at a time about the design, content, features, and security needs, writes a plain-text spec for you to confirm, builds only after confirmation, and then reviews its own code for security problems.

This repository contains the same skill packaged for three apps:

- **Claude** (root folder)
- **ChatGPT** (`chatgpt/` folder)
- **Gemini** (`gemini/` folder)

## Why this exists

Vague requests such as "make a nice website" or "make it prettier" usually produce generic designs, unwanted animations, and insecure code. Common problems include API keys placed in frontend files, form inputs with no validation, and admin pages with no login check. This skill changes the process: discovery first, then confirmation, then build, then security review.

## What the skill does

1. **Discovery:** Asks one question at a time about purpose, audience, pages, content, colors (hex codes), fonts, style, layout, animation, functionality, data, and security.
2. **Explains options:** If you do not know a term, the assistant explains it with examples. For example, a marquee is text that scrolls continuously in one direction, while a looping animation is any movement that repeats.
3. **Confirms the spec:** The assistant writes the full spec in plain text, marks every assumption, and waits for your confirmation.
4. **Builds:** Follows the confirmed spec only. New features need your approval first.
5. **Security review:** Checks for exposed API keys, unvalidated inputs, unprotected admin pages, script injection risks, and unnecessary dependencies, then reports each finding and how it was fixed.

## Repository structure

```
spec-first-web-builder/
├── SKILL.md                          # Claude version
├── README.md                         # This guide
├── chatgpt/
│   ├── plugin.json                   # ChatGPT plugin manifest
│   └── skills/
│       └── spec-first-web-builder/
│           └── SKILL.md              # ChatGPT skill
└── gemini/
    └── SKILL.md                      # Gemini skill
```

The `SKILL.md` files have the same content. Each folder is separate so each app gets the format it expects.

## Installation

Download only the file for your app. Do not download the whole repository.

| App | File to download | Where to upload it |
|---|---|---|
| Claude | `SKILL.md` (root folder) | Settings, then Capabilities, then Skills, then Add |
| ChatGPT | `spec-first-web-builder-chatgpt.zip` (root folder) | Plugins, then Add, then New Plugin, then Choose file |
| Gemini | `gemini/SKILL.md` | Customize, then Skills, then Upload skill |

### Claude

1. Download `SKILL.md`.
2. In Claude, go to **Settings**, then **Capabilities**, then **Skills**.
3. Tap **Add**, then select the `SKILL.md` file.
4. Confirm that the skill shows as **Added**.

### ChatGPT

1. Download `spec-first-web-builder-chatgpt.zip`.
2. In ChatGPT, go to **Plugins**, then tap **Add**, then **New Plugin**.
3. Tap **Choose file** and select the ZIP you downloaded.
4. Tap **Add plugin**.

If you see an error about `plugin.json` or `skills/*/SKILL.md`, you selected the wrong ZIP. Use `spec-first-web-builder-chatgpt.zip`, not the repository ZIP.

### Gemini

1. Download `gemini/SKILL.md`.
2. Open Gemini, go to **Customize**, then **Skills**, then **Upload skill**.
3. Select the `SKILL.md` file.
4. Tap **Continue**.

Gemini does not accept ZIP files. It only accepts `.md`, `.txt`, `.pdf`, `.csv`, and `.py` files.
## How to use

After the skill is added, start with a vague request, for example:

> Build me a website for my store.

The assistant should reply with a question, not code. Answer one question at a time. When the assistant shows the spec, reply **yes** to start the build, or tell it what to change.

To test the security review, ask after the build:

> Review the code you made for security issues.

## Example of a complete request

> Build a one-page website for a milk tea shop called "Sago Lab" in Cebu. Audience: students and millennials. Sections: hero, menu (classic, fruit, seasonal), location, and contact form. Colors: #2B1B17 background and #F4C542 accent. Fonts: Playfair Display for headings, Inter for body text. Style: modern and bold with plenty of whitespace. Responsive on mobile. No API keys in frontend code. Validate the contact form before submitting. Before writing code, list your plan and assumptions.

## Contributing

Suggestions are welcome. Open an issue to describe what should change, and explain the real project problem behind it.

## License

MIT License. See the [LICENSE](LICENSE) file for details.
