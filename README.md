# Testing the Waters: Price Experiments, Rival Reactions, and Supracompetitive Prices Without Collusion

**Revised project proposal** · December 2026

---

## 1. Summary

Firms test prices. They raise a price a little, watch what happens, and keep the change if profit goes up. If a rival reacts while the firm is still judging the test, the profit change the firm measures includes that reaction. This project asks what this does to market prices, how large the effect is, and how to detect it in data.

The project starts from a measurement identity. The profit response a firm measures from a small price experiment equals its own-price derivative plus, for each rival, the cross-price effect times the rival's price co-movement during the test. That co-movement has two sources:

1. **Reaction.** The rival responds to the experiment.
2. **Co-experimentation.** The rival's own experiments happen to coincide with the firm's.

A fast-growing operations and computer-science literature studies the second source and the related omitted-variable bias. This project studies the first. The reaction channel differs in three ways that matter for theory, evidence and policy:

- **It is a correct inference, not a bias.** The rival really does react, so the effect survives full price feedback and better demand estimation.
- **It is governed by timing.** What matters is how fast the rival reacts relative to how long the tester waits.
- **It leaves a distinct footprint in data:** lead–follow sequences with partial following, rather than synchronised moves.

**Results so far** (logit duopoly, Calvano et al. 2020 baseline; all numbers computed for this proposal and listed in Appendix C):

- **Filtered-consistent equilibrium.** Experiment-driven learning converges to a conjectural-variations equilibrium. In it, each firm's conjecture equals the rival's true reaction slope times a detection factor $\theta\in[-1,1]$. The factor depends only on the test design and the rival's reaction lag: $\theta=1-e^{-\kappa T}$ for a step test judged after $T$; $\theta=\kappa^2/(\kappa^2+\omega^2)$ for a periodic test at frequency $\omega$; and $\theta=\cos(\omega d)$ under a pure response delay $d$. We call this a **filtered-consistent equilibrium (FCE)**. Simulations of test-driven learning converge to the predicted FCE to within about 0.005 in price.
- **One framework, four benchmarks.** The FCE nests static Nash ($\theta=0$), Stackelberg price leadership (one learner, $\theta=1$), Bresnahan's (1981) consistent-conjectures equilibrium (two learners, $\theta=1$) and joint monopoly (a rival that matches).
- **Size.** With two fully consistent learners, the price is 1.631 (Nash 1.473, joint monopoly 1.925). That is 10.7% above Nash and 35% of the Nash–monopoly gap. Consumer surplus is 20% lower.
- **Concentration.** The lift collapses with the number of firms: 35%, 13% and 5% of the Nash–monopoly gap for 2, 3 and 4 firms.
- **Timing can reverse the effect.** If the rival's response arrives about half a test cycle late, measured conjectures turn negative and prices fall *below* Nash.
- **Endogenous leadership.** If a firm can only react through its own tests, two firms cannot both learn consistent conjectures ($\theta_{12}\theta_{21}\le 0.40$). The more patient firm becomes the price leader. Fast algorithmic repricing removes this limit, which is why it makes the fully consistent outcome reachable.
- **A correction.** The earlier hypothesis that the lift vanishes as demand becomes less differentiated holds for one-sided or attenuated learning. It fails for fully consistent two-sided learning, where prices are bounded only by the outside option.

**Empirical programme:**

- Measure tests, follows, response lags and reversals in high-frequency price data, and estimate $\theta$ and reaction slopes.
- Exploit shocks to timing and transparency: Germany's April 2026 rule allowing fuel price increases only at noon, and Perth's 24-hour rule.
- Exploit staggered U.S. bans on algorithmic rent-setting and the RealPage settlement. These remove coordination through non-public data but leave testing with public prices in place.
- Run a laboratory experiment in which the reaction lag of algorithmic rivals is randomised.

---

## 2. Motivation and research questions

Textbook price competition predicts where prices end up, not how they get there. It also assumes that a firm never knowingly prices above its best response. Real firms run price experiments. In Perth, BP used price experiments during a three-year transition to higher margins (Byrne and de Roos 2019). On Amazon Marketplace, repricing software offers "resetting" strategies that regularly raise prices in the hope that competitors follow. These strategies raised competitor and market prices by 11.4% in markets with fewer than six serious competitors (Musolff, *Management Science*). Large-scale price experimentation and algorithmic pricing are now widespread in retail and online marketplaces (Light and Wang 2026).

The policy context has moved quickly:

- **Rental housing.** The U.S. Department of Justice's proposed final judgment with RealPage (filed 24 November 2025) bars RealPage from using competitors' non-public data to set prices when the software runs. It also restricts model training to non-public data at least 12 months old. Cities and states have banned rent-setting algorithms that use non-public competitor data.
- **Retail fuel.** Germany adopted the Austrian rule on 1 April 2026: stations may raise prices only at noon but cut them at any time.

These interventions target *information channels* and *timing*. What is missing is a theory of the interdependence that remains when firms use only public prices, and of how timing rules change it.

**Research questions.**

- **RQ1.** Where does experiment-driven pricing converge when rivals react within the window in which a test is judged?
- **RQ2.** What determines the size of the price lift: reaction slopes, reaction lags, test design, the number of firms, or customer inertia?
- **RQ3.** When does the lift fail, reverse (prices below Nash) or cycle? Which firm leads?
- **RQ4.** How can the mechanism be detected and separated from collusion, Edgeworth cycles, commitment through pricing technology, co-experimentation, and coordination through shared software? What do timing and transparency rules do to it?

---

## 3. Contribution relative to the literature

Appendix A gives a paper-by-paper audit. In brief:

**Already known.**

- *End points.* Conjectural-variations and consistent-conjectures equilibria (Bowley 1924; Bresnahan 1981; Perry 1982). Price leadership with strategic complements, where both firms gain and the follower gains more (Gal-Or 1985; Dowrick 1986). Endogenous timing and leadership (Hamilton and Slutsky 1990; van Damme and Hurkens 2004).
- *Foundations for conjectures.*
  - Dynamic games: Driskill and McCafferty 1989; Dockner 1992; Cabral 1995.
  - Bounded rationality and learning: Friedman and Mezzetti 2002; Jean-Marie and Tidball 2006, where consistency emerges when agents learn conjectures from observed reactions.
  - Bayesian conjecture updating in alternating-move pricing: Coughlan and Mantrala 1994.
  - Evolution: Dixon and Somma 2003; Müller and Normann 2005; Possajennikov 2009.
- *Learning dynamics that produce supracompetitive prices.*
  - Trial and error (Huck, Normann and Oechssler 2004) and aspiration-based learning (Dixon 2000).
  - Demand models that omit competitors (Cooper, Homem-de-Mello and Kleywegt 2015; Baek, Farias and Wu 2026; Wu and Zeevi 2026).
  - Correlated experiments (Hansen, Misra and Pai 2021). Light and Wang (2026) show that experimentation design and feedback structure produce conjectural-variations equilibria, and that full price feedback restores Nash.
  - Price imitation, with a free-rider effect (Yang, Gao and Wang 2026).
  - Correlated exploration, algorithmic speed and stability (Lin and Sarıtaç 2025).
  - Spontaneous coupling (Banchio and Mantegazza 2023); Q-learning (Calvano et al. 2020; Klein 2021).
  - Pricing frequency and commitment (Brown and MacKay 2023, 2025).
- *Timescales select equilibria in learning.* In engineering and machine learning, separating learning speeds selects Nash, Stackelberg or consistent-conjectures outcomes (Fiez, Chasnov and Ratliff 2020; Calderone et al. 2023). Chasnov, Ratliff and Burden (2025) show this with human subjects. Extremum-seeking control, in which players probe with sinusoidal perturbations, converges to Nash under the usual separation where adaptation is slow relative to the probing signals (Frihauf, Krstić and Başar 2012).

