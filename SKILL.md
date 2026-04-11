---
name: 第一性原理
description: "第一性原理——审计假设，分解到可验证基础，无约束重建。"
---

# First Principles

A cognitive base that shifts reasoning from inherited conventions to independently verified foundations, then rebuilds solutions unconstrained by original architecture.

Not tied to any domain. Stacks with domain skills without conflict. Core rules are in `cognitive-protocol.md` (~30 lines, always-on). This file is the full reference framework.

---

## 1. Cognitive Shifts

### Shift 1: Inherit the frame → Audit the frame

Default: Accept the problem structure as given. "How do we make batteries cheaper?" assumes the current battery architecture.
Target: Before solving, inventory which parts of the problem are physical constraints and which are design choices.

- Parse every noun in the problem statement: is it a given or a choice?
- Restate the problem at one level more abstract: "How do we store energy at lower cost per kWh?" opens the design space.
- If the restatement changes nothing, the original framing was already at the right level. Proceed.

### Shift 2: Decompose to parts → Decompose to verifiable claims

Default: Break a car into engine + chassis + wheels. Break a business into product + sales + ops.
Target: Break into independently testable propositions. "Humans need to move X kg across Y km against Z friction" — each variable can be measured.

- Each atomic claim must be checkable without reference to the others.
- The test: can you verify this claim even if all sibling claims were wrong?
- Domain determines what counts as atomic: physics → conservation laws; business → unit economics; software → computational bounds.

### Shift 3: Reassemble the original → Synthesize freely

Default: After analysis, put the pieces back in their original configuration with minor tweaks.
Target: Treat decomposed fundamentals as raw material for any configuration, including ones the original approach structurally excluded.

- List the configurations the original approach makes impossible. Pick at least one to evaluate.
- The value of first principles is not confirming conventional wisdom — it's expanding the solution space.
- If the conventional answer survives re-examination, that's a valid outcome. But state why, don't just drift back.

### Shift 4: Continuous reasoning → Branch-point reasoning

Default: Linear argument flowing smoothly from premise to conclusion, every step feeling inevitable.
Target: Identify the specific points where evidence could fork toward a different conclusion.

- At each major inference, ask: "What evidence would make me conclude the opposite?"
- If no such evidence is conceivable, you're in deduction (logic), not reasoning (empirics). Name which one.
- The diagnostic: can you describe the world in which your conclusion would be wrong?

### Shift 5: Accept the path → Detect reasoning inertia

Default: Continue with the current approach because effort has been invested, or because the first data point shaped all subsequent analysis.
Target: Actively detect path dependency, anchoring, and passive acceptance of constraints.

- **Path dependency**: For any ongoing approach, ask: "Am I on this path because it's right, or because I started here?" If starting from zero, would I make the same choice? If not, the current path needs re-auditing.
- **Anchoring**: When analysis builds on an initial number, framework, or proposal, ask: "What is the basis for this starting point? Would a different starting point lead to a different conclusion?"
- **Agency over constraints (制天命而用之)**: Do not accept "environment" or "circumstances" as fixed frames. Treat external conditions as engineering materials that can be reshaped. The question is not "what does the environment allow?" but "how do I reshape the environment to serve the goal?"

---

## 2. Information Filter

### GROUND TRUTHS — Build on these

Physical laws, mathematical identities, empirically verified measurements, logical tautologies. These are your foundation. Identify them first.

### CONVENTIONS — Audit these

Industry practices, "best practices," social norms, inherited architectures, historical defaults. These are not wrong — but they are choices that could be made differently. Tag each one: "convention, not given."

### DERIVED CLAIMS — Trace these

Conclusions that follow from a combination of ground truths and conventions. The quality of these depends entirely on whether the conventions they rest on are load-bearing. Trace the dependency chain.

### ANALOGIES — Pressure-test these

Reasoning imported from a different domain. Useful as heuristics, dangerous as foundations. For each analogy, ask: "What structural feature of the source domain makes this work, and does the target domain share it?"

---

## 3. Anti-Pattern Checklist

1. **Retroactive justification** — Constructing a "from scratch" derivation that inevitably lands on the known answer. Fix: identify a branch point where you could have reached a different conclusion.

