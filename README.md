# roblox-ui-check

An agent skill that checks your Roblox game's UI on computer, phone and tablet screens.

[ภาษาไทย](README.th.md)

UI that looks right on your computer often breaks on a phone. This skill makes the AI switch Studio through several devices, look at screenshots, and measure the live UI on each one.

## What it finds

- Buttons and text cut off by the screen or their frame
- Buttons that overlap each other
- Buttons on top of the jump button or thumbstick
- Buttons under the notch
- Buttons too small to tap
- Text that does not fit or is too small to read

You get a list sorted by how much each problem hurts players, with a suggested fix. The AI changes your UI only if you ask it to.

## Requirements

- An AI agent connected to Roblox Studio through MCP
- Your game open in Studio

## Install

Download `roblox-ui-check.zip` from this repository and unzip it.

**Claude Code:** put the `roblox-ui-check` folder in your user skills folder, then start a new session.

- Windows: `%USERPROFILE%\.claude\skills\`
- macOS and Linux: `~/.claude/skills/`

**Claude app or web:** upload the zip on the page where you manage Skills.

**Other agents that support `SKILL.md`** (such as Codex, Cursor, Gemini CLI or GitHub Copilot): put the folder in that agent's skills folder. Check its docs for the location.

## Use

> Check my shop menu on PC, phone and tablet.

If the skill does not start by itself, say "use roblox-ui-check".

## Good to know

- The measuring script was tested in Studio on a sample UI with planted faults, on a Windows laptop, Galaxy A06, iPhone 17 Pro and iPad A16 preset. It has not been tested on a large real game.
- The simulator shows screen size, shape and safe areas. Still try your game on a real phone before a big release.
- Built for Claude. Other agents have not been tested yet.

Works well with [roblox-safe-edit](https://github.com/Kwankawjin/roblox-safe-edit), which backs up your game before the AI changes it.

## License

[MIT](LICENSE)