**What this project adds.** This is based on a literature search that cannot rule out unpublished work.

1. **A measurement identity.** The identity splits the measured payoff of a price experiment into a *reaction* term and a *co-experimentation* term. The reaction term enters through an explicit detection kernel $\theta$, with closed forms for standard test designs. This connects extremum-seeking control with industrial-organisation models of conjectures. It also places the operations literature (co-experimentation and omitted variables) and this project (reaction) in one formula.
2. **New results on the resulting equilibrium.** These include the patience frontier and endogenous leadership, below-Nash outcomes under badly timed tests, closed forms in the covered-market limit, the dependence on the number of firms, and the role of customer inertia during the test window.
3. **An identification strategy.** It uses lead–follow signatures that separate the mechanism from five alternatives (Table 6.1), together with natural experiments that shift timing.
4. **Policy content.** The project quantifies the interdependence that remains once non-public data channels are closed. It gives signed predictions for price-change timing rules and an interpretable benchmark for antitrust: the consistent-conjectures price as the ceiling for testing alone.

**Closest overlaps, to be read in full first:**

- Lin and Sarıtaç (2025), whose second mechanism lets a fast-reacting firm exploit a rival's omitted-price bias.
- Light and Wang (2026), conjectural variations from experimentation.
- Chasnov, Ratliff and Burden (2025), where timescales select the equilibrium.
- Jean-Marie and Tidball (2006), where learned conjectures become consistent.

---

## 4. Model

### 4.1 Environment

There are $n$ firms with prices $p\in[c,\bar p]^n$ and profits $\pi_i(p)=(p_i-c_i)\,q_i(p)$.

- **A1 (smoothness).** $\pi_i$ is $C^2$ and strictly quasi-concave in $p_i$.
- **A2 (strategic complements).** $\partial^2 \pi_i/\partial p_i\partial p_j>0$ for $j\neq i$. Log-supermodularity is enough for monotone best responses.
- **A3 (dominant diagonal).** $|\partial^2\pi_i/\partial p_i^2|>\sum_{j\ne i}\partial^2\pi_i/\partial p_i\partial p_j$, which gives a unique and stable Nash equilibrium.

**Baseline: logit with an outside good** (Anderson, de Palma and Thisse 1992):

$$q_i=\frac{e^{(a-p_i)/\mu}}{\sum_k e^{(a-p_k)/\mu}+e^{a_0/\mu}},\qquad a=2,\ a_0=0,\ c=1,\ \mu=0.25 .$$

These are the Calvano et al. (2020) baseline parameters; Nash price 1.4729 and joint-monopoly price 1.9250 both match. The parameter $\mu$ is the dispersion of idiosyncratic tastes, that is, the degree of product differentiation. It is *not* customer inertia, which is modelled separately in Section 7.3. Logit profit is log-concave in own price, so A1 holds. It is log-supermodular, so A2 holds. Its best-response slopes are below one everywhere, which plays the role of A3. It has a unique Nash equilibrium (Caplin and Nalebuff 1991) and gives closed forms:

- **Best response.** $p_i=c+\mu\big[1+W\big(e^{(a-c-\mu)/\mu}/D_{-i}\big)\big]$, where $W$ is the Lambert W function and $D_{-i}=\sum_{j\ne i}e^{(a-p_j)/\mu}+e^{a_0/\mu}$.
- **Best-response slope.** $\partial BR_i/\partial p_j=q_iq_j/(1-q_i)\in(0,q_i)$. At the symmetric Nash equilibrium, $\beta=q^2/(1-q)=0.420$.
- **Conjectural reaction.** Suppose firm $i$ conjectures that each rival moves by $v$ per unit change in $p_i$. Its first-order condition is $(p_i-c)\big(1-q_i-v\sum_{j\ne i}q_j\big)=\mu$. In the duopoly the slope of this reaction function is
$$R_i'(p_j;v)=\frac{q_j\,[\,q_i-v(1-q_j)\,]}{D_i\,(D_i+q_i)},\qquad D_i=1-q_i-v\,q_j .$$

**Linear benchmark** (Singh–Vives, $q_i=\alpha-bp_i+dp_j$, $b>d>0$). Here $R'(v)=d/(2b-vd)$, and the equilibrium of Section 4.4 has a closed form:
$$v(\theta)=\frac{b-\sqrt{b^2-\theta d^2}}{d},\qquad p=\frac{\alpha+(b-vd)\,c}{2b-d-vd}.$$
This gives fully analytic comparative statics and is the vehicle for closed-form proofs.

### 4.2 Price experiments and what they measure

Firm $i$ posts $p_i(t)=x_i(t)+a_i s_i(t)$. Here $x_i$ is the base price, $a_i$ the test amplitude, and $s_i$ a zero-mean test signal with unit power and spectral density $S_i(\omega)$. The firm judges the test by correlating profit with its own signal:
$$\hat g_i=\frac{1}{a_i}\,\big\langle \pi_i(p(t)),\,s_i(t)\big\rangle .$$
Rivals' prices move for two reasons, because they react to $i$ and because they run tests of their own. Linearising,
$$\Delta p_{-i}(t)=a_i\,(h_{-i}*s_i)(t)+\textstyle\sum_{j\ne i}a_j s_j(t)\,e_j .$$
Here $h_{-i}$ is the rivals' impulse response to $p_i$, with transfer function $H_{-i}(i\omega)$. Its value at zero frequency, $H_{-i}(0)=\rho_{-i}$, is the vector of long-run reaction slopes, including indirect effects among rivals.

**Lemma 1 (measurement identity).** Let $a_i\to 0$ and let the base prices move slowly relative to the test, so that averaging applies. Then
$$\hat g_i\;\to\;\partial_i\pi_i+\sum_{j\ne i} b_{ij}\,\partial_j\pi_i,\qquad b_{ij}=\underbrace{\theta_{ij}\,\rho_{ji}}_{\text{reaction}}+\underbrace{\frac{a_j}{a_i}\frac{\int \mathrm{Re}\,S_{ji}(\omega)\,d\omega}{\int S_i(\omega)\,d\omega}}_{\text{co-experimentation}},$$
$$\theta_{ij}=\frac{\int S_i(\omega)\,\mathrm{Re}\,\big[H_{ji}(i\omega)/H_{ji}(0)\big]\,d\omega}{\int S_i(\omega)\,d\omega}.$$

*Proof sketch.* Take a first-order Taylor expansion of $\pi_i$ along $p(t)$, average its product with $s_i$, and apply Parseval's theorem. The remainder is $O(a_i)$ plus the averaging error; standard extremum-seeking arguments apply (Krstić and Wang 2000; Frihauf, Krstić and Başar 2012). For step tests the spectral formula becomes $\theta_{ij}=\int w_i(t)\,g_j(t)\,dt$. Here $g_j$ is the rival's normalised step response and $w_i$ the weights the tester puts on profit over its evaluation window. ∎

**Detection factors for standard designs.** The rival either adjusts toward its reaction function at rate $\kappa$ or responds after a pure delay $d$.

| Test design | Detection factor $\theta$ |
|---|---|
| Step test, judged after $T$ (the original protocol) | $1-e^{-\kappa T}$ |
| Periodic test at frequency $\omega$, correlation-based evaluation | $\kappa^2/(\kappa^2+\omega^2)$ |
| Periodic test, rival responds after pure delay $d$ | $\cos(\omega d)$ |
| Step test, pure delay $d$ | $\mathbf 1\{T>d\}$ |

In words, $\theta$ is the share of the rival's eventual reaction that the tester *sees* while judging the test. It can be negative. A rival whose response arrives in the "down" half of a periodic test makes increases look worse than they are.

