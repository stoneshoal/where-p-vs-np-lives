# Where P vs NP Lives: A Small Theory with Proofs

Nov 23, 2026 · Charles Fago

## Scope

This document does not resolve P vs NP, and nothing here claims to. It proves six theorems that together fence the problem in: what is known to be true, what any proof must look like, and where every known technique runs out.

**The theory in one paragraph:** P is strictly smaller than EXP, so at least one of the two steps P ⊆ NP ⊆ EXP must be strict. If P = NP, then solving and searching collapse into the same thing. Proving P ≠ NP by simulation and diagonalization alone is impossible. Most functions are provably hard for circuits, yet nobody can name one inside NP. Hardness can be proved for restricted models, which shows the method works and also where it stops.

Every theorem below is a known result with a full proof, written out so each step can be checked. Section 8 marks clearly what is conjecture.

## 1. Definitions

Inputs are binary strings; |x| is the length of x. Machines are multitape Turing machines.

- **TIME(t(n))**: languages decided by a deterministic machine in O(t(n)) steps.
- **P** = the union of TIME(n^k) over all k. **EXP** = the union of TIME(2^(n^k)) over all k.
- **NP**: L is in NP if there is a polynomial p and a polynomial-time machine V (the verifier) such that x ∈ L exactly when some certificate y with |y| ≤ p(|x|) makes V(x, y) accept.
- **Reduction**: A ≤p B if a polynomial-time function f has x ∈ A ⇔ f(x) ∈ B.
- **NP-complete**: B is in NP and every A in NP has A ≤p B. By the Cook–Levin theorem (used here, not reproved), SAT is NP-complete.
- **Circuit**: a directed acyclic graph of AND, OR and NOT gates (fan-in at most 2) over inputs x1…xn. Its size is the number of gates.
- **P/poly**: languages decided by a family of circuits C1, C2, … where Cn handles length-n inputs and has size polynomial in n.

Two facts used throughout: P is closed under composition, and if B ∈ P and A ≤p B then A ∈ P. So if one NP-complete problem is in P, then P = NP.

## 2. Theorem 1: P ⊆ NP ⊆ EXP

**Proof that P ⊆ NP.** Take L in P, decided by machine M in polynomial time. Let the verifier be V(x, y) = M(x), ignoring y, with p(n) = 0. The empty certificate works for every x in L, and no certificate works for x outside L. So L is in NP.

**Proof that NP ⊆ EXP.** Take L in NP with verifier V running in time q(n) and certificate bound p(n), both polynomials. On input x of length n, try every string y with |y| ≤ p(n) and accept if V(x, y) accepts for any of them. There are fewer than 2^(p(n)+1) such strings, and each check takes q(n + p(n)) steps. The total running time is

```math
2^{p(n)+1} \cdot q\bigl(n + p(n)\bigr) \le 2^{n^k}
```

for some fixed k and all large n, because the left side is 2 raised to a polynomial. This brute-force search decides L exactly, so L is in EXP. ∎

## 3. Theorem 2: P ≠ EXP, so one inclusion is strict

**Theorem.** P is strictly contained in EXP.

**Tools.** (a) A universal machine U can simulate t steps of any machine M in at most c_M · t · log t steps, where c_M depends only on M. (b) Fix an encoding where every string x names some machine M_x, and every machine is named by infinitely many strings (pad codes with ignored trailing bits). (c) The function 2^(2n) can be computed in O(2^(2n)) time, so a machine can run a clock for that many steps.

**Proof.** Define machine D. On input x of length n:

1. Start a clock that stops D after 2^(2n) of its own steps.
2. Use U to simulate M_x on input x.
3. If the simulation finishes and M_x accepts, reject. In every other case, including a clock timeout, accept.

D always halts within O(2^(2n)) steps, so L(D) is in EXP.

Suppose, for contradiction, that L(D) is in P, decided by some machine M running in time at most a · n^k. Simulating M on an input of length n costs at most c_M · a n^k · log(a n^k) steps, which is below 2^(2n) once n is large. By (b), M has a code x of that length. On this x, D's simulation finishes before the clock, so D(x) is the opposite of M(x). That contradicts M deciding L(D). So L(D) is in EXP but not in P. ∎

**Corollary.** P ≠ NP or NP ≠ EXP, and possibly both.

**Proof.** By Theorem 1, P ⊆ NP ⊆ EXP. If both inclusions were equalities, P would equal EXP, contradicting Theorem 2. ∎

This is the strongest unconditional statement in the doc: we know a separation exists somewhere on the chain, but not which link breaks.

## 4. Theorem 3: If P = NP, finding is as easy as checking

**Theorem.** If SAT is in P, then there is a polynomial-time algorithm that, given a satisfiable formula φ, outputs a satisfying assignment.

