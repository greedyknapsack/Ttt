## Comprehensive Overview of Regular Expressions (Regex)

### Philosophy and Design

Regex (regular expressions) is a formal language for specifying search patterns within text.
It is based on finite automata theory and regular languages.
Regex provides a compact way to define **string-matching rules**, used for validation, searching, parsing, and substitution.

---

### Core Concepts

* **Literal Characters**: Match themselves directly (`a`, `b`, `1`, `%`).
* **Metacharacters**: Special symbols with predefined meanings (`. ^ $ * + ? { } [ ] ( ) | \`).
* **Escaping**: `\` is used to escape metacharacters to match them literally.

---

### Character Classes

* `[...]` → Match any single character inside brackets.
* `[^...]` → Negated set (match anything except characters inside).
* Predefined classes:

  * `\d` → Digit (0–9).
  * `\D` → Non-digit.
  * `\w` → Word character (alphanumeric + underscore).
  * `\W` → Non-word character.
  * `\s` → Whitespace (space, tab, newline).
  * `\S` → Non-whitespace.
  * `.` → Any character except newline (dotall mode may include newline).

---

### Anchors and Boundaries

* `^` → Start of string (or line in multiline mode).
* `$` → End of string (or line in multiline mode).
* `\b` → Word boundary.
* `\B` → Non-word boundary.

---

### Quantifiers

* `*` → 0 or more.
* `+` → 1 or more.
* `?` → 0 or 1 (optional).
* `{n}` → Exactly n times.
* `{n,}` → At least n times.
* `{n,m}` → Between n and m times.
* Greedy vs Lazy:

  * Greedy: `.*` → matches as much as possible.
  * Lazy: `.*?` → matches as little as possible.

---

### Grouping and Capturing

* `(abc)` → Capturing group.
* `(?:abc)` → Non-capturing group.
* `(?<name>abc)` → Named capturing group.
* `\1, \2, ...` → Backreferences to captured groups.
* `(?=...)` → Positive lookahead.
* `(?!...)` → Negative lookahead.
* `(?<=...)` → Positive lookbehind.
* `(?<!...)` → Negative lookbehind.

---

### Alternation

* `|` → OR operator (`cat|dog` matches either "cat" or "dog").

---

### Flags / Modifiers

* `i` → Case-insensitive.
* `g` → Global search (multiple matches).
* `m` → Multiline (`^` and `$` match line start/end).
* `s` → Dotall (`.` matches newline).
* `x` → Free-spacing mode (ignores whitespace and comments).
* `u` → Unicode support.

---

### Common Usage Scenarios

* **Validation**: Emails, phone numbers, passwords, dates.
* **Searching**: Extracting patterns from logs, texts.
* **Replacing**: Substitution in text editors or code.
* **Splitting**: Breaking strings based on patterns.
* **Parsing**: Extracting structured data from unstructured text.

---

### Syntax Summary

```regex
^           # Start of string
$           # End of string
.           # Any character except newline
[abc]       # a, b, or c
[^abc]      # Not a, b, or c
\d          # Digit
\w          # Word character
\s          # Whitespace
*           # 0 or more
+           # 1 or more
?           # 0 or 1
{n,m}       # n to m times
(abc)       # Capturing group
(?:abc)     # Non-capturing group
|           # OR
(?=abc)     # Lookahead
(?<=abc)    # Lookbehind
```

---

### Internal Working

* Regex is parsed into an **NFA (nondeterministic finite automaton)** or **DFA (deterministic finite automaton)** depending on the engine.
* **Backtracking engines** (like PCRE, Python, Java) try different paths and may suffer from catastrophic backtracking.
* **DFA-based engines** (like POSIX) guarantee longest-leftmost match without backtracking.

---
