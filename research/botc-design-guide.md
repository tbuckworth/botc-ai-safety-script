# Blood on the Clocktower: Game Design Reference

A comprehensive reference document for designing custom BotC scripts, with particular application to AI-safety-themed script design.

---

## A. Game Mechanics Overview

### Day/Night Cycle

Blood on the Clocktower (BotC) follows a repeating **Night --> Day** cycle:

1. **Night Phase**: Players close their eyes. The Storyteller wakes players individually (or in small groups) in a fixed night order. Characters use abilities: gaining information, protecting, killing, poisoning, etc. The Demon typically kills one player per night (except Night 1 in most editions).
2. **Day Phase**: Players open their eyes. The Storyteller announces who died during the night (if anyone). Players discuss, share information (truthfully or not), argue, and form theories. Eventually, players may **nominate** others for execution.

### Nominations, Voting, and Executions

- Any living player may **nominate** another player (living or dead) for execution. Each player may only nominate once per day.
- After a nomination, all players (living AND dead) may vote. Dead players have only **one ghost vote** to use for the entire game -- once spent, they cannot vote again.
- A nomination succeeds if it receives votes from at least **50% of living players** (rounded up) AND receives more votes than any prior nomination that day.
- At most **one player is executed per day** -- the player with the most votes above the threshold. The town may also choose to execute no one.
- An executed player **dies** and their character is typically revealed to NO one (they remain secret).

### Win Conditions

- **Good wins** when the **Demon dies** (by execution, Slayer ability, or other means). The game ends immediately.
- **Evil wins** when only **2 players remain alive** (since the Demon is one of them, good can no longer achieve majority to execute). Some Demons also have alternate win conditions.
- Dead players remain in the game: they can talk, argue, and use their single ghost vote. They simply cannot nominate.

### The Storyteller

The Storyteller is a **non-player facilitator** -- not on either team. They:

- Set up the game (choose characters, assign them to players)
- Manage the **Grimoire** (a physical or digital book tracking all characters, statuses, and reminders)
- Wake players at night in the correct order and facilitate their abilities
- Provide information to characters (and can provide **false** information to drunk/poisoned characters)
- Make judgment calls on edge cases and use balancing levers (choosing demon bluffs, deciding who the Drunk thinks they are, etc.)
- Announce deaths and manage the day phase

The Storyteller does NOT play to win -- they play to create the most interesting, dramatic, and balanced game possible.

### Night Order

Characters act in a specific order each night, defined by the script. The general sequence is:

1. **Dusk**: Traveller abilities
2. **Early Night**: Neutralizers (Poisoner, Sailor) --> Protectors (Monk, Innkeeper) --> Minion abilities
3. **Midnight**: Demon kills
4. **Late Night**: Minion killers (Assassin, Godfather) --> Death reactions (Farmer, Ravenkeeper) --> Information characters (Empath, Oracle)
5. **End of Night**: Reaction/verification abilities (Mathematician, Spy)
6. **Dawn**: Observable effects revealed, deaths announced

The Demon's kill at night and the town's execution by day are the two most consequential decisions in the game. Night order ensures that abilities that modify the game state (poisoning, protection) resolve before abilities that read the game state (information gathering).

### Player Counts

BotC supports **5 to 20+ players** (plus Storyteller):

- **Teensyville** (5-6 players): Uses a smaller script pool (6 Townsfolk, 2 Outsiders, 2 Minions, 2 Demons = 12 characters total). Faster games, excellent for learning and rapid prototyping.
- **Standard play** (7-15 players): Uses the full script (13 Townsfolk, 4 Outsiders, 4 Minions, 4 Demons). Character counts in the bag scale with player count.
- **Large games** (16-20+ players): Add Traveller characters, which have simpler abilities and can join/leave mid-game.

### Setup Process

1. **Choose a script** (the set of characters available for the game).
2. **Determine character distribution** based on player count (see Section L).
3. **Select specific characters** from the script to fill each slot. Put character tokens in a bag.
4. The Storyteller privately decides which 3 characters NOT on the script will serve as **Demon bluffs** -- characters the Demon is told about on Night 1 that no one actually has, giving the Demon safe claims.
5. Players draw tokens from the bag randomly.
6. **Night 1**: Minions learn who the Demon is. The Demon learns who the Minions are and receives 3 bluffs. Certain first-night-only characters (Washerwoman, Chef, etc.) receive their information.

---

## B. Character Types & Roles

### The Four Character Types

| Type | Alignment | Role in Game | Count on Script |
|------|-----------|-------------|-----------------|
| **Townsfolk** | Good | Information-gathering, protection, and special powers. The core of the good team's strategy. | 13 (standard) / 6 (Teensyville) |
| **Outsiders** | Good | Have abilities that **hinder** the good team. Being good-aligned but mechanically disadvantageous creates interesting tension. | 4 (standard) / 2 (Teensyville) |
| **Minions** | Evil | Support the Demon through deception, poisoning, manipulation, and disruption. Know who the Demon is. | 4 (standard) / 2 (Teensyville) |
| **Demons** | Evil | The primary antagonist. Kills at night. If the Demon dies, good wins. Know who the Minions are and receive bluffs. | 4 (standard) / 2 (Teensyville) |

Only ONE Demon is in play per game (in standard setups). The script lists multiple Demons so players cannot be certain which one is active.

### Trouble Brewing Characters (Beginner Script)

**Townsfolk (13):**

