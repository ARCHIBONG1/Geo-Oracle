# Skills: the agents' operating procedures

This folder holds 107 skills in 12 packs, one pack per agent. There are twelve
agents, all running on the TrueForge agent platform: Geo Oracle, which plans
and runs an investigation for a person, and the eleven specialists it calls
(literature review, regional geology, seismic interpretation and so on). A
skill is a Markdown document that an agent reads during a task. It says what to
do and in what order, which tool to use, what may not be assumed, and in what
form to report. Nothing here executes. Terms such as gateway, ledger, product, provenance identifier and wave
are defined in [Terms used in this repository](../../README.md#terms-used-in-this-repository).

The system prompt makes an agent competent in general; its skills make it
competent at a particular job, and they hold the rules that would otherwise have
to be repeated in every prompt. A skill never computes a number: it names the
tool that computes it, how to set its parameters, how to read what comes back,
and what may legitimately be concluded.

| Layer | Holds | Location |
| --- | --- | --- |
| System prompt | who the agent is, its limits, which skill to read when | `agents/system_instructions/` |
| Skill | how to do one kind of work, and what to report | `agents/skills/` (this folder) |
| Tool | the computation itself, with provenance | `src/geo_oracle/tools/` |
| Gateway | routing, jobs, supervision gates, parsing of replies | `src/geo_oracle/geological_mcp.py` |

## Layout

Every skill is a directory holding a single `SKILL.md`.

```
agents/skills/
   |______ README.md                             this file
   |
   |______ geo-oracle-skills/                    the orchestrator (11)
   |______ literature-review-agent-skills/       (11)
   |______ regional-geology-agent-skills/        (9)
   |______ seismic-interpreter-agent-skills/     (9)
   |______ structural-geology-agent-skills/      (8)
   |______ stratigraphy-geology-agent-skills/    (8)
   |______ sedimentology-agent-skills/           (7)
   |______ petrophysics-agent-skills/            (14)
   |______ subsurface-play-agent-skills/         (8)
   |______ prospect-target-agent-skills/         (7)
   |______ risk-uncertainty-agent-skills/        (7)
   |______ static-modelling-agent-skills/        (8)
              |
              |______ <skill-name>/
                         |______ SKILL.md
```

A pack is named after its TrueForge agent with `-skills` appended, and each skill
in it starts with the agent's short tag (`seismic-`, `petro-`, `strat-`,
`structural-` and so on). An agent sees only its own pack, which is why the same
rule sometimes appears in two packs in different words.

## How a skill is written

```markdown
---
name: seismic-core
description: Core operating procedure for every seismic interpretation task -
  task reading, tool-result handling, provenance citation, evidence
  classification, claim status, missing-data format and the findings.
  Load at the start of every task.
---

# Seismic core procedure

## 1. Read the task before touching a tool
...

<!-- end of skill: seismic-core -->
```

- **`name`** must match the directory name, because the system prompt refers to
  the skill by it.
- **`description`** is the only part an agent sees before deciding whether to read
  the skill, so it says *when* to read it rather than summarising it. Several end
  with an explicit instruction, such as "Load at the start of every task".
- **The body** is ordinary Markdown: numbered procedures, decision tables,
  vocabularies and worked examples of good and bad statements. Tables carry most
  of it, because most of what a skill enforces is a mapping: this analysis mode
  asks for that, this kind of evidence gets that classification, this failure
  means that status.
- **The last line** is `<!-- end of skill: <name> -->`. TrueForge replaces a tool
  result of more than about 6,000 tokens with a short preview, and a skill read
  that is cut off fails without any other error. An agent that does not see the
  end marker knows its read was incomplete, and the gateway counts a read as
  done only when it brought back both the `name:` line and the end marker. `tests/gateway/test_skill_gate.py` checks that every skill
  ends with its marker. Keep each skill well under that size; the longest are
  about 3,300 words.

## The four kinds of skill

Within each pack the names follow a pattern, so an agent can tell from the name
alone whether it needs a document.

