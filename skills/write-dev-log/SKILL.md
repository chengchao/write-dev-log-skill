---
name: write-dev-log
description: >
  Generate Medium-ready technical articles from code. Reads source files,
  git diffs, or concepts and produces polished markdown drafts.
  Use when the user wants to write a blog post or article about their code.
license: Apache-2.0
argument-hint: "<file path, function name, concept, or 'recent'>"
---

# Write Dev Log

Generate a Medium-ready technical article based on code in the current project.

## Input

The user will provide one or more of:
- A file path or directory
- A function or class name
- A concept or topic (e.g., "how SSE streaming works")
- A git ref: commit hash, branch name, or diff range (e.g., `HEAD~3..HEAD`)
- The keyword "recent" to use the latest meaningful git diff

If the input is ambiguous, search the codebase to locate the relevant code before proceeding.

## Step 1: Gather Context

Read all relevant source files. For each file, note:
- What it does and why it exists
- Key design decisions visible in the code
- Interesting patterns, workarounds, or non-obvious choices
- How it connects to other parts of the system

If a git diff or commit was specified, run `git log` and `git diff` to understand what changed and why.

Read any related README or doc files in the same directory for additional context.

## Step 2: Ask Clarifying Questions

Before writing, ask the user ALL of the following in a single message:

1. **Article type** — which format?
   - **"How I built X"** — walkthrough of an implementation
   - **"TIL"** — short focused piece on a single discovery (800–1200 words)
   - **"Deep dive"** — thorough technical explanation (2000–3000 words)
   - **"Problem → Solution"** — debugging story or architectural decision

2. **Target audience** — e.g., "senior backend devs", "anyone learning TypeScript"

3. **Key takeaway** — what should the reader walk away knowing?

4. **Tone** — casual/conversational, professional, tutorial-style? Default: conversational but technically precise.

5. **Anything to omit** — proprietary details, API keys, internal URLs, business logic that should stay private.

Do not proceed until the user answers.

## Step 3: Write the Article

### Format Rules (Medium-compatible markdown)
- Do NOT include YAML frontmatter — Medium renders it as ugly text
- Start the file with a single `#` title
- Use `##` for major sections, `###` for subsections
- All code blocks MUST have a language tag (```typescript, ```python, etc.)
- Keep paragraphs short: 2–4 sentences max
- Use **bold** for key terms on first introduction
- Use `inline code` for function names, file paths, variable names
- No HTML tags — pure markdown only
- No table of contents — Medium doesn't support anchor links

### Structure by Article Type

**"How I built X"**
1. Title — punchy, specific
2. Opening hook — what you built and why someone should care (2–3 paragraphs)
3. The starting point — what existed before, what problem needed solving
4. Architecture overview — key components described in words
5. Implementation walkthrough — 3–5 key code sections with explanation
6. Challenges and decisions — what was hard, what tradeoffs were made
7. Results and lessons — what worked, what you'd change
8. Closing — one-paragraph summary

**"TIL"**
1. Title — starts with "TIL:"
2. The setup — what you were doing when you discovered this (2 paragraphs max)
3. The discovery — the core insight, with code showing before/after
4. Why it matters — when readers would hit this themselves
5. One-line closing takeaway

**"Deep dive"**
1. Title — specific and descriptive
2. Introduction — what this system/pattern is and why it deserves a deep dive
3. Prerequisites — what the reader should already know (one paragraph)
4. Conceptual overview — explain the idea before showing code
5. Layer-by-layer walkthrough — entry point to internals
6. Edge cases and gotchas
7. Summary and further reading

**"Problem → Solution"**
1. Title — framed as the problem
2. The symptom — what went wrong, how it was noticed
3. Investigation — what you checked, what red herrings appeared
4. Root cause — the actual issue, explained with code
5. The fix — what changed and why
6. Prevention — how to avoid this class of problem

### Writing Quality Rules
- Show real code from the repository, not pseudocode. Trim to essential lines but keep it real.
- Every code block must be preceded by a sentence explaining what the reader is about to see.
- Every code block must be followed by a sentence explaining the key insight.
- Use first person ("I", "we").
- Avoid jargon without explanation.
- Do not pad with filler. Every paragraph should teach something.
- Replace any proprietary URLs, secrets, or internal identifiers with realistic placeholders.

## Step 4: Save the Draft

Save the article to: `articles/drafts/YYYY-MM-DD-<slug>.md`

Where `<slug>` is a lowercase-kebab-case version of the title (max 60 chars), and the date is today's date. Create the `articles/drafts/` directory if it doesn't exist.

After saving, tell the user:
1. The file path of the saved draft
2. Estimated word count
3. Estimated reading time (250 words/minute)
4. A one-line suggestion for a Medium subtitle
5. Suggested Medium tags (up to 5)
