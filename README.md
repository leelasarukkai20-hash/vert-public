# Vert

Describe the trail run you want in plain words, and Vert finds a route in Marin County, California that fits.

**[Open Vert](https://vert.monster)** · **[Use Vert in Claude](https://vert.monster/claude)**

![Vert's trail routes drawn over a relief map of Marin, with one loop on Mount Tamalpais highlighted](vert-routes.jpg)

Built by Leela Sarukkai and Emma Broderick. This page explains how Vert works. The source code is private.

## What it does

Ask for something like "12 miles, lots of climbing, singletrack, ocean views". Vert returns a top pick and two alternates, each with a map, an elevation profile, a time estimate and the reasons it was chosen.

- Routes can be saved for offline use, shared with a link or downloaded as GPX.
- Time estimates start from the runner's own easy pace and adjust for the grade of every climb and descent.
- Inside Claude, Vert can work with what a runner's calendar and training say about their day. It receives only the details a search needs, such as distance and time available.

## How it works

1. **AI reads the request.** A language model turns the runner's words into structured fields: distance, climbing, surface, scenery, start and things to avoid.
2. **Code picks the routes.** A rules-based ranker scores a library of more than 700 routes against those fields. The model never picks or invents a route.
3. **Safety checks come first.** Routes affected by a recorded trail closure, land that is shut at that hour or a Red Flag Warning are left out.
4. **Reasons come from data.** Each "why this route" is built from measured facts about the route, not written freely by the model.

## Where the routes come from

The library began with 53 routes curated by hand. The rest come from a route generator we built, which plans loops and out-and-backs on trails where running is allowed. We approve routes before runners can see them.

Trail rules are recorded by land manager, because neighboring parks can differ on dogs, opening hours and access. Heights come from USGS 3DEP elevation data, so climbing is measured the same way on every route.

## How we test it

Automated evals check that requests are read correctly, that suggestions fit what was asked, and that no closed or off-limits route is shown. The search evals fail on any safety problem.

## Built with

Next.js, TypeScript, Mapbox, Postgres on Neon, Claude, GraphHopper and Vercel. Trail data comes from OpenStreetMap contributors, elevation from USGS and weather from Open-Meteo and the National Weather Service.
