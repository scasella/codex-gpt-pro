# Codex GPT Pro Skill

Ask ChatGPT Pro from Codex without leaving your Codex workflow.

Codex can use powerful coding models, tools, and local context, but it does not currently provide a native way to invoke the ChatGPT Pro model picker from inside a Codex session. This skill fills that gap: when you ask Codex to "ask GPT Pro," "prompt GPT Pro," or "use ChatGPT Pro," Codex opens ChatGPT in a browser, selects Pro, sends your prompt, waits for the long-running result, and returns the answer plus the conversation URL.

## What This Solves

Sometimes you want GPT Pro's research-grade ChatGPT interface for a hard question, but the rest of your work is already happening in Codex. Without this skill, the workflow is manual:

1. Switch to ChatGPT.
2. Make sure the right account is signed in.
3. Select Pro in the model picker.
4. Paste the prompt.
5. Wait several minutes.
6. Copy the answer back into Codex.

With this skill, Codex can drive that browser workflow for you while preserving the important boundary: it uses your existing browser session and never asks for, exports, stores, or recreates ChatGPT/OpenAI auth material.

## What It Does

- Detects whether Browser Use / Playwright and/or Computer Use are available in the current Codex session.
- Uses Browser Use / Playwright when you want the in-app browser route.
- Uses Computer Use when you want Codex to operate your already-authenticated default browser.
- Asks for a first-run default route when both routes are available, then saves that non-secret preference in `gpt-pro/preferences.json`.
- Opens `https://chatgpt.com/`.
- Starts a fresh chat unless you explicitly ask to continue the current one.
- Selects `Pro` / `Research-grade intelligence`.
- Submits your prompt exactly as requested.
- Waits until the Pro response is complete, including multi-minute reasoning or streaming.
- Returns the latest assistant answer and the conversation URL.

## Security Model

This skill is intentionally browser-driven. It is not an unofficial ChatGPT API client, and it does not try to bypass ChatGPT account controls.

It will:

- Use an existing authenticated browser session.
- Pause for you to complete login, MFA, CAPTCHA, billing, rate-limit, or account-security prompts.
- Keep the local route preference in `gpt-pro/preferences.json` when the user chooses a default route.

It will not:

- Ask for your ChatGPT password, one-time code, recovery code, cookie, token, authorization header, browser profile file, localStorage, or sessionStorage.
- Export or persist ChatGPT/OpenAI session material.
- Silently fall back to a non-Pro model when Pro is unavailable.

## Requirements

- Codex with Agent Skills support.
- A ChatGPT account with Pro access.
- At least one browser-control route available to Codex:
  - Browser Use / Playwright, for the in-app browser route.
  - Computer Use, for your already-authenticated default browser route.
- You must be signed in to ChatGPT in the browser route you want the skill to use.

## Install

Clone the repository:

```bash
cd ~/Downloads
git clone https://github.com/scasella/codex-gpt-pro-skill.git
```

Then install the skill folder into the skills location your Codex build uses.

For Codex installs that use `~/.codex/skills`:

```bash
mkdir -p ~/.codex/skills
cp -R ~/Downloads/codex-gpt-pro-skill/gpt-pro ~/.codex/skills/
```

For Codex installs that follow the newer Agent Skills location:

```bash
mkdir -p ~/.agents/skills
cp -R ~/Downloads/codex-gpt-pro-skill/gpt-pro ~/.agents/skills/
```

For a repository-scoped install, copy it into your repo:

```bash
mkdir -p .agents/skills
cp -R ~/Downloads/codex-gpt-pro-skill/gpt-pro .agents/skills/
```

Restart Codex, or start a new Codex session, so the skill metadata is loaded.

## Development Install

If you plan to edit the skill locally, symlink the whole `gpt-pro` folder rather than only symlinking `SKILL.md`:

```bash
mkdir -p ~/.codex/skills
ln -s ~/Downloads/codex-gpt-pro-skill/gpt-pro ~/.codex/skills/gpt-pro
```

Some Codex versions have handled whole-folder symlinks more reliably than single-file `SKILL.md` symlinks.

## Use

You can invoke the skill explicitly:

```text
Use $gpt-pro to ask GPT Pro: say hello.
```

