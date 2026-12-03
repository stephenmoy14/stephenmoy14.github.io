---
title: The Recipe Board
summary: A web app where families save, organize and share recipes in Drive-style cookbooks, with photos, comments, and public recipes others can like, save and fork.
status: in-progress
date: 2026-12-01
tech: [React, TypeScript, Vite, Supabase, Postgres, Vercel]
repo: https://github.com/stephenmoy14/therecipeboard
demo: https://therecipeboard.vercel.app/
# TODO: add a cover screenshot once the recipe pages are in, then uncomment:
# cover: ../../assets/projects/the-recipe-board.png
# coverAlt: The Recipe Board showing ...
featured: true
---

## Problem

My family's recipes live in group texts, photos of handwritten cards and people's heads. I wanted one place where everyone can add their own recipes, keep them organized, and share them across households.

## What I built

Recipes are organized into cookbooks that work like folders in Google Drive. A cookbook can be personal or shared, and people join a shared one from an invite link as an owner, contributor or viewer. One recipe can sit in several cookbooks at once, and All Recipes shows everything you own plus everything shared with you. Recipes can have photos and comments, and the owner can make a recipe or a whole cookbook public so others can like it, save it or fork their own copy.

So far the database, the access rules and sign-in are live. You can sign in with Google or an email link, and a profile is created on first sign-in. Recipe pages and cookbooks are next.

## Key decisions & trade-offs

- **Cookbooks are the unit of sharing.** Access comes from cookbook membership, so sharing a recipe with two sides of the family is just adding it to two cookbooks.
- **Recipes keep one owner.** Only the owner edits a recipe, and a fork is a separate copy that keeps an "Adapted from" credit back to the original, even if the original is later deleted or made private.
- **No leaks between cookbooks.** Nobody can add someone else's private recipe to a cookbook. Public recipes can be added anywhere, as a link rather than a copy.
- **One Supabase project, two apps.** The app lives in its own `recipes` schema inside the poker tracker's free Supabase project, so it costs nothing to run. Because the two apps share a user list, every table relies on row-level security.

## How I tested it

The access rules have SQL tests that sign in as different test users and check who can see and change what, inside a transaction that rolls back. They ran and passed before any UI was built.

## What I'd do next

Recipe pages with photo upload, then cookbooks and invite links, then comments, public recipes and forks.
