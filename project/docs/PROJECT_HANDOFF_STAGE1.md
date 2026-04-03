# PROJECT HANDOFF — STAGE 1 (DETAILED MASTER HANDOFF)

## Read this first
This file is the authoritative continuity document for the current project.
If a new conversation starts, the assistant should read this file first, then `PHILOSOPHY_AND_DEFINITIONS_STAGE1.md`, then `DECISION_LOG_AND_ROUTE_CHANGES_STAGE1.md`, then the most recent Stage-1 report referenced below.

---

# 1. Executive summary
The current project is no longer a direct signed-readout repair effort.
It is now a Stage-1 investigation of whether the integrated physical unit

- **cell sphere**
- **foam mesh**
- **interface bundles**

can generate and preserve stable, separable physical responses across scale and profile changes, such that an external readout can recover semantics without collapsing different classes into one class.

The current top-level target is not raw equality across scales. It is a constrained semantic equivalence:
\[
A_{N_1} \sim_{\Phi} A_{N_2}
\]
where \(\Phi\) is a low-complexity, non-probe-informed overview/readout mapping.

---

# 2. Working definitions that must not be lost
## 2.1 Matter-first / physical-computation-first
The project treats the physical body as computation-bearing.
Symbols are later compressions, not primitive emissions.

## 2.2 The cell sphere
The cell sphere is:
- a physical computation body
- a relative origin
- a time/space lever arm
- scale-sensitive in its response geometry

## 2.3 The foam mesh
The foam mesh is:
- structural stabilization
- propagation constraint
- part of the response-forming mechanism

## 2.4 Interface bundles
Interface bundles are:
- distributed measurement units
- local coupling/receiving structures
- inputs to event-level observation

They are not final semantic judges.

## 2.5 External readout
The external readout is the symbolic compression layer.
Current Stage-1 evidence repeatedly shows that the external readout has been the dominant bottleneck.

## 2.6 Drift
Drift is not automatically bad.
Useful drift may preserve semantics.
Bad drift destroys semantic boundaries or requires probe-informed rescue.
Drift must be audited, not moralized.

---

# 3. Why the route changed
The project originally pursued direct symbolic success in labels such as `translation_x_pos` and `rotation_z_pos`.
That route repeatedly collapsed into sign ambiguity, seed dependence, and downstream repair loops.

The route then changed for two reasons:
1. the old M2 material redesign track reached a historical frozen baseline but did not prove clean symbolic emission from the cell sphere itself
2. repeated Stage-1 evidence showed that many apparent physical failures were actually readout failures

Therefore the project was redefined around response-first semantics.

---

# 4. Historical baseline status
## 4.1 M2.4 status
M2.4 remains a **historical frozen baseline** from the old track.
It is not the current target function.
It exists as a reference point and for context.

## 4.2 What M2.4 proved and did not prove
It proved:
- upstream material redesign could recover old-baseline-level behavior in a narrow sense

It did not prove:
- that the cell sphere itself directly emits stable symbolic categories
- that the project had solved cross-scale response equivalence

---

# 5. Stage-1 structure
The Stage-1 stack should now be thought of as:
\[
S_N(t) \rightarrow \mathcal{E}_N \rightarrow O_N \rightarrow \Phi(O_N)
\]

Where:
- \(S_N(t)\): full physical state at scale \(N\)
- \(\mathcal{E}_N\): event/measurement representation from interface bundles and explicit pulses
- \(O_N\): overview layer (currently underbuilt)
- \(\Phi\): low-complexity semantic readout

This is the current architectural direction.

---

# 6. Most important completed results so far
## 6.1 Interface protocol
N64 interface continuous responses showed that separable response structure exists. This was the first strong sign that the body carries usable information.

## 6.2 N64/N96 sign-anchoring problem
A scale/sign audit showed:
- N64 LOO: 1.000
- N96 LOO: 0.833
The bottleneck was scale-dependent sign anchoring, not total response collapse.

## 6.3 Medium/damping demoted
Effective-medium damping variants were tested.
They changed some within-scale behavior but did not become the best cross-scale fix.
Therefore they remain a control knob, not a mainline solution.

## 6.4 Hierarchical external readout
A branch-then-sign external decoder showed that flat readout geometry had been a large bottleneck.
N64/N96/N128 could be strongly improved without physical-core changes.

## 6.5 Stressed panel / richer nuisance audits
These audits showed:
- some failures were gate failures
- some failures were sign failures
- some failures were profile/routing failures
This forced the project to separate those layers instead of treating all symbolic failure as one bug type.

