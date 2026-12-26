# Bilingual review (meaning check after translation)

Cases cited in parentheses come from Japanese localization work; the lessons carry over to French.

**Before release, compare the translation with the source line by line.** Format checks (length, encoding, tokens, untranslated text, glossary application) find no meaning errors at all. A title shipped without this step had to be fully re-reviewed after players reported errors (Spiderweb Software RPGs).

Error rates found by review (a title of ~18,000 sentences):
- Body text: ~1.2%
- Per-character notes (character sheet): ~4.5%

One error in the character sheet or glossary spreads to many lines and names, so fix those before the body text.

## Sources of errors (cut them off at translation time)

### Character sheet
- **Notes written by the first agent and inherited by later ones spread errors.** With parallel chunks, the first agent guesses the character from a name and a few lines without the introduction; later agents conform, and the error runs through the whole game.
  - Example: an innkeeper woman became a "haughty scholar"; a fortress's chief administrator became a "timid young apprentice", and that voice entered dozens of lines.
  - In French the damage is larger: a wrong gender changes every self-referring adjective and participle (fatigué/fatiguée, je suis allé/allée), and a wrong tu/vous choice changes every verb, possessive and pronoun.
- **Build the sheet before translating, from evidence, with a stronger model.** Decide from:
  1. The introduction: the narration at first appearance ("A tall, matronly woman ...").
  2. Counts of he / she pronouns in narration.
  3. All of the character's lines (at least the original manner: polite or coarse, broken speech).
- **Record per character:** gender (write "unknown" explicitly), tu or vous toward the player and toward each companion (and any story point where it changes), own formality, quirks. No gendered self-agreement and no slang or archaic speech for a character without evidence.
- **Do not group characters by English name alone.** Use "file (town) + name"; different people share names.
  - Examples: mayors of different towns, multiple ghosts or statues, a merchant and a mayor with one name.
  - One speaker code may be shared by many townsfolk. Split the code by file or town where possible; otherwise write for the speakers who actually use the line and list the exceptions for hand fixes.

### Glossary and names
- **Decide short words from kind, definition source and usage.** A name plus one example is not enough.
  - Examples: general-goods Plate translated as "armure de plates" (should be assiette), general-goods Scales as "écailles" (balance), Divine Host as "hôte divin" (armée céleste).
  - Comments in item definitions ("crap items", "junk") and presence in ability lists are clues.
- **Do not fix homographs to one glossary translation** (Ward = rank title vs magical ward; Bolts = carreaux vs éclairs). Translate each name-field entry separately.
- **Record each noun's gender and elision class** in the glossary (une hache, la hache but l'épée; le héros, no elision). Templates and reviewers both rely on it.
- **Shortening a name to fit a limit is fine; replacing it with another word or cutting letters into a different name is not.**
  - Not allowed: Drake → "Dragon"; Glantris → "Glatris".
  - Always keep personal names; shorten the title ("Trinket Mage Pryss" → "Mage Pryss" is fine; "Mage des babioles" loses the name). The sheet decides magicien/magicienne.

## Procedure

```
1 make review jobs (character sheet -> glossary -> body text)
2 review sheet/glossary jobs in parallel -> human checks and applies -> push terms into body text
3 rebuild body jobs (to carry the fixed sheet/glossary) -> review in parallel
4 human checks (read every meaning-type fix) -> apply -> format checks + lints -> build -> release
```
- **Two variants:** review the fr-FR base fully, then the fr-CA diff (lines that differ beyond postfix and typography passes) plus the variant lint.

### 1. Make jobs
Three kinds; one job = 1,000–2,000 lines (~400 units).

- **Character-sheet job:** per character:
  - current notes
  - English introduction
  - he-type / she-type counts in narration
  - number of lines and sample translations (FR examples), including the tu/vous form and self-agreement actually used
- **Glossary job:** per term:
  - English, current translation (per variant), gender and elision class
  - kind (person, monster, item, ability, quest name, in-text term)
  - length limit and abbreviation, if any
  - definition notes (comments in definition files)
  - usage examples
- **Body job:** in dialogue order.
  - At the top: the sheet entries for characters in that range and the glossary table.
  - Each unit: `@key [kind] {speaker}` with EN / FR, the length limit, and a hint whether it is a fragment displayed joined to its neighbors (runtime-assembled, %s with unknown gender or elision).
  - Identical source + identical translation listed once; a fix applies to all.
  - Add mechanical suspicions as `Note:` lines (see the lint lists below). Tell the reviewer to check each one and fix only real errors.

