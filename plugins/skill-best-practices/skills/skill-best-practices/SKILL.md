---
name: skill-best-practices
description: Helps write, review and improve Claude skills (SKILL.md files) using best practices. Use when someone asks to create a new skill, review or fix an existing skill, improve a skill's description so it triggers correctly, or asks "is my skill written well?"
---

# Skill Best Practices

Use this guide when helping someone create a new Claude skill or review an existing one.

## 1. Folder layout

A skill is a folder with one required file, `SKILL.md`. Optional extras sit beside it:

```
my-skill/
├── SKILL.md          (required: instructions)
├── references/       (optional: longer docs Claude reads only when needed)
├── scripts/          (optional: code Claude runs for exact, repeatable steps)
└── assets/           (optional: templates, logos, sample files)
```

## 2. The frontmatter

Every SKILL.md starts with:

```
---
name: my-skill
description: What it does. Use when ...
---
```

- **name**: lowercase letters, numbers and hyphens only. Match the folder name.
- **description**: the most important line in the skill. Claude reads only this to decide whether to use the skill.
  - Say **what** it does and **when** to use it ("Use when the user asks to...").
  - Include the words users actually type (for example "payroll", "compare", "Excel").
  - Keep it to one or two sentences.

Bad: `description: Payroll helper`
Good: `description: Compares two bi-weekly payroll reports (PDF or Excel) and lists differences per employee. Use when someone asks to compare, reconcile or check payroll reports.`

## 3. Writing the instructions

- **Be short.** Aim for under 500 lines. Claude is already smart; explain only what is specific to your task or company.
- **Use steps.** Number the workflow: 1. read the input, 2. check X, 3. produce Y.
- **Explain why.** "Round to 2 decimals because the GL system rejects more" works better than "ALWAYS round".
- **Show the output.** Give a small example of the exact format you want (table columns, sheet names, headings).
- **Give one default.** Don't list five options; say what to do, then mention an exception if needed.
- **Plain words.** Write for a new colleague, not a programmer.

## 4. Keep big content out of SKILL.md

- Put long reference material (policies, field lists, API docs) in `references/` and tell Claude when to open it: "For the full list of GL codes, read `references/gl-codes.md`."
- Put fragile or exact steps (calculations, file conversions) in `scripts/` so they run the same way every time.

## 5. Safety and data

- Never put passwords, API keys or tokens in a skill.
- Don't hard-code personal data (names, salaries). Read it from the user's files instead.
- If the skill touches sensitive data, say what Claude must not do (for example "never email the results").

## 6. Test before sharing

1. Ask 3–5 realistic questions a user would type. Does the skill trigger?
2. Ask 2 unrelated questions. Does it correctly stay quiet?
3. Check the output matches the format exactly.
4. Fix the description first if triggering is wrong; fix the steps if the output is wrong.

## 7. Review checklist

When reviewing a skill, check and report on each item:

- [ ] `name` is lowercase-with-hyphens and matches the folder
- [ ] `description` says what + when, with real trigger words
- [ ] Instructions are numbered steps, under 500 lines
- [ ] An example of the expected output is included
- [ ] Long material is in `references/`, exact logic in `scripts/`
- [ ] No secrets or personal data
- [ ] Tested with real and unrelated prompts

Give the result as: what's good, what to fix (most important first), and a corrected version of any line you'd change.
