# CASS v1-Alpha Release Bundle

**Author:** Jake Riley (unless otherwise noted in the source)\
**Edition:** Completed Edition v1.0 --- 29 December 2026\
**Document Type:** Alpha technical specification & release bundle\
**Copyright:** © 2026 Jake Riley. All rights reserved.

## Contents

1.  Complete Source Text (UK English copyedited; strict status discipline applied)

2.  Editor's Notes & Strict Status Summary

3.  Completion Record

CASS v1-alpha Release Bundle Prepared from the canonical CASS v0.1 master record Includes flagship paper, technical appendix, README, repository structure, system maps, release notes, and outreach text. Contents I. Flagship paper II. Technical appendix III. GitHub README IV. Repository structure V. System map and release materials I. Flagship paper CASS v1-alpha: A Constraint-Based Framework for Detecting Nonlinear Regime Structure in Consciousness-Adjacent Systems A falsification-first program for irreversibility, hysteresis, curvature spikes, and intervention sensitivity Abstract Current discussions of consciousness, metacognition, and agency often fail at the boundary between rich theory and measurable structure. Either the theory is too vague to test, or the measurements are too narrow to capture the organisation being claimed. CASS addresses this problem by proposing a constraint-based framework for detecting nonlinear regime structure in systems that may exhibit consciousness-adjacent dynamics. Rather than attempting to infer subjective experience directly, CASS asks whether a system shows a distinctive family of measurable signatures that are difficult to explain by smooth, memoryless, or linearly decomposable response models. The framework is organised around several protocol families. These include attentional nonlinearity under blink-like conditions, metacognitive hysteresis under evidence ramps, and intervention-sensitive distribution shifts under causal perturbation. Across these families, CASS tests for convergent signatures such as curvature spikes, concentration of nonlinear change near transition points, forbidden partiality in intermediate confidence bands, hysteresis loop width, seed-stable regime clustering, and failure-resistant transition structure. Each protocol is paired with explicit acceptance gates, negative controls, and failure codes. CASS is not a theory of consciousness in the strong metaphysical sense. It is a measurement program designed to detect whether a system exhibits structured nonlinear organisation that is more consistent with regime transitions, historical dependence, and control-sensitive internal reorganization than with simple thresholding or smooth response variation. The framework is intentionally conservative. If the required signatures do not appear, CASS does not infer hidden consciousness. It deflates. This paper presents the core logic of the framework, its main protocol families, its acceptance philosophy, and its falsification structure. A companion technical appendix provides the formal metrics, thresholds, aggregation logic, and implementation details.

1.  Introduction Many scientific failures are not failures of contact with reality, but failures of representation. A phenomenon can be real, physical, and causally efficacious while still being poorly captured if the available measurements track the wrong scale, wrong decomposition, wrong temporal frame, or wrong proxy. Consciousness, metacognition, and agency-like organisation are prime examples of this problem. Existing approaches often focus on static correlates, local proxies, or outcome-level summaries that may miss transition structure, path dependence, and nonlinear reconfiguration. CASS begins from a narrower and more defensible question. Instead of asking whether a system is conscious in the full philosophical sense, it asks whether the system displays a coherent pattern of measurable nonlinearities that suggest regime structure rather than smooth continuous response. The aim is not to mystify. The aim is to replace vague appeals to complexity or emergence with explicit signatures that can fail. The framework is built around one principle: strong claims require structured, cross-protocol evidence. No single metric is treated as decisive. A candidate signal must survive adverse controls, baseline calibration, and conservative aggregation. If the signatures collapse under these conditions, the framework does not rescue them. It rejects them.