### 2–3. Parallel review
- Reviewers are a stronger model (Sonnet class). Do not have the light model review its own output.
- Run about 15 in parallel; start the next as each finishes.
- Reviewers return only the fixed units as JSON.
  - Shape: `{"key", "type", "why", "fr"}`
  - `type`: meaning / omission / addition / register / speaker / term / fragment / agreement / variant
  - `fr`: the full text of the fixed unit
- Check returned JSON with a script: key exists, token rules, length limit, delimiter count, leading/trailing whitespace, typography pass re-applied, missing accents.

### 4. Human check and apply
- **meaning / omission / addition / speaker / fragment: read all, with source, old and new side by side.**
- register / term / agreement / variant: read the list of reasons (why), open the source only for doubtful ones.
- Rejected fixes go to a reject list; hand rewrites to a manual list that beats reviewer output. Log what was applied; back up first.
- **If the glossary overrides body text, fix the glossary entry too.** Glossary-locked strings (quest names etc.) revert otherwise.
- After applying, redo format checks, lints, term propagation, the typography pass and the build.
- State in the release notes that the text was checked against the source, and the main error types.

## Mechanical flags for French (`Note:` lines and post-checks)
- **Typography (fr-FR):** `\S[!?;:]` (missing space; skip URLs, times 18:30, tokens), an ordinary space U+0020 before `[!?;:»]` or after `«` (should be no-break), `\.\.\.` (use …), English quotes " " in running text if the sheet chose « ». **fr-CA:** any space before `[!?;]`.
- **Ordinals and abbreviations:** `\d+(ème|eme|ième|nde?|st|th)\b`, "1ère" (use 1re), "Mr" (use M.), "No." (use no or n°).
- **Elision and contraction errors:** `\b(le|la|de|que|ne|je|me|te|se|ce)\s+[aeiouyéèêàâîôûœh]\w*` (review only: aspirated h and huit/onze/oui are correct without elision: le héros, la hache, le onze), `\bsi\s+(il|ils)\b`, `\bde\s+le\b`, `\bà\s+le\b`, `\bde\s+les\b`, `\bà\s+les\b`.
- **Capitalization:** English Title Case in labels and sentences (two or more capitalized ordinary words in a row, e.g. "Nouvelle Partie", "Épée Longue"); capitalized months, weekdays, languages ("Lundi", "Anglais" as an adjective).
- **Unaccented capitals and lost letters:** words starting `E[tc]` that the dictionary only knows with É (ETE, Etat, Ecran, Epee), "A" alone as a preposition at sentence start (À), "oe" in coeur/soeur/oeil/oeuvre/manoeuvre, `\b(etre|deja|tres|apres|ou est)\b`. Many hits mean an ASCII fallback in the encoding or font step; fix the pipeline, not the lines.
- **Register vs sheet:** tu-forms (`\btu\b`, `\bton\b`, `\bta\b`, `\btes\b`, `\bte\b`, `-toi\b`) in a vous speaker's lines or the reverse (`\bvous\b`, `\bvotre\b`, `\bvos\b`); UI strings in the tu form.
- **Agreement vs sheet:** female speaker with masculine self-agreement ("je suis prêt", "je suis désolé", "je suis allé") or the reverse; %s followed by a gendered adjective or participle, or preceded by a fixed article or contraction (le/la/du/au/un/une %s).
- **False-friend pairs** (EN word → FR word in the same unit): actually/actuellement, eventually/éventuellement, realize/réalis- (review only), library/librairie, definitely/définitivement, sensible/sensible, support/support-, character/caractère.
- **Variant lint:** in fr-FR text: courriel is fine, but clavarder, magasiner, char (car), cellulaire, fin de semaine, présentement are Québec usage; in fr-CA text: week-end, mail, portable (phone) are France usage. Flag, don't auto-fix.
- **Spelling standard:** if the sheet chose traditional spelling, flag rectified forms (ognon, nénufar, évènement, paraitre, connaitre, entrainer); if it chose 1990 spelling, flag the reverse. Record which one the title uses.
- **Length and abbreviations:** same abbreviation for the same term everywhere (FOR, not FRC in one screen); counts of each spelling variant of a name or term.

