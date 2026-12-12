# 🥋 Combat Design

<div class="handbook-hero">
  <span class="handbook-eyebrow">STARLIGHT STUDIOS · GAMEPLAY SYSTEMS</span>
  <p class="handbook-hero-title">The rules, mechanics and intended experience behind our combat system.</p>
</div>

<div class="handbook-lead" markdown>

This document defines the design direction and gameplay requirements for the game's Wing Chun-inspired combat system. It establishes how the player attacks, defends, moves and interacts with enemies, alongside the systems that support combat encounters.

The combat system aims to combine technical martial arts influences with responsive gameplay and cinematic presentation.

</div>

<div class="handbook-callout" markdown>

**Document status:** Initial Design Draft

**Design references:** Sifu; Yakuza / Like a Dragon.

**Primary martial art:** Wing Chun.

**Camera:** Over-the-Shoulder.

**Progression philosophy:** Player Skill and Mastery.

</div>

<div class="handbook-section" markdown>

## 🌌 01 — Combat Overview

### 1.1 Core Concept

The combat system combines the technical precision and defensive depth of *Sifu* with the physical impact and cinematic presentation of *Yakuza / Like a Dragon*.

The primary fighting style is based on Wing Chun. The player should feel like a trained martial artist capable of controlling engagements through positioning, timing, precision and efficient movement.

Combat should reward purposeful actions rather than uncontrolled attacks. Players should be encouraged to recognise enemy behaviour, respond to incoming attacks and maintain pressure through connected offensive and defensive techniques.

### 1.2 Combat Design Pillars

**Efficiency**

Combat movements should be purposeful and direct. Short, controlled strikes and efficient defensive techniques should be prioritised over unnecessary movement or excessive animation transitions.

**Continuous Pressure**

Defensive actions should create opportunities for offence. Blocking, parrying, deflecting and evading should help the player disrupt enemy attacks and maintain close-range engagement.

**Cinematic Brutality**

Attacks should feel physically impactful and satisfying. Enemy reactions, contextual interactions and finishing sequences should provide moments of spectacle without losing the identity of the Wing Chun-inspired fighting style.

**Player Mastery**

Combat effectiveness should primarily come from understanding the mechanics and improving execution. Timing, positioning, observation and technique should matter more than simply accumulating character upgrades.

</div>

<div class="handbook-section" markdown>

## 🎮 02 — Player Controls

### 2.1 Provisional Controller Layout

| Input | Intended Function |
|---|---|
| Left Stick | Movement and positioning |
| Right Stick | Camera control |
| Square | Quick attack |
| Triangle | Heavy attack |
| L1 | Deflect / Intercept |
| R1 | Grab / Trap / Arm control |
| Cross | Footwork / Evasion |
| Circle | Contextual action |
| L2 | Lock-on target |
| R2 | Sprint / Combat movement modifier |

All controls remain subject to testing and final confirmation.

### 2.2 Combat Input Philosophy

Individual inputs may produce different techniques depending on the player's current defensive state or previous action.

For example:

- Square from a neutral combat state produces a straight punch.
- Square following a successful Pak Sao produces an offensive follow-up.
- Square following a successful Lap Sao produces an offensive follow-up.
- A successful Bong Sao can also lead into an offensive follow-up.

This contextual input system is intended to provide a variety of techniques without requiring an excessive number of buttons.

</div>

<div class="handbook-section" markdown>

## 👊 03 — Offensive Combat System

### 3.1 Quick Attacks

**Input:** Square

Quick attacks form the foundation of the player's offensive capabilities.

The initial techniques include:

- Straight punches.
- Chain punches.
- Short-range punches.
- Palm strikes.

Repeated Square inputs should allow the player to perform continuous chain-punch combinations.

The system should support:

- Transitions between connected attacks.
- Enemy interruption when an attack successfully connects.
- Defensive cancellation where permitted.
- Responsive transitions between offensive actions.

Quick attacks should have relatively low commitment and recovery compared with heavier actions.

### 3.2 Heavy Attacks

**Input:** Triangle

Heavy attacks provide greater impact and interruption potential.

Potential techniques include:

- Heavy palm strikes.
- Elbow strikes.
- Short-range power attacks.

Heavy attacks should communicate greater physical commitment than quick attacks. Their animation and recovery should make the difference between the two attack types clear.

The current design states that light and heavy attacks follow the same defensive cancellation rules.

### 3.3 Grab Attacks — Lap Sao

