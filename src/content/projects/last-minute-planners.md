---
title: Last Minute Planners
summary: What can I do in my city in the next 60 days? A daily pipeline pulls events for Chicago, New York and Rochester, MN, merges duplicates and hides what's over, and a mobile-first site helps you plan.
status: complete
date: 2026-11-01
tech: [Python, Next.js, TypeScript, PostgreSQL, Supabase, GitHub Actions, Vercel]
repo: https://github.com/stephenmoy14/events-app
demo: https://lastminuteplanners.vercel.app/
# TODO: add a cover screenshot, then uncomment:
# cover: ../../assets/projects/last-minute-planners.png
# coverAlt: Last Minute Planners on a phone, showing ...
featured: true
---

## Problem

Finding things to do in Chicago means checking a handful of sites that each list only part of what's on, often with the same event posted twice and old events left up. I wanted one place that answers a simple question: what can I do in the next two months? It started as a Chicago site and now covers New York and Rochester, Minnesota too.

## What I built

Every morning a pipeline pulls upcoming events for each city. Chicago alone has 12 sources: Ticketmaster, Eventbrite, the Chicago Public Library, Choose Chicago, the Chicago Park District, Lincoln Park Zoo, the Chicago History Museum, the DuSable Black History Museum, the Chicago Cultural Alliance, the Art Institute, the Cook County Forest Preserves and DePaul. It cleans them into one shared format, merges the same event when it shows up on more than one site, sorts everything into 12 categories (with a free AI guess for events the rules can't place), and works out the neighborhood from each event's location. Events that have ended, or that drop off their source, are hidden automatically.

The website shows one day at a time with a day strip and a month calendar, and you can filter by date range, category, price, time of day, neighborhood or keyword. Every filter lives in the URL, so any view can be bookmarked or shared, and the filters work even without JavaScript.

With Google or email sign-in you can save events, set default filters, and share groups with friends to plan what to do together. You can also build a night out from an event, a place to eat and something else nearby, all on one map. Each city has a Classics section of long-running local spots. Chicago's has more than 160, from Italian beef stands to old taverns, each with its own page and a daily spotlight. The site also has a dark theme that follows your device.

## Key decisions & trade-offs

The pipeline is Python, run on a daily GitHub Actions schedule. Each source is a small fetcher that returns the same event model, so adding a source never touches the database or the website. Each city has its own config file, and a new WordPress or library site only needs a few lines of config. Most fetchers use public APIs or JSON feeds, and only read a site's event pages when there's no feed to use. They wait between requests and follow each site's robots.txt and terms. I skipped a source whose terms forbid scraping.

Duplicates are matched on title, start time (within 30 minutes) and venue, using each city's local dates so evening shows don't split across days. They're hidden, never deleted, and recomputed every run, so a wrong match fixes itself when the rules improve. Neighborhoods come from a point-in-polygon check against official boundaries where a city has them, like Chicago's 77 community areas, in plain Python with no extra database extension.

Each run logs per-source results, retries timeouts and rate limits with backoff, and fails loudly after three failures in a row. Events are stored in Postgres on Supabase with row-level security, and the Next.js site on Vercel reads them server-side.

## How I tested it

Parser tests run against saved responses from each source, and every push typechecks and builds the site.

## What I'd do next

The app is complete and working. From here I'm adding improvements as they come up.
