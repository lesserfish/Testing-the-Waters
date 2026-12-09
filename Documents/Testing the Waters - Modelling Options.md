# Is the model enough? Modelling options for "Testing the Waters"

*Companion to the proposal review. Prepared 9 December 2026.*

---

## Summary

**Verdict.** The current model (a logit duopoly, smooth continuous-time learning, and a single scalar conjecture) is **enough for the core idea and not enough for the papers the proposal promises.**

- The core idea is that a rival's reaction inside a test's evaluation window enters the measured profit response through a detection kernel θ. The current model shows this cleanly and in closed form. That clarity is the project's main advantage over competitors who mostly rely on simulation.
- The model is too thin for three things the proposal promises:
  1. a theory paper that survives IO and economic-theory referees;
  2. an empirical paper that must separate this mechanism from collusion and Edgeworth cycles;
  3. any result about prices that never settle, which you raised as the most interesting direction.

**Recommendation: do not replace the model with one large, complex model. Add layers, and add each only where it changes a conclusion.** In order of priority:

| Priority | Add | Why | Effort |
|---|---|---|---|
| **Must** | **Aggregative-games generalisation** of the static core (§3.A1) | n firms, asymmetric firms and mergers in closed form; removes the "logit-only" objection | 2–3 months |
| **Must** | **Misspecified-learning foundation:** the FCE as a Berk–Nash equilibrium, with limit-point results (§3.B1) | Answers the critique of conjectural variations; gives existence and a stability notion | ~2 months |
| **Must** | **Algorithm-design stage:** firms choose whether to learn, their evaluation window T and their reaction speed (§3.C1) | Fixes the finding that the 35% CCE is not stable when firms choose their algorithms | 2–3 months |
| **Strong option** | **Discrete tests, delays and switching between learning rules** (§3.B3–B5) | The established route to prices that keep moving instead of settling. Gives a new, testable "testing cycles" result | 4–6 months |
| **Strong option** | **Noise and finite samples** (§3.B2) | Makes the evaluation window a real trade-off between noise and θ; required by OR/MS journals | 3–4 months |
| **For the empirical paper** | **Spatial demand, cost shocks, and alternating-move Edgeworth and signalling models as rivals** (§3.C2, C5, D1) | Needed to identify θ in fuel data and to separate the mechanism from collusion | 9–12 months |
| **Keep simple** | The lab experiment | Simplicity is a virtue in the lab | — |

---

## 1. What the current model buys

The model in the proposal has the following parts:

- logit demand with an outside good, calibrated to Calvano et al. (2020);
- a linear Singh–Vives benchmark;
- a measurement identity (Lemma 1) with closed-form detection kernels;
- two learning architectures, A and B, written as averaged ordinary differential equations;
- a single conjecture per rival;
- symmetric or near-symmetric firms.

Its strengths are real:

- **Closed forms.** θ = 1 − e^(−κT), κ²/(κ²+ω²) and cos(ωd). The covered-market formulas. The patience frontier. Most competing papers on algorithmic pricing simulate; a formula a regulator can apply is a point of difference.
- **One mechanism at a time.** The reaction channel is cleanly separated from co-experimentation.
- **Benchmarks.** It reproduces the standard Calvano numbers exactly, so readers can compare.

Adding complexity is worth it only if it keeps these three properties for the central results. That rules out some options (Section 4).

---

## 2. Which simplifications matter

| # | Simplification | Does a headline result depend on it? | Referee risk | Remedy |
|---|---|---|---|---|
| 1 | Logit with an outside good, one parameter set | Numbers yes; signs mostly no | **High** ("logit-specific") | A1, A2 |
| 2 | Symmetric firms, mostly duopoly | Leadership, merger and n-firm claims | Medium–high | A1 |
| 3 | Infinitesimal, noise-free tests; averaging | Exactness of θ; convergence | **High** for OR/MS audiences | B2 |
| 4 | Continuous time, smooth adjustment | **Rules out cycles** (Proposition 5); explains why the CCE is stable | Medium, but decisive for the "never settles" question | B3, B4, B5 |
| 5 | Conjecture is one scalar slope; firms are myopic | Whole FCE concept | **High** (critique of conjectural variations) | B1, C3 |
| 6 | Learning architecture (A or B) fixed from outside | The 35% headline, the merger numbers | **High** (shown in the review, §5.3) | C1 |
| 7 | Static demand; customer inertia added on | H7 | Medium | D3 |
| 8 | No cost or common shocks | Empirical confounding; co-experimentation | **High** for empirics | D1 |
| 9 | No capacity constraints | Rental predictions | High for rental only | D2 |
| 10 | Every firm competes with every other | n-firm results; local markets | Medium | E |
| 11 | Tests carry no strategic or signalling motive | Separation from collusion | Medium–high for empirics | C2, C5 |

