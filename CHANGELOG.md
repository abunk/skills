# Changelog

Changes to the skills in this repository. Versions start at 0.1.0 and stay below 1.0.0 until the first final release.

## 0.1.0

### Minor Changes

- [#11](https://github.com/abunk/skills/pull/11) [`7116d4e`](https://github.com/abunk/skills/commit/7116d4e) `agents-deepener` names the goal of a text in one line before the four questions, ranks the checks in question 4 (tool, then fresh session, plus graded examples for subjective results) and suggests describing what an expert would do instead of a role line. Source of these additions: Nate Herk's interview with Felix Rieseberg (https://youtu.be/WAgDpy3XecM, 2026-12-26).

- [#9](https://github.com/abunk/skills/pull/9) [`1e460cf`](https://github.com/abunk/skills/commit/1e460cf) New skill `rule-review`: reviews the user and project rules loaded in context (inventory, contradictions, hard rules as suggestions) and changes no file.

- [#6](https://github.com/abunk/skills/pull/6) [`2b77e5b`](https://github.com/abunk/skills/commit/2b77e5b) `agents-prompt` adds a `Limit:` line to the template and asks for a demonstrable result, also when the goal is only process work.

- [#3](https://github.com/abunk/skills/pull/3) [`aa9f99c`](https://github.com/abunk/skills/commit/aa9f99c) `agents-deepener` no longer fixes the chat language to German or the rewritten text to English, and uses English headings and labels.

- [#2](https://github.com/abunk/skills/pull/2) [`f2b49b3`](https://github.com/abunk/skills/commit/f2b49b3) New skill `agents-prompt`: builds an agent prompt in a fixed four-block template.

- [`8d2b8a4`](https://github.com/abunk/skills/commit/8d2b8a4) New skill `agents-deepener`: deepens a task description with Felix Rieseberg's four questions, reviews it and returns it for approval.