You can also use natural language that matches the skill description:

```text
Ask GPT Pro to critique this rollout plan and wait for the result.
```

```text
Prompt ChatGPT Pro with this research question and bring the final answer back here.
```

You can force a route for one run:

```text
Use $gpt-pro via Computer Use to ask GPT Pro: what are the main risks in this design?
```

```text
Use $gpt-pro via Browser Use to ask GPT Pro: summarize this tradeoff.
```

## First-Run Route Choice

If both Browser Use / Playwright and Computer Use are available, the skill asks which route should be the default going forward:

- `playwright`: use the in-app browser / Browser Use route.
- `computer-use`: use your already-authenticated default browser route.

The choice is saved locally in:

```text
gpt-pro/preferences.json
```

That file is ignored by git and should not be published. Delete it to make the skill ask again.

## Route Tradeoffs

Browser Use / Playwright is usually easier to inspect and less dependent on the visible desktop layout. It is a good default when your ChatGPT account is signed in inside the in-app browser.

Computer Use is useful when your normal browser is already signed in to ChatGPT and you want Codex to operate that session. It can be more fragile because it depends on window focus, zoom level, accessibility permissions, and visible UI state.

## Verify Installation

After installing and restarting Codex, try:

```text
Use $gpt-pro to ask GPT Pro: say hello.
```

Expected behavior:

1. Codex checks for Browser Use / Playwright and Computer Use.
2. If both are present and no local preference exists, Codex asks which route to use by default.
3. ChatGPT opens in the selected browser route.
4. Codex selects Pro.
5. Codex submits the prompt and waits for the answer.

For a no-submit dry run, ask Codex to navigate to the Pro composer and stop before sending:

```text
Use $gpt-pro to open ChatGPT Pro and confirm Pro is selected, but do not submit a prompt.
```

## Update

```bash
cd ~/Downloads/codex-gpt-pro-skill
git pull
rsync -a --exclude preferences.json gpt-pro/ ~/.codex/skills/gpt-pro/
```

Use `~/.agents/skills/gpt-pro` instead if that is the skills directory for your Codex install.

## Uninstall

```bash
rm -rf ~/.codex/skills/gpt-pro
```

Or, for newer Agent Skills installs:

```bash
rm -rf ~/.agents/skills/gpt-pro
```

Restart Codex after uninstalling.

## Repository Layout

```text
codex-gpt-pro-skill/
├── README.md
├── LICENSE
├── .gitignore
└── gpt-pro/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

The actual skill folder is intentionally small. Public setup, usage, and discovery documentation live in this repo-level README so Codex does not load extra prose when it only needs the skill instructions.

## GitHub Publishing Checklist

Suggested repository description:

```text
Codex skill that lets Codex prompt ChatGPT Pro through Browser Use or Computer Use.
```

Suggested topics:

```text
codex, codex-skill, agent-skills, chatgpt, chatgpt-pro, gpt-pro, computer-use, playwright, browser-use, openai
```

Before making the repo public:

- Confirm `gpt-pro/preferences.json` is not tracked.
- Confirm no screenshots, browser profiles, cookies, tokens, or local session files are present.
- Run the skill validator if available.
- Try a dry run that reaches the Pro composer without submitting a prompt.

## Limitations

- This skill depends on the ChatGPT web UI, so it may need maintenance if the UI changes.
- It requires actual ChatGPT Pro access; it will not unlock Pro for accounts that do not have it.
- It is not an API integration and does not provide guaranteed machine-readable outputs.
- It will stop and ask for help at private auth boundaries.

## Sources and Prior Art

This repo follows the standard Agent Skills shape: a skill directory with `SKILL.md`, optional `agents/openai.yaml`, and a repo-level README for distribution. The layout and README choices were informed by:

- [OpenAI Agent Skills documentation](https://developers.openai.com/codex/skills)
- [openai/skills](https://github.com/openai/skills)
- [huggingface/skills](https://github.com/huggingface/skills)
- [ComposioHQ/awesome-codex-skills](https://github.com/ComposioHQ/awesome-codex-skills)
- [skills-directory/skill-codex](https://github.com/skills-directory/skill-codex)
