# Vert

Describe the trail run you want in plain words, and Vert finds a route in Marin County, California that fits.

**[Open Vert](https://vert.monster)** · **[Use Vert in Claude](https://vert.monster/claude)**

![Vert's trail routes drawn over a relief map of Marin, with one loop on Mount Tamalpais highlighted](vert-routes.jpg)

Built by Leela Sarukkai and Emma B. This page explains how Vert works. The source code is private.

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

The library began with 53 routes curated by hand. The rest come from a route generator we built, which plans loops and out-and-backs on trails where running is allowed. Nothing reaches runners until we publish it ([how we decide](#how-we-test-it)).

Trail rules are recorded by land manager, because neighboring parks can differ on dogs, opening hours and access. Heights come from USGS 3DEP elevation data, so climbing is measured the same way on every route.

## How we test it

Code can check whether a trail is open and whether a route is the right length. It can't tell whether a route is worth running, so people decide that.

### People approve the routes

We built a private review tool, Curate, for deciding what gets into the library.

1. **Generate.** The route generator proposes loops and out-and-backs from each trailhead at a range of distances.
2. **Screen.** Code drops any route that uses a path where running isn't allowed, spends too long on roads, or has a side trip that leads nowhere.
3. **Judge.** One of us looks at each remaining route on a map, with its trails listed in order, and marks it Keep, Maybe or Reject, with a note on why when it helps.
4. **Edit.** A kept route becomes a draft. Its name, description, scenery tags, water and parking are filled in from map data for us to check and correct.
5. **Publish.** Only published routes can be suggested to runners.

In one round we marked 519 generated routes and rejected 47. The reasons went back into the generator. For example, several rejected out-and-backs turned around at small ponds, so out-and-backs no longer turn at ponds.

For the largest batch, 675 drafts made from routes we had already kept, we read 50 closely before publishing. We chose 15 of those to stand for different kinds of route, such as the very long, the street-heavy and the unusual, and applied what we learned to the whole batch.

People make the calls on trail rules too. We confirm each land manager's rules on running and dogs before the generator relies on them, and we reviewed more than 1,700 paths whose status was unclear on the map.

### Evals check the suggestions

Every code change runs these automatically:

| Check | What it asks |
| --- | --- |
| 36 everyday searches | Do the routes shown fit what the runner said? "Two hours, hilly" is one. |
| 136 recommendation cases | Do ranking, pace, weather and saved preferences behave as they should? |
| 365 code tests | Do the app, route generator and trail rules work as built? |

The search check scores results against the runner's own words, such as distance, time, place or a dog coming along. On the latest run, the top pick fit in 33 of 35 searches, and 95 of the 99 routes shown fit. None broke a safety rule.

A change fails if any search does worse than the saved baseline, or if a single route shown is closed, shut at that hour or off limits to the runner's dog.

Another 104 cases test the language model itself: whether it reads a request correctly, including awkward ones like "12 miles, not in the Headlands".

### After launch

- **Trail closures** are checked every day against the land managers' pages and National Park Service alerts. We get an email when something changes.
- **The live site** is checked every hour, including a full test search.
- **Runners** can rate a suggestion, then say how the run went. Reports of a closed or unsafe trail are listed first when we review feedback.

## Built with

Next.js, TypeScript, Mapbox, Postgres on Neon, Claude, GraphHopper and Vercel. Trail data comes from OpenStreetMap contributors, elevation from USGS and weather from Open-Meteo and the National Weather Service.
