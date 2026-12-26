---
title: Infiltration Ascent
summary: A 2D stealth game for your phone. Sneak, climb and fight your way up a building one floor at a time, finishing each floor's mission to unlock the way up.
status: in-progress
date: 2026-12-09
tech: [TypeScript, Phaser, Vite, Supabase, Postgres, Vercel]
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

You play an operative working through four buildings on The Strip: a casino hotel, a nightclub, an expo center and a penthouse tower, with eight floors each. Every floor has a mission, like stealing an item, blending in with a crowd or getting out unseen, and the way up stays locked until it's done. The tower is different: it's one long chase after the villain, ending in a rooftop fight.

You can sneak past guards, hide, take them down quietly or fight. Running and hard landings make noise, while sneaking is silent. In the first three buildings, clearing floors earns credits for upgrades like quieter shoes, faster climbing or a double jump.

Each floor has three target times to beat, and an online leaderboard ranks the best times by floor, building and full run. You can play as a guest, and a recovery code moves your progress to another device. It runs in the browser with touch controls on a phone or a keyboard on a computer.

I designed the look and feel, decided how the game should play, and revised the levels through playtesting. The code was written with AI tools under my direction.

## Key decisions & trade-offs

- **Most floors are generated from a seed.** They're assembled from a catalog of rooms, and the same seed always gives the same building. Everyone plays the same floors, so times are fair to compare. Some of the tower's chase floors are built by hand instead.
- **Generated floors are checked first.** The generator works out where a player could walk, jump and climb. If they couldn't reach the exit or something the mission needs, the floor is generated again. Floors you have to cross unseen also get a check that a hidden route exists.
- **A leaderboard without accounts.** Players are guests with a recovery code instead of a password. The game can only call a few database functions, never the tables directly.
- **No grinding.** A floor pays only the first time you clear it in a run, and failing a floor doesn't cost you your upgrades.
- **Built for phones first.** A floating stick and two buttons cover the main controls, so the screen stays clear.

## How I tested it

I playtest changes on a preview version before releasing them, and every build is type-checked. The game is out to family and friends for now.

## What I'd do next

An iOS app I can release publicly on the App Store, then new districts beyond The Strip.
