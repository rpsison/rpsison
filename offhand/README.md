# Offhand

Keep coding with Claude while you game.

![Illustration: a coding request and its answer as faint text over a game](overlay.svg)

## What it does

Puts your Claude Code chats on top of your game. Say what to build next, keep playing, and read the result when it's done.

I made it so I could work on my projects without leaving the game. It also helps with anything else, such as a boss you're stuck on.

## How to use it

Start it from the Windows Start menu: type "offhand" and press Enter. It runs only when you open it.

Home: show the chat. Home again: start talking. Home once more: send.

Page Up and Page Down: switch chats, so each project can have its own. While you're talking, Page Down throws away what you said.

End: hide the chat.

Say "new chat" to start another one, or "end this chat" to close the one on screen.

## How it works

Answers are faint text that clicks pass straight through. A speech model on the PC turns your words into text, so the recording never leaves the machine.

## Staying out of the way

It opens no game process and sends no key presses. Speech runs at low priority on the processor's efficiency cores, and the model closes half a minute after you stop using it.

## Details

Working on my Windows PC. Made with Python, TypeScript. The code is private.

[Project page](https://rembertsison.com/offhand/)
