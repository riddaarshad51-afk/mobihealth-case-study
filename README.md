# MobiHealth — Telemedicine Platform

> **Case study.** The production code is private under NDA, so this repo documents what I worked on and how. Happy to walk through the details on a call.

## What is MobiHealth?

MobiHealth is a telemedicine platform connecting patients with doctors: appointment booking, video consultations and patient records.

## My role

I worked on core patient-facing features of the platform.

## What I built

- **Doctor appointment booking** — search, availability and scheduling flows
- **Video calling functionality** for remote consultations
- Application features across the stack with **React and Node.js**
- Data modeling and persistence with **PostgreSQL**

## Tech stack

`React` `Node.js` `PostgreSQL` `REST APIs` `WebRTC`

## What was hard

- Booking is a race: two patients must never land the same slot. Availability checks and writes had to be safe under concurrency
- Video calls need to survive bad networks — handling reconnects and degraded quality gracefully

> I've open-sourced a small demonstration of double-booking protection (conflict-safe writes, idempotency, tests) in [appointments-api](https://github.com/riddaarshad51-afk/appointments-api).

---

More about me: [github.com/riddaarshad51-afk](https://github.com/riddaarshad51-afk)
