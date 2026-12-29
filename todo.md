# Battleship Galaxica — Todo

> Design-only project for now. This file tracks the *conversation*, not code. `design.md` is the
> game canon; `story.md` is the story canon; `critique.md` is a closed review.

## STATUS (2026-09-07)

Two days of design, docs only, twenty-odd commits. The game and the story are both ruled to the
point where combat can be designed. Vocabulary: **scene** (a region of space, what DRADIS shows),
**braid** (the unidirectional node map home), **beat** (a story moment in a scene). "Leg" and
"road" are retired; do not reintroduce them.

### Ruled: the game

- Browser-native stack; the agent must be able to build, test and deploy all of it.
- Humans only at stations; the owner never writes bots; private invite-only tables; no PvP; no
  lobbies. A game-control API exposes exactly a station's slice and verbs.
- Combat is live, never pre-resolved. The sim is a pure module that ticks live and is reproducible
  from seed plus recorded inputs. The clock is also a dev control (pause, step, slow) for solo
  playtesting; four-handed tiled play is supported at any speed; clicks per station per minute
  comes free from the input log.
- Voice is assumed on Discord and never integrated. The voice test: remove it and the concepts
  where communication matters must break. Every station's slice holds something another station
  needs and cannot get elsewhere.
- Every action costs a specific teammate something (pillar 7). "Press all the buttons" must fail.
- One clock with three states (running, paused with a fuse, paused) and one decision primitive
  (owner, audience, options, fuse). Audience is a dial; capability is visible, options are hidden.
- Initiatives are player-initiated actions with their own rules, never hidden roles. The mutiny is
  a seat-swap vote with nothing attached.
- Four stations: Command (captain + helm), Tactical, Operations (sensors + comms), Engineering.
  Optional splits: Comms, Damage Control, Quartermaster (proposed). Docked ownership is exclusive;
  only the owner sees their checklist; no readiness gate on undocking.
- Three surfaces: the ship diagram (inward, campaign-persistent), DRADIS (outward, a 2D map of
  the scene, present in every clock state, scene-persistent), the viewscreen (truly shared;
  stills, subtitles, two or three replies; no animation, no voice). Base layer for all plus
  per-station overlays. Two things are never asymmetric: what ship we are in and where we are.
  DRADIS hides certainty, never objects. The sim is planar. Gravity events are in bounds.
- The look is instrumentation. The viewscreen is the break from it.
- Every verb works on every object: hail, scan, or shoot anything on DRADIS; unauthored things
  give a standard answer, authored things give a written one.
- Talking is a real exit from combat; enemy willingness is scripted. Enemy scale is a faction
  trait.
- The campaign is a braid of scenes with a Shadow behind. Verbs derive from where you are and who
  is there, except initiatives. No returns; places remember you through story flags.
- The crew never leaves the ship. The human ship is Voyager-like with no piloted small craft.
- Ship destruction restarts the scene (fine for now; functionally an autosave; may be
  relitigated). The too-late ending has no rewind.
- Hosting: an authoritative Node process, run locally for a long time. Not a management game, not
  social deduction, not a territory game, not PvP.

### Ruled: the story (`story.md`, Canon section)

The predatory planet; it comes to what it notices and can simply be there; no button for calling
home; the hazard, not a timer; act one as a tutorial string that milks Starfleet optimism; the
beacon's payload varies; hailing it always gets a written answer, never a conversation; sit still
and die, proven once; the five structural answers, the last of which is "who they led it to."

### Pinned

Combat design, by the owner. `design.md` §5 lists what it must satisfy and what the story now
tells it.

**Ideas waiting for a ruling:** what the prototypes of 2026-12-28 suggested about flat space, typed
movement, and aimed torpedoes (end of `design.md` §5).

## Open questions (`design.md` §10 and §6)

- [ ] Q5 **Campaign persistence**: one crew per campaign, drop-in at a seat, or both; how many
      scenes a session is.
- [ ] Q7 **Which clock state is diplomacy**: paused with a fuse, paused, or running.
- [ ] Braid detail: are authored scenes bridge nodes every path crosses, or placed on some paths?
- [ ] **The main screen** (`design.md` §4, the viewscreen; idea of 2026-12-28): station screens with
      their own views, a main screen the captain controls, and a "send to main screen" button.
      Who may send, whether the captain approves it, and which views each station gets.
- [ ] A third ending, and every name.

## Next conversations, in the order they unblock each other

1. [ ] **Unpin combat.** The enemy's leaks and the crew's leaks (loudness); what each station sees
       on DRADIS; the damage model on the ship diagram; weapons, power and heat; the cost of a
       mid-battle hail; what a torpedo does to the thing. This is the game; spend the time here.
2. [ ] **The diagram's layer model**: which layers exist, which station sees which.
3. [ ] **Scene content**: what a world scene, a station scene, and an encounter scene each offer;
       the random pool versus the authored bridges; pacing against the Shadow.
4. [ ] **Persistence and sessions** (Q5).
5. [ ] **First spike candidates** (when code starts): (a) four browser windows on one live tick loop
       with per-station slices, plus the four-visible-windows load budget, (b) an SVG ship diagram
       with layers, (c) a DRADIS scope with a gravity event, (d) **Discord Activities**: the client
       as an embedded app in a voice channel so the channel is the table; verify the Embedded App
       SDK constraints and distribution rules before betting on it. Pick the one that most changes
       the design when seen.

## Standing rules for these docs

- Mark superseded text, keep the reasoning, never delete.
- When a feature is dismissed as "not possible in the browser," name the assumption and spike it.
- Test every new idea against the scope anchor: *BSG real-time combat × Artemis real-time combat.*
- After a long session, do a whole-docs pass before committing: the last ten minutes must not
  contradict the first two hours.
- Use the vocabulary: scene, braid, beat.
