# Translation: English ↔ Persian

Use this file whenever the task is translating into or out of Persian, or
reviewing a translation. The style (خودمونی / معمولی / رسمی) is still chosen
first (`styles.md`). Translation adds one rule on top: **the reader must not
be able to tell the text was translated.**

## 1. Routes

| Request | Route |
|---|---|
| English → Persian | §2 workflow, then §3 pitfalls, then §5 review |
| Persian → English | §4 |
| Review or fix an existing Persian translation | §5 only, report before editing |
| Mechanics only (digits, ZWNJ, quotes) | `persian_cleanup.py --edit`, no rewriting |
| Look up one term | §6, answer in one line |

If the user does not say which route, infer it from the input and say which
one you took in a single short line.

## 2. English → Persian workflow

1. **Prepare.** Read the whole source first. List names, terms, numbers, units
   and any repeated phrase. Decide each term once and keep it for the whole
   text (§6). Note the source register and match it to a style.
2. **Draft by meaning, not by word order.** Read a sentence, put the source
   aside, say it as an Iranian would say it, then check nothing was lost.
3. **Review** with the lenses in §5.
4. **Deliver** the translation only, plus a short list of decisions the user
   may want to override (terms you chose, anything the source left unclear).
   Never silently drop or add information.

## 3. Pitfalls (translationese)

Each is a pattern that marks a text as translated. Fix at the sentence level.

1. **Passive overuse.** English passives become active or impersonal:
   «The file was deleted» → «فایل حذف شد» is fine, but «The report was written
   by the team» → «تیم گزارش را نوشت», not «گزارش توسط تیم نوشته شد».
   The «توسط» passive is the strongest single tell.
2. **«مورد … قرار گرفتن/دادن».** «مورد استفاده قرار گرفت» → «استفاده شد»،
   «مورد بررسی قرار دادیم» → «بررسی کردیم».
3. **Light-verb fossils.** «نمودن» → «کردن»; «گردید» → «شد»;
   «اقدام به ارسال نمود» → «فرستاد».
4. **«بر روی»** → «روی»; **«به منظور»** → «برای»; **«در خصوص»** → «درباره‌ی».
5. **It-clefts.** «It is the team that decided» → «تیم تصمیم گرفت» (add
   emphasis with word order or «همین»), never «این تیم بود که…» as a default.
6. **Chained «که» and «و».** English relative-clause chains get split into
   two or three short Persian sentences.
7. **Noun-stack compounds.** «customer data protection policy update» →
   «به‌روزرسانی سیاست حفاظت از داده‌ی مشتریان». Unpack from the right,
   join with ezafe and «از/برای».
8. **Pronoun repetition.** Persian verbs carry the person. Drop «من/ما/او»
   unless contrast or emphasis needs it.
9. **Literal idioms.** «at the end of the day», «game changer», «low-hanging
   fruit», «move the needle»: translate the point, not the picture, or use a
   real Persian idiom if one fits the register.
10. **Yes/no answers to negative questions.** «Don't you like it?» «Yes, I
    don't» has no one-to-one form. Answer with the content: «چرا، دوست دارم» /
    «نه، دوست ندارم».
11. **Sentence length.** Keep the source's information order only when it also
    sounds natural; Persian often wants the verb last and the new information
    at the end.
12. **Articles and plurals.** «a/the» are mostly dropped. Use «یک» only when
    "one" is meant. After a number the noun stays singular: «سه کتاب».

## 4. Persian → English

- Translate meaning, then restore the English the reader expects: explicit
  subjects, articles, plural nouns.
- Keep register: «رسمی» letter → formal English; «خودمونی» → conversational,
  with contractions.
- Ta'arof and politeness formulas («خدمت‌تان عرض می‌کنم», «قابل شما را ندارد»)
  are not translated word for word. Give the intended meaning and keep
  the courtesy level.
- Transliterate names with one fixed scheme, and keep the same spelling for
  the whole text. A name the user already spelled in Latin stays as given.
- Ezafe, ZWNJ and punctuation disappear in English. Dates convert per §7 of
  `locale-dates-numbers.md`.

## 5. Review lenses

After drafting, read the translation once per lens. Report findings in this
priority order: meaning errors, omissions or additions, terminology, grammar,
naturalness, orthography.

1. **Back-translation.** Mentally translate each sentence back. Anything that
   does not return to the source is a meaning change.
2. **Terminology.** Every term matches the glossary; no term appears under two
   Persian names.
3. **Grammar.** Verb agreement, ezafe chains, «را» placement.
4. **AI tells.** Run `references/writing-style.md` Part 2.
5. **Fluency.** Read aloud. A stumble means rewrite.
6. **Numbers and units.** Digits, separators, dates and units follow
   `locale-dates-numbers.md`. Never convert a unit unless the user asked;
   when asked, show both: «۵ مایل (حدود ۸ کیلومتر)».
7. **Faithfulness to strength.** Every «may», «likely», «at least», «up to»
   keeps its exact strength (`academic.md` §5.5 has the mapping table).

For mechanics, run `persian_cleanup.py --edit` then
`fa_lint.py --check --translationese`.

## 6. Terminology

- Keep one glossary table for the job: English term, chosen Persian term,
  note. Show it to the user when you made a choice they might not share.
- Prefer the Academy equivalent when one exists and is in real use («رایانه»
  is acceptable in formal text; in خودمونی «کامپیوتر» is what people say).
- Product names, code identifiers and UI labels the user will see on screen
  stay in the form they appear on screen. Put the Persian gloss in «گیومه»
  at first mention.
- Acronyms: give the Persian name once, then the acronym in Latin letters:
  «رابط برنامه‌نویسی کاربردی (API)».
- Never invent a Persian term when the field uses the English word. Mark
  the choice for the user.
