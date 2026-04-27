# Daily Reflection Tree — Deterministic Design

## Overview

This project implements a deterministic reflection system that guides a user through structured end-of-day self-assessment.

The system is built as a decision tree where:

* Each question has fixed options
* Each option leads to a predefined path
* The flow is fully deterministic

The objective is to encode behavioral and psychological insights into a structured, navigable format that produces consistent and interpretable outputs.

---

## Core Design Principle

The tree is the product.
All intelligence is encoded in the structure rather than generated dynamically.

* No AI usage at runtime
* No free-text inputs
* Same inputs always produce the same outputs

---

## Reflection Framework

The tree is structured across three psychological axes:

### Axis 1: Locus of Control

This axis evaluates whether the user attributes outcomes to external circumstances or recognizes their own role in shaping events.

### Axis 2: Contribution vs Entitlement

This axis examines whether the user focuses on contributing value or primarily on what they expect in return.

### Axis 3: Radius of Concern

This axis measures whether the user’s perspective is self-focused or extends to team, organization, or customers.

The axes are traversed sequentially to create a coherent and progressive reflection experience.

---

## Tree Structure

The tree is defined in:

tree/reflection-tree.json

Each node includes:

* `type`: Defines the role of the node (start, question, decision, reflection, bridge, summary, end)
* `text`: The content presented to the user
* `options`: Fixed choices for question nodes
* `next`: Deterministic transitions between nodes
* `signal`: Behavioral indicators recorded in state

---

## How the Tree Works

1. The session begins with a start node
2. The user answers a sequence of fixed-choice questions
3. Each selected option generates a signal associated with a behavioral axis
4. Signals are accumulated across the session
5. Decision nodes evaluate signal dominance and determine branching
6. Reflection nodes present insights based on the selected path
7. The session ends with a summary synthesizing key patterns

---

## Determinism

The system guarantees:

* No randomness in execution
* No external dependencies
* Fully traceable decision paths

This ensures reliability, consistency, and auditability.

---

## Node Types

| Type       | Purpose                                  |
| ---------- | ---------------------------------------- |
| start      | Initializes the session                  |
| question   | Presents fixed options to the user       |
| decision   | Routes flow based on accumulated signals |
| reflection | Provides contextual insight              |
| bridge     | Transitions between axes                 |
| summary    | Synthesizes overall behavior             |
| end        | Concludes the session                    |

---

## Diagram

The visual representation of the tree is available in:

tree/tree-diagram.md

This diagram illustrates the structure and branching logic across all three axes.

---

## Design Highlights

* Structured as a guided interaction rather than a survey
* Questions are grounded in realistic scenarios
* Reflections are neutral and non-judgmental
* Branching logic enables personalized yet deterministic outcomes

---

## Assignment Compliance

* Minimum 40 nodes implemented
* All three axes covered in sequence
* Multiple decision nodes included
* Signal-based state tracking implemented
* Deterministic branching ensured
* Structured and readable data format

---

## Author

Ayushi Rai