2.  Core thesis The core thesis of CASS is that if a system exhibits consciousness-adjacent regime structure, then under suitable task conditions it should show one or more of the following measurable properties: Localized nonlinear transitions, rather than only smooth graded change. Historical dependence, such that state trajectories differ under upward and downward sweeps. Concentrated curvature, where transition energy is not spread diffusely across the range. Forbidden partiality, where the system does not stably dwell in broad indecisive intermediate regions when a genuine transition is occurring. Intervention-sensitive redistribution, where targeted causal perturbation shifts internal or output distributions in a way that exceeds sham baselines and preserves timing specificity. Stable regime geometry, such that clustering and adjacency structure are reproducible across seeds, runs, or subjects. CASS does not claim that these properties are sufficient for consciousness in a metaphysical sense. It claims something narrower and stronger: if such properties are absent even under protocols designed to reveal them, then a large class of regime-like interpretations should be weakened or abandoned.

3.  Framework overview CASS is structured as a family of protocol spines rather than a single test. The main spines are: RI-AB-NL: attentional blink nonlinearity lower bound MC-1-NL: metacognitive nonlinearity under evidence ramps A\^c metrics and A\^c-NL: intervention-sensitive causal redistribution A\^c-CS: causal scrubbing with matched-distribution shams Cluster Stability Criteria: regime reproducibility checks Regime Adjacency Graph: transition topology and forbidden jumps Catastrophe Surface Fitting: model comparison for hysteretic edges SF-ACC: acceptance and aggregation framework Each spine has two jobs. First, it detects a specific nonlinear signature. Second, it constrains interpretation by requiring the signal to survive controls, baselines, and aggregation rules.

4.  Protocol family A: attentional nonlinearity The RI-AB-NL protocol is designed as a lower-bound test for nonlinear attentional reconfiguration. The motivating idea is simple. If attentional selection in blink-like conditions contains a genuine nonlinear hinge rather than only smooth suppression, then the response curve should show a concentrated second-derivative event in the critical temporal window. The protocol focuses on three main quantities: a curvature spike in the relevant lag window, a curvature concentration index, and forbidden partiality in intermediate response regions. The framework is conservative. It does not accept a broad or noisy dip as evidence of nonlinear reconfiguration. It requires concentrated structure. If the curve is smooth, diffuse, or compatible with sham behaviour, the protocol fails.

5.  Protocol family B: metacognitive hysteresis MC-1-NL tests whether confidence or decision-linked metacognitive signals display hysteresis under symmetric evidence ramps. The key question is whether confidence tracks evidence in a path-dependent way, with distinct upward and downward transition thresholds. The protocol uses log-likelihood ratio evidence ramps and evaluates whether down-sweep and up-sweep thresholds separate, the width of the hysteresis loop, the snap point of the down-sweep, a curvature spike around that transition, concentration of curvature near the snap region, and forbidden partiality in the intermediate confidence band. This matters because a memoryless or merely noisy threshold process may fluctuate, but it does not naturally produce a stable and structured hysteresis signature. If the loop disappears under scrutiny, the interpretation should collapse with it.

6.  Protocol family C: causal intervention and redistribution The A\^c family shifts focus from passive observation to targeted perturbation. Here the question is whether intervention changes output or internal-state distributions in a way that is both stronger than matched shams and specific to the targeted mechanism or time window. The framework uses quantities such as Jensen-Shannon divergence, trajectory-level shifts, timing gates, specificity tests, and sham baselines. The aim is not merely to detect that something changed. Any crude intervention can produce change. The aim is to detect whether the change is structured, mechanism-sensitive, and inconsistent with generic disruption. A related protocol, A\^c-CS, uses causal scrubbing with matched-distribution controls. This prevents trivial artifacts from being mistaken for meaningful nonlinear reorganization.

7.  Stability, topology, and transition structure Single-run effects are weak evidence. CASS therefore requires regime-level stability checks. These include clustering diagnostics, seed robustness, boundary detectability, and transition topology. The regime adjacency graph formalizes which transitions are witnessed, which are forbidden, and whether edges carry beta-like, alpha-like, or mixed structure. Hysteretic edges require explicit support, including gap conditions that exceed noise baselines. This keeps the framework from drifting into post hoc storytelling. Catastrophe surface fitting is used selectively as a model-comparison layer for suspected hysteretic edges. It is not a decorative flourish. It exists to test whether a cusp-like or alternative bifurcation structure genuinely improves out-of-sample fit without violating no-bridge or continuity constraints.

