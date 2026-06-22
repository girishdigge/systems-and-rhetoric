# Systems and Rhetoric — Operational Workflow

## Purpose

This document defines the operational workflow for executing a complete **Systems and Rhetoric** training session.

The learning system is intentionally designed as a **sessionless architecture**.

Persistent memory is not maintained by the AI.

Instead, continuity is achieved through:

1. Local Git repository
2. Session artifacts
3. Knowledge graph
4. Error log
5. State serialization (`latest-state.yaml`)

The local repository serves as the system of record.

---

# System Architecture

```text
Local Repository
│
├── framework/
│   ├── master-prompt.md
│   └── session-template.md
│
├── state/
│   └── latest-state.yaml
│
├── sessions/
│
├── deliverables/
│
└── long-term-memory/
```

The AI acts as a stateless execution engine.

The repository acts as persistent storage.

---

# Session Lifecycle

```text
┌────────────────────┐
│ 1. Initialize      │
└──────────┬─────────┘
           │
           ▼
┌────────────────────┐
│ 2. Warm-Up Phase   │
└──────────┬─────────┘
           │
           ▼
┌────────────────────┐
│ 3. Core Payload    │
└──────────┬─────────┘
           │
           ▼
┌────────────────────┐
│ 4. Deep Work Block │
└──────────┬─────────┘
           │
           ▼
┌────────────────────┐
│ 5. Evaluation      │
└──────────┬─────────┘
           │
           ▼
┌────────────────────┐
│ 6. State Sync      │
└──────────┬─────────┘
           │
           ▼
┌────────────────────┐
│ 7. Git Commit      │
└────────────────────┘
```

---

# Inputs

Every session begins with two inputs.

## Input 1

Master Prompt

```text
framework/master-prompt.md
```

## Input 2

Current System State

```text
state/latest-state.yaml
```

These two files fully reconstruct the learning environment.

---

# Outputs

Every session produces:

## Session Artifact

```text
sessions/YYYY/MM-Mon/session-XXX.md
```

## Deliverable

One polished artifact placed into:

```text
deliverables/
```

Examples:

```text
A-research-seminars/
B-design-reviews/
C-case-studies/
D-postmortems/
```

## Updated State

```text
state/latest-state.yaml
```

---

# Step 1 — Initialize Workspace

Navigate to repository.

Create a new session file.

Example:

```bash
mkdir -p sessions/2026/06-Jun

cp framework/session-template.md \
sessions/2026/06-Jun/session-2026-06-22-001.md
```

Open the session file in your editor.

---

# Step 2 — Bootstrap AI Context

Open a new AI chat.

Paste:

## First

```text
framework/master-prompt.md
```

## Then

```text
state/latest-state.yaml
```

Submit both together.

The AI should:

- reconstruct state
- identify technical tier
- identify English level
- initialize session metadata

---

# Step 3 — Warm-Up Phase

The AI generates:

- Session metadata
- Topic title
- Domain
- Retrieval prompts
- Prediction prompts

Complete the following sections inside your local session file:

## Retrieval

- Prior knowledge
- Concept connections
- Existing assumptions

## Prediction

- Main argument
- Trade-offs
- Limitations
- Alternatives

Submit your responses.

---

# Step 4 — Core Payload Generation

The AI generates:

## Technical Passage

Original.

Graduate-level.

500–800 words.

## Comprehension Questions

4–5 questions.

Focus:

- systems thinking
- assumptions
- trade-offs
- research reasoning

## Writing Assignment

300–500 words.

Includes:

- language constraint
- technical constraint

The AI stops.

---

# Step 5 — Deep Work Block

Target duration:

45–60 minutes.

Perform all work locally.

## Reading

Read carefully.

Identify:

- assumptions
- trade-offs
- limitations
- implications

## Comprehension

Answer all questions.

## Writing

Complete the assignment.

Requirements:

- satisfy language constraint
- satisfy technical constraint
- remain within word limits

Write directly into the local session file.

Do not work inside the chat window.

---

# Step 6 — Evaluation

Copy completed work into the chat.

Submit.

The AI executes the evaluation pipeline.

---

## Adaptive Chunking Rule

### Submission ≤ 600 words

AI returns:

- Comprehension Review
- English Review
- Technical Review
- Vocabulary Upgrade
- Rewrite
- Progress Snapshot
- State Export

### Submission > 600 words

Part 1:

- Comprehension Review
- English Review
- Technical Review

Reply:

```text
continue
```

Part 2:

- Vocabulary Upgrade
- Rewrite
- Progress Snapshot
- State Export

---

# Step 7 — Post-Session Synchronization

Update local repository.

---

## Session File

Append evaluation results.

Include:

- technical feedback
- language feedback
- key lessons

---

## Deliverable

Extract final polished writing.

Store in:

```text
deliverables/
```

Example:

```text
deliverables/A-research-seminars/
```

---

## State

Overwrite:

```text
state/latest-state.yaml
```

using the newly generated YAML.

This becomes the source of truth for the next session.

---

## Long-Term Memory

Update when appropriate:

### Knowledge Graph

```text
long-term-memory/knowledge/graph.md
```

### Open Questions

```text
long-term-memory/knowledge/open-questions.md
```

### Vocabulary

```text
long-term-memory/language/technical-vocabulary.md
```

### Error Log

```text
long-term-memory/performance/error-log.md
```

### Progress Metrics

```text
long-term-memory/performance/progress-metrics.md
```

---

# Step 8 — Commit and Push

Stage all changes.

```bash
git add .
```

Commit.

```bash
git commit -m "session: 2026-06-22-001 research seminar on MVCC"
```

Push.

```bash
git push
```

---

# Weekly Review Protocol

Once per week:

Review:

- latest-state.yaml
- progress-metrics.md
- error-log.md
- graph.md

Identify:

1. Recurring language issues
2. Recurring reasoning issues
3. Weak knowledge graph areas
4. Open questions worth exploring

Use findings to guide future sessions.

---

# Success Criterion

A successful session is not measured by completion.

A successful session results in:

- one completed artifact
- one updated state snapshot
- one improved knowledge graph
- one measurable improvement in technical communication

The repository should evolve into a long-term record of intellectual growth across systems thinking, research literacy, engineering judgment, and technical writing.
