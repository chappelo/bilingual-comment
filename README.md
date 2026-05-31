# bilingual-comment

A Claude Code skill that edits your source files in place — adding a translated comment line below every comment you've already written. Write naturally in your primary language, run one command, done.

Works with any language pair and any programming language that uses comments.

## How it works

1. Write your code and comments as you normally would
2. Run `/bilingual-comment --to <lang-code>` in Claude Code
3. Claude reads the open file, translates every comment, and edits the file directly

No copy-pasting. No switching tools.

## Installation

```bash
cp -r bilingual-comment ~/.claude/skills/
```

Or clone and symlink:

```bash
git clone https://github.com/jchappelow/bilingual-comment-skill
ln -s "$(pwd)/bilingual-comment-skill/bilingual-comment" ~/.claude/skills/bilingual-comment
```

Restart Claude Code after installing.

## Usage

```bash
# Translate comments in the currently open file
/bilingual-comment --to <lang-code>

# Translate comments across the entire repo
/bilingual-comment --to <lang-code> --repo
```

For the single-file mode, have the file open in the IDE. For `--repo`, Claude asks for confirmation before touching anything — it reports how many files it found first.

## Examples

### Single-line comments (`//`, `#`, `--`)

Before:
```typescript
// Calculate the tax rate for the given region
function getTaxRate(region: string): number {
```

After `/bilingual-comment --to ja`:
```typescript
// Calculate the tax rate for the given region
// 指定された地域の税率を計算する
function getTaxRate(region: string): number {
```

---

Before:
```python
# Initialize the connection pool
def init_pool():
```

After `/bilingual-comment --to zh`:
```python
# Initialize the connection pool
# 初始化连接池
def init_pool():
```

---

### Block comments (`/* */`, `<!-- -->`)

Before:
```javascript
/* Handle user authentication errors */
```

After `/bilingual-comment --to es`:
```javascript
/* Handle user authentication errors */
/* Manejar errores de autenticación de usuario */
```

---

Before:
```html
<!-- Navigation menu -->
```

After `/bilingual-comment --to ko`:
```html
<!-- Navigation menu -->
<!-- 탐색 메뉴 -->
```

---

### JSDoc (`/** */`)

Description text is translated. `@param`/`@returns` tags are left in the original language to preserve IDE tooling.

Before:
```typescript
/**
 * Fetches a user record from the database by their unique ID.
 * @param id - The user's unique identifier
 * @returns The user object, or null if not found
 */
async function getUserById(id: string): Promise<User | null> {
```

After `/bilingual-comment --to ja`:
```typescript
/**
 * Fetches a user record from the database by their unique ID.
 * @param id - The user's unique identifier
 * @returns The user object, or null if not found
 */
/**
 * ユニークIDでデータベースからユーザーレコードを取得します。
 * @param id - The user's unique identifier
 * @returns The user object, or null if not found
 */
async function getUserById(id: string): Promise<User | null> {
```

---

## Supported comment styles

| Style | Languages |
|-------|-----------|
| `//` | JavaScript, TypeScript, Go, Java, C, C++, Rust, Swift, Kotlin, PHP |
| `#` | Python, Ruby, Shell, YAML, R, Perl |
| `--` | SQL, Lua, Haskell |
| `/* */` | C-family, JavaScript, TypeScript, CSS |
| `<!-- -->` | HTML, XML, Markdown |
| `/** */` | JavaScript, TypeScript, Java (JSDoc/Javadoc) |

## Idempotent

Already-translated comments are skipped. Running the command twice on the same file is safe.

## Supported Languages

See [language-codes.md](./bilingual-comment/references/language-codes.md). Common codes:

| Code | Language |
|------|----------|
| `ja` | Japanese |
| `zh` | Chinese (Simplified) |
| `zh-tw` | Chinese (Traditional) |
| `ko` | Korean |
| `es` | Spanish |
| `fr` | French |
| `de` | German |
| `pt` | Portuguese |
| `ar` | Arabic |
| `hi` | Hindi |

## Status

Submitted for [Claude Code Verified](https://claude.ai/code) review.
