# Groopy

*An Android day planner that turns your list of errands into a timed route on the map.*

![Groopy](images/01-cover.png)

## The idea in 21 seconds
![Animation: a pile of errands becomes an ordered day and a route on the map](images/animation.gif)

*[Watch as video (MP4)](images/animation.mp4)*

## The problem
A day full of errands is a puzzle: the clinic at 8:00, a parcel office that closes at noon, a meeting at 13:00, and groceries somewhere in between. To-do apps list the tasks but don't know where they are. Map apps draw a route but don't know about your appointments, opening hours or how long each stop takes.

## The solution
Add what you need to do, and Groopy puts it in order. It tells you when to leave, which stop comes next and when you will be done. If something doesn't fit in the day, it says so and tells you why.

## What it does
- **Plans the whole day** around appointments, opening hours and travel time.
- **Shows it two ways:** a route on the map and a timeline with arrival times.
- **Protects what matters:** when the day is too short, the least important tasks drop out first.
- **Handles real life:** a missed task waits for your decision, whether now, another time or another day.

| The route | The timeline | A missed task | Dark theme |
|---|---|---|---|
| ![Route on the map](images/02-map-route.png) | ![Day timeline](images/03-day-timeline.png) | ![Missed task](images/04-missed-tasks.png) | ![Dark theme](images/07-dark-map.png) |

*Made-up sample data, interface in Bulgarian. Maps © Google.*

## What I learned
- **"Go to the nearest place next" is not good enough.** I compared my first version with the shortest possible route on 1,200 simulated days. With seven tasks of mixed priority it travelled 45% further than necessary. After the redesign, the extra distance in the same test is 0%.
- **"Important" doesn't mean "first".** At first, a high priority caused long detours. Now it means "make sure it gets into the day". On 600 more realistic simulated days, 4,044 tasks fit instead of 3,718, and late arrivals dropped from 275 to 159.
- **Real days don't follow the plan,** so a plan has to be easy to refresh from wherever you are.

*These figures come from simulated days in Sofia with estimated travel times, not from real trips.*

## Built with
Kotlin, Material 3, Google Maps Platform.

## Status
**Working app**, tested on a phone. There is no public download yet.

## My role
Idea, first version, product decisions and testing: me. The redesign and the new planner were developed with AI agents (Claude Code) under my direction.

[← All projects](../../README.md)
