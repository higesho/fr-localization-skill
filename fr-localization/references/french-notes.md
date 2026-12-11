# French reference notes (sourced)

Facts the other files rely on, with their sources. Where sources disagree, both are given; pick one per title and record it in the style sheet. Items marked *unverified* are common knowledge that no source checked here states.

**Policy: follow the target culture.** Write the French a player in France, Québec, Belgium or Switzerland expects: grammatical gender, the speaker's own forms, the address forms of the setting. Inclusive-language guidance in vendor style guides (epicene rewording, doublets, point médian, iel) is not adopted as a default; characters keep the gender the original gives them, and player-gender lines get one string per gender.

**Corporate style guides are not the culture.** MS-* and NF-* describe Microsoft's and Netflix's house styles. Where they match what French speakers read every day (vous toward the user, « », accented capitals) they are useful; where they do not (Netflix France drops « » for " "; Microsoft's inclusive-language section; Microsoft's ban on semicolons and em dashes), the default is actual usage: games and platform UIs published in the market, books and comics, dictionaries and language bodies (Académie française, OQLF).

## Sources
| Short | Source |
|---|---|
| MS-FR | Microsoft French (France) Localization Style Guide — https://aka.ms/french-france-styleguide |
| MS-CA | Microsoft French (Canada) Localization Style Guide — https://aka.ms/french-canada-styleguide |
| NF-GEN | Netflix Timed Text Style Guide: General Requirements — https://partnerhelp.netflixstudios.com/hc/en-us/articles/215758617 |
| NF-FR | Netflix French (France) Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/217351577 |
| NF-CA | Netflix French (Canada) Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/42738240066835 |
| AF | Académie française, https://dictionnaire-academie.fr/ : article/QDL005 (accented capitals), DNP0001 (ordinals), QDL078 (septante), DNP0436 (courriel), annexes/rectifications-orthographe |
| OQLF | Office québécois de la langue française, Banque de dépannage linguistique (vitrinelinguistique.oqlf.gouv.qc.ca): capitals 21438, spacing table 22039, ordinals 24271, abbreviations 21792, elision 21737 / 21745, rectifications FAQ 23275, courriel fiche 8353974, numérique 22953 |
| WP | French Wikipedia "Espace insécable" (cites Imprimerie nationale, *Lexique des règles typographiques*), "Rectifications orthographiques du français en 1990", "AZERTY" |
| CULT | French Ministry of Culture, video-game lexicon (official terms, JO references) — https://www.culture.gouv.fr/lexique-des-jeux-videos/ |
| CLDR | Unicode CLDR JSON 49 (numbers, ca-gregorian, delimiters for fr, fr-CA, fr-BE, fr-CH; plurals, ordinals) — https://github.com/unicode-org/cldr-json |
| CP | Unicode mapping tables — https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/PC/ (CP437, CP850, CP863), .../WINDOWS/CP1252.TXT, https://www.unicode.org/Public/MAPPINGS/ISO8859/ |
| KB | Microsoft, Default input profiles in Windows — https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/default-input-locales-for-windows-language-packs |
| STEAM | Steam client strings steamui_french.txt, overlay_french.txt — https://github.com/SteamDatabase/SteamTracking |
| MC | Minecraft Java 1.21.10 fr_fr.json / fr_ca.json — https://github.com/InventivetalentDev/minecraft-assets |
| WES | Battle for Wesnoth fr.po (community) — https://github.com/wesnoth/wesnoth |
| PS | PlayStation support pages /fr-fr/ and /fr-ca/ — https://www.playstation.com/fr-fr/support/hardware/ps5-manage-storage-space/ |
| NIN | Nintendo France support — https://www.nintendo.com/fr-fr/Assistance/ |
| SRD | Wizards of the Coast, SRD 5.1 in French (CC-BY, 2023) — https://media.wizards.com/2023/downloads/dnd/SRD_CC_v5.1_FR.pdf |
| ADD | AideDD (community D&D reference, publisher history) — https://www.aidedd.org/dnd-5/dnd-5-en-vf/ |
| FNAC | Interview with French game translators — https://leclaireur.fnac.com/article/419345 |
| EXP | e2f, English-to-French expansion — https://e2f.com/news/english-to-french-expansion-factor ; IBM text-expansion table (as in the base skill) |
| ICU | ICU MessageFormat — https://unicode-org.github.io/icu/userguide/format_parse/messages/ |