**Input:** R1

Lap Sao (Pulling Hand) is the initial grab technique.

It allows the player to establish physical contact with an opponent and manipulate their positioning by pulling them towards the player or disrupting their balance.

#### Grab stages

1. **Initiation:** The player reaches towards the opponent to establish contact.
2. **Control:** The player pulls or manipulates the opponent's positioning.
3. **Offensive follow-up:** The player transitions into an attack that takes advantage of the opponent's disrupted positioning.

#### Successful grab conditions

A grab should connect when:

- The player is within the required range.
- The enemy is in a valid state.
- The positioning and facing of both characters allow the interaction.

#### Follow-up attacks

Potential follow-ups include:

- Straight punch.
- Short chain-punch combination.
- Elbow strike.
- Contextual attack, where appropriate.

The initial implementation should use a limited number of follow-up options.

#### Failed grabs

If the grab misses or the enemy is not in a valid state, the player should complete the grab attempt and enter its designated recovery animation.

#### Commitment and recovery

- Grab initiation should take longer than a standard quick attack.
- Once initiated, the grab cannot be cancelled into a defensive action.
- A successful grab transitions into its control stage.
- A failed grab leaves the player vulnerable during recovery.
- Follow-up attacks have their own animation commitment.
- Normal combat control returns after the interaction finishes.

Grabs should require the player to recognise an appropriate opportunity. They should not become a risk-free alternative to standard attacks.

#### Enemy reactions

Enemies should react physically to successful grabs. Their arm or upper body should respond to the initial contact, their positioning should change during the pull, and their follow-up reaction should reflect the attack received.

Enemy reactions may vary according to their size, strength and fighting style.

### 3.4 Offensive Transitions

| Previous Action | Follow-up Input | Intended Result |
|---|---|---|
| Pak Sao | Square | Pak Sao offensive follow-up |
| Lap Sao | Square | Lap Sao offensive follow-up |
| Bong Sao | Square | Bong Sao offensive follow-up |

These transitions should feel connected rather than like separate, unrelated animations.

</div>

<div class="handbook-section" markdown>

## 🛡️ 04 — Defensive Combat System

### 4.1 Overview

Defence is central to the combat experience.

The player should be rewarded for recognising attacks and responding with appropriate techniques. The system should not rely exclusively on passive blocking.

### 4.2 Pak Sao — Blocking and Deflection

**Intended input:** Hold L1 to block; press Cross/X after a successful block to complete the technique.

Pak Sao (Slapping Hand) is an active defensive technique used to intercept and redirect incoming attacks.

#### Defensive stage

The player raises their hand to intercept an incoming strike, preventing or reducing its impact.

#### Offensive transition

Following a successful block, the player can press Cross/X to complete the Pak Sao movement. The opponent's attacking arm is redirected, creating an opportunity for an offensive follow-up.

#### Design requirements

- The initial block must have a clear animation.
- The follow-up input should only be available after a successful block.
- The follow-up should be responsive.
- The technique should maintain close proximity.
- Enemy reactions should communicate the redirection of their attacking arm.

Pak Sao should reward awareness and allow the player to remain engaged rather than constantly retreating.

### 4.3 Bong Sao — Parrying and Deflection

**Intended input:** Timed defensive input; follow-up input currently specified as Cross/X.

Bong Sao (Wing Arm) uses the player's forearm to redirect an incoming attack away from the centreline.

Unlike a standard block, Bong Sao is intended to reward precise timing and interrupt the opponent's attack.

#### Defensive stage

The player raises and rotates their arm into the Bong Sao position, redirecting the incoming strike.

#### Offensive transition

After a successful parry, the player can press Cross/X to complete the movement and transition into an offensive action.

#### Design requirements

- Bong Sao must have a distinct animation from Pak Sao.
- The follow-up should only be available after a successful parry.
- The defensive movement should communicate that the opponent's attack has been redirected.
- The offensive transition should maintain close-range engagement.
- Enemy reactions should communicate the result of the parry.

### 4.4 Distinction Between Pak Sao and Bong Sao

| Technique | Intended Purpose | Intended Result |
|---|---|---|
| Pak Sao | Block and redirect | Protects the player and enables a follow-up |
| Bong Sao | Timed parry and deflection | Interrupts an enemy attack and enables a follow-up |

A successful Bong Sao should interrupt an enemy attack. A standard Pak Sao block should prevent or reduce damage without automatically interrupting the enemy's attack.

