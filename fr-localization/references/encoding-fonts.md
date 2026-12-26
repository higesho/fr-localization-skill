# Encoding, fonts, glyphs, and line breaking

> The game titles cited in parentheses come from earlier Japanese localization work. The engine lessons carry over; the French-specific parts are written for fr-FR, with fr-CA (Québec), Belgian and Swiss differences noted.

## Character set to support
- **Letters:** é è ê ë à â î ï ô û ù ü ÿ ç œ æ and the capitals É È Ê Ë À Â Î Ï Ô Û Ù Ü Ÿ Ç Œ Æ: 32 glyphs beyond ASCII. ÿ/Ÿ and æ/Æ are rare (L'Haÿ-les-Roses, ex æquo), but plan slots if the text uses them; œ is not optional (cœur, sœur, œil, œuvre).
- **Capitals keep their accents.** The Académie française and the OQLF both require accents, diaeresis and cedilla on capitals, including À and all-caps words; only acronyms go without (OTAN, UQAM). "ETE" for ÉTÉ is a spelling error, not a style. Netflix applies the same rule to all-caps subtitles.
- **Punctuation:**
  - Guillemets « » with a no-break space inside (« Bonjour »); inner quotes “ ” or a second « » (CLDR fr: « » at both levels; fr-CA « » then ” “).
  - Apostrophe ’ (U+2019) or straight '; decide once per title. Every elision uses it (l’épée), so it is one of the most frequent characters.
  - Dialogue dash — or –, ellipsis …, degree ° (n° is often written with it), €.
  - No-break spaces: U+00A0, and for the fr-FR print norm the narrow U+202F (see Line breaking).
- **Scan the whole translation** (including strings that live in the exe) for every character outside the planned set, and fail the build on any miss. A single unplanned character shows up as a blank or a garbled glyph (LEGO SW).

## Choosing the byte encoding
- **Start from what the game's text path and font actually support**, not from what the OS supports. Dump the font and test one string with each candidate letter before writing anything.
- **UTF-8 / UTF-16 engines** (Unity, Unreal, Infinity EE, Electron, most modern code): the encoding is solved; only glyphs may be missing from the atlas (œ and U+202F are the usual misses).
- **Windows cp1252:** every French letter fits (Œ 8C, œ 9C, Ÿ 9F). **ISO-8859-1 has no œ Œ Ÿ** (nor “ ” — … €). ISO-8859-15 puts Œ œ Ÿ at BC BD BE, where a Latin-1 font has ¼ ½ ¾; check which one the code and font really use.
- **DOS games:**
  - CP437 has é è ê ë à â î ï ô û ù ü ÿ ç æ and the capitals É Ç Ü Æ, but lacks À Â È Ê Ë Î Ï Ô Ù Û Ÿ and œ Œ. Many DOS games dropped accents on capitals for that reason; a patch today should not.
  - CP850 has every capital except Ÿ, but no œ Œ. It replaces some box-drawing and Greek/math glyphs; that matters only for the VGA text-mode font.
  - CP863 (DOS Canadian French) has every accented capital at new positions (À 8E, É 90, È 91, Ê 92, Ç 80) and keeps CP437's box drawing, but lacks œ Œ æ Æ ÿ Ÿ.
  - None of them has œ. In a custom font give œ/Œ their own slots; fall back to "oe" only if there is truly no room, and document it.
  - Graphics-mode games draw from their own font table, whose layout is the real encoding.
- **Custom mapping into free slots** when the font is ASCII-only or the high half is taken:
  - Exclude every code the engine treats specially: string terminators, color and hotkey markers, format characters (`%`, `^`, `@`, `~`), 0xFF and other sentinels (Ultima V lost an NPC action code that was written as 0xFF), codes that skip the following byte (MOO2's 0x1F), tile and rune codes that share the range (Ultima II, Ultima V).
  - Prefer the cp1252 codes when they are free; the text files stay readable in an ordinary editor.
  - If slots are very scarce, assign the most frequent letters statically (é à è ç ê ù â î ô first) (MM2, Stronghold) and composite the rest, or assign glyphs dynamically to a small ring of slots at draw time (Gold Box, Krynn, Wasteland).
- **Freeze the mapping in a file (codes.json).** If a rebuild reassigns codes, names stored in save files turn into garbage (BaA, Apocalypse).

## What the game's own text code breaks (search for all of it)
- **Case conversion:** toupper/tolower, CharUpperBuff, `add/sub 0x20`, per-byte uppercase tables. In the C locale accented letters stay lowercase ("éPéE MAGIQUE"); `sub 0x20` works for most cp1252 letters (é E9 → É C9) but not for œ (9C → Œ 8C) or ÿ (FF → Ÿ 9F), and it garbles CP437 and custom codes. Find every call site and patch it to a correct table or a no-op (HoMM1/2, ToEE, Apocalypse, Dungeon Lords).
- **Signed bytes:** `movsx`, signed `isalpha`/`isalnum`, `cbw` make 0x80 and above negative, so accented letters index outside tables or count as separators. Change to `movzx` or route every site through a callback (Menzoberranzan had 11 sites; HoMM4, Krynn).
- **MultiByteToWideChar(CP_ACP)** and the A-family APIs depend on the player's system code page. They work on a French Windows (1252) and break on other locales or with the UTF-8 beta option. Pass 1252 explicitly (Divine Divinity, ToEE). Save and file names built from player text need the same care (HoMM3 had to move to W APIs).
- **C-locale `wcstombs` / `wctomb`:** non-ASCII becomes empty or "(null)" (FoT, SpellForce).
- **Apostrophes as delimiters:** scripts, CSV/INI parsers and SQL-like formats that quote with `'` break on l'épée. Check the escaping rules, or use ’ (cp1252 0x92) where the font has it.
- **Input filters:** name entry often accepts only A–Z. AZERTY types é è à ç ù directly, but capitals and œ need dead keys or AltGr (or are absent from the traditional layout), and games reading scan codes or WM_KEYDOWN never see composed letters. Either widen the filter and read WM_CHAR, or keep entry ASCII-only and say so on the page.
- **Keyboard layout:** games that read scan codes keep WASD at the physical position, which French players know as ZQSD; key names printed in the translation ("Appuyez sur Q") must name the key the player actually presses. AZERTY digits need Shift, so games that read characters for number keys may fail. Belgium uses AZERTY too; Québec Canadian French QWERTY; Switzerland Swiss French QWERTZ.
- **Sorting and comparison:** strcmp sorts É after Z; case-insensitive compares miss accented pairs. Matters for sorted lists and for typed commands or passwords the game compares (keep compared words untranslated unless the comparison is patched too).
- **Fixed-byte copies:** strncpy, `%c%c%c`, "first 3 characters of the name" truncate mid-character in UTF-8 or multibyte custom codes. With one-byte codes they are safe but can still collide (Guerrier/Gardien both become "G"). Check every slice and guard it with a build-time assert (MM2, MM3, Stronghold).
- **Shadow passes:** engines that draw the text several times for a shadow or outline must apply the mapping on every pass (MOO2).

## Supplying glyphs
- **Draw into the existing bitmap font, matching its style:** same cell, same stroke weight, same shadow or outline. Make the font draw the glyph through the game's own routine so color and shadow come for free (HoMM4, Divine Divinity's shadow font). To get the text color, draw a known glyph once and read the pixels back (Interceptor).
- **Compose at draw time when slots are scarce:** draw the base letter, then the mark (´ ` ^ ¨ ¸) as a small overlay at a per-letter offset. œ and æ cannot be composed and need real glyphs.
- **Accented capitals need headroom.** An 8px cell may clip É È Ê À Ô, Ï needs two dots above the cap height, and ç/Ç need a descender row. Options, in order of preference:
  1. Shorten the capitals by one pixel in the whole font so marks fit.
  2. Squeeze the mark to one pixel high, or let it touch the letter.
  3. Raise the line height if the layout allows (and fix everything positioned from it; see below).
  4. Last resort: drop marks on capitals in ALL-CAPS UI only. French norms do not allow it, so document it on the release page and in the glossary.
- **œ/Œ are wider than o:** give them their own width; do not squeeze them into an o-width cell.
- **Atlases (modern engines):**
  - Add glyphs per texture and recalculate the UVs of the original glyphs (SpellForce). Enlarge the font page (Dragonshard), merge pages at runtime (Enforcer), or composite into an existing font (Elite's DefineFont3).
  - Enlarging the font file overflowed a fixed buffer; leave the file alone and swap the font in at the setup function. Fill unused cells with space records; zero-width records broke loading (Demon Stone).
  - GL: keep a glyph cache per context, use a reserved texture-name range, and regenerate when widths change (KOTOR).
  - After building an atlas, decode it and compare it with the original; new glyphs must not overlap existing ones (LEGO LOTR).
  - Add U+00A0 (and U+202F if used) as space glyphs with a proper advance.
- **Runtime OS fonts** avoid distributing a font at all (TMP CreateFontAsset in W3, CreateDynamicFontFromOSFont in Fallout Shelter).
- **Missing glyphs often fail silently:** the game skips the character, prints "?", or falls back to an English font. Test every planned letter in every font size the game uses (Grimoire).

## Fonts (free licenses only)
- **Only SIL OFL or similarly free fonts** for anything distributed: glyphs drawn into bitmap fonts, atlases, and re-rendered images. Never Windows or other commercial fonts. Credit the font and include OFL.txt.
- **High-resolution text and images:** Noto Sans / Noto Serif, Source Sans 3, PT Sans / PT Serif, Fira Sans cover the full French set. Check œ, Ÿ and U+202F in any other font before choosing it.
- **Small pixel sizes:** drawing the extra glyphs by hand in the game's own style usually looks better than swapping the font. Many pixel fonts are ASCII-only or Latin-1 only (no œ). GNU Unifont (OFL) covers everything at 8x16.
- **DOSBox high-resolution overlay** (Drakkhen, Arena, MOO1): rarely needed, but an option when an 8px font cannot hold accented capitals; draw sharper glyphs over the scaled output at recorded positions.

## Advance widths and metrics
- **Proportional fonts need width-table entries** for every new glyph; a missing entry often defaults to 0 (letters overlap) or to the full cell (gaps).
- **Know who adds letter spacing.** Some engines advance by ink width (Infinity EE); some add their own spacing on top of the advance (LEGO ft2). Set the advance accordingly. A no-break space needs the advance of a space (U+202F about half).
- **Baselines:** Scaleform places the baseline at hhea ascent; without adjusting ascent/descent, descenders and the cedilla were clipped (HoMM6).

## Text expansion and layout
- **French running text is about 15–25% longer than English** (vendor figures; measure your own corpus), much more in short UI labels (IBM: +100–200% up to 10 characters). Articles and prepositions lengthen even one-word labels ("Map" → "Carte du monde"). This, not encoding, is the main layout problem.
- **Detect overflow, don't guess:** log each drawn string with its box width, list the overflows, then check them at full size in screenshots.
- **Fixes, roughly in order:** rephrase shorter (with the translator), allow an extra line, widen the box when the layout is data-driven, condense the font or reduce letter spacing, shrink the em until it fits and clip to the window so nothing disappears (Arcanum).
- **Two wrap functions:** if one measures the box and another draws, patch both, or the last line gets cut (Al-Qadim).
- **Changing line height** means fixing everything positioned from it, such as button y coordinates (EoB1).
- **Abbreviations** for tight fields: Niv. (niveau), Max., Min., Qté (quantité), Att., Déf., PV, PM (house choice), XP or PX (D&D uses PX), FOR DEX CON INT SAG CHA. A French abbreviation cut inside the word takes a period (Niv., Att.); one ending with the word's last letter takes none (Mme, Qté). Keep each in the glossary and use it everywhere.
- **Concatenated strings:** templates like "%s %s %s" assume English word order and no gender. Reorder (adjective usually after the noun: "Épée longue", "Potion de soins") and give the parts gender, number and elision tags so the template can agree (Beyond Divinity, Divine Divinity, SpellForce 2; see translation.md).

## Line breaking
- **Space-based wrapping mostly works**, with one French problem: the space before `: ; ! ?` and inside `« »`.
  - An ordinary space there lets the wrap push `!` or `»` alone to the next line. Use a no-break space (U+00A0, or U+202F for fr-FR print style) and make the wrap treat it as glue; if the font or wrap cannot handle it, map it to the engine's own glue character or a private code drawn as a space.
  - Québec practice (OQLF, Microsoft fr-CA, Minecraft fr_ca) puts no space before `; ! ?`; fr-FR keeps one. Decide per variant in the style sheet.
  - Also keep together: number and unit or currency (5 000 €, 18 h 30), "M." and the name.
- **Hyphens and apostrophes:** compounds (arc-en-ciel, peut-être, donne-le-moi) may break after a hyphen; never break after an apostrophe (l’|épée). Patch the wrap if it treats `'` or `’` as a break point.
- **Bytes vs characters:** wraps that count bytes break UTF-8 lines early (each accented letter counts as 2) and can split a character in half. Patch the count, or measure in pixels.
- **Hard line breaks:** some engines stop auto-wrapping when a string contains `\r\n` (LEGO); keep the original newline convention.

## Numbers, dates, ordinals
- **Only if the engine formats them itself; otherwise leave the game's output alone.**
- Decimal comma. Thousands separator: a space, never a comma or dot (1 234,5). CLDR uses U+202F for fr-FR and fr-BE, U+00A0 for fr-CA; fr-CH (CLDR 49) an apostrophe. A space glyph the font lacks is worse than an ordinary space; fall back where needed.
- Currency after the number with a space: 1 234,56 € (fr-FR), 1 234,56 $ (fr-CA). Percent: 50 % (fr, fr-CA; fr-CH 50%).
- Times: 18:30 in UI; 18 h 30 in prose (the CLDR fr-CA short time is 18 h 30).
- Ordinals: 1er, 1re, 2e, 3e (never 2ème or 2nd). Dates: 31/12/2026 in fr-FR; 2026-12-31 is the CLDR fr-CA short date; long form "31 décembre 2026", month and weekday names lowercase.
- Belgian and Swiss French use septante (70) and nonante (90) in written-out numbers.

## Wrap tables, paragraph marks, glyph order and code pages
- **Break-space insertion can overflow the game's word or line table.** The crash came several screens later, in a confirmation dialog, so the cause looked unrelated. Break the lines yourself and insert `\n` instead. Pass calls that only measure text (zero-width boxes) through unchanged. An exception handler in the test build that logs the address and the return addresses on the stack led to the caller (Sacred).
- **Paragraph and line marks (`*`, `<pb>`, `<cr>`) are often read as words.** The source always has a space before them. Without it, the last word before the mark was thrown away. Put a break space before the mark and read the end of each paragraph at full size (Eschalon).
- **Some games cut lines by the byte length of the original string.** If the replacement is shorter, its end disappears. Pad with U+200B to the original length (Democracy 3).
- **Decisions based on text length change with the language.** A narration over 600 characters opened a large window; the shorter translation went to the message line instead. Scale the count (Eschalon: Book I).
- **Text aligned with spaces** needs its padding recomputed after translation, and tokens such as `<2>` must not be split at a line end (Gothic 3).
- **A character that touches the right edge of the box may be dropped by the renderer.** Wrap 1-2 pixels earlier (X3).
- **Never reorder glyphs after release; append only.** Saves may store text as positions in the font atlas, or as your custom codes (Silent Storm, X: Beyond the Frontier). Keep the order in a file and feed it to the font builder.
- **A hard-coded code page garbles typed names.** One game always converted with 1250; replacing it with the system code page for calls from the exe fixed save names (Port Royale 2).
- **Dialog controls choose the code page from the font's character set.** Edit and combo boxes were garbled while labels and buttons looked right; send a font with the right charset (WM_SETFONT) before setting the text (X2).
- **Translated default names become file names.** Save, list, load, overwrite and delete with the default name on a system whose code page is a double-byte one. Hook the A-series file functions, and check `_splitpath` and `_fullpath` in the CRT: a lead byte can swallow the `.` (SpellForce 2).
- **Thin strokes fade when they fall between two pixels.** Render at 4x, try quarter-pixel shifts, and keep the sharpest result; leave a 1-pixel border around each glyph (Gothic II).
- **Switch off synthetic italics** for scripts that have none; they left stray marks (Gothic 3).
- **Line height**: a font with large ascent and descent makes message boxes too tall. Reducing the metrics to about 1.2 em fixed it (Sacred).
- **Selection shown by background colour**: if you draw text yourself, check GetBkMode and fill the band, or the selected line looks like the others (The Longest Journey).
- **High-resolution overlay**: record when each glyph was drawn and drop older glyphs that overlap newer ones, or text from the previous page shows through (Betrayal at Krondor).
- **Check where a font file came from.** The font installed with the OS and the freely licensed one can share a name; compare hashes with the official download before you bundle it. Their glyph sets differ too (Gothic, Rune Classic).
