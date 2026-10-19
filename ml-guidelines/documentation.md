# Writing Documentation

## Core idea

Readers come to docs with different goals. One is debugging, one wants guidance, and one just wants to get started. They also differ in experience and in how they like to learn. An API reference alone answers only "Which API do I need?" Good docs answer every question a developer might ask, and each question gets its own section:

| Reader's question                     | Section          |
| ------------------------------------- | ---------------- |
| How do I set it up?                   | Quickstart       |
| How do I use it effectively?          | Tutorials        |
| How do I solve a specific problem?    | How-to guides    |
| How does it work?                     | Explanations     |
| Which API do I need?                  | API reference    |
| What can I do with it?                | Examples         |
| How do I use it in production?        | Templates        |

**Before writing anything, decide which question the page answers and which section it belongs to.** Don't mix types. For example, a quickstart should not turn into a concept explanation. Not every project needs every section, so adapt the set to the product. A small REST API may not need an examples gallery.

---

## 1. Quickstart

**Goal:** Get the most basic working version running with the least friction. Quickstarts often decide whether a developer adopts the product.

- Keep it minimal, with no more than a couple of short paragraphs per step.
- Don't explain anything in place. Link to the API reference or concept pages instead.
- Write each step as a direct instruction with a command or code to run.
- Number the steps clearly.
- Pre-fill API keys and config values wherever possible.
- Prefer a single CLI install command over several manual steps.
- Write one quickstart per framework or technology. Several guides that work fully are better than one generic guide that mostly works.
- Run every step end to end after each change. A broken quickstart is worse than none.

## 2. Tutorials

**Goal:** A learning experience that goes deeper than the quickstart. The reader builds something real.

- Build something tangible, such as a mini-app whose patterns the reader can reuse.
- Use collaborative language like "we" and "let's", so you read as an experienced companion.
- Plan the topic order and the transitions between topics before writing.
- Start simple and add complexity step by step.
- Mention best practices briefly in context, and link to longer explanations. For example: "use `insert` rather than `upsert` when you explicitly create a new row, because it throws if the key already exists."
- Show, don't tell. Prefer runnable code, visuals, and interactive editors or quizzes where the platform supports them.
- End with a sense of achievement. The reader should have a working result they can extend.

## 3. How-to guides

**Goal:** Solve one specific problem as efficiently as possible, for someone who already uses the product.

- State the goal or end result at the very start.
- List prerequisites and the expected starting state.
- Source topics from real support questions, issues, and FAQs.
- Document workarounds when needed, with a visible disclaimer.
- Make guides discoverable with clear titles, searchable keywords, and an index page.
- Link to an example repo containing the finished code.
- Keep them short, often a few paragraphs and snippets. The code must still work.

## 4. Explanations (concepts)

**Goal:** Explain why the product exists, how it works, and the mental model a developer needs.

- Explain the underlying concepts and terminology.
- Describe the main features and benefits, and link to their detailed pages.
- Present realistic use cases, and link to implementations.
- Use diagrams where a picture is clearer than prose.
- Keep code snippets basic, and link to the API reference for details.
- **Be matter of fact.** Avoid marketing hype and state limitations honestly. Plain explanations build trust.

## 5. API reference

**Goal:** Give exhaustive, accurate technical detail for readers who already know what they're looking for.

- Lead each section with the simplest possible usage, then add optional features.
- After the first snippet, cover the most common use cases in clearly titled subsections.
- Have strong defaults. Present one recommended way first and mention alternatives briefly.
- Understand the API deeply before documenting it. Read the source, run it, and build a small demo. Gaps show up quickly.
- Anticipate where users will get stuck and address it inline.
- Document error types, edge cases, and limits, not just the happy path.
- Write for skimmers. Use a clear heading hierarchy and short comments inside code.
- Put props, arguments, and return values in tables with **name, type, required/optional, default, and description**. Give complex arguments their own section.
- Link every mentioned function, type, or feature to its own reference entry.
- For REST APIs, follow familiar OpenAPI-style conventions: method, path, params, request and response bodies, and snippets in several languages.

## 6. Examples

**Goal:** Small, focused demos that show what's possible and how to do it.

- Show one feature per example, and keep it simple.
- Always show the code. Use file tabs for multi-file examples.
- Snippets must work when copied and pasted as-is.
- Use a small repo instead when the example needs many files or server code.
- Setup should need at most one API key.
- Add live or interactive demos where possible.
- For non-visual products, a cheatsheet of common queries and patterns, each with a one-line explanation, often works better.

## 7. Templates

**Goal:** Complete, production-quality projects that users can clone and extend.

- Follow industry best practices, because the template becomes the user's starting point.
- Structure the template so it's easy to extend.
- Comment the code to explain what it does and why.
- Make setup easy with deploy buttons, CLI installers, and minimal environment variables.
- Provide a live preview.
- Note every bit of friction you hit while building the template, and feed it back into the docs, examples, and APIs.

---

## Writing checklist for every page

- [ ] I know which reader question this page answers, and it stays in one section type.
- [ ] The goal and prerequisites are clear from the first lines.
- [ ] The simplest working case comes first, and complexity is added gradually.
- [ ] Every code snippet is complete, correct, and copy-pasteable. I ran it or verified it against the source.
- [ ] Concepts are linked, not re-explained, and API names link to the reference.
- [ ] Headings, lists, and tables make the page easy to skim.
- [ ] Errors, limits, and gotchas are covered.
- [ ] The tone is plain and factual, with no hype, and limitations are stated honestly.
- [ ] I didn't invent APIs, options, or behavior. If I'm unsure, I check the code or flag it.

## Iterate

No documentation is perfect on the first pass. Treat docs as a product. Re-test guides after every change, turn recurring support questions into new pages, and refine based on user feedback, one revision at a time.