**Proof.** Let A decide SAT in polynomial time. Given φ over variables x1…xn, first run A(φ). If it rejects, there is nothing to find. Otherwise, for i = 1 to n:

1. Form φ' by substituting xi = 1 into the current formula.
2. If A(φ') accepts, keep xi = 1 and continue with φ'.
3. Otherwise set xi = 0 and continue with the formula after substituting xi = 0.

Invariant: the current formula is satisfiable. It holds at the start. At step i, if φ' is unsatisfiable, then every satisfying assignment of the current formula has xi = 0, so substituting 0 keeps it satisfiable. After n steps no variables remain and the formula is true, so the chosen values satisfy φ. The algorithm makes n + 1 calls to A on formulas no longer than φ, so it runs in polynomial time. ∎

**Corollary.** If P = NP, then for every NP language with verifier V, a valid certificate can be found in polynomial time whenever one exists.

**Proof.** The Cook–Levin reduction turns (V, x) into a formula whose variables include the bits of the certificate y. Any satisfying assignment, read on those variables, is a certificate that V accepts. Apply Theorem 3. ∎

So P = NP would not just answer yes/no questions fast. It would make finding proofs, schedules and keys as cheap as checking them, which is why most researchers expect P ≠ NP.

## 5. Theorem 4: Diagonalization alone cannot settle it

An oracle machine M^O may ask "is q in O?" and get the answer in one step. P^O and NP^O are P and NP for such machines. The proof of Theorem 2 still works with any oracle attached, so it "relativizes". Baker, Gill and Solovay (1975) showed that no relativizing proof can decide P vs NP.

**Theorem.** (a) There is an oracle A with P^A = NP^A. (b) There is an oracle B with P^B ≠ NP^B.

**Proof of (a).** Let A = TQBF, the set of true quantified Boolean formulas, which is PSPACE-complete. Then:

- NP^A ⊆ PSPACE. Try the nondeterministic branches one at a time, reusing space. Each branch runs in polynomial time and asks queries of polynomial length, and each query to TQBF can be answered in polynomial space.
- PSPACE ⊆ P^A. Reduce the input to a TQBF instance in polynomial time and ask the oracle once.

So NP^A ⊆ PSPACE ⊆ P^A ⊆ NP^A, and all are equal. ∎

**Proof of (b).** For any oracle B let L_B = {1^n : B contains a string of length n}. L_B is in NP^B: guess a string of length n and query it. We build B so that no polynomial-time oracle machine decides L_B.

List clocked oracle machines M1, M2, …, where Mi halts within n^i steps. List each machine infinitely often with growing clocks, so every polynomial-time oracle machine is matched by some Mi on all large inputs. Build B in stages, starting from nothing decided.

Stage i: pick n larger than the length of any string queried or placed in earlier stages, and large enough that n^i < 2^n. Run Mi on 1^n. Answer a query by B's decided value if it has one; otherwise answer "no" and record that string as outside B.

- Mi makes at most n^i < 2^n queries, so some string s of length n was never queried.
- If Mi accepted, put no length-n string into B. Then 1^n is not in L_B, and Mi is wrong.
- If Mi rejected, put s into B. Mi never asked about s, so its run is unchanged, but now 1^n is in L_B, and Mi is wrong again.

Later stages only touch longer strings, so they never change an earlier run. Every polynomial-time machine fails on some input, so L_B is not in P^B. ∎

**Consequence.** If a proof of P ≠ NP worked unchanged with any oracle attached, it would prove P^A ≠ NP^A, which is false. If a proof of P = NP relativized, it would prove P^B = NP^B, also false. A resolution must use something about real computation that oracles destroy.

## 6. Theorem 5: Hard functions are everywhere, but we can't point to one

**Theorem (Shannon, 1949).** For every n ≥ 10, some Boolean function on n inputs needs circuits of more than 2^n / (10n) gates. In fact almost all of them do.

**Proof.** Count circuits with s gates. Each gate picks a type (AND, OR or NOT: 3 choices) and two inputs from the n variables and s gates. One gate is the output. So the number of circuits is at most

```math
s \cdot \bigl(3(n+s)^2\bigr)^{s}
```

Take s = 2^n / (10n). For n ≥ 10 we have 2^n ≥ 10n², so s ≥ n and n + s ≤ 2s. The count is then at most s · (12s²)^s. Since log₂ s < n − 6 for n ≥ 10, its base-2 logarithm is below

```math
n + s\,(\log_2 12 + 2n - 12) < n + 2ns = n + \tfrac{2^n}{5}
```

There are 2^(2^n) Boolean functions on n inputs. Each circuit computes one function, so at most 2^(n + 2^n/5) functions have circuits this small. That is a fraction below 2^(n − 4·2^n/5) of all functions, which goes to 0. ∎

**Lemma (P ⊆ P/poly), proof sketch.** A machine running in time t(n) has a computation table with t rows and t columns. Each cell depends on the three cells above it through one fixed finite rule. A constant-size circuit computes that rule, so the whole table takes O(t²) gates, which is polynomial when t is.

**Corollary.** If SAT has no circuits of polynomial size, then P ≠ NP.

**Proof.** If P = NP, SAT is in P, so by the lemma it is in P/poly. ∎

**The gap.** Counting proves hard functions exist without naming one. For SAT, or any explicit function in NP, the best known lower bounds for general circuits are only a small constant times n. The distance from that to "superpolynomial" is the whole problem.

## 7. Theorem 6: A real lower bound in a restricted model

A DNF is an OR of terms, and each term is an AND of literals (variables or their negations). PARITY(x1…xn) is 1 exactly when an odd number of inputs are 1.

**Theorem.** Every DNF computing PARITY on n variables has at least 2^(n−1) terms. This is tight.

**Proof.** Drop any term that is never true, since it contributes nothing. Every remaining term T must satisfy: whenever T is true, PARITY is 1.

Suppose T does not mention some variable xj. Pick an input that makes T true, then flip xj. T is still true, because it doesn't depend on xj. But PARITY has flipped to 0, a contradiction. So every term mentions all n variables, and is therefore true on exactly one input.

PARITY equals 1 on exactly 2^(n−1) inputs, and each term covers only one of them. So at least 2^(n−1) terms are needed. Writing one full term per odd-weight input meets the bound. ∎

**Why it matters.** This is a genuine exponential lower bound, but for depth-2 formulas only. Håstad's switching lemma (1986) extends it to every constant depth: PARITY needs exponential size in AC⁰ (stated here, not proved). Polynomial-size circuits of unbounded depth are still out of reach.

The proof above also shows the problem Razborov and Rudich identified (1994). It uses a property ("every small restriction leaves the function non-constant") that is easy to check and that most random functions share. Such "natural" arguments cannot prove strong circuit lower bounds if secure pseudorandom functions exist, which cryptographers widely believe.

## 8. The open part: conjectures, not theorems

Everything above is proved. Everything in this section is not.

**Conjecture A (P ≠ NP).** SAT has no polynomial-time algorithm.

**Conjecture B (NP ⊄ P/poly).** SAT has no polynomial-size circuits. By Theorem 5's corollary, B implies A, and B is the form most lower-bound research aims at.

**What a proof must do, from Theorems 4 to 6:**

1. Not relativize. It must use the internal structure of computation, not just simulation.
2. Not be "natural". It must avoid simple, easy-to-check properties shared by most random functions.
3. Get past linear lower bounds for unrestricted circuits, which no known method does.

**My proposed line of attack (a research program, not a result):**

1. Use the algorithms-to-lower-bounds route. Williams (2011) turned a slightly faster-than-brute-force SAT algorithm for ACC⁰ circuits into a proof that NEXP has no polynomial-size ACC⁰ circuits. That argument gets past barriers 1 and 2.
2. Push it to larger circuit classes by finding faster SAT algorithms for them. Each such algorithm buys a new lower bound.
3. Check every step in a proof assistant such as Lean, since past claimed proofs failed on subtle gaps.

**Recent news to watch.** In October 2026 OpenAI and Anthropic each claimed to have refuted the Exponential Time Hypothesis using AI systems (The Star). ETH says 3-SAT needs time 2^(εn) for some ε > 0. Refuting it would not prove P = NP, since subexponential is still far from polynomial. But it weakens the evidence for Conjecture A, and a faster SAT algorithm is exactly the input step 1 of the program needs. As of December 22, 2026, both proofs have passed machine checks in Lean, but those checks do not by themselves confirm that the formal statements match the papers. An open review led by Russell Impagliazzo, Ramamohan Paturi and Ryan Williams had published no verdict as of mid-November, and I have found none since. Quanta Magazine (Dec 21, 2026) treats the refutation as established, without describing how it was verified.

## Sources

- Baker, Gill, Solovay, "Relativizations of the P =? NP question", SIAM J. Computing (1975)
- Shannon, "The synthesis of two-terminal switching circuits", Bell System Technical Journal (1949)
- Håstad, "Almost optimal lower bounds for small depth circuits", STOC (1986)
- Razborov, Rudich, "Natural proofs", STOC (1994)
- Williams, "Non-uniform ACC circuit lower bounds", CCC (2011)
- How AI just blew up a key tenet of computer science, The Star, Nov 9, 2026
- Two AI Labs Say They Broke a 27-Year-Old Computer Science Hypothesis, mean.ceo, updated Nov 15, 2026
- Klarreich, "Disproof of a Flagship Hypothesis Leaves Computer Scientists Reeling", Quanta Magazine, Dec 21, 2026
