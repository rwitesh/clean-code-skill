# Clean Code Skill

A skill that helps AI coding agents write, review, and refactor code that people can read and change.

It is inspired by the book *Clean Code* by Robert C. Martin. It works with any AI coding agent that supports skills, and with any programming language.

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

## Principles

- Use names that say what a thing is for.
- Keep functions small. Each one does one job.
- Do not repeat the same rule in two places.
- Use comments to explain why, not what.
- Never hide an error.
- Test the code, and keep the tests easy to read.
- Change old code in small steps, and run the tests after each step.
- Keep it simple. Do not add parts that nobody needs.

## How it works

The skill is a set of text files that your agent reads. The agent reads the main rules first, and opens more detail only when the task needs it. The rules of your project always come first.

## Inspiration

The ideas come from *Clean Code* (2008) by Robert C. Martin, written in new words with new examples. Where the advice is old or people disagree about it, the skill says so.

AI helped to write this skill. It is unofficial, and it does not replace the book.

## License

[MIT](LICENSE). You can use, change, and share this skill if you keep the copyright notice.