8.  Acceptance philosophy CASS is built around disciplined refusal. The framework does not award success for suggestive aesthetics or isolated anomalies. It uses explicit gates, negative controls, and aggregation rules. Acceptance is therefore tiered and conservative: a signal must first pass within-protocol criteria, then survive control and sham comparisons, then remain stable under aggregation, and finally fit coherently within cross-protocol structure. This philosophy is deliberate. The field is full of soft interpretations and underconstrained excitement. CASS would rather miss a weak real signal than inflate a weak artifact into a grand claim.

9.  What CASS does and does not claim CASS does not claim to solve consciousness. It does not claim that nonlinear regime structure is identical to subjective experience. It does not treat one successful protocol as decisive proof of agency or sentience. What it does claim is narrower: regime-like organisation can be operationalized, nonlinear signatures can be measured, several proposed signatures can be made falsifiable, and failure should genuinely count against the framework. This makes CASS a scientific program rather than a mood.

10. Falsification conditions The framework should be revised or deflated if the following occur repeatedly: curvature spikes fail to exceed preregistered baselines, concentration thresholds are not met, forbidden partiality is violated in a stable way, hysteresis collapses under symmetric ramp testing, intervention effects fail sham comparison, clustering is unstable across seeds or resamples, adjacency structure is not reproducible, or cross-protocol convergence fails. These are not inconveniences. They are the point.

11. Why this matters The main scientific value of CASS is not that it offers a final ontology. It is that it enforces structural honesty in a domain where strong intuitions regularly outrun strong measurements. By focusing on transition structure, concentration, hysteresis, and intervention sensitivity, it offers a middle path between vague theory and impoverished proxy hunting. Even a negative result is useful. If the required signatures do not appear, then certain classes of interpretation should lose credibility. If they do appear, then the burden shifts towards deeper mechanistic and comparative work.

12. Conclusion CASS is a falsification-first framework for detecting consciousness-adjacent nonlinear regime structure. It is intentionally strict, protocol-based, and aggregation-aware. Its contribution is not a declaration of solved consciousness but a disciplined measurement program with explicit failure modes. That is exactly what this area needs more of and what it usually gets less of. Suggested endnote Companion materials: A technical appendix, code repository, preregistration schema, and reporting tools accompany this release.

II\. Technical appendix CASS v1-alpha Technical Appendix: Metrics, Gates, Aggregation Rules, and Protocol Definitions

1.  Scope This appendix defines the formal metrics, thresholds, protocol rules, aggregation logic, and acceptance conditions used in CASS v1-alpha. It is a companion to the main paper and should be treated as the implementation-facing reference.

2.  Global philosophy CASS uses conservative thresholds, explicit controls, and predefined failure codes. Its purpose is not to maximize detections but to reduce interpretive leakage. Core principles: preregister where possible, use matched shams, prefer conservative aggregation, separate exploratory and confirmatory modes, and record failures as first-class outcomes.

3.  RI-AB-NL v1-alpha Purpose Detect a lower-bound signature of nonlinear attentional reconfiguration in blink-like paradigms. Core quantities Second derivative of the response curve across lag or temporal position Curvature spike magnitude relative to baseline noise Curvature Concentration Index (CCI) Forbidden Partiality dwell in intermediate response band Canonical acceptance logic Curvature spike must exceed baseline by preregistered threshold, canonically 5 sigma Spike must occur in the target temporal window, canonically 200-500 ms CCI in target window must exceed canonical concentration threshold, canonically 0.70 Intermediate-band dwell must not exceed canonical upper bound, canonically 0.20 Failure conditions diffuse curvature rather than localized event, incorrect timing, sham-equivalent spike magnitude, excessive dwell in intermediate region, unstable result across resamples or subjects.

