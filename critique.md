# Critique — the treatment, from two angles

> **September 2026. Claude's review of `story.md` draft 2 against `design.md`.** Requested by the
> owner: (1) story and gameplay concerns, (2) browser limitation concerns, with the instruction
> that "none" is not an acceptable answer to the second and that the game has to look as good as
> the writing would have to be for anyone to go near it. Ranked by how much each one would hurt
> if ignored. Nothing here is a ruling.

---

## 1. Story and gameplay concerns

### 1.1 The lead is the whole game, and it is the easiest thing to get wrong

Everything in the treatment routes through one quantity: how far ahead of the thing you are.
Stops spend it, dark running buys it, the fast beat slashes it, zero is a dead Earth. That is a
strong spine. It is also a **timer**, and a timer is the enemy of horror. Two failure modes:

- **Shown precisely**, the lead becomes arithmetic. Crews learn that a stop costs two units and a
  jump buys one, optimize, and the thing stops being terrifying by the third session.
- **Hidden entirely**, the pressure feels arbitrary. The fast beat reads as a script, not a
  consequence, and the crew stops believing their choices touched it.

The treatment's answer, Operations reads it noisily off gravity waves and the crew argues, is the
right shape and the hardest thing in the design to tune. It is the same design as the planet that
lies to instruments, applied to a number. **Recommendation:** treat the lead as a first-class
combat-design problem when combat is unpinned, not as a story detail. It needs the same
asymmetry treatment as any other slice: who sees what, how stale, how wrong. And it probably wants
to be *partly scripted and partly simulated*, so that the once-per-campaign fast beat is authored
while the ordinary drift is real.

### 1.2 Three nevers is a lot of nevers

Never leave the ship. Never talk to it. Never signal home. Each is well justified and together they
risk a campaign defined by refusals. The counterweight has to be that the positive verbs are big
and frequent: scan, hail, trade, rescue, fight locals, use the beacon's knowledge. The treatment
chose a payload (a better jump drive) partly for this reason: the crew is carrying something
worth the road, not just fleeing down it. **Recommendation:** every scene offers at least one thing
the crew *wants* to do, never only things it must avoid. Audit the scene list for this once it
exists.

### 1.3 Warning people will get repetitive unless the locals are not all the same

"Don't broadcast" at every stop is one scene written twenty times. The variation has to be in the
locals, and the treatment sketches it: some already know, some worship it, some want to point it
at a rival, some ask you to lead it away from them, which means toward someone else. That last one
is the DS9 answer made active: "who you led it to" stops being a side effect and becomes a thing
people ask you for. **Recommendation:** the warning is never its own scene. It is a line inside a
scene about something else, and what the locals do with it is the scene.

### 1.4 Act one has to teach combat before combat matters, and the treatment forgot to

The first few scenes are straight Starfleet and the beacon scene is quiet by design. If the first real
fight is against the thing, the crew learns four stations under a threat they cannot beat and
were told not to shoot. **Recommendation:** an ordinary fight in act one, against an ordinary
alien, before the beacon. It teaches the loop, it establishes that the fancy battle system works
on things that are not the thing, and it makes the later "torpedoes do something strange to it"
land, because the crew has seen what torpedoes normally do.

### 1.5 The demonstration and the torpedo both teach lessons; make sure they are the right ones

- *Witnessed death* teaches "sit still and die." Good. It must not also teach "the thing is a
  cutscene," so the other ship's death should happen on DRADIS in the running clock state with the
  crew able to do things, even if none of them help.
- *Shooting it* teaches whatever happens. If nothing happens, torpedoes become toys against the
  main threat and the crew stops using the battle system on it, which the owner explicitly does
  not want. If damage happens, it is a weapon and the horror leaks. The treatment's choice,
  informative rather than harmful, threads it: shooting it is a *scan by other means*, and the
  first time is written. **Recommendation:** hold that line; it is the one place the "hides
  certainty, never objects" rule and the "you can shoot it" rule have to agree.

### 1.6 The mutiny fires once

