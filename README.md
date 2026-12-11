# fr-localization — French game localization patch skill

> A combined edition that covers all 13 languages, with any of them as the source or the target, is at [game-localization-skill](https://github.com/higesho/game-localization-skill). Overview of all editions: https://higesho.github.io/ja/skills/

A guide for building French translation patches for English PC games, written as a Claude skill (`SKILL.md` plus reference files). It targets French as written in France (fr-FR) and notes the differences for Québec (fr-CA), Belgium and Switzerland.

It is derived from [jp-localization-skill](https://github.com/higesho/jp-localization-skill), which collects the techniques, decisions and pitfalls from localizing about 100 English PC games into Japanese, from DOS/DOSBox titles to native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). The engine-level parts (finding text, injection, test harnesses, release checks) carry over directly. Encoding, fonts, layout and grammar have been rewritten for French: accented capitals and œ in old code pages, no-break spaces before `: ; ! ?` and inside « », 15–25% text expansion, elision, contractions and gender agreement in runtime-assembled text, tu/vous, and fr-FR/fr-CA differences.

*Un guide (en anglais, avec des exemples en français) pour créer des patchs de traduction française de jeux PC en anglais.*

## Contents

| File | What it covers |
|---|---|
| `fr-localization/SKILL.md` | Rules and the overall workflow |
| `references/investigation.md` | Identifying executable formats and engines, finding text and fonts, DOSBox build differences, SteamStub, editions, copy protection |
| `references/injection.md` | Injection methods in order of preference, choosing a proxy DLL, string relocation, rebuilding resources, engine-specific runtime hooks, movie subtitles |
| `references/encoding-fonts.md` | French character set and code pages (CP437/850/863, cp1252, Latin-1 vs Latin-9), adding glyphs to game fonts, what the game's own text code breaks, AZERTY input, text expansion, no-break spaces and line breaking, numbers |
| `references/translation.md` | Extract → parallel LLM translation → merge → typography pipeline, fr-FR vs fr-CA, tu/vous, grammar of assembled text (elision, contractions, agreement), strings that must not be translated, LLM pitfalls, check scripts, transcription |
| `references/review.md` | Bilingual review after translation: line-by-line comparison, character sheets and glossary errors, typography, elision, register and variant lints, what not to apply |
| `references/french-notes.md` | Sourced facts: Académie française and OQLF rules, Microsoft/Netflix style rules, game and D&D terms, CLDR formats, code pages, keyboards |
| `references/testing.md` | Background input injection, screen capture, drawn-text logs and automatic comparison, common traps, cleanup |
| `references/release.md` | Pre-release checklist, package contents, handling bug reports, recurrence-prevention table |
| `references/title-index.md` | Index of cases by engine and technique |
| `source-notes/fr-as-source.md` | Notes for translating games *from* French into other languages (outside the skill folder) |

(`references/` means `fr-localization/references/`.)

## Usage

- **Claude Code**: put the `fr-localization` folder in `~/.claude/skills/` or in a project's `.claude/skills/`. Claude loads it for requests such as "translate this game into French".
- **Claude apps (claude.ai etc.)**: zip the `fr-localization` folder and add it with the skill upload feature.
- It also works as a plain manual for people.

## Notes

- The cases cited in the references come from Japanese localization work. The engine techniques transfer, but always verify on the actual game and edition.
- Many older games had an official French release. Check for one before starting, and never copy its text into a patch.
- Respect each game's EULA and copyright when making and distributing patches. Do not ship the original program or data, and use only fonts whose license allows it. Be especially careful with games that have online features.
- Respect the licenses of existing community translations; use them for reference only unless you have permission.
- Script and folder names (`extract.py`, `win.py`, `_fr/` etc.) are working names from the original projects. This repository contains no tools.

## License

[CC0 1.0 Universal](LICENSE): free to use, modify and redistribute.
