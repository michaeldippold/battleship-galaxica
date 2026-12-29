# Battleship Galaxica — Design

> **Status: design canon, last full pass 2026-09-07. Docs only, no code.** Two days of design.
> Lines marked **ruled** are the owner's decisions; everything else is an argument to be had.
> `todo.md` carries the consolidated ruled list and the open questions; `story.md` carries the
> story canon and how it was reached; `critique.md` is a dated review with the owner's responses.
> When a later session supersedes something, mark it and keep the reasoning; do not delete it.
> Vocabulary: a **scene** is a region of space (what DRADIS shows); the **braid** is the
> unidirectional node map home; a **beat** is a story moment inside a scene. "Leg" and "road" are
> retired terms.

---

## 1. What this game is

**One human ship, crewed by real people at real stations, against an alien galaxy, in real time.**

Four stations on the bridge. Four friends open a browser each, join a private table by invite
code, and take one; fewer friends combine seats, more split them. The core is live combat where no
station can see the whole picture and the crew has to talk. Around the combat is a campaign: a long
way home, with hails, ultimatums, docking, and choices that cost lives and stay costed. Something
is following them. It comes to what it notices, and once it knows where a thing is, it can simply
be there (`story.md`).

**The scope anchor (ruled by the owner).** The original idea is *Battlestar Galactica crossed with
Artemis, or at least the combat is.* Both halves are real-time combat. Anything that makes the
battle less live, less watched, or less dependent on humans reacting in the moment is drift, and
the docs should say so when it happens.

### What we take from each inspiration

| Source | What we take | What we leave |
|---|---|---|
| **Artemis: Spaceship Bridge Simulator** | One ship, one station per screen, the captain has to synthesize by talking, fights of 20–40 minutes, an authoritative sim and thin clients | The screenless captain; the drop-in convention-play identity |
| **Captain Sonar** | The enemy is hidden and must be *inferred*; your own actions leak information; every action costs a different teammate something; roles combine at low player counts | Player-versus-player. There is no PvP, ever |
| **Battlestar Galactica** | Real-time combat as the spine; DRADIS; the fleet under pursuit; decisions that kill people and stay decided; mutiny as a thing crews do | The last-humans-alive premise (optional, not required) |
| **Star Trek: Voyager** | Stranded far from home; a long road with worlds along it; a Starfleet-parody frame that leaves room for diplomacy | Reset-button episodes |
| **Deep Space Nine** | Moral grey; consequences that accumulate; the darker tone | (the owner has not seen it; this is osmosis, and that is fine) |

---

## 2. Pillars

1. **Humans at stations, and only humans.** The intended experience is four browsers, four people.
   Two people with two windows each, or one maniac with four, are supported configurations of the
   same thing. **The owner never writes bots.** A bot cannot see a screen the way a human can, and
   seeing a screen is the game.
2. **Asymmetric information is load-bearing.** No station can complete the combat loop alone. The
   server sends each station only its slice, so the asymmetry is enforced in code, not by convention.
   **Voice is assumed and never integrated (ruled).** The crew is on Discord; the game does not
   carry voice and does not try to. *The voice test:* remove the ability of the players to speak
   to one another and the concepts where communication matters must break. If such a concept
   survives without voice, it was not designed to the intent. **Caveat (owner):** not every
   situation has to break; a vendor run does not. But in as many situations as possible,
   *communication forced by asymmetry* is the goal. **The locked rule that follows:** every
   station's slice has to contain something another station needs and cannot get any other way.
   Each station is therefore designed as two lists: what it knows that nobody else does, and who
   needs it (§11). A consequence of voice being out of band: the enemy can never literally hear
   the captain. Captain Sonar's leak has to be rebuilt from in-game actions (§5).
3. **Combat is live.** A tick loop that consumes station inputs as they arrive. Nothing is
   pre-resolved. The game only ever knows half, what the player does, and it learns that half at the
   moment it happens.
4. **The ship is the persistent object, not the game.** A ship diagram that every system writes to
   and every station sees part of. It is the war table. It is *not* the only surface; see §4.
   DRADIS is its outward twin, persistent for a scene rather than a campaign, and obeys the same
   base-plus-overlays rule.
5. **Stakes are lives, and they stay spent.** A choice that kills people leaves a mark on the ship.
   Grief is authored, never rolled (borrowed from Dispatch, see §6).
6. **Chase "more expensive than it should look."** The browser's ceiling is far higher than
   assumed; the sibling projects proved it twice. When a feature is dismissed as impossible in the
   browser, name the assumption and spike it.
7. **Every action costs a specific teammate something (ruled, owner 2026-09-05).** Captain Sonar's
   rule, promoted to law. Scarcity and opportunity cost are the game's economy: a button that is
   free to press is a button that should not exist. "Press all the buttons and see what happens"
   must lead to failure. The cost lands on a *named* station, not on a global pool, so that the
   person who pays can be asked before it is spent, which is the voice test applied to every
   control. Shared surfaces are exempt from asymmetry but not from cost: the viewscreen everyone
   can see is truly shared, and what gets put on it is still somebody's decision with somebody's
   price (§4).

---

## 3. The four situations, and the model that holds them

The owner named four things the game must do. They reduce to one clock and one decision primitive.

### The four situations

1. **Frantic.** Players shouting information other players need, pressing buttons on their own
   panel. *Combat.*
2. **Fast talk.** A group decision, visible on everyone's screen or only on the captain's (chosen
   per scene, see *Audience is a dial* below), selectable by one person (usually the captain), with
   a countdown. *An enemy captain demands an answer or the battle starts.*
3. **Calm talk.** Docked at a station: missions to maybe take, upgrades to maybe buy, cargo to maybe
   carry. Done from each station, shown on the shared viewscreen. No countdown. **The reference is
   the WoW vendor run before a dungeon (owner):** everyone sits still for a minute because nothing
   punishes downtime, sells trash, buys water, and talks on Discord. It is a breather with a few
   choices in it, not a management layer.
4. **Initiative.** One player presses a button on their own and something starts. *A mutiny.*
   Possibly discussed in secret over voice; the game does not need to know. **Ruled:** initiatives
   are player-initiated actions, each with its own written rules and its own asymmetry. They are
   never hidden roles.

### The clock has three states

| State | The world | Example | Inputs accepted |
|---|---|---|---|
| **Running** | Moves whether you act or not | Combat, transit, a boarding action | Station actions |
| **Paused with a fuse** | Holds still; a countdown burns; expiry is a scripted consequence | Ultimatum, a hail that demands an answer, a reactor about to go | Decisions, and whatever initiatives the scene allows |
| **Paused** | Waits indefinitely | Docked, a story beat, the after-action review | Decisions, initiatives |

