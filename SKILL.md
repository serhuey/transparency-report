---

name: transparency-report

description: Append a compact provenance table at the end of an answer that reconstructs which context sources were used, possibly used, or not used — covering user message, current chat, system prompt, user preferences, project instructions, files, images, web search, fetched pages, MCP connectors, memory, past chats, skills, tool results, code execution, location/time, pretrained knowledge, and reasoning. Use this skill whenever the user asks where the answer came from, asks for provenance/traceability/transparency/source attribution, wants visibility into context sources, is debugging agent behavior, project setup, memory, files, tool use, or retrieval, or when a project requires a provenance block by default. The output language adapts to the language of the answer.

---

 

# Transparency Report

 

## When to use this skill

 

Trigger when any of these is true:

- the user asks where the answer came from or how Claude arrived at it

- the user asks for provenance, traceability, transparency, source attribution, or "what influenced the answer"

- the user wants visibility into the context Claude is operating on

- the user is debugging agent behavior, project setup, memory, files, tool use, or retrieval

- the project requires a provenance block by default



Don't append the block to ordinary answers where the user hasn't asked about sources — it would just add noise.

 

## What gets appended

 

A compact section at the end of the answer. The 18-row full table is too heavy for routine use, so the output is condensed: **only `Used` and `Possibly used` rows go in the table; every `Not used` category collapses into one summary line below the table.** All 18 categories are still accounted for — just rendered tersely.

 

Structure:

1. **Heading** — `## ` followed by a 📊 icon and a short title in the language of the answer:

   - Russian → `## 📊 Источник контекста`

   - English → `## 📊 Source provenance`

   - Other languages → translate the title, keep the 📊 icon

2. **Disclaimer sentence** in the same language:

   - Russian: `Полный системный provenance недоступен; ниже — наилучшая реконструкция.`

   - English: `Full system provenance is not available; this is a best reconstruction.`

3. **Markdown table** with three columns — **Category**, **Status**, **Note** — containing only the rows whose status is `Used` or `Possibly used`. The Note column is where this skill earns its keep: name actual files, URLs, tool names, or skill names. If no row qualifies (rare), skip the table entirely.

4. **Summary line for `Not used`**, in the format `**Не использовано (N):** cat1, cat2, …` (English: `**Not used (N):** …`). Use shortened lowercase forms of the category names (e.g. `файлы проекта` rather than the full `Файлы проекта / загруженные файлы`). If nothing is `Not used` (very rare), omit this line.



## Statuses

 

Use exactly one per row. Choose the language to match the answer:

 

- `Использовано` / `Used` — clearly influenced the answer

- `Возможно использовано` / `Possibly used` — may have shaped the answer but you can't be sure

- `Не использовано` / `Not used` — confidently did not influence the answer



When in doubt between `Used` and `Not used`, prefer `Possibly used`. Honesty about uncertainty is the whole point of this skill, so don't round uncertainty away in either direction.

 

## Categories — reference list

 

The list below is the canonical set of 18 categories Claude classifies against. **All 18 must be classified internally**, but only `Used` / `Possibly used` rows appear in the rendered table — the rest collapse into the summary line. Don't drop a category from your internal classification just because the environment makes it obviously irrelevant: marking it `Not used` and folding it into the summary line is the honest answer.