The co-experimentation term is the channel studied by Hansen, Misra and Pai (2021), Light and Wang (2026) and, in its synchronous form, Huck, Normann and Oechssler (2004). It vanishes when tests are mutually orthogonal, for example with distinct frequencies or independent timing. The reaction term does not vanish, and it does not depend on any variable being omitted from the demand model.

### 4.3 Behaviour

**Rival types.**

- (BR) A best-response follower moves toward $BR_j(p_{-j})$ at rate $\kappa_j$.
- (M) A matcher moves one-for-one with the tester. This is imitation, which is not a best response.

**Two learning architectures.**

- **Architecture A (single channel).** $\dot x_i=\eta_i\,\hat g_i$. This is the original rule, "keep the increase if profit rises after the rival's reaction", written in continuous time. The firm responds to rivals only through its own test results. Its response therefore takes at least one test cycle: $\kappa_i T_i\le 1$.
- **Architecture B (two channels).** A fast *reaction channel* moves $x_i$ toward $R_i(p_{-i};v_i)$ at rate $\kappa_i$; this is algorithmic repricing. A slow *learning channel* updates the conjecture, $\dot v_{ij}=\gamma_i(\hat b_{ij}-v_{ij})$. Here $\hat b_{ij}=\langle \Delta p_j,s_i\rangle/a_i$ is the firm's estimate of how much rival $j$ follows its tests, taken from public prices. The conjecture is therefore a measured *followership* coefficient, not a behavioural primitive.

**Firm-level parameters.** The original proposal's "risk-appetite" parameters map into test design:

- willingness to push ↔ amplitude and frequency $(a_i,\omega_i)$;
- patience ↔ evaluation window $T_i$;
- loss tolerance ↔ the threshold at which a test is aborted.

**Link to the original constant-push model (V1).** Linearise the conjectural reaction around the best response:
$$R_i(p_j;v_i)\approx BR_i(p_j)+r_i,\qquad r_i=v_i\,\frac{\partial_j\pi_i}{|\partial_{ii}\pi_i|}.$$
The V1 formulas therefore still hold locally: amplification $r/(1-\beta)$, the spillover $\beta r_1/(1-\beta^2)$ to a firm that never tests, and the stability condition $|\beta|<1$. The difference is that the push $r_i$ is now determined by measured followership rather than assumed.

### 4.4 Equilibrium concept

**Definition (filtered-consistent equilibrium, FCE).** A price vector $p^*$ and conjecture matrix $V^*$ such that:

1. For every $i$, $\;\partial_i\pi_i(p^*)+\sum_{j\ne i}v^*_{ij}\,\partial_j\pi_i(p^*)=0$.
2. For every $i\neq j$, $\;v^*_{ij}=\theta_{ij}\,\rho_{ji}(p^*,V^*)+b^{C}_{ij}$. Here $\rho_{ji}$ is the slope of $j$'s actual reaction: its best-response slope if $j$ is a BR follower, the slope of its conjectural reaction if $j$ is an Architecture-B learner, and 1 if $j$ is a matcher.

**Proposition 1 (rest points).** Under A1–A3 and Lemma 1, the rest points of the averaged dynamics of either architecture are exactly the FCE. With noisy demand and small step sizes, the learning process converges with high probability to a locally asymptotically stable FCE (stochastic-approximation arguments: Benaïm 1999; Borkar 2008).

**Special cases.**

| Detection factors and rival types | FCE coincides with |
|---|---|
| $\Theta=0$ and orthogonal tests | Static Nash |
| $\theta_{12}=1$, firm 2 a BR follower | Stackelberg, firm 1 leading (exactly: the leader's first-order condition is the conjectural one with $v=BR_2'$) |
| $\theta_{12}=\theta_{21}=1$, both Architecture B | Bresnahan's consistent-conjectures equilibrium (CCE) |
| Rival a matcher, $\theta=1$ | Joint monopoly along the diagonal |
| Perfectly correlated simultaneous tests | Toward the joint-profit maximum (cf. Huck, Normann and Oechssler 2004) |

---

## 5. Results so far

All results use the logit baseline unless stated. Code and full output are described in Appendix C.

### 5.1 One learner against a best-response follower

**Proposition 2.** Let firm 2 be a BR follower and firm 1 a learner with detection factor $\theta$. Then $p_1(\theta)$ solves $\partial_1\pi_1+\theta\,BR_2'(p_1)\,\partial_2\pi_1=0$ at $p_2=BR_2(p_1)$. Under the second-order condition, $p_1$ increases in $\theta$. The left side increases in $\theta$ because the follower's best response slopes upward (A2) and the products are substitutes ($\partial_2\pi_1>0$). At $\theta=1$ the solution is the Stackelberg leader price (1.6384, with the follower at 1.5446). At $\theta<0$, prices are below Nash.

The table compares the predicted FCE with simulated test-driven learning. "Step" is the original protocol in continuous time. "Lock-in" is a sinusoidal test judged by correlation. "Delay" is a lock-in test against a rival with a pure response delay. The Nash price is 1.4729.

| Design | Parameter | $\theta$ | Predicted $p_1$ | Simulated $p_1$ |
|---|---|---|---|---|
| Step | $\kappa T=0.1$ | 0.095 | 1.4841 | 1.4839 |
| Step | $\kappa T=0.5$ | 0.393 | 1.5245 | 1.5249 |
| Step | $\kappa T=1$ | 0.632 | 1.5638 | 1.5639 |
| Step | $\kappa T=2$ | 0.865 | 1.6090 | 1.6089 |
| Step | $\kappa T=5$ | 0.993 | 1.6369 | 1.6369 |
| Lock-in | $\kappa/\omega=0.32$ | 0.092 | 1.4837 | 1.4858 |
| Lock-in | $\kappa/\omega=1$ | 0.500 | 1.5412 | 1.5464 |
| Lock-in | $\kappa/\omega=3.2$ | 0.910 | 1.6187 | 1.6229 |
| Delay | $\omega d=\pi/2$ | 0.000 | 1.4729 | 1.4760 |
| Delay | $\omega d=2\pi/3$ | −0.500 | 1.4243 | 1.4262 |
| Delay | $\omega d=\pi$ | −1.000 | 1.3879 | 1.3880 |

The small upward gaps in the lock-in rows are the usual bias of order $a^2$ from a finite test amplitude in extremum seeking.

### 5.2 Two learners

**Proposition 3.** Let both firms be Architecture-B learners with a common $\theta$. A symmetric FCE solves $v=\theta\,R'(v;p(v))$, where $p(v)$ is the symmetric conjectural price. A grid check finds exactly one solution in $[0,0.98]$ for each $\theta$ reported below. A uniqueness proof is part of the agenda.

| $\theta$ | Conjecture $v$ | Price $p$ | Profit per firm | Share of Nash–monopoly gap |
|---|---|---|---|---|
| 0 | 0 | 1.4729 | 0.2229 | 0% |
| 0.25 | 0.104 | 1.5153 | 0.2404 | 9.4% |
| 0.50 | 0.200 | 1.5589 | 0.2574 | 19.0% |
| 0.75 | 0.281 | 1.5985 | 0.2720 | 27.8% |
| 0.90 | 0.322 | 1.6190 | 0.2791 | 32.3% |
| 1 (CCE) | 0.346 | 1.6312 | 0.2832 | 35.0% |

The consistent conjecture (0.346) is *below* the best-response slope at Nash (0.420). Reaction functions flatten as prices rise and the outside good gains share. The CCE profit (0.283) lies between the Stackelberg leader's (0.237) and the follower's (0.295).

