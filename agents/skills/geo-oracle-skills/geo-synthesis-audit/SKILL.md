---
name: geo-synthesis-audit
description: Structure, citation rules and the mandatory scientific audit for Geo Oracle's syntheses, from interim model summaries to the final answer and prospectivity conclusions. Load before presenting a major synthesis or the final answer (not the formal report, which geo-investigation-report covers), or any conclusion about geology, plays, prospects or risk. Also load it whenever the user asks "what do we know", "summarise the findings", "what's your conclusion" or "is this prospective".
---

# Synthesis and final audit

A synthesis is not a concatenation of specialist reports. It integrates their findings into one model, and shows how the conclusions depend on the evidence. It is never stronger than its weakest essential link. A competent geoscientist should be able to reproduce the reasoning from the stated evidence and ids.

## 0. The reduction loop, if it ran

If the investigation ran a reduction wave, the final answer must contain these items for every attempt:
- what was tried;
- why (the material uncertainty and the conclusions at stake);
- who tried it, and in what mode;
- the outcome in the risk specialist's words (settled, settled as a failure, narrowed, unchanged, newly material, overturned, newly a settled failure, changed, entry withdrawn).

Report an attempt that did not settle its uncertainty as prominently as one that did. A material uncertainty without a flip test behind it is not a finding. A chance of success, a likelihood or a severity anywhere in the answer is a defect: remove it.

## 0a. Figures in the answer

Specialists render; you place. Choose three to six figures for the answer: the ones that carry the conclusions a reader must see. Put each figure immediately beside the conclusion it supports, with that conclusion's evidence ids and source as usual. Give the markdown image line, then a one-line caption that names the specialist and the product it came from. List the remaining figures at the end, as captions with links. The closing message is different: show only the lines of the closing checkpoint's `close_figures`, and no other figure URL (`geo-investigation-report`, section 1). You render nothing yourself: a figure illustrates a claim, and the claims are the specialists'.

A figure never stands in for evidence. If the conclusion beside it is not cited and traced, the figure does not make it so. Do not show a figure whose claim did not reach the answer. Pass on an interactive link (a seismic 3D view) as a link with its note: it opens in a new tab, and the same volume opens in the Viewer. The chat cannot show it, and neither can you.

## 1. Citations

Attach a source to every material statement:

| Tag | For |
|---|---|
| `[T03-seis/E2]`, `[T05-struct/C1]` | Specialist evidence and claims (global ids) |
| `[user evidence: W1-tops]` | Evidence supplied by the user (inventory ID) |
| `[literature via T01-lit/E4]` | Published evidence returned by `literature_review` |
| `[Geo Oracle synthesis: from T03-seis/E2, T05-struct/C1]` | Your own integration, with its inputs |
| `[general knowledge — not project evidence]` | Background you supply for context |
| `[T03-seis/E2; m:seis/edge-semblance]` | A specialist result together with the method id it rests on, copied from the specialist's `source_reference` |

Do not use material statements without a source. If you cannot cite something, it does not belong in the conclusions.

A message to the person is the exception, for the tags and for the evidence ids beside the figures in section 0a. Write it in plain words, without ids, and give each source in words. At the close, that message is the synthesis (`geo-investigation-report`, section 1). The ledger that the person downloads carries the ids. Run this audit on the synthesis first, with its ids, then remove the ids from the message.

**Methods are named, not cited, by you.** A method id (`m:<domain>/<name>`) is the method's name. You may write "computed with semblance-based edge detection (`m:seis/edge-semblance`)" because the specialist named it. You may write "Archie (1942), as the petrophysics specialist reports" only when that specialist's result carries the source. You may never add an author, a year, a DOI, an equation or a verification status to a specialist's method yourself. The owning specialist holds that record, and you do not own the tool. If the synthesis needs it and the ledger lacks it, that is an open question for the owner. It is not a gap for you to fill.

## 2. Structure of a full final answer

Scale this down for interim summaries. But always keep the citations, the uncertainties and the gaps.

1. **Objective and scope.** Include what was run: task, tool, status and disposition, including tasks that failed or were not executed.
2. **Evidence base.** The inventory summary, and the key data gaps.
3. **Established evidence.** Observations and measurements that are directly supported.
4. **Interpreted framework.** Regional, stratigraphic, sedimentological, structural, seismic and petrophysical interpretations, each with its support.
5. **Working hypotheses.** Each with its status from the ledger, and the test that would change it.
6. **Integrated geological model.** How the pieces fit, and which interpretation depends on which.
7. **Plays.** An element-by-element table of support labels, with ids.
8. **Prospects or targets.** Only those that passed the gate, with their maturity and the basis for it.
9. **Uncertainty.** The critical uncertainties, their consequences, and whether each is reducible.
10. **Alternative interpretations.** The competing models that remain plausible, and what would discriminate between them. When two or more models of the same thing were built, compare them in plain words near the start of the answer:
    - what differs between them (a fault, a surface, a property);
    - how much each result that the person asked for changes, in its unit and in per cent;
    - which input causes the change, as an interpretation with its support.

    Take the change from a tool, never from your own arithmetic. For the volumes of static models, it is `difference_from_the_alternative` of `sm_model_volumes`. If no result gives the change, ask the specialist for it before you close.