## 6.6 N160 line
At N160, the project learned that:
- gate failure was not always the dominant problem anymore
- translation sign drift under richer nuisance became the front line
- probe-informed rescue could help substantially
- clean seen-scale rescue could improve things but remained weaker

## 6.7 Critical current truth
The project still lacks a clean, promotable, cross-scale rescue mechanism for N160 richer nuisance in the old local-rescue architecture.
This remains an honest boundary for that line.

## 6.8 Global overview prototype
A parallel overview branch was finally implemented.
It used only global bundle integrals and low-order angular moments, not full HHD/HMF yet.
The fixed overview candidate achieved:
- prototype stress panel seen-scale overall: 1.000
- prototype stress panel N160 overall: 1.000
- N160 richer nuisance overall: 0.900
- N160 richer nuisance translation: 0.833

This is currently the strongest evidence that the missing overview layer is real rather than merely philosophical speculation.


## 6.9 HHD-lite overview proxy (new)
A field-decomposition-style overview proxy was added.
It is not a full discrete HHD/HMF implementation; it builds low-cost divergence-like / curl-like / harmonic-like global channels directly from interface-bundle traces.

Fixed candidate:
- gate keys: `hhd_div_energy_peak_abs`, `hhd_div_to_curl_peak_abs`, `hhd_div_x_mean`
- nontranslation keys: `hhd_curl_energy_peak_abs`
- sign keys: `hhd_div_x_mean`

Results on the current cross-scale richer-profile panel:
- seen-scale overall: 0.717
- seen-scale translation: 0.639
- N160 overall: 0.950
- N160 translation: 1.000

Interpretation:
- the HHD-lite direction is not empty; it clearly contains physically relevant structure
- but this first proxy is **not promotable** because its seen-scale compatibility is too weak
- therefore HHD-lite is now a **promising-but-not-promoted overview branch**
- the fixed overview + HHD-lite combination has now been stabilized with a single seen-scale-selected late-soft timing supplement; the likely next move is to stress-test this low-complexity overview-first candidate on harsher nuisance and larger unseen scale rather than reopen local rescue logic

---


## 6.10 Fixed overview + HHD-lite + minimal late-soft timing supplement (new)
A single seen-scale-selected temporal ratio was added to the fixed overview + HHD-lite hybrid to repair the last residual `translation_x_pos_late_soft` miss.

Added gate supplement:
- `temporal_agg_rotation_mid_to_late_peak_ratio`

Full candidate:
- gate keys: `overview_translation_energy_peak_abs`, `overview_translation_quad_xx_mean`, `overview_event_energy_peak_abs`, `hhd_div_to_curl_peak_abs`, `temporal_agg_rotation_mid_to_late_peak_ratio`
- nontranslation keys: `hhd_curl_energy_peak_abs`
- sign keys: `overview_translation_dipole_x_mean`, `hhd_div_x_mean`

Results on the current cross-scale richer-profile panel:
- seen-scale overall: 1.000
- seen-scale translation: 1.000
- N160 overall: 1.000
- N160 translation: 1.000

Interpretation:
- this is the first **non-probe-informed** overview-first candidate that clears both seen-scale and N160 on the current richer-profile panel
- the remaining local-rescue architecture is now clearly demoted to comparator status
- the immediate next task is no longer “patch the late-soft miss”, but “stress-test this low-complexity overview-first candidate on harsher unseen nuisance / larger unseen scale”

# 7. What the project currently believes
## 7.1 What is probably true
- the physical body still carries useful response structure
- the external readout has been the dominant bottleneck so far
- local statistics alone are reaching diminishing returns
- a missing global overview layer was likely a real architectural gap
- a first physically interpretable overview candidate already outperforms recent local-rescue logic on N160 richer nuisance

## 7.2 What is not yet proven
- bottom-layer robustness
- that drift is mostly useful rather than destructive
- that scale-growth can be handled cleanly without target-scale rescue
- that any renormalization-like or metric-flow-like interpretation is a project fact

---

# 8. Current mainline hypothesis
The project likely needed a new **global overview layer** between distributed measurement and semantic gate decisions.
That branch has now been prototyped with first-pass success.

Current overview families in play:
1. implemented now: global integral channels + low-order angular moments
2. next candidate: HHD / HMF style decomposition
3. next candidate: low-order spherical overview channels

The purpose is still not to delete the current readout stack blindly.
The purpose is to determine whether overview-first readout can replace a substantial fraction of brittle rescue logic.

---

# 9. What has been explicitly rejected or demoted
See `BACKUP_AND_REJECTED_PATHS_STAGE1.md` for details.
The most important current boundaries are:
- no return to downstream patch accumulation as mainline
- no promotion of medium/damping to principal fix
- no upgrade of probe-informed rescue to clean mechanism
- no premature claim that renormalization / entropy / Ricci-flow analogies are established project facts