Mode changes are events. A fuse expiring is one of them, and "the battle starts" is a transition
from paused-with-fuse to running.

### The decision primitive

Every choice in the game is a **decision** with:

- an **owner** — the one station that can select it,
- an **audience** — who sees it (everyone, some stations, or only the owner),
- **options**,
- a **fuse** — none, or a countdown with an authored consequence on expiry.

| Situation | Owner | Audience | Fuse |
|---|---|---|---|
| Ultimatum | Command | Everyone, or Command alone; chosen per scene | Yes |
| Buy a hull or power upgrade while docked | Engineering (ruled, §11) | Engineering alone by default | No |
| Take a mission | Command (ruled, §11) | Everyone, or Command alone; chosen per scene | No |
| Fire a torpedo | Tactical | Tactical | None; no deliberation |
| Start a mutiny | Whoever pressed it | Nobody, until it resolves | Scene-dependent |

This is Dispatch's script node (text, choices, timer, resolve) plus two fields: owner and audience.
See §6.

**Audience is a dial, and narrowing it is free asymmetry (owner, 2026-09-05).** "Everyone" is not
the default; it is one setting. An ultimatum that appears only on the captain's screen is a
perfect moment: everyone talking over one another while the captain tells them to shut up so he
can read it. An upgrade menu only the engineer can see is more asymmetry to communicate, and it
enriches the captain, who now has to ask what a quiet station is sitting on. **The pattern:
capability is visible, options are hidden.** Command can see a list of what each station *can* do
right now (Engineering can buy upgrades) but not the specific options (hull, shields, or the
weapons trade-off), so the engineer has to explain which ones he wants and why, and it gets
debated in voice. This is what makes the voice rule work: the game withholds the *detail* from
the person who decides, and hands it to the person who has to be asked.

**Spread the owners.** Every "all see, one decides" situation belongs to exactly one station. Prefer
the station whose domain it is over the captain, so that the captain is not the only person who
ever chooses anything. The captain owns the choices that are about the ship's *course* — who we
are, where we go, whom we fight. Engineering owns what we are made of. Operations owns how we say
what Command decided to say. Ownership is exclusive: no other station can do it (§11).

### Initiatives need no interrupt rules

The sim is a live loop that accepts inputs at any tick. An initiative is a decision whose owner is
the initiator and whose audience is nobody until it resolves. The only rule each clock state needs
is **which inputs it accepts**: mutiny is legal while docked; firing torpedoes is not. Once an
initiative resolves it is open information. **The game never assigns hidden roles** (see §9).

**The mutiny is a seat mechanic, not a story (owner, 2026-09-07).** One player proposes; if
enough of the crew agrees, the proposer swaps seats with Command and is the captain. That is the
whole rule. It is the one initiative that is about the seats themselves, and it is also how a
seat changes hands mid-campaign without a lobby: the game has a rule for who is in the chair.
Nothing hangs off it: no decision is attached to the mutiny, and signaling home is not a
decision at all (§6, there is no button). The mutiny matters the way a new captain matters,
someone else is in the chair now.

---

## 4. The three surfaces: two diagrams and a viewscreen

Every station is a full-screen console: one browser window, one job. Three kinds of surface appear
on those consoles, in different proportions per station. Two of them are diagrams that obey the
same rule, and the rule is the game's information model in one sentence:

> **A base layer everyone sees; overlays that are shown, partly shown, or hidden per station; and
> interaction that belongs to whichever station owns the verb.** *(ruled, owner 2026-09-05)*

The ship diagram looks **inward**: what we are. DRADIS looks **outward**: where we are and what
is around us. **Two things are never asymmetric: what ship we are in, and where we are.** Every
station gets the hull outline and every station gets the local sky, planets, stars, the station we
are docked at. That is the crew's common ground, and everything interesting is layered on top of
it for some of them and not others.

### The ship diagram (inward, always present)

An SVG deck plan of the human ship. Layers: hull outline, compartments, systems as nodes, crew and
repair teams as tokens, damage, fire, atmosphere, power flow, and whatever a scene adds. **Every
station sees the outline; each station sees only a few layers.** That is the asymmetry made visible.

It is the war table and the save file made legible: battle damage marks it, casualties mark it,
refugees you took aboard live in a compartment on it, the reactor you overclocked to escape is a
scorched region on it, and a moral choice in a story beat can permanently change what a
compartment is.

Multiple hull outlines are cheap once the layer model exists. Enemy outlines appear on Operations
as they are scanned, filled in compartment by compartment.

**Guard:** the diagram is the persistent object, not the whole game. It must not eat the other two
surfaces.

### The viewscreen (shared, always or by circumstance)

**How the game talks to you (ruled, owner 2026-09-07).** No animation, no voice lines. Evocative
still images, a smidge more detailed than Project Zomboid's television broadcasts (a small
picture and lines of text; the text carries it), and **subtitles**: written text displayed in real
time, or in a scroll box that can be reread. `Planet Whatever: [You are welcome here and cleared
to dock. Whatever out.]` or `[../....//./././.aasdd...]` or `[Lower shields and prepare to be
boarded.]` To the extent the crew ever "talks" to anything, it picks from two or three replies:
`<tell them about the thing>`, `<tell them they must stop broadcasting>`, `<warn them not to
contact you>`. That is the Choose Your Own Adventure. Put it on everyone's screen with time to
debate and a story beat becomes an event like a combat; put it on a fuse and watch them
scramble. A fuzzy, permanently unintelligible audio cue may exist someday and can be tabled
forever. This is Dispatch's caller thread on a bigger screen, and it is the cheapest thing the
browser does.

Faces, hails, ultimatums, the docking menu, the after-action review. **Truly shared (ruled):**
whatever is on it is the same on every station's screen; whether it is present all the time or
only in certain circumstances is open. The decision's owner holds the only live controls. It is
the one place the asymmetry deliberately relaxes so the crew has a common object to argue over.
But not every decision goes on it: audience is a dial (§3), and a scene can keep the options on
one station's console and put only the alien's face on the viewscreen. Putting something on it
is still an action with an owner and a cost (pillar 7).

**Every station has a screen; one of them is the main screen (owner, 2026-12-28; an idea to keep,
not ruled).** The model is the 3D view in the prototype at `C:/Users/micha/Dev/void-hunt`: a
read-only picture drawn from the same simulation, with buttons that switch what it shows (Auto,
Our ship, Torpedo, Contact). What the owner wants to carry over:

