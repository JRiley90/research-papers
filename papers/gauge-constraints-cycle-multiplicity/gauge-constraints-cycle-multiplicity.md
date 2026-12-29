# Gauge Constraints, Cycle Multiplicity, and Finite-Graph Selection

**Author:** Jake Riley (unless otherwise noted in the source)\
**Edition:** Completed Edition v1.0 --- 29 December 2026\
**Document Type:** Mathematical / computational study (strict status discipline)\
**Copyright:** © 2026 Jake Riley. All rights reserved.

## Contents

1.  Complete Source Text (UK English copyedited; strict status discipline applied)

2.  Editor's Notes & Strict Status Summary

3.  Completion Record

Gauge Constraints, Cycle Multiplicity, and

 Finite-Graph Selection:

An Audited Computational and Perturbative Study

Jake Riley

Independent Research Preprint

October 2026 Version 1.9.3



Abstract This work studies a nite-graph mechanism in which cycle multiplicity, algebraic star-electric Z2 gauge constraints, and transverse quantum uctuations contribute to geometry-dependent energetic weighting. The central methodolog- ical requirement is strict separation of four evidentiary classes: Class A, exact analytic theorems within the stated

nite model; Class B, canonical numerical computations reproduced by a frozen computational pipeline; Class C,

nite-window empirical diagnostics; and Class D, phenomenological attenuation assumptions. The microscopic Hamil- P P P tonian is Hmicro = −J e Ze −g e Xe −K i ZΓi with canonical parameters J = 1, K = 0.5, g = 0.15. Around the fully polarized reference state a single-edge excitation has exact unperturbed gap ∆e = 2(J + Kke ), where ke counts the selected basis cycles containing edge e. Exact star-electric Gauss projection gives PG Ze PG = 0, \[Xe , PG \] = 0 and PG Xe PG = Xe PG ̸= 0, leaving a physical Hilbert space of dimension 2β1 . An independent cycle basis maps physical edge ips to binary logical translation masks; edges with equal columns (series classes, i.e. 2-edge cuts) give coherent 2 amplitude multiplicities m(v) and hence m(v) second-order weights. For the canonical T10 versus P5 comparison, −2τ a separately de ned phenomenological attenuation model gives C2 (T10 , τ ) = 5.5 + 8e + 9e−4τ and C2 (P5 ) = 10, √ −2τ (2) with exact crossing uc = ( 226 − 8)/18 for u = e and τc = 0.4698581301779167 . . .. The third-order XOR −τ closure gives C3 (T10 , τ ) = 8 + 16e + 24e−3τ and a rst-order displacement a1 = −0.30954679241997721 . . ., which a Richardson extrapolation of the nite-g ladder reproduces to four digits. An arbitrary-precision (40-digit, con rmed −11 −8 at 60-digit) recomputation of the ladder shows that the binary64 roots carry noise of 4 × 10 to 3 × 10 , and a linear Richardson extrapolation of the high-precision curvature gives â2,extrap ≈ −8.404, an empirical Class C diag- nostic. The unconstrained microscopic benchmark gives E0 (T8 ) \< E0 (Q3 ) \< E0 (W8 ). The conclusion is deliberately conditional: the nite model establishes an audited mechanism for cycle-incidence weighting and ordering of selected

nite graph sectors under HA , not a universal theory of geometric emergence.

1 Introduction attenuation law is imposed on repeated logical transla- tions and its nite-size consequences are calculated. No step is silently promoted from one epistemic class to an- The relation between graph topology, algebraic gauge other. constraints, and emergent eective structure is easy to overstate. A nite calculation can show that a speci ed The distinction matters because the unconstrained mi-

Hamiltonian has a particular spectrum; it cannot, by it- croscopic benchmark does not select the cubic graph Q3 .

self, establish a universal physical principle. The present For the canonical parameters the frozen pipeline gives

study is therefore built around a narrow and auditable question: can cycle multiplicity in a nite graph, after E0 (T8 ) = −14.58250282755542, an exact Z2 star-electric projection, generate a calcula- E0 (Q3 ) = −14.575074400368777, ble perturbative weighting whose attenuation can alter E0 (W8 ) = −14.568567641496603, the energetic ordering of selected nite graph sectors un- der the eective Hamiltonian HA ? so T8 is lowest in energy. This is retained as a nega-

The answer pursued here has four logically distinct tive benchmark and is not adjusted to t any intended

layers. First, a microscopic Hamiltonian is speci ed on geometric narrative.

edge qubits. Second, its one- ip spectrum and exact The remainder of the paper develops the exact reduc- Gauss projection are derived algebraically. Third, the tion, the multiplicity mechanism, the eective attenu- physical Hilbert space is encoded by an independent cy- ation model, the analytic crossings, the nite-coupling cle basis, so each physical edge ip becomes a binary log- numerical ladder, and the provenance architecture bind- ical translation. Fourth, an explicitly phenomenological ing the published numbers to machine-readable xtures.

 1