---

## 3. Alternatives from the literature

Each option is assessed on what it adds, what it costs, and a verdict: **Adopt**, **Adopt partially**, **Use for robustness**, or **Avoid**.

### A. Generalising the static core

**A1. Aggregative games. Verdict: Adopt (priority 1).**

- **What it is.** In logit, CES and many other demand systems, a firm's profit depends only on its own price and one market aggregate. Anderson, Erkal and Piccinin (*RAND* 2020) assemble an IO toolkit for such games. Using "inclusive best replies", they deliver comparative statics and rank firms' actions and profits in asymmetric oligopoly. They present aggregative games as one principle unifying merger analysis, privatisation, Stackelberg leadership and cost shocks. Nocke and Schutz (*Econometrica* 2018) extend the approach to multiproduct firms.
- **What it adds here.** A conjecture about how the *aggregate* responds to a firm's test replaces n − 1 pairwise conjectures. That gives closed-form FCE results for asymmetric firms and for any number of firms, and a direct route to merger analysis. It also bears on Stackelberg leadership, which is exactly what the FCE nests.
- **Cost.** Moderate. The algebra is standard, and logit is already aggregative.

**A2. Linear and quadratic-utility demand (Singh–Vives, Shubik–Levitan). Verdict: Adopt as the vehicle for proofs.**

The proposal already has closed forms in this model. Use it to prove the propositions, and keep logit for calibration.

**A3. Equilibria under local knowledge of demand (Silvestre 1977; Bonanno and Zeeman 1985; Bonanno 1988). Verdict: Adopt in the positioning (cheap, high value).**

- **What it is.** Bonanno (*IER* 1988) asks whether oligopoly equilibria exist when firms estimate their demand correctly, through local price experiments, in a neighbourhood of the current prices. He gives two examples: a duopoly that has local equilibria but no Nash equilibrium, and a duopoly with no local equilibrium at all. Bonanno and Zeeman (*JET* 1985) prove existence in this setting without restricting the shape of demand.
- **Why it matters.** This is the static ancestor of the FCE, and the proposal does not cite it. It is also the place where a "no equilibrium" result for firms learning by price experiments already exists. A new non-existence claim would have to go beyond it.
- **Positioning sentence:** the FCE is the dynamic version of a locally consistent equilibrium, in which rivals react *during* the local experiment.

### B. Learning and dynamics

**B1. Misspecified learning: Berk–Nash equilibrium and limit points. Verdict: Adopt (priority 1 for theory journals).**

- **What it is.** In Esponda and Pouzo (2016), agents with a misspecified model settle on beliefs that best fit the data their own actions generate. Fudenberg, Lanzani and Strack (*Econometrica* 2021) study learning when the agent's prior is misspecified. Only "uniform" Berk–Nash equilibria can be long-run outcomes. Every "uniformly strict" Berk–Nash equilibrium becomes the long-run outcome with arbitrarily high probability, for some initial beliefs.
- **What it adds.**
  1. The FCE becomes a Berk–Nash equilibrium for firms whose model is a static conjectural variation and whose world is a dynamic, lagged reaction. θ is the best-fitting projection of the true reaction under the test design.
  2. Existence and a selection criterion come from an existing theorem rather than numerics.
  3. It answers the critique that conjectural variations are incoherent, because conjectures become fitted reduced forms.
- **Cost.** Mostly reframing plus one or two propositions. Uniform strictness needs to be checked for the FCE.

**B2. Noise, finite tests and convergence rates. Verdict: Adopt partially (an appendix or a companion operations paper).**