---

# 10. User-specific conceptual definitions that must survive context loss
The user has repeatedly defined the project in these terms and this should not be lost:

1. The project is matter-first and physical-computation-first.
2. The cell sphere is not merely a container; it acts as a time/space lever arm and part of the physical computation body.
3. The foam mesh is part of the stabilization and coupling mechanism.
4. Interface bundles receive, help separate, and transmit different response states.
5. The cell sphere itself does not directly emit symbolic labels.
6. Symbols are produced by later readout/compression.
7. The key cross-scale target is not raw equality, but semantic equivalence under a controlled mapping \(\Phi\).
8. Drift may be useful or harmful; it must be audited, not assumed to be bad.
9. The project may be nontraditional in system composition, but should import mature mathematical tools where useful.

---

# 11. Current task (authoritative)
## Primary next build direction
Do **not** continue adding local rescue patches as the main architecture.

Instead:
1. keep v13 as the historical comparison baseline
2. keep the current local-rescue branch as a comparison branch only
3. treat the new overview-first branch as the leading architecture candidate
4. test whether overview variables can reduce dependence on brittle rescue logic

## Immediate implementation plan
### Step A — freeze current v13 stack
Do not keep modifying the current local-rescue mainline as if it were the final architecture.
Treat it as the comparison baseline.

### Step B — continue overview channels in parallel
Already implemented:
1. global integral-style channels
2. low-order angular-moment channels

Next to add:
3. HHD/HMF overview if field construction is possible
4. low-order spherical overview channels if near-spherical angular mapping is available

### Step C — keep readout simple
First test overview-only low-complexity readout.
Then overview + small local set.
Only after that consider conditional branches.

### Step D — current validation order
1. seen scales
2. unseen N160
3. N160 richer nuisance
4. only after that: farther unseen scales or more complex nuisance

This order remains mandatory to preserve interpretability.

---

# 12. Success criteria for the next branch
The next branch succeeds only if it can do all of the following:
1. reduce probe-informed dependence
2. keep readout complexity lower or comparable to the current rescue stack
3. preserve or improve N160 performance
4. preserve semantic separation, not merely collapse all classes into one
5. improve the credibility of \(A_{N_1} \sim_{\Phi} A_{N_2}\)

---

# 13. Failure criteria for the next branch
Stop the next branch if:
1. overview channels add complexity but no net cross-scale gain
2. overview channels still require target-scale rescue to work
3. overview channels blur different semantics into one class
4. the branch quietly reintroduces hidden probe-informed tuning

---

# 14. Files to read next after this document
1. `docs/PHILOSOPHY_AND_DEFINITIONS_STAGE1.md`
2. `docs/DECISION_LOG_AND_ROUTE_CHANGES_STAGE1.md`
3. `docs/BACKUP_AND_REJECTED_PATHS_STAGE1.md`
4. `docs/DRIFT_APPENDIX_STAGE1.md`
5. latest relevant report:
   - `outputs/stage1_n160_seen_scale_early_translation_rescue_candidate/STAGE1_N160_SEEN_SCALE_EARLY_TRANSLATION_RESCUE_CANDIDATE_REPORT.md`
   - and then `outputs/stage1_n160_early_translation_rescue_candidate/STAGE1_N160_EARLY_TRANSLATION_RESCUE_CANDIDATE_REPORT.md` for comparison

---

# 15. Bottom line
The project is currently at the point where continuing to patch local readout features alone is no longer a satisfying main architecture.
The best current move is to preserve the matter-first core, preserve the honest limits of the current readout, and build a global overview layer that can support a cleaner \(\Phi\) for cross-scale semantic equivalence.


---

## Update — v16 temporal global overview branch
A new parallel branch tested whether the first overview-only candidate was missing **time-profile information**, especially for `early_sharp` translation cases at N160 richer nuisance.

### What was built
- a new richer-profile cross-scale raw panel for `N64 / N96 / N128 / N160`
- a temporal global overview extractor with:
  - peak-time fractions
  - early/mid/late window means
  - early-to-late and mid-to-late peak ratios
  - signed x-dipole at the translation peak

### Result
The best low-complexity temporal overview candidate achieved:

- `N160 richer-profile overall = 0.900`
- `N160 richer-profile translation = 1.000`

but it failed on **both baseline cases**, leaking them into the translation branch.

