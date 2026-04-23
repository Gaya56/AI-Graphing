Here's the visual breakdown. The bundle-aware point is the load-bearing one at the top — I'll build on it throughout.

## 1. Directory tree (annotated)

```
/home/bauer/wiki/
│
├── raw/                                ← IMMUTABLE source docs from Bauer
│   └── projects/                         Agent never mutates. Audit trail.
│       ├── john-hart-dam-2023/           One folder per project = isolation boundary
│       │   ├── close-out-report.pdf      Original internal Bauer docs land here
│       │   ├── pile-log.xlsx               as a BUNDLE (project + lessons together)
│       │   └── ...
│       ├── surrey-hospital-2024/
│       └── ... (470 bundle folders)
│
├── wiki/                               ← LLM-COMPILED knowledge base
│   │
│   ├── projects/                       ← 470 project folders
│   │   ├── john-hart-dam-2023/
│   │   │   ├── index.md                ← Project: frontmatter + narrative body
│   │   │   └── lessons/                ← 15–20 lesson files for THIS project
│   │   │       ├── L01-rock-toe.md     ← One lesson per file, own frontmatter
│   │   │       ├── L02-cold-slurry.md    Individually embeddable + linkable
│   │   │       └── ...
│   │   └── ... (470 folders × 15–20 lessons = ~7,000 files)
│   │
│   ├── patterns/                       ← CROSS-project consensus (100–300 files)
│   │   ├── rock-toe-basalt-cutter.md   ← Aggregates 5+ agreeing lessons
│   │   ├── polymer-slurry-soft-clay.md   Confidence score grows/decays over time
│   │   └── ...                           The "learning" layer — not just storage
│   │
│   ├── index.md                        ← Master TOC. Agent reads this first.
│   └── log.md                          ← Append-only audit: every ingest/lint run
│
└── CLAUDE.md                           ← Schema cheat-sheet for the agent
```

**What each piece does:**
- **`raw/`** — the audit trail. Lets you always trace a compiled lesson back to the exact source doc. Never edited after write.
- **`wiki/projects/<slug>/`** — the containment unit. All new data for a project mutates *only this folder*. Project isolation is a folder-level invariant, not a convention.
- **`lessons/` as one-file-per-lesson** — so each lesson is individually embeddable, individually citable, individually edge-linkable. If you bundled all lessons into a single project doc, the agent couldn't surface "Lesson L04 contradicts pattern X" by file path.
- **`patterns/`** — the consensus layer. Populated by bulk-ingest synthesis, updated on every ongoing ingest. This is where accumulated judgment lives.
- **`index.md`** — agent's always-in-context entrypoint. Carries just enough frontmatter per project to filter candidates before opening anything heavier.
- **`log.md`** — append-only. Every ingest writes a timestamped entry: "ingested surrey-hospital-2024, 18 lessons, 0 rejected, 3 patterns updated."

---

## 2. Initial bulk ingest — **470 bundles, not 470+7,000 separately**

This is the key point you flagged: Bauer hands over each project as a **bundle** — one project + its ~15 lessons attached, together. The ingest processes each bundle atomically. Never "ingest all 470 projects first, then go back for 7,000 orphan lessons."

```
Bauer one-time data handover
         │
         ▼
  ┌──────────────────┐
  │  470 bundles     │  each = 1 project + 15–20 lessons (same docs)
  └────────┬─────────┘
           │
           ▼  (parallelizable, N bundles concurrently)
  ┌──────────────────────────────────────────────────────────┐
  │  PER-BUNDLE FLOW (atomic)                                │
  │                                                           │
  │  1. Preprocess:  PDF/Word/Excel → markdown                │
  │     (PyMuPDF, pdfminer, pandoc)                           │
  │                                                           │
  │  2. Extract (single LLM pass per bundle):                 │
  │     • project_frontmatter  ←──┐                           │
  │     • lessons[]            ←──┤  same docs, one pass      │
  │     • USCS + element +     ←──┘                           │
  │       method per lesson                                   │
  │                                                           │
  │  3. Lint BEFORE write:                                    │
  │     ✗ lesson missing USCS, category, or root_cause        │
  │     ✗ project missing required frontmatter                │
  │     ✗ equipment not in controlled vocab                   │
  │                                                           │
  │  4. ATOMIC write (project + lessons TOGETHER):            │
  │     wiki/projects/<slug>/index.md                         │
  │     wiki/projects/<slug>/lessons/*.md                     │
  │                                                           │
  │  5. log.md: "ingested <slug>, 18 lessons, 0 rejected"     │
  └──────────────────────────────────────────────────────────┘
           │
           ▼
  ┌──────────────────┐
  │ All 470 written  │  (~7,000 lessons on disk, indexed by project)
  └────────┬─────────┘
           │
           ▼  ONCE, after all bundles done
  ┌──────────────────────────────────────────────────────────┐
  │  PATTERN SYNTHESIS PASS                                  │
  │                                                           │
  │  GROUP ALL lessons BY contradiction_tuple                │
  │     (uscs, element_type, sub_element, method, modifiers) │
  │                                                           │
  │  → 5+ agree, 0 contradict  →  pattern.md @ conf 0.8      │
  │  → 3+ agree, 1+ contradict →  pattern.md @ conf 0.5      │
  │                               FLAG for Endre review      │
  │  → 1 lesson only           →  stays at project level     │
  └──────────────────────────────────────────────────────────┘
           │
           ▼
  qmd index build (BM25 + embeddings over all .md)
           │
           ▼
  Human review queue: flagged patterns + rejected lessons
```