- **What it is.** The proposal's continuous-time "lock-in" averaging is a perturbation-based gradient estimator. The finite-sample versions are Kiefer–Wolfowitz stochastic approximation and simultaneous-perturbation methods (SPSA). The pricing-and-learning literature analyses exactly these designs. Keskin and Zeevi (*Operations Research* 2014) start from greedy iterated least squares and derive the conditions under which pricing-while-learning policies are asymptotically optimal. Besbes and Zeevi show that a misspecified *linear* model can still support near-optimal pricing for a monopolist.
- **What it adds.**
  1. Makes the evaluation window T an explicit trade-off between noise and θ.
  2. Gives finite-sample rates.
  3. Asks whether Besbes–Zeevi-style sufficiency *fails* in oligopoly because rivals react within the window.
- **Cost.** Moderate. A collaborator from operations research would speed this up.

**B3. Discrete-time adjustment by boundedly rational firms. Verdict: Adopt for the "prices never settle" result.**

- **What it is.** There is a long literature on oligopoly dynamics in which firms estimate local demand slopes and adjust prices or quantities step by step.
  - In the "local monopolistic approximation" (Bischi, Naimzada and Sbragia, *JEBO* 2007), firms estimate the local derivative of demand through market experiments and extrapolate linearly, ignoring competitors. With isoelastic demand this converges to Nash.
  - Anufriev, Kopányi and Tuinstra (*JEDC* 2013) study Bertrand oligopoly where firms use least-squares or gradient learning. Gradient learning can become unstable as more firms use it, and endogenous choice between the rules can produce cyclical switching.
- **What it adds.** The proposal shows that its smooth averaged system is stable (Proposition 5; and in my check, every eigenvalue had negative real part for learning-to-reaction speed ratios from 0.01 to 100). Discrete test rounds and finite gains are the standard mechanism by which this kind of dynamics loses stability, through period-doubling or Neimark–Sacker bifurcations.
- **Risk.** Results of the form "chaos in a duopoly map" usually go to specialist journals. They reach IO audiences only with an economic mechanism and a testable signature, which θ and timing rules can provide.

**B4. Delays. Verdict: Adopt together with B3.**

- **What it is.** Matsumoto and Szidarovszky's book *Dynamic Oligopolies with Time Delays* (Springer, 2018) studies Cournot and Bertrand dynamics with information and implementation delays. Their papers show that delays can destabilise a stable equilibrium through Hopf bifurcations, producing limit cycles. The engineering literature on extremum seeking with delays (Oliveira, Krstić and Başar) is the control-theory counterpart.
- **What it adds.** The detection kernel already contains reaction delays (θ = cos ωd). Adding delays to the *dynamics*, not only to the measurement, gives conditions under which the FCE is a stable rest point versus the centre of a limit cycle. It also yields a policy result: timing rules such as Germany's noon rule are delays, so they could create or remove cycles.

**B5. Endogenous switching between learning and following. Verdict: Adopt. This is the most novel option.**

- **What it is.** In the review I found that choosing an algorithm is a chicken game. Each firm prefers to learn followership if the rival does not, and to be a plain best-responder if the rival learns. Profit-driven switching between rules, as in Brock–Hommes adaptive rational expectations or in Anufriev, Kopányi and Tuinstra (2013), can turn such a game into persistent cycles: firms alternate between "learner" and "follower" roles, and prices rise and fall with them.
- **What it adds.** This is the best formal version of your idea that "prices keep fluctuating". An equilibrium still exists, so there is no non-existence claim to defend. But the market never settles, for a reason that is non-collusive and specific to price testing. It also predicts *who leads and when leadership changes*, which can be checked in fuel data.
- **Cost.** Moderate. It needs numerical continuation tools and a clear analytical skeleton.

### C. Strategic foundations

**C1. An algorithm-design stage. Verdict: Adopt (priority 1).**

- **What it is.** Before the learning stage, firms choose their test amplitude, evaluation window, reaction speed and whether to learn followership.
- **Related work.**
  - Brown and MacKay (2023) on pricing frequency as a choice.
  - Lamba and Zhuk, "Pricing with algorithms" (forthcoming *AER: Insights*). Sellers choose algorithms that map the competitor's price into their own, and Markov perfect equilibria in this algorithm-choice game can sustain monopoly prices.
  - Wu and Zeevi (2026) on choosing whether one's demand model includes rivals.
  - Harrington (2022) on outsourcing pricing algorithms.