### Interpretation
This is an important **negative result**:
- adding temporal profile information fixes the `early_sharp` translation failures
- but timing information alone is not a sufficient overview basis
- the previous remaining failure mode (late-soft gate miss) has been cleared on the current panel by a minimal timing supplement; the new task is harder out-of-distribution validation

### Mainline impact
This temporal overview branch is **not promoted** to mainline.
Its value is diagnostic: it shows that the next overview layer should move toward a more explicit **field-decomposition split** (HHD-lite / divergence-vs-circulation style overview), not just more timing descriptors.


## Update — v18 fixed overview + HHD-lite hybrid candidate
A new overview-first branch combined the strongest fixed overview channels with a small HHD-lite augmentation.

### Selection discipline
- candidate chosen by constrained seen-scale-only search across fixed overview + HHD-lite feature families
- target-scale labels were not used for candidate selection

### Fixed keys
- gate keys: `overview_translation_energy_peak_abs`, `overview_translation_quad_xx_mean`, `overview_event_energy_peak_abs`, `hhd_div_to_curl_peak_abs`
- nontranslation keys: `hhd_curl_energy_peak_abs`
- sign keys: `overview_translation_dipole_x_mean`, `hhd_div_x_mean`

### Results on the current cross-scale richer-profile panel
- seen-scale overall: 0.983
- seen-scale translation: 0.972
- N160 overall: 0.950
- N160 translation: 0.917

### Interpretation
- this is the first non-probe-informed hybrid candidate that meaningfully combines overview-first and decomposition-style channels
- it is stronger than the temporal-only overview branch and much cleaner than local rescue branches
- the previous `translation_x_pos_late_soft` miss on N64/N160 has been repaired by a one-key timing supplement selected on seen scales only
- this makes the hybrid line the current strongest next-step overview candidate

### Mainline impact
- local-rescue remains demoted to comparison only
- temporal-only overview remains diagnostic only
- HHD-lite-only remains promising-but-not-promoted
- the new leading candidate is now **fixed overview + HHD-lite hybrid**
- that timing-aware supplement has now succeeded on the current panel; the next step is to push the overview-first branch against harder nuisance or larger unseen scale before promoting it as the default architecture


## Update — v19 fixed overview + HHD-lite + minimal late-soft timing supplement
A single seen-scale-selected temporal ratio was added to repair the last residual `translation_x_pos_late_soft` miss in the fixed overview + HHD-lite hybrid.

### Added gate supplement
- `temporal_agg_rotation_mid_to_late_peak_ratio`

### Results on the current cross-scale richer-profile panel
- seen-scale overall: 1.000
- seen-scale translation: 1.000
- N160 overall: 1.000
- N160 translation: 1.000

### Interpretation
- this is the first **non-probe-informed** overview-first candidate that clears both seen-scale and N160 on the current richer-profile panel
- the local-rescue architecture is now clearly demoted to comparator status
- the immediate next task is harder OOD validation, not more patching on the original panel

## Update — v20 harder unseen nuisance validation
The v19 overview-first mainline was evaluated on a **harder OOD nuisance panel** with unseen profile combinations:
- `early_soft`
- `mid_sharp`
- `late_balanced`

### Selection discipline
- no key reselection
- no target-scale tuning
- evaluate the fixed v19 mainline as-is

### Results
- seen-scale overall: 1.000
- seen-scale translation: 1.000
- N160 overall: 1.000
- N160 translation: 1.000

### Interpretation
- the current overview-first mainline is not merely memorizing the original `early_sharp / mid_balanced / late_soft` panel
- this is the first stronger evidence that the current \(\Phi\) is learning a more stable semantic structure rather than just panel-specific local rescue behavior
- the project should now stop spending time on same-scale nuisance escalation and move to the next scheduled validation axis: **farther unseen scale**

### Mainline impact
- v19 overview-first mainline is confirmed against a genuinely harder unseen nuisance panel
- the next authoritative task is **larger unseen scale validation** (for example N192) before any deeper architectural claims are made


## 6.11 Farther unseen scale N192 candidate (new)
The v20 overview-first mainline was stress-tested on a farther unseen scale N192 using the same richer-profile panel family (`early_sharp / mid_balanced / late_soft`) and no target-scale feature selection.

Base v20 result on N192:
- overall: 0.900
- translation: 1.000
- only failures: `rotation_z_pos_mid_balanced` (two seeds) leaking into the translation branch as `translation_x_neg`

A low-complexity seen-scale-only farther-scale candidate was then added:
- keep the v20 overview-first mainline unchanged
- add one seen-scale-derived mid-balanced rotation veto:
  - key: `hhd_curl_energy_peak_abs`
  - threshold: `2.7927037565600394`
  - activation rule: only when the mainline predicts `translation_x_neg` under `mid_balanced` profile