**Why bundle-atomic matters:**
- **Project isolation preserved** — each bundle writes only to its own folder; parallel N bundles never collide
- **Failure recovery is clean** — one bundle fails lint? Re-run that bundle, not the whole batch
- **Lessons stay attached to project** — you physically cannot end up with orphan lessons pointing at nonexistent projects
- **One LLM pass per bundle, not two** — extracting project frontmatter and lessons from the same docs in one pass is cheaper and more consistent than two separate passes

---

## 3. Ongoing ingest — one bundle at a time (Slack/WhatsApp)

```
User uploads new project doc via Slack/WhatsApp
         │
         ▼
  Triage agent asks 2–3 questions (which project? doc type? watch for?)
         │
         ▼
  File routed to raw/projects/<slug>/
         │
         ▼
  Wiki sub-agent spawned (ASYNC — user keeps chatting)
         │
         ▼
  Same per-bundle flow as §2 steps 1–5 (single bundle)
         │
         ▼
  ┌──────────────────────────────────────────────────┐
  │  RECONCILIATION (new lesson vs existing patterns) │
  │                                                    │
  │  For each new lesson:                              │
  │    Compute contradiction_tuple                     │
  │    Find patterns with matching tuple               │
  │      same outcome  →  confirms edge, conf +0.05   │
  │      diff outcome  →  contradicts edge, conf ×0.8 │
  │                       FLAG to Endre               │
  │      no match      →  lesson stands alone         │
  └──────────────────────────────────────────────────┘
         │
         ▼
  qmd re-indexes changed files
         │
         ▼
  Sub-agent announces to chat:
    "Ingested Project-471. 17 lessons. Top tensions:
     • L03 contradicts pattern 'polymer-soft-clay-deep'
     • L07 confirms 'rock-toe-probe-holes' (conf now 0.85)"
```

---

## 4. Query flow — how the agent answers a question

```
User: "What groundwater risks did we see in clay sites?"
         │
         ▼
  ┌─── TIER 1: structural filter (fast, deterministic) ───────┐
  │ Scan wiki/index.md for projects WHERE                      │
  │   ground_model.uscs ∈ {CH, CL, OH, MH}                     │
  │ → ~80 candidate projects                                   │
  └────────────────────────────────────────────────────────────┘
         │
         ▼
  ┌─── TIER 2: lesson filter (still structural) ──────────────┐
  │ In those 80 projects, lessons WHERE                        │
  │   category = 'groundwater' AND uscs ∈ {CH, CL, ...}        │
  │ → ~200 candidate lessons                                   │
  └────────────────────────────────────────────────────────────┘
         │
         ▼
  ┌─── TIER 3: semantic rerank (qmd) ─────────────────────────┐
  │ qmd BM25 + vec over lesson bodies → top 10                 │
  └────────────────────────────────────────────────────────────┘
         │
         ▼
  ┌─── TIER 4: pattern overlay ───────────────────────────────┐
  │ Match each top-10 lesson to patterns (confidence ≥ 0.6)    │
  │ Cite patterns alongside raw lessons                        │
  └────────────────────────────────────────────────────────────┘
         │
         ▼
  Synthesis with citations:
  "Across 12 CH-clay projects with deep excavation,
   groundwater control failed when [pattern: polymer-soft-
   clay-deep, conf 0.85]. Evidence: Surrey L04, Vaughan L09..."
         │
         ▼
  User sees answer in Slack/WhatsApp with clickable refs
```

---

## 5. How the agent looks through 7,000 files without drowning

The agent cannot read all 7,000 lessons into context. Three navigation modes, used together, make it work:

**Mode 1 — Broad text recall (qmd):** When you ask "what about groundwater," the agent can't scan 7,000 files. It calls `qmd query "groundwater clay"` → qmd returns top-K matches in milliseconds with file path + snippet + score. Agent only opens the files qmd pointed at. This is Tier 3.

**Mode 2 — Structural filtering (frontmatter):** For "all CH-clay + diaphragm wall lessons," text search is the wrong tool — that's a structured filter. Agent reads `wiki/index.md` (small, always in context) for candidate project slugs, then reads specific `projects/<slug>/index.md` for project frontmatter, then cherry-picks matching `lessons/*.md`. No full-corpus scan. This is Tiers 1–2.

**Mode 3 — Pattern overlay (consensus layer):** For "has this ever been seen before?" the agent reads `wiki/patterns/` — smaller (~300 files max), curated, always browseable. Patterns typed-link back to their source lessons, so the agent can expand any pattern claim into the underlying evidence. This is Tier 4.

**The three modes compose.** Tiers 1–2 narrow the search space. Tier 3 does heavy text lifting. Tier 4 gives accumulated judgment. A single rich cross-project query spends roughly: 2–5K tokens on `index.md` + 10–20K on ~5–10 project summaries + 10–15K on ~10 lesson bodies + 2–5K on 2–3 patterns = ~25–45K tokens total. Comfortably within a 128K+ context window, and the local LLM on the GPU VM you mentioned will handle this easily.

---

## 6. The invariants worth enforcing

These are the properties the architecture *guarantees by structure*, not by convention. If any of these break silently, the system drifts.

| Invariant | Enforced by |
|---|---|
| Project isolation | Folder boundary + atomic bundle write |
| Lesson ↔ project attachment | File path (`projects/<slug>/lessons/<id>.md`) can't be broken without moving files |
| No orphan lessons | Bundle-atomic write — lesson cannot exist without its project |
| Auditability | `raw/` is immutable, `log.md` is append-only |
| Contradiction detection | `contradiction_tuple` required on every lesson (lint rule) |
| Pattern evidence trail | Typed backlinks from pattern → source lessons |
| Schema drift prevention | Controlled vocabularies as enums, enforced at ingest lint |