</div>

<div class="handbook-section" markdown>

## 🏃 05 — Footwork and Positioning

**Primary input:** Left Stick

Footwork is essential to maintaining an advantage during combat.

The movement system should support:

- Forward stepping.
- Backward stepping.
- Lateral movement.
- Angled repositioning.
- Defensive evasion.
- Distance management.

Movement should feel grounded and controlled.

The player should be encouraged to maintain an effective fighting distance rather than constantly retreating or circling.

Positioning is particularly important when dealing with multiple opponents.

</div>

<div class="handbook-section" markdown>

## ✨ 06 — Flow System

<badge color="warning">Provisional — under consideration</badge>

### 6.1 Overview

Flow is a proposed combat performance mechanic that measures the player's ability to transition between defence, control and offence.

The system is intended to reward effective combat decisions rather than simple attack frequency.

### 6.2 Flow Generation

Potential sources of Flow include:

- Successful defensive interceptions.
- Immediate counterattacks.
- Maintaining offensive pressure.
- Successful defensive-to-offensive transitions.

### 6.3 Flow Reduction

Potential reductions include:

- Taking damage.
- Repeatedly missing attacks.
- Being interrupted during combinations.
- Remaining passive for extended periods.

### 6.4 Flow Thresholds

The current proposal identifies:

| Flow | Intended Effect |
|---|---|
| 0–75% | Standard combat |
| 75–100% | Access to special finishing sequences |

The relationship between the 75% threshold and maximum Flow still needs to be clarified.

### 6.5 Maximum Flow

At maximum Flow, the player may initiate a cinematic finishing sequence.

These sequences should combine multiple Wing Chun-inspired techniques into a continuous attack and reward effective combat performance.

The Flow system is not yet confirmed and should be validated through prototyping.

</div>

<div class="handbook-section" markdown>

## 👤 07 — Enemy Combat System

### 7.1 Overview

Enemy behaviour should provide opportunities for the player to use offensive, defensive and movement mechanics.

Enemies should create pressure while remaining readable and understandable.

Their behaviour should support the four combat design pillars.

### 7.2 Enemy Attack Behaviour

Enemy attacks should have three recognisable stages.

**Preparation**

The enemy prepares an attack. Body positioning, stance and limb movement should communicate the incoming threat.

**Attack**

The enemy commits to the intended strike, kick or other offensive action. The animation should communicate its direction, speed and potential impact.

**Recovery**

The enemy briefly recovers before returning to a defensive stance. This creates an opportunity for the player to counterattack or reposition.

Preparation time and recovery duration should depend on the type and difficulty of the attack.

### 7.3 Enemy Attack Indicators

Enemy body language and animation should be the primary way of communicating incoming attacks.

Potential indicators include:

- Shifts in body weight.
- Changes in stance.
- Attacking limb positioning.
- Distinct attack wind-ups.
- Audio cues.

Additional visual indicators may be explored for particularly dangerous or specialised attacks, but should be used sparingly.

### 7.4 Enemy Attack Types

Potential attack types include:

- Quick attacks.
- Heavy attacks.
- Multi-hit combinations.
- Attacks from different directions.
- Close-range attacks.
- Attacks that require repositioning or evasion.

Exact attack types and defensive responses will be refined during prototyping.

### 7.5 Enemy Reactions

Enemies should react appropriately to player actions.

The system should support:

- Light hit reactions.
- Heavy hit reactions.
- Attack interruption.
- Stagger reactions.
- Reactions to redirected attacks.
- Reactions to successful parries.
- Knockdowns and recovery.
- Finishing sequence reactions.

### 7.6 Initial Enemy Archetypes

**Basic Attacker**

A straightforward enemy with readable attacks, intended to help players learn the fundamental mechanics.

**Aggressive Attacker**

An enemy that applies more consistent pressure, encouraging defensive techniques, counterattacks and positioning.

Additional archetypes may be explored after the core combat system has been established.

### 7.7 Enemy Design Considerations

- Attacks should be readable and distinguishable.
- Timing should give the player a reasonable opportunity to respond.
- Enemy reactions should be consistent.
- Recovery windows should create opportunities for counterattacks.
- Difficulty should come from behaviour, timing and pressure rather than simply increasing health and damage.
- Behaviour should remain understandable when multiple opponents are present.

</div>

<div class="handbook-section" markdown>

## 🔄 08 — Combat States and Transitions