2 Epistemic Structure and Scope Choose an independent cycle basis B = {Γ1 , . . . , Γβ1 } with incidence matrix Four epistemic classes are used. They classify the logical ( status of a statement; how a number was obtained (ana- 1, e ∈ Γi , β ×\|E\| Bi,e = B ∈ F2 1 , (2) lytic substitution or numerical root nding) is recorded 0, e ∈ / Γi , separately in the manifest solver elds. and cycle-parity operators

Class A: exact analytic results. Closed derivations ZΓi = Y Ze . (3) following from a stated nite mathematical model: e∈Γi the one- ip gap, Gauss-projection identities, the physical dimension, the logical encoding, and The basis is a computational object, part of the canoni-

conditionally on Class Dthe exact second-order cal



xture set, and is not claimed to be unique.

crossing, the third-order XOR functional, and the



rst-order displacement. Results that depend on the attenuation ansatz are written Class A\|D. 4 Microscopic Hamiltonian and Class B: canonical numerical computations. One-Flip Gap Finite-dimensional numerical results from the frozen pipeline with speci ed oating-point and The microscopic Hamiltonian is

solver conventions: the Rung-1 energies and β1



nite-g X X X the crossing roots, in binary64 and in Hmicro = −J Ze − g Xe − K ZΓi , (4) arbitrary-precision oating point. e e i=1 Class C: nite-window diagnostics. Empirical with canonical values quantities extracted from a nite numerical win- dow or by extrapolation, namely the curvature J = 1.0, K = 0.5, g = 0.15. (5)

estimates â2,extrap and â2,window . These are not

At g = 0 let \|0⟩ be the fully polarized Ze = +1 state,

asymptotic theorems.

with energy



Class D: phenomenological assumptions. E0 (0) = −J\|E\| − Kβ1 . (6) Modelling choices introduced after the exact layers, P −τ (m−1) Write Hmicro = H0 + V with V = −g e Xe and chie y the attenuation factor e . They are \|e⟩ = Xe \|0⟩. The ip raises the electric term on e by not derived from the microscopic Hamiltonian. 2J , and every selected cycle containing e changes its ZΓ eigenvalue from +1 to −1, raising the energy by 2K each. The release-control hierarchy is With β1 frozen source \> claim manifest \> generated tables X ke = Bi,e , (7) \> veri cation \> draft prose. i=1

When two representations disagree, the higher-level arti- the exact unperturbed one- ip gap is

fact controls the release and the discrepancy is recorded. J=1, K=0.5 Numerical reproducibility is not mathematical interval ∆e = 2(J + Kke ) −−−−−−−−→ 2 + ke . (8)

certi cation, and neither is experimental validation. Because ⟨0\|Xe \|0⟩ = 0 the rst-order correction vanishes, The scope is nite: graphs are nite, connected and and the second-order RayleighSchrödinger energy of simple, and no thermodynamic or continuum limit is the unconstrained model is taken. The partition of edges into multiplicity classes is (2) X 1 basis independent (Proposition 1), but the mask labels, E0 = −g 2 . (9) 2(J + Kke ) Hamming weights \|v\|, and the cycle-parity terms depend e∈E on the chosen basis, so basis independence of the full This belongs to the microscopic benchmark layer and eective model is not claimed. The attenuation law is a must not be confused with the logical-mask functional of modelling ansatz. Q † Sec. 9. Finally, UZ = e Ze satis es UZ H(J, g, K)UZ = H(J, −g, K), so the microscopic ground-state energy is

3 Finite-Graph Framework even in g wherever the perturbation branch is analytic;

 in particular E0

\(3\)

= 0 in the unconstrained model.



Let G = (V, E) be a nite connected simple graph with Consistency check (Class A/B). Using Eq. (9) (0) (2) an edge qubit on every edge, Hedge = (C ) 2 ⊗\|E\| . The with ke from Table 1, E0 + E0 equals −14.58250, cycle-space dimension over F2 is the rst Betti number −14.57500, −14.56846 for T8 , Q3 , W8 , against the nu- merical −14.58250, −14.57507, −14.56857 of Sec. 8; the −4 4 β1 = \|E\| − \|V \| + 1. (1) residuals (≲ 10 ) are of the expected size O(g ).

 2



5 Exact Star-Electric Gauss Pro- 6 Logical Cycle-Flux Encoding jection and Multiplicity For every vertex v de ne 6.1 The logical isometry Y Gv = Xe . (10) E Work in the Z -basis \|s⟩, s ∈ F2 (se = 1 meaning Ze = e∈star(v) −1). Then Gv \|s⟩ = \|s + δv ⟩, so gauge orbits are cosets All Gv commute, being products of Pauli-X operators. s + C ⊥ of the cut space C ⊥ = span{δv }, and a physical Since every edge has exactly two endpoints, basis state is the uniform superposition X \|\[s\]⟩ = 2−(\|V \|−1)/2 Y Gv = I. (11) \|s + c⟩. v∈V c∈C ⊥

For a connected graph this is the only relation among Over F2 the cycle space and cut space are mutually or- E the Gv : the Gv correspond to the vertex stars δv ∈ F2 , thogonal complements, and the rows of B span the cy- ⊥ β1 which span the cut space, of dimension \|V \| − 1. These cle space, so ker B = C . Hence s 7→ Bs ∈ F2 labels Gv are stabilizer-type constraints on edge qubits; no con- the cosets bijectively, and \|\[s\]⟩ 7→ \|Bs⟩ de nes a unitary tinuum gauge- eld interpretation and no physical space- U : Hphys → (C2 )⊗β1 . The label bits are exactly the cy- time gauge theory is assumed anywhere in this work. Fix cle parities: ZΓi \|\[s\]⟩ = (−1) (Bs)i \|\[s\]⟩, i.e. U ZΓi U † = Z̄i . a reference vertex v0 and de ne Now Xe \|\[s\]⟩ = \|\[s + ee \]⟩ and B(s + ee ) = Bs + be with Y I + Gv PG = , be = B∗,e ∈ Fβ2 1 . (16) 2 (12) v̸=v0 L Q Therefore, with X (v) = i:vi =1 X̄i , Hphys = PG Hedge = {\|ψ⟩ : Gv \|ψ⟩ = \|ψ⟩ ∀v}. By Eq. (11), Gv0 = Q U (PG Xe PG )U † = X L (be ). (17) v̸=v0 Gv , hence PG Gv0 = PG as well; therefore PG Gu = Gu PG = PG for every u ∈ V , This is a proof (Class A), not an assumption. including u = v0 . This closes the one step that Eq. (12) alone does not display. 6.2 Multiplicity as series classes 5.1 Longitudinal edge operator De nition 1. For nonzero v ∈ Fβ2 , m(v) = #{e ∈ E : 1

 be = v}.



For e = (u, v), Ze anticommutes with Gu and Gv . Using Gu Ze = −Ze Gu and PG Gu = Gu PG = PG , Proposition 1. For e ̸= e′ , be = be if and only if ′

 ee + ee ∈ ker B = C ⊥ , i.e. i {e, e′ } is a cut of G (a 2-

′

PG Ze PG = PG Gu Ze Gu PG = −PG Ze PG , edge cut if neither edge is a bridge, i.e. e, e′ lie in exactly



hence the same cycles). In that case Xe = Xe on Hphys . ′

 PG Ze PG = 0. (13)