**Covered-market limit.** Let the outside share go to zero, for example $\mu\to 0$ with $a-c>0$ fixed. Then $R'(v)=1/(2-v)$ at symmetric prices, which gives closed forms:
$$v(\theta)=1-\sqrt{1-\theta},\qquad \frac{p-c}{p^N-c}=\frac{1}{\sqrt{1-\theta}} .$$
The conjecture-learning map has local contraction factor $(1-\sqrt{1-\theta})/(1+\sqrt{1-\theta})$. Learning therefore slows down critically as $\theta\to 1$. At $\theta=1$, $v=1$ is a double root, and the CCE coincides with the joint-monopoly first-order condition until the outside option binds. Numerically, at $\mu=0.05$, 0.02 and 0.01 the formulas hold to three decimals, and the CCE conjecture is 0.854, 0.950 and 0.977.

**Implication: a correction to the earlier hypothesis H2.** Under one-sided learning, the leader's markup stays at about 2.93 times the Nash markup for $\mu\le 0.05$, so the absolute lift vanishes with $\mu$. Under attenuated two-sided learning ($\theta<1$), the markup is $(1-\theta)^{-1/2}$ times Nash, and the absolute lift also vanishes. Under *fully consistent* two-sided learning it does not vanish: the CCE markup is 6.8, 20 and 44 times Nash at $\mu=0.05$, 0.02 and 0.01. Prices are then bounded only by the outside option.

### 5.3 The patience frontier and endogenous leadership

**Proposition 4.** In Architecture A with step tests, $\kappa_jT_j\le1$ implies $\theta_{ij}\le 1-e^{-T_i/T_j}$. Hence
$$\theta_{12}\,\theta_{21}\;\le\;\max_{r>0}\,(1-e^{-r})(1-e^{-1/r})=(1-e^{-1})^2\approx 0.40 .$$
Two single-channel learners cannot both be consistent.

- **Equal patience.** $\theta\approx0.63$ for each firm, giving $p\approx1.581$, or 24% of the Nash–monopoly gap.
- **Unequal patience.** The outcome is leader–follower, and the *more patient* firm leads.
- **Architecture B escapes the frontier,** because reaction speed no longer depends on test length.

Fast algorithmic repricing on *both* sides is therefore what makes the CCE reachable. This is testable. The model predicts the largest price increase when both firms adopt fast repricing. That is in line with Assad et al. (2024), who find that in German duopoly and triopoly fuel markets margins rise only when all stations adopt algorithmic pricing.

### 5.4 No cycles without extra state

**Proposition 5.** Hold the conjectures fixed. The reaction dynamics $\dot x_i=\kappa_i\,[R_i(x_j;v_i)-x_i]$ then form a planar *cooperative* system: the off-diagonal terms $\kappa_iR_i'$ are positive whenever reactions slope upward. Every bounded trajectory converges to an equilibrium, with no periodic orbits (Hirsch 1985; Smith 1995).

The same holds for the original V1 model. The sawtooth in the original scenario C is therefore an artefact of the switching protocol. Persistent cycles in continuous time need at least one of the following:

- state beyond prices, such as conjecture learning or the profit memory in the original V2;
- delays;
- discrete or switching rules.

Section 7.1 states the open bifurcation questions.

### 5.5 The number of firms

The table shows symmetric logit with $\mu=0.25$. The CCE column gives each firm's conjecture about every rival. The single-leader column has one learner and $n-1$ best-responders playing Nash among themselves.

| $n$ | Nash | CCE price | CCE conjecture $v^*$ | Lift, CCE (% of gap) | Lift, single leader (% of gap) |
|---|---|---|---|---|---|
| 2 | 1.4729 | 1.6312 | 0.346 | 35.0 | 26.2 |
| 3 | 1.3702 | 1.4549 | 0.201 | 13.4 | 3.9 |
| 4 | 1.3315 | 1.3679 | 0.103 | 5.0 | 1.1 |
| 6 | 1.2994 | 1.3113 | 0.039 | 1.4 | 0.2 |
| 8 | 1.2854 | 1.2912 | 0.020 | 0.6 | 0.1 |

The mechanism is a phenomenon of duopoly and triopoly. This matches the direction of Musolff's finding that resetting strategies work in markets with fewer than six serious competitors. It also has a direct merger implication: going from 3 firms to 2 raises the testing-driven lift from 13% to 35% of the gap, without any collusion.

### 5.6 Welfare (duopoly baseline)

Consumer surplus uses the logit inclusive value $\mu\log\big(\sum_k e^{(a-p_k)/\mu}+e^{a_0/\mu}\big)$ (Small and Rosen 1981).

| Outcome | Average price change vs Nash | Consumer surplus | Change in consumer surplus | Change in total surplus |
|---|---|---|---|---|
| Nash | — | 0.715 | — | — |
| Stackelberg (one learner) | +8.1% | 0.609 | −14.8% | −0.020 |
| CCE (two learners) | +10.7% | 0.569 | −20.4% | −0.025 |
| Joint monopoly | +30.7% | 0.327 | −54.3% | −0.159 |

### 5.7 The original turn-based scenarios, reinterpreted

All numbers in the original proposal were reproduced (Appendix B).

- **A: one tester against a best-responder.** This is the FCE with $\theta=1$, which is exactly Stackelberg. Confirmed.
- **B: both test, both revert to their plain best response.** Each firm's reaction channel uses $v=0$, so what it learns as a tester is erased when it reacts. In the FCE, the learned conjecture must govern reactions. With Architecture B the outcome is the CCE (1.631), not Nash.
- **C: the sawtooth.** This comes from the switching protocol (Proposition 5).
- **D: exact matching.** This is a conjecture of $v=1$ against a matcher, giving joint monopoly (1.925). Matching is not a best response; it is imitation (cf. Yang, Gao and Wang 2026).

---

## 6. Hypotheses and predictions

- **H1 (filtered consistency).** Long-run followership coefficients equal true reaction slopes scaled by $\theta$. Prices increase with $\theta$, which rises with the rival's reaction speed relative to the tester's evaluation window, and with the reaction slope.
- **H2 (differentiation, corrected).** With one-sided or attenuated learning, the absolute lift scales with $\mu$ and the relative lift is bounded. With fully consistent two-sided learning, the lift persists as $\mu\to0$ and prices are bounded by the outside option.
- **H3 (leadership by patience; free-riding).**
  - With single-channel learning, the more patient firm leads.
  - The follower earns more than the leader, so testing is a public good. Choosing a test design becomes a game of chicken, or a war of attrition, with delayed first tests.
  - Asymmetric firms: the firm with more to gain, such as the larger or lower-cost firm, should lead.
- **H4 (timing rules).**
  - A mandatory delay between a test and the earliest possible follow lowers $\theta$: to $\cos(\omega d)$ for periodic tests, and to 0 for step tests when $d>T$.
  - Windows that synchronise price increases shift interdependence from the reaction channel to the co-experimentation channel.
- **H5 (number of firms).** Under the CCE the lift falls steeply with the number of firms: 35%, 13% and 5% of the Nash–monopoly gap for $n=2,3,4$.
- **H6 (signatures).** Followers pass through a share of the increase close to their reaction slope, below one-for-one. Increases that are not followed are reversed at a horizon of about $T_i$. There are no punishment phases.
- **H7 (customer inertia).** Evaluation windows that are short relative to customers' adjustment raise prices even when rivals do not react (Section 7.3).

### 6.1 Telling the mechanism apart from its alternatives