### 8.1 Overview

The combat system requires defined player and enemy states to manage how actions begin, continue, interrupt and transition.

The final state structure will be established during technical planning.

### 8.2 Player Combat States

The current design identifies:

- Neutral.
- Movement.
- Attacking.
- Defending.
- Counterattacking.
- Evading.
- Staggered.
- Knocked Down.
- Recovering.
- Finishing.

### 8.3 Action Transitions

| Current Action | Possible Transition | Purpose |
|---|---|---|
| Quick attack | Quick attack | Chain punching |
| Quick attack | Defensive action | Respond to incoming threats |
| Successful Pak Sao | Offensive follow-up | Exploit redirected attack |
| Successful Bong Sao | Offensive follow-up | Counterattack after parry |
| Successful evasion | Offensive action | Exploit an avoided attack |
| Enemy attack | Enemy recovery | Create a response opportunity |
| Player hit reaction | Recovery | Return to control |

These transitions describe intended behaviour. Exact input windows and restrictions remain subject to testing.

### 8.4 Interruption and Cancellation Rules

**Player attack cancellation**

- Standard light attacks can be cancelled into defensive actions.
- Heavy attacks follow the same defensive cancellation rules.
- Grabs cannot be cancelled into defensive actions once initiated.

**Defensive actions interrupting enemies**

- Only successful parries interrupt enemy attacks.
- Standard blocks prevent or reduce damage but do not automatically interrupt the enemy's attack.
- Dodging avoids attacks but does not automatically interrupt the enemy.

**Enemy attacks interrupting the player**

- Enemy attacks can interrupt the player's offensive actions when they successfully connect.
- This applies to both light and heavy attacks.
- The player transitions into an appropriate hit reaction.

**Dodge commitment**

- Dodging cannot be cancelled into another action once initiated.
- The player must complete the dodge movement.
- Another dodge cannot begin before the designated completion state.
- A recovery period follows the dodge.

**Finishing sequence protection**

- Finishing sequences cannot be cancelled once initiated.
- Enemy attacks cannot interrupt the sequence.
- Player defensive inputs are ignored during the cinematic.
- Normal combat control returns when the sequence finishes.

**Simultaneous inputs**

- Defensive inputs should take priority over new offensive inputs during cancellable attack states.
- Committed actions such as dodging and finishing sequences cannot be overridden.
- Conflicting actions should not trigger from a single input sequence.
- The system should evaluate defensive timing against incoming hit detection.

</div>

<div class="handbook-section" markdown>

## 💥 09 — Damage, Hit Detection and Reactions

### 9.1 Hit Detection

The system must determine when an attack successfully connects with an opponent.

Requirements include:

- Attack hit detection.
- Attack range and reach.
- Player and enemy collision.
- Detection of incoming attacks.
- Prevention of unintended repeated hits during one attack.
- Interaction between hit detection and defensive actions.
- Handling of missed or interrupted attacks.

The final technical approach remains to be determined.

### 9.2 Damage

Damage rules should account for:

- Quick attack damage.
- Heavy attack damage.
- Enemy attack damage.
- Damage prevention or reduction through defence.
- Damage during interruptions.
- Damage during contextual attacks and finishing sequences.

Damage values will be balanced through prototyping and playtesting.

### 9.3 Hit Reactions and Impact

Potential reactions include:

- Light impact.
- Heavy impact.
- Stagger.
- Interruption.
- Knockback.
- Knockdown.
- Recovery.

The intensity of a reaction should reflect the action that caused it.

### 9.4 Combat Feedback

Combat feedback should communicate the result of player actions through:

- Distinct impact sounds.
- Different reactions for blocked, parried and successful attacks.
- Visual feedback for defensive timing.
- Clear enemy reactions when interrupted.
- Appropriate camera response.
- Feedback when Flow changes, if implemented.

Feedback should reinforce the mechanics without obscuring important gameplay information.

</div>

<div class="handbook-section" markdown>

## 👥 10 — Multiple Opponents

The combat system should support encounters where the player faces multiple enemies.

### 10.1 Targeting

The lock-on system should support:

- Selecting an individual opponent.
- Maintaining a target while moving.
- Switching between nearby enemies.
- Handling defeated or out-of-range targets.
- Camera behaviour when several enemies are present.
- Preventing sudden or confusing target changes.

### 10.2 Enemy Positioning and Pressure

The system should consider:

- Enemies approaching from different directions.
- Appropriate spacing between enemies.
- Preventing all enemies from attacking simultaneously without readable opportunities.
- Opportunities for the player to reposition.
- Off-screen threats.
- Combat readability during crowded encounters.

</div>

<div class="handbook-section" markdown>

## 🌆 11 — Contextual Actions and Environmental Interactions

**Intended input:** Circle.

Contextual actions and environmental interactions support the Cinematic Brutality pillar.

Potential uses include:

- Contextual attacks.
- Environmental attacks.
- Situational interactions with enemies.
- Finishing interactions where appropriate.

The environment may allow players to use nearby objects, direct enemies into objects or perform attacks against environmental surfaces.

Interactions should:

- Be available only when activation conditions are met.
- Provide clear feedback when available.
- Fit the character's fighting style.
- Feel impactful without replacing the core combat system.
- Account for the positioning of the player, enemy and relevant object.

The exact interactions required for the initial experience remain undecided.

</div>

<div class="handbook-section" markdown>

## 🎬 12 — Finishing Sequences

### 12.1 Overview

Finishing sequences are intended to provide cinematic rewards for effective combat performance.

They may be connected to the Flow system and should showcase Wing Chun-inspired techniques in a visually satisfying sequence.

### 12.2 Activation

The current proposal links finishing sequences to maximum Flow.

The activation input, eligible enemy conditions and availability rules remain to be determined.

### 12.3 Presentation

Finishing sequences should consider:

- Player and enemy positioning.
- Animation synchronisation.
- Transition into and out of the sequence.
- Camera positioning and movement.
- Sound and impact feedback.
- Enemy reactions.
- Return to standard gameplay.

Once initiated, the sequence is committed and cannot be interrupted.

</div>

<div class="handbook-section" markdown>

## 🎥 13 — Combat Camera

The game uses an over-the-shoulder camera.

The player controls the camera using the Right Stick and can focus on an opponent using lock-on.

The camera should:

- Maintain a clear view of the player and current opponent.
- Support close-range combat.
- Communicate the player's position relative to enemies.
- Provide awareness of nearby threats.
- Respond smoothly to camera input.
- Work reliably alongside lock-on.

Camera effects may be used during heavy attacks, successful parries, interruptions, knockdowns, contextual actions and finishing sequences.

These effects should not interfere with control or combat readability.

</div>

<div class="handbook-section" markdown>

## 🧠 14 — Combat Progression and Player Mastery

### 14.1 Philosophy

The current progression philosophy focuses on player skill and mastery.

Players should become more effective through learning mechanics, recognising enemy behaviour, improving timing and making better decisions.

### 14.2 Player Learning

The combat system should encourage players to improve their understanding of:

- Attack timing.
- Defensive timing.
- Differences between defensive techniques.
- Offensive follow-ups.
- Enemy attack patterns.
- Effective positioning.
- Managing multiple opponents.
- Maintaining and building Flow, if implemented.

### 14.3 Progression Considerations

Potential progression elements include:

- Unlocking additional techniques.
- Learning new combinations.
- Expanding offensive transitions.
- Introducing additional defensive options.

The exact progression structure has not been finalised. Any progression system should preserve the importance of player execution.

</div>

<div class="handbook-section" markdown>

## ⚔️ 15 — Combat Encounter Requirements

Combat encounters should provide opportunities for players to use and develop their understanding of the combat system.

Encounters may vary through:

- Number of opponents.
- Enemy archetypes.
- Available fighting space.
- Environmental objects.
- Enemy attack patterns.
- Contextual action opportunities.
- Difficulty and intensity.

Early encounters should introduce fundamental mechanics clearly. Later encounters may place greater demands on timing, positioning and understanding of enemy behaviour.

Difficulty should be based on behaviour, timing, combinations and pressure while keeping attacks readable and responses fair.

</div>

<div class="handbook-section" markdown>

## 🧪 16 — Combat Design Validation

The combat system should be tested throughout development to ensure it supports the intended design pillars.

| Pillar | Evaluation Question |
|---|---|
| Efficiency | Do attacks and defensive movements feel direct and responsive? |
| Continuous Pressure | Do successful defensive actions create meaningful opportunities to counterattack? |
| Cinematic Brutality | Do attacks, enemy reactions and finishing sequences communicate physical impact? |
| Player Mastery | Does learning enemy behaviour and improving execution lead to better performance? |

### 16.1 Playtesting Considerations

