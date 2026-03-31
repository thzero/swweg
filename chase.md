# SWEG: CHASE & NETRUNNING IN THE WEG D6 SYSTEM

---

## PART ZERO: WEG D6 PRIMER (BRIEF)

If you know the system, skip this. If you're fuzzy, here's the core:

**Dice Pools:** Skills and attributes are rated as **XD+Y** (e.g., 3D+2 means roll 3 six-sided dice and add 2 to the total). Higher is better.

**Wild Die:** One die in every pool is designated the **Wild Die** (use a different color).
- **Wild Die rolls 6:** Explode — roll it again and add. Keep exploding on 6s.
- **Wild Die rolls 1:** Remove the highest non-wild die from the total. If the wild die then rolls 1 again, a **Complication** occurs (GM's call — something goes wrong beyond just failing).

**Difficulty Numbers:**

| Difficulty | Number |
| :--- | :--- |
| Very Easy | 5 |
| Easy | 10 |
| Moderate | 15 |
| Difficult | 20 |
| Very Difficult | 25 |
| Heroic | 30 |
| Legendary | 35+ |

**Opposed Rolls:** Both parties roll; higher total wins. Ties go to the reactor (the character being acted on) — defender wins ties.

**Multiple Actions:** Declare all actions before rolling. Each action after the first adds **−1D** to all dice pools that round (minimum 1D on any roll).

**Scale:** WEG uses a Scale system. Standard human = Scale 0. Speeders/ground vehicles = Scale 2. Starfighters = Scale 4. Capital ships = Scale 10. When scales differ, the smaller scale adds **+3D per Scale difference** to their Damage but the larger scale adds **+3D per Scale difference** to their Strength/Body roll.

---

## PART ONE: CHASE RULES (WEG D6)

### 1. THE RANGE BAND TRACK

Same five-position linear track as APEX:

```
[CAUGHT] ← Close ← Near ← Far ← Distant ← [ESCAPED]
```

| Band | Situation |
| :--- | :--- |
| **Close** | Grapple or melee possible. At Close range in vehicles, ramming is easy. |
| **Near** | All attacks possible. Melee requires a sprint action. |
| **Far** | Ranged attacks at +5 difficulty. No melee. |
| **Distant** | Ranged attacks at +10 difficulty. Pursuer must sprint to close. |
| **Escaped** | Out of sight/sensor range. Chase over — quarry wins. |

Chases typically start at **Near or Far**.

---

### 2. CHASE MAPS (NODE-BASED)

For complex chases, use a hand-drawn node map. Nodes are locations; paths connect them. Node types:

| Node Type | Rule |
| :--- | :--- |
| **Normal** | No special effect. |
| **Dead End** | Must reverse next round (costs a Chase Roll action, no forward movement). |
| **Escape Point** | Quarry reaching this node and winning a Chase Roll here escapes the chase. |
| **Capture Point** | Pursuer reaching this node while quarry is here ends the chase — pursuer wins. |
| **Shortcut ★** | Roll at higher difficulty for a big band gain on success; major setback on failure. |
| **Hazard Zone** | All Chase Rolls in this node are at +5 difficulty. |

**Range between nodes:** Count nodes apart along the shortest path. 0 apart = Close, 1 = Near, 2 = Far, 3 = Distant, 4+ = Escaped.

On a Chase Roll win, the winning side moves **1 node**. Win by 10+, move **2 nodes**.

---

### 3. CHASE ROUNDS (WEG D6)

**Step 1 — Obstacle Phase**
The GM places or rolls an obstacle (see tables below). Each participant must resolve it before their Chase Roll or accept the failure consequence.

**Step 2 — Chase Roll**
All participants roll their **Chase Skill** (see Chase Skills below). Compare quarry total vs. lead pursuer total:
- **Quarry wins:** Band shifts one step toward Escaped.
- **Pursuer wins:** Band shifts one step toward Caught.
- **Tie:** No change. Defender wins ties.
- **Win by 10+:** Shift *two* bands instead of one.

**Step 3 — Actions**
After the Chase Roll, each participant may declare **1 action** (attack, use a gadget, throw an obstacle, etc.). Remember: if the Chase Roll and an action are declared in the same round, both suffer **−1D** (multiple action penalty).

**Step 4 — Chase Event (optional)**
If the Wild Die rolled a 1 on any Chase Roll this round, roll on the Chase Event Table (Part One, Section 6).

---

### 4. CHASE SKILLS (WEG D6)

| Chase Type | Primary Skill | Alternate Skill |
| :--- | :--- | :--- |
| **Foot Chase** | Dexterity (running) | Acrobatics (rooftops, obstacles) |
| **Ground Vehicle** | Vehicle Operation or Repulsorlift Operation | Streetwise (shortcuts) |
| **Aircraft** | Repulsorlift Operation or Starfighter Piloting | Sensors / Navigation |
| **Watercraft** | Powerboat Operation or Sailing | Strength (small muscle-powered craft) |
| **Spacecraft** | Space Transports or Starfighter Piloting | Astrogation (sensor-guided intercept) |
| **Net (Cyberspace)** | Computer Use / Programming & Repair | Security (bypass without hacking) |

> **Mixed chases:** A vehicle vs. a foot character — vehicle automatically wins Chase Rolls unless environment heavily favors the runner (tight alley, indoor corridors). GM may apply +10 difficulty to vehicle rolls in those environments.

> **Fatigue (Foot Chases):** After every 3 rounds of a foot chase, roll Stamina vs. Easy (10). Failure: the character is Exhausted — they lose all ties on Chase Rolls until they rest 1 round.

---

### 5. ENDING THE CHASE

| Condition | Result |
| :--- | :--- |
| Band reaches **Escaped** | Quarry escapes. Chase over. |
| Band reaches **Close** | Pursuer may attempt Grapple or melee attack as their action. If it hits, chase ends. |
| Quarry **Incapacitated / Destroyed** | Chase over — pursuer wins. |
| Quarry ducks into **concealment** | Opposed Sneak vs. Search/Perception. Quarry wins = Escaped. |
| Pursuer gives up | Chase over. Quarry escapes. |

**Multi-pursuer chases:** Use the fastest/best-rolling pursuer as lead. Other pursuers may **Assist** — each rolls their Chase Skill vs. Easy (10). Success gives the lead **+1D** to their Chase Roll this round (maximum +3D bonus from assists regardless of number of helpers).

---

### 6. OBSTACLE TABLES (WEG D6)

All obstacles use WEG difficulty numbers. **★ Shortcut** obstacles are optional risks — the character declares the shortcut attempt before rolling.

#### URBAN (Streets, Alleys, Markets)

| 1d8 | Obstacle | Resolution Skill | Difficulty | Failure Cost |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Dense Crowd | Dexterity or Con | Moderate (15) | Lose tie-breaker; 1 round delay |
| 2 | Market Stalls / Clutter | Acrobatics or Dexterity | Easy (10) | Fall Prone; lose 1 band |
| 3 | Fence or Low Wall | Climbing or Athletics | Easy (10) | Lose tie-breaker |
| 4 | Moving Traffic | Dexterity or Dodge | Difficult (20) | 3D damage (vehicle collision); Prone |
| 5 | Locked Door / Gate | Lift (break) or Security | Moderate (15) | Lose 1 band |
| 6 | Narrow Alley | Dexterity | Easy (10) | Lose tie-breaker; large characters +5 difficulty |
| 7 | Slippery Surface | Dexterity | Moderate (15) | Prone; lose tie-breaker |
| 8 | **Shortcut ★** — Rooftop Jump | Acrobatics | Difficult (20) | Fall (damage by height); lose 1 band |

#### ROOFTOP

| 1d8 | Obstacle | Resolution Skill | Difficulty | Failure Cost |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Small Gap | Acrobatics | Easy (10) | Prone |
| 2 | Large Gap ★ | Acrobatics | Difficult (20) | Fall |
| 3 | Ventilation / Clutter | Acrobatics or Dexterity | Easy (10) | −1D to Chase Roll this round |
| 4 | Wet / Sloped Roof | Dexterity | Moderate (15) | Prone; lose tie-breaker |
| 5 | Locked Rooftop Door | Lift or Security | Moderate (15) | Lose 1 band |
| 6 | Clotheslines / Wires | Acrobatics | Easy (10) | Entangled; lose tie-breaker |
| 7 | Collapsing Section | Dexterity | Moderate (15) | 2D damage; Prone |
| 8 | **Shortcut ★** — Zip Line / Fire Escape | Climbing or Acrobatics | Moderate (15) | Fall 1 floor (2D damage); Prone |

#### WILDERNESS

| 1d8 | Obstacle | Resolution Skill | Difficulty | Failure Cost |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Dense Undergrowth | Athletics or Survival | Moderate (15) | Move halved; lose tie-breaker |
| 2 | Stream / River | Swimming | Easy (10)–Difficult (20) by depth | Fatigue; lose 1 band |
| 3 | Rocky Ground | Dexterity | Easy (10) | Prone |
| 4 | Fallen Tree | Athletics or Acrobatics | Easy (10) | Lose tie-breaker |
| 5 | Bog / Mud | Strength or Stamina | Moderate (15) | Fatigue; lose tie-breaker |
| 6 | Steep Embankment | Climbing | Moderate (15) | Slide down; lose 1 band |
| 7 | Animal Hazard | Dexterity or Perception | Moderate (15) | 2D damage; Fatigue |
| 8 | **Shortcut ★** — Cliff Scramble | Climbing | Difficult (20) | Fall; major band loss |

#### INDOOR

| 1d8 | Obstacle | Resolution Skill | Difficulty | Failure Cost |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Locked Door | Lift or Security | Moderate (15) | Lose 1 band |
| 2 | Debris / Furniture | Acrobatics or Dexterity | Easy (10) | Prone; lose tie-breaker |
| 3 | Narrow Corridor | Dexterity | Easy (10) | −1D to Chase Roll |
| 4 | Stairs | Athletics | Easy (10) | −1D to Chase Roll |
| 5 | Security Door / Bulkhead | Security or Technical | Difficult (20) | Lose 1 band |
| 6 | Crowded Room | Dexterity or Con | Moderate (15) | Lose tie-breaker; Fatigue |
| 7 | Broken / Hazardous Floor | Dexterity | Moderate (15) | 2D damage; Prone |
| 8 | **Shortcut ★** — Drop Through Hatch | Acrobatics | Moderate (15) | 3D damage; Prone |

#### AQUATIC

| 1d8 | Obstacle | Resolution Skill | Difficulty | Failure Cost |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Chest-Deep Water | Strength or Swimming | Moderate (15) | Fatigue; lose tie-breaker |
| 2 | Floating Debris | Acrobatics or Dexterity | Easy (10) | Prone (in water); lose 1 band |
| 3 | Strong Current | Strength or Stamina | Difficult (20) | Swept 1 band; Fatigue |
| 4 | Submerged Obstacle | Perception or Dexterity | Moderate (15) | Prone; lose tie-breaker |
| 5 | Dock / Pier Gap | Acrobatics | Easy (10) | Fall into water; lose 1 band |
| 6 | Locked Sluice Gate | Lift or Technical | Moderate (15) | Lose 1 band |
| 7 | Underwater Passage ★ | Swimming + Stamina | Difficult (20) | Drowning; lose 1 band |
| 8 | **Shortcut ★** — Rope Swing / Crane | Athletics or Acrobatics | Moderate (15) | Fall into water; Prone |

---

### 7. CHASE EVENT TABLE
Roll **1d10** when the Wild Die shows 1 on any chase roll.

| 1d10 | Event |
| :--- | :--- |
| 1 | **Innocent in the Way.** Roll Perception + Willpower vs. Moderate (15). Fail = harm them (Complication) or brake (lose tie-breaker). |
| 2 | **Terrain Shift.** Environment worsens. All obstacle rolls +5 difficulty for 2 rounds. |
| 3 | **Reinforcements.** A second pursuer or ally enters at Far band. |
| 4 | **Shortcut Revealed.** Any character may attempt the ★ shortcut this round. |
| 5 | **Quarry Doubles Back.** Band shifts one step toward Close immediately. Quarry may attack this round without multi-action penalty. |
| 6 | **Weapon Drawn.** Combat overlaps the chase — everyone may attack this round in addition to their Chase Roll (multi-action penalty applies). |
| 7 | **Crowd Closes In.** All Chase Rolls this round at +5 difficulty. |
| 8 | **Environmental Hazard.** All participants roll Stamina or Dexterity vs. Moderate (15) or take 2D damage. |
| 9 | **Quarry Hides.** Opposed Sneak vs. Search/Perception. Quarry wins = Escaped. |
| 10 | **Luck Moment.** GM grants the PCs one free band shift this round. |

---

## PART TWO: VEHICLE CHASES (WEG D6)

All vehicle chases use the same chase framework above. This section adds vehicle-specific rules and obstacle tables.

> **Scale reminder:** When vehicle combat occurs during a chase, apply WEG Scale rules. A starfighter shooting at a human uses Scale differences to adjust damage and defense pools.

---

### 1. GROUND VEHICLE CHASES

Car chases, motorcycle pursuits, truck convoys, off-road runs.

**WEG Skills:** Vehicle Operation (ground), Repulsorlift Operation, or equivalent.

**Special Rules:**

- **Ramming:** Instead of a Chase Roll, attempt a Ram. Roll Vehicle Operation vs. the target's Vehicle Operation (opposed). Success: both vehicles take **Damage = Body Strength of ramming vehicle** vs. target's Body Strength. Band shifts one step toward Close regardless of result.
- **Passenger Actions:** Passengers may act freely while driver rolls Chase. Both suffer multi-action penalties only if the *same character* is doing both.
- **Vehicle Damage:** Vehicles use Body Strength to resist damage. Damage results:
  - **Stunned:** −1D to all vehicle skill rolls for 1 round.
  - **Lightly Damaged:** −1D to vehicle skill rolls until repaired.
  - **Heavily Damaged:** −2D; Move reduced by half.
  - **Severely Damaged:** −3D; barely mobile.
  - **Destroyed:** Vehicle stops. Chase ends.

#### GROUND VEHICLE OBSTACLE TABLE (WEG D6)

| 1d8 | Obstacle | Resolution | Difficulty | Failure Cost |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Heavy Traffic | Vehicle Op or Streetwise | Moderate (15) | Lose tie-breaker; 1 round delay |
| 2 | Intersection / Red Light | Vehicle Op | Easy (10) | Lose 1 band; risk of collision (Dexterity vs. Easy or take Stunned damage) |
| 3 | Road Debris / Spike Strip | Vehicle Op | Moderate (15) | Blowout — +5 difficulty to all Vehicle Op rolls for rest of chase |
| 4 | Narrow Alley / Underpass | Vehicle Op | Easy (10) | Large vehicle blocked; lose 1 band or find alternate route |
| 5 | Pedestrian Crowd | Vehicle Op or Con (horn) | Moderate (15) | Moral choice: plow through (Complication) or brake (lose 1 band) |
| 6 | Police Roadblock | Streetwise or Vehicle Op | Difficult (20) | Chase converts to foot chase or combat |
| 7 | Off-Road Terrain | Vehicle Op | Moderate (15) | Lightly Damaged; lose tie-breaker |
| 8 | **Shortcut ★** — Through Building | Vehicle Op | Difficult (20) | Heavily Damaged; lose 1 band; passengers Stunned |

---

### 2. AERIAL VEHICLE CHASES

Helicopter dogfights, fighter scrambles, dropship runs, atmospheric gunships.

**WEG Skills:** Repulsorlift Op (atmosphere), Starfighter Piloting (high-speed aircraft), or equivalent.

**Special Rules:**

- **Altitude:** Track relative altitude informally. Higher altitude = **+1D** to Chase Roll when diving on lower target. Gaining altitude costs an extra 5 from your Chase Roll total (net win reduced — you spent speed climbing).
- **Weapons:** Onboard weapons are Actions (multi-action penalty applies). Attack difficulty = target's Piloting skill total (opposed) or a fixed Difficulty based on current band (Near = 15, Far = 20, Distant = 25).
- **Stall / Spin:** If the Wild Die rolls 1 on a Chase Roll AND the result fails, the aircraft enters a Spin. Make an immediate Piloting roll vs. Difficult (20). Failure: Lightly Damaged + lose 1 band toward Caught.

#### AERIAL OBSTACLE TABLE (WEG D6)

| 1d8 | Obstacle | Resolution | Difficulty | Failure Cost |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Turbulence / Wind Shear | Piloting | Moderate (15) | Lose tie-breaker; passengers roll Stamina vs. Easy or Stunned |
| 2 | Urban Airspace / Buildings | Piloting | Moderate (15) | Lightly Damaged; +5 difficulty to next roll |
| 3 | SAM / Anti-Air Fire | Dodge (Dexterity) | Difficult (20) | 6D damage |
| 4 | Radar Lock / Missile Warning | Sensors or Piloting | Difficult (20) | Missile hits — 8D damage; lose 1 band |
| 5 | Fog / Cloud Bank | Sensors or Navigation | Moderate (15) | Lose visual; lose 1 band; sensor-only navigation |
| 6 | Scrambled Intercept / No-Fly Zone | Navigation or Willpower | Moderate (15) | Intercept fighters enter chase at Far band |
| 7 | Engine Trouble | Repulsorlift Repair | Moderate (15) | −1D to all Piloting rolls for rest of chase until fixed |
| 8 | **Shortcut ★** — Canyon Run / Treetop Level | Piloting | Heroic (30) | 8D damage; lose 1 band; roll Stamina vs. Difficult or incapacitated |

---

### 3. WATERCRAFT CHASES

Speedboat pursuits, harbor escapes, submarine stalking.

**WEG Skills:** Powerboat Operation, Sailing, or equivalent.

**Special Rules:**

- **Shallow Water:** Large vessels can't enter Shallow nodes. A small craft quarry in shallow water forces large pursuer vessels to halt (Escaped unless they have smaller craft).
- **Wake Wash:** A large vessel deliberately cutting across a small craft's path: small craft pilot rolls Piloting vs. Easy (10) or loses tie-breaker this round.
- **Boarding:** At Close range, instead of attacking, attempt boarding. Opposed Athletics or Dexterity vs. Moderate (15). Success = boarding, chase ends, combat starts.

#### WATERCRAFT OBSTACLE TABLE (WEG D6)

| 1d8 | Obstacle | Resolution | Difficulty | Failure Cost |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Heavy Chop / Storm Waves | Piloting or Strength | Moderate (15) | Fatigue; lose tie-breaker |
| 2 | Shipping Traffic | Piloting or Navigation | Moderate (15) | Lose 1 band; risk of collision (Lightly Damaged) |
| 3 | Harbor Shallows / Sandbars | Perception or Navigation | Moderate (15) | Run aground — lose 1 band; Lightly Damaged; Technical roll to free |
| 4 | Debris Field | Piloting | Easy (10) | Lightly Damaged; lose tie-breaker |
| 5 | Dock / Pier Obstacle | Piloting | Moderate (15) | Lightly Damaged; crew Stunned |
| 6 | Coast Guard / Harbor Patrol | Navigation or Con | Difficult (20) | Boarding action begins; 1 round stall |
| 7 | Fog Bank | Perception | Moderate (15) | Lose visual; lose 1 band; navigation by instruments |
| 8 | **Shortcut ★** — River Rapids / Waterfall | Piloting | Very Difficult (25) | Heavily Damaged; crew roll Dexterity vs. Moderate or overboard |

---

### 4. SPACESHIP CHASES

These feel most at home in WEG Star Wars — the TIE fighter on your tail, the Falcon threading an asteroid field.

**WEG Skills:** Space Transports, Starfighter Piloting, Capital Ship Piloting (as appropriate).

**Special Rules:**

- **Drive Rating:** Ship's maneuverability rating adds **+1D per rating point** to Chase Rolls. Use the vessel's **Maneuverability** stat if available, or assign a rating 0–3 (0 = freighter, 3 = interceptor).
- **Sensor Lock:** Instead of a Chase Roll, spend the round acquiring a lock — roll Sensors vs. Moderate (15). Success grants **+1D** to all Chase Rolls and attack rolls against that target until the target breaks lock (Sensors vs. Difficult to break, as an action).
- **Silent Running:** Quarry shuts down non-essential systems. Automatically loses 1 band (momentum). Pursuer must roll Sensors vs. Difficult (20) or the quarry is Escaped.
- **Weapons Fire:** Gunners use ship weapons as actions each round (multi-action penalty if the pilot also fires). Attack difficulty = standard WEG rules by range band.
- **Running Battle:** At Close range, both sides fire freely each round AND roll Chase (multi-action penalty applies to pilot doing both). At Near/Far, firing costs the Chase action unless a dedicated gunner handles weapons.

#### SPACESHIP TACTICAL SITUATION TABLE (WEG D6)

| 1d8 | Situation | Resolution | Difficulty | Effect |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Missile Launch | Piloting (evasive burn) | Difficult (20) | 8D damage on hit; lose 1 band |
| 2 | Asteroid / Debris Field | Piloting | Moderate (15) | 3D damage; +5 difficulty all rolls while in field (1d4 rounds) |
| 3 | Gravity Well | Astrogation | Moderate (15) | Lose 1 band; Technical roll or additional structural damage |
| 4 | Sensor Jamming | Sensors or Dexterity | Moderate (15) | All Chase Rolls +5 difficulty for 2 rounds |
| 5 | Point Defense Fire | Starship Shields or Dodge | Difficult (20) | 6D damage; lose tie-breaker |
| 6 | Interdiction Field | Sensors or Astrogation | Difficult (20) | Maneuverability reduced by 1 for rest of chase |
| 7 | Debris Cloud / Sensor Ghost | Sensors | Moderate (15) | Quarry may attempt Silent Running at no band cost |
| 8 | **Shortcut ★** — Slingshot Burn | Piloting + Astrogation (2-roll team action) | Very Difficult (25) each | Success: gain 2 bands; Failure: 8D damage; engines offline 1d4 rounds |

#### RUNNING SPACESHIP BATTLE — QUICK REFERENCE

| Situation | Rule |
| :--- | :--- |
| Both sides at Close | Both fire freely AND roll Chase (multi-action penalty if same character does both). |
| One side at Near or Far | Firing is an action — pilot must declare (shoot or Chase Roll, not both, unless dedicated gunner). |
| Hull Destroyed result | Vessel disabled or destroyed per WEG vehicle damage rules. |
| Crew Incapacitated | Ship flies on last heading — GM determines fate. |

---

## PART THREE: NETRUNNING (WEG D6)

*Cyberpunk hacking using the WEG D6 chase framework.*

The Net is system architecture made visible. The Netrunner jacks in and races through nodes toward a target while ICE programs hunt them. Uses the **Node-based Chase Map** with Computer Use / Programming & Repair as the primary chase skill.

---

### 1. THE NET AS A CHASE MAP

Same node structure as APEX SF-VI. Net Node types:

| Node Type | Description |
| :--- | :--- |
| **Access Point** | Entry node. Chase begins here. |
| **ICE Node** | Defensive program guards passage. Resolve as obstacle before moving through. |
| **Black ICE Node** | Lethal program. Failure deals real physical damage to the runner's body. |
| **Data Cache** | Target node. Spend 1 action here to extract data. |
| **Security Console** | Spend 1 action here for one free system action (open door, kill cameras, etc.). |
| **Honeypot** | Looks like a Cache. Actually a trap — triggers Trace and spawns 1 ICE. |
| **Core** | Deepest, highest-value target. Always has Black ICE. |
| **Exit Point** | Clean jack-out. Jacking out here clears all Trace. |

**GM Guidance — System Size:**
- Personal device: 4–6 nodes. Small business: 6–8 nodes. Corporate: 8–12 nodes. Military: 12–16 nodes. Megacorp Core: 16+ nodes.

---

### 2. NETRUNNING CHASE ROUNDS (WEG D6)

**Step 1 — ICE Phase**
If any ICE is **Active**, it rolls its own Chase Roll (use its **ICE Dice Code** — see ratings below). Higher result shifts 1 band toward Caught. Win by 10+, shift 2 bands.

**Step 2 — Runner Chase Roll**
Runner rolls **Computer Use** (or Programming & Repair). Compare vs. ICE (opposed) or vs. the system's **Passive Difficulty** if no ICE is active.

**Step 3 — Runner Action**
One action after the Chase Roll (multi-action penalty applies if combined with Chase Roll in same round):
- **Extract Data:** At a Cache, extract contents.
- **Spike ICE:** Roll Computer Use vs. ICE Defense Difficulty. Success: reduce ICE Dice Code by 1D.
- **Disable ICE:** Roll Computer Use vs. ICE Defense Difficulty +5. Success: ICE goes offline for the run.
- **Jack Out:** See Jacking Out below.

**Step 4 — Trace Check**
If runner has **3+ Trace Points**, roll at end of round (see Trace section).

---

### 3. ICE (WEG D6)

**ICE Ratings:**

| ICE Tier | Dice Code | Defense Difficulty | Type |
| :--- | :--- | :--- | :--- |
| **Script Kiddie** | 2D | Easy (10) | White |
| **Corporate Standard** | 3D | Moderate (15) | White |
| **Military Grade** | 4D | Difficult (20) | White or Black |
| **Megacorp Black** | 5D | Very Difficult (25) | Black |
| **Government Core** | 6D | Heroic (30) | Black |

**Activating ICE:** ICE starts Passive. Activates when:
- Runner fails an obstacle roll at an ICE Node.
- Runner trips a Honeypot.
- Runner's Trace Points reach 3+.
- GM manually triggers it (security operators watching).

**White ICE (when it catches the runner — band reaches Caught):**
- **Dump:** Runner forcibly ejected. No data extracted. Trace remains.
- **Lock:** Cannot re-enter this system for 24 real hours without a new access point.

**Black ICE (when it catches the runner OR on obstacle failure at a Black ICE Node):**

| Black ICE Tier | Damage on Catch | Damage on Obstacle Failure |
| :--- | :--- | :--- |
| Military Grade | 4D | 2D |
| Megacorp Black | 6D | 4D |
| Government Core | 8D | 6D |

> **Physical armor** provides no protection against Black ICE damage. A neural shielding implant reduces damage by **1D per implant tier**.

**Flatline:** If Black ICE damage incapacitates the runner while jacked in, they make an immediate **Stamina roll vs. Very Difficult (25)**. Failure = braindeath — the character is permanently dead, not merely incapacitated.

---

### 4. TRACE (WEG D6)

Trace accumulates as the runner disrupts the system. At 3+ Trace Points, the system's operators are closing in on the runner's physical location.

**Gaining Trace Points:**

| Action | Trace Points |
| :--- | :--- |
| Failing any obstacle roll | +1 |
| Triggering a Honeypot | +2 |
| Disabling White ICE | +1 |
| Disabling Black ICE | +2 |
| Extracting Data (per cache) | +1 |
| Being Dumped | +3 |

**Trace Resolution:** At end of each round with 3+ Trace Points, roll **1d6 + Trace Points**:

| Result | Effect |
| :--- | :--- |
| 1–5 | Trace in progress — no effect yet. |
| 6–8 | **Located:** Security teams dispatched. Arrive in 1d6 minutes real-world. |
| 9–11 | **Locked Out:** Dumped AND locked from all access points in this system permanently. |
| 12+ | **Full Burn:** Dumped, locked out, AND deck fried — all programs lost; deck needs full replacement. |

**Clearing Trace:** Clean Jack-Out from an Exit Node clears all Trace. Forced or Emergency Jack-Out clears none.

---

### 5. JACKING OUT (WEG D6)

**Clean Jack-Out (Exit Node):** Free action. Safe exit. All Trace cleared. Data retained.

**Emergency Jack-Out (any node):** Standard action (multi-action penalty if combined with anything else). Trace NOT cleared. If active ICE is at Near or closer, it gets one free attack roll (ICE Dice Code vs. runner's Dexterity as difficulty). On hit, apply White or Black ICE effect.

**Forced Jack-Out (by ICE or system):** Same as Emergency but runner also takes **1D Stun damage** from neurological shock.

---

### 6. PROGRAMS (WEG D6)

Each program is usable **once per run** unless noted. Deck Capacity: Standard = 4 programs, Military-grade deck = 8 programs.

| Program | Effect |
| :--- | :--- |
| **Spike** | Attack: Roll Computer Use vs. ICE Defense Difficulty. Success: reduce ICE Dice Code by 1D. |
| **Stealth** | Once per run: add +2D to one Chase Roll. Does not generate Trace. |
| **Armor** | Passive: Reduce all Black ICE damage by 1D (stacks with neural shielding). |
| **Spoof** | Remove 2 Trace Points immediately. |
| **Backdoor** | Skip one ICE Node entirely — move through without triggering it. Once per run. |
| **Worm** | Plant at a Cache or Console. Triggers a chosen effect on a timer (up to 1 hour). |
| **Nuke** | Destroys target ICE regardless of tier. Adds +3 Trace Points. |
| **Ghost** | After being Dumped: re-enter at Access Point with Trace Points halved (round down). Once per session. |

---

### 7. SYSTEM SECURITY RATINGS (WEG D6)

When no ICE is active, runner rolls against the system's passive difficulty each round.

| System | Passive Difficulty | ICE Tier | Notes |
| :--- | :--- | :--- | :--- |
| **Personal Device / Home Net** | Easy (10) | Script Kiddie | Usually no Black ICE. |
| **Small Business / Gang Net** | Moderate (15) | Corporate Standard | 1–2 White ICE nodes. |
| **Corporate Mid-Tier** | Moderate (15) | Corporate–Military | 2–3 ICE; 1 Black ICE near Core. |
| **Military Installation** | Difficult (20) | Military Grade | 3–4 ICE; 2 Black ICE. |
| **Megacorporation Core** | Very Difficult (25) | Megacorp Black | 4–6 ICE; 2–3 Black ICE; Honeypots. |
| **Government Black Site** | Heroic (30) | Government Core | Maximum ICE; Flatline-capable; active operators monitoring. |

---

### 8. NET OBSTACLE TABLE (WEG D6)

Roll **1d8** each round when entering a new node.

| 1d8 | Obstacle | Resolution | Difficulty | Failure Cost |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Firewall Layer | Computer Use or Security | Moderate (15) | +1 Trace; lose tie-breaker |
| 2 | Encryption Wall | Computer Use | Difficult (20) | Lose 1 band; +1 Trace |
| 3 | Tripwire (silent alarm) | Perception + Computer Use | Moderate (15) | +2 Trace (alarm tripped silently) |
| 4 | Data Maze | Computer Use or Streetwise (net lore) | Moderate (15) | Lose 1 band (wrong turn) |
| 5 | Watchdog Daemon | Computer Use vs. ICE Dice Code | Moderate (15) | Watchdog activates as White ICE |
| 6 | System Lockdown (rolling) | Computer Use or Technical | Difficult (20) | Node seals; lose 1 band; this node is +5 difficulty next visit |
| 7 | Honeypot | Perception vs. Difficult (20) to spot | — | If missed: +2 Trace; ICE activates |
| 8 | **Shortcut ★** — Zero-Day Exploit | Computer Use | Very Difficult (25) | +3 Trace; active ICE upgrades 1 tier (gains +1D) |

---

## APPENDIX: DIFFICULTY CONVERSION TABLE

For converting between APEX Thresholds and WEG D6 Difficulties at a glance:

| APEX Threshold | WEG D6 Difficulty |
| :--- | :--- |
| Average (2) | Easy (10) |
| Moderate (3) | Moderate (15) |
| Difficult (5) | Difficult (20) |
| Formidable (7) | Very Difficult (25) |
| Legendary (9) | Heroic (30–35) |

## APPENDIX: SKILL CONVERSION TABLE

| APEX Skill | WEG D6 Equivalent |
| :--- | :--- |
| Athletics | Lifting, Running, Swimming, Climbing |
| Acrobatics | Acrobatics |
| Driving | Vehicle Operation (ground) / Repulsorlift Op |
| Piloting | Space Transports / Starfighter Piloting |
| Navigation | Astrogation / Navigation |
| Hacking | Computer Use / Programming & Repair |
| Electronics | Electronics |
| Engineering | Repulsorlift Repair / Starship Repair |
| Persuasion | Persuasion |
| Deception | Con |
| Intimidation | Intimidation |
| Notice | Perception |
| Stealth | Sneak |
| Endurance | Stamina |
| First Aid | First Aid |
| Willpower | Willpower / Command |
| Streetwise | Streetwise |
