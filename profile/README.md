<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/aviary-labs-logo.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/aviary-labs-logo.png">
    <img alt="Aviary Labs logo" src="assets/aviary-labs-logo.png" width="160">
  </picture>
  <h1>Aviary Labs</h1>
  <p>Small, focused software built to fix everyday frustrations with existing tools.</p>
  <p>Aviary Labs is a personal collection of apps born out of running into the same annoyances over and over: distracting overlays, simple utilities locked behind accounts or ads, and once-useful tools left unmaintained. Each project starts with a specific pain point and tries to solve it with minimal friction, sensible defaults, and interfaces that stay out of the way.</p>
</div>

## Projects

| App | Platform | Status | Focus |
| --- | --- | --- | --- |
| **Kestrel** | Windows 11 | Active | Minimal, customizable gaming FPS and metrics overlay |
| **Tandem Round Robin** | Web / PWA | Active | Account-free pickleball round-robin matchmaking |
| **Albatross** | Desktop | Active | Native desktop app targeting high refresh rate laptops that changes the refresh rate automatically based on charging status |
| **Magpie** | Desktop | In Development | Native Android screen mirroring for developers and power users |

### Kestrel

An FPS counter and gaming metrics overlay built for Windows 11 in C# (.NET 11) with WPF-UI and Fluent Design.

Most performance trackers offer limited visual customization and pull focus from the game with oversized fonts, loud colors, or cluttered layouts. Kestrel takes its cue from the restraint of Steam's built-in FPS counter and brings that minimal, customizable look to any game using low-overhead ETW monitoring.

- Tunable typography, colors, opacity, and screen positioning
- Native Fluent Design UI with dark, light, and system themes
- MIT-licensed

### Tandem Round Robin

A browser-based round-robin organizer built with React, TypeScript, and Firebase, deployed on Cloudflare as an installable PWA.

Getting 10 or more people onto courts around holidays and birthdays should not require everyone to download an app, create an account, or fight through ads just to figure out who plays whom next. Tandem handles matchmaking directly from a shareable link or room code.

- No app downloads, accounts, or ads required
- Supports larger groups with rotating or fixed formats and optional DUPR-style balancing
- Clean light and dark themes designed to stay readable outdoors

### Magpie

A native desktop Android screen-mirroring app built in Rust with Material Design, powered by scrcpy.

Created as a modern replacement for largely unmaintained tools like Vysor, Magpie pairs an intuitive GUI with native performance, with no companion phone app needed. It is being built first for day-to-day Android development work, where fast and dependable mirroring matters.

### Albatross

A native Windows and Linux app built in Rust and targeting laptops with high refresh rate displays.

Created as a utility to automatically adjust refresh rate based on whether or not the charger is plugged in to help extend battery life without requiring the user to remember to change the refresh rate manually every time. User configurable refresh rate settings and battery thresholds are also planned.

## Principles

- **Start from real friction.** Build only when existing options are distracting, overly gated, bloated, or abandoned.
- **Keep setup near zero.** Skip mandatory accounts, unnecessary installs, and clutter whenever the problem allows it.
- **Stay out of the way.** Favor clean, platform-appropriate interfaces (Fluent Design on Windows, Material Design for Magpie, and restrained web layouts) over noisy visuals.
- **Build for actual use.** Every app here gets used regularly at a desk, on a gaming PC, or at the court.

## How These Apps Are Built

Aviary Labs is maintained by an Android software engineer working solo on side projects. I use AI-assisted development workflows to cut through boilerplate and move quickly from idea to working software, while steering product decisions, UI restraint, and architecture from hands-on use.

## Why "Aviary"?

Every project here carries a bird theme: Kestrel, Magpie, Albatross, and Tandem Round Robin. My wife loves birds, and naming the umbrella Aviary felt like a fitting way to bring that into the software I build.
