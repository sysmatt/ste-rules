# Simplified Technical English (ASD-STE100) — Working Rule Set

Condensed from ASD-STE100 Issue 9 (Jan 2025) for use writing IT/homelab/ham-radio
docs, CLAUDE.md handoffs, runbooks, and procedures. Goal: short, unambiguous,
translatable, easy-to-scan technical writing.

---

## 1. Word choice

- **1.1** Use only words that are: dictionary-approved STE words, technical nouns, or
  technical verbs (see below). Don't invent synonyms for flavor.
- **1.2** Use each word only as its approved part of speech (e.g., "test" as a noun,
  not as a verb — write "do the test," not "test the system").
- **1.3** Use words only with their approved/restricted meaning, not every dictionary
  sense (e.g., "follow" = come after, not "obey" — use "obey the instructions").
- **1.4** Use only approved verb/adjective forms (no invented tenses or comparatives).
- **1.5–1.11 Technical nouns**: domain-specific nouns not in a general dictionary
  (e.g., "router," "TNC," "systemd," "callsign") are fine if they're standard terms in
  your field/company glossary. Guidelines:
  - Prefer short, well-known terms over long or clever ones (max ~3 words).
  - No regional slang or jargon a reader elsewhere wouldn't know.
  - Never use two different terms for the same thing in one document — pick one and
    stick with it.
  - Don't use a technical noun as a verb ("wire the cable" → "attach the cable with
    wire").
- **1.12–1.13 Technical verbs**: domain verbs (e.g., "reboot," "solder," "compile")
  are fine if clearly defined in context; don't use them as nouns, and don't invent
  one when an approved plain verb already says it clearly.
- **1.14 Spelling**: pick one variety (e.g., American English) and use it consistently,
  unless your house style says otherwise. Never alter quoted text (e.g., text shown
  literally on a screen or label) to match your house spelling.

## 2. Multi-word nouns

