---
title: CowHorse Game Design Document
game_type: choice-driven narrative with life simulation
platforms: []
created: 2026-12-28
updated: 2026-12-28
status: discovery
---

# CowHorse - Game Design Document

**Author:** BMad
**Game Type:** Choice-driven narrative with an outer life simulation. The Visual Novel guide informs the design of workplace episodes.
**Target Platform(s):** Mobile playtesting for the sample. Release platforms are open.

---

## Executive Summary

### Core Concept

CowHorse follows a university-to-work life route. At matching milestones, the route automatically opens a short workplace episode in which the player takes on a role, investigates a conflict through dialogue and materials, makes a choice, and sees its consequences. The episode returns the player to the life route without changing its five attributes.

### Target Audience

Students approaching graduation and people in their first three years of work.

### Unique Selling Points (USPs)

Recognizable workplace conflicts give players room to infer what each role wants and why. Different choices expose different information and tradeoffs. Workplace satire and character relationships encourage players to explore.

---

## Goals and Context

### Project Goals

Help players understand how organizations operate and how roles, interests, information, and accountability shape decisions. Use one playable sample to check whether players can interpret the situation from the episode itself.

### Background and Rationale

The upgrade keeps the existing life simulation around the workplace episodes, including its dice and five attributes. Episodes can put the player in different roles and focus on conflicts such as competing goals, resource allocation, unequal access to information, or the split between authority and accountability.

---

## Core Gameplay

### Game Pillars

1. Choices have local consequences. Key decisions change how characters react and events unfold. The ending makes those effects traceable to the player’s choices.
2. Workplace dynamics emerge from the situation. Players infer roles and interests from incomplete information, competing goals, resource limits, and the consequences of what people do.
3. Humor and characters drive exploration. Workplace satire, reversals, and relationships make players want to see how the situation could unfold.

### Core Gameplay Loop

Reach a life-route milestone, take on a workplace role, investigate the conflict, choose an action, see its local consequences, and return to the route.

In the sample, the ending scene shows how the characters respond. One short recap sentence follows the scene and connects the player's decision to its consequence before the player returns to the life route. The next episode offers a different conflict or role in which to apply that judgment.

### Win/Loss Conditions

{{win_loss_conditions}}

---

## Game Mechanics

### Primary Mechanics

An episode targets 2–4 minutes with one conflict and 1–2 key choices. Simpler episodes may be shorter. Choices can reveal different information. Randomness plays a minor role inside episodes.

### Controls and Input

{{controls}}

---

## Visual Novel Specific Design

### Branching Story Structure

Workplace branches resolve within the episode and converge at the return to the life route. In the sample, the player investigates exactly one of two leads before choosing how to report to the project lead. Four playable paths reach three endings. Broader route coverage and ending requirements are open.

### Choice Impact System

Investigation can reveal different evidence and unlock actions. Actions change character reactions and events within the episode. In the sample, each ending shows those effects in the scene and follows with a one-sentence recap of the consequence.

Each investigation option names what the player will do and what they hope to learn. The following scene reveals the evidence.

In the sample script, reviewing the original requirements unlocks the option to show both metrics side by side. Talking to Sales unlocks the option to separate the demo from the acceptance discussion. Either investigation leaves the player free to present as planned and address the discrepancy during questions.

### Route Design

The life route automatically opens an episode at the matching milestone. Episodes can put the player in different workplace roles. The exact sample insertion node and subsequent episode order are open.

### Character Relationship Systems

Open for design review. The confirmed pillars call for character relationships to drive exploration, and any persistent relationship mechanics still need a decision.

### Save/Load and Flowchart

After the recap, the sample proceeds directly to the life route. The ending screen has no replay option. Replay access elsewhere, skipping, saving, and branch records are open.

### Art Asset Requirements

Open for design review. The genre classification leaves presentation and asset choices open.

---

## Progression and Balance

### Player Progression

{{player_progression}}

### Difficulty Curve

{{difficulty_curve}}

### Economy and Resources

{{economy_resources}}

---

## Level Design Framework

### Level Types

The first playable sample, “Everyone Says It’s Fine” (大家都说没问题), sits on the computer science employment route between the first day and the probation review. The player takes the role of a project assistant. Two investigation paths each unlock a distinct action as well as the shared option to present as planned. Three endings surface the tradeoffs and return the player to the life route.

### Level Progression

{{level_progression}}

---

## Art and Audio Direction

### Art Style

{{art_style}}

### Audio and Music

{{audio_music}}

---

## Technical Specifications

### Performance Requirements

{{performance_requirements}}

### Platform-Specific Details

{{platform_details}}

### Asset Requirements

{{asset_requirements}}

---

## Development Epics

### Epic Structure

{{epics}}

---

## Success Metrics

### Technical Metrics

{{technical_metrics}}

### Gameplay Metrics

The mobile sample playtest checks episode duration and whether players can explain the roles and their motives. Proposed prompts ask why Sales wanted the meeting, why Engineering resisted changes, and whether the player wants to try the other investigation path. Pass thresholds are open.

---

## Out of Scope

{{out_of_scope}}

---

## Assumptions and Dependencies

Open design decisions include the exact insertion node, replay access outside the ending, skip rules, saving and records, release scope, and target platforms.

Source documents include the [upgrade brief](../../briefs/brief-cowhorse-2026-12-27/brief.md), [sample episode](../../briefs/brief-cowhorse-2026-12-27/sample-episode.md), [short script](../../briefs/brief-cowhorse-2026-12-27/short-script.md), [scope addendum](../../briefs/brief-cowhorse-2026-12-27/addendum.md), [first-release proposal](../../briefs/brief-cowhorse-2026-12-27/first-release-plan.md), and [brief decision log](../../briefs/brief-cowhorse-2026-12-27/.decision-log.md).
