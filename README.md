# SparkStream Sound Library

A curated library of free, commercial-safe sound effects for use in [SparkStream](https://sparkstreamapp.com), browsable from any sound picker in the app. Hosted here so the app itself never has to bundle hundreds of megabytes of audio: sounds are fetched and cached on demand, only when a streamer actually picks one.

## Licensing

Every sound in this repository is sourced from [Kenney](https://kenney.nl), released under **Creative Commons Zero (CC0 1.0 Universal)** — public domain. You may use, modify, and redistribute these sounds for any purpose, including commercial streaming, with no attribution required and no royalties owed.

We credit Kenney throughout the app anyway, because it's the right thing to do even when a license doesn't require it.

The original license text bundled with each source pack is preserved verbatim in [`credits/`](credits/), one file per pack.

## Structure

- `manifest.json` — the catalogue: every sound's id, name, category, source pack, file path, size, and licence/attribution metadata. This is what the app reads.
- `sounds/<category>/` — the actual `.wav` files, converted from each pack's original format for compatibility with SparkStream's sound playback.
- `credits/` — the original CC0 license text from each source pack, archived for provenance.

## Provenance

| Category | Source pack | Sounds |
|---|---|---|
| Clicks & UI | [UI Audio](https://kenney.nl/assets/ui-audio), [Interface Sounds](https://kenney.nl/assets/interface-sounds) | 151 |
| Digital & Sci-Fi Beeps | [Digital Audio](https://kenney.nl/assets/digital-audio), [Sci-Fi Sounds](https://kenney.nl/assets/sci-fi-sounds) | 135 |
| Impacts & Whooshes | [Impact Sounds](https://kenney.nl/assets/impact-sounds) | 130 |
| RPG & Quest | [RPG Audio](https://kenney.nl/assets/rpg-audio) | 51 |
| Casino & Wins | [Casino Audio](https://kenney.nl/assets/casino-audio) | 54 |

All original packs downloaded directly from kenney.nl; nothing here has passed through a third-party redistributor.

## This is not an API

This repo is read directly by the SparkStream desktop app as static files (`manifest.json` + raw `.wav` downloads via GitHub's content delivery), the same pattern already used for release notes. It is not a general-purpose sound API and carries no uptime guarantee beyond what GitHub itself provides.
