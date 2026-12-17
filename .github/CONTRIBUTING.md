# Contributing to Crystal Nest mods

## Issues

Search open and closed issues before filing a report. Add new details to a matching issue, even if it is closed. If the proposed fix in a closed issue does not work, open a new issue and link the earlier report.

| Form | Use it to |
| --- | --- |
| Bug report | Describe a problem you encountered. Include the versions and setup where it happened. |
| Compatibility request | Explain how this mod should work with another mod. |
| Feature request | Describe what the mod should do and how it would help. |
| Documentation | Correct or expand this mod's Readme, Changelog, or Wiki. Include a link for an existing wiki page when available. |
| Localization | Request a language, a missing translation, or a correction. |
| Question | Ask about the mod. Provide setup details where they help explain the question. |

Where a form asks for versions, enter an exact version, a comma-separated list, a wildcard such as `26.1.x` or `2.x`, or `all`.

## Pull requests

Search for existing PRs and open your PR against the branch for the Minecraft version you are targeting. Use the template to describe the aim, impact, changes and testing. Include which loaders and sides you tested. Link related issues and use a closing keyword such as `Closes #123` when the PR resolves that issue and targets the default branch. Mark a draft ready when it is ready for review.

## Tracking progress

An acknowledgment confirms that a new report or contribution is queued for vetting. Check its linked Project to follow progress.

| Status | Meaning |
| --- | --- |
| To Vet | The item is waiting for initial review. |
| Todo | The item is available to work on. |
| Pending | Work is waiting on a reply or other dependency. |
| In Progress | Work is underway. |
| Done | Triage or work on the card has ended. Check the item itself for its closure or merge outcome. |

| Label | Meaning |
| --- | --- |
| `waiting for author` | The maintainer asked for information or changes. |
| `blocked upstream` | Progress depends on another project. |
| `works as intended` | The reported behavior is expected. |
| `stale` | A waiting item received a reminder and its closure grace period has started. |

Check the issue's closure reason or the mod changelog for the outcome.

| Field | Meaning |
| --- | --- |
| Type | The issue's purpose. Maintainers use Task for internal work. |
| Priority | The public priority in the issue sidebar. It starts blank and can be set to Highest, High, Medium, Low, or None. None means the maintainer has reviewed and deliberately set the issue aside. |
| Affected loaders | Fabric, NeoForge, or both. |
| Usage | Using the mod, using the API, or both. |
| Side | Client, Server, or both. |
| Title and Repository | Identify the item and its repository. |
| Status and Labels | Track progress and record the reason an item is waiting or closed. |
| Assignees and Reviewers | Show who is assigned to the work and who has been asked to review a PR. |
| Linked pull requests | Show PRs linked to the issue. |
| Parent issue and Sub-issues progress | Show where the issue belongs in a larger task and how its sub-issues are progressing. |
| Created, Updated, and Closed | Show the item's dates. |

## Project setup

Clone the repository or a fork, or download and extract it. Open the project in the latest IntelliJ IDEA and let it import the Gradle project. The Minecraft Development plugin is recommended.

## Code style

Download [the Crystal Nest IntelliJ XML scheme](crystal-nest-code-style.xml). In IntelliJ IDEA, open **Settings > Editor > Code Style**, then select **Scheme Actions > Import Scheme > IntelliJ IDEA code style XML**. Select the imported scheme.

Use UTF-8, two-space indentation and continuation indentation, and a final newline. Use platform-native line endings. Keep Unix `gradlew` scripts LF and Windows `*.bat` scripts CRLF. Code lines can be up to 255 characters.

- In Java and Groovy, use braces for every control body. Put opening braces at the end of the declaration or statement and keep `else`, `catch` and `finally` on the same line as the preceding closing brace. Put nonempty method bodies on separate lines.
- When a Java signature or call needs wrapping, put the first argument or parameter on a new line, put each entry on its own line, and put the closing parenthesis on its own line. Keep short call chains inline. Align multiline binary expressions and put each top-level operand on its own line when a boolean expression wraps.
- Use individual imports. Group `javax` and `java` after other regular imports and put static imports in their own group. The scheme uses wildcard thresholds of ten classes and five static names.
- Use `UpperCamelCase` for Java types, `lowerCamelCase` for members and parameters, and `UPPER_SNAKE_CASE` for constants. Favor positive conditions that enclose the work they govern. Use imported names in executable code and put string literals on the receiver side of equality checks.
- Document Java types, methods and fields with meaningful multiline Javadoc. Separate the description from tags with a blank Javadoc line. Document parameter, return and exception contracts where applicable. Use `{@link ...}` for references and `{@code ...}` for literals. Omit Javadoc on no-argument constructors, and document other constructors with parameter tags.
- Write Javadoc in the present tense and end descriptions and tag text with periods. Use `<br>` for rendered line breaks and start new paragraphs with `<p>` on its own source line. Overrides can inherit their Javadoc when the contract is unchanged.
- Keep Mixin annotations and signatures on one line even when they exceed the usual limit. Name handlers by operation and target, use the target's parameter names, and document the injection location and behavior. Describe shadowed members with a link to the original member.
- Use the scheme for formatting and apply the Javadoc, Mixin and wrap exceptions during review. Preserve existing file structure when making focused edits.