| Character | Ability |
|-----------|---------|
| **Washerwoman** | You start knowing that 1 of 2 players is a particular Townsfolk. |
| **Librarian** | You start knowing that 1 of 2 players is a particular Outsider (or that none are in play). |
| **Investigator** | You start knowing that 1 of 2 players is a particular Minion. |
| **Chef** | You start knowing how many pairs of evil players are neighbours. |
| **Empath** | Each night, you learn how many of your 2 alive neighbours are evil. |
| **Fortune Teller** | Each night, choose 2 players: you learn if either is the Demon. There is a good player that registers as the Demon to you. |
| **Undertaker** | Each night (after the first), you learn which character was executed today. |
| **Monk** | Each night (except the first), choose a player (not yourself): they are safe from the Demon tonight. |
| **Ravenkeeper** | If you die at night, you are woken to choose a player: you learn their character. |
| **Virgin** | The first time you are nominated, if the nominator is a Townsfolk, they are executed immediately. |
| **Slayer** | Once per game, during the day, publicly choose a player: if they are the Demon, they die. |
| **Soldier** | You are safe from the Demon. |
| **Mayor** | If only 3 players live and no one is executed, your team wins. If you die at night, another player might die instead. |

**Outsiders (4):**

| Character | Ability |
|-----------|---------|
| **Butler** | Each night, choose a player (not yourself): tomorrow, you may only vote if they are voting too. |
| **Drunk** | You do not know you are the Drunk. You think you are a Townsfolk, but your ability malfunctions. |
| **Recluse** | You might register as evil or as a Minion or Demon, even if dead. |
| **Saint** | If you are executed, your team loses. |

**Minions (4):**

| Character | Ability |
|-----------|---------|
| **Poisoner** | Each night, choose a player: they are poisoned tonight and tomorrow. |
| **Spy** | Each night, you see the Grimoire. You might register as good and as a Townsfolk or Outsider, even if dead. |
| **Scarlet Woman** | If there are 5 or more players alive and the Demon dies, you become the Demon. |
| **Baron** | There are extra Outsiders in play. [+2 Outsiders] |

**Demon (1):**

| Character | Ability |
|-----------|---------|
| **Imp** | Each night (except the first), choose a player: they die. If you kill yourself this way, a Minion becomes the Imp. |

### Bad Moon Rising Characters (Intermediate Script)

**Townsfolk (13):** Grandmother, Sailor, Chambermaid, Exorcist, Innkeeper, Gambler, Gossip, Courtier, Professor, Minstrel, Tea Lady, Pacifist, Fool

**Outsiders (4):** Goon, Lunatic, Tinker, Moonchild

**Minions (4):** Godfather, Devil's Advocate, Assassin, Mastermind

**Demons (4):** Zombuul, Pukka, Shabaloth, Po

Key character highlights:
- **Zombuul**: Appears to die when executed but is not truly dead; registers as dead. A subtle "hidden survivor" demon.
- **Pukka**: Kills the player poisoned the previous night (delayed kill). Poisoning creates persistent misinformation.
- **Shabaloth**: Kills two players per night, but one of its previous victims may be regurgitated (brought back).
- **Po**: Chooses no one to kill (night off), then kills 3 players the following night. Extreme feast-or-famine pattern.
- **Mastermind**: If the Demon dies by execution, the game continues. Good must execute the Mastermind too (or execute no one).
- **Assassin**: Once per game, choose a player at night: they die, even if protected.

### Sects & Violets Characters (Advanced Script)

**Townsfolk (13):** Clockmaker, Dreamer, Snake Charmer, Mathematician, Flowergirl, Town Crier, Oracle, Savant, Seamstress, Philosopher, Artist, Juggler, Sage

**Outsiders (4):** Mutant, Sweetheart, Barber, Klutz

**Minions (4):** Evil Twin, Witch, Cerenovus, Pit-Hag

**Demons (4):** Fang Gu, Vigormortis, No Dashii, Vortox

Key character highlights:
- **Vortox**: If the Vortox is in play, ALL Townsfolk information is wrong (horizontal misinformation). Detecting the Vortox is the core puzzle.
- **No Dashii**: The two Townsfolk nearest to the No Dashii are poisoned. Positional poisoning creates a wave of bad information.
- **Fang Gu**: If the Fang Gu kills an Outsider, the Outsider becomes the Fang Gu and the old Fang Gu dies. Demon-jumping mechanic.
- **Vigormortis**: Kills Minions' neighbours instead of the chosen target; dead Minions retain their abilities but poison one Townsfolk neighbour.
- **Pit-Hag**: Each night, chooses a player to change into a different character. Massive disruption and confusion.
- **Evil Twin**: The good team knows one of two players is the Evil Twin, but cannot execute the Evil Twin's good counterpart without losing.
- **Cerenovus**: Forces players into "madness" -- they must claim to be a specific character or face execution.

### Notable Experimental Characters

Experimental characters expand the design space significantly:

| Character | Type | Notable Mechanic |
|-----------|------|-----------------|
| **Lil' Monsta** | Demon | No player IS the Demon -- Minions take turns babysitting the Demon token. One extra Minion ability in play. |
| **Legion** | Demon | Most players ARE the Demon (or appear to be). Turns normal deduction on its head entirely. |
| **Riot** | Demon | Removes nominations; all players riot and execution happens through a different mechanism. Changes the day phase. |
| **Lleech** | Demon | Parasitically attached to a host -- if the host dies, the Lleech dies. But the host is poisoned. |
| **Kazali** | Demon | During setup, the Kazali chooses which players become Minions (and which Minion they become). |
| **Alchemist** | Townsfolk | Has a Minion ability, but is good. Creates fascinating bluffing dynamics. |
| **Lycanthrope** | Townsfolk | Each night, chooses a player: if good, they die and no one else can die tonight. Self-destructive protection. |
| **Magician** | Townsfolk | The Demon thinks you are a Minion; Minions think you are a Demon. Disrupts evil team coordination. |
| **Damsel** | Outsider | If a Minion guesses you are the Damsel, evil wins. You must hide your identity desperately. |
| **Summoner** | Minion | On Night 3, chooses a player to become the Demon (no Demon exists until then). Delayed evil threat. |
| **Marionette** | Minion | Does not know they are a Minion. Thinks they are a good character. One of the Demon's neighbours. |