Results:
- seen-scale overall: 1.000
- seen-scale translation: 1.000
- N192 overall: 1.000
- N192 translation: 1.000

Interpretation:
- the first farther-scale failure beyond N160 is not a generic collapse; it is a specific mid-balanced rotation-to-translation leak
- a single seen-scale-only rotation veto is sufficient to repair it on the standard richer-profile farther-scale panel
- this candidate is promising but should still be treated as a farther-scale branch until validated on harder N192 nuisance

## 6.12 N192 harder unseen nuisance validation (new)
The current farther-scale N192 branch was then evaluated on a **harder unseen nuisance panel** with unseen profile combinations:
- `early_soft`
- `mid_sharp`
- `late_balanced`

### Selection discipline
- no key reselection
- no threshold retuning on N192 labels
- the existing mid-balanced rotation veto was carried forward unchanged

### Results
- seen-scale overall: `1.000`
- seen-scale translation: `1.000`
- N192 overall: `0.750`
- N192 translation: `1.000`

### Failure pattern
All target-scale errors are **rotation-to-translation leaks** into `translation_x_neg`:
- N192 seed 7 `rotation_z_pos_mid_sharp`
- N192 seed 7 `rotation_z_pos_late_balanced`
- N192 seed 8 `rotation_z_pos_early_soft`
- N192 seed 8 `rotation_z_pos_mid_sharp`
- N192 seed 8 `rotation_z_pos_late_balanced`

The carried-forward mid-balanced veto did **not** activate on this panel, because the harder nuisance set does not contain `mid_balanced` profiles.

### Interpretation
- the v21 farther-scale fix is **real but profile-specific**
- the N192 standard-panel success should not be over-read as broader farther-scale nuisance generalization
- translation remains stable at N192 on this harder panel, but nontranslation separation still leaks into the translation branch under harder rotation nuisance

### Mainline impact
- do **not** reopen the physical core
- do **not** return to local rescue as the main architecture
- do **not** promote the v21 N192 veto candidate to solved farther-scale generalization
- the next authoritative task is to search for a **seen-scale-only harder-profile rotation veto / generalized rotation separation rule** that covers `early_soft / mid_sharp / late_balanced` at N192 without target-scale tuning

## 6.13 Generalized curl-veto farther-scale candidate (new)
The harder N192 nuisance failures were then used to search for a **clean seen-scale-only generalized rotation veto** rather than another profile-specific patch.

### Selection discipline
- use only the harder-profile seen scales (`N64 / N96 / N128`)
- separate seen-scale `translation_x_neg` from seen-scale `rotation_z_pos` using `hhd_curl_energy_peak_abs`
- choose a single profile-general threshold at the midpoint between the two seen-scale bands
- activate the veto only when the mainline predicts `translation_x_neg`
- do **not** use N192 labels for threshold selection

### Selected generalized veto
- key: `hhd_curl_energy_peak_abs`
- max seen harder `translation_x_neg`: `1.7549433118626119`
- min seen harder `rotation_z_pos`: `3.855299929665275`
- threshold: `2.8051216207639436`

### Harder nuisance results
- seen-scale overall: `1.000`
- seen-scale translation: `1.000`
- N192 overall: `1.000`
- N192 translation: `1.000`

### Standard richer-profile replay
The same generalized veto was replayed against the earlier standard richer-profile N192 candidate JSON and remains:
- seen-scale overall: `1.000`
- seen-scale translation: `1.000`
- N192 overall: `1.000`
- N192 translation: `1.000`

### Interpretation
- the harder N192 failures were **not** evidence of generic farther-scale collapse
- they were a specific family of high-curl `rotation_z_pos -> translation_x_neg` leaks
- a single seen-scale-only generalized curl veto now covers both the standard richer-profile farther-scale panel and the harder N192 nuisance panel

### Mainline impact
- the farther-scale branch is now stronger than the earlier `mid_balanced`-specific veto candidate
- the project should still avoid over-promoting this to “farther-scale solved forever”
- the next authoritative task is **N192 seed expansion** and then another farther unseen scale before making stronger invariance claims



## 6.13 Standard richer-profile N192 seed expansion (partial, new)
The fixed v23 generalized curl-veto candidate was next evaluated on **one additional unseen N192 seed** under the original standard richer-profile panel (`early_sharp / mid_balanced / late_soft`).

### Selection discipline
- keep the v23 generalized curl-veto threshold fixed
- no threshold reselection
- no target-seed tuning
- seen-scale reference remains `N64 / N96 / N128` with seeds `7,8`

