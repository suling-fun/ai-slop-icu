Perform a complete writing-style cleanup of all documentation and code comments in this repository. Do not make any functional code changes, feature additions, or unrelated edits until this cleanup and all verification checks are complete.

### 1. Scope and Exclusions
- **Include**:
  - Project documentation files (such as `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, `docs/`, `CHANGELOG*`, and Markdown/text guides).
  - Source code comments (line comments and block comments) and documentation strings (docstrings, JSDoc, Javadoc, Rustdoc, etc.) across all project source directories.
- **Exclude**:
  - Version control, dependency, cache, and build output directories (`.git`, `node_modules`, `.venv`, `vendor`, `dist`, `build`, `target`, `__pycache__`, etc.).
  - Raw verbatim fixtures, recorded logs, third-party licenses, and auto-generated snapshots (leave their body content untouched).

### 2. Five Revision Standards
1. **Expand arbitrary abbreviations**: Replace invented shorthand and unclear abbreviations with full, standard technical phrasing.
2. **Remove slang, buzzwords, and exaggerated tone**: Replace colloquialisms, informal metaphors, and dramatic wording with neutral, accurate technical prose.
3. **Remove conversational tone and decorative symbols**: Remove chatty fillers, rhetorical questions, unnecessary exclamation marks, and decorative emojis; replace status icons with plain text words.
4. **Remove unprompted defensive disclaimers**:
   - Rewrite normal factual records and technical notes positively and directly, stating what was done, what happened, and what scope applies.
   - Keep restrictive disclaimers only where a specific past error, bug, or confusion justifies them; explicitly cite that concrete historical issue before stating the restriction.
5. **Rewrite cryptic, context-dependent fragments**: Supply missing subjects, verbs, and causal links, and explain internal identifiers, format tags, or codes so that any competent reader can understand each sentence on its own.

### 3. Strict Preservation Rules (Must Never Be Broken)
1. **Documentation integrity**:
   - Never alter facts, numbers, denominators, dates, timestamps, cryptographic hashes, version numbers, package or model identifiers, CLI commands, code blocks, table structures, link destinations, file paths, or verbatim quoted samples.
   - Preserve frontmatter keys and structured metadata formats (only revise prose inside `title` or `description` if it violates the five standards, while keeping valid syntax).
   - Do not rename files or break relative links.
2. **Zero executable code changes**:
   - In source code files, edit **only comments and docstrings**.
   - Never alter executable logic, imports, identifiers, function or class names, dictionary/JSON keys, CLI flags, log keys, or runtime string literals (such as prompts, regular expressions, SQL queries, error codes, or file paths).
   - Preserve shebang lines, license headers, and linter or type-checker directives (such as `# noqa`, `# type: ignore`, `// eslint-disable`, `//nolint`).

### 4. Execution and Verification Workflow
1. **Backup and inventory first**: Before editing any file, create a full backup archive of all target directories (or confirm a clean backup branch/tag) and classify all candidate files into documentation, source code, and excluded verbatim fixtures.
2. **Process in small, checkpointed batches**: Divide work into manageable batches with bounded concurrency and per-batch progress tracking. Read long files completely in chunks before making targeted edits. Skip files that are already clear and well-written.
3. **Run mandatory automated verification after edits**:
   - **Code invariance check**: Parse and compare every modified source file against its pre-edit backup after stripping comments and docstrings (using AST comparison or compiled bytecode/syntax checks) to verify zero executable code changes. Immediately inspect and restore any file showing a difference.
   - **Documentation integrity check**: Compare modified documentation against the backup to confirm zero lost hashes, zero broken link targets, and zero malformed frontmatter blocks.
   - **Residual scan**: Re-scan all edited files for remaining slang, arbitrary abbreviations, emojis, and unprompted defensive phrasing; run a targeted follow-up pass on any genuine remaining issues.
4. **Report verified results**: Summarize exact counts of modified files by category, code-invariance verification results, documentation-integrity check results, residual scan findings, and the backup location.