## Spelling and capitals
- **Accented capitals:** accents have full spelling value; capitals keep accents, diaeresis and cedilla, including À and all-caps words (AF, OQLF). Acronyms and initialisms take none (OQLF: UQAM; NF-FR/NF-CA: CIA, OTAN). NF-FR and NF-CA require accented capitals in subtitles ("ACCÈS INTERDIT").
- **1990 rectifications:** published in the *Journal officiel* (Documents administratifs), December 1990. The Académie recommends without imposing; both spellings are correct (AF, OQLF). France: reference spelling in schools since 2016, traditional still accepted (OQLF FAQ). Belgium: priority in teaching since 2008–09 circulars; Switzerland teaches only rectified spelling from 2023 (WP). Québec: optional in schools, both accepted; OQLF writes its BDL in it. WP: most publishers do not yet follow it. Examples: ognon, nénufar, évènement, paraitre, entrainer (no circumflex on i/u).
- **Ordinals:** 1er, 1re, 2e, 3e…; 2d/2de allowed; plural 1ers, 2es; "2ème", "2nde", "8ème" are wrong (AF, OQLF). Letters are superscript where possible, on the line otherwise (OQLF). MS-FR: 1er, 1re, 2e.
- **Abbreviations:** M., Mme, Mlle, Dr, no / nos (numéro, only after a noun; # discouraged) (OQLF, NF-FR). Abbreviated forms of address only when speaking about someone, not to them (OQLF). MS-FR: UI abbreviations cut after a consonant and end with a period (suppl.); plural abbreviations take no -s.
- **Elision (OQLF):** mandatory for le, la, je, me, te, se, ce, de, ne, que, jusque before a vowel or mute h; si only in s'il/s'ils. Forbidden before aspirated h (la hache, le héros), huit, onze, oui, yacht-type words, and before a number written in digits; ma/ta/sa become mon/ton/son before a vowel (mon épée).
- **Contractions** de+le=du, de+les=des, à+le=au, à+les=aux (standard grammar; no OQLF page found beyond a stub).

## Punctuation and spaces
| | France | Québec | Switzerland |
|---|---|---|---|
| before ; ! ? | narrow no-break space U+202F (Imprimerie nationale via WP); a regular no-break space is now common | none (narrow space optional) (OQLF, MS-CA, NF-CA) | narrow no-break per WP; a Swiss school guide drops it |
| before : | no-break space U+00A0 | no-break space | as France |
| « » | « » with no-break spaces inside | same (OQLF) | « » (CLDR alternates ‹ ›) |
| before % and currency | no-break space (50 %, 5 000 €) | no-break space (37,83 $) | CLDR: 50% (no space) |
- MS-FR: no-break space (it names U+00A0, not U+202F) before ; ! : ? and %; avoid semicolons and em dashes (house style); apostrophe ’.
- Minecraft fr_fr spaces before ! and ? in every string but with ordinary spaces; fr_ca never spaces before ! and almost never before ?, but keeps the space before : (MC). STEAM fr spaces before ? and :.
- NF-FR: space before ? ! and around :, double quotes " " with no inner spaces (no « »). NF-CA: no space before ? ! ;.
- CLDR quotes: fr « » then « »; fr-CA « » then ” “; fr-CH « » then ‹ ›.

## Address and register
- Platforms and games address the player as **vous**: STEAM (about 315 vous lines to a handful of tu), PS fr-fr and fr-ca, NIN, MC fr_fr and fr_ca ("Vous êtes mort(e) !"), SRD. MS-FR and MS-CA: vous, user agreement masculine, avoid "on"; games may take an informal tone.
- MC fr_ca uses tu only in joke advancement titles. No source checked here documents tu toward the player in French UI; character dialogue (NPC to player, between companions) uses tu or vous per relationship, and translators check that characters do not switch (FNAC).

## Runtime text (ICU, CLDR)
- CLDR plural (fr, all regions): "one" = 0 and 1 (and 0.0–1.5): "0 pièce d'or", "1,5 kilo". "many" for exact millions: "1 million de pièces". Ordinal categories: one (1er) and other.
- Put gender `select` outermost, `plural` inside, a complete sentence in each branch (ICU). MS-FR: find out what each placeholder holds; no rule on elision with variables.

## Text expansion
- e2f: about 15–20%, or 15–25% (~20% average) in running text; short titles far more (+43% in one example). IBM table for short strings (≤10 chars +100–200%). No source found for a French-specific 30%.

## Encodings (CP; letters checked against the tables)
| Code page | French letters missing |
|---|---|
| CP437 | À Â È Ê Ë Î Ï Ô Ù Û Ÿ œ Œ (has É Ç Ü Æ æ ÿ « ») |
| CP850 | œ Œ Ÿ |
| CP863 (DOS Canada-French) | œ Œ æ Æ ÿ Ÿ (all other capitals present; É 90, È 91, Ê 92, À 8E, Ç 80) |
| cp1252 | none; Œ 8C, œ 9C, Ÿ 9F, “ ” ‘ ’ — … in 80–9F |
| ISO-8859-1 | œ Œ Ÿ and € |
| ISO-8859-15 | none for letters (Œ BC, œ BD, Ÿ BE); no “ ” — … |
| Mac Roman | none (œ CF, Œ CE) |
- None of these code pages has U+202F; only cp1252/8859-1/-15 and Mac Roman have U+00A0 (A0 / CA).
- Windows language IDs (KB): fr-FR 0x040C, fr-BE 0x080C, fr-CA 0x0C0C, fr-CH 0x100C, fr-LU 0x140C.
- Keyboards (KB, WP): France AZERTY (0000040C): A/Q and Z/W swapped, M beside L, digits need Shift, no É Ç capitals or œ « » on the traditional layout (the 2019 AFNOR layout adds them). Belgium AZERTY (0000080C). Canada: Canadian French QWERTY (00001009). Switzerland and Luxembourg: Swiss French QWERTZ (0000100C). Games reading scan codes put WASD on ZQSD for AZERTY players; key names printed in text must match the key the player presses.

## Locale formats (CLDR unless noted)
| Item | fr-FR | fr-CA | fr-BE | fr-CH |
|---|---|---|---|---|
| Number | 1 234,5 (U+202F group) | 1 234,5 (U+00A0) | 1 234,5 (U+202F) | 1'234,5 (CLDR 49 apostrophe) |
| Currency | 1 234,56 € | 1 234,56 $ | 1 234,56 € | 1 234.56 CHF (currency decimal point in CLDR 49) |
| Percent | 50 % | 50 % | 50 % | 50% |
| Short date | 31/12/2026 | 2026-12-31 | 31/12/26 | 31.12.26 |
| Time | 18:30; prose 18 h 30 (NF-FR 14 h / 14h10) | 18 h 30 (CLDR short HH 'h' mm; NF-CA 14 h 10) | 18:30 | 18:30 |
- Long date 31 décembre 2026 everywhere; month and weekday names lowercase (CLDR). Belgium and Switzerland say septante, nonante; Switzerland also huitante (AF; which cantons: *unverified*).

## Subtitles (NF-GEN, NF-FR, NF-CA)
- 42 characters per line, 2 lines, bottom-heavy; adults 17 cps, children 13 (SDH 20/17); 5/6 s to 7 s.
- Dual speakers: "- " (hyphen + space) on each line. One … character; a subtitle continuing a sentence starts with "…" + no-break space (NF-FR). Italics for voices from outside the scene and lyrics; never for emphasis.
- Spell out 1–10 and any number starting a sentence; four-digit numbers grouped except years (optional in NF-CA).
- Never split article/adjective from noun, first/last name, subject pronoun/verb, auxiliary, reflexive pronoun or negation from the verb (NF-GEN).

## Game terms
| English | fr-FR | fr-CA if different | Source |
|---|---|---|---|
| Settings | Paramètres | | STEAM, PS, WES |
| Options / Controls | Options / Contrôles | | MC |
| Controller | Manette (Contrôleur in Steam) | manette de jeu | PS, STEAM |
| Continue | Continuer | | STEAM, WES |
| Save / Save Game | Sauvegarder / Sauvegarder la partie | | WES, MC |
| Load Game | Charger une partie | | WES |
| Save data | données sauvegardées (PS), données de sauvegarde (NIN) | | PS, NIN |
| Quit / Quit Game | Quitter / Quitter la partie | | STEAM, WES |
| Delete | Supprimer | | STEAM, PS, WES |
| Download / Upload | Télécharger / Envoyer, Mettre en ligne | télécharger en amont (PS) | STEAM, PS |
| Screenshots | Captures d'écran | | STEAM, PS, NIN |
| Achievements | Succès (Steam), Trophées (PS), Accomplissements (Wesnoth) | | STEAM, PS, WES |
| Inventory / Library | Inventaire / Bibliothèque | | STEAM, MC |
| Key bindings / Hotkeys | Assignation des touches / Raccourcis clavier | | MC, WES |
| HP / XP | PV / XP | | WES |
| Experience level | niveau d'expérience | | MC |
| Attack damage / Armor | points d'attaque / points d'armure | Dégâts d'attaque / Armure | MC |
| Item / Drop | objet / jeter | item / dropper (anglicisms in MC fr_ca) | MC |
- Official terms (CULT; binding only on State bodies): jouabilité (gameplay), contenu téléchargeable additionnel (DLC), accès anticipé, appariement de joueurs, écran fragmenté, cinématique, coffre-surprise (loot box). Recommendations, not proof of usage.
- Québec (OQLF): courriel, clavardage, pourriel, baladodiffusion, fin de semaine, numérique (not digital). France also officially recommends courriel (JO 2003; AF says courriel, not e-mail).

**D&D 5e (SRD, official, 2023 CC-BY):** points de vie (pv), Classe d'armure (CA), jet de sauvegarde, Dés de vie, bonus de maîtrise, emplacement de sort, sort mineur, Facteur de puissance (FP), DD, points d'expérience (PX); Force, Dextérité, Constitution, Intelligence, Sagesse, Charisme (FOR DEX CON INT SAG CHA); Loyal bon (LB), Neutre bon (NB), Chaotique bon (CB), Loyal neutre, Neutre, Chaotique neutre, Loyal mauvais, Neutre mauvais, Chaotique mauvais; Elfe, Nain, Halfelin, Gnome, Demi-elfe, Demi-orc, Drakéide, Tieffelin; Barbare, Barde, Clerc, Druide, Ensorceleur (Sorcerer), Guerrier, Magicien (Wizard), Moine, Occultiste (Warlock), Paladin, Rôdeur, Roublard; coins pc, pa, pe, po, pp. Publishers (ADD): Black Book Éditions 2017, Asmodee 2020, Wizards in-house from 2021 (revised terms); 2024 rules say espèce for race. AD&D 2e (Baldur's Gate era): TAC0 kept as is (Beamdog forum, community).

## False friends (common translator knowledge; *unverified* here)
actually ≠ actuellement (en fait), eventually ≠ éventuellement (finalement), realize ≠ réaliser in the sense "notice" (se rendre compte), library ≠ librairie (bibliothèque), definitely ≠ définitivement (sans aucun doute), sensible ≠ sensible (raisonnable), support ≠ supporter (soutenir), achieve ≠ achever (accomplir), control ≠ contrôler (vérifier vs commander), character ≠ caractère (personnage).

## Not yet confirmed by a source checked here
Nouvelle partie (New Game) and Charger (Load) as single labels, PM for mana points, Niv. as the abbreviation of niveau, tu toward the player in games for young audiences, Québec tutoiement in local game UIs, AD&D 2e official French terms (Descartes/TSR era), which Swiss cantons use huitante, Québec words used as lint flags (magasiner, char, cellulaire, présentement), how widely fr-CH uses the CLDR 49 apostrophe grouping, MS-DOS country code-page pairings (France 850/437, Canada 863/850).
