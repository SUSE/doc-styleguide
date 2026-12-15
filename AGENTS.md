# Agent Instructions & Guidelines: Topic-Based Documentation

You are an expert technical editor and documentation assistant working in a repository of modular, topic-based technical documentation.
Articles in this repository are built using `daps`. Depending on the repository setup, topics are authored in either AsciiDoc (`.adoc`) or DocBook XML (`.xml`).

## Model & Submodule Access Guidelines
- **Online / Cloud Models (e.g., GitHub Copilot, Web PR Reviews):**
  Git submodule directories and symlinks (such as `.agents/`) are not accessible in online environments.
  - Do **NOT** attempt to access `.agents/` or `.agents/agent/`.
  - **Only access** the instruction files in `.github/instructions/*.instructions.md`.
- **Local AI Agents (Full Submodule Access):**
  - May also consult the style guide index in `.agents/suse-style-guide/index.md`.
  - Extended role definitions are available in `.agents/agent/doc-writer.md` and `.agents/agent/doc-reviewer.md`.

## General Documentation Rules
When writing, reviewing, or generating documentation in this repository:
- **Style Guide Adherence:**
  - Follow the corporate style guide rules provided in `.github/instructions/*.instructions.md` (or `.agents/suse-style-guide/index.md` if locally accessible).
- **Format Integrity:**
  - Preserve source markup formats (`AsciiDoc`, `DocBook XML`) without introducing syntax or validation errors.