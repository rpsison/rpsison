# Claude Overlay

Keep coding with Claude while you game.

![Illustration: a coding request and its answer as faint text over a game](overlay.svg)

## What it does

Puts your Claude Code chats on top of your game. Say what to build next, keep playing, and read the result when it's done.

I made it so I could work on my projects without leaving the game. It also helps with anything else, such as a boss you're stuck on.

## How it works

Answers are faint text that clicks pass straight through. One key brings the text up, then starts and stops listening. A speech model on the PC turns your words into text, so the recording never leaves the machine. With several chats open, two keys switch between them, so each project can have its own.

## Staying out of the way

It opens no game process and sends no key presses. Speech runs at low priority on the processor's efficiency cores, and the model closes half a minute after you stop using it.

## Details

Working on my Windows PC. Made with Python, TypeScript. The code is private.

[Project page](https://rembertsison.com/claude-overlay/)
