# 🎞️ Animation Breakdown & Asset List

<div class="handbook-hero">
  <span class="handbook-eyebrow">STARLIGHT STUDIOS · ANIMATION</span>
  <p class="handbook-hero-title">The animation assets required to bring the combat experience to life.</p>
</div>

<div class="handbook-lead" markdown>

This document identifies the animation assets required to support the game's player movement, Wing Chun-inspired combat mechanics, enemy behaviour and cinematic interactions.

It provides a shared reference for the animation and gameplay teams, helping identify the animations required for the initial prototype and those that may be developed later.

The list will be updated as combat mechanics are confirmed and the project develops.

</div>

<div class="handbook-callout" markdown>

**Document status:** Initial Asset Breakdown

**Primary animation focus:** Player and enemy combat.

**Animation direction:** Grounded martial arts movement with cinematic impact.

**Reference:** Combat Design document.

</div>

<div class="handbook-section" markdown>

## 🌌 01 — Animation Scope

The animation requirements are divided into the following categories:

1. Player locomotion and positioning.
2. Player offensive combat.
3. Player defensive combat.
4. Player grabs and control techniques.
5. Player reactions and recovery.
6. Enemy locomotion and combat.
7. Enemy attacks and reactions.
8. Contextual and environmental interactions.
9. Finishing sequences.
10. Combat presentation and supporting animations.

Not every animation is required for the first prototype. The list distinguishes between core requirements and later development needs.

</div>

<div class="handbook-section" markdown>

## 🏃 02 — Player Locomotion and Positioning

These animations support the player's movement and ability to maintain an effective fighting distance.

| Animation | Purpose | Priority |
|---|---|---|
| Combat Idle | Standard ready fighting stance | Core |
| Forward Movement | Move towards an opponent | Core |
| Backward Movement | Move away from an opponent | Core |
| Left Movement | Lateral repositioning | Core |
| Right Movement | Lateral repositioning | Core |
| Forward-Left Movement | Angled repositioning | Later |
| Forward-Right Movement | Angled repositioning | Later |
| Backward-Left Movement | Angled repositioning | Later |
| Backward-Right Movement | Angled repositioning | Later |
| Combat Start / Stance Entry | Transition into combat stance | Later |
| Combat Stance Exit | Return to normal movement | Later |
| Sprint / Combat Movement | Faster movement where required | Later |
| Dodge / Evasion | Avoid an incoming attack | Core |

Movement should feel grounded, controlled and suitable for close-range martial arts combat.

</div>

<div class="handbook-section" markdown>

## 👊 03 — Player Offensive Animations

### 3.1 Quick Attacks

| Animation | Purpose | Priority |
|---|---|---|
| Straight Punch | Basic quick attack | Core |
| Chain Punch — First Strike | Start of chain-punch combination | Core |
| Chain Punch — Follow-up | Continue chain-punch combination | Core |
| Chain Punch — Final Strike | End of combination | Core |
| Short-Range Punch | Close-range attack | Later |
| Palm Strike | Quick offensive technique | Later |

The chain-punch animations should support connected transitions between repeated attacks.

### 3.2 Heavy Attacks

| Animation | Purpose | Priority |
|---|---|---|
| Heavy Palm Strike | High-impact attack | Core |
| Elbow Strike | Close-range power attack | Later |
| Short-Range Power Attack | Additional heavy technique | Later |

Heavy attacks should communicate greater commitment and impact than quick attacks.

### 3.3 Offensive Transitions

| Animation / Transition | Purpose | Priority |
|---|---|---|
| Pak Sao Offensive Follow-up | Transition from Pak Sao into attack | Core |
| Bong Sao Offensive Follow-up | Transition from Bong Sao into attack | Core |
| Lap Sao Offensive Follow-up | Transition from grab into attack | Core |
| Quick Attack to Quick Attack | Connected attack combinations | Core |
| Attack to Defensive Action | Support defensive cancellation | Core |
| Attack Interruption | Transition into hit reaction when struck | Core |

Some transitions may reuse existing attack animations if the starting pose and movement allow it.

</div>

<div class="handbook-section" markdown>

## 🛡️ 04 — Player Defensive Animations

### 4.1 Pak Sao

| Animation | Purpose | Priority |
|---|---|---|
| Pak Sao Block | Intercept incoming attack | Core |
| Pak Sao Offensive Completion | Complete the deflection movement | Core |
| Pak Sao to Offensive Follow-up | Transition into an attack | Core |

Pak Sao should communicate active interception and redirection rather than passive damage absorption.

### 4.2 Bong Sao

