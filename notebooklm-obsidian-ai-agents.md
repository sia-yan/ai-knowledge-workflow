# NotebookLM + Obsidian + AI Agents

Build a personal knowledge system that feeds itself. Collect from the web, distill into Obsidian, feed NotebookLM, and get a daily topic list out.

## The idea

Three layers, each with one job:

- **Obsidian** is the base text. Everything you keep lands here first, in plain Markdown.
- **NotebookLM** is the working store. It answers questions over the sources you feed it.
- **AI agents** do the collecting, distilling, and drafting. You only decide direction and quality.

The product is a daily topic list.

## The loop

1. **Collect.** Pull from the platforms you follow, one source at a time. Start with the format you make (video, posts, articles), then expand.
2. **Distill.** For each useful source, write one note in Obsidian the same day: the conclusion, the source link, and the heat evidence (likes, views, bookmarks).
3. **Feed.** Send the distilled notes to NotebookLM in batches. Verify each batch shows ACTIVE.
4. **List.** Each day, produce a topic list from the knowledge base. Each item notes the heat evidence, the platform fit, and a reference case.
5. **Feedback.** The human picks topics and notes why each was picked. That feedback tunes the next day's ranking.

## Feeding NotebookLM

- NotebookLM has a public API (REST). It accepts OAuth 2.0 Bearer tokens, not API keys.
- It can create/list/rename notebooks and add sources. It cannot ask questions, delete sources, or generate Audio Overviews through the API.
- **X links fail.** Google cannot fetch X pages, so an X link added as a source stays FAILED. Distill the X post into Markdown text first, then feed the text.
- YouTube videos, official docs, and public articles can be fed by link directly.
- Sources added through the API cannot be deleted through the API. To remove one, delete it by hand in the web interface.

## The absorption method

New methods and tools only become default practice after four steps:

1. **Store.** The day you find it, write one line in Obsidian: what it is, where it came from.
2. **Try.** Use it once in a real task. Untried material stays reference only.
3. **Distill.** If the try worked, strip the tool name and keep the principle. Write it into a method note or a skill.
4. **Use.** Only once it has earned the place does it become a default practice.

Discard signals: the tool is dead, the API changed, the platform changed its rules, it failed repeatedly in real tasks, or a better method won a real try. Regularly ask NotebookLM to flag what is outdated, and verify the picks by hand. When discarding, delete the tool detail, keep one line of judgment, and mark the Obsidian note outdated and archived instead of deleting it.

## Roles

- **Human.** Sets direction, gives requirements, judges quality, makes the final call. Only steps in at key nodes, in plain language.
- **Agents.** One plans and coordinates; another executes and self-checks. Neither decides direction.

Quality acceptance has two layers: the executing agent self-checks first, then another agent independently verifies against the original. The human judges whether it is good and whether it passes.

## What not to do

- Do not forward another agent's work rewritten. Paste the original verbatim, including any uncertainty markers.
