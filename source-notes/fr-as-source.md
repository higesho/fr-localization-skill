# French as the source language

Notes for translating a game **from French** into other languages. Facts marked with a code come from the sources listed at the end; unmarked items are working practice and should be checked per title.

## Finding and extracting text
- **French text is mostly ASCII.** Search for plain words first (Appuyez, partie, Sauvegarder, Quitter, Options), then look at the bytes of the accented letters around the hit to identify the encoding.
- **Encodings to try, by era:**
  - DOS: CP437 or CP850 (é = 82, è = 8A, à = 85, ç = 87), CP863 in Canadian software (UMAP). CP437 has no À Â È Ê Î Ô Ù Û, so DOS-era French text often writes capitals without accents; that is a code-page limit, not the author's spelling.
  - Windows: cp1252 (é = E9, œ = 9C, ’ = 92). Latin-1 files have no œ and may write "oe".
  - Mac: Mac Roman (é = 8E, œ = CF).
  - Modern engines: UTF-8 (é = C3 A9, œ = C5 93) or UTF-16LE.
- **Byte patterns** (search for these to confirm a string table):

| Word | cp1252 | CP850 | UTF-8 | UTF-16LE | Mac Roman |
|---|---|---|---|---|---|
| Épée | C9 70 E9 65 | 90 70 82 65 | C3 89 70 C3 A9 65 | C9 00 70 00 E9 00 65 00 | 83 70 8E 65 |
| été | E9 74 E9 | 82 74 82 | C3 A9 74 C3 A9 | E9 00 74 00 E9 00 | 8E 74 8E |
| cœur | 63 9C 75 72 | (no œ) | 63 C5 93 75 72 | 63 00 53 01 75 00 72 00 | 63 CF 75 72 |

- **Custom font codes:** older French games often put accented letters in the low or high range of their own bitmap font; if "Sauvegard?" shows a constant odd byte where é should be, map the font, not a code page.
- **Market and engines:** French studios shipped many adventure and action games in the DOS/Amiga era (several are supported by ScummVM engines such as Cine, Cryo and Gob, which document their formats), and many French games of every era were released multilingual, so the English text may already sit next to the French in the same table. Check for that before translating from French at all.
- **Fonts in the original:** proportional or fixed-width Latin bitmap fonts with accented glyphs added; accented capitals and œ are often missing in older fonts. Targets in other scripts (Cyrillic, Greek, CJK) need a new font, not a remap.
- **No-break spaces are data.** Source strings may contain U+00A0 or U+202F before `: ; ! ?` and inside « » (or a private glue code). Convert or strip them for targets that do not use them (English, German); a target font may not have the glyph.

## What French does not mark (the translator must decide)
- **vous**: polite singular or plural. Decide per line; targets with distinct forms (English plural "you all" when needed, Japanese/Korean levels, German Sie/ihr) need it resolved.
- **son / sa / ses** agree with the thing possessed, not the possessor: "sa épée" can be his, her or its sword. Recover the possessor from context for English and other targets that mark it.
- **il / elle** for things follow grammatical gender: "elle" may be the sword, not a woman. English needs "it".
- **on**: we, one, they, someone, people. In speech it usually means "we".
- **ils** for mixed or unknown groups; gender of a group is not necessarily male.
- **Tense and aspect:** passé simple and passé composé both become simple past in English; imparfait vs passé composé encodes aspect that English may express with "used to" / "was -ing" or not at all.
- **Definite articles for generic nouns:** "J'aime les pommes" is "I like apples", not "the apples".

