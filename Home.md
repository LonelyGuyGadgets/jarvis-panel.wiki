# Jarvis Panel wiki

A living-room, Iron-Man-style touch panel for a homelab. A small server watches your gear, and a full-screen page on a tablet shows it as a glowing 3D holographic core with spoken alerts, a local AI butler, and a handful of silly easter eggs. It is a **fun project, not a utility**, and these pages explain what we built, why, how, and with what.

## Start here

| If you want to know... | Read |
|---|---|
| What this is and why it exists | [Why we built it](Why-We-Built-It) |
| How the pieces fit together | [Architecture](Architecture) |
| Every library, model and service used | [Tech stack](Tech-Stack) |
| Why we chose A over B | [Design decisions](Design-Decisions) |
| How it was built, step by step | [How it was built](How-It-Was-Built) |

## The panel and its features

- [The holo-core interface](The-Holo-Core-Interface): look, layout, themes, buttons
- [Voice and sound](Voice-and-Sound): synthesised effects, spoken alerts, local text to speech
- [The AI butler and guest AIs](The-AI-Butler-and-Guests): personas, quips, who answers when
- [Ultron takeover and the light show](Ultron-and-the-Lights)
- [Smart home and data sources](Smart-Home-and-Data-Sources): Plex, Pi-hole, Home Assistant, Govee, sensors, disks
- [Touch, gesture and URL reference](Touch-and-URL-Reference)

## Running it

- [Hardware and deployment](Hardware-and-Deployment)
- [Configuration reference](Configuration-Reference)
- [Security model](Security-Model)
- [Testing and TDD](Testing-and-TDD)
- [Extending it](Extending-It)
- [Gotchas and lessons learned](Gotchas-and-Lessons-Learned)

## At a glance

- About 4,100 lines of Python and JavaScript, no front-end build step.
- 210 Python tests and 37 JavaScript tests.
- Runs on a small Linux box (server) and any browser in kiosk mode (display).
- Built in a single day of pair-programming with [Claude Code](https://claude.com/claude-code). See [How it was built](How-It-Was-Built).

*Fan project. J.A.R.V.I.S., E.D.I.T.H., F.R.I.D.A.Y., JOCASTA and Ultron are Marvel characters; the personas here are written from scratch and the project is not affiliated with Marvel or Disney.*
