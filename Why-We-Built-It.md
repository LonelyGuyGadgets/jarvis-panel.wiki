# Why we built it

## The idea

A homelab produces a lot of quiet information: CPU load, who is streaming from Plex, how many ads Pi-hole blocked, whether a disk is unhappy, which lights are on. Most dashboards present that as a grid of numbers in a browser tab nobody looks at.

We wanted the opposite: a wall-mounted screen in the living room that looks like something from a film, tells you at a glance whether everything is fine, speaks up only when something changes, and has a personality.

## Goals

- **Beautiful first.** A purely visual centrepiece (the holo-core) where every element is data shown as geometry, with no text in the middle.
- **Glanceable.** Healthy means calm cyan; trouble changes the core's colour and the room hears about it once.
- **Touch-friendly.** Big buttons, hold-to-confirm for anything that changes state.
- **Local.** Voice synthesis, speech recognition and the AI butler all run on the home network. Nothing about the house is sent to a cloud AI.
- **Fun.** Easter eggs, guest AIs, a villain who takes over the house. If a feature is only useful, it probably is not in here.

## Non-goals

- Not a replacement for a smart-home app. The author already controls lights with a smart speaker, so Jarvis does not try to be the primary light controller. Voice commands exist but are deliberately small.
- Not a monitoring system. Alerts are a courtesy; real alerting belongs in a tool built for it.
- Not multi-user or internet-facing. There is no login and it must stay on the LAN. See [Security model](Security-Model).

## Anti-goals (things that would make it a failure)

- **Nagging.** The panel stays silent about problems that already existed when the page loaded. Only changes are spoken.
- **Hidden magic.** The AI can talk but can never act. Every state change is an explicit, allow-listed command.
- **A tweaked dashboard.** Early feedback was clear that a restyled grid was not the goal. The design was reworked into the holo-core for exactly that reason. See [Design decisions](Design-Decisions).

## Who it is for

Anyone with a home server and a spare tablet who wants a conversation piece. It is written for one specific house, so expect to edit `config.toml` for your own devices. See [Configuration reference](Configuration-Reference) and [Extending it](Extending-It).
