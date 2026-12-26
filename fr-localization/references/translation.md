# Translation pipeline

Cases cited in parentheses come from Japanese localization work; the lessons carry over to French.

## Standard flow
```
extract.py       source -> src.json / units.json (ID, speaker, context, max width/bytes, gender/number/elision tags)
chunk(s).py      chunks in dialogue order with speakers (text/chunks/cNNN.json)
(translate)      light-model subagents (Haiku class) via Workflow: 7 agents x 4 chunks, max 20 concurrent
check_chunk.py   tokens, tags, length, untranslated, typography/elision/register lint; re-translate failures
merge.py         priority fixes.json (English key) > fixes_auto > out_<variant>/; normalizes
postfix.py       postfix.tsv (shared), then postfix_fr.tsv / postfix_ca.tsv; * and regex allowed
typo.py          no-break spaces before : ; ! ? and inside « » per variant, apostrophe style, ellipsis
make_patch.py    patch blob, data files, TLK (one set per variant)
make_font.py     collect every character used (é è ç œ « » ’ U+00A0 U+202F) and check glyph coverage
build.bat [test] build the DLL; make_release.py zips (refuses a test DLL)
```
- Let the model write plain spaces and straight punctuation, then apply typography in one script (typo.py). Models are inconsistent with no-break spaces; a script is not.

## Choosing the variant
- **Default: fr-FR, written so Belgian and Swiss players read it naturally.** Make a fr-CA build only when the project wants it; Québec players read fr-FR games daily but notice France-only slang.
- **Both:** glossary columns `en | fr | fr_ca | note`, a style sheet per variant, `out_fr/` and `out_ca/`; adapt with postfix and typography passes and review the diff. `fixes.json` values: a string or `{"fr": ..., "ca": ...}`. Never mix variants in one build.

| Concept | fr-FR | fr-CA (Québec) |
|---|---|---|
| space before ; ! ? | yes (no-break, narrow in print) | none (OQLF, Microsoft fr-CA, Minecraft fr_ca) |
| space before : and inside « » | yes | yes |
| e-mail / chat / spam | e-mail, mail (usage), courriel (official) | courriel, clavardage, pourriel (OQLF) |
| weekend | week-end | fin de semaine |
| controller | manette | manette (de jeu) |
| upload | envoyer, mettre en ligne, uploader | télécharger en amont (PlayStation fr-ca) |
| Minecraft wording | objet, jeter, Ressusciter | item, dropper, Respawner |

- Minecraft fr_ca shows that real Québec game text tolerates gamer anglicisms (item, loot, drop) that OQLF discourages; follow the game's register, not the agency list.
- **Belgium and Switzerland:** same written standard as France; septante/nonante in written-out numbers, Swiss QWERTZ keyboards. One fr-FR build normally serves them.

Sources: [french-notes.md](french-notes.md).

## Register
- **Forms:** tu (close, children, comrades, insults), vous (polite singular and all plurals), vous with titles for royalty (Votre Majesté, Sire), "on" for "we" in speech (on y va).
- **UI and system text:** **vous** and the imperative ("Appuyez sur une touche", "Voulez-vous sauvegarder la partie ?"). Steam, PlayStation, Nintendo, Minecraft (fr_fr and fr_ca) and the official D&D text all address the player with vous. Agreement with the player in UI is masculine by convention ("Vous êtes connecté") unless the game knows the player's gender, in which case use it (Vous êtes mort / morte; Minecraft writes "mort(e)").
- **Buttons and commands:** infinitive or noun ("Sauvegarder", "Charger une partie", "Quitter", "Options"); instructions in the vous imperative; error messages "Impossible de…", "… introuvable." (Microsoft house style, also common in games).
- **Dialogue: decide per relationship in the character sheet.** Companions and peers usually tutoient each other; servants, shopkeepers and strangers vouvoient the hero; kings and gods may tutoyer subjects while being vouvoyés. Record the form each character uses toward the player and toward each other, and when it changes (a companion moving to tu after a story event is a deliberate beat).
- **An NPC addresses the player the same way in every line** unless the story changes it. Switching means switching every verb, possessive and pronoun (tu as / ton / te ↔ vous avez / votre / vous). Plural "you" to the party is always vous; make sure a vous meant as plural is not read as polite singular in the sheet.
- **Narration** ("You see a door"): "Vous voyez une porte.", consistently. Archaic speech (Messire, Sire, inversions, passé simple) only where the English is archaic.