- **What it adds.** It fixes the main theoretical vulnerability: the CCE becomes a ceiling, the one-leader and mixed outcomes become predictions, and patience becomes a chosen variable.

**C2. Alternating-move Markov-perfect pricing (Maskin and Tirole 1988; Eckert 2003; Noel 2008). Verdict: Adopt as a competing model in the fuel paper, not in the theory core.**

- Noel (*JEMS* 2008) extends Edgeworth-cycle theory, using computation, to fluctuating costs, differentiation, capacity constraints and three firms. He finds that cycle shape carries information about competitive intensity, and that triopolies show delayed starts and false starts.
- Klein (2021) shows that Q-learners in sequential pricing reproduce Edgeworth cycles.
- These are the models any referee will set against the FCE in fuel data. The empirical paper should estimate both and compare the signatures.

**C3. Forward-looking experimentation in oligopoly. Verdict: Adopt for positioning; a full model is optional.**

- **Riordan** (*RAND* 1985). Firms infer where the demand curve is from past prices, and the theory predicts *negative* dynamic conjectural variations. This is a useful contrast to the proposal's below-Nash result when tests are mistimed (θ < 0).
- **Aghion, Espinosa and Jullien** (*Economic Theory* 1993). Firms learn about market demand from their sales volumes in a duopoly. Market experimentation can explain price dispersion, and information about demand has a public-good aspect.
- **Harrington** (*JET* 1995). Experimentation and learning in a differentiated duopoly.
- These anticipate the free-riding in H3 and should be cited.

**C4. Computational robustness: experience-based equilibrium and reinforcement learning. Verdict: Use for robustness.**

- Fershtman and Pakes (*QJE* 2012) build a framework for dynamic oligopoly with asymmetric information whose policies are relatively easy for agents to use and whose equilibrium conditions can be tested.
- A short appendix should check that Q-learning or bandit pricers using explicit test protocols land where θ predicts. That links the project to the large algorithmic-collusion literature.

**C5. A signalling or coordination model, to nest the collusive alternative. Verdict: Adopt in the empirical paper.**

- Harrington and Zhao (*Mathematical Social Sciences* 2012) study how players signal and coordinate through their actions to start cooperating. Their prediction: the longer players go without cooperating, the less likely cooperation becomes in the next period.
- Byrne and de Roos (2019) read Perth's price experiments as learning to coordinate.
- A signalling model gives the testable contrast to the FCE. Signalling predicts one-for-one follows and punishment; the FCE predicts partial follows and reversal at the window T.

### D. Market-specific structure (empirical papers only)

**D1. Fuel. Verdict: Adopt for paper 2.**

- **Spatial demand.** Houde (*AER* 2012) treats consumers' commuting paths as their "locations" in a Hotelling-style model of gasoline retail. Pinkse, Slade and Brett (*Econometrica* 2002) find gasoline competition highly localised.
- **Other ingredients:** wholesale cost pass-through and common shocks (the co-experimentation channel); intraday Edgeworth cycles (C2); and the 2026 noon rule as an *asymmetric* adjustment constraint (increases only at noon, cuts at any time).
- Implied local reaction slopes give the structural benchmark for follow ratios that the review recommended.

**D2. Rental housing. Verdict: Adopt only if the rental paper goes ahead.**

- Units turn over rather than run out: leases end, vacancies are costly, and full buildings drop out of consumers' choice sets.
- A 2026 SSRN paper, "Algorithmic Pricing When Capacity Turns Over", argues that in such markets algorithmic pricing produces efficiency gains rather than collusive overcharges. When occupancy is high, the price gap between full coordination and independent pricing is small.
- If that holds, θ effects in rentals will also be small. That is worth knowing before investing in rental data.

**D3. Dynamic demand and customer inertia. Verdict: Adopt (small).**