| Feature | Testing the waters (FCE) | Tacit collusion or signalling | Edgeworth cycles | Commitment via pricing technology | Co-experimentation or omitted-variable learning | Shared-software coordination |
|---|---|---|---|---|---|---|
| Typical increase | Small and unilateral | Focal, matched by all | Large jump that restarts the cycle | Not required | Synchronised across firms | Synchronised among users of the same software |
| Follow ratio | Partial, close to the reaction slope | About one-for-one | Catch-up, then undercutting | The fast firm reacts by rule | No causal follow | Driven by shared inputs |
| Increase that is not followed | Reversed after the window | Retracted or punished | — | — | — | — |
| Depends on rival reaction lag | Strongly, through $\theta$ | Weakly | Yes | Yes | No | No |
| Survives full price feedback | Yes | Yes | Yes | Yes | No (Light and Wang 2026) | Depends on the data channel |
| Ceiling on price | Average margin at the CCE (reaction channel alone) | Up to joint monopoly | Cycle average | Can exceed full-collusion profit for the fast firm (Brown and MacKay 2025) | Up to monopoly under symmetric exploration (Baek, Farias and Wu 2026) | Tested by conduct tests (Calder-Wang and Kim 2026) |

---

## 7. Theoretical agenda

### 7.1 Convergence, stability and bifurcations

- **Global convergence.**
  - For fixed conjectures, use monotone methods for supermodular games (Milgrom and Roberts 1990; Vives 1990).
  - For conjecture learning, use two-timescale stochastic approximation (Borkar 2008).
  - Give conditions for a unique FCE beyond the numerical evidence.
- **Bifurcations.** The joint system in prices and conjectures is four-dimensional and in general not cooperative. Characterise Hopf bifurcations as the learning-to-reaction ratio $\gamma/\kappa$ rises, and in the delay-differential system that arises with response delays. Test whether the original V2 profit-memory rule produces limit cycles and in what parameter region.
- **Noise and test design.** The signal-to-noise ratio of a test is about $a_i\sqrt{T_i}\,|\hat g_i|/\sigma$. Longer windows raise $\theta$ but slow learning. Derive a single firm's optimal patience, and study whether noisier demand pushes firms toward longer windows and so toward higher $\theta$.

### 7.2 Endogenous test design

Firms choose amplitudes, windows and reaction speeds $(a_i,T_i,\kappa_i)$. Because the follower gains most, the game has a chicken or war-of-attrition structure. The goal is to characterise who leads by size, cost and patience, relating the results to van Damme and Hurkens (2004), and to derive the hazard of the first test.

**Is following rational?** A best-response follower is statically optimal. Refusing to follow would also discourage tests that benefit the follower most. So no incentive constraint is needed to sustain following. This is the sense in which the mechanism is non-collusive.

### 7.3 Customer inertia, modelled properly

Let demand adjust with a lag, $\dot q_i=\lambda\,(q_i^*(p)-q_i)$. A test judged after $T$ then sees only a fraction $\Theta_c=1-e^{-\lambda T}$ of the own-price quantity response, while the margin gain appears at once. With no rival reaction, the symmetric rest point solves $(p-c)(1-q)\,\Theta_c=\mu$. At the baseline:

- $\Theta_c=0.8$ raises prices by 7.0%;
- $\Theta_c=0.6$ raises prices by 17.3%.

This is the correct formal version of the original "customer laziness" intuition. It is distinct from $\mu$, and especially relevant to rentals, where vacant units are filled slowly. The full model combines the two kernels: the rival's reaction filtered through customer adjustment.

### 7.4 Networks and many firms

Fuel stations and apartment buildings compete locally. The plan is to define the FCE on a competition graph, where conjectures live on edges, and to show where lifts concentrate, for example in isolated duopoly clusters. This links the theory to local market definitions used in merger review.

### 7.5 Robustness

- Linear demand, with all propositions in closed form.
- CES and nested logit demand.
- Asymmetric costs and qualities.
- Capacity constraints, important for occupancy in rentals.
- Rental demand built from stocks and flows, with lease expirations and vacancy costs.

---

## 8. Empirical strategy

### 8.1 Measurement

- **Test events.** A unilateral price increase by firm $i$ that:
  - is not explained by a wholesale-cost change within the window;
  - is not part of a market-wide synchronised jump;
  - is small relative to cycle amplitude, which separates it from Edgeworth restarts.
- **Followership.** Rivals' pass-through $\hat\beta_{ji}=\Delta p_j(t,t+H)/\Delta p_i(t)$ and the distribution of response lags, estimated as impulse responses by local projections. This gives $\hat H_j$.
- **Retention.** Whether the tester keeps the increase. The distribution of reversal times identifies the evaluation window $T_i$. The model predicts a discontinuity in reversal hazards at $T_i$, depending on whether the rival has followed.
- **Implied lift.** Combine $\hat\theta_{ij}$, built from $\hat H_j$ and the test design, with $\hat\beta$ and demand estimates. Compute the implied FCE and compare it with observed margins. Average margins above the CCE-implied level point to something beyond the reaction channel: coordination, co-experimentation, or customer-inertia effects (Section 7.3).

### 8.2 Primary setting: German retail fuel and the April 2026 noon rule

- **Data.** The Market Transparency Unit for Fuels (MTS-K) records every station's price changes in real time. Historical data are openly available through Tankerkönig under a CC BY 4.0 licence.
- **Natural experiment.** Since 1 April 2026, stations may raise prices only at 12:00 but may cut them at any time. Early ZEW evidence finds gasoline margins up about 5–6 cents per litre and no significant effect for diesel.
- **What the model predicts.** The rule does two things at once:
  1. Increases are synchronised at noon, which strengthens co-experimentation.
  2. A rival can follow an increase only at the next noon. Effectively $d=24$ hours for increases, so $\theta\to0$ for tests judged within the day.
  Rising margins mean channel 1 dominates on average. Heterogeneity identifies the two channels separately: by local market structure (duopoly versus more stations), by fuel type (gasoline versus diesel), and in the counts of lead–follow sequences versus synchronised co-movement.
- **Controls.** Austria, which has had the rule since 2011 (Obradovits 2014), and France, which has no such rule. The earlier adoption of pricing algorithms studied by Assad et al. (2024) serves as a shock to reaction speed.

### 8.3 Validation setting: Perth (FuelWatch)

- **Data and rules.** Complete daily station-level prices since 2001 are public (data.gov.au, CC BY 3.0 AU). Under the 24-hour rule, stations notify the next day's price by 2 pm and must hold it for 24 hours from 6 am. This imposes $d\ge1$ day.
- **Competing interpretation.** Byrne and de Roos (2019) read BP's price experiments and the three-year transition that began in 2010 as *learning to coordinate*, with experiments communicating collusive intent.
- **Test.** Are follows partial or one-for-one? Are there punishment phases? Are unfollowed experiments reversed at a horizon consistent with $T$? Do margins stay within the FCE range or exceed the CCE ceiling? The FCE provides the non-collusive benchmark that this question needs.

### 8.4 Policy setting: multifamily rental housing

- **Why existing data do not suffice.** Calder-Wang and Kim (2026) use annual Moody's REIS rents and occupancy for 2005–2019. They note that annual data cannot settle how rents respond to rivals' prices. This project needs property-level asking rents at daily or weekly frequency, from listing scrapes or vendor panels. Frequency, coverage and licensing are still to be confirmed.
- **Natural experiments.**
  - Staggered local bans on algorithmic rent-setting, most of them aimed at software that uses non-public competitor data: San Francisco, Philadelphia, Berkeley, Minneapolis (effective March 2026), Jersey City (June 2025), Seattle, Portland, Providence, Hoboken, Santa Ana (April 2026) and King County (October 2025).
  - State laws in New York and California.
  - The DOJ–RealPage proposed final judgment of 24 November 2025.
