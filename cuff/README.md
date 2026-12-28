# Cuff

Your own AI agent on a Garmin watch.

![Three watch screens: ask anything, listening, and an answer about the week's training](watch.jpg)

## What it does

Garmin watches are great at sport, less so at the small things in between. Cuff fills that gap: press a button, say what you need, and your own AI agent gets it done from your wrist.

![Six things Cuff does: ask anything, reminders, lists, notes, questions about your training, and spoken answers](cuff-features.svg)

## What you can say

| Do this | What happens |
|---|---|
| **"Remind me in 20 minutes to check the oven"** | The reminder is kept on the watch, with Done and Snooze |
| **"Put milk and eggs on my shopping list"** | Tick things off on your wrist |
| **"Take a note: call Sam about the tickets"** | Saved where your agent keeps your notes |
| **"How was my last workout?"** | Uses your recent workouts, heart rate and Body Battery, only if you switch that on |
| **Anything else** | If your agent can do it, you can ask for it. Press again to reply |

## Made for the wrist

Long answers appear while they're still being written. Recent ones stay on the watch, so you can read them without your phone.

There's a dark and a light look, quick questions you can pick without speaking, and you connect a watch by scanning a code. It's built for 30 Garmin watches with a microphone.

## How it works

![You speak to the watch. The phone passes it to your own server, which turns it into text for your own agent. The answer comes back to the watch.](cuff-flow.svg)

Cuff works with OpenClaw, an AI agent you run on your own computer. Your voice is turned into text there too. Cuff has no server of its own, so I never see your questions. Your agent uses the AI provider you picked.

## About the pictures

The screens are from Garmin's simulator, with sample questions and answers.

## Details

Private beta. I use it on my own watch and it isn't in Garmin's store yet. Made with Monkey C, Python. The code is private.

[Project page](https://rembertsison.com/cuff/)
