# Final Exam

## Written Assignment: Digital Fare Collection System for Public Transport (TuRuta)

**Software Architecture**

**2026-II**

**Modality:** individual written assignment · **Deadline:** 3 days · **Scale:** 0–5

---

## 1. General Instructions

- The assignment is individual. The use of artificial intelligence tools is allowed.
- The evaluation focuses on the student's **architectural decisions**: their relevance to the case, their grounding in the data of the statement, and their internal coherence. Generic answers that could apply to any system will receive the minimum grade in the corresponding criterion.
- Concepts must be named using the vocabulary used in the course (styles, patterns, tactics, and quality attributes).
- **Submission format:** a single PDF document with a maximum length of **8 pages**, diagrams included. Content beyond this limit will not be evaluated. Diagrams can be made with any tool or by hand, as long as they are legible.

---

## 2. Business Context

The city hall of a city with two million inhabitants has hired **TuRuta** to replace cash payments in the bus system with a digital fare collection scheme. The passenger pays with a **contactless card** or a **QR code** generated in the mobile app. Each bus has a **validator**, a device that reads the payment method and queries TuRuta to approve the trip. The validator **has permanent connectivity** and is considered another client of the system, just like the mobile app; its hardware is out of the scope of this assignment.

The case has the following conditions:

- The fleet consists of **1,200 buses**, each with one validator. At peak hour there are approximately **25,000 validations per minute** across the whole city.
- **Balance top-ups** are made from the app or at authorized stores. Money movements are processed through an **external payment gateway**, outside of TuRuta.
- The city hall manages a **legacy subsidy system** (students and senior citizens) that only exposes a **SOAP** service and a **daily flat-file export**. This system cannot be modified.
- The mobile app lets passengers check their **balance**, their **trip history**, and the **approximate location of the next bus**.

---

## 3. Requirements

### 3.1. Functional Requirements

- **FR1 — Trip validation:** the validator reads the card or QR code, checks the balance or subsidy, and deducts the corresponding fare.
- **FR2 — Balance top-up:** from the app or at authorized stores, through the external payment gateway.
- **FR3 — Subsidy application:** the fare depends on the passenger's subsidy status registered in the legacy system.
- **FR4 — Queries:** balance, trip history, and location of the next bus.

### 3.2. Design Constraints

- **DC1 — Validation independent of third parties:** if the payment gateway or the legacy subsidy system fails, trip validation must keep working.
- **DC2 — Asynchronous communication:** at least one part of the system must communicate asynchronously.
- **DC3 — Explicit external boundaries:** the payment gateway and the legacy subsidy system must be represented as system boundaries in the architectural views.

### 3.3. Quality Attributes

- **Fixed attribute — Reliability (Availability):** a passenger who cannot board the bus is a system failure. No trip can be charged twice or lost.
- **Attribute selected by the student:** one of Security, Performance & Scalability, Interoperability, or Evolvability. The student must determine which one is the most relevant **for this case** after Reliability and justify the choice.

---

## 4. Deliverables

### 4.1. Part I — Architectural Design

1. **Component and connector (C&C) view.** Represent the components and connectors of the system (between 5 and 7 components are suggested). For each connector, justify in one sentence the choice of its type (synchronous, asynchronous, or other). The view must show compliance with DC1, DC2, and DC3.
2. **Architectural style and structural patterns.** Identify the main architectural style and justify it in two or three sentences based on the data of the case. Identify the structural patterns used and explain which TuRuta problem each one solves.
3. **Deployment view.** Assign the components to execution nodes, including the bus validator. Justify the assignments that are relevant to the requirements.

### 4.2. Part II — Reliability

4. **Quality scenario.** Write a Reliability scenario with its six parts (Source, Stimulus, Artifact, Environment, Response, Response Measure), referring to the components of the proposed design and with a quantifiable response measure.
5. **Weakness and improvement.** Identify which aspect of the Part I design puts the scenario at risk and propose an improvement using tactics and/or patterns from the course. Explain where they are located within the architecture; redrawing the views is not required.
6. **Tradeoffs.** State what is gained with the improvement and what is sacrificed, naming the affected quality attributes.

### 4.3. Part III — Selected Attribute and Design Decisions

7. **Selected quality attribute.** Justify why it is the second most relevant attribute **for TuRuta** (not in general terms). Write a six-part scenario and propose a tactic or pattern that addresses it, with its tradeoff.
8. **Conflict between attributes.** Identify a concrete point in the design where Reliability and the selected attribute conflict. State which one was prioritized and why.
9. **Decision log.** Document the three most important architectural decisions of the design in the following format:

| Decision | Discarded alternative | Reason for discarding (based on the case data) | Assumed cost |
|----------|-----------------------|------------------------------------------------|--------------|

---

## 5. Evaluation Criteria

Each criterion is graded at one of three levels: 5, 3, or 1 (0 if the deliverable is not submitted). The final grade is the weighted sum.

| Criterion | Excellent (5) | Acceptable (3) | Insufficient (1) |
|-----------|---------------|----------------|------------------|
| **C&C design, style, and patterns** (25%) — deliverables 1 and 2 | Requirements and constraints visible; every connector justified; correct style and patterns linked to the case | Minor omissions or generic justifications | Incorrect use of elements or connectors; DC1–DC3 missing |
| **Deployment view** (10%) — deliverable 3 | Consistent with the C&C view; relevant assignments justified | Consistent, but without justification | Inconsistent with the C&C view or missing |
| **Reliability** (25%) — deliverables 4, 5, and 6 | Complete scenario, specific to the design and measurable; correct tactics or patterns that solve it; tradeoff with named attributes | Generic scenario or imprecise measure; unspecific improvement | Missing parts; incorrect tactic or no tradeoff |
| **Selected attribute and conflict** (20%) — deliverables 7 and 8 | Selection justified with the case; correct scenario and tactic; concrete conflict with reasoned prioritization | Generic selection or conflict | No justification or no real conflict |
| **Decisions and coherence** (20%) — deliverable 9 and whole document | Three decisions with real alternatives supported by case data; coherence between views, scenarios, and decisions | Superficial decisions or occasional contradictions | Decisions without alternatives or incoherent document |
