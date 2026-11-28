# Rouental's placeholders: proposals (2026-11-28)

**Drafts for the author. Nothing here is in the mod, and nothing is to be built until the author says which to take**
(the author, 2026-11-28: "Draft some proposals for the Rouental placeholders, but don't do anything with them yet").

What is in the game now, bare bones, is in `docs/CONTENT.md` (Rouental: the governorates and the three estates); the
author's own plans are in `docs/ROUENTAL_ESTATES.md`, `docs/ROUENTAL_ARMY.md` and `docs/CIVIL_WAR_NOTES.md`. Every
placeholder below is named with where it sits in the code (`scripts/rouental_realm.py`, `scripts/rouental_ui.py`), then
two or three ways to fill it, Claude's recommendation first. Names of people, places and things stay the author's: where
one is needed it is left as a blank to fill.

The proposals lean on one idea, so they fit together: **the realm runs on three currencies.** Political power is the
Crown's time, **Royal Authority** is the Crown's standing over the estates, and **loyalty** is each généralité's
willingness to obey. Most actions spend one to buy another.

---

## 1. The levies: Call the Banners (not built; the core of the governorates)

The Feudal Army spirit takes away ordinary recruitment; the levies were always meant to give it back on the Crown's
terms (`docs/ROUENTAL_ARMY.md`). Without them the governorates' loyalty does little but change manpower.

**A. One decision per généralité (recommended).** A category, "Call the Banners", with one decision per généralité
(26), visible always, available while that généralité's loyalty is 40 or more:
- costs political power (25, plus 5 for each levy already in the field) and loyalty (−10; −5 if the estates there are
  Leal or Belligerent in wartime, −15 if Proud or Grasping);
- spawns that généralité's levy in its largest state: a locked template set by its **levy quality** (the ladder already
  on the cards: Rabble, Militia, Drilled, Seasoned, Veteran), at the experience and equipment of the table in
  `docs/ROUENTAL_ARMY.md`; how many divisions by its size (1 for under 4 states, 2 up to 8, 3 above);
- a mission of 180 days sends the levy home (its men back to the pool); keeping it past that costs 2 loyalty a month,
  and a levy kept past a year makes the généralité Restive at once.
A ceremonial corps (the Blue Guard of Brume) stays its own decision, as now.

**B. One decision for the whole realm.** "Call the Banners" raises every loyal généralité's levy at once (each above
40 sends one, below sends none), for one large cost in political power and Royal Authority. Simpler to play, but the
player loses the choice of whom to burden, which is where the governorates come alive.

**C. Per vassal fief (393).** The author's first idea, before the governorates existed. True to the fief list, but
393 decisions is more than any screen holds; it would wait for the fiefs' titles in any case.