Testing should evaluate:

- Whether controls feel responsive and understandable.
- Whether attacks connect consistently.
- Whether defensive timing feels fair.
- Whether Pak Sao and Bong Sao feel distinct.
- Whether defensive actions lead naturally into offence.
- Whether enemy attacks are readable.
- Whether enemy reactions communicate the result of player actions.
- Whether movement and positioning feel effective.
- Whether multiple opponents can be managed.
- Whether Flow rewards the intended behaviour, if implemented.
- Whether finishing sequences feel rewarding.
- Whether combat remains readable during intense encounters.

### 16.2 Iteration

The system may require adjustments to:

- Input timing.
- Animation timing.
- Attack speed and range.
- Recovery duration.
- Defensive windows.
- Enemy behaviour.
- Damage values.
- Flow generation and reduction.
- Camera behaviour.
- Audio and visual feedback.

Changes should be evaluated against the original design pillars.

</div>

<div class="handbook-section" markdown>

## 🔭 17 — Outstanding Design Decisions

The following points require confirmation or further refinement.

| Area | Outstanding Decision |
|---|---|
| Controller layout | Confirm final input assignments. |
| Pak Sao | Follow-up input specified as Cross/X; confirm alongside other uses of that input. |
| Bong Sao | Follow-up input specified as Cross/X; confirm alongside other uses of that input. |
| Defensive inputs | Clarify how held L1 blocking and timed Bong Sao parrying coexist. |
| R1 | Confirm whether this is exclusively Lap Sao initially or also includes other trap/arm-control behaviour. |
| Defensive follow-ups | Confirm whether follow-ups are input-based, automatic or context-sensitive. |
| Combat states | Confirm final player and enemy states. |
| Attack cancellation | Define exact cancellation windows and conditions. |
| Enemy behaviour | Define attack patterns, recovery windows and reactions. |
| Multiple opponents | Define target switching and enemy attack frequency. |
| Flow | Decide whether the system will be implemented. |
| Flow thresholds | Clarify the 75% threshold and maximum Flow relationship. |
| Finishing sequences | Define activation conditions and eligible enemies. |
| Contextual actions | Define Circle's intended uses. |
| Environmental interactions | Confirm which interactions are required initially. |
| Progression | Define whether techniques or combinations will be unlocked. |
| Camera | Define behaviour during multiple-opponent encounters. |
| Damage and health | Establish initial values and balancing rules. |

</div>

<div class="handbook-section" markdown>

## 🚀 18 — Initial Combat Prototype Requirements

### 18.1 Objective

The initial combat prototype should establish whether the fundamental combat experience is enjoyable, responsive and consistent with the four design pillars.

### 18.2 Core Prototype Features

The initial prototype should aim to include:

- Basic player movement and positioning.
- Combat stance and idle.
- Lock-on and target tracking.
- Quick attacks.
- Heavy attacks.
- Basic attack combinations.
- A basic enemy capable of attacking the player.
- Enemy attack preparation and recovery.
- Basic blocking.
- Basic hit detection and damage.
- Player and enemy hit reactions.
- A simple combat environment.

### 18.3 Subsequent Prototype Features

Once the fundamentals work, the prototype may expand to include:

- Pak Sao.
- Bong Sao.
- Defensive-to-offensive transitions.
- Evasion and refined footwork.
- Additional enemy behaviours.
- Multiple-opponent encounters.
- Flow generation and reduction.
- Finishing sequences.
- Contextual and environmental actions.

### 18.4 Prototype Evaluation

The prototype should be evaluated against these questions:

- Does the player feel responsive and in control?
- Does attacking feel direct and impactful?
- Does defending create opportunities to counterattack?
- Can the player understand and react to enemy attacks?
- Does combat encourage the player to maintain pressure?
- Does the system reward timing and positioning?
- Does combat feel recognisably different from a traditional action brawler?

The prototype should demonstrate the intended experience, not simply prove that the mechanics function technically.

</div>

<div class="handbook-callout handbook-callout--success" markdown>

**Document Intent**

This document establishes the intended gameplay behaviour of the combat system. It guides gameplay design, animation planning, technical implementation and prototype development.

Detailed animation assets and technical implementation requirements are maintained in their respective documents.

</div>

<div align="center" markdown>

*Precision. Pressure. Mastery.*

**STAY CONSISTENT. KEEP IT COSMIC.**

**STARLIGHT STUDIOS** 🌠

</div>