Proof. be +be′ = B(ee +ee′ ), which

P vanishes i ee +ee′ ∈

ker B = C ⊥ . Then Qee + ee′ = v∈S δv for some vertex



5.2 Transverse edge operator set S , so Xe Xe′ = v∈S Gv , which acts as the identity on Hphys . Each Gv is a product of X operators, so \[Xe , Gv \] = 0 for all v, e and The simplest instance is two edges meeting at a degree-

\[Xe , PG \] = 0, PG Xe PG = Xe PG = PG Xe ̸= 0. (14) 2 vertex; longer subdivided paths and genuine 2-edge cuts also qualify. The partition of non-bridge edges into Non-vanishing follows because Xe is unitary and maps series classes is intrinsic to G and independent of the Hphys to itself; Xe PG acts as a unitary on Hphys ̸= {0}. cycle basis, because ker B = C ⊥ for every basis. What The projection removes the bare longitudinal link term does depend on the basis is the labelling v, its Hamming and preserves the gauge-invariant transverse transition. weight \|v\|, and the cycle-parity term in Eq. (4). A bridge has be = 0 and Xe = I on Hphys ; it is excluded from all

5.3 Physical dimension sums below, which run over the occupied set V = {v ̸= 0 : m(v) \> 0}. Since \|V \| − 1 independent commuting ±1 constraints Coherent addition. If m(v) distinct edges yield the each halve the space, same logical operator, their amplitudes add: −g X L (v) L dim Hphys = 2\|E\|−(\|V \|−1) = 2β1 , (15) becomes −g m(v)X (v) before attenuation, and the second-order weight is in agreement with the rank of the binary cycle space, 2 Eq. (1). g m(v) = g 2 m(v)2 . (18)

 3



The factor m2 is thus an amplitude-addition conse- quence of the logical representation, not a phenomeno- logical assertion. Since distinct edges in a series class act 2 identically on Hphys , the m weighting is the statement that a subdivided link behaves as one coherent link.

7 Canonical Graph Set The frozen baseline contains ve graphs. Edge counts and Betti numbers follow from Eq. (1); the ke distribu- tions come from the canonical bases of Appendix B.

 Figure 1: Rung-1 energies relative to W8 , ∆E0 = E0 −



Table 1: Canonical graph sizes, cycle ranks, and ke mul- E0 (W8 ). The ordering T8 \< Q3 \< W8 is explicit. n tiplicities (a means n edges with ke = a).

 Graph distribution

P

\|V \| \|E\| β1 e ke over all bases), but the canonical W8 basis is not (28

T8 8 12 5 16 18 , 24 against a minimum of 21). Replacing it by a minimum-

Q3 8 12 5 20 14 , 28 length basis (cycles {0, 4, 8, 9}, {1, 5, 9, 10}, {3, 7, 8, 11},

W8 8 12 5 28 15 , 22 , 32 , 42 , 51 {2, 6, 10, 11}, {0, 1, 2, 3, 8} in the edge indexing of Ap-

T10 10 15 6 20 110 , 25 pendix A) gives E0 (W8 ) = −14.573955882390418 (resid-

P5 10 15 6 25 15 , 210

ual 1.2 × 10

−14

; CLM-015). The ordering of Eq. (19) is

−3

P unchanged, but the W8 energy shifts by −5.39 × 10 ,



The sum e ke equals the total number of edge occur- so the benchmark values are conditional on the stated rences across the basis cycles, a basis-level consistency bases. The minimum-length basis is not unique; the one check (e.g. for W8 : 5 + 5 + 5 + 5 + 8 = 28). used is the deterministic greedy choice, and its cycles are veri ed to be simple and to span the same cycle space

8 Rung-1 Microscopic Numerical as the canonical basis.

 Ground-state certi



cation. A small residual shows Benchmark an eigenvalue. In only that the returned value is close to the Z -basis all o-diagonal elements of Eq. (4) equal Equation (4) is diagonalized on the full edge-qubit space −g \< 0 and the edge- ip graph is connected, so by for T8 , Q3 , W8 at J = 1, K = 0.5, g = 0.15, using sparse PerronFrobenius the ground state is nondegenerate symmetric Lanczos (ARPACK) with a deterministic uni- with strictly positive components. A positive start vec- form start vector, a residual check, and binary64 arith- tor (the uniform vector used here) therefore has nonzero metic. overlap with it, which is the property that makes Lanc- zos converge to the lowest eigenvalue. This is an argu- ment for the correctness of the target, not an indepen- Table 2: Canonical Rung-1 ground-state energies (Class dent numerical certi cate. B).

 Graph E0

T8 −14.58250282755542

Microscopic benchmark on T10 and P5

Q3 −14.575074400368777 To place the microscopic and eective calculations on

W8 −14.568567641496603 the same graphs, the archived pipeline applies the same

sparse Lanczos procedure (same J, K, g , bases of Ap-



The frozen residual norms are 3.39 × 10 −14 , 1.13 × pendix B, uniform start vector) to all ve graphs. For T8 ,

10−13 and 3.18 × 10−14 . The ordering is Q3 and W8 it reproduces the canonical energies above −14 15 to within 3 × 10 . For T10 and P5 (2 = 32768 states) E0 (T8 ) \< E0 (Q3 ) \< E0 (W8 ), (19) it gives

