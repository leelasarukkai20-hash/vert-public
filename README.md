# Vert

Vert is an AI-native trail running app. Describe the run you want in one plain-language request, and it finds a route in Marin County, California that fits.

**[Open Vert](https://vert.monster)** · **[Use Vert in Claude](https://vert.monster/claude)**

![Vert's trail routes drawn over a relief map of Marin, with one loop on Mount Tamalpais highlighted](vert-routes.jpg)

Co-founded by Leela Sarukkai and Emma B. This page is an overview. The source code is private.

## The problem

Vert started with a problem Leela had as a competitive trail runner: finding the right route for each run.

A runner usually knows what they want from a run, such as "12 miles with lots of climbing". Turning that into a route means studying maps, checking which trails are open and guessing how long it will take. That is a lot of work before the run has even started.

## What runners need

- **To ask in their own words**, without learning a set of filters.
- **A route that fits the day**: the distance, the climbing, the scenery and the time they have.
- **A route they can trust**: open, allowed and worth running.
- **A realistic finish time** for their own pace on that terrain.

## The solution

One request, such as "12 miles, lots of climbing, singletrack, ocean views", returns a top pick and two alternates. Each comes with a map, an elevation profile, a time estimate and the reasons it was chosen. Runners can save a route for offline use, share it with a link or download it as a GPX file.

There are two ways to ask:

- **In Vert.** Go to [vert.monster](https://vert.monster), sign in with an email and describe the run.
- **In Claude.** Vert is also an MCP app, so runners can ask in a conversation they are already having and see the routes there as cards. Searching needs no Vert account. [Here is how to add it](https://vert.monster/claude).

For example, ask Claude:

> Find me an 8 mile trail run with ocean views on Saturday. I'm free 9 to 11.

Vert returned these three on December 30, 2026:

| Route | Miles | Climbing | Estimated time |
| --- | --- | --- | --- |
| [Pelican Inn / Green Gulch / Dias Ridge Loop](https://vert.monster/routes/pelican-inn-green-gulch-dias-ridge-loop) | 8.1 | 1,286 ft | 1 h 46 min |
| [Headlands Fire Road Loop](https://vert.monster/routes/headlands-fire-road-loop) | 8.1 | 1,526 ft | 1 h 48 min |
| [Oakwood / Pirates Cove Loop](https://vert.monster/routes/oakwoodvalley-piratescove-loop) | 8.0 | 1,742 ft | 1 h 53 min |

### How a request becomes a route

1. **AI understands the request.** It turns the runner's words into a distance, climbing, scenery, start time and anything to avoid.
2. **Vert matches it to real routes.** It ranks a library of more than 700 routes, most of them created by a route generator we built. The AI never makes up a trail.
3. **Unsafe options are removed.** Vert leaves out routes with a recorded closure, on land that is shut at that hour or under a Red Flag Warning.

## How we test it

We ask three questions, and each needs a different kind of test.

### Is this route worth running? People decide.

Software can measure a route, but it can't tell whether a runner would enjoy it. One of us looks at each generated route on a map and marks it Keep, Maybe or Reject, often with a reason. Only routes we publish can be suggested to runners.

In one round we reviewed 519 generated routes and rejected 47. The reasons improve the generator. For example, we kept rejecting routes that turned around at small ponds, so it no longer turns around there.

### Is the generator getting better? We check it against our own decisions.

Those Keep and Reject decisions are our ground truth. When we change how routes are generated, we can plan the same runs again and compare. The routes we kept should still appear, and the ones we rejected should not.

### Does Vert give runners what they asked for? Evals check.

We keep 276 test cases with known right answers:

| What we test | Cases | Example |
| --- | --- | --- |
| Full searches | 36 | Does "45 minutes in the Headlands" return runs that fit? |
| Understanding the request | 104 | Does Vert read "a 12-mile route, but not in the Headlands" correctly? |
| Recommendations | 136 | Do ranking, pace, weather and daylight work as they should? |

In the search test, the top pick fit the request in 33 of 35 searches, and none of the routes shown broke a safety rule. (The remaining search correctly returns nothing, because it asks for a run outside Marin.) If a change makes any search worse than before, the test fails.

### After launch

- Trail closure pages are checked every day, and we get an email when something changes.
- The live site is checked every hour, including a full test search.
- Runners can rate a suggestion and tell us how the run went. Reports of a closed or unsafe trail come first.

## Built with

Next.js, TypeScript, Claude, Mapbox, GraphHopper, Postgres on Neon and Vercel. Trail data comes from OpenStreetMap contributors, elevation from USGS, and weather from Open-Meteo and the National Weather Service.
