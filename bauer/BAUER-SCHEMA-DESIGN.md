# Bauer Foundations — Knowledge Base Schema & Ingest Architecture

Companion to `WIKI-ARCHITECTURE-DECISIONS.md`. That doc covers the stack (Astro-Han wiki skill + qmd + OpenClaw), the build order, and what was dropped. This doc covers **how project data is structured, ingested, and related to each other** — the schema, the ingest pipeline, and the retrieval logic on top.

Status: **proposal**. Based on public research; awaits review by Endre Balogh (BFCA Tendering Manager) and at least one BFCA site engineer before bulk ingest begins. Nothing here is locked until real Bauer documents arrive.

---

## 1. Research grounding

This design is grounded in three independent research tracks, each run as parallel agent teams against public sources:

- **Bauer Foundations Canada profile** — service mix (secant piling, diaphragm walls with grab + trench cutter, bored piles, large-diameter caissons, jet grouting, cut-off walls), named canonical projects (John Hart Dam, Surrey Hospital, Site C, Peribonka, Highway 401 Grand River Bridge, Vaughan TTC, ICE District), corporate structure (wholly owned subsidiary of BAUER Spezialtiefbau GmbH → BAUER AG, Germany).
- **Bauer AG parent portfolio** — case-study structure across bauer.de references shows **~20% structured header + 80% narrative**. Equipment is a controlled vocabulary (BG##, MC##, BC##, DHG/V, CIS, HGIS, BCS###, eBG##). 10 recurring lesson categories. Sector is a small enum.
- **Industry lessons-learned conventions** — ASCE MOP 154 (Geotechnical Baseline Reports) is the closest standardized artifact. ITA Code of Practice for Risk Management of Tunnel Works (3rd ed., 2023) defines the 6-category root-cause enum. FHWA GEC series, DFI Journal case histories, Osterberg O-cell corpus establish that **the minimum contradiction key is `(USCS stratum, element_type, construction_method)`** — when that tuple matches but outcomes diverge, construction technique is the dominant variable.

Three further agents worked real public case studies to stress-test the schema: **John Hart Dam** (cleanest Bauer-internal case), **Surrey Hospital / BC Cancer Centre** (urban, polymer-slurry, continuous-pour contrast), and **Cologne metro collapse** (failure case, graph-shaped lesson, exposes schema gaps). The Cologne stress test drove the seven revisions in §6.

Full source lists in §13.

---

## 2. Three-layer schema overview

```
wiki/
├── projects/
│   └── <slug>/
│       ├── index.md               ← project header (20% structured frontmatter + narrative body)
│       └── lessons/
│           └── <lesson-slug>.md   ← one lesson per file (~15–20 per project)
├── patterns/                      ← cross-project consensus ("reflections")
│   └── <slug>.md                  ← confidence score grows with corroborating lessons
├── index.md
└── log.md
```

- **Projects** (~470) — one folder per job. The folder is the **project-isolation boundary** per `WIKI-ARCHITECTURE-DECISIONS.md`: new project data never mutates other projects.
- **Lessons** (~7,000) — individual observations extracted from each project. One per file is deliberate: individually embeddable, individually linkable, grep-able at scale.
- **Patterns** (curated, smaller) — cross-project consensus. A pattern aggregates corroborating lessons sharing a contradiction tuple and carries a confidence score. The `shared-concepts/` folder from `WIKI-ARCHITECTURE-DECISIONS.md` is this layer, with structure.

The **directory depth** exceeds the current `SKILL.md` rule of "one level deep" (`wiki/<topic>/<article>.md`). See §11 — this is a deliberate, Bauer-scoped skill modification.

---

## 3. Project frontmatter (`projects/<slug>/index.md`)

| Field | Type | Required | Notes |
|---|---|---|---|
| `project_id` | string | yes | Stable ID, e.g. `CA-BC-JHD-2023`. Country-region-slug-year. |
| `name` | string | yes | Canonical project name. |
| `location` | object | yes | `{city, region, country, lat?, lon?}` |
| `geologic_province` | string | no | Regional context (e.g. "Fraser Lowland", "Insular Belt"). |
| `client` | string | yes | Owner, e.g. "BC Hydro", "Fraser Health Authority". |
| `jv_partner` | string[] | no | Joint-venture partners. Critical for multi-party attribution. |
| `bauer_role` | enum | yes | `prime | specialty_sub | design_build_partner | unknown` |
| `sector` | enum | yes | See §8. |
| `start_date` | date | yes | ISO format. |
| `end_date` | date | no | Null = in-progress. |
| `delivery_model` | enum | yes | `DBB | DB | P3 | ECI | negotiated_lump_sum` |
| `technique` | enum[] | yes | Primary `element_type` values (§8). |
| `ground_model` | object[] \| sentinel | yes | Array of `{unit, uscs, depth_m_range}` OR `"UNKNOWN — internal doc only"`. |
| `groundwater_level_m` | number \| sentinel | yes | Static level below grade, OR `"UNKNOWN — internal doc only"`. |
| `quantities` | object | yes | `{linear_m?, count?, volume_m3?, depth_max_m?, diameter_m?, tonnage_steel_t?}` |
| `equipment` | string[] | yes | Controlled vocabulary (§8). |
| `scope_summary` | string | yes | 2–3 sentence prose. |
| `outcome_summary` | string | yes | Including failure cases (be specific). |
| `status` | enum | yes | `in_progress | complete | aborted | archived` |
| `record_scope` | enum | yes | `internal_project | industry_case_study | peer_published` — see §6. |

**Narrative body** lives below the frontmatter. That's where the 80% of value sits. Schema discipline must not squeeze narrative out.

---

## 4. Lesson frontmatter (`projects/<slug>/lessons/<slug>.md`)

| Field | Type | Required | Notes |
|---|---|---|---|
| `lesson_id` | string | yes | Stable, e.g. `CA-BC-JHD-2023-L03`. |
| `project_ref` | string | yes | FK to project_id. |
| `category` | enum | yes | One of 10 (§8). |
| `soil_profile` | object[] | yes | `[{uscs, depth_m, stratum_name?}]`. USCS is load-bearing. |
| `groundwater` | object | no | `{static_m, artesian: bool, tidal: bool, head_m?}` |
| `element_type` | enum | yes | See §8. |
| `sub_element` | enum | yes | `panel | panel_joint | toe | cage | base_plug | anchor_head | weld | tremie_seal | none`. **Critical** per Cologne — failures are often at interfaces, not elements. |
| `geometry` | object | no | `{diameter_m?, length_m?, toe_elevation_m?, batter?}` |
| `construction_method` | string | yes | E.g. "slurry trench, polymer-supported". |
| `slurry_type` | enum | no | `bentonite | polymer | none | other`. Surrey showed this matters. |
| `equipment_deployed` | string[] | yes | Controlled vocabulary (§8). |
| `qa_qc_performed` | enum[] | no | `CSL | TIP | O-cell | PDA | static | thermal | koden | inclinometer | none` |
| `observed_behavior` | string | yes | What actually happened. Prose. |
| `root_cause` | object | yes | `{category: enum, status: enum, text: string}` — see §6. |
| `recommendation` | string | yes | Prose. |
| `reusability` | enum | yes | `project_specific | regional | transferable` |
| `contradiction_tuple` | object | yes | `{uscs, element_type, sub_element, method, modifiers?: string[]}` — the retrieval/contradiction key (§7). |
| `consequence` | object | no | `{locus: within_works | adjacent_third_party | public, impact_class: enum[]}`. For failures. |
| `latency_months` | number | no | Time from construction to symptom manifestation. Cologne defects dwelled 4 years. |
| `causal_chain` | object[] | no | Optional graph annex for failure-grade records. See §6. |
| `execution_events` | object[] | no | Optional. `[{timestamp, decision, rationale, alternative_not_taken}]`. |

**Narrative body** below frontmatter. Typically 3–15 sentences describing context, what happened, what was done.

---

## 5. Pattern frontmatter (`patterns/<slug>.md`)

The cross-project consensus layer. Populated during bulk ingest (§9) and updated by ongoing ingest.

| Field | Type | Required | Notes |
|---|---|---|---|
| `pattern_id` | string | yes | Stable. |
| `applies_when` | object | yes | Conditions, e.g. `{uscs: "CH", element: "drilled_shaft", method: "slurry", modifiers: ["urban"]}`. |
| `source_lessons` | string[] | yes | Typed links: `{lesson_id, edge_type}` where edge_type ∈ `confirms | contradicts | extends`. |
| `consensus_statement` | string | yes | Prose. The lesson as it transfers. |
| `confidence` | number | yes | 0.0–1.0. Computed (§9) and decayed on contradiction. |
| `contradicting_lessons` | string[] | no | Ambiguous or conflicting evidence. |
| `last_updated` | date | yes | |
| `last_reviewed_by` | string | no | Site engineer who confirmed the pattern is current. |
| `actionable_hints` | string[] | no | Short, specific guidance for new-project authors. |

---

## 6. Failure-grade records — hybrid flat + graph annex

The Cologne metro stress test forced seven schema revisions (summarised here; details in §13 sources). The principle: **flat frontmatter for 80% of lessons; optional graph annex for the ~5% that are failure-grade**. The annex uses fields defined inline above.

1. **`sub_element` is mandatory.** Cologne failed at the *joint* between panels #10/#11, not the panels. Without this, joint failures retrieve identically to panel failures.
2. **`causal_chain` handles multi-locus failures.** Trachyte boulder (panel #10) → void (panel #11 excavation) → piping → archive collapse (15m offsite). Can't be a single row.
3. **`record_scope` distinguishes Bauer-internal from industry case studies.** Cologne's Waidmarkt D-wall was Bilfinger/Wayss/Züblin, not Bauer — Bauer was on the Nord section. Blending "we did this" with "industry learned this" is a liability risk.
4. **`root_cause.status`** ∈ `alleged | preliminary | adjudicated | peer_reviewed`. Cologne's alleged cause (2010, bent retaining plate) was wrong; adjudicated (2025, panel-joint void) is right. Without status + `supersedes` edges, old retrievals surface wrong lessons.
5. **`execution_events`** captures decision sequences. "Grab teeth broke → crew swapped to narrower grab → no hold-point re-check" is a means-methods chain, not a static field.
6. **`consequence.locus` + `impact_class`** cover off-site harm. `{within_works, adjacent_third_party, public}` × `{schedule, cost, safety, liability, heritage_loss, fatality}`. Urban Bauer work (Vaughan TTC, Surrey Hospital) makes off-site categories recur.
7. **`latency_months`** for defects that dwell. Cologne panels cast ~2005, collapse 2009. Without latency, the KB mis-indexes these as construction-era errors.

---

## 7. The contradiction tuple

Load-bearing primitive. Every lesson carries:

```yaml
contradiction_tuple:
  uscs: "SW"                    # primary stratum where the event occurred
  element_type: "diaphragm_wall"
  sub_element: "panel_joint"    # new per §6.1
  method: "slurry_trench_polymer"
  modifiers:                    # optional but recommended
    - "contains_cobbles"
    - "riverine_high_head"
    - "heritage_adjacency"
```

**Matching rule:** two lessons match-with-same-outcome → `confirms` edge. Two lessons match-with-different-outcome → `contradicts` edge; flag both to operator review. Matching on just `(uscs, element_type, method)` is too coarse (Cologne showed this); modifiers are what let you separate "drilled shaft in clay" from "drilled shaft in clay with heritage building adjacent."

**Ingest-time extraction:** USCS codes don't appear pre-tagged in narrative reports. An LLM call per lesson extracts USCS from text. Lint rule: every lesson must have at least one USCS code, else block ingest.

---

## 8. Controlled vocabularies

These are enforced by the wiki-ingester subagent and the linter. Drift is what kills PKMs at scale — tight enums on day one.

### `sector`
`Infrastructure | Metro | Dam | Industrial | Commercial | Energy | Healthcare | Marine | Mining`

### `element_type`
`driven_pile | drilled_shaft | CFA | micropile | barrette | secant_pile | diaphragm_wall | cut_off_wall | ground_anchor | jet_grout | soil_mix | vibro | tieback | dewatering_well`

### `sub_element`
`panel | panel_joint | toe | cage | base_plug | anchor_head | weld | tremie_seal | casing | none`

### `category` (10 recurring from Bauer parent portfolio + industry research)
`obstruction | groundwater | verticality | congestion | weather | equipment | schedule | environmental | logistics | safety_incident`

### `root_cause.category` (from ITA Code of Practice, 2023)
`design | site_characterization | means_methods | equipment | personnel | external`

### `root_cause.status`
`alleged | preliminary | adjudicated | peer_reviewed`

### `reusability`
`project_specific | regional | transferable`

### `equipment_class` (Bauer model codes — seeded closed, extensible by review)
`BG-## | MC-## | BC-## | DHG | DHG-V | CIS | HGIS | BCS-### | eBG-## | MAT-BE | custom-135m-cutter`

### `edge_type` (lesson↔lesson, lesson↔pattern)
`confirms | contradicts | supersedes | extends | causes | enables`

### `record_scope`
`internal_project | industry_case_study | peer_published`

### `consequence.locus`
`within_works | adjacent_third_party | public`

### `impact_class` (array)
`schedule | cost | safety | liability | heritage_loss | fatality | environmental | reputation`

---

## 9. Bulk ingest pipeline (one-time, 470 projects)

The one-time bulk ingest is where confidence gets calibrated for free — patterns emerge automatically when multiple lessons share a contradiction tuple.

```
1. Preprocess — convert Bauer's source docs (PDF, Word, Excel) to markdown.
2. Per-project extraction:
   a. LLM extracts project frontmatter from narrative.
   b. LLM extracts candidate lessons (~15–20 per project).
   c. LLM extracts USCS codes, element_type, method per lesson → contradiction_tuple.
   d. Lint rejects any lesson missing a USCS code, category, or root_cause.category.
3. Write to projects/<slug>/index.md + projects/<slug>/lessons/*.md.
4. Pattern synthesis pass (runs once all projects ingested):
   a. Group all lessons by contradiction_tuple.
   b. Tuples with 5+ corroborating lessons, 0 contradictions → pattern at confidence 0.8.
   c. Tuples with 3+ corroborating, 1+ contradicting → pattern at confidence 0.5, flag for review.
   d. Tuples with 1 lesson → stay at project level only.
5. Build qmd index over all markdown.
6. Append batch summary to log.md.
```

**Human review queue:** (b) auto-generated patterns need site-engineer sign-off before being treated as consensus. (c) contradictions need Endre or a site engineer to adjudicate. These are the two load-bearing human-in-the-loop steps.

**Staging per `WIKI-ARCHITECTURE-DECISIONS.md` Step 5–7:** mock data first (5–10 fake projects), then 50 real, then remaining 420.

---

## 10. Ongoing ingest pipeline (new project via Slack/WhatsApp)

Per `WIKI-ARCHITECTURE-DECISIONS.md` this runs as an OpenClaw sub-agent, async from the main conversation.

```
1. User uploads source doc.
2. Triage agent asks 2–3 questions: which project, doc type, anything to watch for.
3. Route to correct projects/<slug>/ folder in raw/.
4. Wiki sub-agent ingests (same extraction as §9.2).
5. Reconciliation pass (new in this design):
   For each new lesson:
     a. Compute contradiction_tuple.
     b. Query existing patterns with matching tuple.
     c. If match + same outcome → confirms edge, bump pattern confidence.
     d. If match + different outcome → contradicts edge, flag to Endre with both lesson and threatened pattern.
     e. If no match → new tuple, lesson stands alone (may seed future pattern).
6. qmd re-indexes.
7. Announce back to chat: project summary + top 3 tensions flagged.
```

**Confidence decay mechanics:**
- New corroborating lesson → pattern confidence += 0.05 (cap 1.0)
- New contradicting lesson → confidence × 0.8
- Site engineer marks pattern as still-valid → confidence refreshed, `last_reviewed_by` updated
- Pattern unreviewed for 24 months → confidence × 0.9 (staleness)

These are starting numbers. Tune after 50 real projects.

---

## 11. Skill-level changes required

The Bauer deployment requires one explicit change to `SKILL.md`:

**Current rule:** `wiki/<topic>/<article>.md` — one level deep.
**Bauer requirement:** `wiki/projects/<slug>/lessons/<slug>.md` — two levels deep within `projects/`, with `patterns/` at the top level alongside.

This is a genuine skill modification, not a client workaround. Rationale: at 470 projects × ~15 lessons, the one-level rule collapses. Project isolation (a named requirement in `WIKI-ARCHITECTURE-DECISIONS.md`) *requires* project to be the containment folder. The rule as it stands was designed for personal knowledge bases of dozens of articles, not enterprise portfolios.

Recommended approach: keep the one-level default in `SKILL.md` as canonical, add a section documenting when two-level is permitted (client enterprise deployments with explicit project-isolation requirements). Update `references/` to cover both shapes.

No other skill changes required. The Ingest/Query/Lint operations, tabular-source rule, cascade-update rule, and date conventions all survive.

---

## 12. Worked example — John Hart Dam seismic upgrade

Canonical Bauer-internal case. Selected because ground model is regionally inferable, narrative coverage is strong, and the lesson shape represents 60–70% of what the 470 projects will look like.

### Project frontmatter (populated from public sources)

```yaml
project_id: CA-BC-JHD-2023
name: John Hart Dam Seismic Upgrade – Phase 1 Civil Works
location:
  city: Campbell River
  region: Vancouver Island, BC
  country: CA
geologic_province: Insular Belt (Vancouver Island, Karmutsen Fm. basalt inferred)
client: BC Hydro
jv_partner: [Aecon, EBC General Partnership]
bauer_role: specialty_sub
sector: Dam
start_date: 2023-10-01
end_date: 2024-07-31
delivery_model: ECI
technique: [diaphragm_wall, vibro, soil_mix]
ground_model: "UNKNOWN — internal doc only"  # regional inference only, not authoritative
groundwater_level_m: "UNKNOWN — internal doc only"  # reservoir FSL governs
quantities:
  cutoff_wall_linear_m: 100+
  cutoff_wall_depth_max_m: 37
  cutoff_wall_thickness_m: 1.0
  panel_count: 100+
  berm_earthworks_m3: 750000
equipment: [MC-96, DHG-V, BC-48, BG-30, MAT-BE]
scope_summary: >
  Plastic-concrete diaphragm cut-off wall through Middle earth-fill dam to basalt
  bedrock; land + marine vibro-densification of upgraded berms; soft-sediment
  improvement at North Dam. Supports spillway-gate replacement and overflow
  spillway works.
outcome_summary: >
  Phase-1 cut-off wall and associated earthworks completed on schedule
  (April 2024 wall; demob July 2024). Design seismic event = 1-in-10,000 yr
  (M9+). No reported safety or environmental exceedances.
status: complete
record_scope: internal_project
```

### Sample lesson (L1 from public research)

```yaml
lesson_id: CA-BC-JHD-2023-L01
project_ref: CA-BC-JHD-2023
category: equipment
soil_profile:
  - uscs: "GP-GM"  # fluvioglacial cover, inferred
    depth_m: "0-15"
    stratum_name: "earth-fill dam body"
  - uscs: "R"      # basalt bedrock
    depth_m: "15+"
    stratum_name: "Karmutsen Fm. basalt"
groundwater:
  static_m: null  # reservoir-driven
  artesian: false
element_type: diaphragm_wall
sub_element: panel
construction_method: "plastic-concrete diaphragm wall, bentonite slurry, tremie placement"
slurry_type: bentonite
equipment_deployed: [MC-96, BC-48]
qa_qc_performed: [koden]
observed_behavior: >
  Variable weathering of basalt bedrock required precise panel-toe detection.
  Cutter-torque telemetry used to identify rock-top elevation panel-by-panel
  rather than relying on pre-construction boring interpolation.
root_cause:
  category: site_characterization
  status: adjudicated
  text: >
    Weathering variability across the basalt surface was greater than the
    pre-construction SI density resolved. Not a site-characterization failure
    per se — cost/time tradeoff.
recommendation: >
  On variable-weathering crystalline bedrock beneath earth-fill dams, specify
  pre-panel probe holes and real-time cutter-torque logging as acceptance
  criteria, not optional QC.
reusability: regional
contradiction_tuple:
  uscs: "R"
  element_type: diaphragm_wall
  sub_element: panel
  method: slurry_trench_bentonite
  modifiers: [variable_weathering, earth_fill_overburden, seismic_upgrade]
latency_months: 0
```

Narrative body below would preserve Pattison/Watson/BC Hydro quotes identified in the research.

---

## 13. Data-handover checklist — what Bauer must provide

The gap analysis across the three worked examples converged on the same missing fields. This becomes a one-page ask for the initial client data handover:

For each of the 470 projects, we need (beyond narrative reports):

**Ground model**
- [ ] USCS strata with depth ranges per project
- [ ] SPT / CPT / boring logs where available
- [ ] Rock-top elevations for bedrock-founded works
- [ ] Fines content, undrained shear strength, plasticity indices for cohesive strata

**Groundwater**
- [ ] Static piezometric level
- [ ] Artesian / confined aquifer head magnitudes
- [ ] Tidal / seasonal variation where relevant

**Construction records**
- [ ] Panel-by-panel depth + verticality log (diaphragm walls)
- [ ] Pile-by-pile log (drilled shafts, barrettes)
- [ ] Concrete mix designs (plastic-concrete, structural, tremie)
- [ ] Slurry QC records (Marsh, density, sand content, filter press)
- [ ] Production rates and downtime cause codes

**QA/QC artifacts**
- [ ] CSL / TIP / O-cell / PDA / static load test results
- [ ] Inclinometer / settlement monitoring data
- [ ] NCR register
- [ ] b-tronic / machine telemetry archives

**Project context**
- [ ] Contract value (for Bauer scope)
- [ ] JV partner allocation where multi-party
- [ ] Post-job debrief / close-out reports
- [ ] Obstruction logs and as-built variance summaries

Fields that can be populated from narrative reports alone (no separate data required): project name, location, dates, client, delivery model, technique, equipment model codes, scope summary, outcome summary.

---

## 14. Retrieval — how the agent answers

Per `WIKI-ARCHITECTURE-DECISIONS.md` the user path is Slack/WhatsApp → OpenClaw orchestrator → qmd + wiki skill → answer with citations. The schema enables tiered retrieval:

**User asks: "What groundwater risks did we see in clay sites?"**

1. **Tier 1 — project-index scan.** Filter projects by `ground_model.uscs ∈ {CH, CL, OH, MH}`. Returns ~80 candidate projects.
2. **Tier 2 — category + tuple filter.** Filter lessons in those projects by `category: groundwater` and `contradiction_tuple.uscs ∈ {CH, CL, ...}`. Returns ~200 candidate lessons.
3. **Tier 3 — semantic rerank.** qmd vec-search on lesson bodies, reranked. Returns top 10.
4. **Tier 4 — pattern overlay.** Check if any matching patterns exist (confidence > 0.6). Cite patterns alongside lessons — "this failure mode is attested across N projects, current consensus is X."
5. **Synthesis.** Agent reads the 10 lessons + 0–3 patterns, writes an answer with `project_ref` citations.

**User starts new project #471:**

1. User drafts initial brief in `projects/471-<slug>/index.md` with tentative frontmatter.
2. Agent tier-1 filters past projects by `ground_model.uscs`, `element_type`, `sector` overlap → top 20.
3. Agent tier-2 narrows by `technique` intersection → top 7.
4. Agent reads those 7 projects' lessons + any matching patterns.
5. Agent writes `projects/471-<slug>/prior-lessons.md` with typed backlinks (`extends`, `contradicts`, `confirms`) and synthesis.
6. Human reviews.

---

## 15. Open questions / what still needs validation

1. **Who actually writes lessons-learned at BFCA?** Research says Endre is Tendering Manager (bid-side), not field-side. The operational schema-shapers are site engineers (Patrick Nguyen, Alexander Hall, Brandon Huckerby). Schema review should include at least one of them before bulk ingest.
2. **Real document structure.** Everything here is inferred from public sources. A single real Bauer post-job report will validate or invalidate the frontmatter field list fast.
3. **USCS extraction accuracy.** LLM-extracting USCS codes from narrative is a load-bearing step. Needs measured accuracy before bulk ingest. Recommend a 20-lesson manual validation set.
4. **Equipment enum coverage.** The Bauer model code list is seeded from parent portfolio research. BFCA may use additional custom or third-party rigs — ingest agent should propose enum additions for review, not silently reject.
5. **Confidence calibration numbers.** The 0.8 / 0.5 / 0.05 / 0.9 values in §9–§10 are starting guesses. Retune after the 50-project staging step.
6. **Pattern review cadence.** How often site engineers revisit patterns is currently unspecified. Needs an operational commitment (monthly? quarterly?) or patterns will drift.
7. **aaronsb/obsidian-mcp-plugin for operator QA.** Not in scope for users (per `WIKI-ARCHITECTURE-DECISIONS.md`). Optional operator-side tool for spot-checking project isolation and backlink health during staging. Decision deferred to post-Step-5.

---

## 16. References

### Primary industry sources
- ASCE MOP 154 — Geotechnical Baseline Reports (GBR) guidelines
- ITA Code of Practice for Risk Management of Tunnel Works, 3rd ed. (2023)
- FHWA GEC series (esp. GEC-8 CFA piles, GEC-15 foundation acceptance)
- DFI Journal case histories
- Canadian Foundation Engineering Manual, 4th ed.

### Bauer public sources
- https://www.bauerfoundations.ca/en
- https://www.bauer.de/en/modernization-john-hart-dam
- https://www.bauerfoundations.ca/en/node/1658 (Surrey Hospital)
- https://www.bauer.de/sites/default/files/2025-05/annual-report-2024-bauer-group.pdf

### Worked-example sources
- John Hart Dam: BC Hydro, Aecon, Piling Canada, Equipment Journal
- Surrey Hospital: Top100Projects, ConstructConnect, EllisDon, Fraser Health, ReNew Canada
- Cologne metro (industry case study): Ground Engineering 2025-07-03, Geoengineer.org, ENR, Tunnels & Tunnelling, DAUB/ITA

### Conversation-time research (this branch)
Nine parallel agent reports conducted 2026-04-23 across three research rounds: Obsidian+AI landscape, aaronsb deep-dive + competing MCPs + cross-project learning patterns, Bauer Canada profile + parent portfolio + industry conventions, and three worked-case-study examples. Full agent transcripts at `/tmp/claude-1000/-workspaces-karpathy-llm-wiki--claude-worktrees-my-task/.../tasks/`.

---

## Appendix A — Relationship to `WIKI-ARCHITECTURE-DECISIONS.md`

| Aspect | Parent doc | This doc |
|---|---|---|
| Stack (wiki skill + qmd + OpenClaw) | defines | inherits |
| Build order (Steps 1–7) | defines | inherits, adds schema-review gate before Step 6 |
| Project isolation | requires | implements via folder boundary + record_scope |
| Contradiction flagging | requires (SKILL.md item) | implements via contradiction_tuple + pattern layer |
| Web viewer, PDF preprocessor, triage logic | tracks as TODO | out of scope |
| Schema | "Wait until client docs arrive" | proposes a grounded starting schema + review plan |
| Obsidian user-facing | explicitly dropped | out of scope |
| aaronsb / operator-side QA | not mentioned | flagged as optional post-Step-5 |

This doc does not supersede the parent — it fills the "wiki schema (CLAUDE.md)" row in the parent's "What Still Needs to Be Built" table with a concrete proposal.