4.  MC-1-NL v1-alpha Purpose Measure metacognitive hysteresis and nonlinear snap behaviour under evidence ramps. Evidence axis Use a preregistered evidence variable, canonically log-likelihood ratio (LLR). Core quantities Up-sweep threshold, theta_up Down-sweep threshold, theta_down Loop width, w = theta_up - theta_down Snap point, tau Down-sweep curvature spike CCI around tau Forbidden Partiality dwell in confidence band B = \[0.3, 0.7\] Canonical conditions Hysteresis requires theta_down \< theta_up Curvature spike around tau must exceed canonical threshold, 5 sigma over baseline curvature noise CCI within local window must exceed canonical threshold, 0.70 Dwell fraction in B must be \<= 0.20 Stakes manipulation should widen loop and or sharpen concentration where relevant Baseline rule Curvature baseline is estimated from outer evidence-range bands, non-overlapping and sufficiently distant from tau. Failure conditions no stable hysteresis gap, diffuse or absent snap, curvature spike not above baseline, excessive intermediate dwell, unstable result under repetition.

5.  A\^c Intervention Metrics v1-alpha Purpose Detect intervention-sensitive redistribution rather than generic disruption. Core quantities Jensen-Shannon divergence between target and baseline distributions Timing specificity Mechanistic specificity Trajectory-level shift magnitude Seed stability CCI-like concentration measures for redistribution where appropriate Canonical conditions Intervention effect must exceed sham baseline by preregistered threshold, canonically 5 sigma Timing must match target window or mechanism-sensitive expectation Semantic or structural shams must fail where real intervention succeeds Seed stability must remain above preregistered floor Failure conditions sham-equivalent change, broad nonspecific disturbance, timing mismatch, poor seed stability, high variability with no coherent regime effect.

6.  A\^c-CS causal scrubbing Purpose Use matched-distribution scrubbing and frozen-probe logic to prevent false positives from generic corruption. Core elements frozen probes, stratified matched-distribution scrubbing, sham A semantic null, sham B location null, probe AUC support where relevant. Canonical support signal Probe AUC should exceed preregistered floor, canonically 0.75 in setups that require discriminability.

7.  Cluster Stability Criteria Purpose Determine whether proposed regimes are reproducible rather than clustering artifacts. Core quantities robust feature scaling, GMM plus BIC comparison, silhouette or comparable separation score, cluster mass constraints, bootstrap and seed stability via ARI, boundary detectability AUC. Canonical conditions Bootstrap and seed ARI \>= 0.70 Boundary detectability AUC \>= 0.75 no severe cluster collapse under perturbation.

8.  Regime Adjacency Graph Purpose Formalize permitted, witnessed, and forbidden transitions between regimes. Edge requirements witnessed transitions, edge labeling as beta, alpha, or mixed where applicable, hysteresis support via gap over baseline, forbidden jump tracking, confidence scoring. Canonical hysteresis support Gap between directional transitions should exceed canonical confidence separation, often operationalized as 3 sigma above baseline uncertainty.

9.  Catastrophe Surface Fitting Purpose Use hierarchical model comparison to test whether candidate hysteretic structure is better explained by catastrophe-like geometry than by simpler alternatives. Model family M0 null smooth model M1 simple threshold or monotone alternative M2 catastrophe-like or cusp-capable model Acceptance conditions improved out-of-sample performance, no violation of no-bridge constraints, interpretable parameter bounds, stable transition-specific loss.

10. SF-ACC aggregation Purpose Aggregate within and across subjects, runs, or entities while preserving conservative interpretation. Supported policies worst: any FAIL yields aggregate FAIL. This is the default conservative policy. mean: representative object formed from majority or mean-support logic best: debugging only, not for confirmatory claims Reporting rule SF-ACC should report both: representative aggregate verdict full per-entity verdict table

