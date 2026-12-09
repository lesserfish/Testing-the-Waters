# Review of "Testing the Waters: Price Experiments, Rival Reactions, and Supracompetitive Prices Without Collusion"

*Revised proposal dated December 2026. Review completed 9 December 2026; Section 8.3 (Impact) expanded the same day.*

---

## Verdict at a glance

| Criterion | Rating | Main reason |
|---|---|---|
| **Feasibility** | **High (4 / 5)** | The static theory is already done and correct. Every number reproduces. Fuel data are open for academic use, and the lab design is standard. The main limit is scope: four deliverables across three settings. |
| **Risk** (5 = highest) | **Moderate (3 / 5)** | The risk of total failure is low, because the deliverables are independent. The risk of not reaching a top journal is substantial. Close papers from 2025–26 squeeze the novelty. The headline equilibrium is not stable if firms choose their algorithms. The German natural experiment is heavily confounded. |
| **Impact** | **Medium–high (3.5 / 5)** | The concept is clean, the policy hook is current and the empirical signatures are testable. A top-5 placement needs general-demand results, an equilibrium-selection story and one credible empirical estimate of θ. |
| **Continuity** | **High (4.5 / 5)** | The framework produces follow-on work: algorithm design as conduct, networks, audits, AI pricing agents, and upcoming policy shocks in 2027–28 that can be pre-registered. |

**Bottom line.** This is a good proposal with a real idea. The idea is to treat a rival's reaction *within the evaluation window of a price test* as a measurable, design-dependent object, θ. I recommend going ahead, after five changes (Section 2). Three of them fix technical problems I found while reproducing the results (Sections 5.1, 5.3 and 5.4). The other two reposition the contribution against literature the proposal does not yet engage (Sections 5.5 and 7) and correct the empirical design (Section 6).

---

## 1. What the proposal claims, in brief

- **Measurement identity (Lemma 1).** The profit response a firm measures from a small price test equals its own-price derivative plus, for each rival, the cross-price effect times the rival's co-movement. That co-movement splits into a *reaction* term, θ × ρ, and a *co-experimentation* term. θ is a detection kernel set by test design and rival reaction lag, with closed forms for standard designs.
- **Filtered-consistent equilibrium (FCE).** Learning converges to a conjectural-variations equilibrium with conjecture θρ. The FCE nests Nash, Stackelberg, Bresnahan's consistent-conjectures equilibrium (CCE) and joint monopoly.
- **Quantitative results** (logit, Calvano et al. 2020 parameters):
  - The CCE price is 1.631, which is 35% of the Nash–monopoly gap.
  - The lift falls steeply with the number of firms.
  - Badly timed tests give prices below Nash.
  - There is a "patience frontier" with θ₁₂θ₂₁ ≤ 0.40.
- **Empirical programme:** Germany's April 2026 noon rule, Perth's 24-hour rule, U.S. rental-algorithm bans and the RealPage settlement, plus a laboratory experiment.

---

## 2. The five changes I would make before starting

1. **Specify the test protocol and use the matching kernel (Section 5.1).** The step-test formula θ = 1 − e^(−κT) holds only if the rival is at rest when each test starts. Under back-to-back alternating tests, which is how Appendix C reads, the kernel is tanh(κT/2). This changes Proposition 4's bound from 0.40 to 0.21.
2. **Make algorithm choice endogenous before using the CCE as a prediction (Section 5.3).** In the baseline, "both firms learn" is not an equilibrium of the stage where firms design their algorithms. Each firm prefers to be a pure follower when the other learns. Present the CCE as a ceiling, and report the asymmetric and mixed outcomes. The merger claim (13% → 35% of the gap) becomes 3.9% → 26.2% under single leadership.
3. **Restate Lemma 1 for closed-loop feedback in Architecture B (Section 5.4),** and estimate followership with an instrumental-variables (Wald) ratio. Otherwise the learned conjecture is biased upward and the CCE moves to 38% of the gap.
4. **Reframe the FCE as a Berk–Nash or self-confirming equilibrium (Section 5.5).** Drop "correct inference, not a bias" except at θ = 1. Engage the classic critiques of conjectural variations.
5. **Rebuild the German design (Section 6).** Austria is not a clean control in 2026. The reform window coincides with a cost shock and a fuel-tax cut. Unrestricted price cuts under the noon rule mean that θ does not go to 0 for every kind of test. Separately, check the follow-ratio signature: in near-homogeneous markets the FCE itself predicts close to one-for-one following (Section 5.6).

---

## 3. What I checked and how

- **Numbers.** I re-implemented the model independently in Python and recomputed every quantitative claim in Sections 4–5 and Appendix B. Section 4 summarises; Appendix A of this review describes the code.
- **Dynamics.** I simulated the step-test, accept/reject and lock-in learning protocols, and computed the algorithm-choice meta-game and the closed-loop measurement bias.
- **Sources and facts.** I checked the closest-overlap papers, the empirical papers the design rests on, the policy facts (German and Austrian fuel rules, RealPage, rental bans, FuelWatch) and the data licences. I used primary or authoritative sources current to 9 December 2026. For most papers I verified abstracts, versions and key numbers, not full texts. Section 6 lists what I could and could not verify.

---

## 4. Verification of the numerical results: all reproduce

| Claim in proposal | Proposal | Recomputed | Status |
|---|---|---|---|
| Nash price, profit (n = 2) | 1.4729, 0.2229 | 1.4729, 0.2229 | ✅ |
| Joint monopoly price, profit | 1.9250, 0.3375 | 1.9250, 0.3375 | ✅ |
| Best-response slope at Nash | 0.420 | 0.4203 | ✅ |
| Stackelberg prices; profits | 1.6384 / 1.5446; 0.2372 / 0.2946 | identical | ✅ |
| Proposition 2 table: 11 predicted prices | e.g. 1.5638 (κT = 1), 1.3879 (ωd = π) | identical to 4 d.p. (θ at κ/ω = 3.2 is 0.911, not 0.910: rounding) | ✅ |
| Proposition 3 table: 6 rows (v, p, profit, % of gap) | e.g. v = 0.346, p = 1.6312, 35.0% | identical; one root on [0, 0.999] for each θ | ✅ |
| Conjectural reaction-slope formula R′ | analytic | matches finite differences (0.345930) | ✅ |
| Equal-patience outcome (θ = 0.632) | p ≈ 1.581, 24% | 1.5806, 23.8% | ✅ |
| n-firm table (CCE and single leader) | 35.0 / 13.4 / 5.0 / 1.4 / 0.6%; 26.2 / 3.9 / 1.1 / 0.2 / 0.1% | identical (v* for n = 4 is 0.102 vs 0.103) | ✅ |
| Welfare table | CS 0.715 / 0.609 / 0.569 / 0.327; ΔTS −0.020 / −0.025 / −0.159 | identical | ✅ |
| Covered-market closed forms | v = 1 − √(1−θ); markup ratio (1−θ)^(−1/2) | exact to 4 d.p. at μ = 0.05, 0.02, 0.01 | ✅ |
| CCE at μ = 0.05, 0.02, 0.01 | v = 0.854, 0.950, 0.977; markup 6.8×, 20×, 44× Nash | 0.854, 0.950, 0.977; 6.8×, 20.1×, 44.0× | ✅ |
| One-sided leader markup | 2.93× Nash for μ ≤ 0.05 | 2.935× | ✅ |
| Customer inertia | +7.0% (Θc = 0.8), +17.3% (Θc = 0.6) | +7.0%, +17.3% | ✅ |
| Patience frontier | (1 − e^(−1))² ≈ 0.40 | 0.3996 at r = 1 | ✅ (but see 5.1) |
| Appendix B checks | β, single-test gains, markups | identical | ✅ |

