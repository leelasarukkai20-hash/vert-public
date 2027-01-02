# Vert

Vert is an AI-native trail running app. Describe the run you want in one plain-language request, and it finds a route in Marin County, California that fits.

**[Open Vert](https://vert.monster)** · **[Use Vert in Claude](https://vert.monster/claude)**

![Vert's trail routes drawn over a relief map of Marin, with one loop on Mount Tamalpais highlighted](vert-routes.jpg)

Co-founded by Leela Sarukkai and Emma B. This page is an overview. The source code is private.

## The problem

Vert comes out of a common problem a lot of runners face. When you're training for something big, you don't always want to run the same thing. You want to find new, challenging routes.

On trails, that takes more work. You need to know the trail conditions and the forecast, and you need a route you can open offline. That means pulling together a lot of different data sources yourself.

Leela and Emma faced this problem too. They met trail running up Mount Tam one morning for sunrise, and after many conversations on the mountain and with their friends, they realized how common it was.

## What runners need

- A route that fits their training plan, with the right miles and climbing for that day
- A route that works for where they want to run and how much time they have
- A clear route on trails that are open

## The solution

You tell Vert what you want to run, like "12 miles, lots of climbing, singletrack, ocean views". It gives you a top pick and two alternates, and says why it chose them.

- Each route has a 3D map, an elevation profile and a time estimate.
- Routes with a recorded closure, a Red Flag Warning or land that's shut at that hour don't come up.
- You can save a route to your phone and open it without signal, share it with a link or download the GPX file.

### How a request becomes a route

1. AI reads the request and pulls out the distance, climbing, scenery, start time and anything to avoid.
2. Vert looks for routes that match. Most of them come from a route generator we built on real trail data. The AI never makes up a trail.
3. Anything closed, off limits at that hour or under a Red Flag Warning gets removed.

## Vert in Claude

Vert also works inside Claude. You can search it without a Vert account. [Here's how to add it](https://vert.monster/claude).

It's an MCP-based app. MCP is a standard way for an AI assistant to use other apps. You talk to Claude like you normally would, and Claude calls Vert when it needs a route. The routes come back as cards with a map, right in the chat.

For example, ask Claude:

> Find me an 8 mile trail run with ocean views on Saturday. I'm free 9 to 11.

Vert returned these three on December 30, 2026:

| Route | Miles | Climbing | Estimated time |
| --- | --- | --- | --- |
| [Pelican Inn / Green Gulch / Dias Ridge Loop](https://vert.monster/routes/pelican-inn-green-gulch-dias-ridge-loop) | 8.1 | 1,286 ft | 1 h 46 min |
| [Headlands Fire Road Loop](https://vert.monster/routes/headlands-fire-road-loop) | 8.1 | 1,526 ft | 1 h 48 min |
| [Oakwood / Pirates Cove Loop](https://vert.monster/routes/oakwoodvalley-piratescove-loop) | 8.0 | 1,742 ft | 1 h 53 min |

### The tools Claude can use

| Tool | What it does | Why it's there |
| --- | --- | --- |
| `find_routes` | Takes what you asked for, like distance, climbing, scenery and start time, and returns up to three routes. | So you can ask for a run in your own words. |
| `get_route` | Gets the details of one route, like the surface, water, dogs, parking and closures. | So you can ask questions before you pick one. |
| `save_route` | Saves a route to your Vert account. The card has a button to keep it on your phone. | So you have it when there's no signal. |
| `log_run` | Records that you ran a route, after Claude compares your run with 12 points along it. | So you have a record of your runs, and it helps us check the route. |

If you've connected your calendar or Strava to Claude, it can use your free time and your usual pace to pick a better route.

### The guardrails

- **Real trails only.** Claude can only suggest routes that are already in Vert. It can't make one up.
- **Closed routes are left out.** So are routes under a Red Flag Warning or on land that's shut at that hour. If that hides a route you would have seen, Claude is told to let you know.
- **Marin only, for now.** Vert covers part of Marin today. If you ask about somewhere else, Claude is told to say so.
- **You sign in before anything is saved.** Searching needs no account. Saving a route or logging a run does, and you approve the connection first.
- **Vert only needs a little about you.** Claude is told to send Vert only what it needs, like your pace or how long you have. Vert doesn't ask for your activities, heart rate or calendar events, and it doesn't keep your pace or free time.
- **A run has to match the route.** It only counts as checked if it passed at least 10 of the 12 points.

## How we test it

We ask three questions, and each needs a different kind of test.

### Is this route worth running? People decide.

Software can measure a route, but it can't tell whether a runner would enjoy it. One of us looks at each generated route on a map and marks it Keep, Maybe or Reject, often with a reason. Only routes we publish can be suggested to runners.

In one round we reviewed 519 generated routes and rejected 47. The reasons improve the generator. For example, we kept rejecting routes that turned around at small ponds, so it no longer turns around there.

### Is the generator getting better? We check it against our own decisions.

Our ground truth is the set of Marin routes we picked and tagged by hand when we started. Keep and Reject are our expert feedback on the routes the generator makes. When we change the generator, we plan the same runs again and check it against both.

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
