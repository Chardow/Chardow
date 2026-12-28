# Signal

*People report a problem on a map and follow it until it is fixed.*

> An independent project. This is not an official service of any municipality.

![Signal](images/01-cover.png)

## The idea in 22 seconds
![Animation: a broken street lamp is reported, reaches the right team and gets fixed](images/animation.gif)

*[Watch as video (MP4)](images/animation.mp4)*

## The problem
A broken street lamp, a pothole or an overflowing bin is easy to notice and hard to report. People don't know which office is responsible, and after they report something they rarely learn what happened. Staff, in turn, need to see what is urgent and which deadlines are about to pass.

## The solution
A resident marks the spot on a map, picks a category, adds a photo and leaves an email. The report goes to the responsible team with a deadline. From then on everyone can follow it on a public page, from "New" to "Fixed".

## Where it fits
Signal is designed for municipalities. The same idea works wherever people report problems at a place and someone has to fix them on time: a campus, a business park, a housing complex or a large facility.

## What it does
- **For residents:** a report in four short steps on the phone, and an email when something changes.
- **For everyone:** a public map and statistics that show what gets fixed, and how fast.
- **For staff:** one queue with the overdue reports on top.

| Marking the spot | Following a report |
|---|---|
| ![Marking the spot on the map](images/02-report-location.png) | ![A report's public page](images/05-report-timeline.png) |

![Public map of reports](images/04-public-map.png)
*The public map*

![Public statistics](images/06-public-statistics.png)
*Public statistics*

![Staff queue](images/07-staff-queue.png)
*The staff queue*

*All reports, teams and numbers are made up. Interface in Bulgarian. Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.*

## What I learned
- **Open to the public, but private for the person.** A map of reports can reveal where someone lives, so the public sees only an approximate place and never who sent the report.
- **Photos need care too.** Faces and number plates in the photos of finished work are blurred before publication, without sending them to an outside AI service.
- **Statistics must be honest.** A team shouldn't look good by closing one report and ignoring the rest, so overdue open reports count too.
- **Colour is not enough.** Every status also has its own shape and label, so the map works for colour-blind people.

## Built with
Next.js, React, TypeScript, PostgreSQL, Python.

## Status
**Working MVP** on a test environment, ready for a first pilot. It is not yet open to the public.

## My role
Product idea, decisions and direction: me. A teammate runs the server infrastructure and built the photo-blurring service. Development was done with AI agents (Claude Code) under our direction.

[← All projects](../../README.md)
