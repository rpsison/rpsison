# Claude Overlay

An assistant that floats over games.

![Illustration: faint chat text over a game](overlay.svg)

## What it does

Claude's answers appear as faint text over whatever is on screen: a game, a film or the browser. Clicks pass straight through it.

## How it works

One key brings the text up, then starts and stops listening. A speech model on the PC turns your words into text, so the recording never leaves the machine. With several chats open, two keys switch between them.

## Staying out of the way

It opens no game process and sends no key presses. Speech runs at low priority on the processor's efficiency cores, and the model closes half a minute after you stop using it.

## Details

Working on my Windows PC. Made with Python, TypeScript. The code is private.

[Project page](https://rembertsison.com/claude-overlay/)