| Kind | Count | Holds |
| --- | --- | --- |
| `<tag>-core` | 10 | The pack's operating procedure, read first: how to read a task, handle a tool result, classify evidence, set claim status, report missing data, and shape the findings. |
| `<tag>-data-qc` | 9 | Getting data in and judging whether it can bear the question: uploads, units, depth conventions, reading other agents' products. |
| `<tag>-visualisation` | 8 | What the figure tools enforce, describing before interpreting, and what a figure may and may not support. |
| Domain skills | 80 | One per body of method: attributes, saturation, fault seal, sequence stratigraphy, flip tests and so on. |

Not every pack has all three of the first kinds. Geo Oracle's procedure is spread
across planning, tasking and review, and the literature specialist's sits in
`lit-search-protocol` and `lit-evidence-extraction`, so neither has a `-core`
skill. Data admission is part of `regional-data` for the regional specialist.
Petrophysics and structural geology keep their figure rules inside the domain
skills, and the risk specialist combines planning and figures in
`risk-planning-and-visualisation` (counted above as a visualisation skill). Two
names look like core skills but are not: `petro-core-scal` concerns core
samples, and `sed-core-description` the vocabulary for describing drill core.

## How skills work with the rest of the system

### The system prompt indexes the skills

Each system prompt in `agents/system_instructions/` ends with a table of every
skill in the agent's pack and when to read it. The prompt holds the index and
the skills hold the content. A skill without a row in that table is rarely read,
and a skill renamed without editing the table sends the agent looking for a
document that does not exist. `tests/static/test_prompts_skills_settings.py` checks that the
table has exactly one row for each skill in the pack.

### Skills are read from GitHub, not from this folder

Each agent reads its skills in its own TrueForge sandbox. TrueForge stores a
skill as a reference to a Git repository, not as text:

```json
{"type": "git", "name": "seismic-core",
 "url":  "https://github.com/ARCHIBONG1/Geo-Oracle",
 "path": "seismic-interpreter-agent-skills/seismic-core",
 "ref":  "main",
 "description": "..."}
```

This has three consequences.

- An edited `SKILL.md` has no effect until it is committed and pushed to the
  branch in `ref`. The agents read GitHub, never the working copy.
- `ref` is `main`, so a push changes how the agents work immediately, with no
  deployment step. A tag or commit can be used instead if a release needs
  pinning.
- The stored `description` is a separate copy of the front matter, used for
  listing. `ops/provision_trueforge.py` refreshes it from the local file.

`ops/agents.toml` declares the repository URL, the branch and a path prefix in
`[skills]`, and lists each pack's directories in `[skills.packs]`. The
provisioner registers them with TrueForge and refuses to run if the listing and
the directories disagree. Because the registered path is
`<root>/<pack>/<name>`, moving the packs within the repository needs only a
change to `root` and a re-provision.

### When the sandbox does not start

TrueForge copies an agent's skills into its sandbox, and the agent reads each
one with a sandbox command (`cat /opt/tf/skills/<name>/SKILL.md`). TrueForge's
own API states that skills require a sandbox. When the sandbox does not start
(the sandbox service is down or out of disk, for example), that read fails. The
agent then calls `read_skill` with the skill's name. Every tool server and the
gateway have this tool (`src/geo_oracle/skill_reader.py`). It gives the agent the
whole text of one of its own skills, and the gateway counts it as a full read.

`read_skill` reads the files in this folder, and the sandbox reads GitHub. After
an edit that is not pushed yet, the two can differ, so push before you test.

Preloading is not an alternative. TrueForge can paste a `SKILL.md` into the
prompt (`preload`) only for skills held in a TrueFoundry registry. For Git
skills, which all of these are, it refuses `preload` with an error (checked in
TrueForge 0.180.0). The provisioner therefore attaches every skill with
`preload: false`.

The gateway's process audit runs after each specialist turn and catches a run
that worked without its procedures. It can report these items:

- `sandbox unavailable`: the sandbox did not start. The item says which skills
  the specialist read with `read_skill`, if any.
- `skills not opened` and `skills not read`: a skill the tools or the findings
  require was never read in full.

Geo Oracle must answer each item at its next checkpoint (each wave of
specialist tasks closes with one). A literature
report draft written without reading `lit-investigation-report` or
`lit-report-writing` gets a release note from `report_draft`: Geo Oracle must
not give the person the report link yet, and sends the draft back with
`request_report` for another round.