## What to put in the reviewer instructions
- The goal is fixing errors, not polishing wording to taste. When unsure, do not submit.
- No skimming. Read 250 lines at a time to the end; for each unit map every EN clause, subject, object, negation and number to FR.
- Errors to catch:
  - **Polysemy and syntax misreadings.** "Haste is requested" (hurry, please) → "Hâte demandée" (spell name); "So I gathered" (so it seems) → "Alors j'ai rassemblé"; "more than one space" (two or more squares) → "une case ou plus".
  - **Subject/object reversal.** "You know what I know", "If I were you".
  - **Negation, wish and certainty confused.** "I hope ..." → "ce doit être ..."; "You can't return" → "Tu n'as pas besoin de revenir".
  - **Literal idioms.** "as far as I can throw one"; "rolls her eyes" → "roule des yeux" (lève les yeux au ciel).
  - **Onomatopoeia misread.** "Hawk! Ptooo!" (hawking and spitting) → "Faucon !".
  - **False friends**, and **"it" given the English gender** instead of the French noun's (l'épée → elle).
  - **Omitted sentences and additions** not in the source.
  - **Speaker swaps:** player-side lines translated as NPC lines.
- Register: the sheet is the authority, narration's he/she overrides it. Party lines follow the player character's gender through a gender token (add one in the patch if the engine lacks it). UI and narration stay in vous.
- Before applying a sheet entry to a same-named character, confirm identity from the introduction or location.
- Respect length limits and token rules. When fixing register, fix every pronoun, verb form, possessive and imperative in the line (tu as / ton / te / prends ↔ vous avez / votre / vous / prenez).
- Do not "fix" forms that are correct in the target variant (no space before ! in fr-CA; fin de semaine in fr-CA; week-end in fr-FR), or correct spellings of the other standard (évènement and événement are both correct).
- Final reply: count, breakdown by type, keys of the 3 most serious fixes only (no full text).

## Fixes not to apply
- Register fixes applied to a different character with the same name (giving a young female ghost another ghost's archaic vous).
- Names over the length limit; fixes that cut letters from a name or replace part of it with another word.
- Fixing a homograph general word to one glossary translation.
- Changing the spelling of only some entries so they no longer match the rest (if some entries cannot be fixed within limits, keep them all consistent).
- With English-keyed lookup, rewording a one-word shared fragment (verb "break" in DidX, standalone "more"/"less") for one context; every other use of that English changes too. Same for adding an article, elision or gender ending to a fragment inserted at run time.
- Rewriting a line shared by both player-gender paths into one gender.
- Conforming to general words in an auto-built bilingual table (capitalized ordinary words: Great, Around, A rope). Build those tables only from proper-noun-like terms: multi-word, all-capitalized entries.
- Conforming to bilingual tables that disagree with each other (Freehold vs Yd Freehold translated differently). Count which form dominates the current text, pick one, unify via manual.json (Caves of Qud).
- "Corrections" that turn one variant into the other (adding spaces before ! in fr-CA text, or replacing week-end with fin de semaine in fr-FR).
- Reviewer French that reads unnaturally. Where English leaves gender or relation open (cousin, friend, neighbor, singular they), decide in French (cousin/cousine, ami/amie), record it in the sheet, and rewrite the line by hand.

## Making sure the review is complete and lands in the right rows
- **Write the reading range as numbers in the request.** "Read to the end" is not enough: 3 of 44 reviewers stopped after about 500 of 1,650 lines and reported the job as done (Queen's Wish). Count the lines first and write, for example: `The file has 1782 lines: read it with offsets 1, 251, 501, ... (limit 250 each) until line 1782 and review every unit; stopping early is not acceptable.`
- **Require the last line number read in the reply**, and compare it and the number of tool calls with the file length. If it falls short, run the job again from the start.
- **Check that fixes did not shift to a neighbouring row.** After applying, compare each new text with the old text of the rows within 4 lines; high similarity to a neighbour means a shift. This was found in released patches (Geneforge 2 and 3). Tell reviewers to look for it as well.
- **Characters whose lines need a different voice get their own job.** Body jobs fix only part of a broken or dialect voice. Collect all lines of that character and review them together (Jagged Alliance).
- **Review what was added later.** For DLC or a new version, extract the pairs that were not in the earlier review and review only those (Caves of Qud).
- **Search term variants from the game's own name lists**, lower-case item names included. Capitalized words alone miss many. Run a separate term job for the units that contain variants, and tell reviewers which words are also used in a general sense.
- **If following the term table gives an unnatural sentence, suspect the table.**
- **Placeholders that the game fills with source text**: rewrite the sentence without them and record it as a manual fix, even if the token check complains.
- **Do not split sentences at key markers** into choice parts; the pieces end up in other sentences.
- **Check subtitle fixes against the sound.** A reviewer can be misled by an error in the transcription.
- **Same name, different person**: a name mentioned in dialogue may be the nickname of someone else (Jagged Alliance 2).