which withdraws any earlier claim that the uncon- E0 (T10 ) = −18.103159053426, (20) strained benchmark favours Q3 . E0 (P5 ) = −18.093856286849, (21) Basis sensitivity of the benchmark. Because the K -term of Eq. (4) sums over a chosen cycle basis, Hmicro so E0 (T10 ) \< E0 (P5 ) (Class B, CLM-016). These val- itself depends on that choice. The canonical bases of T8 , ues bridge the microscopic and eective calculations by Q3 , T10 and P5 are minimum-total-length cycle bases placing both on the same pair of graphs; they leave the (total edge-length 16, 20, 20, 25, equal to the minimum attenuation ansatz itself untouched. The microscopic or-

 4

1



dering does not test the attenuation mechanism, because below are at K = 2 . The two functionals compared have HA of the next section is an independent eective model equal β1 (both 6), so the reference energy −Kβ1 cancels (Sec. 9). in dierences.

 Equations (25)(26) are reduced functionals after the



9 Phenomenological Attenuated exact gauge encoding and the Class D assumption; they must not be identi ed with Eq. (9).

Eective Model The break withPthe microscopic model. By 10 Canonical T10 Mask Spectrum Eq. (13) the term J e Ze vanishes identically under pro- jection onto Hphys ; it is gauge-variant, does not preserve The graph T10 has six independent cycles and fteen Hphys , and the gaps of Eq. (8) do not survive restriction. edges. The columns of its 6 × 15 incidence matrix (Ap- Consequently PG Hmicro PG is not a faithful reduction of pendix C) give eleven distinct nonzero masks, written Hmicro to the logical space, and the eective Hamiltonian as integers in the binary-coordinate convention of the below cannot be derived by unitary projection. It is in-\
xture: troduced as an independent logical model. Likewise, UZ {1, 2, 3, 4, 6, 8, 12, 16, 24, 32, 48}. (27) deg v maps Gv 7→ (−1) Gv , so it does not preserve Hphys Their multiplicities are when G has odd-degree vertices, and HA has no g → −g (3) symmetry; odd orders such as E therefore need not {2, 1, 1, 1, 1, 1, 1, 2, 1, 3, 1}, (28) vanish in the eective model, and the third-order term that drives a1 is present only there. 8 2 1 so the multiplicity multiset is {1 , 2 , 3 }, summing to The eective Hamiltonian is 8 + 4 + 3 = 15 edges. The eight singly represented β1 X X HA (τ ) = −K Z̄i − g a(v, τ ) X L (v), (22) i=1 v∈V Table 3: Canonical T10 logical masks. v 1 2 3 4 6 8 12 16 24 32 48 with the attenuation factor m 2 1 1 1 1 1 1 2 1 3 1 a(v, τ ) = m(v) e−τ \[m(v)−1\] . (23) \|v\| 1 1 2 1 2 1 2 1 2 1 2

This is a Class D ansatz: it is not derived from Eq. (4), P from the Gauss projection, or from the graph-theoretic masks contribute 1/\|v\| = 5.5; the two multiplicity- identities above. It poses a controlled question: what two masks contribute 4(1/1 + 1/1)e−2τ = 8e−2τ ; the −4τ happens if repeated logical transitions are increasingly multiplicity-three mask contributes 9e . Thus attenuated as multiplicity rises?

Flipping logical coordinates v from the reference sec- C2 (T10 , τ ) = 5.5 + 8e−2τ + 9e−4τ . (29)

tor changes \|v\| cycle parities, so the excitation gap is For P5 all fteen nonzero columns are distinct (m ≡ 1), ∆v = 2K\|v\|, equal to \|v\| at K = 12 . The perturbation giving expansion of HA about the logical reference state gives E (1) = 0 and C2 (P5 ) = 10, (30)

 E (2) = −g 2 C2 (G, τ ), E (3) = −g 3 C3 (G, τ ), (24) and at zero attenuation C2 (T10 , 0) = 22.5.

X a(v, τ )2



C2 (G, τ ) = , (25) v∈V \|v\| 11 Exact Second-Order Crossing X a(u)a(w)a(r) C3 (G, τ ) = . (26) −2τ \|u\| \|r\| Set u = e . Equating Eqs. (29) and (30), u,w,r∈V u⊕w⊕r=0 18u2 + 16u − 9 = 0. (31) In Eq. (26) the sum runs over ordered paths 0 → u → u ⊕ w = r → 0; the two intermediate states carry ex- √ The roots are (−8 ± 226)/18; only the positive root is citation energies \|u\| and \|r\|, so thesenot \|w\|appear admissible since u \> 0: (1) \|⟨a\|V \|0⟩\|2 /∆2 P in the denominator. The term −E (1) √ in third-order theory vanishes since E = 0. The over- 226 − 8 3 all sign follows from (−g) /\[(+∆u )(+∆r )\] with energy uc = = 0.3907386876873838 . . . , (32) (0) 18 denominators E − Ea = −∆a . τc(2) = − 21 ln uc = 0.4698581301779167 . . . . (33) General K . For arbitrary K , C2 → C2 /(2K) and (2) C3 → C3 /(2K)2 . The second-order threshold τc is K - This is Class A\|D: exact within the explicitly de ned independent, while a1 → a1 /(2K). All numerical values eective model.

 5

12 Third-Order XOR Closure

The third-order functional depends on triples of occu-

11

pied masks with v1 ⊕v2 ⊕v3 = 0. Among the

3 = 165

triples of distinct T10 masks, exact enumeration gives



ve closures:

 {1, 2, 3}, {2, 4, 6}, {4, 8, 12}, {8, 16, 24}, {16, 32, 48}.

\(34\)

Each has Hamming weights (1, 1, 2). For a closure with

weights (1, 1,

P2) the six ordered assignments (u, w, r)

contribute 1/(\|u\|\|r\|) = 2 · 1 + 4 · 21 = 4 times

a(v1 )a(v2 )a(v3 ). The attenuation products are 2e−τ ,

1, 1, 2e−τ , 6e−3τ , hence



Figure 2: Second-order eective crossing: C2 (T10 , τ ) (2) C3 (T10 , τ ) = 8 + 16e−τ + 24e−3τ . (35) meets the constant C2 (P5 ) = 10 at τc . For P5 there are ten closures: ve with weights (1, 1, 2), contributing 5 × 4 = 20, and ve with weights (2, 2, 2), 1 3 11.1 Dependence on the cycle basis each contributing 6 · 4 = 2 , i.e. 7.5. Thus

 C3 (P5 ) = 27.5. (36)



The multiplicities m(v) are basis independent as a par- At the second-order threshold tition (Proposition 1), but the Hamming weights \|v\| in Eq. (25) are not invariant under a change of basis C3 (T10 , τc(2) ) = 23.863388255608744 . . . , (37) B 7→ M B , M ∈ GL(β1 , F2 ). Permutations of the ba- ∆C3 = −3.6366117443912553934894873 sis coordinates leave C2 unchanged; general M do not. 6501914373060243263861953 To quantify this, 20,000 pairs of independent bases were drawn uniformly from GL(6, F2 ) (one for T10 , one for P5 , 9591488339488033552124186 by rejection sampling of invertible matrices; xed seed), 5213831709340744639965761, (38) the masks transformed by v 7→ M v with multiplicities (2) unchanged, and C2 and the crossing recomputed. The where ∆C3 = C3 (T10 , τc ) − C3 (P5 ). The bookkeep- results (an empirical sampling test, Class C, CLM-014) ing quantities must remain distinct: C2 (T10 , 0) = 22.5; (2) are: C3 (T10 , 0) = 8 + 16 + 24 = 48; C3 (T10 , τc ) = 23.863 . . .. The historical value 23 in an earlier draft was a book- keeping error and is not used. C2 (T10 , 0) ranges over 5.820.9 (median 9.5) and C2 (P5 ) over 4.19.5 (median 6.0). The canonical values 22.5 and 10 lie above every sample, because 13 Analytic First-Order Crossing the canonical bases consist of short cycles and give sparse, low-weight masks. Displacement The energy dierence of the two eective sectors is A second-order crossing exists in 98.8% of the draws. Where it exists, τc has 5th, 50th and 95th per- ∆E(τ, g) = − g 2 C2 (T10 , τ ) − C2 (P5 )

centiles 0.08, 0.30 and 0.64, against the canonical

− g 3 C3 (T10 , τ ) − C3 (P5 ) + O(g 4 ).

0.4699.

2 (2)

Dividing ∆E = 0 by g and writing τc (g) = τc + a1 g +



The qualitative crossing is therefore robust, but the nu- a2 g 2 + · · · , merical threshold τc (2) is not an invariant of the graph: C2′ (τc(2) ) a1 + ∆C3 = 0, (39) (2) it is conditional on a principled basis rule. A nat- with C2′ (τ ) = −16e−2τ − 36e−4τ and C2′ (τc ) = ural rule is a minimum-total-length cycle basis. For −11.74818099700186 . . .. Hence T10 and P5 the canonical bases already satisfy it, and ∆C3 3000 draws of minimum-length bases with random tie- a1 = − (2) = −0.30954679241997721 . . . . (40)

breaking (random-order greedy) all gave C2 (T10 , 0) = C2′ (τc ) (2) 22.5, C2 (P5 ) = 10 and τc = 0.4699. This is empiri- This is Class A\|D within the eective model; it is not

cal support that the functional is constant on the sam-\
tted to the numerical ladder. It rests on truncation at

pled minimum-length bases; invariance over all of them third order and presumes analyticity of the perturbation (2) is not proved. The results of Secs. 914 are stated for branch near τc . The next coe cient a2 is not derived these bases. analytically; it is estimated numerically in Sec. 14.

 6



14 Canonical Finite-g Crossing Ladder The nite-g comparison is evaluated in the six-logical- qubit space. For T10 the eleven masks and multiplicities are used; for P5 the fteen masks with unit multiplicity. The matrices are real symmetric 64×64; lowest eigenval- ues are computed in IEEE-754 binary64 and the crossing −14 is located by a bracketed Brent solver with xtol = 10 , rtol = 4ϵmach , ϵmach = 2.220446049250313 × 10−16 . The binary64 roots are reproducible outputs of a speci-

ed computation, not rigorous interval enclosures. The ladder is additionally recomputed in arbitrary-precision (2)

oating point (mpmath 1.3.0, 40 digits, eigenvalues by Figure 3: Finite-g crossing ladder approaching τc as

eigsy, secant-type root search with tolerance 10 −30 ), g → 0. High-precision Class B roots; the dashed line is (2) and the ve roots are con rmed by a 60-digit run (toler- τc . −45 ance 10 ): the HP40 and HP60 roots agree to within −24 2 × 10 at every g (at least 23 decimal places). These the eigenvalue-noise estimate. The high-precision â2 (g) are oating-point results, not interval enclosures. De ne (2) varies smoothly. This is arbitrary-precision oating- â2 (g) = (\[τc − τc \]/g − a1 )/g . point evidence, not an interval enclosure. The high-precision â2 (g) varies smoothly and mono- The expected envelope follows from ∆E ≈ g 2 \|C2′ \| δτ : tonically across the whole ladder. If â2 (g) = a2 + a3 g + −15 an absolute eigenvalue error δE ∼ 10 limits the bi- · · · , linear Richardson extrapolation 2â2 (g) − â2 (2g) ap- nary64 root to plied to two independent pairs gives

 δE

(g = 0.0001, 0.0002) : − 8.40401, δτ ∼ (2)

, (42)

g 2 \|C2′ (τc )\|

(g = 0.0005, 0.001) : − 8.40400,

−10 −4 −8 −4

about 3 × 10 at g = 5 × 10 and 10 at g = 10 .



which agree to ve digits, so The noise is random, not monotone in g (the g = 0.0005 root is closer to the reference than the g = 0.001 root), so â2,extrap ≈ −8.404. (41) this is an envelope and not a t. The archived pipeline builds HA from the de nitions in Sec. 9; its binary64 This is Class C: an empirical extrapolation that as- roots are recomputed in the veri cation suite and agree sumes an analytic expansion with a linear leading correc- with the original v1.9 canonical roots within this enve- tion, not an asymptotic theorem. The mean of â2 over lope. the window g ∈ \[0.0005, 0.002\] is a secondary descriptive For the historical g = 0.0005 value 0.4697012508551, statistic: it is −8.44328 from the high-precision roots the high-precision reference is 0.4697012515730, so the (the binary64 pipeline reports −8.443418057955176). It −10 historical root is o by 7.2 × 10 and the tightened is biased by about 0.04 relative to Eq. (41) because the −11 canonical root by only 3.6 × 10 . The tightened calcu- window lies at larger g .

Validation of a1 . Linear Richardson extrapolation of lation is therefore the more accurate of the two, but this comparison does not identify whether the historical er- (2) \[τc − τc \]/g to g → 0 from the high-precision g = 0.0005 ror came from solver tolerance or from eigenvalue noise. and 0.001 rows gives −0.30953, against the analytic (2) Neither aects τc or a1 . a1 = −0.309547. This agreement (to ∼ 2 × 10−5 ) is the principal quantitative cross-check between the Class A\|D prediction and Class B computation. 15 Manifest Claim Ledger 14.1 Historical root- nding discrepancy The release manifest contains sixteen named claims.

 and numerical noise Class labels follow Sec. 2.



To test whether the erratic behaviour at g ≤ 2 × 10 −4 CLM-001 E0 (T8 ); Class B; canonical; re ects binary64 cancellation, the crossing was recom- −14.58250282755542; residual 3.39 × 10−14 . puted with 40-digit arithmetic and con rmed at 60 dig- CLM-002 E0 (Q3 ); Class B; canonical; its. The canonical binary64 roots dier from the high- −14.575074400368777; residual 1.13 × 10−13 . E0 (W8 ); Class B; canonical; −11 −8 precision roots by 4 × 10 to 3 × 10 , bounded by CLM-003 an envelope growing roughly as g −2 as expected from −14.568567641496603; residual 3.18 × 10−14 .

 7



Table 4: Finite-g crossing ladder. The high-precision root (40 digits, con rmed at 60) is the Class B reference, quoted to 12 decimals. The binary64 column is the canonical pipeline output; dierence is binary64 minus high precision. (2) Historical values are retained for provenance only. â2 (g) = (\[τc − τc \]/g − a1 )/g is evaluated from the high-precision roots. g high-precision τc binary64 canonical dierence historical â2 (g) 0.0020 0.469205151252 0.4692051514033929 +1.5 × 10 −10 0.4692051513802 −8.47134 0.0010 0.469540145720 0.4695401454094673 −3.1 × 10−10 0.4695401454379 −8.43767 0.0005 0.469701251573 0.4697012515365259 −3.6 × 10−11 0.4697012508551 −8.42083 0.0002 0.469795884390 0.4697958818370814 −2.6 × 10−9 0.4697958758557 −8.41074 0.0001 0.469827091425 0.4698270588560223 −3.3 × 10−8 0.4698270714617 −8.40737

 √



CLM-004 uc ; Class A\|D; canonical; ( 226 − 8)/18 = CLM-016 microscopic ground-state energies of T10 and 0.3907386876873838 . . .. P5 ; Class B; E0 (T10 ) = −18.103159053426, E0 (P5 ) = √ −18.093856286849; ordering T10 \< P5 . CLM-005 τc ; Class A\|D; canonical; − 2 ln\[( 226 − (2) 1

8)/18\] = 0.4698581301779167 . . .. CLM-006 a1 ; −∆C3 /C2′ Class A\|D; canonical; −0.30954679241997721 . . ., with 16 Reproducibility and Prove- nance = C2′ = −11.74818099700186 . . ., ∆C3 = −3.6366117443912553934894873650191437306024 3263861953959148833948803355212418652138 The computational package is the release 31709340744639965761. CCA-GaugeGraph-v1.9.3-package-2 (the second CLM-007 τc (g=0.0020); Class B; high-precision candidate built on the frozen v1.9.3 -1 package; the reference 0.469205151252; binary64 canonical manuscript itself is Version 1.9.3), to be published 0.4692051514033929; historical 0.4692051513802. at [[https://github.com/JRiley90/CCA_GAUGE_GRAPH]{.underline}](https://github.com/JRiley90/CCA_GAUGE_GRAPH) CLM-008 τc (g=0.0010); Class B; high-precision under the tag v1.9.3, with release commit

reference 0.469540145720; binary64 canonical e1c41c192040d36fc21399b60abe415eb481613e

0.4695401454094673; historical 0.4695401454379.



CLM-009 τc (g=0.0005); Class B; high-precision and archive SHA-256

reference 0.469701251573; binary64 canonical 64e6bac3803d500791625b8e06687b65

0.4697012515365259; historical 0.4697012508551. 43b2c09a12104d6133056bb549d42a1a



CLM-010 â2,extrap ; Class C; canonical; ≈ −8.404, lin- The archive hash is the SHA-256 of a deterministic ear Richardson extrapolation of two g-pairs; sec- ondary descriptive window mean −8.44328 (binary64: tar of the repository (sorted entries, zeroed timestamps

−8.443418057955176) over g ∈ \[0.0005, 0.002\]. and ownership) excluding the manuscript directory and release_info.tex, since a document cannot contain a CLM-011 attenuation ansatz; Class D; canonical; hash of an archive that includes it; the manuscript is e−τ (m−1) ; postulated, not a microscopic derivation. added in a later commit. CLM-012 τc (g=0.0002); Class B; high-precision reference The package contains the graph data and cy- 0.469795884390; binary64 value 0.4697958818370814 is cle bases (Appendices A and B), the core com- noise-limited (dierence −2.6 × 10−9 ). putations (canonical_compute.py), the arbitrary- CLM-013 τc (g=0.0001); Class B; high-precision reference precision ladder, the basis-sampling and W8 mod- 0.469827091425; binary64 value 0.4698270588560223 is ules, the generated JSON xtures, the claim manifest noise-limited (dierence −3.3 × 10−8 ). CLAIM_MANIFEST.json (CLM-001 to CLM-016), the ver- CLM-014 basis robustness of the second-order crossing; i cation suite verify_all.py, and SHA256SUMS. The Class C; canonical; over 20,000 uniform GL(6, F2 ) basis original v1.9 canonical values (Rung-1 energies and the pairs ( xed seed) the crossing exists in 98.84% of draws binary64 ladder) were produced by the v1.9 pipeline with τc at 5th/50th/95th percentiles 0.078/0.297/0.637, under Python 3.13.5, NumPy 2.3.5 and SciPy 1.17.0; and the canonical C2 values lie above all samples; over 3000 random minimum-length bases τc(2) = they are stored in canonical_values.json and are 0.4698581301779167 in every draw. Empirical sampling, reproduced and checked in the archive environment

not a proof of invariance. Python 3.12.3, NumPy 2.4.4, SciPy 1.17.1, mpmath 1.3.0 (Appendix E). All arithmetic is IEEE-754 binary64 CLM-015 basis sensitivity of the W8 Rung-1 bench- mark; Class B; E0 (W8 ) = −14.573955882390418 for with ϵmach = 2.220446049250313 × 10−16 , except the arbitrary-precision ladder. a minimum-length basis (total length 21) against −14.568567641496603 for the canonical basis (total The veri cation suite has fourteen checks (Ap- length 28); ordering T8 \< Q3 \< W8 preserved. pendix F) and all pass on the archived release. Binary64

 8



roots are veri ed against the 40-digit reference within (2) 19 Conclusion −15 the noise envelope κ · 10 /(g \|C2′ (τc )\|) with κ = 20. 2

Canonical values and historical reference values are kept The audited nite mechanism is

strictly apart: the former control the manuscript, the latter appear only as provenance xtures. The eective

## nite graph → cycle basis → Gauss projection → logical masks → series-class multiplicity → m2 Hamiltonian is reconstructed from the manuscript de

 weighting → attenuation (Class D) → ordering of



nitions; no interval arithmetic is used. selected nite graph sectors under HA . The manuscript makes no claim of hardware certi ca- tion, experimental validation, universal physical correct- The rst stages are exact within the nite model; the ness, or rigorous interval certi cation of the binary64 or m2 factor follows from coherent addition of identical log- arbitrary-precision roots. ical translations; the attenuation is a modelling assump- tion. The second-order crossing and rst-order displace- ment are Class A\|D results of the eective model, and

17 Audit History and Corrections the high-precision ladder roots reproduce the predicted

 approach to τc

\(2\)

with a Richardson-extrapolated slope

−5

within 2 × 10 of a1 , and an empirical extrapolation



Earlier bookkeeping issues are preserved as context. gives â2,extrap ≈ −8.404. The unconstrained benchmark 8 2 1 (i) The T10 multiplicity distribution is {1 , 2 , 3 }, not orders the graphs T8 \< Q3 \< W8 and shows that the {17 , 22 , 31 }. (ii) C2 (T10 , 0) = 22.5, C3 (T10 , 0) = 48 and eect is not present in the microscopic model as a cubic- (2) C3 (T10 , τc ) = 23.863 . . . are distinct; the historical 23 graph selection rule on the three graphs tested. Within was an error. (iii) The canonical W8 Rung-1 value is the speci ed nite eective model, cycle-incidence mul- −14.568567641496603; an obsolete reference document tiplicity can be converted into a calculable perturbative held a dierent value that the frozen manifest supersedes. weighting, and attenuating repeated logical transitions (iv) The historical g = 0.0005 root diers from the tight- can reorder selected nite graph sectors under HA . This −10 ened one by ≈ 6.81 × 10 ; against the high-precision is a nite-model mechanism test with a reproducible −10 reference the historical root is o by 7.2 × 10 and computational package, not a theory of geometric emer- −11 the tightened one by 3.6 × 10 . (v) Table 1 previously gence. P listed e ke = 25 for W8 ; the stated distribution and Ap- pendix B basis both give 28, so this was a transcription error and not a change of basis. These corrections are A Canonical Edge Lists part of the audit trail and are not new physical eects. Zero-indexed edge lists from the frozen JSON xture.

18 Limitations B Canonical Cycle Bases The mechanism is nite and model speci c. The cy- Cycles as edge-index lists reproducing the frozen basis cle basis is part of the canonical representation; only\
xtures. the series-class partition is shown to be basis indepen- dent, not the labelled mask spectrum or the weights

\|v\|. Sec. 11.1 shows that τc (2) is conditional on a ba- C Complete T10 Cycle-Incidence sis rule (here, minimum total cycle length) and varies widely over arbitrary bases. The attenuation law is pos- Matrix tulated. The eective Hamiltonian is a reduced model Rows are the six canonical cycles, columns the fteen and is not the projection of the microscopic Hamiltonian. (2) edges: The crossing at τc is a threshold in a model parameter and not a selection principle. The T10 versus P5 compar- 1 1 1 0 0 0 0 0 0 0 0 0 0 0 0 ison is a single pair of graphs, and its multiplicities arise 001110000000000 from subdivided (series) links, which limits generality. 000011100000000 B = 0 0 0 0 0 0 1 1 1 0 0 0 0 0 0 . The nite-g roots are oating-point results (binary64 and 40-digit), not interval enclosures, and â2,extrap is an 000000001111000 000000000001111 empirical extrapolation. The parameter τ has no micro- (2) scopic origin and is unanchored to empirical data, so τc Read column by column (edge → mask, multiplicity of is a structural threshold within the model parameters, that mask): not an independent physical prediction or measurement. edge 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 No thermodynamic or continuum limit, renormalization- mask 1 1 3 2 6 4 12 8 24 16 16 48 32 32 32 group statement, or eld-theoretic limit is derived. m 2 2 1 1 1 1 1 1 1 2 2 1 3 3 3

 9

Table 5: Canonical graph edge lists (u, v), ordered by edge index.

Graph Ordered edge list

T8 (0,4),(4,1),(1,5),(5,2),(2,6),(6,3),(3,7),(7,0),(0,1),(1,2),(2,3),(3,0)

Q3 (0,1),(1,2),(2,3),(3,0),(5,4),(5,6),(6,7),(7,4),(4,0),(1,5),(3,7),(2,6)

W8 (0,1),(1,2),(2,3),(3,4),(4,5),(5,6),(6,7),(7,0),(0,4),(1,5),(2,6),(3,7)

T10 (0,1),(1,2),(2,0),(0,3),(3,2),(2,4),(4,3),(3,5),(5,4),(4,6),(6,7),(7,5),(5,8),(8,9),(9,7)

P5 (0,1),(1,2),(2,3),(3,4),(4,0),(5,6),(6,7),(7,8),(8,9),(9,5),(1,6),(2,7),(3,8),(4,9),(0,5)

Table 6: Canonical independent cycle bases.

Graph Basis cycles

T8 \[0,1,8\], \[2,3,9\], \[4,5,10\], \[6,7,11\], \[8,9,10,11\]

Q3 \[0,1,2,3\], \[0,9,4,8\], \[3,10,7,8\], \[1,11,5,9\], \[2,11,6,10\]

W8 \[0,1,2,3,8\], \[1,2,3,4,9\], \[2,3,4,5,10\], \[3,4,5,6,11\], \[0,1,2,3,4,5,6,7\]

T10 \[0,1,2\], \[2,3,4\], \[4,5,6\], \[6,7,8\], \[8,9,10,11\], \[11,12,13,14\]

P5 \[0,10,5,14\], \[1,11,6,10\], \[2,12,7,11\], \[3,13,8,12\], \[4,14,9,13\], \[0,1,2,3,4\]



Sorting the distinct masks gives Eq. (27) and the multi- F Release Audit Checklist plicities of Eq. (28). The fourteen checks of verify_all.py:

 1. Connectedness and simplicity of T8 , Q3 , W8 , T10 , P5 .



D Third-Order Bookkeeping Au- 2. Cycle-basis size, rank and simple-cycle validity.

dit 3. Table 1: ke distributions and sums.

 4. T10 mask multiset {18 , 22 , 31 } and eleven masks; P5



fteen distinct masks. The four quantities most easily confused in earlier drafts: 5. XOR closures: ve for T10 , ten for P5 . (2) ′ (τ (2) 6. Analytic values uc , τc , C2 ), C3 , ∆C3 , a1 . C2 (T10 , 0) = 22.5, (43) c

 7. Rung-1 energies against CLM-001 to CLM-003, residuals, or-

C3 (T10 , 0) = 48, (44)

dering.



C3 (T10 , τc(2) ) = 23.863388255608744 . . . , (45) 8. T10 /P5 microscopic energies (CLM-016). ∆C3 = −3.6366117443912553934894873 9. Binary64 ladder, stored and recomputed, against the 40-digit reference within the κ = 20 envelope. 6501914373060243263861953 10. High-precision ladder: monotone â2 , Richardson â2,extrap ≈ 9591488339488033552124186 −8.404, a1 cross-check. 5213831709340744639965761. (46) 11. Basis-sampling xture reproduced (CLM-014).

 12. W8 minimum-length basis sensitivity (CLM-015).



These are, respectively, the second-order functional at 13. Manifest deterministic, equal to the le on disk, CLM-001 to zero attenuation, the third-order functional at zero at- CLM-016, Class A\|D labels.

tenuation, the third-order functional at the second-order 14. SHA256SUMS veri cation. crossing, and its dierence from C3 (P5 ) = 27.5. None may be substituted for another. References E Numerical and Environment \[1\] F. J. Wegner, Duality in generalized Ising models and phase transitions without local order parameters, J. Math. Phys. 12, 22592272 (1971). Record \[2\] K. G. Wilson, Con nement of quarks, Phys. Rev. D 10, 24452459 (1974). Original v1.9 canonical run: Python 3.13.5; NumPy 2.3.5; SciPy 1.17.0; IEEE-754 binary64; root tolerances \[3\] J. B. Kogut, An introduction to lattice gauge theory and

xtol = 10−14 , rtol = 4ϵmach . Archive veri cation envi- spin systems, Rev. Mod. Phys. 51, 659713 (1979). ronment (release CCA-GaugeGraph-v1.9.3-package-2): \[4\] A. Y. Kitaev, Fault-tolerant quantum computation by Python 3.12.3; NumPy 2.4.4; SciPy 1.17.1; mp- anyons, Ann. Phys. 303, 230 (2003). math 1.3.0 (40 digits, con rmed at 60); ϵmach = \[5\] C. Lanczos, An iteration method for the solution of the 2.220446049250313 × 10−16 . Commit and archive hash eigenvalue problem of linear dierential and integral opera- as in Sec. 16. tors, J. Res. Natl. Bur. Stand. 45, 255282 (1950).

 10



\[6\] R. B. Lehoucq, D. C. Sorensen, and C. Yang, ARPACK Users\' Guide, SIAM, Philadelphia (1998).

\[7\] C. R. Harris et al., Array programming with NumPy, Na- ture 585, 357362 (2020). \[8\] P. Virtanen et al., SciPy 1.0: Fundamental algorithms for scienti c computing in Python, Nat. Methods 17, 261272 (2020).

\[9\] R. Diestel, Graph Theory, 5th ed., Springer, Berlin (2017).

\[10\] G. H. Golub and C. F. Van Loan, Matrix Computations, 4th ed., Johns Hopkins University Press, Baltimore (2013).

 11



## Editor's Notes & Strict Status Summary

1.  **Gate 4 Status --- BLOCKED**: Per the 27 Nov 2026 catalogue, Gate 4 remains **BLOCKED** pending Jake Riley's physical print check and host checkout.

2.  **Independent Replication & Peer Review --- OPEN**: External independent replication and specialist peer review have not yet been performed.

3.  **Strict Status Discipline**: All theorems, perturbative derivations, and computational checks retain their original status labels (DERIVED, CONDITIONAL, UNVERIFIED, OPEN, BLOCKED as stated in the frozen PDF). No status has been upgraded in this Completed Edition.

## Completion Record

-   **Edition:** Gauge Constraints, Cycle Multiplicity, and Finite-Graph Selection --- Completed Edition v1.0 (29 Dec 2026)

-   **Completion Date:** 29 December 2026

-   **Source File Used (original left untouched):** gauge_cycle_multiplicity_v1.9.3_frozen.pdf (Drive ID: 19eBUGebkcQvNJcI31dI9_2eSMHlSms2h)

-   **Carried Over vs Newly Written:** Complete source text carried over intact with UK English prose copyediting, clean front matter (Title Page, Copyright/Edition Notice, Contents), removal/correction of unverified placeholders or heading claims where noted above, and addition of the Editor's Notes & Strict Status Summary and this Completion Record. No facts, proofs, formulas, code modules, or experimental results were invented.

-   **Items Left Flagged:** Gate 4 physical print check and host checkout (BLOCKED); independent peer review (OPEN).