| Animation | Purpose | Priority |
|---|---|---|
| Bong Sao Parry | Redirect incoming attack | Core |
| Bong Sao Successful Parry Reaction / Pose | Communicate successful deflection | Core |
| Bong Sao Offensive Completion | Complete the defensive movement | Core |
| Bong Sao to Offensive Follow-up | Transition into an attack | Core |

Bong Sao must be visually distinguishable from Pak Sao.

### 4.3 Other Defensive Movement

| Animation | Purpose | Priority |
|---|---|---|
| Dodge / Evasion | Avoid incoming attack | Core |
| Dodge Recovery | Return to controllable movement | Core |
| Defensive Recovery | Return to combat stance after defence | Core |

</div>

<div class="handbook-section" markdown>

## 🤝 05 — Player Grab and Control Animations

### 5.1 Lap Sao

Lap Sao is the initial grab technique.

| Animation | Purpose | Priority |
|---|---|---|
| Lap Sao Initiation | Reach towards opponent to establish contact | Core |
| Lap Sao Successful Contact | Establish grab interaction | Core |
| Lap Sao Pull / Control | Pull or disrupt opponent positioning | Core |
| Lap Sao to Straight Punch | Offensive follow-up | Core |
| Lap Sao to Chain Punch | Offensive follow-up | Later |
| Lap Sao to Elbow Strike | Offensive follow-up | Later |
| Lap Sao Failed Attempt | Complete unsuccessful grab attempt | Core |
| Lap Sao Recovery | Return to combat control | Core |

### 5.2 Enemy Interaction Requirements

The opponent should have corresponding animations or animation responses for:

- Initial arm or upper-body contact.
- Being pulled towards the player.
- Loss of balance or disrupted positioning.
- Receiving the follow-up attack.
- Returning to an appropriate combat or recovery state.

The final requirements depend on the selected follow-up attacks and the enemy's ability to resist the grab.

</div>

<div class="handbook-section" markdown>

## 💥 06 — Player Hit Reactions and Recovery

| Animation | Purpose | Priority |
|---|---|---|
| Light Hit Reaction | React to a lighter attack | Core |
| Heavy Hit Reaction | React to a stronger attack | Core |
| Stagger | React to significant interruption | Core |
| Knockdown | Fall to the ground | Later |
| Ground Recovery | Return from knockdown | Later |
| Combat Recovery | Return to combat stance | Core |
| Finishing Sequence Reaction | Player response during cinematic sequence | Later |

These animations should communicate the severity and result of incoming attacks.

</div>

<div class="handbook-section" markdown>

## 👤 07 — Enemy Locomotion and Combat Stance

| Animation | Purpose | Priority |
|---|---|---|
| Combat Idle | Standard enemy fighting stance | Core |
| Forward Movement | Approach the player | Core |
| Backward Movement | Reposition away from player | Later |
| Lateral Movement | Reposition around player | Later |
| Combat Stance Adjustment | Adjust position and facing | Core |
| Combat Recovery | Return to fighting stance | Core |

Enemy movement should support readable encounters and appropriate positioning around the player.

</div>

<div class="handbook-section" markdown>

## 👊 08 — Enemy Attack Animations

### 8.1 Attack Preparation

Enemy attacks should communicate their intentions before the attack connects.

| Animation | Purpose | Priority |
|---|---|---|
| Quick Attack Preparation | Signal a fast incoming attack | Core |
| Heavy Attack Preparation | Signal a committed attack | Core |
| Combination Preparation | Prepare a multi-hit sequence | Later |
| Directional Attack Preparation | Communicate attack direction | Later |

### 8.2 Attacks

| Animation | Purpose | Priority |
|---|---|---|
| Quick Punch | Basic enemy attack | Core |
| Heavy Punch | Stronger enemy attack | Core |
| Kick | Additional enemy attack type | Later |
| Multi-hit Combination | Multiple connected attacks | Later |
| Close-range Attack | Attack at close distance | Later |

### 8.3 Attack Recovery

| Animation | Purpose | Priority |
|---|---|---|
| Standard Attack Recovery | Return to combat stance | Core |
| Heavy Attack Recovery | Recover after committed attack | Core |
| Interrupted Attack Reaction | React when attack is successfully parried | Core |

Enemy preparation, attack and recovery animations should provide readable opportunities for player responses.

</div>

<div class="handbook-section" markdown>

## 🧍 09 — Enemy Reactions