**Conclusion.** The static and equilibrium computations are correct and carefully reported. The issues below concern dynamics, interpretation and identification, not arithmetic.

---

## 5. Substantive issues

### 5.1 The step-test kernel depends on a protocol detail the proposal does not state (moderate)

The closed form θ = 1 − e^(−κT) assumes the rival starts each test at its rest point. Appendix C describes "alternating up and down tests" judged after T. If the tests run back to back, the rival never settles. Its steady-state displacement at the end of each half-cycle is βδ(1 − e^(−κT))/(1 + e^(−κT)), so the detection factor becomes **θ = tanh(κT/2)**.

| κT | Simulated, rival reset before each test | Predicted with 1 − e^(−κT) | Simulated, back-to-back tests | Predicted with tanh(κT/2) |
|---|---|---|---|---|
| 0.5 | 1.5245 | 1.5245 | 1.5033 | 1.5033 |
| 1.0 | 1.5638 | 1.5638 | 1.5351 | 1.5351 |
| 2.0 | 1.6090 | 1.6090 | 1.5881 | 1.5881 |

A literal accept/reject version of the original rule ("keep the increase if profit is higher after T") gives 1.5048, 1.5367 and 1.5885. That is close to the tanh column, not the 1 − e^(−κT) column.

**Consequences.**

- Proposition 4's bound becomes max_r tanh(r/2)·tanh(1/(2r)) = tanh(½)² ≈ **0.21**, not 0.40.
- The equal-patience outcome becomes p ≈ 1.552, or 17.6% of the gap, not 1.581 and 23.8%.
- The table in Section 5.1 of the proposal matches my "reset" simulation exactly. So the authors' code probably lets the rival settle between tests. Appendix C should say so, and the paper should explain why that is the relevant protocol.

**Fix.** Treat θ as a functional of the full test schedule. The spectral formula in Lemma 1 already does this: a square wave has a closed-form kernel. Report both cases, and say which one corresponds to observed industry practice.

### 5.2 The lock-in gaps are mostly filter phase, not O(a²) bias (minor)

The proposal attributes the small upward gaps in its lock-in rows to finite test amplitude. In my implementation, with ω = 2π, a = 0.02 and η = 0.05 as in Appendix C, the gap did **not** shrink when I halved the amplitude. It **did** shrink when I lowered the high-pass cutoff. The gap is explained by the filter's phase lead φ, which gives θ_eff = Re H − Im H · tan φ.

| Case | θ | Simulated (HP cutoff ω/5) | Predicted with θ_eff | Simulated (HP cutoff ω/50) |
|---|---|---|---|---|
| κ/ω = 1 | 0.500 | 1.5607 | 1.5581 | 1.5454 (prediction at θ: 1.5412) |
| κ/ω = 3.2 | 0.911 | 1.6329 | 1.6313 | 1.6224 (1.6189) |
| ωd = 2π/3 | −0.500 | 1.4412 | 1.4395 | 1.4272 (1.4243) |
| ωd = π/2 | 0.000 | 1.4998 | 1.4973 | 1.4775 (1.4729) |

The authors' cutoff is not reported, so their exact gaps cannot be matched. **The tester's own signal processing belongs in the kernel:** θ = ∫S·Re[H·F] / ∫S·Re[F], where F is the evaluation filter. That is worth stating, because it makes the evaluation filter a design lever and an audit target alongside window length.

### 5.3 The headline CCE is not an equilibrium of the algorithm-design stage (major)

The baseline payoffs (θ = 1) form a hawk–dove game over whether a firm's algorithm learns followership ("Learn") or is a pure fast best-responder ("BR"):

| | Rival learns | Rival is BR |
|---|---|---|
| **Learn** | 0.2832 (CCE) | 0.2372 (Stackelberg leader) |
| **BR** | **0.2946** (Stackelberg follower) | 0.2229 (Nash) |

- Against a learner, the best response is to *not* learn: 0.2946 > 0.2832.
- Allowing any fixed conjecture against a consistent learner, the optimum is v₁ ≈ −0.03. That is essentially a pure best response, earning 0.2946.
- The pure equilibria are asymmetric (one leader). The symmetric mixed equilibrium has each firm learning with probability 0.557, and the expected average price is 23.8% of the gap.

**Why it matters.** Several claims treat the CCE as the outcome rather than the ceiling:

- the 35% headline;
- the CCE welfare row;
- H5;
- the merger claim. Going from 3 to 2 firms raises the lift from 13% to 35% under the CCE, but from **3.9% to 26.2%** if one firm leads.

Section 7.2 recognises the free-rider problem, and the proposal calls the CCE a "ceiling" in Section 9. But Sections 1, 5.3 and 5.5 and the merger paragraph read as predictions. The claim that fast repricing on both sides makes the CCE "reachable" is right about dynamics, but reachability is not stability against redesign.

**Counter-arguments worth developing.**

- Vendors may ship learning by default, and firms may not optimise this meta-choice.
- Assad et al. (2024) find margins rise only when all stations in duopoly and triopoly markets adopt. That fits both-learn, but also fits commitment stories (Brown and MacKay).
- Wu and Zeevi (2026) model a similar meta-choice between modelling rivals and ignoring them. They find a unique equilibrium in which every firm models its rivals, which is a useful template.

**Fix.** Add an explicit design stage, and report outcomes as a band: Nash ≤ mixed ≤ one leader ≤ CCE ceiling.

### 5.4 Lemma 1 assumes slowly moving base prices, but Architecture B makes them fast (moderate)

In Architecture B, the tester's own reaction channel moves its base price x_i at rate κ_i. If the rival reacts to the test within the window, the tester's reaction channel responds to that reaction, and the echo feeds back into p_i. At zero frequency, the closed-loop movements per unit of test are Δp_i = 1/(1 − ρ_iρ_j) and Δp_j = ρ_j/(1 − ρ_iρ_j).

- The proposal's estimator, b̂ = ⟨Δp_j, s_i⟩/a_i, therefore converges to ρ_j/(1 − ρ_iρ_j), not ρ_j.
- Solving the symmetric fixed point with this estimator gives **p = 1.6446 (38.0% of the gap)** instead of 1.6312 (35.0%).