**Fabled Characters** are special meta-characters used by the Storyteller for game balance, not put in the bag:
- **Djinn**: Adds a special rule to handle jinxes or create interesting interactions between two characters.
- **Spirit of Ivory**: Adds/removes an extra evil player to account for player count imbalances.
- **Sentinel**: Allows one additional Outsider (or fewer) to be added for balance reasons.
- **Fibbin**: Once per game, one piece of information given to a good player may be wrong. (For scripts lacking native misinformation.)
- **Duchess**: Provides an alternate information channel -- players visit the Duchess to learn alignment info.

---

## C. Official Scripts Analysis

### Trouble Brewing (Beginner)

**Theme**: Straightforward demon-hunt. "Who is the Imp?"

**Key characteristics:**
- Single Demon (Imp) with a clean "choose a player, they die" mechanic
- Misinformation comes primarily from the **Poisoner** (targeted poisoning) and the **Drunk** (one Townsfolk has no ability and gets false info)
- The **Spy** sees the entire Grimoire, providing evil with perfect information
- The **Scarlet Woman** provides demon succession, giving evil a safety net
- The **Baron** adds +2 Outsiders, obscuring the expected character distribution
- Information characters (Washerwoman, Librarian, Investigator, Chef) give strong first-night info
- Ongoing information (Empath, Fortune Teller, Undertaker) provides a steady stream of data

**Balance statistics:** Across 600+ recorded games, Trouble Brewing shows an approximately **1% margin** in win rate between good and evil -- essentially 50/50. This balance took the designer (Steven Medway) over 18 months of iterating. Early versions had good winning 70-80% of the time before evil was strengthened.

**Design lesson:** The script achieves balance not through mathematical symmetry but through qualitative tuning. The Poisoner's ability to invalidate any single piece of information creates enough doubt to keep evil competitive.

### Bad Moon Rising (Intermediate)

**Theme**: Death extravaganza. "Can good survive long enough to find the Demon?"

**Key characteristics:**
- **Multiple kills per night** are common (Shabaloth kills 2, Po can kill 3, Assassin adds an extra kill, Godfather can kill)
- Protection is essential: Innkeeper, Pacifist, Fool, Tea Lady, and Sailor all provide death-prevention
- The core tension shifts from "who is evil?" to "how do we stay alive?"
- Misinformation comes from the **Pukka** (delayed poisoning/killing) and **Lunatic** (a good player who believes they are the Demon)
- **Mastermind** means killing the Demon by execution may not end the game
- The **Gossip** creates a "public statement" mechanic -- if a Gossip's statement is true, someone dies
- Games tend to be shorter and more lethal

**Design lesson:** When the evil team is very noisy (lots of kills, lots of visible effects), games must be shorter. Good needs fewer nights to solve the puzzle when evil's footprint is obvious.

### Sects & Violets (Advanced)

**Theme**: Massive confusion. "Is ANYTHING I know actually true?"

**Key characteristics:**
- **Vortox** inverts ALL Townsfolk information (if Vortox is in play, every piece of Townsfolk info is wrong)
- **No Dashii** poisons two nearby Townsfolk (positional misinformation)
- **Pit-Hag** can change anyone's character mid-game, destroying assumptions
- **Cerenovus** forces "madness" -- players must publicly claim to be a character they are not, or face execution
- **Evil Twin** creates a publicly known evil/good pair where executing the good twin loses the game
- **Fang Gu** can jump to an Outsider, changing the Demon's identity mid-game
- Role-swapping, alignment confusion, and identity manipulation are central
- The **Philosopher** can become any Townsfolk, the **Snake Charmer** can become the Demon

**Design lesson:** When misinformation is pervasive and horizontal (affecting entire categories of information), the game shifts from deductive logic to social reading and trust-building. Players must decide whether to trust people, not just information.

---

## D. Script Design Principles (Community Consensus)

The following principles represent accumulated wisdom from the BotC design community, the game's creator Steven Medway, and experienced Storytellers.

### 1. Design from Demons Outward

**Start with the Demon(s), then choose Minions, then Outsiders, then Townsfolk.**

The Demon is the star of every game. It determines the pace (how many die per night), the type of threat (straightforward killing, poisoning, jumping, hiding), and the overall feel. Everything else is built to complement or counterbalance the Demon(s).

- Ask: "What is the core puzzle the Demon presents?"
- Then: "What Minions amplify or complement this puzzle?"
- Then: "What Outsiders create interesting doubt about the character distribution?"
- Finally: "What Townsfolk give good the tools to solve the puzzle, but not too easily?"

### 2. Include Misinformation

**If good has no reason to doubt any of their information, evil cannot win.**

A script where all information characters always get correct info means good can simply cross-reference data and identify the Demon with near-certainty. Evil NEEDS at least one source of misinformation to survive.

Sources of misinformation include:
- Poison/drunkenness (Poisoner, Drunk, No Dashii)
- False registers (Spy, Recluse)
- Global information inversion (Vortox)
- Madness (Cerenovus)
- Character change (Pit-Hag)

Recommendation: Include at least one source of evil-controlled misinformation (like the Poisoner) AND at least one source of passive/setup misinformation (like the Drunk). Having both types ensures that doubt exists from the first night.

### 3. Obscure the Outsider Count

**Good should not be able to trivially determine exactly how many Outsiders are in play.**

If good knows the exact Outsider count, they can verify Outsider claims precisely and narrow the suspect pool too quickly. Obscuring this count (through characters like Baron, Godfather, Vigormortis, Fang Gu, or Sentinel) creates productive uncertainty.

Mechanisms for obscuring:
- **Add/remove Outsiders from setup** (Baron: +2, Vigormortis: -1)
- **Outsiders that are hard to verify** (Drunk thinks they are a Townsfolk, Klutz looks identical to a normal player until death)
- **Conversion mechanics** (Fang Gu can turn an Outsider into the Demon)

### 4. Hide Which Demon Is in Play

**The good team should not be certain which Demon is active.**

If the script has only one Demon, or if the Demons are so different that the active one is obvious from Night 1, evil loses a crucial layer of protection. Good should have to figure out not just WHO the Demon is, but WHAT the Demon is.

