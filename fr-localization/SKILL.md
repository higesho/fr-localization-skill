---
name: fr-localization
description: Step-by-step guide for building French translation patches (traduction française, patch de traduction, francisation) for English PC games, for France (fr-FR) with Québec (fr-CA), Belgian and Swiss differences. Targets DOS/DOSBox games, native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). Covers engine identification and choosing an injection method, accented-character encodings (œ, accented capitals) and fonts, no-break spaces before punctuation, text expansion and layout, French grammar problems in runtime-assembled text (elision, contractions, gender/number agreement, plurals), tu/vous register, LLM-assisted parallel translation with glossaries and style sheets, bilingual review, test harnesses, pre-release checks and handling player bug reports. Use for requests such as "translate this game into French", "make a French patch", "traduire ce jeu en français", "patch de traduction FR", "fix a bug in the French patch".
---

# French Game Localization Patch Skill

A guide for turning English PC games into French with a patch. It was derived from a skill written after localizing about 250 games into Japanese: the engine-level techniques (finding text, injecting it, testing, releasing) carry over directly, while encoding, fonts, layout and grammar were rewritten for French. Game titles in parentheses name the game where a technique or lesson came from; use them as leads when you meet a similar engine.

## Rules

1. **Never overwrite the game's files.** Removing the patch DLL or data must bring back the English game. Keep the translation outside the DLL where possible, as UTF-8 text the players can edit. If the game already has an override mechanism that needs no DLL, use it first.
2. **Never ship the original program or data.** Ship images as diffs (XOR etc.) restored at run time, or generate them at run time.
3. **Draw distributed glyphs and images only with freely licensed fonts** (SIL OFL and similar, e.g. Noto). Include the license text and credit it in the readme. Do not use commercial fonts bundled with the OS or office software.
4. **Do not translate strings the game compares or parses**: command words, keywords, resource IDs, strings used to build file names, save-folder names, cheat codes. Translate them only at draw time (references/translation.md, "Strings the game compares").
5. **Every menu item keeps a working hotkey.** Reassign keys from letters of the translated label, unique within each menu, and avoid accented letters as keys. Before release, press every key of every menu in the real game, and finish character creation.
6. **Never print riddle answers outright.** Offer multiple choice with plausible decoys plus "type it yourself". Manual-lookup copy protection is the opposite: showing the answer is fine. If the shipped build already accepts any answer, nothing is needed; check the comparison first.
7. **Pick the variant and the typography deliberately.** Decide per project whether the output is fr-FR, fr-CA or both; keep variant columns in the glossary, and record in the style sheet the spacing before `: ; ! ?` (fr-FR yes, fr-CA no), the quotes (« »), the apostrophe and the spelling (traditional or 1990 rectified). Never mix them inside one text. State the variant in the readme.
8. **Capitals keep their accents and œ is a real letter.** Plan glyphs for É À Ç Ê Î Ô Œ… in every font; never ship "Epee" or "coeur" because a code page lacked the letter.
9. **Treat text expansion as a first-class problem.** French running text is about 15–25% longer than English, short labels far more. Give the translator per-string limits, detect overflow automatically, and prefer relocating strings over truncating them.
10. **Do not disturb the person using the PC.** During tests do not bring the game to the foreground, move the real mouse or go fullscreen. Inject input in the background and capture the screen without taking focus (references/testing.md). If foreground input is unavoidable, ask first.
11. **Keep test code out of release builds.** Guard it with `#ifdef <PREFIX>_TEST` and build it only with `build.bat test`. Give every PE you ship a VERSIONINFO resource (author, project URL, language 0x040C for fr-FR or 0x0C0C for fr-CA). Test code and missing VERSIONINFO invite antivirus false positives.
12. **A proxy DLL forwards every export of the real system DLL** (winmm has 192). Generate the list from the real DLL; never hand-pick. A partial list breaks other system DLLs that import from it on users' machines.
13. **Write scripts containing backslashes with a file-writing tool**, not a shell heredoc, which mangles `\\`, `\n` and `\1`. Keep Windows batch files in CRLF.
14. **Ask before downloading** fonts, mods, packages or any other external files.
15. **For games with online features, read the EULA first** (translation, modification, mods, server communication) and make sure data sent to servers stays identical to the English game.
16. **Write the French the target culture actually uses.** French players get their own vocabulary, typography and conventions, and Québec players theirs. Use tu and vous as French speakers do (vous toward the player in UI, tu or vous per relationship in dialogue), use grammatical gender naturally, give each character the gender the original gives them, and keep one string per player gender. Do not flatten sentences into neutral wording or adopt inclusive-language forms (doublets, point médian, iel) as a default.

## Workflow

```
0 Triage → 1 Investigation → 2 Injection method → 3 Encoding, fonts, layout
 → 4 Extract, translate, merge → 4b Bilingual review → 5 Testing
 → 6 Pre-release checks → 7 Bug reports
```

Details live in references/. Read only what the current stage needs.