**Fix.**

- Use the Wald/IV ratio ⟨Δp_j, s_i⟩ / ⟨Δp_i, s_i⟩, which recovers ρ_j. Or switch off the tester's reaction channel during tests, and say so.
- State Lemma 1 in closed-loop form.
- Check the stability of the four-dimensional system when both reaction channels are fast.

**A related proof issue.** Krstić–Wang-type extremum-seeking results assume plant dynamics faster than the dither. The interesting region θ ∈ (0, 1) is exactly where that separation fails. Averaging over a stable, linear, time-invariant rival response still gives the rest points, but the proof needs to be written for that regime. The extremum-seeking literature on Nash seeking with delays in duopoly games (Oliveira, Rodrigues, Krstić and Başar) is the right toolbox. It is also a useful foil: that literature *compensates* the delay in order to recover Nash.

### 5.5 "Correct inference, not a bias" holds only at θ = 1 (framing; important for referees)

- For θ ∈ (0, 1) the learned conjecture is attenuated. For θ < 0 it has the wrong sign. Customer inertia (Section 7.3) is an outright misspecification.
- Even at θ = 1, each firm in the two-learner CCE prices above its static best response, because it correctly expects the rival's learned reaction. That is coherent dynamically, but it is precisely what the old critiques of conjectural variations target: Makowski 1987, Lindh 1992 and Daughety 1985. The proposal cites Bresnahan and Perry but not these critiques. IO referees will raise them.

**Suggested reframing.** The FCE is a **Berk–Nash equilibrium** (Esponda and Pouzo 2016), or a self-confirming equilibrium (Fudenberg and Levine 1993), for firms that summarise a dynamic environment with a static conjectural-variations model. θ is the best-fitting projection of the true dynamic response under the test design. This framing:

1. puts the contribution in a language theorists already accept;
2. addresses the incoherence critique, because conjectures are fitted reduced forms, not beliefs about a static game;
3. links customer inertia to Esponda and Pouzo's misspecified-dynamics monopolist example, where ignoring demand dynamics does not necessarily raise prices. Section 7.3 should check against that example.

### 5.6 The follow-ratio signature loses power where the lift is largest (moderate, empirical)

Table 6.1 separates the FCE from collusion by partial following ("close to the reaction slope") versus following one-for-one. Two problems:

- **The FCE predicts near-one-for-one following in near-homogeneous markets.** With standard symmetric duopoly demand (logit, linear, Hotelling), *static* best-response slopes are at most ½. But an Architecture-B follower uses its *conjectural* reaction, and in the covered-market limit R′ = 1/(2 − v) → 1 at the CCE. In the proposal's own model, the follow slope at the CCE is 0.346 at μ = 0.25, **0.854 at μ = 0.05 and 0.977 at μ = 0.01.** Retail fuel is close to the covered, low-differentiation case. So the signature is weakest in the main empirical setting.
- **German data already show lock-step following.** Before algorithmic pricing, the Bundeskartellamt's 2011 sector inquiry documented that Aral or Shell led almost all broad price increases, the other followed exactly three hours later, and the rest followed in fixed time windows. A Leuphana working paper on the big-five oligopoly finds Shell matching Aral's increases roughly one-for-one. These patterns are evidence the project must explain, not only a benchmark.

**Fix.** Lead with signatures that separate the mechanisms more sharply:

- reversal hazards for unfollowed tests at the evaluation window T;
- no punishment after undercuts;
- dependence on the reaction lag, using the 2026 timing shock;
- follow ratios compared with *structurally estimated* best-response and conjectural slopes, rather than with "one".

### 5.7 Smaller points

- **H3.** Testing is not a pure public good. The leader also gains against Nash (0.237 > 0.223). It is a positive externality with a second-mover advantage, which is the Hamilton–Slutsky / van Damme–Hurkens setting. Say "chicken", not "public good".
- **H4 with endogenous design.** If a timing rule imposes a delay d, firms can lengthen T past d, which restores θ. The long-run effect of a timing rule is therefore ambiguous, though testable. The model predicts the reversal-time distribution shifts to longer horizons after 1 April 2026.
- **Generality.** All quantitative results use one logit parameterisation. Uniqueness of the symmetric FCE is checked numerically only, and the bifurcation analysis is open. The linear closed forms should carry the propositions.
- **Transparency claim (Section 9).** The German evidence on mandated price disclosure should be engaged, in particular Montag, Sagimuldina and Winter (2025, *JPE Micro*). The proposal currently cites only Danish and Chilean evidence.
- **Reference list.** It contains works not cited in the text: Asker et al.; Byrne, Nah and Xue; Loots and den Boer; Maskin and Tirole; Seaton and Waterson; Wang 2009; Figuières et al. Use them or trim them.

---

## 6. Verification of sources and policy facts

✅ verified · ⚠️ needs correction or update · ❓ could not verify

### 6.1 Closest-overlap and supporting papers