## What French marks that targets may lose
- **tu / vous** toward the listener: closeness, rank, hostility. English loses it; render through word choice, titles or names. Japanese and Korean map it to speech levels; record the mapping per relationship.
- **Speaker and addressee gender through agreement:** "je suis prête" shows a female speaker, "tu es fatigué" a male listener. English loses it; targets with gendered speech (Japanese) may need it; targets with agreement (es, it, pt, ru, pl) can keep it. Check every gendered self-reference when building the character sheet.
- **Grammatical gender of personified things:** la Mort (Death), la Lune are feminine in French art and myth; the target may give them another gender or none.
- **Gender-inclusive spellings in recent source text** (joueur·euse, iel): decide the target rendering per title; they do not map to an established form in most languages.
- **Register markers:** dropped "ne" (j'sais pas), slang (meuf, relou, ouf), verlan, Québec joual, regional speech. Choose one target strategy per character.
- **Literary narration** in passé simple marks a written, storybook tone.

## Layout assumptions that break
- **French is long.** Layouts made for French usually fit English and CJK. German, Finnish and Russian may still overflow; check per string.
- **Punctuation spacing** built into strings or formatting code (space before ! ?, « » with spaces) must be removed or changed for targets.
- **Number and date formatting:** decimal comma, space grouping (U+202F or U+00A0 in CLDR), dates DD/MM/YYYY, 24-hour times "18 h 30" (CLDR, NF-FR). Hard-coded formats need per-target code.
- **Ordinal suffixes** (1er, 1re, 2e) and **elision logic** (le/l', de/d' chosen from the next word) in templates: remove it for targets without it, add the target's own (English a/an, German case endings).
- **Plural rules:** French treats 0 as singular ("0 point"); English uses the plural (CLDR). Do not copy count logic.
- **Keyboard defaults:** AZERTY layouts give ZQSD movement and Shift for digits; key names printed in text ("Appuyez sur Z") must change for QWERTY targets.
- **Word spaces exist**, so space-based wrap works for Latin targets; CJK targets need a different wrap.

## Style features needing target equivalents
- **Puns and name wordplay** are common in French games and comics (character names that are jokes); translate the joke, as the Astérix translations did, rather than transliterating it.
- **Onomatopoeia and interjections:** aïe, ouille, pff, bof, miam, boum, hop. Use the target's own.
- **Names:** French names with accents and hyphens (Jean-Baptiste, Hélène). Keep accents in Latin-script targets. For transliteration (Cyrillic, Japanese katakana, Chinese) follow French pronunciation and silent letters (Renault, Thibault), not an English reading of the spelling.
- **Titles and forms of address:** Monsieur/Madame, Messire, Sire, Votre Majesté; Québec usage differs (tutoiement more common in speech).

## Common LLM/MT misreadings
- False friends read back the wrong way: actuellement (currently, not actually), éventuellement (possibly, not eventually), librairie (bookshop), sensible (sensitive).
- "ne … que" (only) read as a negation; expletive "ne" (avant qu'il ne parte) read as "not"; "personne" (nobody vs person), "rien", "plus" (no more vs more).
- "pas mal" (quite good / quite a lot) read as "not bad" in a weak sense; "bof" as approval.
- "sa/son" translated by the possessed noun's gender (sa épée → "her sword" for a male owner).
- Regional words: déjeuner/dîner/souper (meal names differ between France and Québec/Belgium/Switzerland), char (car in Québec), blonde (girlfriend in Québec), septante/nonante (70/90 in Belgium and Switzerland).
- Polite vous rendered as plural "you all", or plural vous rendered as polite singular.
- Unaccented capitals in DOS-era text (ETE = été) misread as different words.

## Sources
- UMAP — Unicode mapping tables CP437, CP850, CP863, CP1252, ROMAN: https://www.unicode.org/Public/MAPPINGS/VENDORS/
- CLDR — Unicode CLDR JSON (fr numbers, dates; plural rules): https://github.com/unicode-org/cldr-json
- NF-FR — Netflix French (France) Timed Text Style Guide (house style; times "14 h", "14h10"): https://partnerhelp.netflixstudios.com/hc/en-us/articles/217351577
- OQLF — Banque de dépannage linguistique, elision and spacing: https://vitrinelinguistique.oqlf.gouv.qc.ca/
- AF — Académie française, accents on capitals and numerals septante/nonante: https://dictionnaire-academie.fr/article/QDL005 , https://dictionnaire-academie.fr/article/QDL078
- SCUMMVM — ScummVM engine and game list: https://wiki.scummvm.org/
