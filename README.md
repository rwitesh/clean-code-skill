# Clean Code Skill

A skill that helps AI coding agents write, review, and refactor code that people can read and change.

The ideas come from the book *Clean Code* by Robert C. Martin. The skill works with any AI coding agent that supports skills, and with any programming language.

## Install

You need [Node.js](https://nodejs.org) 22.20 or newer.

1. Open a terminal in your project folder.
2. Run this command:

   ```bash
   npx skills add rwitesh/clean-code-skill
   ```

3. Select your agent from the list.
4. Start a new session in your agent.

This installs the skill for one project. To install it for all your projects, add `-g` to the end of the command.

The command uses the open-source [skills](https://github.com/vercel-labs/skills) tool.

### Install without Node.js

1. Download this repository:

   ```bash
   git clone https://github.com/rwitesh/clean-code-skill.git
   ```

2. Copy the `skills/clean-code` folder into the skills folder of your agent. Many agents use `.agents/skills/` in your project. If your agent uses a different folder, its documentation gives the name.
3. Start a new session in your agent.

## Use

Ask your agent in normal words:

- "Review this file for code quality."
- "This function is too long. Clean it up."
- "Refactor this module, but do not change what it does."

The agent reads the description of the skill and decides when to use it. To make sure that the agent uses it, give its name: "Use the clean-code skill to review this file."

## How it works

The skill is a set of Markdown files. It has no code to run.

The agent reads `SKILL.md` first. This file has the main rules and three ways to work:

| You want | The agent does this |
|---|---|
| New code | Writes the code with tests, then cleans it |
| A review | Lists the problems, the most serious first, and changes nothing |
| A refactor | Makes small changes, runs the tests after each one, and keeps the behavior the same |

For more detail, the agent opens only the files that the task needs:

| File | Topic |
|---|---|
| [naming.md](skills/clean-code/references/naming.md) | Names for variables, functions, and classes |
| [functions.md](skills/clean-code/references/functions.md) | Size, arguments, and side effects |
| [comments-and-formatting.md](skills/clean-code/references/comments-and-formatting.md) | Which comments to keep, and file layout |
| [objects-and-data.md](skills/clean-code/references/objects-and-data.md) | Objects, data types, and long call chains |
| [errors-and-boundaries.md](skills/clean-code/references/errors-and-boundaries.md) | Errors, null values, and other people's code |
| [tests.md](skills/clean-code/references/tests.md) | Tests that are clear and fast |
| [classes-and-systems.md](skills/clean-code/references/classes-and-systems.md) | Classes, modules, and architecture |
| [concurrency.md](skills/clean-code/references/concurrency.md) | Threads, async code, and locks |
| [refactoring.md](skills/clean-code/references/refactoring.md) | Safe steps to improve old code |
| [smells.md](skills/clean-code/references/smells.md) | 66 common code problems, with a fix for each |

Your request and the rules of your project come before the rules of this skill.

### Example of a review result

```text
[High] G5 Duplication  billing/invoice.py:42
Problem: the tax rounding rule is repeated in three places and one already differs.
Fix: extract round_tax(amount) and call it from all three.
```

`G5` is the number that the book gives to this problem. You can look it up in `smells.md`.

## Inspiration

This skill is inspired by *Clean Code: A Handbook of Agile Software Craftsmanship* (2008) by Robert C. Martin and his co-authors.

- **It does not replace the book.** The rules are a summary in new words, with new examples. The book gives the full reasons and long case studies.
- **It does not always agree with the book.** The book is from 2008 and most of its examples use Java. Where the advice is old or people disagree about it, the skill says when to relax the rule. Most of these notes start with `Judgment:`.
- **AI helped to make it.** AI agents wrote the files from the book and then compared them with it. If you find a mistake, [open an issue](https://github.com/rwitesh/clean-code-skill/issues).

This is an unofficial project. The authors and the publisher of the book did not make it or approve it.

## License

[MIT](LICENSE). You can use, change, and share this skill if you keep the copyright notice.