11. Failure codes A release version should enumerate protocol-specific failure codes, but at minimum they should include: threshold miss timing miss sham failure concentration miss forbidden partiality violation hysteresis collapse instability across seeds aggregation failure

12. Minimal implementation note The current master record already includes runnable package structure with utilities, metrics, estimators, protocol modules, clustering, acceptance logic, examples, CLI entrypoints, and reporting components. Public release should preserve this modular separation.

III\. GitHub README CASS v1-alpha Constraint-based analysis of nonlinear regime structure in consciousness-adjacent systems Tagline A falsification-first framework for measuring curvature spikes, hysteresis, concentration, intervention sensitivity, and regime stability. Overview CASS is a research framework for testing whether a system exhibits structured nonlinear regime behaviour under attention, metacognition, and intervention protocols. It does not attempt to prove consciousness directly. Instead, it measures whether a system shows a convergent family of signatures that are difficult to explain by smooth, memoryless, or sham-equivalent processes. The framework emphasizes localized nonlinear transitions, path dependence and hysteresis, concentrated curvature near transition points, forbidden partiality in intermediate bands, intervention-sensitive redistribution, reproducible regime clustering, and conservative aggregation across runs or subjects. CASS is designed to fail cleanly. Negative results matter. What is in this release This release includes the main CASS paper, a technical appendix, a modular Python implementation, synthetic example scaffolds, aggregation and reporting tools, and a baseline preregistration-compatible workflow. Core protocol families RI-AB-NL: Lower-bound test for nonlinear attentional reconfiguration in blink-like paradigms. MC-1-NL: Metacognitive hysteresis under evidence ramps using path-dependent transition structure. A\^c / A\^c-NL: Intervention-sensitive redistribution tests using divergence, timing, sham comparison, and trajectory shifts. A\^c-CS: Causal scrubbing with matched-distribution controls. Cluster Stability and Regime Graph: Seed-stable regime detection and transition topology. SF-ACC: Conservative acceptance and aggregation logic. Installation pip install -e . Run cass-run \--prereg_json prereg.json \--ramp_csv ramp.csv \--ab_csv ab.csv \--interventions_jsonl interventions.jsonl \--effect_window 15:30 \--probe_auc 0.82 \--ab_policy worst \--ac_policy worst Output The framework produces JSON summaries, Markdown reports, and PDF reports. Scientific stance CASS is not a claim that consciousness has been solved. It is a structured measurement program for detecting nonlinear regime signatures under explicit falsification pressure. If those signatures are absent, CASS does not infer hidden structure by wishful thinking. Status This is an alpha public release based on the canonical CASS v0.1 master record. Citation Riley, J. CASS v1-alpha: A Constraint-Based Framework for Detecting Nonlinear Regime Structure in Consciousness-Adjacent Systems. License Recommended split: Code under MIT License. Documentation and research text under CC BY-NC 4.0.