The audit reports the gap; it does not prevent it.

### Reading costs budget

Every skill read counts against the agent's iteration limit, and a run that
reaches the limit returns nothing. That is why procedures are split into many
short documents: an agent answering a porosity question reads `petro-core` and
`petro-porosity`, not saturation height and rock physics as well. Geo Oracle
makes one tool call per step, so each of its skill reads is alone in its step.

### The gateway checks two of Geo Oracle's reads

The gateway refuses a specialist call until Geo Oracle's chat has read
`geo-specialist-tasking`, and refuses a checkpoint until it has read
`geo-result-review`. A skill counts as read only when the chat's reads brought
back both its `name:` line and its end marker; a read of the end alone does not
count, and a skill read in pages counts once both parts have come back. After a context compaction, which replaces the
earlier chat with a summary, Geo Oracle reads both again, because the gateway
cannot see a compaction.

### Skills name the tools

A skill is written against a particular set of tools (`seismic_describe_section`,
`petro_vshale`, `pt_render` and so on), and the two must change
together: renaming a tool silently invalidates every skill that names it. Where
no tool exists for an analysis, the skill says so, so the agent records the gap
in its limitations instead of improvising.

Skills also carry method identifiers (`m:seis/edge-semblance`) from the
provenance registry, the catalogue of published methods and their sources in
`src/geo_oracle/tools/tool_suites/provenance/`. Each specialist has a method
lookup tool (`seismic_method_provenance` for the seismic interpreter). Each core
skill tells the specialist to carry a result's method identifiers into its
findings next to the provenance identifier, and to answer any question about an
equation or a source from the lookup tool rather than from memory. Geo Oracle's
pack does the reverse: it has no lookup tool, quotes identifiers from the
investigation ledger as names only, and refers deeper questions to the
specialist that owns the method. `tests/provenance/test_registry.py` checks
offline that every identifier a skill quotes exists and that every specialist's
system prompt names its lookup tool.

A renamed tool must also be renamed in the provenance registry, which every tool
server checks as it starts. The full list of places a tool appears is the
checklist "Adding, renaming or changing a tool" in
[src/geo_oracle/tools/README.md](../../src/geo_oracle/tools/README.md).

### Some skills depend on tools outside this repository

The literature pack is written for the OpenAlex index (`search_works`,
`get_work`, `resolve_references`, `list_citations`, `search_entities`,
`get_entity`, `find_candidate_works`) and the Exa and Tavily search services.
`lit-search-protocol` and `lit-source-verification` are largely procedures for
using them correctly:

- **Reply size.** A connector reply larger than TrueForge's limit for one reply
  (24,000 characters) never reaches the agent: TrueForge saves it in the
  sandbox, and the agent must read it back. `lit-search-protocol` therefore
  sets OpenAlex `limit` to 20 or less, Exa `numResults` to 8 or less, and
  Tavily `max_results` to 8 or less without `include_raw_content`. A page is
  read with `lit_fetch_document`, which records it.
- **Methods statements.** A search leaves no local record and so has no
  provenance identifier. The searches are instead described in one methods
  statement that names the connector methods (`m:lit/openalex-scholarly-index`,
  `m:lit/exa-semantic-search`, `m:lit/tavily-web-search`). The gateway's
  identifier check accepts a connector method without a provenance identifier.
  The report may cite a connector method only when a methods statement names
  it, and not one from a superseded task or set-aside evidence.
  `lit_method_provenance` answers questions about the connector tools.
- **Retraction.** OpenAlex `get_work` carries no retraction flag. A retracted
  work appears only under `retracted_works` in a `search_works` reply, which
  is how `lit-source-verification` checks it in OpenAlex. The first check is
  Crossref (`lit_crossref_check`), which also holds the Retraction Watch
  records. It and `lit_crossref_search` are tools of our own, not a connector:
  their replies carry a provenance identifier. The search is used only when
  OpenAlex finds too little. When Crossref cannot be asked, the register says
  "not checked". The limits are in
  [docs/instances.md](../../docs/instances.md).