*To decide:* A, B or C; how harsh the costs are; whether a levy can be called at peace (recommended: yes, at double the
loyalty cost, so the Crown can't stockpile them for free).

## 2. Loyalty: what moves it (`rouental_realm.governorates`, the cards)

Loyalty is now a fixed part (peoples, governor, chance), the estates' temper, what the actions added, and the zone's.
Every number is the mockup's.

**A. Slow drift toward a resting point (recommended).** Each généralité has a resting point: 50 + its peoples'
modifier + its governor's + its estates' attitude. Each month its loyalty moves 1 toward it; actions push it away for a
while. Effects: above 80 its levies come a rung better and cost no loyalty; 40 to 60 nothing; under 40 it refuses the
banners; under 20 its states lose 10 % factory output and it may rise in the civil war (§ 6). Easy to read, and the
player's actions wear off, so the Crown must keep tending.

**B. Loyalty only moves by action.** No drift: what the player does stays. Clearer cause and effect, but the realm
never settles or slides by itself, and the estates' temper loses its point.

*To decide:* A or B; whether the bands (Devoted 80, Loyal 60, Wary 40, Restive 20, Defiant) keep these lines.

## 3. Governors (sample names and backgrounds; `rouental_realm.governorates`)

Each généralité's governor and "how they came" are placeholders.

**A. Governors as characters with one trait each (recommended).** The author names the 26 (or a handful, with the
rest generated from the fief names, "Governor de Beaufort"). Each has one trait from a short list: *Royal Appointee*
(+10 loyalty to the Crown, −5 with Proud estates), *Native Lord* (+10 with the peoples, levies a rung better, −5 to
the Crown), *Churchman* (+10 with Pious estates, the First Estate +1 a month while they govern), *Upstart* (−10,
but Royal Authority +1 a year they hold), *Old Soldier* (levies a rung better, −5 in peacetime). **Replace Governor**,
a card action (100 PP, 10 Royal Authority; refused in the Lords' Realm, as the author said), picks from three.

**B. No governors as people.** The card shows only the post; loyalty comes from the peoples and estates. Less to
write, but the author's "the ability to replace governors removed" for the Second Estate's path then means nothing.

*To decide:* A or B; the governors' names (the author's), or which to name and which to generate.

## 4. The card's four actions (`rouental_ui`, the map's card)

Send Inspectors 25 PP, Grant Privileges 50 PP, Demand Levies +5000 men, Summon the Estates 20 PP: the costs and
effects are the mockup's.

**A. Each action spends one currency for another (recommended).**
- *Send Inspectors* (25 PP): the states' levies become known; Proud estates −5; finds a corrupt official one time in
  four (+5 loyalty, the Second Estate −1).
- *Grant Privileges* (50 PP, 5 Royal Authority): +15 loyalty; the Second Estate +2; the généralité's levies a rung
  worse for a year (privileges include exemptions).
- *Demand Levies* (no PP): +5000 men to the pool, −15 loyalty; refused under 40.
- *Summon the Estates* (20 PP): the temper rolled again, and for 90 days the généralité's estate leans the triangle
  (+1 a month to its estate).
**B. Keep the mockup's four as they are,** with numbers only. Fewer moving parts, and it can grow later.

## 5. The three estates

### 5a. The zones (names but Cloister and Castle; effects; `rouental_ui.ZONES`)

The seven zones' names, except the author's Cloister and Castle, and all their effects are placeholders. Proposed
effects, each with a cost so no zone is simply good:

| zone (name the author's to keep or change) | proposed effects | while it holds |
|---|---|---|
| The Voix Behind the Curtain | stability +10 %, Theocratic support +0.05 a day, political power −10 % | Pious généralités +1 loyalty a month, the Southmarchers −1 |
| The Lords' Realm | political power −20 %, recruitable population +10 % | the disloyal break away (§ 5e) |
| The Commons Ascendant | Democratic support +0.05 a day, factory output +5 %, stability −5 % | the Promised Reforms' clock runs faster (§ 5d) |
| Cloister and Castle | stability +5 %, political power +10 %, Communist support +0.02 a day | the commons' anger: the Third Estate +1 a month |
| Church and Commons | stability +5 %, army experience −10 % | the lords grow restive: Proud généralités −1 loyalty a month |
| Manor and Market | political power +5 %, stability −5 % | the faithful grow uneasy: Pious généralités −1 loyalty a month |
| The Balance of Estates | none | Royal Authority +1 a month |

### 5b. Royal Authority (start 30, bands, monthly change; `RA_BANDS`, `RA_START`)

**A. Royal Authority as a gate (recommended).** It rises 1 a month in the Balance, falls 2 a month in a dominant zone,
and the decisions that move the estates cost it. It **opens** things rather than giving modifiers: at 50 the Crown may
replace governors and call levies at half the loyalty cost; at 75 the Prince's own path opens (§ 7); under 15 the
Crown can't act at all on the estates' decisions. One band modifier only: political power +0 / +5 / +10 / +15 % by
band.
**B. Royal Authority as modifiers.** Each band a national spirit (stability and political power up the bands). Simpler,
but it then competes with the zones' own effects and the screen shows two sets of bonuses.

### 5c. The Court: Roland or Serelle (`FAVOUR`, `BATTLES_A_MONTH`)

The author's sides (diplomacy for Roland, the army for Serelle) and battles moving it are in; the numbers are Claude's.
**Proposal:** keep the scale, with a third effect at each end only past 75: past 75 for Roland, an extra diplomatic
action slot (a decision, "The Prince's Envoy", to improve relations with any Reibonnaise state for free); past 75 for
Serelle, the royal host's divisions train in half the time. Serelle's won combats +1 each, at most 5 a month, as now;
Roland's counterpart: +2 for each non-aggression pact or guarantee he signs. *To decide:* whether the scale should also
matter in the civil war (whom the royal host follows if the Court is split).

### 5d. The decisions and the Promised Reforms (`DECISIONS`, `REFORM_DAYS`)

Six decisions, each once in 30 days. **Proposal:** keep the six, with these changes: *Promise Reform* starts the
Promised Reforms mission (365 days, 270 in the Commons Ascendant); it ends well only if the reform focuses are done
(focuses to write, the author's: the Polite path's). Broken, it raises the Third Estate by 15 and fires the **commons'
uprising** event: either the secret communist path opens (if the Third Estate's champion is that person, § 8) or a
revolt spawns in the three least loyal généralités. A second promise while one runs is refused.

### 5e. The Lords' Realm: the breaking (`BREAK_BELOW = 40`; not built)

The author: the disloyal généralités break away; a way to win them back "like in base game's decentralized
Yugoslavia". **Proposal:** entering the Lords' Realm for 60 days in a row fires the breaking: every généralité under
40 becomes a subject (the mod's own level, sending most of its military factories and men to Rouental, unable to
declare war), its governor its ruler, Tara Blanchart governs the rest. Each can be won back by a decision ("Restore
the Généralité of ___": 150 PP, 20 Royal Authority, its loyalty raised to 60 first by gifts), as the base game's
Yugoslavia does. While any is apart, the Crown can't replace governors (the author's). *To decide:* the line (40), the
time (60 days), and whether a subject can refuse and join the civil war instead.

### 5f. The leanings (`LEANINGS`)

Pious to the First, Proud to the Second, Mercantile to the Third, Leal to the Crown: the mockup's. **Proposal:** keep
them; add that a généralité's leaning moves the triangle by 1 a month toward its estate while that généralité is above
60 loyalty, so a loyal realm drifts toward the estates it holds dear. Keeps the map and the triangle talking to each
other.

## 6. The governorates in the civil war

The author: the communist path is everyone against everyone, not by governorate; "for one of the other paths, for a
more traditional civil war" governorates might choose sides. **Proposal for that other civil war** (the Lords' Realm
gone wrong, or Royal Authority under 10 for a year): each généralité under 20 loyalty rises under its governor, those
over 60 stay with the Crown, the rest choose by their leaning. Kept apart from the communist collapse in
`docs/CIVIL_WAR_NOTES.md`.

## 7. Steady As She Goes and Kick Out Your Brother (placeholder focuses)

The author: both "won't stick around"; "which character is leading decides who comes out on top". **Proposal:** one
focus, "The Prince's Settlement" (name the author's), available at Royal Authority 75 in the Balance of Estates; when
it completes, whoever leads the Court takes the throne's path: Roland's (a monarchist Rouental, diplomacy) or
Serelle's (Roland abdicates or is set aside, an authoritarian Rouental, the army). The two current paths' focuses then
go, and their branches become the two halves of that one.

## 8. The Third Estate's champion (to be named)

The name is the author's. Two shapes the character could take (`docs/ROUENTAL_ESTATES.md` asks whether the reformer and
the secret communist are one person):
- **One person, two faces (recommended):** a reformer in public, who leads the Polite path if the reforms are kept and
  the communist path if they are broken. One portrait, one name, and the broken promise becomes their turn.
- **Two people:** a reformer for the Polite path, and a hidden communist who appears only when the reforms are broken.
  More to write, and the communist's reveal can be a superevent.

## What the author would choose

1. The levies: A, B or C (§ 1), and how harsh.
2. Loyalty: drift or not (§ 2).
3. Governors as characters or not (§ 3), and their names.
4. The zones' effects (§ 5a): take, change or strike each row.
5. Royal Authority as a gate or as modifiers (§ 5b).
6. The breaking's line and timing (§ 5e).
7. The Prince's Settlement in place of the two placeholder paths (§ 7).
8. One champion or two (§ 8), and the name.