IV\. Repository structure Recommended skeleton cass-v1-alpha/ ├── LICENSE-CODE ├── LICENSE-DOCS ├── README.md ├── pyproject.toml ├── prereg/ │ ├── prereg_template.json │ └── example_preregistration.md ├── data/ │ ├── example_ramp.csv │ ├── example_ab.csv │ └── example_interventions.jsonl ├── docs/ │ ├── CASS_v1_alpha_paper.md │ ├── CASS_v1_alpha_technical_appendix.md │ ├── system_map.md │ ├── glossary.md │ └── release_notes.md ├── figures/ │ ├── cass_system_map.png │ ├── mc1_hysteresis_example.png │ ├── ri_ab_curvature_example.png │ └── ac_intervention_example.png ├── cass/ │ ├── **init**.py │ └── src/ │ ├── **init**.py │ ├── utils/ │ │ ├── **init**.py │ │ ├── math_utils.py │ │ └── stats_utils.py │ ├── metrics/ │ │ ├── **init**.py │ │ ├── cci.py │ │ ├── curvature.py │ │ ├── dwell.py │ │ └── jsd.py │ ├── estimators/ │ │ ├── **init**.py │ │ └── monotone.py │ ├── protocols/ │ │ ├── **init**.py │ │ ├── ri_ab_nl.py │ │ ├── mc1_nl.py │ │ ├── ac_nl.py │ │ └── ac_cs.py │ ├── clustering/ │ │ ├── **init**.py │ │ └── regime_stability.py │ ├── graph/ │ │ ├── **init**.py │ │ └── regime_adjacency.py │ ├── models/ │ │ ├── **init**.py │ │ └── catastrophe_surface.py │ ├── acc/ │ │ ├── **init**.py │ │ ├── aggregate.py │ │ └── sf_acc.py │ ├── examples/ │ │ ├── **init**.py │ │ └── synth.py │ ├── reporting/ │ │ ├── **init**.py │ │ ├── markdown_report.py │ │ └── pdf_report.py │ ├── io/ │ │ ├── **init**.py │ │ └── loaders.py │ └── cli/ │ ├── **init**.py │ └── run.py └── tests/ ├── test_metrics.py ├── test_protocols.py ├── test_aggregation.py └── test_examples.py

V. System map and release materials System map in Mermaid flowchart TD A\[CASS v1-alpha\] \--\> B\[RI-AB-NL\] A \--\> C\[MC-1-NL\] A \--\> D\[A\^c / A\^c-NL\] A \--\> E\[A\^c-CS\] A \--\> F\[Cluster Stability\] A \--\> G\[Regime Adjacency Graph\] A \--\> H\[Catastrophe Surface Fitting\] A \--\> I\[SF-ACC Aggregation\]

B \--\> B1\[Curvature spike\]

B \--\> B2\[CCI\]

B \--\> B3\[Forbidden partiality\]

B \--\> B4\[Timing window\]

C \--\> C1\[Theta up / theta down\]

C \--\> C2\[Loop width\]

C \--\> C3\[Snap point tau\]

C \--\> C4\[Curvature spike\]

C \--\> C5\[CCI\]

C \--\> C6\[Dwell in B = 0.3 to 0.7\]

D \--\> D1\[JSD\]

D \--\> D2\[Timing specificity\]

D \--\> D3\[Mechanistic specificity\]

D \--\> D4\[Trajectory shift\]

D \--\> D5\[Sham comparison\]

E \--\> E1\[Frozen probes\]

E \--\> E2\[Matched-distribution scrubbing\]

E \--\> E3\[Semantic null\]

E \--\> E4\[Location null\]

F \--\> F1\[GMM plus BIC\]

F \--\> F2\[Silhouette or separation\]

F \--\> F3\[ARI stability\]

F \--\> F4\[Boundary AUC\]

G \--\> G1\[Witnessed edges\]

G \--\> G2\[Hysteretic edges\]

G \--\> G3\[Forbidden jumps\]

G \--\> G4\[Confidence scoring\]

H \--\> H1\[M0 null\]

H \--\> H2\[M1 threshold\]

H \--\> H3\[M2 catastrophe-like\]

H \--\> H4\[Out-of-sample comparison\]

I \--\> I1\[Worst policy\]

I \--\> I2\[Mean policy\]

I \--\> I3\[Best policy debug only\]

I \--\> I4\[Per-entity verdicts\]