| Stage | Read |
|---|---|
| 0–1 Investigation, versions, engine identification | [references/investigation.md](references/investigation.md) |
| 2 Injection methods | [references/injection.md](references/injection.md) |
| 3 Encoding, fonts, line breaking, no-break spaces, text expansion | [references/encoding-fonts.md](references/encoding-fonts.md) |
| 4 Translation pipeline, variants, register, grammar of assembled text | [references/translation.md](references/translation.md) |
| 4b Bilingual review (meaning, register, glossary) | [references/review.md](references/review.md) |
| Sourced facts: typography, variants, UI conventions, game terms, locale formats, code pages, subtitles | [references/french-notes.md](references/french-notes.md) |
| 5 Test harness | [references/testing.md](references/testing.md) |
| 6–7 Pre-release checklist, bug reports | [references/release.md](references/release.md) |
| Find cases by engine | [references/title-index.md](references/title-index.md) |

### 0. Triage
- Identify the editions: Steam, GOG, Epic, classic vs. remaster, fan patches and mods.
- **Check whether an official French version exists.** Many games of the 1990s and 2000s shipped one (boxed European releases, other storefronts). If it does, the patch may be unnecessary, or it may only need to enable a language the store build hides; never copy its text into a patch.
- Look up the same engine or sister titles in [references/title-index.md](references/title-index.md). Translations of sister titles can be reused by exact English match.
- Check for existing community French translations. Use them for terminology only, and respect their licenses.
- For games with online features, read the EULA (rule 15).

### 1. Investigation
- Create a work folder inside the game folder (e.g. `_fr\`) with `src/ tools/ text/ work/ build/ capture/ orig/ test/`. Keep findings in a notes file, one section per edition.
- Identify the executable format: for DOS, Watcom LE, Borland, EXEPACK, Turbo Pascal; for Windows, 32/64-bit, ASLR, SteamStub, RTTI. Identify the engine.
- Find the text storage format and the fonts. Identify the whole set of drawing functions (draw, width, wrap, line break).
- Text rarely lives in one place. Check exe strings, data files, save data, maps, scripts and text baked into images.
- Check early whether the fonts already contain accented letters and œ, and which code page the text path assumes.

### 2–3. Choosing the approach
1. Consider injection methods in this order:
   1. Override without a DLL
   2. File redirection through a proxy DLL
   3. Replacement at load time
   4. Replacement at draw time (hash of the English string → translation)
2. Choose the byte encoding from what the game's text path and fonts can carry: cp1252 (has œ Œ Ÿ) or UTF-8/UTF-16 where supported; a CP850/CP863-style or custom mapping for DOS fonts (CP437 lacks most accented capitals and œ; Latin-1 lacks œ). Freeze any custom mapping in a file.
3. Plan for longer text and for no-break spaces: relocate strings out of fixed-size slots, widen boxes where the layout is data-driven, make the wrap keep `!`, `?`, `:`, `»` with the preceding word, define standard abbreviations.

### 4. Translation
1. extract (with per-string length limits)
2. chunk (dialogue order, with speakers)
3. Translate in parallel with LLM subagents, attaching the glossary (with gender, elision and variant columns) and the style sheet. Decide proper nouns and the character sheet (gender, tu/vous toward the player and companions, speech style) first with a stronger model; translate the body with a lighter model.
4. check_chunk (placeholders, tags, length, leftover English, elision, register mixing)
5. merge (priority: fixes.json, then automatic fixes, then out/)
6. postfix (term and variant normalization), then the typography pass (no-break spaces, apostrophes, ellipsis)
7. make_data / make_font
8. build
9. **Bilingual review**: compare against the source line by line and re-check the character sheet, glossary, meaning and agreement ([references/review.md](references/review.md)). Do not release on format checks alone.

Share one glossary across a series.

### 5. Testing
- **Acceptance evidence**: 0 untranslated strings, 0 format-check errors, 0 mismatches between the drawn-text log and the translation, 100% of the lines read in the bilingual review, and source/target pictures of the main screens side by side. For anything left over, write the count and the reason.
- Test builds get a unique window title, input through shared memory, and a drawn-text log (drawn.txt).
- Capture the screen from the back buffer or the SDL surface.
- Read drawn text at full size and compare it with the translation: look for lost accents, missing œ, boxes in place of letters or no-break spaces, clipped accent marks on capitals, `!` or `?` alone at a line start, truncation and overflow.
- After testing, restore cfg files, saves, registry entries, placed DLLs and steam_appid.txt.

### 6. Pre-release checks
- Complete the checklist in [references/release.md](references/release.md). Distribution and hosting are out of scope.

### 7. Bug reports
- Try to reproduce first. Even without a reproduction, fix it if the cause is plausible. Suspect differences in the reporter's setup (edition, mods, settings, non-ASCII paths, DLC, system code page, AZERTY or Canadian keyboard).
- After a fix, look for the same cause elsewhere: other patches using the same engine or encoding, and every instance of the same code pattern.
- Add lessons that generalize to the references of this skill.