Geo Oracle's pack relies on two TrueForge built-in tools:
`get_current_datetime`, the clock behind the time budget in
`geo-investigation-planning`, and `ask_user_question`, the only channel to the
person, on which the supervision gates depend. No test here can check these.
TrueForge draws the question as a card with no scroll bar, so
`geo-human-on-the-loop` and Geo Oracle's prompt put the summary as text in the
message that makes the call, and only the decision, at most 500 characters, in
`question`. `tests/gateway/test_question_length.py` checks that no prompt or skill puts
the summary in the question.

The principle matches the rest of the system: a number must come from a tool in
this repository, which carries provenance; a citation must be resolved through
the external index.

### The core skills define what the gateway parses

The core skills fix the evidence classes (`observation`, `measurement`,
`interpretation`, `inference`, `hypothesis`), require each interpretation to
list its supporting evidence, assumptions and limitations, set the rules for
claim status, and fix the format of missing data. These are exactly the fields
of the `SpecialistFindings` model that `parse_findings()` in `geological_mcp.py`
builds from a specialist's reply.

```
the skill says what to return
        │
        ▼
the specialist returns one block for each section
        │
        ▼
parse_findings()  ──▶  SpecialistFindings  ──▶  identifiers scoped as <task_id>/E1 ...  ──▶  Geo Oracle
```

