# OpSecMaster

A client-side Fabric mod for **Minecraft 26.2** that keeps servers from fingerprinting the mods and
key binds you have installed.

It shuts the usual ways a server tries to detect client mods:

- **Signs and anvils** — text a server writes on a sign, or into the anvil rename box, is resolved the
  way an unmodified client would, so mod translations and mod key binds never travel back.
- **Join query (known packs)** — mod data packs are dropped from the answer; only vanilla packs remain.
- **Channels and brand** — optionally the mod channels and the Fabric brand are hidden.
- **Resource packs** — a server can offer a pack from an address on *your* computer to probe which
  programs and mods are running; those requests are stopped and look like a failed download.

## Supported versions

- **Minecraft:** 26.2 (every 26.2.x patch — 26.2, 26.2.1, …). Guaranteed only on 26.2; the mod refuses to load on 26.3 or newer so a changed internal cannot break protection silently.
- **Mod loader:** Fabric Loader 0.19.3 or newer.
- **Required:** Fabric API. **Java:** 25 or newer.

**Per-mod allow list.** Pick exactly which mods a server may see (for example a voice chat mod, so it can
connect). Everything else stays hidden.

**Server log.** Every visit is recorded — which probe, when, and what the server was told instead.

## Usage

- `/opsecmaster` — settings
- `/opsecmastermods` — mod permissions
- `/opsecmasterlogs` — server log

The settings also open from Mod Menu. Needs **Fabric Loader** and **Fabric API**.

## Q&A

**Why is the jar obfuscated?** Multiple reasons.

**Is it a RAT?** Nope.

**Author?** extez061
