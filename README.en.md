<div align="center">

<img src="docs/cover.png" alt="Dastkhat, a Persian writing skill for AI" width="100%">

# Dastkhat Writing Skill

**قدرت نوشتن فارسی** (The Power of Persian Writing)

**Correct, human-sounding Persian for any AI.**

[![Version](https://img.shields.io/badge/version-2.2.2-1F8A5B)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-cc785c)](SKILL.md)
[![Works with any agent](https://img.shields.io/badge/agents-any-lightgrey)](AGENTS.md)

[فارسی](README.md) · **English**

</div>

---

Persian written by AI is easy to spot: bureaucratic filler, missing half-spaces
(ZWNJ), Arabic ي and ك, and Word files that open left-aligned. Dastkhat is a
skill that fixes this inside the model. It picks the right tone, spells by the
Persian Academy's rules, and delivers correct right-to-left documents.

Published by [Dastyar](https://dastyar.io). Built on the open-source
[persian-writing](https://github.com/ali2000hos/persian-writing) project.

<img src="docs/before-after.png" alt="Before and after Dastkhat" width="100%">

## Three writing styles

With no style named, Dastkhat writes **خودمونی** (casual). Ask for «معمولی»
or «رسمی» to switch.

| Style | Reads like | Key traits |
|---|---|---|
| **خودمونی** (default) | texting a friend, social posts | «رو» instead of «را», spoken verbs (میشه، می‌خوام) |
| **معمولی** | newspapers, blogs, docs | standard written Persian, plain words |
| **رسمی** | official letters, reports, contracts | full forms, letter formulas where needed |

For plainly official texts with no style named, it asks one short question
first. Full rules: [references/styles.md](references/styles.md).

## What it covers

- **Natural tone**: removes 18 patterns that make Persian read as machine-written.
- **Academy spelling**: joined vs separate writing, hamza, tanvin, common homophone traps.
- **Typography**: ZWNJ, Persian ی/ک, Persian digits, «guillemets».
- **Documentation**: plain, neutral docs, UI strings and error messages; numbers, units and dates.
- **RTL documents**: Word, PDF, PowerPoint, HTML, Excel and images, with verification scripts.
- **Content**: SEO and copywriting, Telegram and Instagram, academic writing.
- **Fonts**: [Dastkhat Bar](https://github.com/dastyar-io/dastkhat-font) is the default for titles, headings and visuals; Vazirmatn for body text. Both bundled.
- **CLI tools**: cleanup and spell-check with a 453K-word dictionary, stdlib Python only.

## Install

**Claude Code**

```bash
git clone https://github.com/dastyar-io/Dastkhat-Writing-Skill ~/.claude/skills/dastkhat-writing
```

or as a plugin: `/plugin marketplace add dastyar-io/Dastkhat-Writing-Skill`

**Claude.ai**: download `dastkhat-writing.skill` from [Releases](../../releases) and open it in Claude.

**Cursor, Codex and other agents**: copy the repo into your project and add one rule:
`For any Persian/Farsi task, read skills/dastkhat-writing/SKILL.md and follow it.`

**ChatGPT, Gemini and other chatbots**: upload
[`universal/dastkhat-writing-universal.md`](universal/dastkhat-writing-universal.md)
as knowledge. It holds the whole skill in one file.

## Without AI

```bash
python3 scripts/persian_cleanup.py --edit --spellcheck draft.txt
python3 scripts/fa_lint.py --check draft.txt                    # casual style
python3 scripts/fa_lint.py --check --style rasmi letter.txt     # formal style
python3 scripts/verify_docx.py out.docx --fix --sanitize
python3 scripts/verify_pdf.py out.pdf --expect-font Vazirmatn
```

## Contributing

Found a wrong output? Open an [issue](../../issues) with the input and output.
Pull requests are welcome; read [CONTRIBUTING.md](CONTRIBUTING.md) first.
History: [CHANGELOG.md](CHANGELOG.md).

## Credits and license

- Published by [Dastyar](https://dastyar.io), makers of [Hooshang](https://hooshang.ai) and the [Dastkhat font](https://github.com/dastyar-io/dastkhat-font).
- Based on [persian-writing](https://github.com/ali2000hos/persian-writing) by ali2000hos and contributors, supported by [ParsPack](https://parspack.com/).
- Cleanup toolkit merges [paknevis](https://github.com/afshin-ir/paknevis) and [davat](https://github.com/mh-salari/davat); dictionary from [Persian-Words-Database](https://github.com/shahind/Persian-Words-Database).
- Spelling and docs sources: the Persian Academy's دستور خط فارسی, the Microsoft Persian style guide, [CLDR](https://cldr.unicode.org/translation/language-specific/persian), [Persian-HIG](https://github.com/shervinafshar/Persian-HIG), [W3C alreq](https://www.w3.org/TR/alreq/).
- Code and text: [MIT](LICENSE). Bundled fonts (Dastkhat Bar, Vazirmatn, Lalezar): SIL OFL 1.1.