A specialist writes each section in its own fenced block (a line
```` ```json claims ````, the JSON value, a closing fence), so a slip costs that
section and no other. The gateway asks the specialist once, in the same chat, to
send the missing or faulty sections again. A skill that drifts from the model
therefore raises no error, but it costs that extra turn each time, and a section
that is still wrong reaches Geo Oracle as raw text with a warning. The core skills and the reply models in
`geological_mcp.py` must therefore be changed together.

## The packs

Several core-skill rows repeat the same items. The *plan rows* are one row per
output the brief asks for, opened before the first tool call and closed with its
status. *Alternatives with tests* are the rival readings of each interpretation,
each with the test that separates it. The *evolution* is the geological history
an interpretation rests on, in order. The *method cautions* are what each
planned tool's method means for its numbers, read once from the lookup tool.
*Validation and challenge* tasks re-check or contest earlier work in a fresh
session that cannot see it.

### `geo-oracle-skills` (11): the orchestrator

The specialist packs govern doing geology; this pack governs running an
investigation, and each skill corresponds to gateway machinery rather than to a
compute tool.

| Skill | Governs |
| --- | --- |
| `geo-investigation-planning` | turning an objective into testable questions, tasks and a dependency graph; what to record at activation (the person's constraints, the decision chain, a reserve of runs); waves of tasks started one call at a time; large briefs split to fit one specialist turn; the time budget; retries that change the approach; results built on a replaced result; a contradicted input sent back before the task that builds on it; the final state the closing checkpoint records, with an example of that checkpoint |
| `geo-evidence-inventory` | characterising the available evidence and packaging it for specialists |
| `geo-specialist-tasking` | the brief for each specialist tool and the job tools, field by field, with common mistakes; starting several specialists one call at a time |
| `geo-result-review` | the checklist for judging a specialist result before relying on it, including evidence the identifier check set aside and `record.set_aside`, counting lines of evidence from a check's independence class, and reading plan rows, rivals and the evolution |
| `geo-investigation-ledger` | the format of `investigation/ledger.md`, the running record the synthesis is written from, with its plan section and its table of reduction attempts; reading a long ledger by its sections when resuming, and reading before patching |
| `geo-play-prospect-evaluation` | the gates before the play, prospect and risk stages; the five domains' elements; the element status scale; the maturity ladder; materiality classes in place of a chance of success; the one risk brief; the reduction loop, including settled failures |
| `geo-synthesis-audit` | the structure and citation rules of a synthesis, and its scientific audit |
| `geo-investigation-report` | the close (the ledger's Synthesis section and Final status block, the synthesis given to the person, the ledger as a download, one closing sentence that offers the report, no question); on the person's request, `request_report`, the review of the draft with `report_draft`, three rounds at most, and the delivery |
| `geo-report-editor` | Geo Oracle as the report's editor in chief: the commission to the writer, the reader's questions and a private answer key, starting the outside reader, reading the outline, the reader's report and the draft, the record check, few ranked notes that ask for revision, and the verdict |
| `geo-human-on-the-loop` | how to ask (the summary in the chat, the decision in a short question), the supervision question, the objective and deliverables recorded at activation (one result per deliverable), the checkpoint, accept, refuse and edit, partial deliveries, changing mode mid-investigation, and the work gate; one decision per question, and an upstream follow-up option when a result fails a test |
| `geo-webapp-guide` | the web app as the person sees it (sessions, uploads to the inputs folder, Progress, Results, the Viewer and its editing, Petrel files), for answering how-to questions; the only skill not about running an investigation |

`geo-human-on-the-loop` is the counterpart of `hotl.py`: the gateway enforces the
gates by refusing calls, and this skill tells Geo Oracle how to satisfy them.

### `literature-review-agent-skills` (11)

| Skill | Covers |
| --- | --- |
| `lit-search-protocol` | search planning: expanding terms across formation, historical and stratigraphic names; which tool for which job; the reply-size settings for each connector; the search log and its methods statement |
| `lit-inputs-library` | listing the shared inputs folder completely (paged by `offset`) and confirming what is there; reading, searching and importing; fetching open-access documents for one investigation, and what a landing page or a stub limits the access level to; which specialist owns each kind of table |
| `lit-source-appraisal` | the authority, evidence basis, geographic relevance and independence of a source |
| `lit-source-verification` | resolving works to DOIs or OpenAlex identifiers; verifying every citation; the retraction check through `search_works` |
| `lit-evidence-extraction` | mapping extracted evidence onto the findings structure, including the four `source_reference` forms (published work, retrieved copy, project document, folder listing), with `type:`, `prov:` and `m:` |
| `lit-geoscience-question-bank` | question sets and evidence checklists for decomposing a request, for each resource type |
| `lit-synthesis-report` | synthesis across sources, conflicting literature, careful language for consensus; methods statements for the investigation report |
| `lit-investigation-report` | the mechanics of the formal investigation report: reading the frozen bundle with `lit_read_bundle` (the overview, digest, ledger and supervision record, each to its last page); the draft JSON (sections, headings, figures, tables, labels, hidden ledger tags, citation markers, derived values); the published work the writer may add to the Introduction, Setting and Discussion; conclusions that restate the investigation's and never raise, lower or add to them; what the renderer refuses and warns on; rendering with `lit_render_report`; revisions |
| `lit-report-examples` | worked examples for the investigation report: weak passages beside better ones, with the reason for each change, and how to answer a renderer's note by revising |
| `lit-report-reader` | reading a finished report as its first outside reader: the report and nothing else (`lit_read_bundle` part `report`), three readings (the questions, the methods, the numbers and figures), a later round on a revised report, and what to return |
| `lit-report-writing` | how to write the investigation report as an argument for a reader who was not in the investigation: how to work (read, decide the answer, outline, draft, reverse-outline, reread, tag last), a report whose main question stays open, what each section does, paragraphs, terms, numbers and status words, figures and captions, and how to answer the renderer's notes by revising and not by adding |

### `regional-geology-agent-skills` (9)

| Skill | Covers |
| --- | --- |
| `regional-core` | the task procedure, scope tags, the transfer checklist, the memo; the plan rows and alternatives with tests; the method cautions read at planning; methods statements for the investigation report |
| `regional-data` | areas of interest, the reference-data catalogue and what to do when a dataset cannot be fetched, supplied GIS files, grid sampling |
| `regional-stratigraphy` | time-scale discipline, chronostratigraphic charts, hiatuses and overlaps |
| `regional-structure-stress` | fault trends, the orientation of maximum horizontal stress, stress regime, domain boundaries |
| `regional-thermal` | heat-flow statistics, conductive geotherms, calibration to corrected well temperatures |
| `regional-basin` | backstripping and decompaction, stretching fits, burial history, the basis of each expectation |
| `regional-potential-fields` | gravity and magnetic transforms, lineaments as observations, depth to source |
| `regional-seismicity` | catalogue summaries, magnitude of completeness, b-values and their limits |
| `regional-visualisation` | maps, rose diagrams and profiles; describing before interpreting |

### `seismic-interpreter-agent-skills` (9)

| Skill | Covers |
| --- | --- |
| `seismic-core` | the operating procedure and the findings contract; the plan rows and alternatives with tests; the method cautions read at planning; methods statements for the investigation report |
| `seismic-data-qc` | uploads, SEG-Y header scanning, ingest decisions, resolution |
| `seismic-2d-lines` | 2D lines: loading, what one line can show, ties at crossings, a horizon mapped from lines |
| `seismic-attributes` | choosing, setting up, running and reading the attribute tools |
| `seismic-structural` | horizon tracking with seeds guided by the synthetic, faults (deep learning by default, or the classical method; candidates kept apart) and throw, structure and isochron maps, closure and spill |
| `seismic-attribute-interpretation` | bodies by recipe: channels by stratal slices first and per sample second, over the whole volume between all tracked horizons (an interval only on request), with wells; faults when the fault-likelihood check looks poor; karst and other bodies; constraints, seeds and the catalogue |
| `seismic-stratigraphic` | terminations, key surfaces, seismic facies, stratal slices |
| `seismic-qi` | when amplitudes can be trusted; wavelet, synthetic and well tie, including the range of phase the tie searches; AVO |
| `seismic-visualisation` | reading `seismic_describe_section`, the agent's only view of a section |

### `petrophysics-agent-skills` (14)

| Skill | Covers |
| --- | --- |
| `petro-core` | the task procedure, analysis mode, domain emphasis; the plan rows and alternatives with tests; the method cautions read at planning; methods statements for the investigation report |
| `petro-data-qc` | imports, LAS and CSV loading, mnemonics, units and their conflicts, headers |
| `petro-shale-volume` | choosing a shale-volume method and endpoints; comparing at least two methods |
| `petro-porosity` | density, neutron-density and sonic porosity by lithology, fluid and hole condition |
| `petro-saturation` | the order of preference for water resistivity, temperature correction, Archie against shaly-sand models |
| `petro-saturation-height` | Leverett J and Brooks–Corey fits, laboratory-to-reservoir conversion |
| `petro-permeability` | core transforms with 10th to 90th percentile bands, flow units, Timur |
| `petro-net-pay` | cut-offs, evaluation with bad hole excluded, zone summaries |
| `petro-nmr-image` | DLIS frames; NMR volumes and permeability; borehole images, with candidates that a person confirms |
| `petro-lithology` | matrix identification, multimineral solutions checked by reconstruction |
| `petro-core-scal` | core-to-log depth shift, overburden correction, log against core statistics |
| `petro-rock-physics` | fluid properties including CO2, measured or predicted shear velocity, Gassmann substitution and the clay moduli in the mineral mix |
| `petro-pressure-temperature` | pretest quality control, gradient legs, contacts from gradient intersections |
| `petro-time-depth` | checkshots, datums, offset correction, sonic integration with drift |

### `structural-geology-agent-skills` (8)

| Skill | Covers |
| --- | --- |
| `structural-core` | the task procedure, the rule against inventing structure, the validity record with evidenced explanations of failed tests for `sg_consistency`; what validation and challenge ask in a fresh session; the plan rows, alternatives with tests and the evolution; the method cautions read at planning; methods statements for the investigation report |
| `structural-data-qc` | other agents' products and sidecars: domain, pick uncertainty, scope, validity |
| `structural-geometry` | orientation statistics, mean planes and sets, fold axes by the pi method |
| `structural-displacement` | throw profiles, displacement against length, growth by expansion index |
| `structural-networks` | fault-network topology, connectivity, relative ages |
| `structural-modelling` | fault planes and horizons per block, every horizon asked for, the rule for closure size, validity tests, realisations |
| `structural-geomechanics` | the stress tensor with depths by datum, slip and dilation tendency, critical pore pressure |
| `structural-fault-seal` | juxtaposition, shale gouge ratio, shale smear factor, column heights |

### `stratigraphy-geology-agent-skills` (8)

| Skill | Covers |
| --- | --- |
| `strat-core` | the two ledgers, the order of preference for tie points, the consistency record; what validation and challenge ask in a fresh session; the plan rows, alternatives with tests and the evolution; the method cautions read at planning; methods statements for the investigation report |
| `strat-data-qc` | correlation logs and well tops, sidecars, the depth rule for deviated wells |
| `strat-log-correlation` | ranking tie points, dynamic time warping constrained to anchors |
| `strat-sequence` | stacking patterns from gamma ray, candidate maximum flooding and maximum regressive surfaces; the evidence that ties a sequence boundary, and the two models for its correlative conformity |
| `strat-chronostratigraphy` | age models from dated samples and datums, the seeded envelope, missing time |
| `strat-biostratigraphy` | biostratigraphic events as tie points, event ordering, graphic correlation |
| `strat-unconformities-thickness` | isochores and isopachs, the zone isochores and zero edges of a static model, minimum eroded thickness, missing time at a hiatus, erosion against fault cut-out |
| `strat-visualisation` | correlation panels, the two-datum check, what a panel may support |

### `sedimentology-agent-skills` (7)

| Skill | Covers |
| --- | --- |
| `sed-core` | the interpretation ladder; diagnostic evidence before suggestive; what validation and challenge ask in a fresh session; the plan rows and alternatives with tests; the method cautions read at planning; methods statements for the investigation report |
| `sed-core-description` | the fixed vocabulary: Wentworth classes, structure and contact codes, bioturbation index; features a description names as absent or doubtful, which get no code; lithofacies codes; cuttings; described thicknesses, and baffle beds and sand packages per well from `sed_baffle_summary` (a vertical record at the well, not lateral continuity) |
| `sed-data-qc` | registering descriptions, analyses, analogue tables and photo indexes; the depth rule |
| `sed-facies-analysis` | transitions, the embedded Markov test, Walther's law, excluding key surfaces |
| `sed-depositional-systems` | the diagnostic matrix for each environment; how an association becomes an environment |
| `sed-carbonates` | carbonate texture (Dunham; Embry and Klovan), grains and fabrics, the carbonate code, the facies belts |
| `sed-visualisation` | graphic logs and transition diagrams; what a figure may support |

### `subsurface-play-agent-skills` (8)

| Skill | Covers |
| --- | --- |
| `play-core` | the ordinal status scale, including `disfavoured` for evidence against: a tie of grades stays disfavoured, and the evidence on the other side is listed as conflicting, also after a lift; the scope rule; the weakest link; dependencies; what validation and challenge ask in a fresh session; the plan rows and alternatives with tests; the method cautions read at planning; methods statements for the investigation report |
| `play-data-qc` | other agents' products and claims, their ledgers, scope and transfer |
| `play-petroleum-systems` | hydrocarbon elements and processes, the events chart, the critical moment as stated by the investigator |
| `play-co2-storage` | CO2 storage elements with containment kept separate; the pressure limit; trapping through time |
| `play-geothermal` | convection- and conduction-dominated plays; heat, permeability, fluid, recharge |
| `play-hydrogen` | natural hydrogen and underground hydrogen storage; why timing differs |
| `play-well-outcomes` | every well as a success, a failure on a named element, or undetermined |
| `play-visualisation` | status matrices, events charts, dependency graphs |

### `prospect-target-agent-skills` (7)

| Skill | Covers |
| --- | --- |
| `prospect-core` | the maturity ladder, readiness tests R1 to R7, the refusal rules; what validation and challenge ask in a fresh session; the plan rows and alternatives with tests; the method cautions read at planning; methods statements for the investigation report |
| `prospect-data-qc` | closures, play matrices, ledgers and companion tables; registering constraints |
| `prospect-definition` | closures into candidates, what each readiness failure means, the maturation plan |
| `prospect-scenarios` | trap, fill and contact alternatives, and what would separate them |
| `prospect-volumetrics` | gross rock volume from a closure's cells, cut at the reservoir base and computed per realisation; sourced inputs; the CO2 displacement efficiency |
| `prospect-target` | the well target under licence, keep-out and existing-well constraints |
| `prospect-visualisation` | closure maps and maturity tables; what a figure may support |

### `risk-uncertainty-agent-skills` (7)

| Skill | Covers |
| --- | --- |
| `risk-core` | no scores; materiality by flip test, carrying the test's provenance identifier; no new geology; what validation and challenge ask in a fresh session; the plan rows; the method cautions read at planning; methods statements for the investigation report |
| `risk-data-qc` | importing Geo Oracle's ledger and reading it as data; product sidecars |
| `risk-register` | collecting every uncertainty from the ledger, findings and sidecars, and typing it |
| `risk-materiality` | the four flip tests (play status, maturity, threshold straddle, scenario comparison) and the classes they give, including a settled failure |
| `risk-failure-modes` | failure modes by domain from a fixed library: mechanism, elements, detection |
| `risk-audit` | contradictions carried with both sides; load-bearing assumptions |
| `risk-planning-and-visualisation` | the reduction plan: actions, owners, modes, neutral framing; after the wave, every attempt's outcome by name (settled, settled as a failure, narrowed, unchanged, newly material, overturned, newly a settled failure, changed) |

### `static-modelling-agent-skills` (8)

| Skill | Covers |
| --- | --- |
| `static-core` | what the agent can do now (check the inputs, build the zone framework and the grid, put the logs in the cells, estimate a property, make realizations of facies and properties, fill the water saturation, take the volumes) and what it cannot do (find the shape of a body, quantities at the surface); compute in tools, reason in the model; the modelling stages and who makes each input; the validity ledger M1-M7; conflicts and ceilings |
| `static-data-qc` | the input check and how to read its stages and conflicts; what to look for in a sidecar; supplied files that are not products |
| `static-framework` | the zone framework: its inputs, wells only, the three rules that share the misfit, the tie to the wells, tests M1 and M2, faults and segments |
| `static-grid-upscaling` | cell size, direction and layers of the corner-point grid; rock volume; the average for each curve; M2 on the cells; the export to Petrel |
| `static-visualisation` | a figure of a chosen layer or section with `sm_render`, equal colours for two models, what a figure cannot prove |
| `static-facies-property` | realizations: facies with and without an order, the chance of each facies, seismic bodies and attributes for the facies, proportions by zone or by layer, a property inside each facies, tests M3 and M4, what the spread shows |
| `static-saturation-volumes` | the saturation-height function, the contact and the closure, one call for each accumulation, net rock, bulk, pore and hydrocarbon pore volume, the uncertainty of the surfaces and faults, tests M6 and M7, the ledger and the status of the model, what the spread of a volume shows |
| `static-geostatistics` | the well data in the cells, declustering, when a variogram can be fitted and when a prior range is needed, the choice of kriging, test M5, what a kriged estimate cannot show, a property that follows a seismic attribute or another property |

## Working on skills

**Adding a skill.** The skill does not exist for an agent until all four steps
are done.

1. Create `<pack>/<tag>-<subject>/SKILL.md` with `name` matching the directory
   and a `description` that says when to read it, naming any tool it governs. End
   it with `<!-- end of skill: <name> -->`.
2. Add a row to the skills table at the end of
   `agents/system_instructions/<agent>_system_prompt.md`, or it will not be read.
3. Add the directory name to the agent's pack in `[skills.packs]` in
   `ops/agents.toml`, then run `ops/provision.sh <instance> --apply` (`standalone` or `hosted`).
4. Commit and push. TrueForge reads the skill from GitHub, so until it is pushed
   the skill is registered but empty.

**Changing a skill.** Check four links:

- the tool names it mentions;
- anything a core skill says about evidence classes, claim status, scientific
  status or missing data, which must match the models in `geological_mcp.py`;
- the skills table in the system prompt, which `tests/static/test_prompts_skills_settings.py`
  checks;
- the pack listing in `ops/agents.toml`, which the provisioner checks.

Renaming a skill touches three of these at once. Editing only the body touches
none of them, but still needs a push, and the end marker must stay the last
line.

**Deleting a skill.** Remove its row from the system prompt first, because a
prompt that names a missing skill makes the agent spend an iteration looking for
it. Then remove it from `[skills.packs]` and re-provision. The provisioner never
deletes a registration, so the old entry stays in TrueForge's settings until it
is removed there by hand; it is harmless unless an agent is attached to it.

**Conventions throughout.** Describe before interpreting. Never upgrade a
classification, only downgrade it. Cite the provenance identifier of every
number. Record a missing capability in the limitations rather than working
around it. State what a figure may not be used to support. Software enforces
none of these; they hold because every core skill repeats them.