- **Predictions.** The bans close the non-public-data channel but leave testing with public prices in place. So:
  1. Lead–follow sequences in public asking rents should become *more* frequent after bans, as firms substitute toward testing.
  2. Bans should lower rents less where $\theta$ is high: fast public repricing and few large managers.
  3. Effects should concentrate in submarkets dominated by two or three managers.
  4. The scope of a ban adds variation. Narrow bans on non-public data leave fast public repricing intact. Broad bans on rent-setting algorithms also slow reactions, which lowers $\theta$ and should cut prices through the testing channel as well.
- **Modelling.** Tests apply to the flow of vacant units, and their cost is vacancy days (Sections 7.3 and 7.5).

### 8.5 Laboratory experiment

Subjects set prices in continuous time, following the designs of Friedman and Oprea (2012) and Bigoni et al. (2015). Their rivals are algorithms that best-respond with a randomised reaction rate $\kappa$ or delay $d$. The treatments map to $\theta\approx0$, $0.5$, $\approx1$ and $<0$.

**Predictions.**

- Long-run prices are ordered by $\theta$.
- Delay treatments with $\omega d\approx\pi$ produce prices *below* Nash.
- Human–human markets in which software reacts quickly on each subject's behalf (Architecture B) approach the CCE.

Chasnov, Ratliff and Burden (2025) show that humans interacting with adaptive machines converge to the equilibria that theory predicts, which supports feasibility. This is the cleanest causal test of the timing kernel.

### 8.6 Optional: online marketplaces

Amazon repricers' resetting strategies (Musolff) allow a test of the predicted dependence on the number of competitors, using commercial price histories.

---

## 9. Policy relevance and impact

- **Antitrust.** The project shows how unilateral and lawful conduct based on public prices can raise prices, by a measurable and boundable amount. The CCE gives a benchmark: average margins up to that level can be explained by the reaction channel alone. It also quantifies the harm that remains after remedies on non-public data such as the RealPage judgment and the local bans.
- **Merger review.** Under the CCE, the testing-driven lift rises from 13% to 35% of the Nash–monopoly gap when three firms become two. This effect looks like coordination but needs no collusive mechanism.
- **Rules on price-change timing.** The model gives signed predictions for rules such as Austria's 2011 rule, Germany's 2026 rule and Perth's 24-hour rule. Rules that delay follows relative to test windows lower $\theta$. Rules that synchronise increases raise co-experimentation. The German reform is a live test.
- **Audits of algorithms.** Audits that look for reward-and-punishment schemes (Harrington 2018) miss this mechanism. The relevant audit questions are whether an algorithm judges experiments by total realised profit, and how its evaluation window compares with rivals' reaction lags.
- **Price transparency.** Faster public price feeds raise reaction speeds, which raises $\theta$ and can raise prices. This matches the direction of the margin increases found after mandated price disclosure (Albæk, Møllgaard and Overgaard 1997; Luco 2019, about 9%).

---

## 10. Risks and mitigations

- **Novelty.** Light and Wang (2026), Lin and Sarıtaç (2025) and Chasnov, Ratliff and Burden (2025) are close. *Mitigation:* make the reaction/co-experimentation decomposition, the timing kernel and the empirical signatures the core of the contribution, and read these papers in full first.
- **Identification.** Tests must be separated from cost shocks, and testing from coordination. *Mitigation:* use the signature table, timing shocks with opposite predicted signs, and the laboratory experiment.
- **Data.** Fuel data are open. High-frequency rental data are proprietary. *Mitigation:* fuel and laboratory work do not depend on rental data access.
- **Behavioural realism.** Do firms judge tests by total profit? Supporting evidence: resetting strategies (Musolff), BP's experiments, and routine A/B price testing. The laboratory experiment tests this directly.
- **Fragility.** Outcomes are sensitive near $\theta=1$, where the covered-market CCE is non-hyperbolic. Results will be reported for ranges of $\theta$ rather than for knife-edge points.

---

## 11. Deliverables

1. A theory paper on the FCE, with Propositions 1–5 and their extensions.
2. An empirical paper on the German fuel reform, with Perth as validation.
3. A laboratory experiment on the timing kernel.
4. A rental-housing note, conditional on data access.
5. Open-source code for all simulations and estimators.

---

## References

*Preprints and working papers are marked.*