| Item | Status | Notes |
|---|---|---|
| Light and Wang (2026), arXiv:2602.12888 | ✅ | Bar Light and Wenyu Wang. The v1 title differed ("Experimentation, Biased Learning, and Conjectural Variations…"). v2 is dated 22 May 2026, and there is also an SSRN version. The abstract confirms conjectures arise from omitted-variable bias under correlated experimentation, and that Nash returns under full price feedback or independent experimentation. |
| Lin and Sarıtaç (2025), SSRN 5958355 | ✅ | Meichun Lin and Ömer Sarıtaç. Accepted at EC 2026; the author's site lists a major revision at *M&SOM*. Three mechanisms, as the proposal says. The second is a fast-reacting firm exploiting a rival's omitted-price bias so the rival underestimates its price elasticity. |
| Chasnov, Ratliff and Burden (2025) | ✅ | *Scientific Reports* 15, August 2025, doi:10.1038/s41598-025-12998-1. Quadratic general-sum games with human subjects. |
| Baek, Farias and Wu (2026), arXiv:2605.16064 | ✅ ⚠️ | The title changed between versions ("Misspecified Explore-then-Exploit…" in v1, "…Estimate-then-Optimize…" in v2). Listed in the NeurIPS 2026 programme. The "up to monopoly under symmetric exploration" claim is confirmed. **Note:** they calibrate simulations to a multifamily rental market, which overlaps the rental setting. |
| Wu and Zeevi (2026), arXiv:2606.05363 | ✅ | Both titles are correct. The model-choice game has a unique equilibrium in which all firms model rivals' prices and prices converge to the competitive outcome. Relevant to 5.3. |
| Yang, Gao and Wang (2026), SSRN 6197578 | ✅ / ❓ | The paper exists (it is in Baek et al.'s references). Its WINE 2026 status was not verified. |
| Brown and MacKay (2025), NBER WP 34070 | ✅ | "Algorithmic Coercion with Faster Pricing", revised August 2026. The abstract confirms the algorithmic firm can earn more than its full-collusion profit. |
| Musolff, *Management Science* | ✅ | Title: "Algorithmic Pricing, Price Wars, and Tacit Collusion: Evidence from E-Commerce". 11.4% with fewer than six serious competitors confirmed. Volume and issue not found; it may still be "Articles in Advance". |
| Assad et al. (2024), *JPE* 132(3) | ✅ | The claim that margins rise only when all stations adopt, in duopoly *and triopoly* markets, is confirmed. |
| Calder-Wang and Kim (2026) | ✅ | 18 February 2026 version; building-level data 2005–2019, annual. Related new work to cite: Calder-Wang, Igami, Kim and Sugaya (2026), a Bayes-correlated-equilibrium approach separating information sharing from collusion. |
| Byrne and de Roos (2019), *AER* 109(2) | ✅ | Three-year transition from 2010; BP leadership and experiments. |
| Byrne, de Roos, Lewis, Marx and Wu (2025) | ✅ | *JPE* 133(7): **2031–2088**. Add pages. |
| "Bichler, Durmann and Oberlechner (2025)", *M&SOM* | ⚠️ | Author order and year are wrong: **Durmann, Oberlechner and Bichler (2026)**, *M&SOM*, published online 31 August 2026, doi:10.1287/msom.2024.1389. |
| Jean-Marie and Tidball (2006), *JEBO* 60(3): 399–422 | ✅ | |
| Harrington (2018); Calderone et al. (2023); Coughlan and Mantrala (1994); page ranges flagged by the authors | ❓ | Not checked in this review. |

### 6.2 Policy facts and data

| Item | Status | Notes |
|---|---|---|
| Germany's noon rule from 1 April 2026 | ✅ | Kraftstoffpreisanpassungsgesetz (KPAnG): increases once a day at 12:00, cuts at any time. To be evaluated after one year. |
| ZEW–DICE early evidence | ✅ ⚠️ | **Authors: Leona Jung, Jacob Schildknecht, Leonard Gregor and Justus Haucap (2026).** Interrupted time series over a ±14-day window, about 15,000 stations, MTS-K data via Tankerkönig. E5 margins up about 5.7–6.4 c/l; the diesel effect is positive but insignificant. Effects are largest for small and independent stations. No control country is used. |
| **Austria as a control** | ⚠️ **Not clean** | From 16 March to 12 April 2026, Austria temporarily allowed increases only on Mondays, Wednesdays and Fridays at noon. From 1 April 2026 its "Spritpreisbremse" added a fuel-tax cut and tied further increases to product quotations, with a legal basis expiring at the end of 2026. The daily noon rule was restored on 13 April 2026. Austria also differs in transparency: it displays only the cheapest stations nearby. |
| Confounders in Germany, spring 2026 | ⚠️ | Iran-war cost shock from 28 February. A fuel-tax cut decided on 12 April for two months: the federal government describes it as about 17 c/l, and one academic note puts it in force from 1 May at 14.04 c/l. Tightened abuse control with a reversed burden of proof. The design must separate these. |
| France as a control | ✅ (plausible) | No timing rule found. Check 2026 French fuel measures before relying on it. |
| Tankerkönig licence | ⚠️ | **The API data are CC BY 4.0, but the historical repository is CC BY-NC-SA 4.0**: non-commercial use is free, commercial use needs a contract. The archive runs from about June 2014. Fine for academic work, but the share-alike term affects replication packages. |
| Perth FuelWatch rules and data | ✅ | Prices notified by 2 pm and fixed for 24 hours from 6 am. Daily data since January 2001 on data.gov.au under CC BY 3.0 AU. WA strengthened FuelWatch in 2026, with reporting by all retailers from about May 2026: a small new shock. |
| RealPage proposed final judgment, 24 November 2025 | ✅ ⚠️ | Terms confirmed: no non-public competitor data in runtime pricing, and model training limited to non-public data aged at least 12 months. **Update:** the court approved the DOJ–RealPage settlement in May 2026, so it is no longer "proposed". Separate final judgments were entered for some landlords (Greystar, LivCor). |
| City bans and dates | ✅ ⚠️ | Minneapolis (March 2026), Jersey City (June 2025), Santa Ana (2 April 2026) and King County (October 2025) are confirmed. **Missing:** San Diego (2025) and Spokane (January 2026). Berkeley's RealPage suit was dismissed with prejudice in January 2026. |
| State laws | ⚠️ **Material update** | California AB 325 was signed 6 October 2025. New York's law took effect in December 2025, but **on 29 September 2026 a federal court preliminarily enjoined its core landlord-facing provision (§ 340-b(3)) on First Amendment grounds.** New Jersey's FAIR Act (signed 20 July 2026) takes effect on **1 July 2027**, a prospective natural experiment. Legal commentary notes that the New York and California laws do not turn on public versus non-public data, so the claim that most bans target non-public data needs systematic legal coding. |

---

## 7. Literature the proposal should engage

- **Misspecified learning and equilibrium.** These supply the theoretical home for the FCE (5.5).
  - Esponda and Pouzo (2016, *Econometrica*), Berk–Nash equilibrium.
  - Esponda and Pouzo, misspecified Markov decision processes: a monopolist that ignores demand dynamics. Relevant to customer inertia.
  - Fudenberg and Levine (1993), self-confirming equilibrium.
  - Kirman (1975), firms learning with misspecified demand.
- **Critiques of conjectural variations.** Makowski (1987, *JIE*); Lindh (1992, *JEBO*, "The inconsistency of consistent conjectures"); Daughety (1985, *RAND*).
- **Learning by price experimentation in oligopoly.** Harrington (1995, *JET* 66: 275–288), where firms learn product differentiation from price differentials; Keller and Rady, on market experimentation in a differentiated duopoly.
- **Extremum seeking with delays, Nash seeking in duopoly price games.** Oliveira, Rodrigues and Krstić (2021, *JOTA*); Oliveira, Krstić and Başar's survey of extremum and Nash-equilibrium seeking with delays. This is the closest *engineering* overlap to the detection kernel and should be cited next to Frihauf, Krstić and Başar (2012).
- **Leadership without threats.** Arunachaleswaran, Collina, Kannan, Roth and Ziani ("Algorithmic Collusion Without Threats", ITCS 2025); Leisten (2024), on pricing rules mapping rivals' prices into one's own, with managerial override. Both bear directly on the "non-collusive" claim and the audit discussion.
- **Shared software.** Cao and Hu (2026), "Supracompetitive pricing under AI monoculture"; Calder-Wang, Igami, Kim and Sugaya (2026).
- **German fuel.**
  - Bundeskartellamt (2011) sector inquiry: leadership by Aral and Shell, with a fixed three-hour follow.
  - Montag, Sagimuldina and Winter (2025, *JPE Micro*), on mandated disclosure.
  - Kahl and Wein (2026, Leuphana WP 444), on twelve years of MTS-K.
  - ifo (2026), on the spring 2026 fuel market.
  - Byrne, de Roos, Lewis, Marx and Wu, "Competitive Effects of Digital Information Sharing" (working paper, September 2026).

---

## 8. Assessment against the four criteria

### 8.1 Feasibility: High (4/5)

**In favour.**

- The core theory works and is reproducible, and the closed forms in the covered-market limit and the linear model are genuine assets.
- The two fuel datasets are open for academic use: MTS-K/Tankerkönig since 2014 and FuelWatch since 2001.
- Continuous-time lab platforms exist, and Chasnov et al. (2025) show that subjects interacting with adaptive machines converge to predicted equilibria.

**Against.**

- **Scope.** Two equilibrium-selection problems (5.3, 5.4), four empirical settings and a lab study is more than one team can do well in 2–3 years.
- **Rental data** remain unconfirmed and proprietary. The policy environment is moving fast: the New York injunction and New Jersey from July 2027.
- **German measurement is hard.** Under the noon rule, a "follow" and the test it responds to are up to 24 hours apart, so wholesale-cost moves contaminate the follow ratio. And because cuts are unrestricted, "tests" can take the form of withheld cuts, which rivals can match at once.

**Rough timeline.** Theory paper 9–12 months. Lab 12–15 months, including ethics approval and pilots. Fuel paper 12–18 months, in parallel. Rental work: defer.

### 8.2 Risk: Moderate (3/5)

The risk of total failure, meaning no paper and a forced restart, is low. I estimate about 10–15%. The three main deliverables are independent: theory, fuel and lab can each be published alone.

The risk of falling short of the intended tier is substantial:

- **Novelty squeeze.** Light and Wang (2026), Lin and Sarıtaç (EC 2026), Baek et al. (NeurIPS 2026), Wu and Zeevi (2026), Brown and MacKay (2025) and the extremum-seeking-with-delays work all sit close by. The distinct contribution is the reaction term and the timing kernel. It is real but narrow, and an operations-research group could write it quickly.
- **Referee scepticism.** Some referees distrust conjectural variations, and the meta-game problem in 5.3 is an obvious objection. Both are fixable, but they must be fixed before submission.
- **Scoop risk on Germany.** The ZEW–DICE team, Kahl and Wein, and ifo are already working on the 2026 reform with the same data. The project's edge is the lead–follow microstructure, not the average margin effect.
- **Identification risk.** The rule applies nationwide at once, Austria changed its rules at the same time, and cost and tax shocks overlap. A clean causal estimate of θ from this shock alone is unlikely. The lab is the safest identification route.

My judgement (subjective):

| Outcome | Probability |
|---|---|
| At least one paper in a good field journal (e.g. *RAND*, *IJIO*, *JIE*, *GEB*, *Management Science*, *Operations Research*, *Experimental Economics*) within about 3 years | ~80–85% |
| Theory paper in a top field journal | ~35–45%, if 5.1–5.5 are addressed |
| A top-5 general-interest placement | ~10% |

### 8.3 Impact: Medium–high (3.5/5)

#### 8.3.1 Is this type of research being done?

**Yes. The surrounding field is large and growing fast, but the specific question this proposal asks is still open.**

**How fast the field is growing.** OpenAlex counts of works mentioning "algorithmic collusion" by year:

| Year | Works |
|---|---|
| 2020 | 74 |
| 2023 | 139 |
| 2024 | 159 |
| 2025 | 379 |
| 2026 (to early December) | 844 |

These counts match on text and include law, policy and low-quality outlets, so read them as a trend, not a census. By contrast, works mentioning "conjectural variations" have stayed flat at roughly 60–110 a year since 2016.

The proposal joins a booming field to a mature, quiet one. That is an advantage: it borrows the energy of the first and the established tools of the second. It also explains the main reception risk. Algorithmic-pricing readers may not know the conjectural-variations literature, and conjectural-variations readers may distrust the concept (Section 5.5).

**Who is working on what.** There are five active streams. The proposal touches all of them.

| Stream | Representative work and venues | Relation to this project |
|---|---|---|
| **1. Learning algorithms that reach supracompetitive prices** (Q-learning, bandits, LLM agents) | Calvano et al. (*AER* 2020; *IJIO* 2021, 2023); Klein (*RAND* 2021); Hansen, Misra and Pai (*Marketing Science* 2021); Asker, Fershtman and Pakes (*JEMS* 2024); Abada and Lambin (*Management Science* 2023); den Boer, Meylahn and Schinkel (*Management Science*, Articles in Advance, June 2026); Cartea et al. (*GEB* 2026); Ballestero (*IJIO* 2026); Fish, Gonczarowski and Shorrer (EC 2026) | The audience the project must reach. Most of this work runs simulations. A closed-form kernel is a point of difference. |
| **2. Misspecified demand learning and experimentation** (operations research, management science, computer science) | Cooper, Homem-de-Mello and Kleywegt (*OR* 2015); Meylahn and den Boer (*MSOM* 2022); Loots and den Boer (*POM* 2023); Light and Wang (2026); Lin and Sarıtaç (EC 2026, major revision at *MSOM*); Baek, Farias and Wu (NeurIPS 2026); Wu and Zeevi (2026); Yang, Gao and Wang (2026); Durmann, Oberlechner and Bichler (*MSOM* 2026) | **The closest and most crowded stream.** At least six groups (NUS, SMU, MIT/NYU, Columbia, Amsterdam, TUM) published on it in 2025–26. All study the co-experimentation or omitted-variable channel. None, as far as I found, models a rival's *real* reaction inside the evaluation window as a design-dependent object. |
| **3. Pricing technology, speed and commitment** | Brown and MacKay (*AEJ: Micro* 2023; NBER 2025); Johnson, Rhodes and Wildenbeest (*Econometrica* 2023); Harrington (*Management Science* 2022); Leisten (2024); Arunachaleswaran et al. (ITCS 2025) | Shares the "speed matters" message. The difference is the mechanism: here, learning from tests rather than commitment or threats. |
| **4. Empirical work on pricing algorithms and price leadership** | Assad et al. (*JPE* 2024); Musolff (*Management Science*); Byrne and de Roos (*AER* 2019); Byrne et al. (*JPE* 2025); Montag, Sagimuldina and Winter (*JPE Micro* 2025); Calder-Wang and Kim (2026 working paper); ZEW–DICE on the noon rule (2026) | The empirical papers place in top journals when the design is clean. None estimates evaluation windows, reversal hazards or follow lags as structural objects. That is the project's empirical niche. |
| **5. Laboratory studies of humans and algorithms** | Hunold and Werner (*Experimental Economics* 2025); Normann, Rulié, Stypa and Werner (2025 working paper); "Rule-Based Pricing Algorithms and Market Outcomes" (2026 working paper); Chasnov, Ratliff and Burden (*Scientific Reports* 2025) | Active and publishable. No study I found randomises the *reaction lag* of algorithmic rivals, which is the proposal's design. |

**An adjacent ally.** Johari, Page and Weintraub ("Price Experimentation and Interference", revised January 2026) show that interference between market participants can bias price A/B tests, sometimes enough to flip the sign of the estimated profit effect. Their setting is a platform, not oligopoly. But the message is the same as Lemma 1: what a price test measures depends on how others respond during the test. Citing them connects the project to the large platform-experimentation audience.

**Where the gap is, and how long it may last.**

- **Theory.** Existing explanations of supracompetitive prices without collusion work through:
  - correlated experimentation or omitted rival prices (Light and Wang; Baek et al.);
  - exploiting a rival's misspecification (Lin and Sarıtaç);
  - commitment or speed (Brown and MacKay);
  - threats and punishments (Calvano et al.).

  The extremum-seeking literature treats delays as something to *compensate* in order to reach Nash. I found no paper that treats the rival's real within-window reaction as the object, gives it a closed-form kernel, and derives timing-rule predictions.
- **Empirics.** Nobody measures tests, follows and reversal horizons as estimates of θ.
- **Caveat.** This conclusion comes from searches and cannot exclude unpublished work. The gap is narrow. The groups in stream 2 could close it within 12–18 months, and Lin and Sarıtaç's speed mechanism is one step away. **Getting a working paper out quickly matters for impact.**

**Policy demand is high and specific.**

- The UK CMA published its thinking on AI and collusion in March 2026 and has opened an investigation.
- The European Commission has said several confidential investigations of algorithmic pricing are under way.
- The OECD prepared a note on algorithmic pricing for the G7 competition authorities in 2025, and a background note on information sharing in June 2026.
- In the U.S., the RealPage remedies and the city and state bans pose the proposal's exact question: what interdependence remains once non-public data are removed?

This raises the likely policy citations and invitations. It does not by itself raise journal tier.

#### 8.3.2 Which journals would accept it?

Placements of comparable work cluster in a recognisable set of outlets. The OpenAlex venue counts for "algorithmic collusion" since 2019 show economics and management articles concentrated in *IJIO*, *GEB*, *Management Science*, *POM*, *MSOM*, *JEMS* and *RIO*, with a handful in *AER*, *QJE* and *EJ*. The probabilities below are my judgement, conditional on the fixes in Section 2.

**Paper 1: Theory (FCE, detection kernel, timing rules)**

| Tier | Journals | Precedent | What it would take | Chance |
|---|---|---|---|---|
| General-interest top 5 | *Econometrica*, *AER*, *REStud*, *JPE* | Calvano et al. (*AER* 2020); Johnson, Rhodes and Wildenbeest (*Econometrica* 2023); Esponda and Pouzo (*Econometrica* 2016) for misspecified learning | General demand; Berk–Nash framing; an endogenous algorithm-design stage; ideally paired with lab or field evidence of θ | ~10% |
| **Best fit** | ***Management Science*** (Economics or Business Strategy departments) | Harrington 2022; Abada and Lambin 2023; den Boer et al. 2026; Musolff | Clear policy and audit message; rigour at the level of the linear model; simulations as robustness | ~35–40% |
| Top field and theory | *RAND*, *AEJ: Micro*, *Theoretical Economics*, *JET*, *GEB* | Klein (*RAND* 2021); Brown and MacKay (*AEJ: Micro* 2023); Cartea et al. (*GEB* 2026) | *RAND* or *AEJ: Micro* for the IO and policy version; *TE*, *JET* or *GEB* for a learning and equilibrium version | ~35–45% |
| Operations research | *Operations Research*, *MSOM* | Cooper et al. (*OR* 2015); Meylahn and den Boer (*MSOM* 2022); Durmann et al. (*MSOM* 2026) | Framed as convergence analysis of a pricing algorithm, with stochastic-approximation proofs and finite-sample rates | ~45–55% |
| Field IO (safe fallback) | *IJIO*, *JIE*, *JEMS*, *RIO* | Calvano et al. (*IJIO* 2021, 2023); Ballestero (*IJIO* 2026); Asker et al. (*JEMS* 2024) | The current draft, with Sections 5.1–5.4 fixed | ~80% |

**A route to visibility first:** ACM EC, NeurIPS or ITCS. Lin and Sarıtaç and Fish et al. went through EC 2026, and Baek et al. through NeurIPS 2026. EC has traditionally let authors publish only an abstract so the full paper can still go to a journal; check the current call. Given how crowded stream 2 is, **an EC 2027 submission is the best way to establish priority.**

**Paper 2: Empirical fuel paper (tests, follows and the noon rule)**

| Tier | Journals | Precedent | Chance |
|---|---|---|---|
| Top 5 | *JPE*, *AER* | Assad et al. (*JPE* 2024); Byrne and de Roos (*AER* 2019); Byrne et al. (*JPE* 2025) | ~5–10%. Needs a clean causal design plus a general lesson about timing rules. |
| Strong field | *AEJ: Policy*, *AEJ: Micro*, *JPE Micro*, *RAND* | Montag et al. (*JPE Micro* 2025) | ~30–40% |
| Field and sector | *IJIO*, *JIE*, *Energy Journal*, *Energy Economics* | Obradovits (*IJIO* 2014); Wang (*JPE* 2009) is the older top-tier precedent | ~75% |

**Paper 3: Laboratory experiment (randomised reaction lag)**

- **Primary targets:** *Experimental Economics* (Hunold and Werner 2025), *GEB*, *JEBO*, *European Economic Review*, at about 70–80%.
- **Stretch:** *Management Science*, at about 30%.
- Watch for special issues on human–AI interaction. *Experimental Economics* and the *Journal of Economic Psychology* both ran calls in 2025–26; both deadlines have passed, but such calls recur.
- A pre-registered design with a below-Nash treatment is the feature most likely to lift this paper above the average lab study.

**Paper 4: Rental note (if data are secured)**

- *Journal of Urban Economics*, *Real Estate Economics* or *AEJ: Policy* for empirical work.
- *Journal of Competition Law & Economics* or *Antitrust Law Journal* for a law-and-economics version.

**Policy outlets (impact, not tier).** *Journal of Competition Law & Economics*, *Antitrust Bulletin*, *Competition Policy International*, CEPR/VoxEU and OECD Competition Committee submissions. These are the fastest way to reach the agencies named above.

#### 8.3.3 What would move impact from 3.5 to 4.5

1. **Be first to circulate.** Post the theory paper as an arXiv/SSRN working paper and submit to EC 2027. The gap is narrow and the closest groups are active.
2. **Make one sharp, testable, counterintuitive prediction the headline,** and show it in the lab. The best candidate: prices fall *below* Nash when rivals react half a test cycle late. No competing mechanism predicts it.
3. **Tie the theory to an audit tool.** For example, a test that estimates θ from an algorithm's logged prices. Regulators currently lack such tools (the CMA and the European Commission are investigating with screening methods), and a usable tool attracts policy citations.
4. **Fix the equilibrium-selection issue (5.3) and use the Berk–Nash framing (5.5).** These are the two objections most likely to block a top general-interest or top field placement.
5. **Join the platform-experimentation conversation** (Johari et al.). This turns "price tests are biased by rivals' reactions" into a practical warning for firms that run A/B price tests, which roughly doubles the potential audience.

**Main risks to impact.** Crowding in stream 2; distrust of conjectural variations among IO theorists; results that look logit-specific; and weak identification from the German reform. All are covered in Sections 5 and 8.2.

### 8.4 Continuity: High (4.5/5)

Once the kernel is established, many follow-ups open:

- **Algorithm and test design as conduct.** Equilibrium in evaluation windows, amplitudes and filters; vendor defaults; platform rules on repricing speed.
- **Networks and local markets.** FCE on competition graphs and merger screens using θ-weighted diversion.
- **AI pricing agents.** Language-model pricing agents run implicit experiments too, and the kernel gives a way to audit them.
- **Upcoming shocks that can be pre-registered:**
  - Germany's one-year evaluation of the noon rule, around spring 2027, with possible changes;
  - New Jersey's FAIR Act, 1 July 2027;
  - the New York litigation;
  - Austria's regulations, extended to the end of 2028;
  - WA's 2026 FuelWatch changes.
- **Other markets.** Airlines, hotels, ride-hailing and e-commerce repricers (Musolff) all run price tests with observable rival reactions.

---

## 9. Suggested sequencing

1. **Theory paper (first).**
   - Fix 5.1–5.5.
   - Carry the propositions in the linear model.
   - Add the design stage.
   - Present the FCE as a Berk–Nash or self-confirming equilibrium.
   - Keep logit as the quantitative illustration.
   - Targets: *RAND*, *AEJ: Micro*, *Management Science*, *GEB*, *Theoretical Economics*.
2. **Lab experiment (in parallel; the strongest causal test).**
   - Pre-register the θ ordering and the below-Nash treatment.
   - Add a treatment where subjects *choose* whether their software learns followership. This tests 5.3 directly.
3. **Fuel paper.**
   - Build test and follow measures on MTS-K from 2014 to 2026, and use the 2017 adoption of algorithms (Assad et al. markers) as the reaction-speed shock.
   - Treat April 2026 as a timing shock with explicit confounder controls.
   - Use within-Germany variation: station type, local market structure, and morning versus afternoon cut behaviour.
   - Use NSW FuelCheck (intraday changes, CC BY-SA 3.0 AU) against WA FuelWatch (24-hour rule) as a cross-regime contrast.
   - Pre-register predictions for the 2027 evaluation.
4. **Rental note (defer).** Proceed only if daily asking-rent data are secured. New Jersey from July 2027 is the cleanest prospective design.

---

## Appendix A. Reproduction details

- **Model.** Logit with outside good: a = 2, a₀ = 0, c = 1, μ = 0.25 unless stated. Lambert-W best responses. Bracketed root-finding for conjectural first-order conditions and consistency fixed points. Rivals' reaction slopes for n firms by central differences of the rivals' joint conjectural-reaction fixed point.
- **Step-test simulations.**
  - The rival follows ṗ₂ = κ(BR₂(p₁) − p₂), integrated exactly over each window.
  - Tests are ±10⁻³, and there are 4,000 test pairs with gain 0.02.
  - In the "reset" protocol the rival starts each test at rest. In the "back-to-back" protocol up and down tests alternate without settling.
  - The accept/reject rule uses ±2·10⁻³ steps, keeping a change if profit after T beats profit just before the step.
- **Lock-in simulations.**
  - Sinusoidal test with ω = 2π and amplitude 0.02 (and 0.01); gain η = 0.05; step 0.004; horizon 2,500 (4,000 for the low cutoff).
  - First-order high-pass filter with cutoff ω/5 or ω/50, then demodulation.
  - The rival has either a first-order lag or a pure delay.
- **Meta-game.** Asymmetric FCE with firm 1's conjecture fixed and firm 2 a consistent learner (v₂ = slope of R₁(·; v₁)), solved jointly for (p₁, p₂, v₂).
- **Echo.** Symmetric fixed point of v = R′/(1 − R′²).
- **Scripts.** `ttw_check.py` (equilibria and tables), `ttw_sim.py` (dynamics, meta-game, echo) and `lockin_check.py` (filter phase). They are available on request.

---

## Sources

**Papers and working papers**

- Light and Wang, arXiv:2602.12888 — https://arxiv.org/abs/2602.12888
- Lin and Sarıtaç, SSRN 5958355 — https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5958355 ; EC 2026 accepted papers — https://ec26.sigecom.org/program/accepted-papers/ ; author page — https://www.omersaritac.com/
- Baek, Farias and Wu, arXiv:2605.16064 — https://arxiv.org/abs/2605.16064 ; NeurIPS 2026 listing — https://neurips.cc/virtual/2026/169665
- Wu and Zeevi, arXiv:2606.05363 — https://ideas.repec.org/p/arx/papers/2606.05363.html
- Chasnov, Ratliff and Burden (2025) — https://doi.org/10.1038/s41598-025-12998-1
- Brown and MacKay, NBER WP 34070 — https://www.nber.org/papers/w34070
- Musolff, *Management Science* — https://pubsonline.informs.org/doi/10.1287/mnsc.2022.02462
- Calder-Wang and Kim (February 2026) — https://www.ftc.gov/system/files/ftc_gov/pdf/calder-wangkim.pdf
- Calder-Wang, Igami, Kim and Sugaya (2026) — https://confit-sfs.atlas.jp/customer/jea2026s/abstract/1A502-04-03.pdf
- Assad et al. (2024), *JPE* — https://econpapers.repec.org/RePEc:ucp:jpolec:doi:10.1086/726906
- Byrne and de Roos (2019), *AER* — https://www.aeaweb.org/doi/10.1257/aer.20170116
- Byrne, de Roos, Lewis, Marx and Wu (2025), *JPE* — https://scholars.duke.edu/publication/1604509
- Durmann, Oberlechner and Bichler (2026), *M&SOM* — https://pubsonline.informs.org/doi/abs/10.1287/msom.2024.1389
- Jean-Marie and Tidball (2006) — https://ideas.repec.org/a/eee/jeborg/v60y2006i3p399-422.html
- Harrington (1995), *JET* — https://econpapers.repec.org/RePEc:eee:jetheo:v:66:y:1995:i:1:p:275-288
- Esponda and Pouzo, Berk–Nash equilibrium — https://arxiv.org/pdf/1411.1152 ; misspecified MDPs — https://arxiv.org/pdf/1502.06901
- Oliveira, Rodrigues and Krstić (2021), *JOTA* — https://ideas.repec.org/a/spr/joptap/v191y2021i2d10.1007_s10957-020-01757-z.html ; Oliveira, Krstić and Başar survey — https://arxiv.org/abs/2411.13234
- Arunachaleswaran et al., Algorithmic Collusion Without Threats — https://arxiv.org/abs/2409.03956
- Leisten, Algorithmic Competition, with Humans — https://papers.ssrn.com/abstract=4733318

**German and Austrian fuel**

- ZEW–DICE analysis (April 2026) — https://www.zew.de/fileadmin/FTP/gutachten/ZEW-DICE-Analysis-Predictable-Prices-Higher-Margins-April2026.pdf
- Federal Government, fuel measures — https://bundesregierung.de/breg-en/federal-government/measures-against-petrol-prices-2412504
- ADAC on the noon rule — https://www.adac.de/verkehr/tanken-kraftstoff-antrieb/tipps-zum-tanken/spritpreise-schwankungen/
- Paha and Siebert (2026), Tankrabatt — https://www.uni-bremen.de/fileadmin/user_upload/fachbereiche/fb7/guenther/news/2026/Paha_Siebert_2026_-_Tankrabatt.pdf
- Kahl and Wein (2026), Leuphana WP 444 — https://www.leuphana.de/fileadmin/user_upload/Forschungseinrichtungen/ifvwl/WorkingPapers/wp_444_Upload.pdf
- ifo (2026) — https://www.ifo.de/publikationen/2026/aufsatz-zeitschrift/deutsche-kraftstoffmarkt-fruehjahr-2026
- Austria: three-day rule and its expiry — https://www.wko.at/branchen/transport-verkehr/garagen-tankstellen-serviceunternehmungen/spritpreisverordnung.html ; https://www.salzburg24.at/news/oesterreich/spritpreise-aktuell-taegliche-erhoehung-um-12-uhr-wieder-erlaubt-art-322635
- Austria: Spritpreisbremse — https://www.bmwet.gv.at/Presse/AktuellePressemeldungen/Spritpreisbremse.html
- Germany vs Austria comparison — https://prix-carburant.eu/en/article/noon-rule-germany-austria-fuel-price-increases
- Bundeskartellamt 2011 sector inquiry, press coverage — https://www.autobild.de/artikel/benzinpreise-kartellamt-praesentiert-studie-1769907.html ; Leuphana study of MTS-K lead–follow — https://pubdata.leuphana.de/bitstreams/409a0404-9aaf-4171-9140-88c6678fd118/download
- Tankerkönig licences — https://creativecommons.tankerkoenig.de

**Western Australia**

- FuelWatch rules — https://consumerprotection.wa.gov.au/fuelwatch-and-fuel-prices
- FuelWatch historic data (CC BY 3.0 AU) — https://data.gov.au/data/dataset/fuelwatch-historic-fuel-prices

**RealPage and rental-algorithm bans**

- DOJ press release, 24 November 2025 — https://www.justice.gov/opa/pr/justice-department-requires-realpage-end-sharing-competitively-sensitive-information-and
- Federal Register, 8 May 2026 — https://www.govinfo.gov/content/pkg/FR-2026-05-08/html/2026-09147.htm
- Court approval of the RealPage settlement — https://www.law360.com/real-estate-authority/articles/2479431
- Morgan Lewis, state and local laws (August 2026) — https://www.morganlewis.com/pubs/2026/08/algorithmic-rent-pricing-litigation-expands-under-new-state-and-local-laws
- Arnold & Porter on state bans — https://www.arnoldporter.com/en/perspectives/advisories/2025/10/algorithmic-pricing-bans-go-coast-to-coast
- New York injunction — https://www.velaw.com/insights/federal-court-preliminarily-enjoins-enforcement-of-section-3-of-new-yorks-algorithmic-rent-setting-law/ ; New Jersey FAIR Act — https://www.lowenstein.com/news-insights/publications/client-alerts/federal-court-partially-blocks-new-york-s-algorithmic-rent-pricing-law-antitrust

**Research landscape, venues and policy demand (added for Section 8.3)**

- OpenAlex, "algorithmic collusion" works by year — https://api.openalex.org/works?search=%22algorithmic%20collusion%22&group_by=publication_year
- OpenAlex, "algorithmic collusion" articles by venue since 2019 — https://api.openalex.org/works?search=%22algorithmic%20collusion%22&filter=type:article,from_publication_date:2019-01-01&group_by=primary_location.source.id
- OpenAlex, "conjectural variations" works by year since 2016 — https://api.openalex.org/works?search=%22conjectural%20variations%22&filter=from_publication_date:2016-01-01&group_by=publication_year
- Johnson, Rhodes and Wildenbeest (2023), *Econometrica* 91(5) — https://econpapers.repec.org/RePEc:wly:emetrp:v:91:y:2023:i:5:p:1841-1879
- Harrington (2022), *Management Science* 68(9) — https://ideas.repec.org/a/inm/ormnsc/v68y2022i9p6889-6906.html
- Johari, Page and Weintraub, Price Experimentation and Interference — https://arxiv.org/abs/2310.17165
- Hunold and Werner (2025), *Experimental Economics* — https://resolve.cambridge.org/core/journals/experimental-economics/article/algorithmic-price-recommendations-and-collusion-experimental-evidence/CB651EEFF516B590F70D4A1447162FAF
- Normann, Rulié, Stypa and Werner (2025) — https://econpapers.repec.org/RePEc:arx:papers:2510.27636
- Rule-Based Pricing Algorithms and Market Outcomes: An Experimental Study (2026) — https://arxiv.org/abs/2609.26861
- Reference lists confirming recent placements (Calvano et al. *IJIO* 2021 and 2023; Asker et al. *JEMS* 2024; den Boer, Meylahn and Schinkel *Management Science* 2026; Fish et al. EC 2026; Cartea et al. *GEB* 2026; Ballestero *IJIO* 2026) — https://arxiv.org/pdf/2610.11256 ; https://arxiv.org/pdf/2609.13037 ; https://arxiv.org/pdf/2610.21867 ; https://arxiv.org/pdf/2610.31693 ; https://arxiv.org/pdf/2606.05363
- *Experimental Economics* special issue on human–AI interaction — https://www.cambridge.org/core/journals/experimental-economics/announcements/call-for-papers/call-for-papers-special-issue-of-experimental-economics-on-human-ai-interaction
- *Journal of Economic Psychology* special issue on human–AI interactions — https://groups.google.com/g/esa-announce/c/X9TbGqcRqsw
- CMA, AI and collusion (4 March 2026) — https://competitionandmarkets.blog.gov.uk/2026/03/04/ai-and-collusion-frontiers-opportunities-and-challenges
- Paul, Weiss on CMA and European Commission enforcement — https://www.paulweiss.com/insights/client-memos/enforcement-on-algorithmic-pricing-starts-to-bite-in-europe
- OECD, Algorithmic pricing and competition in G7 jurisdictions (2025) — https://g7.utoronto.ca/competition/2025-f36dacf8-en.pdf ; OECD information-sharing background note (June 2026) — https://one.oecd.org/document/DAF/COMP(2026)2/en/pdf