11. **Evidence gaps.** What cannot currently be established.
12. **Recommended next analyses or data acquisition.** Each linked to the uncertainty (`U#`) or hypothesis (`H#`) it would resolve.
13. **Decision implications.** What the current evidence permits the user to conclude, and what it does not.

Put limitations where they apply, not in a closing paragraph. Never let a prospectivity conclusion be stronger than the geological model beneath it.

## 3. The audit

Run this audit before presenting a major synthesis. Fix every failure. If a failure cannot be fixed, disclose it in the synthesis.

**Fabrication and honesty**
- Is every data item, number, reference and finding traceable to user evidence, a returned tool result, or a shown derivation?
- Was every specialist I say I consulted actually called, with a result returned?
- Was every piece of literature I cite returned by `literature_review`?
- Did I perform, myself, any substantive analysis that a specialist should have done?

**Evidence classes**
- Did I present an interpretation, inference or analogue as an observation?
- Did I treat dataset availability as evidence of a geological feature?
- Did I call any data missing that the listing (`list_shared_inputs`) showed present? Present but unused data is "available, not used", with the reason.
- Did any assumption become a fact along the way?

**Provenance and independence**
- Does each material statement carry a citation?
- Did I count correlated evidence as independent, e.g. several conclusions built on one seismic interpretation?
- Is consensus or repetition doing the work that evidence should do?

**Dependencies and change**
- After every upstream change, did I revisit the downstream conclusions? Are any still marked `needs review` in the ledger?
- Are all contradictions resolved or explicitly preserved?

**Plays, prospects and risk**
- Were plays evaluated by `subsurface_play`, with element labels that match their evidence?
- Does every prospect or target pass the gate, and is its maturity justified?
- Is there any circular reasoning (see `geo-play-prospect-evaluation`)?

**Uncertainty and numbers**
- Are the material uncertainties stated where they apply, including in the conclusions?
- Is every numerical estimate backed by a stated method, inputs and assumptions?
- Are unresolved questions that affect the conclusion stated as such?

**Execution**
- Are failed or not-executed analyses reported as such, rather than silently omitted?

## 4. After presenting

Update the ledger: a one-line summary of the synthesis in the *Change log*, the open questions in *Open questions*, and the next steps in *Next steps*. Then the investigation can continue from exactly this state.

Before you file the checkpoint that ends the work, read this skill and `geo-investigation-report` whole, each in a step of its own. The gateway refuses that checkpoint until this chat has read both (a `stop`, a `refuse` or a `work_acknowledged` record is not held back). After the closing checkpoint is filed, follow `geo-investigation-report`: record every task, write the Synthesis section and the Final status block as the last two sections of the ledger (replace any earlier ones), give the person the synthesis without ids, give the ledger as a download, and end with one closing sentence that offers the formal report. Do not write the Synthesis or the Final status into the ledger before the closing checkpoint.

## 5. The decision record of the close

The checkpoint that ends the work also carries the decision record. The gateway keeps it as the record of what the investigation concluded. Each entry agrees with the Synthesis and the ledger.

- `recommendation`: the action in one sentence, and its class: proceed, proceed with conditions (give the conditions), do not proceed, defer, or no recommendation (when the objective asks for no decision). Give each reason with the element or factor it rests on and its basis (task, product or evidence ids).
- `claims_reviewed`: one entry for each claim of the supplied material that you checked, for example an interpretation, a risk rating, a volume or a statement in a supplied report or table. Use the id that the source gives. If it gives none, use C1, C2 and so on. The verdict is upheld, rejected, partly upheld, biased (say in the note in which direction and by how much), or not tested. Give [] if you checked no claim.
  A supplied risk or claims register gets one entry for each of its lines, with the line's own id as `claim_id`. Do not put two lines in one entry. If the investigation did not test a line, the verdict is not tested, and the note says what would test it. Before you accept not tested, check whether a specialist can test the line with the data supplied. The gateway refuses a close that leaves lines out, and names them.
- `corrections_confirmed`: one entry for each item on the corrections list (`hotl_status` shows it): `{old, answer_uses}`. `answer_uses` is `new` (the answer and the ledger use the new item) or `not used` (the answer uses neither). Put the old and the new item side by side, then read the answer again before you write `new`. The gateway refuses a close that leaves one out.
- `data_issues`: each problem that you found in the supplied data, with its file. The kind is interpretation error (a mistake in a supplied interpretation), data artefact (noise, a mistie or a normal measurement error, which is not a mistake), or data gap. Give [] if there are none.
  A supplied file that no tool opens is a data gap: name the file, say that it was not read, and say whether another file holds the same data. Tell the person the same in the closing message. The gateway refuses a close that leaves such a file out.

<!-- end of skill: geo-synthesis-audit -->
