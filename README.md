![Run Tom Run — A training plan for a changing week. A personal project by Thomas Lhumeau.](assets/cover.png)

Moving a run on my calendar takes seconds. Working out what that does to the rest of the week takes much longer. I built **Run Tom Run** to help me make those decisions while training around work and family.

I design and build this mobile-first web app, then test it in my own training. I use Lovable to prototype, write rules for the decisions I can predict and use AI to explore the ones I can’t.

## A meeting moves. What still fits?

I planned an easy 8 km before work. Now I have half an hour. At 6:00 per kilometre, I could squeeze in 5 km if everything went perfectly. I designed the shortcut to leave a little room.

![An 8 km easy run becomes a proposed 4.5 km at the same pace, leaving three minutes spare.](assets/today.png)

I keep the easy effort and give up 3.5 km. I can accept the shorter session, keep the original, or undo the change later.

**An edit on my phone can leave the original workout on my watch.** The confirmation screen warns me when I’ve already sent the session, while I still have time to check it.

## Am I behind, or is this the hill?

Imagine reaching the top of a climb at kilometre four in **18:43**. For a 45-minute 10K, even pacing puts me 43 seconds behind. On this course, the terrain-adjusted plan puts me exactly on time.

![A simulated 10K. The terrain-adjusted strategy reaches the top of the hill 43 seconds after the even strategy. All three finish in 45 minutes.](assets/race.png)

Race Lab holds the finish target constant so I can compare even pacing, a progressive start and a strategy based on elevation. If the route file lacks usable elevation data, the app explains why it can only show the first two.

[Inspect the simulated checkpoint times (CSV)](assets/10k-checkpoints.csv) · The route climbs 60 metres between kilometres two and four and descends between five and seven.

## Where AI fits

“Move my long run to Sunday” sounds straightforward until Monday already has intervals. I want the coach to flag that conflict, show what would move and let me decide.

| Responsibility | How I built it |
| --- | --- |
| Review the week | React, TypeScript and TanStack Start show planned sessions, completed activities and proposed edits. |
| Interpret a request | I use an OpenAI model through Lovable’s AI Gateway to interpret the request and propose a change. Training rules check the schedule and protect completed sessions. |
| Keep the plan consistent | Supabase and PostgreSQL store plans, activities and revisions. A proposal based on an older plan needs another review. |
| Connect training tools | The app imports recorded runs and exports structured workouts to a training calendar. I keep those two directions separate so an edit never implies a watch has already updated. |

### What I test

A late activity sync can make a completed session look like a missed run. One Vitest regression test checks that once the recorded run is available, the coach no longer suggests making it up. Another checks that all three pacing strategies reach the same target within one second.

### What comes next

I’m exploring a native iOS version. The first thing I want to test is whether I can check today’s session, adapt it and verify what’s on my watch before I leave the house.

---

*This is a product portfolio. The illustrations and checkpoint file use synthetic data. The application source code and personal training records are private.*
