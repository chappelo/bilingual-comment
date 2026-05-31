---
name: bilingual-comment
description: 'Adds bilingual translations to code comments. Use when you want to add a second-language translation below every comment in a file or across an entire repo. Run /bilingual-comment --to <lang-code> to edit the open file in place, or add --repo to process all source files in the project.'
argument-hint: '--to <lang-code> [--repo]'
user-invocable: true
---

# bilingual-comment

Scan source files for comments, translate each one into a second language, and edit the files in place to insert the translation immediately below the original. No copy-pasting.

## Usage

```
# Translate comments in the currently open file
/bilingual-comment --to <lang-code>

# Translate comments across the entire repo
/bilingual-comment --to <lang-code> --repo
```

Examples:

```
/bilingual-comment --to ja
/bilingual-comment --to zh --repo
/bilingual-comment --to es
```

See [supported language codes](./references/language-codes.md).

## Procedure

1. Parse `--to <lang-code>` from the argument. If missing or unrecognized, respond with usage instructions and link the user to [supported language codes](./references/language-codes.md). Do not proceed.

2. **Determine scope:**

   **Single file** (no `--repo` flag):
   Identify the target file from the IDE context — it is the file currently open/active in the editor, shown in the conversation context. Use the Read tool to read it. If no file is active or the path is unclear, ask the user: "Which file should I translate comments in?"

   **Whole repo** (`--repo` flag):
   Use the Bash tool to find all source files in the current working directory:
   ```bash
   find . -type f \( -name "*.ts" -o -name "*.tsx" -o -name "*.js" -o -name "*.jsx" \
     -o -name "*.py" -o -name "*.go" -o -name "*.java" -o -name "*.rb" -o -name "*.rs" \
     -o -name "*.c" -o -name "*.cpp" -o -name "*.cs" -o -name "*.swift" -o -name "*.kt" \
     -o -name "*.php" -o -name "*.lua" -o -name "*.sql" -o -name "*.sh" \
     -o -name "*.html" -o -name "*.xml" \) \
     -not -path "*/node_modules/*" -not -path "*/.git/*" \
     -not -path "*/dist/*" -not -path "*/build/*" -not -path "*/.next/*" \
     -not -path "*/vendor/*" -not -path "*/__pycache__/*"
   ```
   Report the file count to the user and ask for confirmation before proceeding: "Found N files. Translate comments in all of them? (This will edit files in place.)"
   Only proceed after the user confirms.

3. For each file, scan for all comments. Handle each style:

   **Single-line** (`//`, `#`, `--`):
   - Skip the line if the very next line is already a comment in a different language (already translated — idempotent).
   - Otherwise, insert one translated comment line immediately below the original, using the same comment prefix.

   **Block comments** (`/* ... */`, `<!-- ... -->`):
   - Skip if the block immediately following is already a translated block.
   - Otherwise extract the full text content of the block, translate it, and insert a new block in the same style immediately after the closing delimiter.

   **JSDoc** (`/** ... */`):
   - Translate the description text only (lines before the first `@tag`).
   - Leave all `@param`, `@returns`, `@throws`, and other structured tag lines in the original language — translating them breaks IDE tooling.
   - Insert the translated description as a new `/** ... */` block immediately after the original.

4. For every translation, use **natural, developer-appropriate phrasing** — not literal word-for-word:
   - "Get user by ID" → Japanese:「IDでユーザーを取得する」not「ユーザーをIDによって取得する」
   - "Initialize the connection pool" → Chinese:「初始化连接池」not「初始化连接的池子」
   - Preserve exact technical meaning. Never alter variable names, function names, numeric values, or code identifiers.

5. Apply all edits using the Edit tool.

6. Report a summary: how many files were processed, how many comments were translated, and how many were skipped as already bilingual.
