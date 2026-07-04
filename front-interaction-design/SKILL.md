---
name: front-interaction-design
description: Design or review frontend interaction flows as low-cognitive-load decision systems. Use when the user asks to improve UX, simplify a UI, design product flows, review interaction patterns, reduce cognitive load, model UI states, apply progressive disclosure, or constrain AI/vibe-coding generated interfaces. Pairs well with frontend-design: use this skill for interaction architecture first, then visual execution.
version: 1
license: MIT
---

# Front Interaction Design

Use this skill to turn frontend UI work from feature stacking into a predictable
task flow: compressed decisions, finite states, progressive disclosure, and
clear feedback loops.

This skill is interaction-first. It decides what the user should do, see, and
understand at each moment. Visual styling can come later through a frontend
design skill or the project's existing design system.

## Core Principle

Frontend interaction design is not mainly arranging UI elements. It is:

```text
compress decisions -> converge states -> control disclosure rhythm
```

Treat every interface as a decision system and every user journey as a small
state machine.

## When To Use

Use this skill when the task involves any of the following:

- Designing a new screen, product workflow, dashboard, editor, settings panel, or
  AI-assisted interface.
- Reviewing a UI for confusion, excess options, unclear next steps, or unstable
  interaction behavior.
- Refactoring a feature-heavy page into a task-oriented flow.
- Turning natural-language prompts into UI states or product actions.
- Adding progressive disclosure, undo/refine/regenerate loops, or advanced
  settings.
- Preventing AI-generated content from changing layout, structure, navigation, or
  interaction patterns.

If the user asks for both interaction design and visual polish, do interaction
architecture first, then apply visual design.

## Operating Model

Design the task, not the feature.

Weak framing:

```text
User management
Permission system
Data center
```

Strong framing:

```text
Invite a member
Change access
Check the result
```

Every screen should answer three questions immediately:

1. What task is this screen helping me complete?
2. What is the next primary action?
3. What state am I currently in?

## The Six-Step Workflow

### 1. Define The Task

Rewrite feature requests as user tasks.

Ask:

- What is the user trying to finish?
- What outcome tells them they are done?
- What can be automated, defaulted, or postponed?

Output:

```text
Task: <user goal>
Done when: <observable result>
Primary actor: <user/system/AI>
```

### 2. Compress The Flow

Compress the primary path into:

```text
Start -> Core Action -> Result -> Optional refine
```

Rules:

- One feature gets one primary path.
- Avoid parallel entry points unless they converge immediately.
- Put rare branches after the result, not before the core action.

### 3. Model Finite States

Model UI as explicit states, not scattered conditionals.

Default state model:

```text
idle -> loading -> success -> error
```

Business state model example:

```text
draft -> editing -> preview -> published
```

Rules:

- Keep states at 5 or fewer when possible.
- Name every visible state.
- Do not allow hidden states that only exist in component internals.
- Each state must define visible UI, available actions, disabled actions, and
  transition triggers.

Use this state table when designing or reviewing:

| State | User sees | Primary action | Secondary actions | Exit condition |
| ----- | --------- | -------------- | ----------------- | -------------- |
| idle | | | | |
| loading | | | | |
| success | | | | |
| error | | | | |

### 4. Prune Decisions

Treat UI as a decision machine, not an option display.

Budget:

- Each screen: no more than 3 decision points.
- Each step: no more than 1 core action.
- Each view: no more than 1 primary task.

Pruning strategies:

- Use defaults instead of asking.
- Let AI prefill content but keep the user in control of confirmation.
- Merge adjacent setup steps when the user's mental model sees them as one task.
- Move rare configuration to advanced settings.
- Replace choices with recommendations when the system has enough context.

### 5. Apply Progressive Disclosure

Only show what the user needs for the next decision.

Rules:

- Core path is visible by default.
- Advanced options are hidden until requested.
- Details expand in place when they support the current task.
- Navigation depth should stay within 2 levels where possible.

Useful patterns:

- Stepper for ordered tasks.
- Accordion for optional detail groups.
- Drawer for contextual editing without losing place.
- Modal for focused confirmation or short blocking tasks.
- Inline reveal for low-risk details and explanations.

### 6. Add Feedback Loops

Modern AI-assisted UI must support correction, not one-shot completion.

Required capabilities for AI or generated workflows:

- Undo or revert.
- Refine the result.
- Regenerate with clear scope.
- Step back without losing work.
- Show what changed when AI edits user-visible output.

The user should never need to remember where they are, what happened, or how to
recover.

## AI / Vibe Coding Constraints

For AI-assisted interfaces, separate structure from content.

```text
[STRUCTURE] fixed by product design
[CONTENT] generated or edited by AI
```

Rules:

- AI may fill copy, data, suggestions, summaries, and previews.
- AI must not freely change layout, navigation, component hierarchy, or workflow.
- Prompt intent should map to an existing flow and state, not invent a new UI.
- Generated content must have review, refine, accept, and discard paths.

Prompt mapping examples:

| User intent | Flow | State |
| ----------- | ---- | ----- |
| "Create..." | create flow | draft/editing |
| "Modify..." | edit flow | editing/preview |
| "Show..." | read flow | idle/success |
| "Try again..." | regenerate flow | loading/success |

## Anti-Complexity Rules

Use these as hard review checks:

- No multi-path: one feature has one main path.
- No state explosion: states are enumerable and preferably 5 or fewer.
- No memory load: UI shows next step, current state, and recovery path.
- No deep navigation: avoid structures deeper than 2 levels.
- No unrestricted generation: AI changes content inside fixed interaction
  structures.
- No decision pileups: defer or default nonessential choices.

## Review Checklist

When reviewing a screen or PR, inspect in this order:

1. Task clarity: Can the screen be named as a user task, not a feature area?
2. Main path: Is there one obvious Start -> Action -> Result path?
3. Decision count: Are there more than 3 visible decisions on the screen?
4. State model: Are idle, loading, success, error, and business states explicit?
5. Disclosure: Are advanced or rare options hidden until needed?
6. Feedback: Can the user undo, step back, refine, retry, or recover?
7. AI boundary: Is generated content constrained to fixed structure?
8. Memory load: Does the UI show next step and current state without requiring
   the user to remember rules?

## Implementation Guidance

When converting this design into code:

- Prefer explicit state enums over multiple booleans.
- Keep primary actions visually and semantically singular.
- Disable unavailable actions with an explanatory state when needed.
- Make loading, empty, error, and success states first-class components.
- Keep advanced settings behind a stable disclosure component.
- Preserve user input across retries, back steps, and AI regeneration.
- Write code comments in English when comments are needed.

## Output Format For Design Work

When asked to propose or revise a frontend interaction, return:

```text
Task:
Primary flow:
States:
Decision budget:
Progressive disclosure:
Feedback loop:
AI constraints:
Recommended UI changes:
```

When asked to implement, use the above model internally, then make scoped code
changes that match the existing project patterns.
