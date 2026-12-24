# Run report: add-global-claude-md

## Result
Added `prompts/system/global-claude.md` and its README entry. Three passages of the source file were removed: the lean-ctx section, the source-of-truth comment, and the clause about a preferred compressing tool.

## Checks
| Command | Exit | Output |
|---|---|---|
| `git diff --check` | 0 | none |
| `git diff --no-index --check /dev/null prompts/system/global-claude.md` | 1 | none (files differ, no whitespace errors) |
| `test -f ./prompts/system/global-claude.md` | 0 | README link resolves |
| `diff <source> prompts/system/global-claude.md` | 1 | hunks `64c64`, `98,113d97`, `116,117d99`, `129c111` (trailing newline) |

An isolated subagent ran these checks and passed all four acceptance criteria. Prompt wording has no runtime check.

## Resources
Verification subagent: 44826 tokens, 3 tool calls, 34 s. Token use of the main session was not measured.

## Follow-up: README sections and copy instructions
| Command | Exit | Output |
|---|---|---|
| `git diff --check` | 0 | none |
| README snippet with a temporary `HOME`, empty and with an existing file | 0 | existing content kept in `CLAUDE.md.bak-<timestamp>`, `cmp` exit 0 |

A second isolated subagent passed the change (39259 tokens, 3 tool calls, 26 s). GitHub rendering was not checked.