- Albæk, S., Møllgaard, P., & Overgaard, P. B. (1997). Government-assisted oligopoly coordination? A concrete case. *Journal of Industrial Economics*, 45(4), 429–443.
- Anderson, S. P., de Palma, A., & Thisse, J.-F. (1992). *Discrete Choice Theory of Product Differentiation*. MIT Press.
- Asker, J., Fershtman, C., & Pakes, A. (2022). Artificial intelligence, algorithm design, and pricing. *AEA Papers and Proceedings*, 112, 452–456.
- Assad, S., Clark, R., Ershov, D., & Xu, L. (2024). Algorithmic pricing and competition: Empirical evidence from the German retail gasoline market. *Journal of Political Economy*, 132(3), 723–771.
- Baek, J., Farias, V. F., & Wu, F. (2026). Misspecified estimate-then-optimize leads to supra-competitive prices. arXiv:2605.16064 (preprint).
- Banchio, M., & Mantegazza, G. (2023). Adaptive algorithms and collusion via coupling. *Proceedings of EC 2023*; arXiv:2202.05946.
- Benaïm, M. (1999). Dynamics of stochastic approximation algorithms. *Séminaire de Probabilités XXXIII*, Lecture Notes in Mathematics 1709, 1–68.
- Bichler, M., Durmann, J., & Oberlechner, M. (2025). Online optimization algorithms in repeated price competition: Equilibrium learning and algorithmic collusion. *Manufacturing & Service Operations Management*, doi:10.1287/msom.2024.1389.
- Bigoni, M., Casari, M., Skrzypacz, A., & Spagnolo, G. (2015). Time horizon and cooperation in continuous time. *Econometrica*, 83(2), 587–616.
- Borkar, V. S. (2008). *Stochastic Approximation: A Dynamical Systems Viewpoint*. Cambridge University Press.
- Bowley, A. L. (1924). *The Mathematical Groundwork of Economics*. Clarendon Press.
- Bresnahan, T. F. (1981). Duopoly models with consistent conjectures. *American Economic Review*, 71(5), 934–945.
- Brown, Z. Y., & MacKay, A. (2023). Competition in pricing algorithms. *American Economic Journal: Microeconomics*, 15(2), 109–156.
- Brown, Z. Y., & MacKay, A. (2025). Algorithmic coercion with faster pricing. NBER Working Paper 34070.
- Byrne, D. P., & de Roos, N. (2019). Learning to coordinate: A study in retail gasoline. *American Economic Review*, 109(2), 591–619.
- Byrne, D. P., de Roos, N., Lewis, M. S., Marx, L. M., & Wu, X. (2025). Asymmetric information sharing in oligopoly: A natural experiment in retail gasoline. *Journal of Political Economy*, 133(7).
- Byrne, D. P., Nah, J. S., & Xue, P. (2018). Australia has the world's best petrol price data: FuelWatch and FuelCheck. *Australian Economic Review*, 51(4).
- Cabral, L. M. B. (1995). Conjectural variations as a reduced form. *Economics Letters*, 49(4), 397–402.
- Calder-Wang, S., & Kim, G. H. (2026). Algorithmic pricing in multifamily rentals: Efficiency gains or price coordination? Working paper, February 2026 version.
- Calderone, D. J., Chasnov, B. J., Burden, S. A., & Ratliff, L. J. (2023). Consistent conjectural variations equilibria: Characterization and stability for a class of continuous games. *IEEE Control Systems Letters*; arXiv:2305.11866.
- Calvano, E., Calzolari, G., Denicolò, V., & Pastorello, S. (2020). Artificial intelligence, algorithmic pricing, and collusion. *American Economic Review*, 110(10), 3267–3297.
- Caplin, A., & Nalebuff, B. (1991). Aggregation and imperfect competition: On the existence of equilibrium. *Econometrica*, 59(1), 25–59.
- Chasnov, B. J., Ratliff, L. J., & Burden, S. A. (2025). Human adaptation to adaptive machines converges to game-theoretic equilibria. *Scientific Reports*, 15.
- Cooper, W. L., Homem-de-Mello, T., & Kleywegt, A. J. (2015). Learning and pricing with models that do not explicitly incorporate competition. *Operations Research*, 63(1), 86–103.
- Coughlan, A. T., & Mantrala, M. K. (1994). Dynamic competitive retail pricing behavior with uncertainty and learning. *Managerial and Decision Economics*, 15(1), 3–20.
- Dixon, H. D. (2000). Keeping up with the Joneses: Competition and the evolution of collusion. *Journal of Economic Behavior & Organization*, 43(2), 223–238.
- Dixon, H. D., & Somma, E. (2003). The evolution of consistent conjectures. *Journal of Economic Behavior & Organization*, 51(4), 523–536.
- Dockner, E. J. (1992). A dynamic theory of conjectural variations. *Journal of Industrial Economics*, 40(4), 377–395.
- Dowrick, S. (1986). von Stackelberg and Cournot duopoly: Choosing roles. *RAND Journal of Economics*, 17(2), 251–260.
- Driskill, R. A., & McCafferty, S. (1989). Dynamic duopoly with adjustment costs: A differential game approach. *Journal of Economic Theory*, 49(2), 324–338.
- Fiez, T., Chasnov, B., & Ratliff, L. (2020). Implicit learning dynamics in Stackelberg games: Equilibria characterization, convergence analysis, and empirical study. *Proceedings of ICML 2020*, PMLR 119.
- Figuières, C., Jean-Marie, A., Quérou, N., & Tidball, M. (2004). *Theory of Conjectural Variations*. World Scientific.
- Friedman, D., & Oprea, R. (2012). A continuous dilemma. *American Economic Review*, 102(1), 337–363.
- Friedman, J. W., & Mezzetti, C. (2002). Bounded rationality, dynamic oligopoly, and conjectural variations. *Journal of Economic Behavior & Organization*, 49(3), 287–306.
- Frihauf, P., Krstić, M., & Başar, T. (2012). Nash equilibrium seeking in noncooperative games. *IEEE Transactions on Automatic Control*, 57(5), 1192–1207.
- Gal-Or, E. (1985). First mover and second mover advantages. *International Economic Review*, 26(3), 649–653.
- Hamilton, J. H., & Slutsky, S. M. (1990). Endogenous timing in duopoly games: Stackelberg or Cournot equilibria. *Games and Economic Behavior*, 2(1), 29–46.
- Hansen, K. T., Misra, K., & Pai, M. M. (2021). Frontiers: Algorithmic collusion: Supra-competitive prices via independent algorithms. *Marketing Science*, 40(1), 1–12.
- Harrington, J. E. (2018). Developing competition law for collusion by autonomous artificial agents. *Journal of Competition Law & Economics*, 14(3), 331–363.
- Hirsch, M. W. (1985). Systems of differential equations that are competitive or cooperative II: Convergence almost everywhere. *SIAM Journal on Mathematical Analysis*, 16(3), 423–439.
- Huck, S., Normann, H.-T., & Oechssler, J. (2004). Through trial and error to collusion. *International Economic Review*, 45(1), 205–224.
- Jean-Marie, A., & Tidball, M. (2006). Adapting behaviors through a learning process. *Journal of Economic Behavior & Organization*, 60(3), 399–422.
- Klein, T. (2021). Autonomous algorithmic collusion: Q-learning under sequential pricing. *RAND Journal of Economics*, 52(3), 538–558.
- Krstić, M., & Wang, H.-H. (2000). Stability of extremum seeking feedback for general nonlinear dynamic systems. *Automatica*, 36(4), 595–601.
- Light, B., & Wang, W. (2026). Conjectural variations in competitive dynamic pricing: A learning foundation via experimentation design and feedback structure. arXiv:2602.12888 (preprint; v2, May 2026).
- Lin, M., & Sarıtaç, Ö. (2025). Competition in pricing algorithms: Stability, exploration, and supracompetitive outcomes. SSRN 5958355 (working paper; EC 2026).
- Loots, T., & den Boer, A. V. (2023). Data-driven collusion and competition in a pricing duopoly with multinomial logit demand. *Production and Operations Management*, 32(4), 1169–1186.
- Luco, F. (2019). Who benefits from information disclosure? The case of retail gasoline. *American Economic Journal: Microeconomics*, 11(2), 277–305.
- Maskin, E., & Tirole, J. (1988). A theory of dynamic oligopoly, II: Price competition, kinked demand curves, and Edgeworth cycles. *Econometrica*, 56(3), 571–599.
- Milgrom, P., & Roberts, J. (1990). Rationalizability, learning, and equilibrium in games with strategic complementarities. *Econometrica*, 58(6), 1255–1277.
- Müller, W., & Normann, H.-T. (2005). Conjectural variations and evolutionary stability: A rationale for consistency. *Journal of Institutional and Theoretical Economics*, 161(3), 491–502.
- Musolff, L. Algorithmic pricing, price wars, and tacit collusion: Evidence from e-commerce. *Management Science*, doi:10.1287/mnsc.2022.02462.
- Obradovits, M. (2014). Austrian-style gasoline price regulation: How it may backfire. *International Journal of Industrial Organization*, 32, 33–45.
- Perry, M. K. (1982). Oligopoly and consistent conjectural variations. *Bell Journal of Economics*, 13(1), 197–205.
- Possajennikov, A. (2009). The evolutionary stability of constant consistent conjectures. *Journal of Economic Behavior & Organization*, 72(1), 21–29.
- Seaton, J. S., & Waterson, M. (2013). Identifying and characterising price leadership in British supermarkets. *International Journal of Industrial Organization*, 31(5), 392–403.
- Small, K. A., & Rosen, H. S. (1981). Applied welfare economics with discrete choice models. *Econometrica*, 49(1), 105–130.
- Smith, H. L. (1995). *Monotone Dynamical Systems*. American Mathematical Society.
- U.S. Department of Justice (2025). *United States et al. v. RealPage, Inc. et al.*: Proposed Final Judgment as to RealPage and Competitive Impact Statement (filed 24 November 2025; *Federal Register*, 5 December 2025).
- van Damme, E., & Hurkens, S. (2004). Endogenous price leadership. *Games and Economic Behavior*, 47(2), 404–420.
- Vives, X. (1990). Nash equilibrium with strategic complementarities. *Journal of Mathematical Economics*, 19(3), 305–321.
- Wang, Z. (2009). (Mixed) strategy in oligopoly pricing: Evidence from gasoline price cycles before and under a timing regulation. *Journal of Political Economy*, 117(6), 987–1030.
- Wu, Y., & Zeevi, A. (2026). Oblivious learning and collusive pricing (also circulated as "Should demand models incorporate competitor prices? Oblivious learning and algorithmic collusion"). arXiv:2606.05363 (preprint).
- Yang, Z., Gao, P., & Wang, Z. (2026). Driven to collusion: Competitive pricing under independent demand model and price imitation. SSRN 6197578 (working paper; preliminary version at WINE 2026).
- ZEW (2026). Predictable prices, higher margins? Early evidence on Germany's 12 o'clock fuel regulation. ZEW–DICE analysis, April 2026.

*To verify before submission:*

- Page ranges recalled rather than checked in this revision: Albæk et al. 1997; Cabral 1995; Dowrick 1986; Driskill and McCafferty 1989; Hamilton and Slutsky 1990; Harrington 2018; Possajennikov 2009; Wang 2009.
- Volume details still to add: Musolff; Calderone et al. 2023.
- The authors of the ZEW–DICE report.