Plain-text system map CASS v1-alpha \| \|\-- RI-AB-NL \| \|\-- curvature spike \| \|\-- curvature concentration index \| \|\-- forbidden partiality \| \-- timing window gate \| \|\-- MC-1-NL \| \|\-- theta_up / theta_down \| \|\-- loop width \| \|\-- snap point tau \| \|\-- curvature spike \| \|\-- CCI \| \-- dwell constraint in confidence band \| \|\-- A\^c / A\^c-NL \| \|\-- JSD \| \|\-- timing specificity \| \|\-- mechanistic specificity \| \|\-- trajectory shift \| \-- sham-baseline comparison \| \|\-- A\^c-CS \| \|\-- frozen probes \| \|\-- matched-distribution scrubbing \| \|\-- semantic null \| \-- location null \| \|\-- Cluster Stability \| \|\-- GMM/BIC \| \|\-- separation metrics \| \|\-- ARI stability \| \-- boundary detectability \| \|\-- Regime Adjacency Graph \| \|\-- witnessed edges \| \|\-- hysteretic edges \| \|\-- forbidden jumps \| \-- confidence scoring \| \|\-- Catastrophe Surface Fitting \| \|\-- M0 null \| \|\-- M1 threshold \| \-- M2 catastrophe-like \| \-- SF-ACC \|\-- worst aggregation \|\-- mean aggregation \|\-- debug best aggregation \`\-- representative + per-entity outputs

Release notes CASS v1-alpha is the first public-facing release derived from the canonical CASS v0.1 master record. This release reframes the project from internal archive form into an inspectable research package. Highlights: public paper introducing the framework, technical appendix with formal metrics and gates, modular implementation structure, conservative acceptance and aggregation rules, support for attentional, metacognitive, and intervention-based protocol families, and reporting outputs in JSON, Markdown, and PDF. This release is intentionally conservative and falsification-first. It is designed to be challenged. Short outreach blurb Here is a short description of a framework I have been developing called CASS. It is a constraint-based measurement program aimed at detecting nonlinear regime structure in consciousness-adjacent systems. Rather than trying to infer consciousness directly, it tests for convergent signatures such as hysteresis, concentrated curvature, intervention-sensitive redistribution, and reproducible regime transitions under conservative acceptance rules. I have just prepared the first public-facing alpha package and I am looking for technically serious critique, especially on the falsification structure, aggregation logic, and protocol design. CASS v1-alpha: A Constraint-Based Framework for Detecting Nonlinear Regime Structure in Consciousness-Adjacent Systems A falsification-first program for irreversibility, hysteresis, curvature spikes, and intervention sensitivity Prepared for download Contents: flagship paper, technical appendix, README, repository structure, system map, release notes, and outreach blurb. Paper \| Appendix \| Repo package Public-facing thesis and scope \| Metrics, gates, and failure logic \| README, structure, diagrams, release text

## Editor's Notes & Strict Status Summary

1.  **Metric Definitions --- OPEN**: The named metrics --- CCI, curvature spike, and dwell --- are discussed conceptually in the source bundle but are not yet defined by explicit mathematical formulas. No formulas have been invented here.

2.  **Code & Repository Status --- UNVERIFIED / OPEN**: The repository layout in the bundle is a recommended skeleton with no runnable source code supplied. Any statement in the source text claiming that the master record "already includes runnable package structure" carries status **UNVERIFIED** until the code package is located or written.

3.  **Author Attribution**: Listed as J. Riley (per the bundle README citation).

## Completion Record

-   **Edition:** CASS v1-Alpha Release Bundle --- Completed Edition v1.0 (29 Dec 2026)

-   **Completion Date:** 29 December 2026

-   **Source File Used (original left untouched):** CASS_v1_alpha_release_bundle_fixed.docx (Drive ID: 1kVatWgqoJHYp3Wl7OwKp5Ly6gIzteSff)

-   **Carried Over vs Newly Written:** Complete source text carried over intact with UK English prose copyediting, clean front matter (Title Page, Copyright/Edition Notice, Contents), removal/correction of unverified placeholders or heading claims where noted above, and addition of the Editor's Notes & Strict Status Summary and this Completion Record. No facts, proofs, formulas, code modules, or experimental results were invented.

-   **Items Left Flagged:** Supply explicit mathematical formulas for CCI, curvature spike, and dwell (OPEN); locate or build the runnable code package (UNVERIFIED / OPEN).