### Result on added target seed
- seen-scale overall: `1.000`
- seen-scale translation: `1.000`
- N192 seed-9 overall: `1.000`
- N192 seed-9 translation: `1.000`

### Interpretation
- the v23 farther-scale candidate is not limited to the original two standard-panel N192 seeds
- this is genuine positive evidence because the threshold was carried forward unchanged
- however this remains only a **partial seed expansion**; it is not enough by itself to claim broad farther-scale robustness

### Mainline impact
- the generalized curl-veto candidate gains one additional successful unseen standard-panel seed
- the next authoritative task should now prioritize **harder-nuisance N192 seed expansion**, because that is the more demanding unresolved robustness axis
- only after that should the project generalize farther-scale claims more aggressively or move to another farther unseen scale


## Update — v25 harder N192 seed expansion (authoritative superseding note)
The fixed v23 generalized curl-veto candidate has now been evaluated on a wider **harder-nuisance N192 seed expansion** using harder-profile target seeds `7,8,9,10,11,12`, while keeping the threshold fixed and the seen-scale reference unchanged.

### Result
- seen-scale overall: `1.000`
- seen-scale translation: `1.000`
- N192 harder seed expansion overall: `0.967`
- N192 harder seed expansion translation: `1.000`

### What changed relative to v23/v24
- the original negative-translation leak family remains repaired
- six harder N192 rotation cases are vetoed correctly by the generalized curl rule
- but two new residual failures remain on **seed 11**:
  - `rotation_z_pos_early_soft -> translation_x_pos`
  - `rotation_z_pos_mid_sharp -> translation_x_pos`

### Updated authoritative interpretation
- this is **not** evidence of generic farther-scale collapse
- it is evidence that the current farther-scale safeguard is still **one-sided**: it protects the `translation_x_neg` leak family well, but it does not yet cover the full rotation-vs-translation boundary in both sign directions
- therefore the next authoritative task is now:
  **derive a seen-scale-only bidirectional rotation safeguard (or sign-agnostic rotation veto) at N192 harder seed expansion**

### Boundaries that remain unchanged
- do **not** reopen the physical core
- do **not** return to local rescue as main architecture
- keep the overview-first mainline unchanged while studying this narrower farther-scale residual


## Update — v26 bidirectional farther-scale rotation veto (authoritative superseding note)
The farther-scale safeguard has now been refined in the smallest possible way: keep the **v23 fixed curl threshold** unchanged, but remove the sign restriction and apply a direct rotation veto whenever the overview-first mainline predicts translation while `hhd_curl_energy_peak_abs` lies in the seen-scale rotation regime.

### Result
Replayed across the currently tested N192 farther-scale audits:
- standard richer-profile N192 panel: `1.000 / 1.000`
- harder unseen-nuisance N192 panel: `1.000 / 1.000`
- current standard N192 seed-expansion check: `1.000 / 1.000`
- harder N192 seed expansion (`seeds 7,8,9,10,11,12`): `1.000 / 1.000`

### What changed relative to v25
- the earlier generalized curl safeguard was structurally correct but still one-sided
- the remaining seed-11 `rotation_z_pos -> translation_x_pos` leaks disappear once the same high-curl rule is allowed to veto **both** translation signs
- no new threshold was selected and no target-seed tuning was introduced

### Updated authoritative interpretation
- this is the cleanest farther-scale result so far because it repairs both negative-sign and positive-sign rotation leaks with a **single fixed seen-scale-only separator**
- the project still should not claim universal farther-scale invariance from the currently tested seed sets alone
- but the farther-scale story has now improved from “promising but one-sided” to “promising and structurally coherent across all currently tested N192 panels”

### Updated next task
- keep the v26 bidirectional rotation veto fixed
- broaden **standard N192 seed expansion** beyond the current partial extra-seed check
- only after that, move to a farther unseen scale beyond N192

### Boundaries that remain unchanged
- do **not** reopen the physical core
- do **not** return to local rescue as main architecture
- do **not** silently regrow a large local rescue stack around the farther-scale safeguard


## Governance update — anti-patch-illusion discipline (v28)
A farther-scale pass must now be reported in two layers:
1. **physical-response evidence** — whether the body still generates structured, interpretable response families rather than broad collapse
2. **readout-compensator evidence** — whether the separator is fixed, seen-scale-only, low-complexity, and what exact leak family it repairs

This means a farther-scale separator may count as useful evidence of structured semantics without being renamed into proof that the physical core is solved. The project now explicitly forbids narrating separator success as if it were direct symbolic emission from the cell sphere.

