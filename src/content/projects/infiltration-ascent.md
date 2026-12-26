---
title: Infiltration Ascent
summary: A 2D stealth game for your phone. Sneak, climb and fight your way up a building one floor at a time, finishing each floor's mission to unlock the way up.
status: in-progress
date: 2026-12-09
tech: [TypeScript, Phaser, Vite, Vercel]
demo: https://infiltration-ascent.vercel.app/
# The game's repo is private, so there's no repo link here.
# TODO: add a gameplay screenshot, then uncomment:
# cover: ../../assets/projects/infiltration-ascent.png
# coverAlt: Infiltration Ascent on a phone, showing ...
featured: true
---

## Problem

I love making things my family and friends actually use, and I wanted to make a game they could open on their phones and play. The idea was a modern-day ninja on secret missions, climbing a building, where every floor is its own mission.

## What I built

You play an operative working up an eight-floor hotel. Each floor has a mission, from stealing an item to taking down a target in the penthouse, and the exit stays locked until it's done. You can sneak past guards, hide, take them down quietly or fight. Running and hard landings make noise, while sneaking is silent.

Clearing floors earns credits for upgrades like quieter shoes, faster climbing or a double jump. Each floor also has three target times to beat. It runs in the browser with touch controls on a phone or a keyboard on a computer.

I designed the look and feel, decided how the game should play, and revised the levels through playtesting. The code was written with AI tools under my direction.

## Key decisions & trade-offs

- **Buildings come from a seed.** Floors are assembled from a catalog of rooms, and the same seed always gives the same building. That adds variety without drawing every level by hand, and keeps best times fair to compare.
- **Every floor is checked before you see it.** The generator works out where a player could walk, jump and climb on each floor. If they couldn't reach the exit or something the mission needs, the floor is generated again.
- **No grinding.** A floor pays only the first time you clear it in a run, and failing a floor doesn't cost you your upgrades.
- **Built for phones first.** A floating stick and two buttons cover the main controls, so the screen stays clear.

## How I tested it

I playtest changes on a preview version before releasing them, and every build is type-checked. The game is out to family and friends for now.

## What I'd do next

More buildings, then an iOS app I can release publicly on the App Store.
