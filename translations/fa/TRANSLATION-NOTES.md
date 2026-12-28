# Persian (fa) translation: notes

Translation by Moein Fatehi ([moeinfatehi](https://github.com/moeinfatehi) on GitHub).

**The English text is authoritative.** Where the Persian and English versions differ, the English text prevails. This translation is not an official OWASP publication, and it does not imply endorsement by OWASP or by the original authors.

## Source

- Upstream repository: https://github.com/OWASP/www-project-agentic-skills-top-10
- Upstream commit translated: `c85e0e936ffe3e9cca2b8803850dfd9b9fa14ece` (2026-12-12, "Merge pull request #108 from OWASP/announce-ctf-working-group")
- Translation date: 2026-12-19; terminology revised 2026-12-28

## Scope

| File | Source | Notes |
|---|---|---|
| `README.md` | `README.md` lines 1–121 | Opening part only (badges, quick links, overview, problem, risk summary); other sections link to the English README |
| `top10.md` | `top10.md` | Visual overview; lifecycle diagram mirrored right-to-left |
| `ast01.md` … `ast10.md` | `ast01.md` … `ast10.md` | Full text; reference lists kept in English |
| `checklist.md` | `checklist.md` | Full text; check IDs (1.1 … 10.6) kept in Latin digits |
| `GLOSSARY.md` | (new) | English term, Persian term, reason |
| `TRANSLATION-NOTES.md` | (new) | This file |

Not translated: `index.md`, `universal-skill-format.md`, `risk-assessment.md`, `mappings.md`, the case studies and the other supporting pages. Links to them point to the English pages.

## Conventions

- **Faithful translation.** Claims, figures and dates are translated as written, not corrected. Inconsistencies noticed in the English source are reported to the project separately, not fixed in the translation.
- **Source pointer.** Each translated page starts with one line that links to its English original, names the source commit, states that the English text prevails, and links the licence.
- **Translator's notes** are marked as such («یادداشت مترجم»). There is one in `README.md` (what the file covers) and one in `ast10.md` (the meaning of the `risk_tier` levels in the code comment).
- **Latin script kept for** identifiers, code, file names, YAML keys, CVE/CWE/ASVS/LLM IDs, URLs, tool, product and company names.
- **Digits:** Persian digits in prose (with `٫` decimal and `٬` thousands separators and `٪`); Latin digits inside identifiers, versions, code and check IDs.
- **Quotes:** «گیومه» for Persian quotations; English quotation marks stay inside code.
- **Orthography:** Persian ی/ک only; ZWNJ (U+200C) for affixes and compounds; ezafe after silent ه is left unmarked («زنجیره تأمین»), the common convention.
- **Front matter:** `layout`, `tags`, `level`, `type` kept; `title` translated; added `lang: fa`, `dir: rtl` and `source:` pointing at the English page. `README.md` and `checklist.md` also get front matter so that they render with the site theme.
- **Checklist headings:** the English severity badge (for example `Critical`) is rendered as a Persian word in parentheses, for example «(بحرانی)». The severities themselves are unchanged.
- **RTL wrapping:** each page body sits in `<div dir="rtl" lang="fa" markdown="1">`. Each fenced code block sits in `<div dir="ltr" markdown="1">` so code stays left-to-right. Code, including code comments, is unchanged.
- **No bidi control characters.** No LRM/RLM/LRI/PDI or other invisible format characters were inserted. AST04 and AST08 treat invisible and bidi characters as an attack indicator, so a Persian page full of them would trip the project's own advice and any scanner that follows it. Bidi is handled with backticks, phrasing and markup instead. Suggested site CSS for fa pages: `code { unicode-bidi: isolate; direction: ltr; }`.
- **Ordered lists** use ASCII `1.` markers so Markdown parses them as lists. Suggested site CSS for fa pages: `ol { list-style-type: persian; }` so the rendered numbers are Persian.
- **Links:** relative links between translated pages stay inside `translations/fa/`; links to untranslated pages point to `../../<page>`. Card links in `top10.md` point to `/www-project-agentic-skills-top-10/translations/fa/astNN.html`.
- **top10.md layout:** the lifecycle SVG is mirrored (phase 1 on the right, arrows pointing left); card CSS uses logical properties (`border-inline-start`, `margin-inline-start`); letter-spacing and upper-casing removed from the Persian severity pills, because letter-spacing breaks Persian joining.

## Terminology choices (the key ones)

Full list with reasons in `GLOSSARY.md`.

| English | Persian |
|---|---|
| skill / agent / agentic | مهارت / عامل / عامل‌محور |
| Supply Chain Compromise | نفوذ به زنجیره تأمین |
| Over-Privileged Skills | مهارت‌های دارای دسترسی بیش از حد |
| Update Drift | انحراف به‌روزرسانی |
| No Governance | نبود حاکمیت |
| prompt injection | تزریق پرامپت |
| sandbox | سندباکس |
| payload | بار مؤثر |
| credential | اعتبارنامه |
| privilege / least privilege / privilege escalation | دسترسی / اصل حداقل دسترسی / ارتقای سطح دسترسی |
| untrusted | غیرقابل‌اعتماد |
| exfiltrate / exfiltration | خارج‌کردن غیرمجاز / خروج غیرمجاز |
| override | بازنویسی |
| artifact | مصنوعات |
| cryptographic signing | امضای دیجیتال |
| deserialization | سریال‌زدایی |
| verification / validation | راستی‌آزمایی / اعتبارسنجی |
| inventory | سیاهه |
| rug pull | راگ‌پول (explained at first use) |

## AI assistance

The first draft of this translation was produced with an AI assistant. Terminology and technical fidelity were then checked in two separate review passes: one on Persian language and terminology, and one on technical fidelity against the English source (meaning, structure, numbers, identifiers, code blocks and links, plus a local build of the site). Both review passes were also AI-assisted. The terminology was then revised, and the changed lines were re-read against the English in a further AI-assisted pass. These notes do not claim a full human read-through of the text. Moein Fatehi made the terminology decisions, submits this translation and takes responsibility for its content.

## Licence and attribution

This is a Persian (fa) translation of the **OWASP Agentic Skills Top 10** (https://github.com/OWASP/www-project-agentic-skills-top-10, commit `c85e0e9`) by the OWASP Agentic Skills Top 10 project leads and contributors, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Translation by Moein Fatehi. Changes from the original: translated into Persian; right-to-left markup added; the lifecycle diagram in `top10.md` mirrored; relative links adjusted for `translations/fa/`; a source pointer added to each page; front matter added to `README.md` and `checklist.md`; a glossary and these notes added. The translation is licensed under the same licence, CC BY-SA 4.0.
