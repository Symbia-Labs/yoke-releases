# Yoke

An independent Mac, iPad and iPhone controller for the Universal Audio OX Amp Top Box. Every OX in the room on one screen, the whole rig editable in place, the front panel from software or MIDI, all four insert slots on every channel, and, on the Mac, an MCP server so an agent can run the box.

This repository holds the downloads and release notes. Yoke's source is not published; the "Source code" archives GitHub attaches to each release contain only this README.

**[Get Yoke on the App Store](https://apps.apple.com/app/id6814677910)** — $4.99, one-time purchase for Mac, iPad and iPhone. The Mac builds under [releases](https://github.com/Symbia-Labs/yoke-releases/releases) are earlier betas.

## Requirements

- macOS 13 or later, on Apple Silicon or Intel (one universal app, from 1.0.0-rc.4), or iOS and iPadOS 16 or later.
- An OX Amp Top Box on firmware 1.2.0, on the same network as the Mac, iPad or iPhone, or reachable by address.

## Installing

These steps are for the beta builds. They are signed with our Developer ID and notarized by Apple, so they open without a Gatekeeper warning.

1. Open the DMG and drag **Yoke** to Applications.
2. On first launch macOS asks **"Allow Yoke to find devices on local networks?"** Click **Allow**. Yoke finds OX units with mDNS and talks to them over the LAN; without this it sees nothing.

Builds downloaded before September 21, 2026 were unsigned. Installing a signed build over one of those keeps your settings, and macOS asks for the network permission once more.

## Beta terms

Everything in the beta builds is free until the end of the beta, the date shown under the gear at the top right → **License** (December 31, 2026). After that they keep working. Nothing is locked either way.

Builds before 1.0.0-rc.3 stop working on their date; install a newer one from this page.

## Reporting a problem

Click the ⚠ at the top right of the app, describe what happened, and Yoke writes `yoke-report-<time>.zip` with its own log, the unit's snapshot and daemon logs, and, on the Mac, any macOS crash reports. Nothing is sent automatically. Email the zip to **help@symbia-labs.com**.

## What it never does

Yoke writes only the controls you touch, and every write is read back from the unit. It never changes speaker impedance, saves a preset only when you press Save (over a user preset, or as a new one), never deletes, moves, imports or exports presets, and never touches firmware, passwords or the unit's reset paths. Loading a preset or changing RIG/bank discards unsaved edits on the OX, exactly like turning the physical knob; the app says so before it runs.

---

Yoke is an independent product of Symbia Labs and is not affiliated with or endorsed by Universal Audio. OX and OX Amp Top Box are trademarks of Universal Audio, Inc.
