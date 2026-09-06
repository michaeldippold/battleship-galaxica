# Battleship Galaxica — Todo

> Design-only project for now. This file tracks the *conversation*, not code.

## STATUS (2026-09-05)

`design.md` is the canon. One evening of design, docs only. Ruled so far:

- Browser-native stack; the agent must be able to build, test and deploy all of it.
- Humans only at stations; the owner never writes bots; private invite-only tables; no PvP; no
  lobbies. A game-control API exposes exactly a station's slice and verbs.
- Combat is live, never pre-resolved. The sim is a pure module that ticks live and is reproducible
  from seed plus recorded inputs.
- Voice is assumed on Discord and never integrated. The voice test: remove it and the concepts
  where communication matters must break. Every station's slice holds something another station
  needs and cannot get elsewhere.
- Every action costs a specific teammate something (pillar 7). "Press all the buttons" must fail.
- The ship is the persistent object, not the game. The viewscreen is truly shared.
- One clock with three states (running, paused with a fuse, paused) and one decision primitive
  (owner, audience, options, fuse). Initiatives are player-initiated actions with their own rules
  and asymmetry, never hidden roles.
- Four stations: Command (captain + helm), Tactical, Operations (sensors + comms), Engineering.
  Optional splits: Comms, Damage Control, Quartermaster (proposed).
- Docked ownership is exclusive; only the owner sees their checklist; no readiness gate on
  undocking. Docked time is a WoW vendor run, not a management layer.
- Talking is a real exit from combat; enemy willingness is scripted.
- Campaign: a braid of scenes with a Shadow behind (was "the Road with a Shadow"). Verbs derive
  from where you are and who is there, except initiatives. The Shadow makes you haul ass; the
  world makes you want to slow down.
- Human ship is Voyager-like: no piloted small craft; the rest of the crew is abstracted.

Late additions the same night, from the owner's bedtime read: audience is a dial (capability
visible, options hidden); DRADIS hides certainty, never objects; DRADIS is a map of local space
present in every clock state, the ship diagram's outward twin, with base-for-all plus per-station
overlays; the save is two surfaces (ship for the campaign, local space for the scene); "not a map
game" became "not a territory game"; returning to a place is a new scene with the same setting, and
places remember you through story flags, never through the tactical surface surviving.

Pinned by the owner: combat design (see `design.md` §5 for what it must satisfy).
Sleeping on: the five universe questions in `design.md` §6.

## STATUS UPDATE (2026-09-07)

The story pile is complete and answered (`story.md`, `critique.md`). Vocabulary changed: **scene**
(a region of space, what DRADIS shows) and **braid** (the unidirectional node map home). "Leg"
and "road" are retired. Ruled today: no button for signaling home (futile and fatal; once it knows
where something is, it can simply be there); the Shadow's arrival is a hazard raised by loudness
and fired by authored triggers, never a timer; the mutiny is a seat-swap vote; the viewscreen is
stills plus subtitles plus two or three replies; the look is instrumentation; act one is a tutorial
string; the crew never leaves the ship; the Shadow appears on DRADIS inside the scene; the beacon
payload varies; the demonstration death is suffered; hailing it always gets an authored answer and
never a conversation; hosting is a local authoritative Node process; the clock is a dev control
for solo playtesting. IMPORTANT questions 9 and 10 are closed.

## Start of next session

- [ ] **Docs pass**: the rename left "story scene" meaning "beat" in older text; tidy. Then decide
      whether `story.md` graduates from post-it status to a canon story doc, or the rulings simply
      live in `design.md` §6 and `story.md` stays the record of how they were reached.
- [ ] **Two Claude proposals await a ruling**: ship destruction restarts the *scene* (design.md
      §6, demonstration death); the every-verb-on-every-object rule as formally ruled.
- [ ] Then: **unpin combat**. The story now tells combat what it needs (the hazard, loudness as a
      leak, the Shadow on the scope, torpedoes as a scan by other means).

## Next conversations, in the order they unblock each other

1. [ ] **The five universe questions** (`design.md` §6). Owner-led. Their answers name the Shadow,
       define home, and decide what the crew can never take back.
2. [ ] **Scene content.** What a world scene is, what a station scene is, whether away missions exist
       (open question 6), which clock state diplomacy lives in (open question 7), how scenes are
       paced against the Shadow.
3. [ ] **Design the combat loop for real** *(pinned)*: the enemy's leaks, what each station sees on
       DRADIS, the damage model on the ship diagram, weapons and power, the cost of a mid-battle
       hail. This is the game; spend the time here.
4. [ ] **The diagram's layer model**: which layers exist, which station sees which.
5. [ ] **Campaign persistence** (open question 5): one crew per campaign, drop-in at a seat, or both.
6. [ ] **First spike candidates** (when code starts): (a) four browser windows on one live tick loop
       with per-station slices, including the four-visible-windows load budget (critique 2.3, as
       corrected: the madman tiles, not tabs), (b) an SVG
       ship diagram with layers, (c) a DRADIS scope, (d) **Discord Activities**: run the client as
       an embedded app in a voice channel so the channel is the table. Owner: "awesome." Verify
       the Embedded App SDK constraints and distribution rules before betting on it. Pick the one
       that most changes the design when seen.

## Standing rules for these docs

- Mark superseded text, keep the reasoning, never delete.
- When a feature is dismissed as "not possible in the browser," name the assumption and spike it.
- Test every new idea against the scope anchor: *BSG real-time combat × Artemis real-time combat.*
- After a long session, do a whole-docs pass before committing: the last ten minutes must not
  contradict the first two hours.