- Each station has its own screen with its own view buttons, and the choices perhaps differ by
  station.
- A station can instead leave its screen on the main screen, which the captain's seat controls for
  everyone.
- Perhaps each station has a "send to main screen" button on its panel.

It takes no orders and only shows what is already happening. The owner singled out the camera that
rides behind a torpedo on Auto. *To settle later:* this gives stations private views, where the
ruling above says the viewscreen is the same on every station's screen. The likely fit is that the
ruling now describes the main screen only. It also reopens "stills, no animation" for scenes in
space; hails and story beats can stay as ruled. The name is open too (Star Trek says "main
viewer").

### DRADIS (outward, always present)

*(Re-ruled 2026-09-05. This was first written as "the battlemap," a combat-only surface. The owner
corrected it: DRADIS is an interactive, flattened-to-2D map of the space around the ship, present
in every clock state, available to every station, with some, more, or all of its overlays hidden
per player. The earlier "not a map game" drift vector is rewritten in §9 to match.)*

**The simulation is planar, not just the display (ruled, owner 2026-09-06).** Positions,
velocities, weapons and sensors live in two dimensions. The reason is usability under pressure,
not browser limits: in 2D a click is a point, a bearing is one number, and nothing is ever behind
anything; in 3D every one of those becomes a camera problem while somebody is shouting. The
physics cost is nearly identical either way, so the savings are entirely in interface, which is
where they are needed.

**Gravity events are in bounds.** A black hole appearing mid-scene is a point mass added to the sim;
every ship, torpedo, decoy and wreck curves toward it from that tick, and DRADIS draws the curves
because that is where things go. The field itself can be rendered (a scope grid that sags toward
the mass, returns smearing near it, a lensing ripple on arrival) for the cost of a small shader.
It lands on every station differently, which is pillar 7 for free: Command fights the helm and
chooses burn or slingshot, Engineering pays the power and reads tidal stress on the diagram,
Tactical finds every solution bends, Operations gets distorted returns near the well, a place to
hide or a place nothing can hide from. And it is a scene verb: a collapsing star offers a dive nobody
else can follow you into.

**The look is instrumentation (ruled, owner 2026-09-07).** Consoles, scopes, deck plans: the one
visual language where the browser is the best tool on Earth, and where the cheap thing is the
beautiful thing. The viewscreen exists to give the crew a break from staring at instruments when
story is happening.

A 2D map of local space. **Base layer, seen by all:** where we are, the fixed sky of this scene,
planets, stars, the station we are docked at, the nebula we are hiding in. **Overlays, per
station:** contacts, bearings, IFF, classification confidence, missile tracks, weapons solutions,
sensor arcs, jamming, decoys, anomalies, other ships. **Interaction, per verb:** designate a
contact, assign a salvo, plot a course, drop a decoy, watch the tracks curve out. View and
interaction are both available to every station in principle; what each station actually gets is
the slice. Tactical sees weapons solutions, Operations sees classification confidence, Command
sees the helm and a summary, and nobody sees all of it.

Because DRADIS is present in every clock state, the clock's transitions happen *on* it. The alien
ship that is issuing the ultimatum is a contact on the scope during the fuse; the station you are
docked at is on the scope during the vendor run; when the fuse runs out and the clock starts, the
same scope becomes the fight. Nothing switches surfaces.

DRADIS persists for the length of a scene. The wreck you made, the mine you laid, the decoy still
drifting, are there until the scene ends. The ship diagram persists for the length of the campaign.
**The save is therefore two surfaces, not one:** the ship, and the local space of the current scene.

**Returning to a place is a new scene with the same setting (ruled, owner 2026-09-05).** The wipe at
the end of a scene is absolute. Two things make a return still feel like one: the base layer is
authored content, so the same planet looks the same because the scene says so, not because anything
persisted; and what the place remembers about you is *story state*, not DRADIS state. If the wreck
you left matters, the campaign carries a flag and the return scene's script puts the wreck back as
content, or has the locals mention it, or charges you for it. Places remember you the way
Dispatch's Director remembers, through flags a script reads, never through the tactical surface
surviving. The owner's example, extreme and correct: **that system remembers that you blew up
one of their planets.** This is a story vector, not just a save rule; the campaign's consequences
can live in the places you pass through and wait for you to come back.

**Superseded 2026-09-07: there are no returns at all.** The braid is unidirectional (§6,
Vocabulary). The paragraph above described what a return *would* be; the ruling now is that
places remember you only through flags that later, different scenes read. The blown-up planet
example still works: the *next* system you reach has heard.

**The Shadow appears on DRADIS, inside the scene (ruled, owner 2026-09-07).** Claude proposed
that it never fully enters a scene's region and only its gravity does. The owner disagreed: the
DRADIS display and the region are the same thing, a sudden planet appearance can be made legible,
and if something were outside DRADIS the crew could not scan, hail, or shoot it. So it arrives on
the scope as a planet-sized object, much bigger than the ship, close enough to cause problems and
far enough to survive, and its gravity is the first thing anyone notices.

**DRADIS hides certainty, never objects (owner, 2026-09-05).** This is about what the *crew*
can collectively know; which station sees which overlay is the asymmetry and is a separate dial.
The game always knows what a contact is; the scope withholds the *meaning*, and the meaning is
the content. An unidentified
blip is on the scope, and naming it is Operations' job and the captain's question. A jammed
return is on the scope, smeared, and someone has to say "I can't tell if that's one ship or
three." A decoy is on the scope until someone proves it is not a ship. The only thing genuinely
absent is what is outside sensor range. Fog of war here is never a thing removed from the screen;
it is certainty removed, which is a thing to talk about. Stripping blips or jamming effects out
"for clarity" would remove layers of communication for no reason. See §5.

---

## 5. Combat

**The loop: detect → classify → localize → engage → survive the reply.** Every step is owned by
a station, no station owns them all, and no station can complete the loop alone.

**The enemy leaks.** Captain Sonar works because a human captain leaks information out loud.
Against a bot the leaks have to be designed in: firing reveals a bearing; maneuvering reveals drift
on passive sensors; jumping in leaves a signature; hailing reveals intent; taking damage changes the
return. The enemy is hidden but honest — everything it does tells you something, and the crew's job
is to assemble the picture faster than it assembles theirs.

**Combat is the bet-cashing surface.** Everything bought, chosen, or sacrificed elsewhere pays off
or fails here. This is the guard against the docked mode becoming the game (§9).

**Exits from combat (ruled in principle, owner 2026-09-05).** Destroying the enemy is one exit
among several: talk, run (the jump), surrender, and the enemy uses the same exits. A plea for a
cease-fire mid-battle is an initiative owned by Operations that, if the enemy accepts, moves the
clock from running to paused-with-a-fuse, the ultimatum in reverse. Because every opponent is
game-controlled, its willingness is scripted: per faction, per damage state, per story flag. The
crew learns which aliens talk and which do not, and that knowledge is campaign progress.

If pleading sometimes works, crews will try it every fight. Pillar 7 answers this: opening a
channel costs a specific teammate something. It might hold fire (Tactical loses a window), light
up the ship (Operations gives up a leak), or need power (Engineering pays). Which cost is a
combat-design question, not settled here; that there is one is law.

**Pinned (owner, 2026-09-05).** Combat design is deliberately set aside for now. What it must
satisfy when picked up: asymmetries for every station, all happening in real time; the captain is
the designated decision maker, sometimes enforced by the interface and sometimes a "guys listen to
me please, I'm the captain" thing; many parts of the game may *feel* turn-based, but combat must be
lively. Not yet designed: the enemy roster, damage model, weapons, power and heat, small craft as
abstracted tokens.

**What the story now tells combat (2026-09-07), for when it is unpinned:** loudness is a player
leak (jump wakes, broadcasts, active sensors) and it is what the Shadow follows (§6); the Shadow
arrives on the scope inside the scene as a planet-sized object and can be scanned, hailed, and
shot, with authored answers that evolve (§4, §6); a torpedo fired at it is a scan by other means;
ordinary aliens vary in scale by faction, swarms of leaky little ships or one silent battleship
(§6); ship destruction restarts the scene (§6), so a lost fight costs a scene, not a campaign.

### What the prototypes suggested (2026-12-28; ideas, not ruled)

Three throwaway browser demos, one player each, no code carried into this repository:
`C:/Users/micha/Dev/void-demo` (order a ship about by clicking in 3D), `void-helm` (move it only by
typing), and `void-hunt` (a flat map, a moving enemy, typed torpedoes, a 3D viewscreen). Nothing
here changes a ruling above. None of it has been tried with more than one person.

- **Flat space held up in play.** The hunt was first built with height, and aiming at a moving ship
  through a tilt as well as a bearing was too much; the owner also found the tilt hard to read on a
  flat map. Without height a shot is two numbers. This agrees with the planar ruling (§4). The 3D
  viewscreen lost nothing by it. Height stays in the demo as a harder setting.
- **No ordering ships about by clicking in space.** The owner's view after trying it: a bad idea for
  any version of the game, because friction is the point. Typing an order well, in near real time,
  is a skill.
- **Typed movement, with both modes kept.** *Go to a place* (coordinates) gets the ship there but
  does not settle which way it faces. *Steer* (a compass heading and a speed) sets the facing,
  including turning on the spot. The owner used both and liked having both. It is also good if the
  navigator cannot see the enemy until another station does something.
- **Torpedoes are aimed, not clicked.** Type a bearing and a wake distance. The torpedo runs blind
  along the bearing, then wakes and chases the first thing it sees. Aim where the target is going to
  be. Wake it too early and the target has time to drop a decoy. The tubes only face forward, so
  steering matters. A preview on the map shows the typed shot, with a dot every two seconds to
  compare against the target's own dots.

  Measured in the flat demo by a script, 60 shots each: aimed straight at the target, 29 hit; half
  the lead needed, 52; about the right lead, 60; the right lead but woken early, 37 (the rest lost to
  decoys). Aiming while the target was still turning, 46. A script reads the map better than a
  person, so these compare the ways of aiming; they do not say how hard it is.

*Not yet known:* whether two numbers feels tense or only busy; how it plays when the enemy shoots
back; how the jobs split between stations.

---

## 6. The campaign

A braid of scenes with worlds along it, structured like a Choose Your Own Adventure between
battles. Arriving at a world is an orbit-and-do-things scene, typically in a paused clock state
(which state is open question 7). The crew never leaves the ship (open question 6, answered).
*(An earlier note here flagged "never leaving the ship" as a possible board-game leftover; the
owner gave it a story reason instead and ruled it.)*

**The story is ruled and lives in `story.md`.** In one paragraph: an exploration ship of a
Starfleet-shaped service finds an ancient beacon in a region charted empty; the beacon is real;
something that looks like a planet arrives; the region is empty because of it; it comes to what
it notices and, once it knows where a thing is, can simply be there; so the crew cannot call home
and goes home the long way, by jumps, as quietly as it can, with the thing behind it, slow and
illegible, and every stop a risk and a reward. The rest of this section is the rules that story
imposes on the game.

### Borrowed from Dispatch's scripting and Director

Dispatch has a small narrative engine that transfers almost whole:

- **A script is one character and a conversation tree.** Nodes carry text, choices, auto-continue,
  hidden timers, side effects, and a resolve. Any destination can be a rule list that routes on live
  sim state.
- **The Director polls triggers.** Scripts declare when they fire; the Director registers them and
  emits sim events scripts can hook.
- **Spine versus filler.** Spine characters are protected from the sim and only the script decides
  their fate, so a death feels *caused by the player*. Filler is exposed to a single weighted roll.
  If you want a death to wreck someone, you write it; you do not roll it.
- **The sign-off is the score.** Every resolution ends with a character telling the crew how they
  did. There is no scoreboard.
- **Screenplay first.** Write beats in prose, mark hooks in plain language, translate afterward.

### What this game adds to it

- **Owner and audience on a choice** (§3). A hail can be heard by Operations, its options seen by
  everyone, and answered by Command.
- **Combat outcomes as triggers.** "The enemy cruiser survived" is a trigger the way "district
  fell" is in Dispatch.
- **Scripts can write to the ship diagram.** A story consequence becomes a mark on the hull.
- **The Shadow's arrival is a hazard, not a timer (owner, 2026-09-07).** There is no countdown
  and no visible lead. Arrival is a low, illegible chance that rises with *loudness* (broadcasts,
  jump wakes, anything near you being loud), plus authored triggers: take the wrong path on a
  planet and it arrives, because someone did something they should not have. A crew that starts a
  stopwatch should see no pattern. Random arrivals are filler; authored ones are the spine. The
  crew never sees the roll; it always sees what it did that was loud.
- ~~**Signaling home is a warned decision, never a lockout.**~~ **Superseded the same day.
  There is no button (ruled, owner 2026-09-07).** In this universe a jump beats any signal, so a
  burst toward Earth warns nobody; it is a directional transmission the thing can triangulate,
  and **once it knows where something is, it can simply be there.** A crew that pressed it would
  lose the game at that moment and not find out until many jumps later, which makes the rest of
  the campaign pointless: a story cul-de-sac. So the story outlaws it and the game has no control
  for it. You drive home one jump at a time, as quietly as you can. Being loud in general remains
  a calculated risk, because that only tells it where *you* are; pointing at Earth is the one
  thing that is forbidden outright. The game still spells out why, in no uncertain terms, so the
  absence of the button is a scene and not a mystery.
- **Hailing the Shadow is always allowed, and the answer evolves (owner, 2026-09-07).** Nothing,
  then maybe gibberish, maybe coordinates, maybe human screams. Same for scanning and shooting it:
  the response changes over the campaign. Comms always has a reason to try again. Every answer is
  written, never improvised.
- **Act one is a tutorial string, and the longer it milks Starfleet optimism the harder the bomb
  hits (ruled, owner 2026-09-07).** At minimum: one scene for simple contact, one for pick up and
  deliver, one for a small winnable combat, one for stepping through a CYOA text tree. Every
  mechanic is taught before the beacon. It is almost a genre switch; on the way home it is Star
  Trek people, terrified, contemplating their doom.
- **Warnings are options inside hails, never a system (owner agrees, 2026-09-07, "slightly
  confused").** Plainly: there is no "warn a planet" mechanic. Any hail can offer `<warn them not
  to broadcast>` among its two or three replies, and what the locals do with it is the written
  content of that scene: they believe you, they do not, they already knew, they worship it, they
  ask you to lead it toward a rival. The variety lives in the writing, not in a mechanic.
- **The beacon's payload varies (ruled, owner 2026-09-07).** The outcome is the same, you race
  home; the payload changes how the crew feels about it. A cruel universe and an ancient savior
  are different motivations. Which payload a campaign gets is a content or seed question.
- **The hail's answer is content, and there are several (owner, 2026-09-07).** Different versions
  get written. The rule that matters: you never have an intelligent two-way conversation with it.
  That would be too familiar for cosmic horror.
- **The demonstration death is suffered, not witnessed (ruled, owner 2026-09-07).** Sit still and
  you lose. This is a prerequisite for teaching that the game is actively played and buttons must
  be pressed; the owner's last two browser games went too long without lose conditions and played
  themselves. That is the Chell-in-the-fire example, literally.
- **Ship destruction restarts the scene (ruled "fine for now," owner 2026-09-07; may be
  relitigated).** The restart is from the ship state at scene entry, since the scene is the
  natural save granularity. The owner's own caveat: this makes a campaign unlosable except by the
  too-late ending, and is functionally an autosave. Accepted because nobody wants to restart a
  campaign every time during testing, and because "stakes stay spent" is about choices, not about
  dying. The too-late ending has no rewind; it is the end. Revisit once the game is playable and
  the cost of a real loss can be felt.
- **Every verb works on every object (ruled, owner 2026-09-07: "ship it").** Originally a
  candidate from `story.md` batches 1 and 3. Anything on DRADIS can be hailed, scanned, or shot. Unauthored objects give a standard
  answer (static, rock, gravel); authored objects give a written one. One format, the difference is
  whether someone wrote it, which is Dispatch's spine-and-filler shape applied to the sky.

### Vocabulary (ruled, owner 2026-09-07): a braid of scenes

The owner hated the earlier terms ("leg," "road"), so they are retired and renamed throughout.

- **A scene is a region of space.** It is what DRADIS shows: ships, stations, planets, comets
  maybe, alien ships. A planet does not need to be huge on screen to read as a planet; it needs to
  be much bigger than whatever represents us. The scene and the DRADIS display are the same thing.
  **Only things on DRADIS can be scanned, hailed, or shot**; if something is not on DRADIS, the
  crew has no way to know it exists.
- **The braid is the campaign's node map.** Unidirectional, here to home, with forks and choices
  on the way. Some scenes are authored (collapsed into single bridge nodes the braid must pass
  through, or placed; open which), some are drawn at random from a pool. **You cannot go
  backwards**, because that would force the game to hold scene state and invent reasons to
  return. Every scene change is a jump, so the braid is not a literal depiction of where the ship
  is; it is a node map.
- This answers open questions 9 and 10 (§10). The wipe-at-scene-end rule stands and is now
  free: nothing is ever revisited. "Places remember you" survives as story flags that later
  scenes read.
- **A beat** is a story moment inside a scene (Dispatch's word). The docs pass of 2026-09-07
  replaced "story scene" with "beat" everywhere it meant one.
- **Open inside this ruling:** whether authored scenes are bridge nodes every path passes through,
  or placed on some paths only; and how many scenes a session is.

*(Earlier version, kept for the reasoning; "leg" renamed to "scene" mechanically:)*

### What a campaign is, mechanically (ruled, owner 2026-09-05)

A campaign is a sequence of **scenes**. A scene is: transit, then an arrival (a world, a station, an
encounter, or nothing), then zero or more beats in a paused clock state, then possibly combat,
then the next scene. The save is the ship diagram plus the current scene's local space on DRADIS;
whatever the scene did to the ship is still there next session, and whatever you did to the sky
around you is there until the scene ends. Sessions are a few scenes long. A campaign is many sessions.

### Campaign shapes, and what each does to the enemy-scale question

Enemy scale (open question 4) sat unanswered because it is not a combat question, it is a
universe question. Four shapes were weighed, with what each implies:

| Shape | Source | What a scene is | What the enemy is |
|---|---|---|---|
| **The Chase** | Galactica | Another jump ahead of the same pursuer; pressure is distance versus their gain on you | One faction, mostly one hunter at a time, fleets only at set pieces. Fights are duels against a familiar enemy that escalates |
| **The Road** | Voyager | A corridor of alien territories, each a chapter with its own people, rules, and grudges | Whoever lives here. **Enemy scale becomes a faction trait, not a global rule:** one people fight in swarms of leaky little ships, another in one silent battleship |
| **The Station** | Deep Space Nine | You stay put; politics comes to you | Everyone, by turns. Named to be rejected: it is not a road home and the ship is not the persistent object of a place |
| **The Road with a Shadow** | Voyager plus Galactica | The Road, with one pursuer as the recurring spine antagonist who shows up in other people's territory | Locals vary by faction; the pursuer is always a duel, always hidden, and the crew comes to know its leaks personally |

**Ruled (owner, 2026-09-05): the Road with a Shadow**, since renamed **a braid of scenes with a
Shadow behind** (the shape is unchanged; only the words were hated). The owner had arrived at it independently.
It dissolves the enemy-scale question rather than answering it: scale is something you learn about
each alien people, and learning it is campaign progress. It gives the campaign a spine antagonist
for the authored grief (Dispatch's spine) while the locals supply the filler encounters (Dispatch's
filler). And it lets the same combat engine express two very different fights, the swarm you must
classify fast and the duel you must infer slowly, without two combat engines.

**The shape of the serial (owner).** Think Star Trek or Stargate SG-1 and Atlantis: a serialized
story with peaks and troughs in focus, and monster-of-the-week episodes that are simply a scene or a
few scenes, authored. **The central tension of the campaign:** the Shadow is something truly
terrifying, so the crew is motivated to haul ass; the world is built to make them want to slow
down. Every scene is a small argument between those two.

**What you can do is derived from where you are and who else is there (owner).** Generally
speaking, the verbs available on a scene come from the arrival: this station sells these things,
this people will talk about these subjects, this nebula lets you hide. The exceptions are the
initiatives (§3), which travel with the crew and are available wherever their own rules say. This
is the rule that keeps the campaign authorable: a scene is content, and content declares its verbs.

### Questions the universe has to answer that the game cares about (owner-led)

The story is the owner's. These are the structural facts the game needs from it. **Answered
2026-09-06 and 2026-09-07 through the story pile; the answers are canon in `story.md`.**

1. **Why one human ship?** An exploration ship that cut itself off. Nobody stranded it; it cannot
   call home without ending home. *(Asked as: last of its kind, cut off, exiled, or far from a
   fleet? This decides whether "home" is a place, a people, or a lie.)*
2. **What is home, and does the crew know where it is?** Earth, known address, a direction and a
   distance. It can never be pointed at. *(Asked as: a destination gives a direction; an unknown
   gives a search.)*
3. **Why is everyone else alien?** The region is empty because of the thing; humans are visitors
   who came for the beacon; the locals live at the edges and some of them know. *(Asked as: new
   here, forgotten here, or hunted here colors every hail.)*
4. **What does the pursuer want?** Nothing sayable. It comes to what it notices. *(Asked as:
   revenge, cargo, the ship, a person aboard. The answer is none of those, which is why the
   ultimatum's leverage and the mutiny's fuel had to come from elsewhere: from locals, and from
   the seats.)*
5. **What can the crew never take back?** Who they led it to. *(The DS9 answer: the one kind of
   choice the campaign is built to make the crew regret and defend.)*

---

## 7. Multiplayer model

- **The table.** Someone visits the site and creates a table. It has an unguessable invite code.
  There are no open lobbies, no matchmaking, no discovery, no PvP. **The table is the trust
  boundary:** anyone at your table was invited by you. There is no reporting system because there
  is no stranger.
- **Four required stations, more optional.** Command, Tactical, Operations, Engineering (ruled,
  §11). Roles combine at lower counts the way Captain Sonar's do, and split at higher ones.
- **A game-control API, exposed to the browser.** It offers exactly what a station's screen shows
  and exactly what a station can do, nothing more. A bot at Tactical knows what a human at
  Tactical knows. Mods and bots are welcome in your own private instance; the owner will never
  write one.
- **Abuse** reduces to resource abuse because cheating harms nobody: unguessable codes, a cap on
  tables per creator, idle expiry, rate limits.

---

## 8. Technical ceiling

**Browser-native, all the way down (ruled).** HTML, CSS, JS, plus any libraries, build tools, or
backends that earn their place. No Godot or Unity compiled to the browser. The reason is that the
agent must be able to build, test, and deploy all of it. A real backend is allowed; this one
probably does not live on GitHub Pages.

**The sim is a pure module that ticks live.** The tick function takes the current state and the
inputs that arrived since last tick and returns the next state. It touches no DOM, no network, no
wall clock; something outside it runs the clock. This is Artemis's architecture: an authoritative
loop fed by station inputs.

**Reproducible, never pre-computed.** All randomness comes from the seed, so the same seed and the
same recorded inputs at the same ticks reach the same state. This is *not* Idle Civ's pre-run
battle; nothing is resolved ahead of the humans. What it buys: a bug at minute twelve of a fight can
be replayed instead of guessed at, and a recorded session is an after-action replay from any
station's point of view, or from the god view the crew never had.

**The clock is a dev control (2026-09-07).** The host can pause the clock by hand, step it, and
run it slow. Same sim, same everything; it just does not tick until told. This is how the owner
playtests alone without holding four screens in real time: play at your own pace with the clock
stopped between actions. It tests every mechanic, slice, script, and screen. It cannot test
*pressure*, because pressure is four people; for that, friends, or Claude at three stations in
three windows during a playtest, pressing buttons at human speed. Nobody builds a turn-based
version of the game to test it. Idle Civ's pause and fast-forward as player controls, again.

**Four-handed is still the owner's preferred way to playtest (2026-09-07), and it is supported
at any clock speed.** Four windows tiled and visible, real time, is the load-budget spike. The
dev clock is a dial beside it, not a replacement: four-handed at half speed is still four-handed
and still real time. And the question "is it fun at four" has a measurable half: **clicks per
station per minute** comes free from the input log that replays already need. The log of one
person's madman sessions says whether four humans would have enough to do and whether one human
has too much, without anyone guessing.

**Testing.** Two layers. *Scripted crews:* seed 41, at tick 120 Tactical designates contact 3, at
tick 140 Engineering diverts power to shields; assert on each station's slice at each moment. Runs
in Node in milliseconds and is where the asymmetry rules are pinned as failing tests. *Real
browsers:* four windows join a table and the agent clicks the actual buttons. The asymmetry becomes
a mechanical invariant: "Tactical's slice never contains the enemy's true position while Operations
has not localized it."

**Background-window throttling does not touch the pillar (2026-09-07, corrected the same
day).** Browsers throttle drawing and timers only in windows that are hidden or fully covered.
The simulation is never affected, because the server owns it. In the intended four-person
configuration every station has a face in front of it. In the **one-human-four-windows
configuration the windows are tiled and all visible**: the madman is not tabbing, they are
watching all four and clicking between them at an insane pace, doing four people's work. Visible
windows run at full rate, so nothing is throttled and nothing needs catching up. The real cost of
that configuration is *load*: four full clients, four scopes, four sets of effects on one machine,
which is a performance-budget item for the first spike. The owner's ruling stands: real-time
asymmetry is never sacrificed; scale back story before that.

**Hosting: an authoritative server process, run locally for a long time (Claude's call, owner
delegated 2026-09-07).** The sim runs in a Node process that owns the clock and the slices;
clients connect over WebSockets. For now that process runs on the owner's machine and friends
connect to it (or to a tunnel); the same process deploys to a small hosted box whenever "online"
becomes real, with persistence for free. Peer hosting in a browser tab was considered and set
aside: WebRTC between four homes needs a relay server anyway, so it saves less than it looks.
The sim stays a pure module regardless, for tests and replays.

**What the browser does that people assume it does not** (the ceiling, not proposals): phones and
tablets join by code and become stations; WebSockets or WebRTC for real-time play; three.js with
post-processing, or WebGPU; Web Audio synthesis, spatialized per station; a backend for persistent
campaigns; language models voicing NPC captains; CSS alone for animated consoles that scale from
phone to wall display. *(WebRTC voice and Web Speech recognition are possible and ruled out as
load-bearing; Discord exists for a reason. See pillar 2.)*

---

## 9. What this game is not (drift vectors)

Named now so they can be spotted later.

- **Not a management game.** If missions, upgrades and cargo become the fun and combat becomes the
  tax you pay to get back to the station, that is a trading sim. Guard: everything bought while
  docked is a bet cashed in during the next battle.
- **Not a social deduction game.** Mutiny plus secrecy plus hidden agendas is *Battlestar
  Galactica: The Board Game*, an excellent and different game. Guard: initiatives are open
  information once resolved, and the game never assigns hidden roles. Secrecy belongs to players
  talking, never to the rules.
- **Not a pre-resolved battle.** See §8.
- **Not PvP.** Ever.
- ~~**Not a map game.**~~ **Rewritten 2026-09-05 as: not a territory game.** The first version
  said no map; the owner overruled it, because DRADIS *is* a map of local space and it is one of
  the two base surfaces every station sees (§4). What the drift vector was actually guarding
  against survives: the sibling projects found their identity in a map of *territory*, ground to
  hold, take, and grow across. This game has no territory. Local space is a tactical surface for
  one scene, wiped at the next; the ship is the only thing you keep. The braid (§6) is exactly the
  "campaign menu" this guard allows: a node map for choosing the next scene, never a board you
  win on, and never one you can go back across.

---

## 10. Open questions

1. ~~**The four required stations.**~~ **Answered 2026-09-05:** Command, Tactical, Operations,
   Engineering, ruled in §11 with the three bets settled. The constraint that produced them stands:
   each must have a job in all three clock states, or Artemis's known failure (Comms bored in
   combat, Weapons bored in a hail) returns with no bots to cover it.
2. ~~**Where the players sit.**~~ **Answered 2026-09-05:** online, on Discord. Voice is assumed and
   out of band, never a game system. Same-room play works for free. See pillar 2 and the voice test.
3. ~~**Scale of the human ship.**~~ **Answered 2026-09-05:** Voyager-like. No human-piloted small
   craft; if shuttles or drones exist they are abstracted tokens launched from a station, never a
   Flight seat. **You are the bridge crew.** The ship carries many more people, all abstracted:
   repair teams, damage control parties, marines, the doctor, refugees. They appear as tokens and
   numbers on the ship diagram, never as humans at stations.
4. ~~**Enemy scale.**~~ **Answered 2026-09-05** by the campaign shape (§6): scale is a faction
   trait, not a global rule. Locals vary; the Shadow is always a duel.
5. **Campaign persistence.** Partly answered by the scene model (§6): the ship diagram is the save
   file and persists across sessions. The mutiny (§3) gives seats a rule for changing hands.
   Still open: whether a campaign is bound to one crew, and whether drop-in at a seat is allowed
   mid-campaign. The owner did not react to "sessions are one or two scenes that end cleanly"
   beyond hating the old vocabulary; session length is still open.
6. ~~**Do worlds ever involve leaving the ship?**~~ **Answered 2026-09-07:** no. The crew never
   leaves the ship; the road home is the most important thing any human has ever had to do. If
   the ship ever has a fleet or small craft, they deploy as a unit, and no human player ever sees
   a spaceship HUD where they can fly around.
7. **Which clock state is diplomacy?** Paused with a fuse feels right for ultimatums; paused for
   negotiation. Could all be running. Not ruled.
8. ~~**Story.**~~ **Answered 2026-09-07.** The story is ruled; `story.md` carries the canon and
   the pile it came from, and §6 above carries the rules it imposes on the game.

9. ~~**IMPORTANT — What is a scene, spatially? Is a planet a scene?**~~ **Answered 2026-09-07:**
   a scene is a region of space, the thing DRADIS shows, containing planets and ships and whatever
   else; a planet is an object in a scene. See §6, Vocabulary.

   *Original question (owner, 2026-09-06):* the owner's
   instinct: a scene is a **local region of space**, scaled so a planet is big but you do not fall
   into it and die in the physics sim. That makes a scene less a place and more a **scenario that
   can change**: first visit, a planet and a probe; something destroys the probe while you are
   there; on a return the probe is still dead, or gone, or there is a surprise new one. Note that
   this presumes returns exist, which is question 10. It also bears on the planar sim (§4): scale
   is a design number, chosen for legibility and survivable gravity, not realism.

10. ~~**IMPORTANT — Can players return to a scene or region?**~~ **Answered 2026-09-07: no.** The
    campaign is a braid: unidirectional, forks and choices, authored bridge nodes plus a random
    pool, every scene change a jump. See §6, Vocabulary.

    *Original question (owner, 2026-09-06):* a game-mechanism
    pillar that needs to settle early, because it *is* the whole of "what happens between you find
    out and you arrive home." Three shapes:
    - **Return allowed, freeform:** a node map you explore; jumps you have made are logged and you
      can press a return button to any of them. Freeform exploration.
    - **No return, a line:** a single authored pass. Voyager's structure, and the simplest to
      write.
    - **No return, a tree:** each choice flows downward into branching possibilities; you never
      go back, but two crews walk different roads.
    The earlier ruling in §4 (returning to a place is a new scene with the same setting, and places
    remember you through story flags) describes what a return *is* if returns exist; it does not
    decide whether they do. Whichever shape wins, the wipe-at-scene-end rule and the flags rule both
    survive. What changes is authoring cost, the meaning of the lead (the distance between you and
    the Shadow: a node map has to answer "does it follow you back?"), and whether the campaign is a
    road or a territory (§9's drift vector wants a road).

---

## 11. Stations

*(Proposed by Claude and **ruled by the owner the same day, 2026-09-05**; the three bets it rested
on are settled at the end of this section. Built with the two-list tool: what does this station
know that nobody else does, and who needs it. A station whose lists are short in some clock state
is the boredom problem showing up early. The per-cell contents of the tables are still
proposals; the four seats and their merges are ruled.)*

**Four required stations, each merging two Artemis roles so that everyone has a physical job in
combat and a decision to own outside it.**

### Command (captain and helm)

The captain flies the ship. Merging helm into command is the deliberate move: it gives the person
who decides a pair of hands in combat, and it means the crew's navigator is also the person whose
attention is most contested. Artemis's screenless captain is the thing we leave (§1).

| | Running | Paused with a fuse | Paused |
|---|---|---|---|
| **Knows alone** | Heading, speed, jump readiness, what the ship is about to do | The decision's options (audience is a dial: everyone, or Command alone; only Command can select either way) | The mission board; the road home; the list of what each station *can* do, never their options |
| **Owns** | Course, evasion, the jump, the order to fire or hold | Ultimatums, hails' answers, whom we fight | Which missions we take, where we go next |
| **Needs from others** | Where the enemy is (Ops), whether we can take a hit (Engineering), whether we can hurt it (Tactical) | One fact from each station that bears on the choice | What we can afford (Engineering), what we heard (Ops) |

### Tactical (weapons and the firing side of DRADIS)

| | Running | Paused with a fuse | Paused |
|---|---|---|---|
| **Knows alone** | Weapon status, firing solutions, ammunition, what a salvo will and will not reach | Whether we would win the fight the fuse is threatening | The magazine and what a restock costs |
| **Owns** | Designating targets, launching, point defense | The readiness report | Restocking, weapon upgrades (exclusively; Engineering owns hull and power upgrades) |
| **Needs from others** | A localized target (Ops), power to the tubes (Engineering), the order (Command) | The enemy's true strength (Ops) | Money (Command) |

### Operations (sensors and comms)

The listening station. It finds things, names things, and talks to things. Merging sensors and
comms is what keeps this seat busy in every clock state: in combat it is the crew's eyes, in a hail
it is the crew's ears, and while docked it is the crew's contacts.

| | Running | Paused with a fuse | Paused |
|---|---|---|---|
| **Knows alone** | Contacts, bearings, classification confidence, the enemy's leaks (§5), intercepted chatter | What the alien is *actually* doing while it talks (charging weapons, moving ships), the tone behind the words | Who is at this station, rumors, cargo requests, what a contact wants |
| **Owns** | Active versus passive sensing, jamming, decoys, localizing a contact | The hail itself: what we say and how; Command decides *what*, Operations decides *how* | Trade, contacts, information buys |
| **Needs from others** | Power for active sensors (Engineering), a heading that opens an arc (Command) | The answer (Command) | The budget (Command) |

### Engineering (power, heat, damage control, and the guts of the ship diagram)

| | Running | Paused with a fuse | Paused |
|---|---|---|---|
| **Knows alone** | What is broken, what is about to fail, how much power there is, where the repair teams are, fire and atmosphere on the diagram | Whether we can run, whether we can take the hit, what a jump would cost right now | The repair and upgrade menu; what the hull can bear |
| **Owns** | Power allocation, coolant, repair team dispatch, sealing compartments | The damage and readiness report | Repairs, upgrades, what the ship *becomes* |
| **Needs from others** | Warning of incoming (Ops, Tactical), priorities (Command) | The decision (Command) | The money and the mission that decides what to buy for (Command) |

### How the four hold up

- **Running:** all four have hands on controls and each holds a fact the others cannot get.
- **Paused with a fuse:** Command holds the only live controls, and each of the other three holds
  exactly one fact that bears on the choice: can we win it, can we survive it, is the alien lying.
  The countdown makes the crew say those three facts fast. This is the voice test passing on
  purpose.
- **Paused:** each station owns a menu. Voice is not load-bearing here, by the owner's caveat, and
  that is fine; this is the vendor run.

### Optional stations (split out, never required)

When a fifth or sixth human is present a required station splits, so nothing new has to exist:

- **Comms** splits from Operations, taking hails, intercepts, and trade.
- **Damage Control** splits from Engineering, taking repair teams, fire, and atmosphere.
- **Quartermaster** (new, proposed) takes the abstracted crew: casualties, morale, refugees, the
  doctor, the marines. This is where "a lot more people on the ship" gets a seat when there is one,
  and where boarding actions live. *(An earlier draft put the mutiny here too; the mutiny is now a
  seat vote available to any player, §3.)*

With fewer than four humans, stations combine the way Captain Sonar's do: one person takes two
screens. The single-human, four-window configuration is Command plus everything, and it is the
owner's testing configuration as much as anyone's.

### The three bets, and how they were settled (owner, 2026-09-05)

- **Helm merges into Command. Ruled.** The owner started from a screen-only captain and talked
  themselves into this. A side benefit: every station is a screen, so the one-human-four-windows
  and two-humans-two-windows configurations are uniform; nobody holds a seat with nothing on it.
  If a captain who is flying cannot also think, helm splits back out as an optional station.
- **Operations stays merged, and talking is a real path through combat. Ruled.** Blowing things
  up is not the only way to win a fight. A desperate plea for a cease-fire should sometimes work,
  even early in a battle, and because every opponent is game-controlled that willingness can be
  scripted per enemy, per faction, per story state. See §5, *Exits from combat*.
- **Docked decisions are spread out, and ownership is exclusive. Ruled.** If one person can do
  everything while docked, everyone else goes AFK. So each docked decision belongs to one station
  and no other station can do it. **If the engineer forgets to do something, they catch shit for
  it, and nobody else had the opportunity.** Skew the spread toward stations that feel less filled
  out. This is Captain Sonar's rule (every action costs a specific teammate) applied to downtime.

  Two consequences, proposed by Claude:
  - **Only the owner sees their own checklist.** A shared "all stations ready" readout would
    remove the forgetting, and the forgetting is the point. The others find out when it bites,
    in the next fight, which is where every docked choice cashes out anyway (§5).
  - **There is no readiness gate on undocking.** Command can leave whenever. The crew has to say
    "wait." That gives even the vendor run one small voice moment at the exit, without making the
    whole breather load-bearing.