Tips:
- Include multiple Demons with overlapping kill patterns
- Avoid pairing Demons whose night-death counts are always visibly different (e.g., don't pair a single-kill Demon only with Po, whose triple-kill night is unmistakable)
- The uncertainty of "which Demon is in play" should persist for multiple days

### 5. Limit Confirmable Good Characters

**Characters that can easily prove they are good are dangerous to script balance.**

If a Townsfolk can definitively confirm themselves as good, the good team gains a trusted anchor around which to build their deductions. Evil needs the ability to cast doubt on everyone.

Problematic patterns:
- Power abilities (kill, protect, resurrect) are harder for evil to fake than information abilities
- Characters whose effects are publicly visible can sometimes confirm themselves
- A single confirmed-good player can validate chains of information from other players

Mitigations:
- Include evil characters that can mimic good powers (Devil's Advocate fakes protection, Assassin creates unexplained deaths)
- Ensure poison/drunkenness can explain away apparent confirmations
- Design so that one confirmation does not cascade into confirming others

### 6. Encourage Good Team Secrecy

**Give good players reasons to hide information rather than share everything publicly.**

If there is no cost to sharing information publicly, good can efficiently pool data and cross-reference. The game is more interesting when good must weigh the cost of sharing vs. secrecy.

Characters that encourage secrecy:
- **Damsel**: If a Minion guesses the Damsel's identity, evil wins. Damsel must hide.
- **Pixie**: Wants to learn who a specific Townsfolk is, but revealing this goal is dangerous.
- **Magician**: Confuses evil team coordination, but only if evil does not know who the Magician is.
- Evil characters that **punish public claims** (Witch kills players who nominate, Cerenovus forces false claims)

Also relevant: if the Spy is on the script, anything said publicly is information the evil team has. This makes private conversations strategically important.

### 7. Provide Evil Escape Routes

**The evil team needs ways to recover from near-disaster.**

Good's fundamental advantage is numbers -- the majority of players are good. A single lucky execution by good can end the game. Evil needs "escape hatches" to survive when things go wrong:

- **Demon jumping**: Imp can kill itself to pass the Demon role to a Minion. Fang Gu jumps to an Outsider. Zombuul can appear to die but survive.
- **Demon succession**: Scarlet Woman becomes the Demon if the current one dies.
- **Game continuation**: Mastermind allows the game to continue even after the Demon is executed.
- **Misdirection on death**: Evil characters that create confusion about whether the Demon actually died.

Without escape routes, a single day where good gets lucky ends the game anticlimactically. Escape routes create dramatic moments: "We killed the Imp! ...wait, did we?"

### 8. Balance Minion "Loudness" / Volume Consistently

**All Minions on a script should have roughly the same visibility level.**

If one Minion is very "loud" (has an obvious, visible effect on the game) and another is very "quiet" (has a subtle or invisible effect), the loud Minion's presence or absence becomes a strong signal. If good can see a loud Minion's effect and knows there is one Minion in play, they immediately know which Minion it is. If the loud Minion is NOT observed, good knows the quiet one must be in play.

Examples of loud Minions: Baron (changes Outsider count), Witch (causes nomination deaths), Pit-Hag (changes characters mid-game)

Examples of quiet Minions: Poisoner (subtle, information-targeted), Spy (invisible to good), Devil's Advocate (protection effects are ambiguous)

**Rule of thumb:** Pair loud with loud, quiet with quiet. Or ensure your Demon choice naturally obscures which Minion is active.

### 9. One Primary Misinformation Source, Not Many Muddled Ones

**Focus on one kind of misinformation as the script's signature.**

Misdirection is like a spice -- a little creates interesting flavour, but too much overwhelms everything. If a script has poison AND drunkenness AND false registers AND character-swapping AND madness all at once, the game becomes incoherent. Players cannot reason about anything because too many things could be wrong.

Better approach:
- Choose one **primary** misinformation mechanism (e.g., poisoning in Trouble Brewing, Vortox inversion in Sects & Violets)
- Optionally add one **secondary** mechanism that works differently (e.g., the Drunk as a setup-based complement to the Poisoner's nightly targeting)
- Ensure good can at least identify WHICH kind of misinformation is in play, even if they cannot pinpoint WHO is affected

### 10. Start with Teensyville for Rapid Prototyping

**Prototype new scripts as Teensyville (5-6 player) scripts before expanding to full size.**

Teensyville scripts use a smaller pool:
- 6 Townsfolk, 2 Outsiders, 2 Minions, 1-2 Demons (12-14 total characters)
- Games play in 20-40 minutes instead of 60-90+
- Faster iteration: you can test 3-4 Teensyville games in the time one full game takes
- Core interactions are easier to observe with fewer characters
- Character interactions that break at 5-6 players will definitely break at 12-15 players

Once a Teensyville version plays well, expand it to full size by adding complementary characters.

### Additional Principles

11. **Ensure enough characters of each type.** Standard scripts need 13 Townsfolk, 4 Outsiders, 4 Minions, and at least 1 Demon (ideally 4). Teensyville scripts need 6/2/2/1-2. Falling below minimums means the Storyteller lacks meaningful choices during setup.

12. **Consider Fabled characters.** The Djinn can resolve jinxes (problematic interactions between two characters). The Sentinel allows flexible Outsider counts. Spirit of Ivory adjusts for odd team sizes. Fibbin adds a misinformation source to scripts that lack one. Fabled should fix problems, not be added for fun.

13. **Avoid characters that dominate the game state.** If one character's ability overshadows everything else, the game becomes about that one character instead of being a rich social puzzle.

14. **Test the script at multiple player counts.** A script that works at 8 players may be broken at 12 or vice versa. Different player counts emphasize different character interactions.

---

## E. Common Script Design Mistakes

### Over-Complication
Including too many characters with complex or interacting abilities. New players are overwhelmed. Even experienced players cannot reason about the game state because too many things could be happening simultaneously. **Fix:** Start simple. Add complexity only where it creates interesting choices.

### Failing Minimum Character Requirements
A standard script needs 13 Townsfolk, 4 Outsiders, 4 Minions, and 4 Demons to give the Storyteller setup flexibility. If you have only 10 Townsfolk, the Storyteller has almost no choice in a 15-player game and every game feels the same. **Fix:** Fill out all slots, even if some characters are simpler "filler."

### Imbalanced Misinformation
Too much misinformation makes good's task impossible -- why bother sharing info if everything might be wrong? Too little misinformation makes good's task trivial -- just cross-reference and find the Demon. **Fix:** Aim for 1-2 clear misinformation sources, not 0 or 5.

### Not Playtesting
Theory-crafting a script is only the beginning. Characters interact in unexpected ways during real play. Social dynamics, bluffing patterns, and information cascades only emerge at the table. The designer of Trouble Brewing spent 18+ months refining it through play. **Fix:** Playtest early and often. Start with Teensyville.

### Restrictive Player Counts
Designing a script that only works at exactly 10 players (or only at 7, or only at 13). Real-world groups vary in size. **Fix:** Ensure the script functions across a range of player counts. Test at both small and large counts.

### Inconsistent Minion Loudness
Mixing a very loud Minion (Baron, whose +2 Outsiders are obvious) with a very quiet Minion (Poisoner, whose effect is invisible). The presence or absence of the loud Minion becomes a deductive shortcut. **Fix:** Keep Minion loudness roughly consistent, or ensure the Demon naturally obscures which Minion is active.

### Making Evil Too Weak
No escape routes, no misinformation, confirmable good characters, and Minions with weak abilities. Good solves the game by Day 2. **Fix:** Ensure evil has at least one escape route, one misinformation source, and Minions that meaningfully disrupt good's plans.

### Making Evil Too Strong
Multiple uncounterable kills per night, too much misinformation, no usable information for good, and Minions that lock good out of the game. Good has no agency. **Fix:** Ensure good has at least one reliable information source, at least one form of protection, and that the game lasts long enough for good to use their tools.

### Ignoring Social Dynamics
Designing purely for mechanical balance without considering how the characters feel to play. A mechanically balanced script where evil players have nothing interesting to do (or where good players spend the whole game confused) is a bad script. **Fix:** Ask "Is this fun for both teams?"

---

## F. Volume & Noise Concepts

### What Is "Volume"?

**Volume** (or "noise") describes how much visible disruption the evil team creates in the game. It is a qualitative measure of how obvious evil's footprint is.

### Silent vs. Loud Characters

**Silent/Quiet Characters:**
- Effects are invisible or deniable
- Examples: Poisoner (good does not know who is poisoned), Spy (invisible to good), Devil's Advocate (protection could be many things)
- Evil players with quiet abilities can hide more easily
- Good must rely on social reads and pattern-matching

**Loud Characters:**
- Effects are publicly visible or create obvious disruption
- Examples: Baron (+2 Outsiders is observable in setup), Witch (nomination causes death), Po (triple-kill night is unmistakable), Pit-Hag (character changes are announced)
- Evil players with loud abilities leave strong evidence trails
- Good can use process of elimination more effectively

### Volume and Game Pacing

There is a fundamental relationship between evil team volume and game length:

| Evil Volume | Game Pacing | Why |
|-------------|-------------|-----|
| **Quiet evil** | Longer games | Evil's footprint is subtle. Good needs more nights of information-gathering to assemble enough data to find the Demon. Games feel tense and cerebral. |
| **Loud evil** | Shorter games | Evil's footprint is obvious. Good can narrow suspects quickly, but evil compensates with raw power (more kills, more disruption). Games feel chaotic and urgent. |

**Design implication:** If you design a script with very loud evil characters, the game should resolve faster (more deaths per night, fewer days to work with). If evil is quiet, good needs more time and the game should allow for it.

### Consistent Volume Levels

A script should have a **consistent volume level** across its evil characters. Mixing very loud and very quiet evil characters creates problems:

- The loud character's effects (or absence of effects) immediately reveal which evil characters are in play
- This gives good free information about the evil team composition
- It collapses the "which evil characters are in play?" puzzle prematurely

**Trouble Brewing** is mostly quiet (Poisoner, Spy, Imp are all subtle; Baron and Scarlet Woman are moderate).
**Bad Moon Rising** is moderate-to-loud (multiple kills per night, Assassin's extra death, Godfather's kill).
**Sects & Violets** is very loud (Vortox inverts all info, Pit-Hag changes characters, Cerenovus forces false claims).

---

## G. Misinformation Types

Misinformation is the evil team's primary strategic tool. Without it, good's numerical and informational advantages are insurmountable. BotC uses several distinct misinformation mechanisms, each creating different gameplay dynamics.

### Vertical Misinformation (Poison/Drunkenness)

**What it is:** A specific character gets incorrect information. All other characters' information remains reliable.

**Examples:**
- **Poisoner** targets a player each night; that player's ability malfunctions and they may receive false information
- **Drunk** is a Townsfolk who does not know they are drunk; their ability never works, and they receive false info every night
- **No Dashii** poisons the two nearest Townsfolk by proximity
- **Pukka** poisons its kill target the night before it dies

**Gameplay dynamics:**
- Good knows that SOMEONE's information is wrong, but not whose
- Creates productive doubt: "Is my info reliable, or am I poisoned?"
- Enables deduction: if you can figure out who is poisoned, remaining info is trustworthy
- **Predictable** misinformation -- good can narrow down which player is affected

### Horizontal Misinformation (Global Inversion)

**What it is:** ALL information of a certain type is wrong. Not one character, but every character in a category.

**Examples:**
- **Vortox**: If the Vortox is the Demon, every piece of Townsfolk information is false (inverted from what would be true)
- Certain Fabled effects

**Gameplay dynamics:**
- Once good suspects Vortox is in play, they can invert all information and use it productively
- Creates a meta-puzzle: "Is this Vortox (all info wrong) or not-Vortox (some info maybe wrong from poisoning)?"
- Extremely disorienting initially, but becomes solvable once the pattern is recognized
- **Systematic** misinformation -- good can potentially decode everything if they identify the pattern

### Arbitrary / 2D Misinformation (Storyteller Choice)

**What it is:** The Storyteller chooses who gets bad information and what that bad information is, with significant latitude.

**Examples:**
- **Drunk** combined with Storyteller choice (the Storyteller decides what false information the Drunk receives)
- **Poisoner** combined with Storyteller discretion (the Storyteller decides what false information poisoned players receive)
- Characters receiving information "the Storyteller may give false information" -- the Storyteller decides both the target and the content

**Gameplay dynamics:**
- Unpredictable and un-deducible from good's perspective
- Good cannot use logic to determine who is affected -- must rely on social reads and trust
- Demands **social play** over pure deduction
- The Storyteller becomes an active balancing force, giving information that creates maximum drama

### Misregistration (False Character Type)

**What it is:** A character appears as the wrong type to detection abilities.

**Examples:**
- **Spy**: Might register as a good Townsfolk or Outsider to information characters
- **Recluse**: Might register as evil, a Minion, or a Demon to information characters
- **Lunatic**: Thinks they are the Demon, receives fake Demon information

**Gameplay dynamics:**
- Distorts the output of information-gathering characters
- Creates confusion about the reliability of investigative roles
- Can cause good to suspect good players (Recluse registers as evil) or trust evil players (Spy registers as good)

### Summary of Misinformation Properties

| Type | Scope | Deducibility | Game Feel |
|------|-------|-------------|-----------|
| Vertical (poison) | One character at a time | Moderate (can narrow down) | Deductive, methodical |
| Horizontal (Vortox) | Entire category | High (once pattern identified) | Puzzle-like, "aha moment" |
| Arbitrary (ST choice) | Varies | Low (cannot logic it out) | Social, trust-based |
| Misregistration | Specific interactions | Moderate (known to be possible) | Paranoia-inducing |

**Design guideline:** Predictable misinformation (vertical, horizontal) rewards deductive play. Arbitrary misinformation demands social play. The best scripts combine one primary type with a secondary complement.

---

## H. Balance Philosophy

### Asymmetrical Qualitative Design

BotC does NOT use mathematical balancing. Steven Medway's philosophy is explicitly qualitative:

> "Qualitative differences are much, much harder to quantify (by definition). They are context dependent, and player dependent."

This means:
- A character's "power level" depends on the game state, the other characters in play, and the skill of the player using it
- The Chef is stronger than the Clockmaker in a 2-Minion game but weaker in a 1-Minion game
- The Artist (ask any yes/no question) is an acknowledged outlier that is strong in almost all circumstances
- Balance is achieved through playtesting and observation, not through point values or mathematical models

### Context-Dependent Power

Every character's effectiveness varies based on:
- **Which other characters are on the script** (synergies and counters)
- **Which characters are actually in play this game** (setup randomness)
- **Player count** (more players = more information = more cross-referencing = stronger for good)
- **Player skill** (the Spy is devastating in expert hands, mediocre for beginners)
- **Storyteller decisions** (who is the Drunk? What bluffs does the Demon get?)

### The Demon Formula

Most Demons follow a common pattern:

> **One kill per night, plus a bonus ability and/or a penalty.**

| Demon | Kill Pattern | Bonus | Penalty |
|-------|-------------|-------|---------|
| **Imp** | 1/night | Can pass Demon to Minion by self-kill | None |
| **Pukka** | 1/night (delayed) | Victim is poisoned first | Kill is delayed one night |
| **Zombuul** | 1/night | Survives first execution (appears dead) | Only kills on nights it did not "die" |
| **Po** | 0 or 3/night | Can triple-kill | Must skip a night to charge up |
| **Shabaloth** | 2/night | Double kills | May regurgitate a victim (bring back to life) |
| **Fang Gu** | 1/night | Jumps to Outsider if it kills one | Loses current host when jumping |
| **No Dashii** | 1/night | 2 nearest Townsfolk poisoned | None (balanced by S&V's other chaos) |
| **Vortox** | 1/night | ALL Townsfolk info is false | If good executes a non-Townsfolk, nobody dies (penalty for inaccurate execution) |
| **Vigormortis** | 1/night | Dead Minions keep abilities | Kills a Minion's neighbour instead of chosen target; -1 Outsider in setup |

This formula ensures games maintain a consistent pace (roughly one death per night) while each Demon creates a unique strategic puzzle.

### Storyteller Balancing Levers

The Storyteller has several tools to influence game balance in real-time:

1. **Drunk/Poisoned information**: When a character is drunk or poisoned, the Storyteller CHOOSES what false information they receive. This can be calibrated to help whichever team is behind.
2. **Demon bluffs**: The 3 characters given to the Demon as safe bluffs affect evil's believability. The Storyteller chooses these.
3. **Character setup choices**: When selecting which characters go in the bag, the Storyteller can favor characters that help the weaker team.
4. **Fortune Teller Red Herring**: The Storyteller chooses which good player falsely registers as the Demon.
5. **Recluse/Spy registration**: The Storyteller decides whether these characters register as their true type or a false one.
6. **Fabled characters**: Can be added mid-game or between games to address balance issues.

### Empirical Testing Over Theory

The most important balance principle: **play the script and observe what happens**.

Trouble Brewing took 18+ months of iteration to reach its approximately 50/50 balance. The designer actively monitored win rates, identified dominant strategies, and adjusted characters accordingly. Theory-crafting can identify obvious problems, but subtle balance issues only emerge through repeated play.

Key metrics to observe during playtesting:
- Win rate by team (aim for approximately 50/50)
- Average game length (measured in days/nights)
- How often does good feel hopeless? How often does evil feel doomed?
- Are any characters consistently irrelevant? Consistently dominant?
- Do games end in satisfying ways, or anticlimactic ones?

### Evil's Structural Disadvantage

Evil faces a fundamental structural disadvantage: they are outnumbered. In a 12-player game, evil might have 3 players (1 Demon + 2 Minions) vs. 9 good players. Good has massive voting majority and more information sources.

To compensate, evil characters are intentionally designed to be individually MORE powerful than good characters:
- The Demon has the most impactful single ability in the game (killing)
- Minion abilities directly counter or undermine specific good strategies
- Evil has perfect information about each other (they know who is evil from Night 1)
- Evil only needs to survive until 2 players remain; good must find and execute the Demon

---

## I. Tools & Resources

### Official Tools

| Tool | URL | Purpose |
|------|-----|---------|
| **Official Script Tool** | https://script.bloodontheclocktower.com/ | Create custom scripts, generate night sheets, manage character lists. The primary tool for script creation. |
| **Clocktower Online** | https://clocktower.online/ | Digital Grimoire for running games online or in-person. Upload custom scripts via JSON. |

### Community Tools

| Tool | URL | Purpose |
|------|-----|---------|
| **BOTC Script Checker** | https://botcscriptcheck.github.io/ | Automated validation of custom scripts. Checks for common mistakes, minimum character counts, problematic interactions. |
| **Script Interactions Tool** | https://lecodex.github.io/botc-interactions/ | Shows how characters on a script interact with each other. Identifies synergies, counters, and potential issues. |
| **Pocket Grimoire** | https://www.pocketgrimoire.co.uk/ | Mobile-friendly character reference sheets. Generates printable sheets for any script. |
| **BotC Tracker** | https://botc-tracker.com/ | Track game statistics, win rates, character performance. |
| **BotC Script App** | https://botcscript.app/ | Alternative script creation and sharing tool. |

### Reference & Community

| Resource | URL | Purpose |
|----------|-----|---------|
| **BotC Wiki** | https://wiki.bloodontheclocktower.com/ | Comprehensive character abilities, rulings, strategy guides, and lore. The definitive reference. |
| **Official JSON Schema** | https://github.com/ThePandemoniumInstitute/botc-release/blob/main/script-schema.json | The canonical JSON schema for custom script files. Use for validation. |
| **Ravenswood Bluff (Community Hub)** | https://ravenswoodbluff.com/ | Script-building guides, homebrew guidelines, and community resources. |
| **The Pandemonium Institute** | https://bloodontheclocktower.com/ | Official game publisher. Rules, editions, news. |

---

## J. JSON Script Format

### Overview

Custom scripts are defined as **JSON arrays** containing character objects and an optional `_meta` metadata object. This file can be uploaded to clocktower.online, the official Script Tool, and various community tools for digital play and script generation.

### Structure

A script JSON file is an array of 5-201 items. Each item is one of:
1. A **custom character object** (for homebrew characters)
2. An **official character ID string** (for published characters, e.g., `"washerwoman"`)
3. A **`_meta` object** (script metadata -- name, author, logo, etc.)

### Character Object Fields

#### Required Fields

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `id` | string | Alphanumeric lowercase identifier, max 50 chars | `"washerwoman"`, `"fanggu"`, `"lilmonsta"` |
| `name` | string | Display name, max 30 chars | `"Washerwoman"`, `"Fang Gu"`, `"Lil' Monsta"` |
| `team` | enum | Character type | `"townsfolk"`, `"outsider"`, `"minion"`, `"demon"`, `"traveller"`, `"fabled"` |
| `ability` | string | Ability text, max 250 chars | `"Each night*, choose a player: they die."` |

#### Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `image` | string or array | URI to character token image, or array of alignment variants |
| `edition` | string | Edition identifier (`"tb"`, `"bmr"`, `"snv"`) |
| `firstNight` | number | Wake-up priority on Night 1 (0 = does not wake) |
| `otherNight` | number | Wake-up priority on subsequent nights (0 = does not wake) |
| `firstNightReminder` | string | Storyteller instructions for Night 1 |
| `otherNightReminder` | string | Storyteller instructions for subsequent nights |
| `reminders` | array | Reminder token labels (e.g., `["Poisoned", "Dead"]`) |
| `remindersGlobal` | array | Global reminder tokens visible in Grimoire |
| `setup` | boolean | Whether this character affects setup (like Baron's +2 Outsiders) |
| `jinxes` | array | Special interaction rules with specific other characters |
| `special` | array | App integration features (selection, signal, vote, etc.) |

### Meta Object Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | `"_meta"` (required) | Must be the string `"_meta"` |
| `name` | string | Script title, max 50 chars |
| `author` | string | Creator name, max 50 chars |
| `logo` | string | URI to script logo image |
| `background` | string | URI to script background image |
| `almanac` | string | URI to script almanac/documentation |

### Example: Minimal Custom Script JSON

```json
[
  {
    "id": "_meta",
    "name": "My Custom Script",
    "author": "Script Designer"
  },
  "washerwoman",
  "librarian",
  "investigator",
  "chef",
  "empath",
  "fortuneteller",
  "undertaker",
  "monk",
  "ravenkeeper",
  "virgin",
  "slayer",
  "soldier",
  "mayor",
  "butler",
  "drunk",
  "recluse",
  "saint",
  "poisoner",
  "spy",
  "scarletwoman",
  "baron",
  "imp"
]
```

This example uses official character ID strings (which is the simplest format for scripts using only published characters). The above is equivalent to Trouble Brewing.

### Example: Custom Homebrew Character

```json
{
  "id": "alignment_researcher",
  "name": "Alignment Researcher",
  "team": "townsfolk",
  "ability": "Each night*, choose a player: you learn if they changed alignment today.",
  "image": "https://example.com/tokens/alignment_researcher.png",
  "firstNight": 0,
  "otherNight": 45,
  "otherNightReminder": "The Alignment Researcher points to a player. Show a thumbs up if they changed alignment, thumbs down if not.",
  "reminders": ["Studied"],
  "setup": false
}
```

### Uploading to Clocktower.online

1. Save your script as a `.json` file
2. Go to https://clocktower.online/
3. Click the upload/import button
4. Select your JSON file
5. The tool will parse the script and set up the Grimoire for online or in-person play

---

## K. Community Script Databases

### Primary Databases

| Database | URL | Description |
|----------|-----|-------------|
| **BotC Scripts (AdmiralGT)** | https://www.botcscripts.com/ | The largest community script database. Hosts JSON files generated by the official Script Tool. Searchable, filterable, and community-curated. Not affiliated with The Pandemonium Institute. |
| **Scripts4BotC** | https://www.scripts4botc.com/ | Another community database for sharing and discovering custom scripts. Includes JSON downloads for clocktower.online. |

### Other Community Resources

| Resource | URL | Description |
|----------|-----|-------------|
| **AdmiralGT GitHub** | https://github.com/AdmiralGT/botc-scripts | Open-source script database backend. Includes API for programmatic access. |
| **Beardy on the Clocktower** | https://beardytas.com/category/botc/scripts/ | Blog featuring curated script reviews, design commentary, and original scripts. |
| **Allison J. James Scripts** | https://nalgames.com/board-card-games/blood-on-the-clocktower-scripts | Collection of themed custom scripts with design notes. |
| **Yogscast BotC Scripts** | https://www.yogscast.com/botc | Scripts used by the Yogscast for their BotC content. |
| **Ravenswood Bluff Homebrew** | https://ravenswoodbluff.com/homebrew/ | Guidelines and resources for creating homebrew characters and scripts. |
| **BotC Discord** | (Accessible via official site) | Active community channels for script sharing, feedback, and design discussion. |

### Finding Scripts for Inspiration

When designing a new script, studying existing community scripts is valuable:
1. Search botcscripts.com for scripts with similar themes or character combinations
2. Look at how successful scripts handle misinformation, Demon design, and Minion loudness
3. Read playtest reports and balance discussions on community forums
4. Study Teensyville scripts for distilled design patterns

---

## L. Character Distribution Table

The number of each character type placed in the bag depends on the total player count. This table defines the standard distribution:

| Players | Townsfolk | Outsiders | Minions | Demons | Total |
|---------|-----------|-----------|---------|--------|-------|
| 5       | 3         | 0         | 1       | 1      | 5     |
| 6       | 3         | 1         | 1       | 1      | 6     |
| 7       | 5         | 0         | 1       | 1      | 7     |
| 8       | 5         | 1         | 1       | 1      | 8     |
| 9       | 5         | 2         | 1       | 1      | 9     |
| 10      | 7         | 0         | 2       | 1      | 10    |
| 11      | 7         | 1         | 2       | 1      | 11    |
| 12      | 7         | 2         | 2       | 1      | 12    |
| 13      | 9         | 0         | 3       | 1      | 13    |
| 14      | 9         | 1         | 3       | 1      | 14    |
| 15      | 9         | 2         | 3       | 1      | 15    |

### Pattern

The distribution follows a clear pattern:
- **Always 1 Demon** in standard play
- **Minions increase** at player counts 10 (2 Minions) and 13 (3 Minions)
- **Outsiders cycle** 0 --> 1 --> 2 within each Minion bracket, then reset to 0 when Minions increase
- **Townsfolk fill the remaining slots** (always an odd number)
- For **16+ players**, the pattern continues: 4 Minions at 16 players (with 11 Townsfolk, 0 Outsiders), etc.

### Setup Modifications

Some characters modify the distribution at setup:
- **Baron** (Minion): +2 Outsiders, -2 Townsfolk
- **Vigormortis** (Demon): -1 Outsider, +1 Townsfolk (in Sects & Violets)
- **Godfather** (Minion): +1 or -1 Outsider depending on edition rules
- **Sentinel** (Fabled): +1 or -1 Outsider at Storyteller's discretion
- **Kazali** (Demon): Changes how Minions are assigned (Storyteller chooses)

These modifications are applied AFTER the base distribution and are secret -- good does not know the final counts unless they can deduce them.

### Teensyville Distribution

For 5-6 player **Teensyville** games using a Teensyville script:

| Players | Townsfolk | Outsiders | Minions | Demons | Total |
|---------|-----------|-----------|---------|--------|-------|
| 5       | 3         | 0         | 1       | 1      | 5     |
| 6       | 3         | 1         | 1       | 1      | 6     |

The Teensyville SCRIPT contains fewer characters to choose from (6 Townsfolk, 2 Outsiders, 2 Minions, 2 Demons = 12 total), but the in-game distribution follows the same standard table above.

---

## Quick Reference Summary

| Aspect | Key Takeaway |
|--------|-------------|
| **Core loop** | Night (abilities) --> Day (discussion + execution) --> repeat |
| **Good wins** | Execute the Demon |
| **Evil wins** | 2 players alive |
| **Script design order** | Demon --> Minions --> Outsiders --> Townsfolk |
| **Must include** | Misinformation, obscured Outsider count, hidden Demon identity, evil escape routes |
| **Must avoid** | Over-complication, confirmable good, inconsistent volume, insufficient playtesting |
| **Misinformation focus** | One primary type, possibly one secondary type |
| **Balance approach** | Qualitative and empirical, not mathematical |
| **Prototyping** | Start Teensyville (5-6p), then expand |
| **JSON format** | Array of character IDs or objects + `_meta` |
| **Validation** | Use botcscriptcheck.github.io before publishing |

---

*Sources: [BotC Wiki](https://wiki.bloodontheclocktower.com/), [Ravenswood Bluff Script Building Guide](https://ravenswoodbluff.com/script-building/), [Not Quite Tangible Custom Scripts Guide](https://notquitetangible.blogspot.com/2024/07/clocktower-custom-scripts.html), [Behind the Curtain #7: Balance](https://bloodontheclocktower.com/blogs/news/behind-the-curtain-7-balance), [Official Script Tool](https://script.bloodontheclocktower.com/), [BotC JSON Schema](https://github.com/ThePandemoniumInstitute/botc-release/blob/main/script-schema.json), [botcscripts.com](https://www.botcscripts.com/), [scripts4botc.com](https://www.scripts4botc.com/)*