## Runtime-assembled text
- **Elision:** "Vous ramassez le %s" fails for épée (l'épée), "de %s" for Arnaud (d'Arnaud), "que %s" for Elsa (qu'Elsa). Mute vs aspirated h decides: l'homme but le héros, la hache. Tag each noun with its elided forms.
- **Contractions:** de+le=du, de+les=des, à+le=au, à+les=aux ("Vous allez au château / à la tour / à l'auberge / aux mines"). Never before a name with its own article handled separately ("Le Caire" → "au Caire").
- **Agreement with %s:** "%s est cassé" fails for a feminine item (l'épée est cassée); articles (le/la/l'/les, un/une), adjectives and past participles follow the inserted noun.
- **Plurals:** "1 pièces". CLDR French treats 0 and 1 as singular ("0 pièce d'or") and exact millions take "de" ("1 million de pièces"). Use singular/plural keys if the engine has them, else "Pièces d'or : %d". In ICU MessageFormat put `select` (gender) outermost, `plural` inside, and a whole sentence in every branch.
- **Word order:** Long Sword → Épée longue; Sword of Fire → Épée de feu; Fire Sword → Épée de feu; possessive 's → "de X" (Raistlin's Staff → Bâton de Raistlin). Name+noun concatenation must be reordered.
- **Capitalization:** French titles and labels capitalize only the first word and proper nouns ("Nouvelle partie", "Épée longue", "Le Seigneur des anneaux"). Months, weekdays, languages and nationalities used as adjectives are lowercase (un elfe, les Elfes as a people is a style choice: record it).
- **Strategies:** gender/number/elision tags (`m/f/mp/fp`, `v` for vowel or mute h) in item and name tables with template variants (`{le}`, `{du}`, `{au}`, `{un}`, `{-e}`) resolved at draw time; whole-sentence keys; a hook that picks the sentence from the noun's tag. Write the natural French sentence with its articles and agreement; do not flatten it to avoid them.
- **Player gender:** fatigué/fatiguée, prêt/prête, le bienvenu / la bienvenue, ami/amie. Keep a masculine and a feminine string per gender token (like dialog/dialogF in BG/EE). If the engine has no token, add one in the patch: read the player's sex from the game state and pick the string at draw time. Use the gender the original gives each character.

## Before translating
- **Glossary and per-variant style sheets** fixing each speaker's register (SpellForce 2).
- **Proper nouns and context-heavy texts with a stronger model (Sonnet class), body text with the light model** (fheroes2).
- **Reuse existing translations.**
  - Sister titles by exact English match (TFTD from UFO 559 lines, HoMM1 from HoMM2 689, FiD from SF2 21,093).
  - Official French editions (earlier French releases of the game, tabletop rules, novels, comics) for terms players already know (Dungeon Lords). D&D: the French SRD 5.1 (Wizards, CC-BY): pv, CA, jet de sauvegarde, FP, Halfelin, Roublard, Occultiste; 2024 rules say espèce. AD&D-era games keep TAC0. One edition's vocabulary per series glossary.
  - Fan wikis (FoT, Elite), community translation mods (DA:O, Darkest Hour): **check the license and ask the authors; do not copy without permission.** If the English changed, take a line only when its % formats match.
  - Existing proper nouns beat glossary guesses (BG2EE). One series-wide glossary (classes, races, alignments, skills) for every title.
- **Length.**
  - Running text grows about 15–25%; short labels much more (IBM: allow +100–200% up to 10 characters). Give the translator each string's max width or bytes. Accents are 1 byte in cp1252/CP850, 2 in UTF-8; no-break spaces 1 or 2–3 bytes.
  - Read loader limits from the exe (MOO2: over-long text aborts). Enforce fixed fields in merge (Dungeon Lords 21/31 bytes); overflow corrupts stats or crashes (Dungeon Hack).
  - Abbreviation glossary used everywhere (Niv., PV, PM, PX/XP, FOR DEX CON INT SAG CHA, CA, DD, FP). Abbreviations keep their accents (Déf., Qté).
  - Too-tight limits make the model butcher terms; re-expand by regex (Stronghold). What cannot fit stays English and is listed (UA).