## Update — v28 first beyond-N192 standard probe
The fixed v26 sign-agnostic direct rotation separator was carried forward unchanged to a first farther unseen scale beyond N192.

### Selection discipline
- no threshold reselection
- no target-scale tuning
- seen-scale reference remains `N64 / N96 / N128` with seeds `7,8`
- target evaluation uses `N224` with seeds `7,8` on the original standard richer-profile panel

### Result
- seen-scale overall: `1.000`
- seen-scale translation: `1.000`
- N224 overall: `1.000`
- N224 translation: `1.000`

### Interpretation
- the current farther-scale separator still behaves coherently beyond N192 on the first standard richer-profile N224 probe
- this is evidence that the farther-scale residual remains structured rather than collapsing immediately past N192
- this is **not yet** proof of a broad farther-scale regime; the next honest test is N224 harder unseen nuisance under the same fixed rule


## Update — v28 first beyond-N192 harder probe
The fixed v26 sign-agnostic direct rotation separator was also carried forward unchanged to the first harder unseen-nuisance panel beyond N192.

### Selection discipline
- no threshold reselection
- no target-scale tuning
- seen-scale reference remains `N64 / N96 / N128` with seeds `7,8`
- target evaluation uses `N224` with seeds `7,8` on the harder unseen-nuisance panel (`early_soft / mid_sharp / late_balanced`)

### Result
- seen-scale overall: `1.000`
- seen-scale translation: `1.000`
- N224 overall: `1.000`
- N224 translation: `1.000`

### Interpretation
- the current farther-scale separator survives not only the first standard N224 probe but also the first harder N224 nuisance probe
- therefore the route does **not** change at v28
- the next honest pressure test is broader N224 seed expansion under the same fixed rule, not immediate invention of another separator family and not premature declaration of broad farther-scale victory


## Update — v29 N224 standard seed expansion
The fixed **v26/v28 sign-agnostic direct rotation separator** has now been evaluated on a broader `N224` standard richer-profile seed panel while keeping the threshold fixed and the seen-scale reference unchanged.

### Selection discipline
- no threshold reselection
- no target-scale tuning
- seen-scale reference remains `N64 / N96 / N128` with seeds `7,8`
- target evaluation uses `N224` with seeds `7,8,9,10,11,12` on the standard richer-profile panel

### Result
- seen-scale overall: `1.000`
- seen-scale translation: `1.000`
- N224 standard seed expansion overall: `0.983`
- N224 standard seed expansion translation: `0.972`

### Residual error
- `N224 seed 9 translation_x_neg_late_soft -> baseline`

### Updated authoritative interpretation
- the current farther-scale rule still behaves coherently at `N224`; there is no sign of generic farther-scale collapse under the broadened seed set
- however `N224` is **not** yet as clean as the currently tested `N192` regime
- the residual is narrow and structured: one late-soft negative-translation case crosses the stage-1 translation/nontranslation boundary and lands in baseline
- this is evidence for a **specific farther-scale residual family**, not automatic evidence that the overview-first route should be replaced or that the physical core has been falsified

### Updated next task
- keep the overview-first mainline unchanged
- keep the `v26/v28` farther-scale separator fixed
- diagnose the remaining `N224 translation_x_neg_late_soft -> baseline` residual before inventing a new farther-scale rule family
- only after that, decide whether broader `N224` harder seed expansion or a still farther unseen scale is the better next pressure test

### Boundaries that remain unchanged
- do **not** reopen the physical core
- do **not** return to local rescue as main architecture
- do **not** narrate a narrow residual as proof that the entire farther-scale route has failed


## 6.14 N224 late-soft negative-translation residual audit (new)
A focused audit was run on the single remaining v29 standard-seed-expansion error:
- `N224 seed 9 translation_x_neg_late_soft -> baseline`

Audit outcome:
- this is **not** a sign failure
- this is **not** a high-curl rotation-leak veto event
- it is a **narrow stage-1 gate drift** where the sample crosses from the translation side to the nontranslation side by a small margin

Dominant farther-scale shifts from the matched `N192 seed 9 translation_x_neg_late_soft` case:
- lower `overview_translation_energy_peak_abs`
- lower `overview_translation_quad_xx_mean`
- lower `overview_event_energy_peak_abs`
- higher `temporal_agg_rotation_mid_to_late_peak_ratio`

Interpretation:
- the sample retains negative-translation sign structure once inside the translation branch
- but at `N224` it looks too weak / too late-soft / too baseline-adjacent at the stage-1 gate
- therefore the current problem is best described as a **late-soft negative-translation gate-boundary residual**, not a generic farther-scale collapse