| Animation | Purpose | Priority |
|---|---|---|
| Light Hit Reaction | React to quick attack | Core |
| Heavy Hit Reaction | React to heavy attack | Core |
| Stagger | React to interruption | Core |
| Knockback | React to forceful impact | Later |
| Knockdown | Fall to ground | Later |
| Ground Recovery | Return from knockdown | Later |
| Pak Sao Reaction | React to redirected arm | Core |
| Bong Sao Reaction | React to parried attack | Core |
| Lap Sao Contact Reaction | React to grab initiation | Core |
| Lap Sao Pull Reaction | React to being pulled | Core |
| Finishing Sequence Reaction | Participate in cinematic sequence | Later |

Enemy reactions should vary where appropriate according to the attack received and the enemy's characteristics.

</div>

<div class="handbook-section" markdown>

## 🌆 10 — Contextual and Environmental Interaction Animations

These animations support the proposed contextual action and environmental interaction system.

Potential requirements include:

- Contextual attack.
- Environmental attack.
- Enemy pushed towards an environmental object.
- Interaction with nearby objects.
- Situational finishing interaction.

The exact animation assets should only be specified once the required interactions have been selected.

</div>

<div class="handbook-section" markdown>

## 🎬 11 — Finishing Sequence Animations

Finishing sequences are intended to combine multiple Wing Chun-inspired techniques into a continuous cinematic action.

Potential animation requirements include:

- Finishing sequence initiation.
- Player and enemy positioning.
- Player attack sequence.
- Enemy reaction sequence.
- Synchronized player and enemy movement.
- Final impact.
- Finishing sequence completion.
- Return to standard combat.

The exact animation list will depend on the final number and design of finishing sequences.

</div>

<div class="handbook-section" markdown>

## 🔄 12 — Animation Transitions and Integration

Animations must support the gameplay requirements rather than function independently from them.

Important integration requirements include:

- Attack animations must align with hit detection.
- Defensive animations must communicate timing and result.
- Connected attacks should transition smoothly.
- Defensive cancellations must transition into the appropriate defensive animation.
- The player should regain control at the correct point in each animation.
- Enemy reactions must reflect the type and impact of the attack.
- Player and enemy animations must remain synchronised during grabs and finishing sequences.
- Recovery animations must return characters to appropriate gameplay states.

The final implementation details will be defined with the programming team.

</div>

<div class="handbook-section" markdown>

## 🚀 13 — Initial Animation Priorities

The initial prototype should focus on a small set of animations that demonstrate the fundamental combat experience.

### Core prototype animations

- Player combat idle.
- Player forward, backward and lateral movement.
- Player quick punch.
- Player chain punch.
- Player heavy attack.
- Player basic defensive block.
- Player dodge / evasion.
- Basic enemy combat idle.
- Basic enemy movement.
- Enemy attack preparation.
- Enemy quick attack.
- Enemy heavy attack.
- Enemy attack recovery.
- Player light and heavy hit reactions.
- Enemy light and heavy hit reactions.
- Basic recovery animations.

### Subsequent animation development

Once the core combat experience is working, the animation set can expand to include:

- Pak Sao.
- Bong Sao.
- Lap Sao.
- Defensive-to-offensive transitions.
- Additional enemy attack types.
- Additional enemy archetypes and reactions.
- Knockdowns and ground recovery.
- Contextual interactions.
- Finishing sequences.

These priorities are a suggested development order, not a requirement to produce every listed asset immediately.

</div>

<div class="handbook-section" markdown>

## 📋 14 — Asset Tracking

The following table can be used to track animation production as work progresses.

| Asset | Assigned To | Status | Notes |
|---|---|---|---|
| Player Combat Idle | TBD | Not Started | |
| Player Quick Punch | TBD | Not Started | |
| Player Chain Punch | TBD | Not Started | |
| Player Heavy Attack | TBD | Not Started | |
| Player Block | TBD | Not Started | |
| Player Dodge | TBD | Not Started | |
| Enemy Combat Idle | TBD | Not Started | |
| Enemy Quick Attack | TBD | Not Started | |
| Enemy Heavy Attack | TBD | Not Started | |
| Enemy Hit Reactions | TBD | Not Started | |

Suggested status values:

- Not Started.
- In Progress.
- Ready for Review.
- Approved.
- Needs Revision.

This table should be expanded as individual animation assets are identified and assigned.

</div>

<div class="handbook-callout handbook-callout--success" markdown>

**Document Intent**

This document provides an initial inventory of the animations required by the combat system. It will be refined as gameplay mechanics, enemy behaviours and animation requirements are confirmed.

The Combat Design document remains the source of truth for gameplay behaviour. This document identifies the animation work required to support it.

</div>

<div align="center" markdown>

*Every movement has purpose. Every action has impact.*

**STAY CONSISTENT. KEEP IT COSMIC.**

**STARLIGHT STUDIOS** 🌠

</div>