- **Hotkeys:** reassign from the translated label's letters (Quitter → Q, Options → O), unique per menu, avoid accented letters (É, È, Ç are not plain keys on every layout). Remember AZERTY positions when the key is chosen for its location (ZQSD). Hard-coded keys are shown: "[Q] Quitter". Press every key before release.

## After translating: bilingual review
**After the format checks, always check meaning against the source**; sheet and glossary first, body after. See [review.md](review.md).
- Build the character sheet before translating, from introductions, pronouns and lines.
- Decide short terms from kind, definition and usage (general-goods Plate = assiette, not armure de plates).

## Strings the game compares: do not translate
**Strings the game compares, stores or parses stay English; translate only at draw time.**
- **Detection:** intersect strings in scripts/data with exe constants; for each hit, check the exe: push offset then strcmp/strncmp means a keyword. List them in the builder's NEVER list (keep_en.json).
- **Cases:** Dark Sun END/CLOSE/MAP/BOOK (translated, conversations stalled); Wizardry 7 answer lists `{02}…/`; Arena's Seth temple name (same padding as the compare source); BTTF LED dates, `[empty]`, resource IDs (HoMM4 "Middle" crashed); cheat codes (MOO1/2), NPC party names (Ravenloft), "paragraph N" (Wasteland); name tables that build sprite file names (HoMM1: keep an English copy, repoint); literals merged with config keys (BaA), save names, input fields.
- **Save-folder and profile names stay English** (BG2EE: "disk full" on one reporter's PC). Accented folder names add path bugs.
- **Translated labels compared with English: map back before the compare** (Arcanum follower commands).
- **Engines using a name's first N letters** for compares or file names: keep a French→English map (LoL voice files, Ultima V JOIN).
- **Words used as exe literals and in file I/O:** handle each use separately (Eschalon EMPTY).
- **Typed answers and passwords:** if the patch can hook the compare, accept English and French, case- and accent-insensitive. Otherwise show the keyword: "le maire (MAYOR)" plus "tapez la réponse en anglais".
- **Riddles:** never print the answer. Check needed numbers and names survived (MM3). Multiple choice: the answer, decoys, "type it yourself" (Bard's Tale). Manual-lookup copy protection is the opposite: showing the answer is fine.

## LLM pitfalls and post-processing
- **Deduplicated short strings lose context:** E/N/S/W (E/N/S/O in French), Space (espace vs barre d'espace), Save → "Sauver" (rescue) vs "Sauvegarder", Open → "Ouvert" (shop sign) vs "Ouvrir", "OK" → "Normal". Review short UI strings separately (ui_short.py); fix per ID (keyfix.json).
- **unify_dupes erases per-speaker, per-register and per-gender variants** (Geneforge). A line shared by several speakers must fit each of them; split it per speaker where the engine allows (Arcanum).
- **Glossary general words get over-forced** (Divine Divinity). Unify by explicit replacement, not fuzzy (DA:O Shade/Fade).
- **Names:** accents added or dropped (Hexplore dropped é); names that should stay get translated (Stone, Hawk). Restore % format case (HoMM4).
- **Lyrics may be refused**; translate by hand (DA:O). Reject fixes that drop English brand names (Elite). No quotation marks the English lacks (SpellForce).
- **"it"** → il/elle by the French noun (l'épée → elle), not English.
- **French-specific:**
  - False friends (list in french-notes.md): actually ≠ actuellement, eventually ≠ éventuellement, realize ≠ réaliser ("notice"), library ≠ librairie, character ≠ caractère (personnage).
  - English Title Case ("Nouvelle Partie"), "2ème/2nd", missing elision ("le épée", "de Arnaud"), "si il" for "s'il".
  - Missing or ordinary spaces before : ; ! ? in fr-FR, or spaces added in fr-CA; straight and curly apostrophes mixed.
  - tu and vous mixed within one speaker; plural vous read as singular; every NPC made to vouvoyer or tutoyer by default.
  - Calques ("faire du sens", "prendre une marche", "être supposé de"); English passives and possessives copied word for word ("votre épée" on every line where French uses the article).
  - Unaccented capitals ("Epee"); "oe" for œ; missing accents in general usually mean an ASCII fallback in the pipeline; fix the encoding step.
- **False "keep English" detection** ("Ghost Planet 1.1" taken as a file name, HoMM2). Split long texts: empty pieces marked "-" (Gold Box).

## Check scripts
- **check_all.py:** MISSING / TOKENS / NOACCENT / MOJIBAKE / NO_GLYPH (SpellForce 2).
- **Lints:** typography, elision, register, false friends, agreement vs sheet (lists in [review.md](review.md)); name_scan.py, glosscheck.py for spelling variants.
- **English left / missed extraction:** scan_gap.py, cache_scan.py.
- **Overflow:** texttest.py (every string through width, wrap, draw); reject over-long output.
- **qa_text.py:** conditional prompts, quantity fragments, color spans (Eschalon). *_slots.py: shared pointers.

## Voice and movie transcription
- faster-whisper with word timestamps; re-run some videos with VAD off.
- movie_words.py → movie_units.py (FIX dictionary) → hand translation into movies_<variant>.txt → movie_build.py → gen_moviesub.py (FoT, SpellForce, KOTOR, DeathKeep).
- Subtitle norms (Netflix France/Canada: 2 lines of 42 characters, 17 cps, "- " for two speakers, line-break rules): [french-notes.md](french-notes.md). Spacing before ? ! follows the variant; Netflix France uses " " in subtitles, but game text keeps « ».

## Review builds (for helpers)
- F12 toggles English/French and shows bilingual-table IDs (MOO2, BaA). ID tags in short fixed fields crashed; test save/load.
- Review code inside `#review{ }` markers, stripped at release (pkg.py); rebuild the normal version afterwards.

## Post-release fixes
- `fixes.json` (English key, highest priority). If re-extracting shifts IDs, add via fixes (HoMM6). Per-key overrides (keyfix.json); output without overrides must stay byte-identical (HoMM7).
- Translation in a UTF-8 TSV outside the DLL: players can fix it, fewer AV false positives (W3, Darkest Hour).

## Template and list pitfalls
- **Strip placeholders before testing "English left?"** `$day`, `=name=`, `*x*` counted as English and good templates were discarded (CoQ).
- **Reorder "A, B and C" → "A, B et C" only when every item is translated.** Passing capitalized words as names turned "Save and Quit" into "Save, Quit".

## Names, shared lines and leftovers
- **Names in scripts must match the translated table.** `drop_item (Name)` found no match and created the last item in the table instead. Translate every script that looks names up, or none (Eschalon).
- **A lookup without a match can loop forever.** A shop scanned its list until a name was found. If you map translated names back to the source, make sure every name used in scripts has an entry, and report names that map back to two sources (Eschalon: Book III).
- **Hints that paraphrase an item name can collide with another item.** "The sword of courage" was translated as the name of a different sword. Check the item number in the event data (Might and Magic II).
- **Glossary entries of one kind overwrite another kind.** A creature got the name of its trophy, and a skill the name of a profession. List every row where the glossary replaced a better translation (Gothic 3).
- **The same choice text used by several characters** needs either a neutral voice or a key that includes the place of use (Gothic II). For other words with one spelling and two meanings, key by the preceding string (The Quest).
- **Tokens may expand to whole phrases.** A key token became "press 'z'" or "hold 'z'"; write the rest of the sentence to follow that. Test each token type once (Sniper Elite).
- **Runtime word order**: mark the slots, then reorder in one function just before drawing ("Slay 8 X", prefix + item + suffix) (Din's Curse, SpellForce 2).
- **Half-translated lines pass the untranslated check.** Log lines that mix a translated part and a source part (Return to Krondor), and finally read every line that contains only Latin letters; a choice "END" had been missed (ArcaniA).
- **Lines the original gets wrong.** If a label and its action are swapped in the source, translate what actually happens, and note it (Ten Dates, Geneforge 5).
- **Know the order of your override files.** Layers applied after the term replacement keep old terms. Run the term check on the merged result, not on the inputs (Return to Krondor, Queen's Wish 2).
- **Sequels**: reuse by ID + source text first, then by source text alone. For one expansion only about 4,500 lines were left to translate (Gothic 3: Forsaken Gods).