The initiative system needs more than one reason to exist across a long campaign. "Signal Earth"
is the best one and it resolves. **Recommendation:** two or three more standing initiatives,
authored, each tied to a thing the abstracted crew wants and the four seats might not: dump the
beacon, turn back for someone, hand over a stowaway the locals demand. Each is a fight or a
concession, each marks the ship. None are hidden roles.

### 1.7 Four adults, many sessions, one saved ship

This is the biggest non-story risk in the whole design and it is not in the treatment because it
is not a story problem. A campaign that needs the same four people across many evenings has the
scheduling problem of a tabletop campaign, which is the reason most tabletop campaigns die.
`design.md` open question 5 (persistence, drop-in) is therefore not a detail. **Recommendation:**
decide early that a seat can be taken by a different human, or combined, mid-campaign, and that a
session is one or two scenes that end cleanly. The story should make crew turnover *diegetic* if
possible: people aboard the ship rotate through the bridge. This also softens "the captain is the
captain" into "whoever is in the chair tonight," which the mutiny thread could use.

### 1.8 Scale on the scope

A scene is a region scaled so a planet is big but survivable (Q9). The thing is planet-sized and
appears *in* that region. If it arrives inside the scene's frame every time, either it is close
enough to kill or the scale is a lie. **Recommendation:** it never fully enters a scene's region. It
appears at the edge, or beyond it, and its *gravity* is what enters: the sagging grid, the bent
tracks, the wrong readings. That keeps it on DRADIS (the owner's requirement), keeps the physics
honest, and makes the gravity event from `design.md` §4 the thing's signature rather than a
one-off.

### 1.9 The name

"Battleship Galaxica" is a Starfleet-parody title on a cosmic-horror game. The owner has said it
stays for now and may change. The tone shift is a feature of the story (it *starts* as the parody)
and might be a liability for the title, since the title never gets to shift. Noted, not argued.

### 1.10 Where the treatment is strong, so the critique is not only complaints

The pursuit rule (it comes to what it notices) turns every core mechanic into a story mechanic
with no new systems: jumps leak, hails leak, stops cost, dark buys. The refusal belonging to the
crew and the mutiny inheriting it is the best single structural idea in the pile. "Every verb works
on every object" makes the writing burden proportional to ambition rather than to scope. And the
too-late ending being a *place on the scope* rather than a score is exactly the legibility rule the
sibling projects fought for.

---

## 2. Browser limitation concerns

The owner asked that "none" not be the answer, and it is not. The browser can render anything
this game needs; the concerns are about what it costs to make it *look like it was expensive*,
and about a handful of real platform behaviors that will bite a four-window real-time game if
nobody plans for them.

### 2.1 The art is the cost, not the rendering

The browser will draw whatever it is given. What it will not do is *make* the art. A compiled
engine's real advantage over a browser is not frame rate; it is the asset pipeline, the particle
editors, the shader graphs, the animation tools, and the store full of assets that fit them. In the
browser, every effect is hand-written and every asset is sourced or made. **The game's look has to
be chosen so that the cheap thing is the beautiful thing.** The good news is that this game's
natural aesthetic, instruments, consoles, scopes, deck plans, a viewscreen, is the one visual
language where the browser is the best tool on Earth, because it is literally what the browser is
for. CSS, SVG, and a WebGL scope with a bloom pass produce the Alien/Galactica instrument look at
a fraction of the cost of any other look. **Recommendation:** rule that the game's visual identity
is *instrumentation*, the way Idle Civ ruled tabletop and Dispatch ruled 911 Operator. That
decision is what makes "as good as the writing" affordable.

### 2.2 The viewscreen is the one place the browser is weakest

Alien faces, talking, in real time, is the one thing on the surface list where a compiled engine
with a rigged-character pipeline has a genuine edge. Rigged 3D characters in three.js are
possible and expensive to make well. **Recommendation, which is also on-theme:** the viewscreen is
not a camera. It is a *sensor image*. Aliens appear as what the ship's instruments can render of
them: a reconstruction, a spectrogram with a voice, a still that resolves as the scan improves,
a silhouette through interference. That is cheaper, it fits "hides certainty, never objects," it
lets the art budget go to a handful of stunning stills rather than animation, and it makes the
thing's own appearance on the viewscreen, whatever it is, obey the same rule.

### 2.3 Background-tab throttling will freeze a station

Browsers throttle tabs that are not in front: timers clamp to once a second, animation frames stop
entirely, and Chrome goes further for tabs that have been hidden a while. In the intended
four-people configuration this rarely matters, since each person's station is in front. In the
**one-human-four-windows** configuration, which the owner has named as the testing configuration,
it matters a great deal: three of the four stations will be throttled at any moment. With a
server-authoritative sim the *state* is safe, but alerts, audio cues, and anything a hidden station
was supposed to show or say will stall. **Recommendation:** separate windows rather than tabs
(partially effective), the client's own tick in a Web Worker (workers are throttled less), audio
playing keeps a tab from the deepest throttling, and a design rule that a station never has to
*notice* something on its own to keep the game correct: the server owns every consequence. This
is a spike item, not a doc item, and it is the one that would embarrass a first playtest.

### 2.4 Peer hosting means NAT traversal, which means a TURN server anyway

`design.md` §8 leaves hosting open between a hosted server and a host-in-browser model over
WebRTC. The honest note: WebRTC between four homes fails often enough without a relay that a
TURN server is effectively mandatory, and a TURN server is a server. **Recommendation:** default
to a hosted authoritative server on a small VPS or an app platform. It is the simpler system, it
gives persistence for free, and the peer model saves less than it looks like it saves. Keep the
sim pure regardless, for tests and replays.

### 2.5 GPU spread across four friends' machines

WebGPU is not universal across the browsers and machines four friends will bring. WebGL 2 is.
Integrated laptop GPUs handle a 2D scope with post-processing at 1080p comfortably, and struggle
with a fully 3D scene with modern effects. **Recommendation:** target WebGL 2 through three.js,
budget post-processing (bloom, a lens distortion, a scanline pass) rather than assuming it, and
keep the 3D ambitions for the viewscreen stills, not the working surfaces. The planar sim ruling
already points this way.

### 2.6 Long sessions in a tab

A campaign session is hours. A WebGL scene that leaks a little per minute is fine for a demo and
crashes a tab at hour two. **Recommendation:** memory is a test target from the first spike, not
a polish item. Idle Civ's harness discipline applies.

### 2.7 Audio wants a gesture, and the game wants audio

Web Audio does not start until the user interacts with the page. Every station needs a "take your
seat" click before any sound, which is a UX fact to design around, not a bug. Beyond that, Web
Audio is a strength: synthesized engine hum, pings, alarms and comms static, spatialized per
station, is cheap and sounds expensive. Voice stays on Discord, as ruled.

### 2.8 Discord is load-bearing; check the assumption that it is *outside* the game

The owner ruled that voice lives on Discord and the game never integrates it. Assumption patrol,
gently: **Discord Activities** exist, a way to run a web app inside a voice channel as an embedded
iframe. If the game ran there, the voice channel *is* the table, the invite code is the channel,
and "everyone is already on the call" is literal. This does not integrate voice into the game; it
puts the game where the voice already is. It also constrains the client (iframe sandbox, Discord's
SDK, distribution rules that should be verified rather than assumed). **Recommendation:** not a
design change, a spike candidate. The browser-native ruling survives either way.

### 2.9 Phones as stations are possible and this UI is not built for them

Joining by code from a phone is a real capability and a real temptation. Four dense consoles are
a desktop design. **Recommendation:** desktop first, and if a phone ever gets a seat it is an
optional split station with a small surface (Damage Control is the obvious one), never one of the
required four.

### 2.10 Testing four windows is a solved problem, and it is worth saying so

Browser automation drives four windows on one machine, headless or visible, and the pure sim runs
in Node without any browser at all. The testing model in `design.md` §8 stands. The only new
wrinkle from this review is 2.3: the tests must run with windows in the *throttled* state too, or
the first real playtest finds what the tests did not.

---

## Owner's responses (2026-09-07)

- **1.1, the lead:** disagreed and re-ruled. Not a timer; an illegible hazard raised by loudness,
  plus authored triggers. Claude's concern about arithmetic dissolves because there is no number
  to do arithmetic on; the crew's lever is "was that loud." Recorded in `design.md` §6.
- **1.2, three nevers:** "never leave" was the owner's own note (the crew never leaves the ship).
  "Never talk to it" is wrong: hailing is always allowed and the answer evolves. "Never signal" is
  a guideline; signaling is a warned calculated risk. Recorded in `design.md` §6.
- **1.6, the mutiny:** it is a seat-swap vote, mechanical, not a story device. Claude's
  recommendation: keep it decoupled from signaling. It also answers most of 1.7 (seats change
  hands by rule). Recorded in `design.md` §3.
- **2.2, the viewscreen:** disagreed, and the owner's version is stronger: stills, subtitles, two
  or three replies, Zomboid's TV as reference. Claude's "sensor image" worry was about moving
  faces, which do not exist. Recorded in `design.md` §4.
- **2.3, throttling:** the owner will not sacrifice real-time asymmetry to it. Claude's reframe:
  it never touches the sim and never occurs with four humans; in the solo configuration the
  frozen windows are the empty seats. Spike the catch-up. Recorded in `design.md` §8.
- **2.8, Discord Activities:** "awesome." On the spike list.

## Owner's responses, round two (2026-09-07)

- **1.4, act one fight:** yes, and more: act one is a tutorial string (contact, deliver, small
  winnable combat, CYOA tree) that milks Starfleet optimism so the bomb hits harder.
- **1.3, warnings:** agreed, slightly confused; clarified in `design.md` §6 as "an option inside
  any hail, never a system."
- **1.8, scale:** disagreed. The Shadow appears on DRADIS, inside the scene; the scope and the
  region are the same thing; you can only act on what is on DRADIS. Recorded in §4.
- **1.7, sessions:** the vocabulary was hated and replaced. The campaign is a **braid of scenes**:
  unidirectional, forks, authored bridge nodes and a random pool, no going back, every change a
  jump. Closes open questions 9 and 10. Session length itself is still open.
- **2.1, the look:** instrumentation, ruled; the viewscreen is the break from it.
- **2.4, hosting:** delegated to Claude; an authoritative Node process, run locally for a long
  time. Recorded in §8.
- **Treatment choices:** the beacon payload *varies* (cruel universe or ancient savior, same race
  home); the demonstration death is *suffered*, because the owner's last two games lacked lose
  conditions for too long; the hail's answer is content with several versions, and never a
  two-way conversation.
- **Playtesting alone:** the owner asked whether the madman configuration is the only way, or
  whether the game should be turn-based for testing. Neither: the clock becomes a dev control
  (pause, step, slow), and Claude can crew three stations during a playtest. Recorded in §8.

## Owner's responses, round three (2026-09-07)

- **Scene restart on destruction:** "fine for now," with the owner's own caveat that it makes a
  campaign unlosable and is functionally an autosave; may be relitigated once losing can be felt.
  Nobody wants to restart a campaign every time during testing.
- **Every verb works on every object:** "ship it." Ruled.
- The critique is closed. Both items in §3 below were decided: the hazard replaced the lead, and
  instrumentation with a stills-and-subtitles viewscreen replaced the sensor-image idea.

## 3. The two things to decide before anything else *(both decided; kept as written)*

From both angles, the same two items rise to the top:

1. **The lead** (1.1). Decide that it is a design object with an asymmetry treatment, not a story
   number. Everything else in the story hangs off it.
2. **The look** (2.1, 2.2). Rule an instrumentation identity and a sensor-image viewscreen, so that
   "as good as the writing" is a choice the budget can keep.
