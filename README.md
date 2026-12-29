# Vert

Describe the trail run you want in plain words, and Vert finds a route in Marin County, California that fits.

**[Open Vert](https://vert.monster)** · **[Use Vert in Claude](https://vert.monster/claude)**

![Vert's trail routes drawn over a relief map of Marin, with one loop on Mount Tamalpais highlighted](vert-routes.jpg)

Built by Leela Sarukkai and Emma Broderick. This page explains how Vert works. The source code is private.

## What it does

Ask for something like "12 miles, lots of climbing, singletrack, ocean views". Vert returns a top pick and two alternates, each with a map, an elevation profile, a time estimate and the reasons it was chosen.

- Routes can be saved for offline use, shared with a link or downloaded as GPX.
- Time estimates start from the runner's own easy pace and adjust for the grade of every climb and descent.

## Two ways to ask

**Ask Vert.** Go to [vert.monster](https://vert.monster), sign in with an email and describe the run.

**Ask Claude.** Vert is also a custom connector (an MCP server), so Claude can search it in the middle of a conversation. Add `https://vert.monster/api/mcp` as a custom connector, following [these steps](https://vert.monster/claude). Searching needs no sign-in.

For example, you ask:

> Find me an 8 mile trail run with ocean views on Saturday. I'm free 9 to 11.

Claude reads the request and calls Vert:

```json
{
  "tool": "find_routes",
  "arguments": {
    "distance_miles": 8,
    "scenery": ["ocean-views"],
    "date": "2027-01-02",
    "start_hour": 9,
    "finish_by": "11:00"
  }
}
```

Vert answers with three different runs that fit:

| Route | Miles | Climbing | Estimated time |
| --- | --- | --- | --- |
| [Pelican Inn / Green Gulch / Dias Ridge Loop](https://vert.monster/routes/pelican-inn-green-gulch-dias-ridge-loop) | 8.1 | 1,286 ft | 1 h 46 min |
| [Headlands Fire Road Loop](https://vert.monster/routes/headlands-fire-road-loop) | 8.1 | 1,526 ft | 1 h 48 min |
| [Oakwood / Pirates Cove Loop](https://vert.monster/routes/oakwoodvalley-piratescove-loop) | 8.0 | 1,742 ft | 1 h 53 min |

This is a real call from December 29, 2026. Results change with closures, land hours and the runner's pace.

The connector has four tools:

- `find_routes` searches the library.
- `get_route` gives one route's details.
- `save_route` keeps a route in the runner's Vert account. It needs sign-in.
- `log_run` records that the runner ran a route. It needs sign-in.

If Claude can also see a runner's calendar or training, it can use them to choose the distance and time. Vert asks Claude to send only those choices, never the calendar or activities themselves.

## How it works

1. **AI reads the request.** A language model (or Claude, when you ask there) turns the runner's words into structured fields: distance, climbing, surface, scenery, start and things to avoid.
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
