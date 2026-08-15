# The Others

> **They don't follow you. They don't wait for you. They live here too.**

**The Others** is an experimental autonomous-survivor platform for
**Project Zomboid Build 42 multiplayer**.

It adds persistent survivors with their own Homes, needs, inventories and goals.
They move through the real game world, gather supplies, interact with persistent
objects and continue living even when no human players are online.

They are not player-owned companions. They are other people trying to survive in
the same world.

> [!IMPORTANT]
> **The Others is under active development.**
>
> There is no supported public release or production installation procedure yet.
> Development artifacts are not intended for public servers.

---

## The idea

You log out, but the world does not stop.

A survivor becomes hungry. They gather a small group, leave Home, follow the
roads, search real buildings and carry food back to the kitchen. When you return,
the world should reflect what actually happened while nobody was watching.

Survivors may be at Home, scavenging, reading, injured, carrying supplies,
helping someone, missing or dead. They do not exist only when a player is nearby,
and they do not wait in stasis for commands.

---

## Current status

| Area | Status |
| --- | --- |
| Public release | **Not yet available** |
| Current PZ target | **Build 42.20.2** |
| Primary environment | Dedicated-server multiplayer |
| Core runtime | Server-side Java |
| Survivor body | Genuine server-owned `IsoPlayer` |
| Fake client or Steam login | None |
| Empty-server operation | Proven in isolated development |
| Focused autonomous party scale | 1–5 survivors |
| Production support | Not yet available |

Current development has been validated with ordinary unmodified multiplayer
clients. A future public release may include a lightweight Workshop companion
for distribution, diagnostics or admin integration.

Project Zomboid's internal Java behavior can change between builds, so
compatibility is treated as an exact-build contract rather than a general
"Build 42" promise.

---

## Current capabilities

The private development runtime currently includes:

### Persistent survivor bodies

- Genuine server-owned `IsoPlayer` materialization.
- Durable identity, name, appearance, equipment and inventory.
- Stable OnlineID allocation.
- Cold-start restoration after a server restart.
- Persistent death, corpse and inventory consequences.

### Real multiplayer movement

- Visibility to ordinary multiplayer clients.
- Server-authoritative WALK, RUN and SNEAK movement.
- Collision-aware navigation and bounded detours.
- Door, window, fence and supported wall traversal.
- Long-distance movement using bounded rolling world relevance.
- No teleporting to hide pathfinding failures.

### Home, needs and daily life

- Persistent Homes that survive restarts.
- Returning Home, indoor wandering and yard activity.
- Sitting, reading, television and radio activities.
- Eating, drinking, water refill and Home food handling.
- Responses to Hunger, Thirst, Fatigue, Endurance, Boredom and selected health
  or environmental conditions.
- Critical needs interrupt lower-priority activities.

### Inventory, Trade and food runs

- Genuine PZ items with exact item identity.
- Nested containers, backpacks, worn equipment and hand state.
- Server-authoritative item ownership changes.
- Transactional two-way Trade with cancellation and rollback.
- Restart-safe item custody.
- Autonomous food scavenging for parties of one to five survivors.

A current food run can include:

```text
assemble at Home
→ travel through the real world
→ discover and enter a building
→ search real containers
→ select useful food
→ regroup
→ return Home
→ deposit the exact carried items
```

Food Scavenging V1 is intentionally food-specific. It is not yet a generalized
medical, weapon, material or stockpile system.

---

## What makes it different?

### Genuine player-shaped survivors

A materialized survivor has a real Project Zomboid player body, OnlineID, world
position, collision, inventory, clothing, equipment and health state.

It is not a scripted zombie, decorative object, hidden Steam account, fake
network client, headless login or client-side illusion.

### Server-owned simulation

The dedicated server owns survivor decisions, missions, movement, world
interaction, inventory changes, persistence and replication. Clients display the
result; they do not control the survivor or authorize world mutations.

### Deterministic core behavior

Core survival behavior is bounded, deterministic, testable and local to the
server. It does not require ChatGPT, an LLM or another paid online service.

Optional external AI may eventually assist with dialogue or high-level advice,
but it will not control the real-time safety loop or call Project Zomboid APIs
directly.

### Exact-build and fail-closed design

Unsupported builds or unsafe item and world states are rejected rather than
silently accepted. A successful build or isolated test is not treated as proof
that every multiplayer, restart or load scenario is supported.

---

## How it works

```text
Project Zomboid world state
→ immutable survivor facts
→ needs, policies and goals
→ mission
→ bounded Project Zomboid capability
→ authoritative world mutation
→ vanilla-compatible client replication
```

The **Brain** decides what a survivor should try to achieve. A **mission** decides
how that goal is carried out. Bounded adapters perform the exact movement, item,
world and replication work.

---

## Not supported yet

The current supported capability set does not include:

- public production installation;
- combat autonomy, firearms or vehicle use;
- broad medical treatment, sleeping or cooking;
- generalized scavenging or Home stockpiles;
- relationships, social memory, households or factions;
- advanced threat behavior or full thermal survival;
- every building, furniture or traversal layout;
- broad late-join, reconnect and multi-client coverage;
- large survivor populations;
- arbitrary compatibility with other mods;
- unsupported Project Zomboid builds;
- singleplayer.

A feature should not be considered supported until it is explicitly included in
a published release.

---

## Releases and installation

There is currently no supported installation procedure.

The planned public distribution model has two parts:

1. A **server-side Java runtime** for autonomous simulation, persistence and
   authoritative world interaction.
2. A possible **lightweight Workshop companion** for distribution, diagnostics,
   compatibility information and admin integration.

The Workshop companion will not own survivor decisions, missions, inventory
authority or persistence. Subscribing to a future Workshop item alone will not
install the server-side Java runtime.

When releases become available, obtain them only from this repository's
[Releases](https://github.com/just3r/The-Others/releases) page.

Do not install unpublished development artifacts on a production server.

---

## Roadmap

Long-term development areas include:

- combat, fight-or-flight behavior and broader threat awareness;
- medical treatment, equipment acquisition and generalized scavenging;
- Home stockpiles, persistent motivations and social relationships;
- households, groups, dialogue and Home defence;
- broader reconnect, multi-client and bounded-population validation;
- public installation, update and server-admin tooling.

Roadmap items are directions, not promises. Runtime evidence may change their
order or reject an assumption entirely.

---

## Common questions

### Is this a traditional Lua NPC mod?

No. The authoritative survivor runtime is primarily server-side Java. Lua may be
used for bounded Workshop, presentation or admin-integration features.

### Do players need client-side survivor code?

Current development has been validated with ordinary unmodified clients. A
future release may include a lightweight Workshop companion, but the autonomous
runtime will remain on the server.

### Can I install it on my production server?

Not yet. There is no supported public release or production compatibility
promise.

### Is singleplayer supported?

Not currently. The project is multiplayer-first and focused on server-owned
survivors.

---

## Development journal

Longer technical notes, experiments and project updates are published at:

**https://truenpc.brokebackboys.org/**

---

## Disclaimer and license

The Others is an unofficial community project and is not affiliated with,
endorsed by or sponsored by The Indie Stone. Project Zomboid and related names,
trademarks and game content belong to their respective owners.

License terms for public source components and release artifacts will be
published before the first supported release. Until a license is added, no
permission to copy, redistribute or modify future source or release artifacts
should be inferred from the existence of this repository.