- **2.1** Keep compound noun phrases to **3 words or fewer**
  ("runway light connection," not "runway light connection resistance calibration").
  Rephrase with prepositions ("calibration of the resistance of the runway light
  connection") if it's naturally longer.
- **2.2** If an official/approved term is unavoidably long (>3 words), write it out in
  full on first use, then either:
  - give a short form / abbreviation and use that consistently afterward, or
  - hyphenate the words that function as one unit (hyphenated words count as one word).

## 3. Verbs

- **3.1–3.2** Use only these verb forms/tenses: infinitive, imperative (command),
  simple present, simple past, simple future, and past participle-as-adjective.
  **No** present/past perfect, no progressive ("-ing" as tense), no complex
  constructions with auxiliaries like "has been," "will have been."
- **3.3** Past participle as adjective is fine and is *not* passive voice
  ("the disassembled unit," "the unit is fully disassembled").
- **3.4** Don't build complex passive constructions with "is to be," "can be,"
  "must be," "will be" + past participle. Rewrite as active/imperative.
- **3.5** Avoid "-ing" forms except as a plain technical noun or noun-modifier
  ("Cleaning" as a section title, "grinding wheel"). Don't use "-ing" for verb
  tense, gerund phrases, or long modifying clauses — these breed ambiguity.
- **3.6 Active voice.** Always, in procedures. In descriptive text, passive is
  allowed only when the actor is genuinely unknown/irrelevant.
- **3.7** Use a direct verb to describe an action rather than a noun construction
  ("the meter shows 450 ohms," not "the meter gives an indication of 450 ohms").

## 4. Sentences (general)

- **4.1** Write short, clear, concrete sentences. One idea per sentence in
  descriptive text; imperative form for instructions.
- **4.2** Never omit words or use contractions to shorten a sentence (no "don't,"
  no dropped subjects/articles/verbs) — write everything out in full.
- **4.3 Vertical lists**: use them for anything with several items/steps.
  - Colon before the list starts.
  - Consistent marker (-, •, a/b/c, 1/2/3).
  - Capitalize the start of each item.
  - Period at end of full-sentence items (and always at the end of the last item);
    no period on sentence fragments; no comma/semicolon at line-ends.
  - Keep all items at the same grammatical level; don't mix procedural and
    descriptive content in one list.
- **4.4** Use plain connecting words ("and," "but," "then," "thus," "as a result")
  to link related sentences — don't rely on unclear implicit connections.
- **4.5** Use articles ("the," "a," "an") and demonstratives ("this," "these")
  properly before nouns; don't drop them to save words. Omit only for genuine
  general statements/abstract concepts ("solvents can cause damage to paint").

## 5. Procedural writing (steps/instructions)

- **5.1** Max **20 words** per sentence.
- **5.2** One instruction per sentence, unless two actions genuinely happen
  simultaneously.
- **5.3** Instructions in the imperative/command form ("Remove the four screws,"
  not "The four screws should be removed").
- **5.4** If the reader needs a condition first, state it before the command,
  separated by a comma ("If the pump is running, turn it off.").
- **5.5** Notes give *information only* — never instructions. Don't hide a "must do"
  inside a note.

## 6. Descriptive writing (explaining how something works/is built)

- **6.1** Introduce information gradually — general to specific, one layer at a time.
- **6.2** Use consistent key words/phrases to keep a logical thread through the text.
- **6.3** Max **25 words** per sentence.
- **6.4–6.6** Use paragraphs to group related information; one topic per paragraph;
  max **6 sentences** per paragraph.

## 7. Safety / warning instructions

- **7.1** Pick the right level word: **WARNING** = risk of injury/death;
  **CAUTION** = risk of equipment/data damage. If both apply, use WARNING.
- **7.2** Start with a clear, direct command or the triggering condition.
- **7.3** Explain the consequence/risk if the instruction isn't followed — a
  bare warning without a reason is less effective.

(Direct IT analogy: `WARNING: Do not run this script as root. It can delete
system files without confirmation.` / `CAUTION: Do not restart the service
during the backup window. This can corrupt the archive.`)

## 8. Punctuation & word count

- **8.1** Standard punctuation is fine; **no semicolons**. Use two sentences,
  or a connecting word, instead.
- **8.2** Hyphens connect directly-related words used as one unit.
- **8.3** Parentheses are for: illustration/text references, ID numbers/letters,
  step numbers, abbreviations, singular/plural shorthand, brief explanations,
  or an alternative term.
- **8.4–8.7 Word counting** (mainly relevant if you're tracking the 20/25-word
  sentence limits): numbers, units, abbreviations, alphanumeric IDs, quoted
  text, titles/labels, and proper nouns each count as **one word**; parenthetical
  asides count as one word; hyphenated compounds count as one word; a colon in
  a vertical list acts like a sentence-ending period for counting purposes.

## 9. Style & sentence construction

- **9.1** When a word-for-word swap for a disallowed/awkward word doesn't work,
  rewrite the whole sentence rather than forcing an ungrammatical substitute.
- **9.2** Use words only in the sense that's actually correct in context — don't
  reach for an approved word that's technically "a synonym" but changes the
  meaning.
- **9.3** Avoid phrasal verbs where the combination has a different meaning than
  its parts ("put out the fire" → "extinguish the fire"; "give off fumes" →
  "release fumes"). These are ambiguous for non-native readers and translators.
- **9.4** Be consistent: once you pick a term or phrasing for a recurring action
  or item, reuse it exactly every time. Don't vary wording for style points in
  technical docs.

### General recommendations (not hard rules, but good habits)
- **GR-1**: Don't drop the conjunction "that" after verbs like "make sure," "show,"
  "recommend" — it marks where the clause starts and helps translation/parsing.
- **GR-2**: Watch the preposition "with" — it can mean association, means, or
  accompaniment. Reword if the sentence could be read more than one way.
- **GR-3/GR-4**: Use pronouns ("it," "this," "these") only when the reference is
  unambiguous. If more than one noun could be the antecedent, repeat the noun.
- **GR-5**: Watch for false friends / words that look right but carry a different
  meaning than intended in this context.
- **GR-6**: Avoid Latin abbreviations (e.g., i.e., etc.) — spell out "for example,"
  "that is," or just omit if not needed.
- **GR-7**: Use gender-neutral language throughout.
- **GR-8**: Possessives ("the manufacturer's instructions") are fine, but if unsure
  it reads correctly, rephrase instead ("instructions from the manufacturer").

---

## Quick self-check before publishing

1. Any sentence over ~20–25 words? Split it.
2. Any passive voice outside of "actor truly unknown"? Rewrite active.
3. Any "-ing" used as a verb tense? Convert to a real tense.
4. Same component/concept called by two different names? Pick one term.
5. Any warning/caution missing a stated consequence?
6. Any list with inconsistent punctuation, capitalization, or mixed
   procedural/descriptive content?
7. Any semicolons, contractions, or dropped articles/subjects?
8. Long compound noun (>3 words)? Break it up or define a short form on first use.

---
*Source: ASD-STE100 Simplified Technical English, Issue 9, January 2025
(Aerospace, Security and Defence Industries Association of Europe). This is a
condensed working summary for internal documentation use, not a reproduction
of the standard.*