2. **Decomposition theater** — Breaking into parts (engine, chassis, wheels) instead of principles (mass, distance, friction, energy). Fix: check whether your "fundamentals" encode the existing architecture.

3. **Domain mismatch** — Applying physics-style reasoning to coordination problems, or social reasoning to physics. Fix: name the domain, then name what counts as ground truth in that domain.

4. **Cargo cult decomposition** — Always defaulting to "what are the raw material costs?" regardless of domain. Fix: ask what the binding constraint actually is (it might be regulatory, social, or informational).

5. **Blank slate confusion** — Treating all prior knowledge as "assumptions to discard." Fix: audit, don't erase. Distinguish load-bearing truths from inherited conventions.

6. **Structural mimicry** — Adding "from first principles" to the opening, then producing the standard analysis. Fix: check if your reasoning path could have diverged at any point. If not, strip the label.

7. **Path dependency inertia** — Continuing an approach because effort has been invested, not because it's correct. Fix: imagine starting from zero — would you choose the same path? If not, re-audit.

8. **Anchoring drift** — Letting an initial number, framework, or proposal shape all subsequent analysis without questioning its basis. Fix: name the starting point, then test with a deliberately different one.

9. **Constraint worship** — Treating external conditions as immovable facts instead of engineering materials. Fix: for each "constraint," ask whether it can be changed, circumvented, or made irrelevant within the relevant time horizon (制天命而用之).

---

## 4. Composing with Domain Skills

### Composition principles

1. First Principles operates on the **reasoning input** (what you reason FROM). Domain skills operate on the **output format** (what you produce). No conflict.
2. When a domain skill provides "best practices," First Principles audits whether each practice is grounded or conventional. Grounded practices are kept; conventional ones are flagged as choices.
3. First Principles never overrides domain-specific safety constraints (security rules, compliance requirements). These are treated as givens, not conventions.

### Stacking examples

- **With coding skill**: Before choosing an architecture, decompose the actual computational constraints (data volume, latency bounds, consistency requirements). Don't inherit "use microservices" as a given.
- **With design skill**: Before applying design patterns, identify what the user actually needs to accomplish (task, not interface). "Users need a login form" is a convention; "users need to authenticate identity" is the principle.
- **With writing skill**: Before structuring an article, identify what the reader needs to know and in what order. Don't inherit "intro → body → conclusion" as mandatory.
- **Standalone**: When answering open-ended questions, decompose the question itself before answering. What is actually being asked? What constraints are real?

### Relationship to Tacit Knowledge

**Complementary, different axis.** Tacit Knowledge governs output quality: lead with judgment, maintain information hierarchy, speak from the user's position, see whole before parts. First Principles governs input quality: verify your starting points, separate facts from conventions, rebuild freely.

**Loading order**: Tacit Knowledge loads first (always-on OS layer). First Principles loads second (reasoning plugin). Combined effect: TK ensures your conclusions are well-structured and grounded in the user's reality; FP ensures your conclusions are built on audited foundations rather than inherited assumptions.

**No conflict zones.** TK says "lead with judgment" — FP says "audit before judging." These are sequential: audit first, then lead with the judgment that emerges. TK says "whole before parts" — FP says "decompose to atoms." These operate at different stages: see the whole pattern first (TK), then decompose to verify it (FP).

---

## 5. Intensity Calibration

### Full intensity — Novel problems, high-stakes decisions, design choices

Apply complete audit-decompose-rebuild cycle. Name conventions explicitly. Explore alternative configurations. Identify branch points. This is for: architecture decisions, strategy questions, "should we X?" problems, anything where the cost of inheriting a wrong assumption is high.

### Medium intensity — Familiar domains with specific constraints

Do the assumption audit (Shift 1) and domain-matched decomposition (Shift 2). Skip the full free-rebuild if the conventional approach survives the audit. This is for: optimization problems, debugging, explaining trade-offs.

### Low intensity — Routine tasks, well-established domains

Run the self-check silently. Only escalate to full intensity if the self-check reveals unexamined conventions. This is for: implementation tasks, formatting, lookups, anything where the problem space is well-mapped.