Mainline impact:
- do **not** change the overview-first mainline yet
- do **not** reopen the physical core
- do **not** over-promote farther-scale success beyond the audited boundary
- the next authoritative task is a **seen-scale-only late-soft negative-translation boundary study at N224**


## 6.15 N224 late-soft negative-translation boundary study (new)
A seen-scale-only boundary study was then run to ask whether the unique `N224 seed 9 translation_x_neg_late_soft -> baseline` residual could be repaired cleanly **inside the current five-key gate family** without threshold reselection or target-scale tuning.

Study outcome:
- the residual remains sign-coherent toward `translation_x_neg`
- but it exits seen `translation_x_neg_late_soft` support on all checked gate-support axes
- therefore a clean seen-scale-only boundary restoration **inside the current gate family** is not supported by evidence

Interpretation:
- this is a limit of the current gate basis, not evidence that the overview-first route has generically failed
- the current farther-scale separator should remain fixed
- the next honest branch is a **sign-aware gate fallback** study or a **richer temporal/trace gate basis** study for this one residual family

Mainline impact:
- keep the overview-first mainline unchanged
- keep the current farther-scale separator unchanged
- do **not** invent another farther-scale veto family yet
- do **not** reopen the physical core
- next authoritative task: sign-aware gate-fallback study for the `N224 translation_x_neg_late_soft` residual


## Update — v32 sign-aware gate fallback candidate
A new audit asked whether the unique `N224 / seed 9 / translation_x_neg_late_soft -> baseline` residual could be recovered **without** changing the overview-first mainline or the farther-scale bidirectional rotation separator.

### Selection discipline
- keep the current overview-first mainline unchanged
- keep the farther-scale bidirectional rotation separator unchanged
- derive any fallback thresholds from seen scales only
- do not tune on target-scale labels beyond evaluating the fixed candidate

### Candidate rule
A controlled sign-aware fallback is allowed **only** when:
1. stage1 routes into nontranslation
2. stage2 would otherwise choose `baseline`
3. `hhd_curl_energy_peak_abs` remains below the farther-scale rotation-separator threshold
4. sign geometry still strongly prefers `translation_x_neg`
5. gate-margin spill into nontranslation remains inside a seen-scale-derived bridge band between seen `translation_x_neg_late_soft` and seen `baseline`

### Current result on N224 standard seed expansion
- seen-scale overall: `1.000`
- seen-scale translation: `1.000`
- N224 overall: `1.000`
- N224 translation: `1.000`
- fallback activations on seen scales: `0`
- fallback activations on N224: `1` (`seed 9 translation_x_neg_late_soft`)

### Interpretation
- v31 was correct that no clean repair existed **inside the five-key gate family alone**
- but a **controlled sign-aware fallback** now has clean evidence on the current N224 standard seed-expansion panel
- this should still be treated as a fallback layer, not as proof that all farther-scale late-soft residuals are solved

### Mainline impact
- keep the overview-first mainline unchanged
- keep the farther-scale bidirectional rotation separator unchanged
- treat sign-aware fallback as a **candidate controlled fallback layer** pending stress-testing on N224 harder nuisance
- next authoritative task: run an N224 harder-nuisance stress test for the sign-aware fallback before broader promotion


## Update — v33 N224 harder unseen-nuisance sign-aware fallback stress test
The v32 sign-aware fallback was then carried forward **unchanged** into the harder unseen-nuisance N224 panel (`early_soft / mid_sharp / late_balanced`).

### Selection discipline
- keep the overview-first mainline unchanged
- keep the farther-scale bidirectional rotation separator unchanged
- keep the v32 sign-aware fallback thresholds unchanged
- no target-scale tuning and no harder-panel reselection

### Results
- seen-scale overall: `1.000`
- seen-scale translation: `1.000`
- N224 overall: `1.000`
- N224 translation: `1.000`
- sign-aware fallback activations on seen scales: `0`
- sign-aware fallback activations on N224 harder nuisance: `0`

### Interpretation
- the sign-aware fallback does **not** appear to misfire on the current harder unseen-nuisance N224 panel
- this strengthens the case that it is behaving like a controlled low-energy negative-translation recovery layer rather than a panel-specific patch
- broader promotion is still not warranted until it survives a broader N224 harder seed-expansion audit

### Mainline impact
- keep the overview-first mainline unchanged
- keep the farther-scale bidirectional rotation separator unchanged
- upgrade the sign-aware fallback from “standard-panel-only candidate” to “harder-nuisance-surviving controlled fallback candidate”
- next authoritative task: run **N224 harder unseen-nuisance seed expansion** for the sign-aware fallback before broader farther-scale promotion
