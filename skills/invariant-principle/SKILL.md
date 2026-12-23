---
name: invariant-principle
description: Replace multiple one-off solutions with one general rule that holds across all scenarios. Use when designing or reviewing policies, workflows, or specs.
version: 2.2.5
---

# Invariant principle

Solve a class of problems with one General Rule built from an always-true outcome, instead of adding a One-off Path for each scenario.

## Terms

- **Invariant:** The always-true outcome that holds in every scenario.
- **General Rule:** The single rule that enforces the Invariant, including for scenarios nobody has met yet.
- **One-off Path:** A branch, state, exception, pause, or option built for one scenario. It leaves the next scenario open.
- **Guardrail:** A check, approval, or record that stops a harm the Invariant does not cover. Any Guardrail you write or change must be its own General Rule, built with these same steps.

## Steps

### 1. Scenarios
- **Known scenarios:** List every scenario the rule needs to handle, covering both scenarios to allow and scenarios to stop. Write one line per scenario stating what happens and what should happen.
- **Closest allowed scenario:** Add the scenario closest to a stopped scenario that must still be allowed. Without it, an overly broad rule could pass just by blocking everything. If your General Rule blocks this scenario, it fails step 5.
- **Finish when:** Every scenario states what should happen, and each known scenario names its source, such as a ticket, a review finding, an incident, or something an owner said.

### 2. Question
- Ask **why** each scenario happens before you ask how to handle it.
- Remove any scenario whose cause you can remove instead.
- **Finish when:** Every remaining scenario names its cause and still needs a rule.

### 3. Invariant
- **Draft and pick:** Write three candidate Invariants from different angles, then pick the one that targets the root cause across every remaining scenario.
- **Split only if forced:** If no single concrete sentence covers every scenario without turning vague or joining unrelated causes with "and", split the scenarios by root cause.
- **Test before keeping a split:** For each pair of groups, ask why of both root causes until the answers match, write the Invariant for that shared cause, and walk both groups' scenarios through it. Merge the pair if every scenario passes; otherwise run these steps once per remaining group.
- **Finish when:** The chosen Invariant is one sentence and enforcing it gives every scenario what should happen. If you split, each pair of groups shows its shared-cause Invariant and names the scenario that fails it.

### 4. General Rule
- Write the change as one General Rule that enforces the Invariant, built from moves the system already has.
- **Finish when:** The General Rule names its **trigger**, **who acts**, and **the action**, and names no single scenario.

### 5. Walk the scenarios
- Walk every remaining scenario from step 1, including the **closest allowed scenario**, through the General Rule and kept Guardrails.
- Walk the scenario behind each One-off Path or Guardrail you plan to delete.
- Walk two new scenarios meant to break the General Rule: one it should **stop** and one it should **allow**.
- **Pass:** The General Rule and kept Guardrails, as written, produce what should happen without a One-off Path, and go to a human only for their authority or an unrecorded fact.
- **Fail:** If the scenario behind a Guardrail you plan to delete fails, keep that Guardrail. If any other scenario fails, the General Rule broke, so go back to step 3.
- **Finish when:** Every scenario passes.

### 6. Delete
- Delete every One-off Path and every sentence the General Rule makes redundant.
- Delete a Guardrail only when you can name **the harm it stops** and **what in the General Rule stops that same harm**.
- **Finish when:** No One-off Path or redundant sentence remains, and each remaining Guardrail stops a harm the General Rule does not stop.

### 7. One source
- Write the General Rule in one place only.
- **Finish when:** Every other place that mentions it links to that single source instead of restating the General Rule.

## Output

Present what changes: the General Rule, what it removes, and any Guardrail deleted with what stops that harm now. If you split, show why one rule could not cover both groups.

**When reviewing a proposed General Rule:** Run steps 1 and 5 on its exact wording, then check steps 6 and 7. Keep the General Rule as written when it passes.

## Warning signs

Each sign points to a One-off Path where the Invariant is missing or wrong. When you see one, go back to step 1 and add the scenario behind it.

- **Failure count replaces a check:** A rule waits for a set number of failures when a direct check would show the cause at the first failure (e.g. sending a technician only after three failed router restarts, instead of sending one as soon as a line test shows a fault).
- **Fix breaks another scenario:** A fix for one scenario breaks another, because no single rule covers both (e.g. after an accidental deletion, removing everyone's delete button, which blocks routine cleanup, instead of sending every deleted file to a recycle bin first).
- **Same failure returns:** After a fix, a similar scenario still fails for the same reason, because the fix covered only the first scenario (e.g. adding a login check to one exposed page, only for another page to be exposed, instead of every page requiring login unless marked public).

## Example

**Bridge crossing.** A town kept adding a sign to its old bridge for each new kind of vehicle: no cement trucks, no buses, no tractors, and no moving vans. Each sign was a One-off Path.

- **Invariant.** No vehicle crosses that is heavier than the bridge can safely carry.
- **General Rule.** One sign states the weight limit, replacing the separate signs for each kind of vehicle. A vehicle at or under the limit crosses, and a heavier vehicle takes the other road.
- **Closest allowed scenario.** A small delivery truck under the limit must still cross. A ban on all trucks would have turned it away, so the town rejected that ban.
- **Kept Guardrail.** A height bar already stands before the bridge, and it stays. It stops a tall vehicle from hitting the bridge's overhead frame, a harm the weight limit does not stop.
