# Claude skills

| Skill | What it does |
|---|---|
| video-voiceover | Adds an AI voiceover to a video |
| docx | Word documents |
| pdf | PDF files |
| pptx | PowerPoint decks |
| xlsx | Spreadsheets |
| skill-creator | Creates and improves skills |

## Download
Click the green **Code** button, then **Download ZIP**.

## Use a skill
- **Claude app:** zip that one skill's folder and upload it in the skill settings.
- **Claude Code:** copy the folder into `~/.claude/skills/`.

Some skills need extra software installed to run their scripts. See each `SKILL.md`.

## Licenses
docx, pdf, pptx, xlsx and skill-creator are by Anthropic under Apache 2.0. See the `LICENSE.txt` in each folder.

## Adding a new skill
1. Check that its license allows sharing, and that it holds no passwords, keys or company material.
2. Copy its folder into `skills/`.
3. Add a row to the table above.
4. Commit and push.