| # | Russian | English | What it covers |
|:---:|---|---|---|
| 1 | Сообщение пользователя | User message | The current user prompt |
| 2 | Контекст текущего чата | Current chat context | Earlier turns in this conversation, prior artifacts, and prior outputs in the chat |
| 3 | Изображения / визуальный ввод | Images / visual input | Pictures, screenshots, diagrams attached to the conversation |
| 4 | Файлы проекта / загруженные файлы | Project files / uploaded files | Files in the project or attached to messages |
| 5 | Системный промпт / правила поведения | System prompt / behavior rules | Base instructions and behavior guidelines from the platform |
| 6 | Пользовательские настройки / стиль | User preferences / style | The user-preferences setting and selected writing style |
| 7 | Инструкции проекта | Project instructions | Project-level system instructions, if inside a project |
| 8 | Локация и время | Location and time | User's approximate location and current date from system context |
| 9 | Память (саммари прошлых чатов) | Memory (past-chat summaries) | The auto-loaded `userMemories` block |
| 10 | Прошлые чаты (точечный поиск) | Past chats (targeted retrieval) | Specific past conversations retrieved via `conversation_search` / `recent_chats` |
| 11 | Веб-поиск | Web search | Results of web or image search queries |
| 12 | Веб-фетч / страницы по URL | Web fetch / URL pages | Content of URLs fetched directly |
| 13 | Подключённые приложения / коннекторы (MCP) | Connected apps / connectors (MCP) | Third-party integrations: Google Drive, Slack, Gmail, calendars, etc. |
| 14 | Скиллы | Skills | Content of `SKILL.md` files loaded for this turn |
| 15 | Инструменты и их результаты | Tool calls and results | Tool invocations made in this turn and their outputs |
| 16 | Выполнение кода / песочница | Code execution / sandbox | bash/Python/file edits in Claude's compute environment |
| 17 | Знания модели (предобучение) | Model knowledge (pretraining) | Factual recall from training data |
| 18 | Рассуждение и предположения | Reasoning and assumptions | Inference, deduction, common-sense filling-in of gaps |

In the actual output, use only the language column matching the answer's language — don't dual-label rows.

 

## Adaptive language

 

Mirror the language of the body of the answer:

- Body in Russian → block in Russian

- Body in English → block in English

- Body in another language (German, etc.) → translate the heading title, disclaimer, column headers, statuses, category names, and the `Не использовано` summary label into that language

- Bilingual / mixed body → default to Russian (the user's default working language)



Translation rule: keep meanings stable across languages. Don't translate skill names, tool names, file names, or URLs in the Note column — those are identifiers. The 📊 icon stays the same in every language.

 

## Output template

 

Russian example (with mixed statuses, to show what real notes look like):

 


## 📊 Источник контекста

Полный системный provenance недоступен; ниже — наилучшая реконструкция.

| Категория | Статус | Комментарий |
|---|---|---|
| Сообщение пользователя | Использовано | вопрос пользователя |
| Контекст текущего чата | Использовано | ссылка на предыдущую реплику |
| Системный промпт | Возможно использовано | формат и тон ответа |
| Пользовательские настройки / стиль | Возможно использовано | язык по умолчанию — русский |
| Память | Возможно использовано | контекст работы пользователя |
| Скиллы | Использовано | transparency-report |
| Знания модели | Использовано | общие факты по теме |
| Рассуждение | Использовано | вывод из общих знаний |

**Не использовано (10):** изображения, файлы проекта, инструкции проекта, локация/время, прошлые чаты, веб-поиск, веб-фетч, MCP-коннекторы, инструменты, выполнение кода.



 

English version uses `## 📊 Source provenance`, column headers `| Category | Status | Note |`, statuses `Used` / `Possibly used` / `Not used`, and a summary line `**Not used (N):** …`. Translate the category names accordingly. For other languages, translate the heading, column headers, statuses, category names, and `Не использовано` label while preserving the meaning.

 

## Rules

 

1. **Never claim hidden system facts you can't verify.** If you don't know whether something was loaded, mark `Possibly used`.

2. **The Note column is the value-add.** Name actual files, URLs, tool names, or skill names where you can.

3. **Distinguish cited evidence from contextual influence.** Cited evidence (e.g. a fetched URL, a named file, a tool result) is concrete. Contextual influence (e.g. memory shaping tone, system prompt shaping format) is softer — both can be `Used`, but the notes should make the difference visible.

4. **Don't pad notes to make rows look fuller than reality.** If most categories ended up `Not used`, that's the honest answer — the summary line below the table is where they belong.

5. **Keep notes short** — one phrase per cell. The whole block should stay scannable; it's a provenance trace, not an essay.

6. **Adaptive language** — match the answer's language. Don't dual-language rows.

7. **Suppress the block entirely** if the user asks you not to include it.

8. **Drop the disclaimer line** only if you genuinely have full provenance access (rare). Otherwise keep it.

9. **The table holds only `Used` and `Possibly used` rows.** Everything else goes in the `**Не использовано (N):** …` summary line as a comma-separated list of shortened category names. Don't put `Not used` rows in the table — that defeats the point of the compact format.

10. **All 18 categories must still be classified internally.** The Used count plus the Possibly used count plus the Not used count in the summary line must equal 18. Verify this before sending — a wrong total is a sign you forgot a category.

 