Replace the added-on Θc with switching costs (Klemperer's survey) or a misspecified dynamic-demand model in the style of Esponda and Pouzo. That makes H7 a real result rather than a parameter.

### E. Networks and local markets. Verdict: Optional extension; strong for future work.

- Define the FCE on a competition graph, with conjectures on the edges.
- Network-game methods (Bramoullé, Kranton and D'Amours 2014) and the localised-competition evidence (Pinkse et al. 2002) apply directly.
- Payoff: θ-weighted merger screens for local markets.

---

## 4. What to avoid

| Option | Why not |
|---|---|
| **A full Bayesian Markov-perfect model with forward-looking learning on both sides** | Intractable; multiple equilibria; the closed-form kernel disappears; it competes with mature computational literatures on their own ground |
| **BLP-style random-coefficients demand in the theory paper** | Adds estimation machinery but no theoretical insight; keep it for the empirical paper |
| **Language-model pricing agents as the main evidence** | A crowded, fast-moving literature with results seen as fragile; fine as a demonstration |
| **Complex dynamics for its own sake** | Bifurcation diagrams without θ, timing rules and a testable signature will be read as a niche contribution |
| **One model that does everything** | Reviewers will not be able to tell which ingredient drives which result. Keep the layers separable |

---

## 5. Connection to the "prices never settle" idea

1. **Existence is not the issue.** With bounded prices and continuous reactions, the FCE exists. Earlier checks found one for every θ ∈ [−1, 1] and for μ from 0.25 to 0.01. Bonanno (1988) already gives non-existence examples for equilibria with local knowledge of demand. A new non-existence claim would need to say more than that.
2. **Non-convergence is the real opportunity.** It can come from:
   - discrete test rounds with large gains (B3);
   - delays in the dynamics (B4);
   - firms switching between learning and following (B5).
3. **A candidate result ("testing cycles").** There is a threshold on reaction delay relative to test length, or on intensity of choice in algorithm switching, beyond which the FCE loses stability and prices cycle. To be checked: whether the cycle period scales with the evaluation window T; whether leadership alternates between firms; whether the cycles are distinguishable from Edgeworth cycles (gradual testing ramps rather than sharp restarts).
4. **Policy link.** Timing rules change the delay and so move the market across the threshold. Germany's 2026 noon rule is a natural test.

---

## 6. Suggested architecture and plan

| Deliverable | Model layers | Main new results | Effort |
|---|---|---|---|
| **Paper 1: Theory** | Core + A1 + A2 + A3 (positioning) + B1 + C1; B2 and C4 in appendices | FCE for general aggregative demand; Berk–Nash existence and stability; equilibrium in test design; outcomes as a band (Nash ≤ mixed ≤ one leader ≤ CCE) | 8–10 months |
| **Paper 1b: "Testing cycles"** | Core + B3 + B4 + B5 | Stability thresholds; cycles from algorithm switching; signatures distinct from Edgeworth cycles; effect of timing rules | 4–6 months; can start in parallel |
| **Paper 2: Fuel** | D1 + C2 + C5 alongside the FCE; θ estimated from tests, follows and reversals | Estimated θ; model comparison; effect of the noon rule | 9–12 months |
| **Lab** | Core model only | Ordering of prices by θ; below-Nash treatment; a treatment where subjects choose whether to learn (tests C1 and B5) | 12–15 months including approvals |
| **Rental** | D2 | Only if data are secured and D2 suggests θ effects are material | Deferred |

**Skills to add.**

- Dynamical systems and continuation methods for B3–B5. A collaborator from the oligopoly-dynamics community (Bischi, Naimzada, Tuinstra, Matsumoto–Szidarovszky lineage) would be a natural fit.
- Operations research for B2.
- Structural IO for D1.

---

## Sources

**Static core and local knowledge**

- Anderson, Erkal and Piccinin (2020), *RAND* 51(2): 470–495 — https://econpapers.repec.org/RePEc:bla:randje:v:51:y:2020:i:2:p:470-495
- Nocke and Schutz (2018), *Econometrica* 86(2): 523–557 — cited in https://ideas.repec.org/a/bla/randje/v51y2020i2p470-495.html
- Bonanno and Zeeman (1985), *JET* 35(2): 276–283 — https://ideas.repec.org/a/eee/jetheo/v35y1985i2p276-283.html ; summary — https://portal.mardi4nfdi.de/wiki/Item:Q1079468
- Bonanno (1988), *IER* 29(1): 45–55 — https://econpapers.repec.org/RePEc:ier:iecrev:v:29:y:1988:i:1:p:45-55
- Silvestre (1977), *JET* 16(2): 425–442 — cited in https://ideas.repec.org/p/mib/wpaper/81.html

**Learning and dynamics**

- Fudenberg, Lanzani and Strack (2021), *Econometrica* 89(3): 1065–1098 — https://dspace.mit.edu/handle/1721.1/140319.2
- Keskin and Zeevi (2014), *Operations Research* 62(5): 1142–1167 — https://econpapers.repec.org/RePEc:inm:oropre:v:62:y:2014:i:5:p:1142-1167
- Besbes and Zeevi, sufficiency of linear models — https://www0.gsb.columbia.edu/faculty/azeevi/PAPERS/pwr_simple_models_ob_az.pdf
- Bischi, Naimzada and Sbragia (2007), *JEBO* 62(3): 371–388 — https://econpapers.repec.org/RePEc:mib:wpaper:81 ; https://boa.unimib.it/handle/10281/6779
- Anufriev, Kopányi and Tuinstra (2013), *JEDC* 37(12): 2562–2581 — https://econpapers.repec.org/RePEc:eee:dyncon:v:37:y:2013:i:12:p:2562-2581
- Oliveira, Krstić and Başar, survey of extremum seeking and Nash-equilibrium seeking with delays — https://arxiv.org/abs/2411.13234
- Matsumoto and Szidarovszky (2018), *Dynamic Oligopolies with Time Delays* — https://www.springer.com/gp/book/9789811317859 ; delay papers — https://www.chuo-u.ac.jp/uploads/2018/11/5424_31122discussno114.pdf ; https://econpapers.repec.org/RePEc:gam:jmathe:v:8:y:2020:i:9:p:1615-:d:415640

**Strategic foundations**

- Lamba and Zhuk, "Pricing with algorithms" (forthcoming *AER: Insights*) — https://arxiv.org/pdf/2205.04661 ; https://ftp.aeaweb.org/articles/materials/25911
- Riordan (1985), *RAND* 16(1): 41–50 — https://ideas.repec.org/a/rje/randje/v16y1985ispringp41-50.html
- Aghion, Espinosa and Jullien (1993), *Economic Theory* 3(3): 517–539 — https://econpapers.repec.org/RePEc:spr:joecth:v:3:y:1993:i:3:p:517-39 ; https://doi.org/10.1007/BF01209700
- Fershtman and Pakes (2012), *QJE* 127(4): 1611–1661 — https://econpapers.repec.org/RePEc:oup:qjecon:v:127:y:2012:i:4:p:1611-1661
- Noel (2008), *JEMS* 17(2): 345–377 — https://econpapers.repec.org/RePEc:bla:jemstr:v:17:y:2008:i:2:p:345-377
- Harrington and Zhao (2012), *Mathematical Social Sciences* 64(3): 277–289 — https://econpapers.repec.org/RePEc:eee:matsoc:v:64:y:2012:i:3:p:277-289

**Market structure**

- Houde (2012), *AER* 102(5): 2147–2182 — https://econpapers.repec.org/RePEc:aea:aecrev:v:102:y:2012:i:5:p:2147-82
- Pinkse, Slade and Brett (2002), *Econometrica* 70(3): 1111–1153 — https://econpapers.repec.org/RePEc:ecm:emetrp:v:70:y:2002:i:3:p:1111-1153
- "Algorithmic Pricing When Capacity Turns Over" (2026) — https://laweconcenter.org/resources/algorithmic-pricing-when-capacity-turns-over-competition-collusion-and-information-sharing/ ; discussion — https://www.pymnts.com/?p=3841346

**Cited from memory, details to check before use:** Esponda and Pouzo (2016, *Econometrica*); Brock and Hommes (1997, *Econometrica*); Acemoglu and Jensen (2013, *GEB*); Spall (1992, *IEEE TAC*) on SPSA; Kiefer and Wolfowitz (1952); Klemperer (1995, *RES*) on switching costs; Bramoullé, Kranton and D'Amours (2014, *AER*); Eckert (2003, *IJIO*); Tuinstra (2004); the published version of Besbes and Zeevi.
