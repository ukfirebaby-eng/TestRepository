---
name: impeccable
description: Sets up Impeccable, Paul Bakaus's free set of design skills for coding tools, which stops AI-built websites and apps looking AI-made. Use when the user asks to install or use Impeccable, or wants help making an interface they're building look less AI-generated.
---

# Impeccable

Impeccable is a set of design skills by Paul Bakaus (https://impeccable.style). It's too large to fit in one file, so this skill sets up the real one from its official source: https://github.com/pbakaus/impeccable

## Check you can install it

Impeccable needs a coding tool with a terminal, such as Claude Code, Cursor or Codex.

If you can't run terminal commands here, tell the user that and stop. Point them to https://impeccable.style.

## Install it

1. Ask the user to confirm they want to install it in the project they're working on.
2. From the project root, run `npx impeccable install`.
3. The installer asks whether to install for this project or for all projects, and offers a design hook. Show the user each choice and let them decide. Explain that the hook checks every interface file you edit, and that it runs automatically, outside your normal approvals.
4. Ask the user to reload their coding tool. The installed skill replaces this file.
5. After the reload, run `/impeccable init` (`$impeccable init` on Codex) to set up the project.

If anything fails, don't work around it. Show the user the error and point them to https://impeccable.style/docs.

## Once it's installed

Use `/impeccable` followed by a command and what to work on:

- `/impeccable audit` or `/impeccable critique` reviews what's there.
- `/impeccable polish`, `/impeccable bolder` or `/impeccable quieter` adjusts the design.
- `/impeccable shape` plans a new page or screen before building it.
