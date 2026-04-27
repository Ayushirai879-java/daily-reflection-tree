# Design Rationale — Daily Reflection Tree

## 1. Approach

The objective of this assignment was to design a deterministic reflection system that translates psychological concepts into a structured and navigable decision tree. The key constraint was to avoid any use of AI at runtime and ensure that the system remains fully predictable and interpretable.

To address this, I approached the problem as a knowledge engineering task rather than a traditional software problem. The focus was on encoding behavioral insights into a fixed structure where each user interaction leads to a predefined outcome.

The design process began with understanding the required three axes of reflection and mapping them into a sequential conversational flow. The tree was first sketched conceptually to ensure logical progression and then implemented as structured data.

---

## 2. Psychological Framework

The system is grounded in three well-established psychological concepts:

**Locus of Control (Rotter)**
This axis evaluates whether individuals perceive outcomes as a result of their own actions (internal) or external circumstances (external). It forms the foundation for self-awareness and accountability.

**Contribution vs Entitlement**
This dimension reflects whether an individual focuses on creating value or expects outcomes independent of contribution. It is closely related to organizational behavior concepts such as discretionary effort and ownership.

**Radius of Concern (Self vs Others)**
Inspired by the idea of self-transcendence, this axis evaluates whether an individual’s perspective is limited to personal concerns or extends to others such as team members or customers.

These three axes were structured sequentially to create a progression from self-awareness to outward orientation.

---

## 3. Question Design

The effectiveness of the system depends primarily on the quality of its questions. Each question was designed to:

* Reflect realistic workplace scenarios rather than abstract concepts
* Provide clear and mutually exclusive options
* Capture behavioral tendencies instead of opinions
* Avoid leading or judgmental phrasing

Multiple iterations were performed to refine the options so that each choice represents a meaningful distinction. Care was taken to ensure that no option appears obviously “correct,” allowing for more honest responses.

---

## 4. Branching Logic

The system uses a signal-based approach to enable deterministic branching.

Each answer selected by the user generates a predefined signal, such as:

* axis1_internal or axis1_external
* axis2_contribution or axis2_entitlement
* axis3_self or axis3_others

These signals are accumulated in the system state throughout the interaction.

Decision nodes evaluate the relative dominance of these signals. For example, if internal signals exceed external signals, the system routes the user to a reflection associated with ownership and agency. Otherwise, it routes to a different reflection that encourages reconsideration of control.

This approach ensures that:

* The system remains fully deterministic
* Different users experience different paths
* The logic is transparent and auditable

---

## 5. Reflection Design

Reflections were designed to be constructive, neutral, and non-judgmental. The goal is to guide the user toward insight rather than evaluate or criticize behavior.

For each axis, multiple reflection paths were created based on branching outcomes. These reflections aim to:

* Reinforce positive behavioral patterns
* Gently highlight areas for improvement
* Encourage self-awareness without imposing conclusions

The tone is intentionally aligned with that of a thoughtful colleague rather than an authoritative system.

---

## 6. Determinism and Constraints

A key requirement was that the system must be fully deterministic. This was ensured through:

* Fixed-choice questions with no free-text input
* Predefined transitions between nodes
* Signal-based decision logic with no randomness
* No reliance on external APIs or models

As a result, the same sequence of inputs will always produce the same outputs, ensuring consistency and reliability.

---

## 7. Challenges

Several challenges were encountered during the design process:

* **Balancing depth and simplicity:** Creating meaningful questions without making the interaction too long or complex
* **Avoiding generic phrasing:** Ensuring questions and reflections remain specific and relevant
* **Maintaining neutrality:** Designing reflections that guide without judging
* **Structuring branching logic:** Ensuring that all possible paths remain coherent and meaningful

These challenges were addressed through iterative refinement and testing of different conversational flows.

---

## 8. Use of AI

AI tools were used during the design phase as a support mechanism for ideation and critique. Specifically, they were used to:

* Generate alternative question formulations
* Evaluate clarity and distinction between options
* Identify potential biases or ambiguities

However, all final decisions regarding structure, logic, and content were made manually. AI outputs were not directly incorporated without validation.

To mitigate hallucination risks, prompts were constrained to avoid speculative or unsupported claims, and all content was aligned with known psychological frameworks.

---

## 9. Potential Improvements

With additional time, the following enhancements could be explored:

* Increasing the depth of branching for more nuanced reflection paths
* Introducing dynamic summaries based on specific answer combinations
* Adding longitudinal tracking to observe behavioral patterns over time
* Expanding the tree to include additional dimensions of reflection

---

## 10. Conclusion

This project demonstrates how abstract psychological concepts can be translated into a deterministic, structured system. By encoding intelligence into a decision tree, the system provides a consistent and interpretable reflection experience.

The final design balances structure, psychological grounding, and usability, while strictly adhering to the requirement of determinism.