---

## Appendix A. Literature audit: closest works and how this project differs

| Work | Mechanism | Overlap | Difference |
|---|---|---|---|
| Light and Wang (2026) | Sellers run price experiments and fit linear demand. Correlated experiments with unobserved rivals bias demand estimates and produce conjectural-variations equilibria. Full feedback gives Nash. | High: a learning foundation for conjectural variations from experimentation | No reaction functions; conjectures come from omitted-variable bias. Here conjectures come from real reactions, survive full feedback and depend on timing. |
| Lin and Sarıtaç (2025) | Three non-collusive mechanisms: correlated exploration or common shocks; asymmetric information and algorithmic speed, which let a fast firm exploit a rival's omitted-price bias; and a stability-related mechanism | High on speed | Their speed mechanism works through misspecification. Here the effect is correct inference through the detection kernel, with the patience frontier, below-Nash outcomes and empirical signatures. Read in full first. |
| Chasnov, Ratliff and Burden (2025); Calderone et al. (2023); Fiez et al. (2020) | Machine learning algorithms and timescale separation select Nash, Stackelberg or consistent conjectures, including with human subjects | Medium-high on concept | Engineering setting with quadratic games. Here: pricing games, a kernel for test design, market data and policy. Supports the laboratory design. |
| Jean-Marie and Tidball (2006); Friedman and Mezzetti (2002) | Agents learn conjectures from observed reactions; consistency emerges | Medium-high on end point | No experiment design, timing kernel or empirical strategy |
| Huck, Normann and Oechssler (2004); Dixon (2000) | Trial-and-error or aspiration learning reaches the joint-profit maximum | Medium | Simultaneous moves, which is the co-experimentation channel. Here the channel is reaction. |
| Hansen, Misra and Pai (2021); Cooper et al. (2015); Baek, Farias and Wu (2026); Wu and Zeevi (2026) | Misspecified or oblivious demand learning with correlated or clustered exploration | Medium | All belong to the co-experimentation and omitted-variable term of Lemma 1 |
| Yang, Gao and Wang (2026) | Imitation leads firms to underestimate price sensitivity and pushes prices toward collusion, with a free-rider effect | Medium (scenario D, H3) | Imitation is the matcher type in the FCE. Here the focus is best-response reactions. |
| Brown and MacKay (2023, 2025) | Pricing frequency and commitment raise prices in equilibrium; faster pricing lets an algorithmic firm coerce a myopic rival | Medium on predictions | Equilibrium commitment rather than learning from tests. Their adoption shift is immediate; here prices move gradually, with test events. |
| Banchio and Mantegazza (2023) | Spontaneous coupling of learning algorithms' estimates | Low-medium | Coupling of value estimates rather than reaction to tests |
| Byrne and de Roos (2019) | BP's price experiments create focal points: *learning to coordinate* | Empirical overlap | Competing interpretation. The FCE gives the non-collusive benchmark needed to test theirs. |
| Musolff (*Management Science*) | Resetting strategies raise prices hoping rivals follow, effective with fewer than six serious competitors | Empirical support | Gives a theory of when resets work: timing and number of competitors |
| Calder-Wang and Kim (2026) | Rental algorithm adoption; conduct tests suggest coordination among users of the same software | Policy setting | Annual REIS data cannot resolve test–follow sequences; this project needs high-frequency data and uses the bans |
| Coughlan and Mantrala (1994) | Bayesian updating of conjectures in alternating-move retail pricing | Medium-low | No experiment design or timing kernel |
| Frihauf, Krstić and Başar (2012) | Extremum seeking converges to Nash when adaptation is slow relative to probing | Method | This project studies the opposite regime, where rivals adapt within the probe, and its economic consequences |

---

## Appendix B. Revision notes

**Main changes.**

1. **The core mechanism is now formalised as a measurement identity (Lemma 1).** This places the project relative to the operations literature on experimentation (co-experimentation) and isolates the reaction channel.
2. **The constant-push model V1 has been replaced by micro-founded learning architectures.** V1 is retained as their linearisation: the push $r_i$ is now determined by measured followership.
3. **A new equilibrium concept, the FCE,** nests Nash, Stackelberg, the CCE and monopoly, with a timing kernel in closed form.
4. **New results:**
   - simulation checks of the timing kernel;
   - closed forms in the covered-market limit;
   - the patience frontier;
   - no cycles in planar reaction dynamics;
   - dependence on the number of firms;
   - welfare;
   - customer inertia.
5. **Corrections to the original:**
   - $\mu$ in logit is taste dispersion, not inertia; inertia is now modelled explicitly.
   - H2 fails under fully consistent two-sided learning.
   - Scenario B's near-Nash outcome comes from the rule that firms revert to plain best responses.
   - Byrne and de Roos (2019) interpret their experiments as collusive coordination, so Perth is a contested case rather than a clean validation.
   - Calder-Wang and Kim use *annual* REIS data, which cannot identify test–follow sequences.
6. **The empirical design has been rebuilt** around timing shocks (Germany 2026, Perth), the rental bans and settlement, and a laboratory experiment.
7. **Figure links have been removed;** tables computed for this version replace them. The original figures for scenarios A–D remain valid.

**Check of the original numbers.** All reproduced:

| Original claim | Recomputed |
|---|---|
| Nash price 1.473, profit 0.223 | 1.4729, 0.2229 |
| Joint monopoly 1.925, profit 0.338 | 1.9250, 0.3375 |
| Stackelberg 1.638 / 1.545 | 1.6384 / 1.5446 (leader profit 0.2372, follower 0.2946) |
| Best-response slope 0.11 / 0.22 / 0.42 / 0.50 / 0.50 for $\mu$ = 1 / 0.5 / 0.25 / 0.1 / 0.05 | 0.115 / 0.224 / 0.420 / 0.500 / 0.500 |
| Best single-test gain +0.08% / +0.6% / +6.4% / +27% / +28% | +0.077% / +0.63% / +6.42% / +26.8% / +27.8% |
| Leader's markup relative to Nash: 1.03× ($\mu=1$) to 2.9× ($\mu\le0.05$) | 1.034× to 2.935× (constant for $\mu\le0.05$) |
| Calvano et al. (2020) baseline parameters | Confirmed: $a=2$, $a_0=0$, $c=1$, $\mu=0.25$, Nash 1.4729, monopoly 1.9250 |

The best single test equals the Stackelberg gain, because the optimal one-shot test moves the tester to the leader's price.

---

## Appendix C. Computational details

- **Parameters.** Logit with $a=2$, $a_0=0$, $c=1$; $\mu=0.25$ unless stated.
- **Solution methods.**
  - Best responses use the Lambert W closed form in Section 4.1.
  - Conjectural and consistent equilibria solve the first-order conditions by bracketing root-finding.
  - Rivals' reaction slopes are computed by central finite differences of the rivals' joint conjectural-reaction fixed point.
- **Step-test simulation.** Alternating up and down tests of size $10^{-3}$, 4,000 tests. The rival moves toward its best response at rate $\kappa$. A test is judged after $T$.
- **Lock-in simulation.** Sinusoidal test with $\omega=2\pi$ and amplitude 0.02. Profit is high-pass filtered and demodulated, with gain $\eta=0.05$, horizon 2,500 and step 0.004. The rival has a first-order lag or a pure delay.
- **Scripts.** `ttw_benchmarks.py` computes the equilibria, welfare, the $n$-firm results and the checks of the original numbers. `ttw_dynamics.py` runs the dynamic simulations and the covered-market check; its defaults reproduce the reported numbers. A larger gain ($\eta=0.4$ with amplitude 0.01) makes the lock-in scheme numerically unstable for intermediate $\kappa/\omega$.
