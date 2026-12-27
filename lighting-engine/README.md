# DSR Lighting Engine

New lighting for Dark Souls Remastered.

![Illustration: torchlight between dark pillars](lighting.svg)

## What it does

Replaces the game's own lighting. So far that means sharper shadows, light fixes and a warm golden-hour look for the first areas.

## How it works

The game's shaders are extracted, edited, compiled and loaded back in without touching the original files. The first proof was simple: turn the entire world red.

That test also showed that the glow around bonfires is painted into the scenery and isn't a real light. Adding real light and shadow from torches is the goal.

## Built on

The graphics hook starts from Altimor's open-source work.

## Details

In progress. Made with HLSL, C++, Python. The code is private.

[Project page](https://rembertsison.com/lighting-engine/)
