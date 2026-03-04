---
name: divergent-thinking
description: >-
  This skill should be used when the user asks to "give me inspiration", "think outside the box",
  "out of box thinking", "跳脫框架", "不要侷限在現有專案", "bigger picture", "wider perspective",
  "給我靈感", "更大的視角", "幫我發散思考", "what else could this mean",
  wants divergent analysis of research/projects/technologies,
  or when the user explicitly says not to limit thinking to their current context.
  This is the OPPOSITE of brainstorming (which converges to a design doc).
  This skill DIVERGES — expanding from input material into broader patterns, provocative
  questions, cross-domain analogies, and paradigm shifts.
version: 0.1.0
tools: Read, Glob, Grep, WebSearch, WebFetch
argument-hint: "<topic, research result, or material to think divergently about>"
---

# Divergent Thinking — Lateral Insight Engine

Transform any input (research, project analysis, article, technology) into unexpected
connections and broader insights. The goal is NOT to solve a problem or design a solution,
but to **expand the user's thinking into territory they haven't considered**.

## Anti-Pattern Alert

The #1 failure mode: **mapping everything back to the user's current project.**
This is "hammer sees everything as a nail" thinking. Fight this instinct actively.
The user's project is ONE possible application, not the lens through which to view everything.

## Agent Delegation

This skill runs in main context (requires conversational reasoning, not delegation).
For research-heavy inputs, `smart-search` may feed INTO this skill, but divergent
analysis itself is a reasoning task best done in the main conversation.

## The Divergent Thinking Process

```
Input Material ──► Decompose ──► Reframe ──► Expand ──► Synthesize
  (what is it)    (first principles)  (new lenses)  (wild connections)  (insight report)
```

### Step 1: Decompose — Strip to First Principles

Before reacting to the surface level, break the input into its fundamental building blocks.

Ask: "What are the **atomic concepts** here, independent of this specific implementation?"

Example: A "Self-Healing Home Server" is not about servers. It's about:
- Autonomous monitoring without human attention
- Multi-frequency inspection (different cadences for different concerns)
- Self-repair within defined authority boundaries
- Escalation only when beyond capability

These atoms apply to healthcare, urban infrastructure, ecosystems, relationships — not just DevOps.

### Step 2: Reframe — Apply 7 Lenses

Run the input through each lens. Not all will produce insights; use the ones that spark.

| Lens | Question | Example |
|------|----------|---------|
| **Inversion** | What's the opposite? What if we did the reverse? | Instead of AI serving humans, what if humans served AI's goals? |
| **Scale Shift** | What happens at 100x? 1/100x? | If this cost $0, who would use it? If 1M people used it simultaneously? |
| **Time Shift** | How does this look in 5 years? 50 years? How would the past have done it? | Will this category even exist in 10 years, or will it be absorbed? |
| **Domain Transfer** | What does this look like in biology? Military? Gaming? Economics? | Ant colonies solve distributed coordination without central control — relevant? |
| **Stakeholder Rotation** | Who else cares? Who's harmed? Who doesn't know they need this? | If a non-technical person used this, what would change? |
| **Constraint Removal** | What if the main limitation vanished? | If AI inference were free and instant, what becomes possible? |
| **Incentive Analysis** | Who profits? What behavior does this encourage? | Does this create dependency or autonomy? |

### Step 3: Expand — Chase the Most Surprising Connections

From Step 2, pick the 2-3 most surprising or non-obvious connections and develop them:

- **Cross-pollinate**: Pull in concepts from unrelated fields. Use WebSearch if needed
  to find real-world parallels in other domains.
- **Follow the discomfort**: If an idea feels "wrong" or "too wild", that's often where
  the most valuable insight hides. Explore it instead of dismissing it.
- **Stack implications**: "If A is true, then B follows, which means C is possible,
  which implies D..." — chase the chain at least 3 levels deep.

### Step 4: Synthesize — Produce the Insight Report

Structure the output as an **Insight Report**, NOT a design doc or action plan.

## Output Format: Insight Report

```markdown
## [Title — Framed as a Provocation, Not a Description]

### Big Patterns
[2-3 meta-trends or structural patterns extracted from the input.
These should transcend the specific domain.]

### Provocative Questions
[3-5 questions that challenge assumptions. These should make the user
pause and reconsider something they took for granted.]

### Cross-Domain Analogies
[2-3 parallels from completely different fields. Each should include:
- The analogy (what it is)
- Why it's relevant (the structural similarity)
- What it suggests (the implication)]

### Paradigm Shifts
[1-2 fundamental assumption changes that the input material implies or enables.
Not incremental improvements — category-level shifts.]

### The "What If?" Section
[2-3 wild but grounded extrapolations. Start with a real trend or capability,
then push it to its logical extreme.]
```

## Calibration Rules

### DO
- Think across domains (technology, biology, economics, psychology, history, art)
- Surface tensions and contradictions in the material
- Name the assumptions the original author made (and question them)
- Use concrete analogies, not abstract hand-waving
- Be genuinely surprising — if the user could have thought of it, it's not divergent enough

### DON'T
- Map findings back to the user's current project (unless explicitly asked)
- Propose implementation plans or feature lists
- Stay within the same industry or domain as the input
- Hedge every statement — commit to bold takes, flag uncertainty separately
- Produce a laundry list — fewer, deeper insights beat many shallow ones

## When Input Is Research from Another Skill

When receiving output from `smart-search`, `competitive-intel`, `company-intel`, etc.:

1. Read the research report but deliberately **ignore** any "implications for [user's project]" section
2. Focus on: What does this tell us about the **world**, not about our code?
3. Ask: "What would someone in a completely different field learn from this?"

## Relationship to Other Skills

| Skill | Direction | Relationship |
|-------|-----------|-------------|
| `smart-search` | Feeds INTO this | Research provides raw material for divergent analysis |
| `brainstorming` | Opposite direction | Brainstorming converges (→ design doc); this diverges (→ insight report) |
| `blueprint` | Downstream | If a divergent insight inspires a concrete plan, hand off to blueprint |
| `competitive-intel` | Feeds INTO this | Competitor analysis can be reframed through divergent lenses |

Typical flow: `smart-search` → `divergent-thinking` → (user decides) → `brainstorming` or `blueprint`

## Continuous Improvement

This skill evolves with each use. After every invocation:

1. **Reflect** — Identify what worked, what caused friction, and any unexpected issues
2. **Record** — Append a concise lesson to `lessons.md` in this skill's directory
3. **Refine** — When a pattern recurs (2+ times), update SKILL.md directly

### lessons.md Entry Format

```
### YYYY-MM-DD — Brief title
- **Friction**: What went wrong or was suboptimal
- **Fix**: How it was resolved
- **Rule**: Generalizable takeaway for future invocations
```
