---
name: if-statements-must-have-braces
description: >-
  Enforce mandatory braces for conditional statements in source code. USE FOR: adding braces to
  one-line or brace-less if statements, converting if/else/else if chains, auditing or reviewing
  conditional formatting, or implementing a repository rule that every if statement must use braces.
  DO NOT USE FOR: general formatting-only requests without a brace policy, adding braces to loops or
  switch clauses, or changing control-flow behavior.
license: MIT
metadata:
  portability: portable
  binding: optional-overlay
  binding-revision: "1"
---

# If Statements Must Have Braces

Apply a strict bracing policy to conditional statements: every `if` body and every non-empty `else`
body is enclosed in braces, including short conditions and `else if` chains. Make only formatting
changes unless the requested task explicitly adds automated enforcement.

## When to Use

- A request says to add braces to `if`, `else if`, or `else` statements.
- Code uses brace-less conditionals and a policy requires every conditional to have braces.
- An implementation or review is checking a repository's mandatory-braces convention.
- Automated enforcement is being added for unbraced conditionals.

## When Not to Use

- The request is general formatting or naming cleanup unrelated to conditional braces.
- The policy applies only to loops, `switch`, or `case` labels.
- Bracing would be combined with behavior-changing control-flow edits.
- The surrounding formatter or language disallows braces for a construct.

## Inputs

| Input | Required | Description |
|---|---|---|
| Target files or scope | Yes | Source files, directories, or repository-wide scope. Discover scope if not supplied. |
| Language | No | The source language determines syntax and local tooling. |
| Existing policy | No | EditorConfig, linter configuration, formatter settings, or an explicit request. |

## Workflow

### Step 1: Discover the policy and scope

1. Inspect repository formatting and lint configuration before editing.
2. Follow an existing mandatory-braces rule or formatter when present.
3. Resolve the target scope from the request or from the files currently being changed.

Do not infer a braces policy from a few nearby examples if repository configuration defines a
conflicting policy.

### Step 2: Change only brace-less conditional bodies

For each conditional:

- Enclose the body of every `if` in braces.
- Enclose the body of every `else` in braces.
- Preserve `else if` as `else if (...) { ... }` where that syntax is valid.
- Keep comments, statements, line endings, and surrounding formatting intact.
- Do not add braces to `for`, `while`, `do`, or `switch` unless a separate rule explicitly requires
  them.

Use this transformation in languages with brace syntax:

```text
if (condition)
	statement;
else
	statement;
```

becomes:

```text
if (condition)
{
	statement;
}
else
{
	statement;
}
```

Adapt placement and indentation to the repository's established style. The key invariant is that each
conditional body is a brace-delimited block.

### Step 3: Add or preserve automated enforcement

If the task asks for enforcement rather than a one-time rewrite:

1. Use the repository's existing analyzer, linter, or formatter configuration.
2. Prefer a standard no-brace violation rule if the ecosystem provides one.
3. Keep rule severity and scope consistent with neighboring configuration.
4. Do not introduce a custom parser or script for a rule supported by existing tooling.

### Step 4: Validate without broad rewrites

1. Search the target scope for remaining conditional bodies that omit braces.
2. Run the narrowest formatter, lint, build, or focused test covering changed files.
3. Report exact files changed and state whether enforcement configuration was also updated.
4. For a partial scope or skipped validation, say so explicitly.

## Validation

- [ ] Every `if` body in scope is brace-delimited.
- [ ] Every non-empty `else` body in scope is brace-delimited.
- [ ] No unrelated control-flow or formatting changes were made.
- [ ] Existing repository style and automated rules are respected.
- [ ] The narrowest applicable validation completed successfully.

## Common Pitfalls

| Pitfall | Solution |
|---|---|
| Treating a brace-less comment-only branch as an empty branch | Preserve comments and add braces around the complete branch. |
| Reformatting an entire file | Change only the affected conditional statements. |
| Adding braces to every loop as well | Apply the rule to conditionals only unless the user names another construct. |
| Changing behavior through a macro, preprocessor branch, or expression | Preserve the original statements and syntax exactly apart from braces. |
| Assuming brace style | Discover and use the repository's indentation and brace placement convention. |
