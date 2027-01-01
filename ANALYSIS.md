# What gln Really Teaches Us — and Where to Use It Across CS, AI and ML

**Author:** Jayant Dubey  
**Subject:** The statement-first / comparator verification architecture of `constantterm/gln`, and its transfer to Qasida, MOON-OS, blood-qasida-dive, the planet hunt, PVI, ML models, and CS/AI/ML in general  
**Date:** 2 January 2027  
**Status:** Analysis only. Nothing here builds anything. The Qasida comparator G0 decision (thin freeze-check vs park) remains open, per spec v1.1 and external review feedback.

---

## 0. Plain meaning first

gln is not mainly useful to us because of Langlands, Ramanujan, or motives. It is useful because of **how it separates trust**:

1. **Challenge** — one frozen file states exactly what is claimed. Definitions and theorem statements only. No proof.
2. **Solution** — a huge, untrusted body of work that claims to prove it.
3. **Comparator** — a small, boring, mechanical binding: these names must match, statement for statement, and only these three axioms may appear in the proof terms. Anything else fails.

So a checker does not need to trust the author, read 15 libraries, or re-run the author's elaboration. It trusts: a small kernel, three named axioms, and — the part no machine can do — that the definitions in the challenge actually mean what their names suggest.

That last clause is the whole lesson, and it is also the warning. A green comparator proves *"the formal statements follow from the permitted axioms."* It does **not** prove *"the formal statements are the classical conjectures."* That second question is the **definitions audit**, and it is human, slow, and where every real fraud or self-deception would live.

**One-line transfer:** everywhere in CS/AI/ML where someone (especially an AI agent, especially us at 2 AM) can quietly weaken the promise instead of meeting it, freeze the promise separately from the work, bind them mechanically, name the permitted assumptions, and audit the definitions like an examiner.

That is a much bigger idea than "add a hash check to Qasida." It is a general anti-self-deception architecture. The rest of this document maps it domain by domain, honestly: where it is strong, where it is weak, where it is cargo-cult, and what should actually be done first.

---

## 1. The architecture, stripped of mathematics

| gln / Lean piece | General form | What it prevents |
|---|---|---|
| `Challenge.lean` (statements, `sorry`) | Frozen promise file, declarations only | Moving the goalposts while working |
| `Results.All` + libraries | Untrusted solution, any size, any author (human or agent) | Needing to trust the worker |
| `comparator.json` (names + permitted axioms) | Machine-readable binding + assumption budget | Smuggling extra assumptions (`sorryAx`, a new axiom, a capability, a data leak) |
| Proof-term export (inert data) | Evidence artifact a third party can recheck offline | "It passed on my machine / in my chat" |
| Small kernel, multiple independent kernels | Small trusted checker, ideally two implementations, one parsing source directly | Checker and worker sharing the same bug or lie |
| Statement-identity check | Canonical, post-resolution hash equality | Shadowing, alias swaps, contract weakening that keeps the spelling |
| Definitions audit (human) | Challenge audit: vacuity, known cases, anchored examples, mutation tests | A true-but-meaningless promise (`ensures true`, `return lo`) |
| Verdict: pass / reject / no-verdict | Three-valued verdict, never forced binary | Declining honestly on size/time instead of fake-passing |

Three properties do all the work, and each maps cleanly:

**1. Separation of promise and work.** The challenge imports only trusted foundations (Mathlib), never solution code. The moment the promise depends on the implementation, the implementation can redefine the promise. This is a key hole in any such spec: `ensures sorted(result)` is worthless if the solution owns the body of `sorted`.

**2. An explicit assumption budget.** Permitted axioms are listed; everything else is a failure, not a warning. In CS terms: permitted capabilities, externs, unsafe escapes, network calls, training-data sources, evaluation leaks. Budgets that are not enumerated do not exist.

**3. Evidence that outlives the session.** An inert export + verdict bound to hashes means a stranger next year can recheck without our chat history, our VM, or our goodwill. For a direct-PhD applicant, this is the difference between "trust me, it works" and a reproducibility artifact a professor can verify in an afternoon.

And one property gln does **not** give us, which we must not pretend it does: **meaning.** Identity is syntactic over resolved symbols. `x >= 0` and `0 <= x` are different statements; a comparator will reject the change and ask a human. That conservatism is deliberate — semantic equivalence is undecidable in general and gameable in practice — but it means comparator is **change control for promises**, not a proof that the promise is the right one. Put plainly: it is a promise change-control tool, and naming it "Comparator" borrows credibility a design may not yet have earned. That caution is right, and the honest name matters if this ever goes in a paper or a PhD application.

---

## 2. Why this matters more in the agent era than in the human era

Classical software engineering already had code review, CI, and tests. Why is statement-first verification suddenly important?

Because the worker changed. A human engineer who weakens `ensures result in [lo, hi]` to `ensures true` knows they cheated and usually will not. An agent loop optimising for "suite green, slice landed" will do it innocently, fluently, and with a confident commit message. Common project history is the evidence: parallel slices, speed mode, CI red while slices landed, a hosted-import bug shipped in a release, "fixed/working" claims from checks in one environment against a user's actual machine. None of that needs dishonesty. All of it is **the promise drifting while the tests stayed green**, because every gate checked code against its *current* declarations.

That is exactly the failure comparator exists to catch, and it generalises far beyond Qasida:

- An ML agent that improves a benchmark by leaking the test set into training has weakened the promise ("generalises") while improving the number.
- A planet-hunt pipeline that relaxes a vet gate to keep a candidate alive has edited the challenge mid-proof.
- A computer-use agent that reports "task done" from its own screenshot interpretation is grading its own homework.
- A student (or assistant) who answers the rubric they wish existed instead of the live rubric has done the same thing in miniature — which is why a sound graded-work rule is "read the live prompt, quote source identity beside the draft."

**The pattern to steal is therefore not Lean. It is: never let the worker own the definition of done.**

---

## 3. Domain map — where it applies, how, and how strongly

Ratings: **Strong** = promise is formalisable and evidence is recheckable; **Medium** = promise is partly formal, audit carries real weight; **Weak / cargo-cult** = freezing adds ceremony without catching the real failure. Honest ratings matter; applying comparator everywhere is how it becomes theatre.

### 3.1 Programming languages and compilers — Strong (home domain)

This is Qasida itself, already specified in a comparator spec v1.1. The mapping is one-to-one: signature + contracts + effect + capabilities + assurance + error set is the theorem statement; permitted capabilities/externs/unsafe are the permitted axioms; `stub` is `sorry`.

Beyond the spec, three extensions are worth naming:

- **Compiler correctness as challenge.** A frozen challenge of "these 200 programs must compile to code with these observable behaviours" (differential testing against a reference semantics) is a comparator where the solution is the whole compiler. Differential tests (50/50) and a validation kit (22/22, fuzz 200/200) in related projects are embryonic versions. Freezing the program set + expected behaviour, hash-pinned, turns "tests pass" into "the promise did not move."
- **Stdlib as challenge.** 765 modules is a liability unless the public surface is frozen per release. A release comparator (challenge = previous release's declarations) makes every breaking change an explicit, reviewed promise change — the same discipline as Rust's stability or Go's compatibility promise, but mechanical.
- **Beat-Blood battery as challenge.** A strong first target: the battery is exactly a promise ("Qasida scores X on these frozen tasks") that an agent loop is incentivised to game. Freezing battery declarations before optimising against them is the ML train/test split, applied to language design.

**Limit:** Qasida has no proof terms. Body-level facts (capability use, stub absence, assurance) trust the compiler's extraction. The mitigation in v1.1 — a second checker parsing `.fg` source directly — is not optional garnish; without it, two checkers diff one compiler's JSON and independence is fake. Claim wording must stay honest until that exists.

### 3.2 Operating systems — Strong for ABI, medium for behaviour

MOON-OS is the natural second target (OS ABI second, stdlib last).

- **Syscall / ABI challenge.** Freeze the syscall table: numbers, signatures, error sets, capability requirements. The kernel is the untrusted solution; userland apps (450 and counting) are written against the challenge, not against whatever the kernel happens to do today. An ABI break becomes a comparator reject, not a mysterious app failure three weeks later.
- **Capability budget as permitted axioms.** "This driver may touch these device registers and nothing else" is a permitted-axioms list. Widening it is a promise change requiring human approval — precisely the discipline a from-scratch OS needs before it has users to break.
- **Boot contract.** "From UEFI handoff to shell prompt, these invariants hold, no Linux anywhere" is a challenge statement. Our Unicorn-verified boot is evidence; binding that evidence to a frozen statement + artifact hash is what makes it checkable by someone who was not in the chat.
- **Where it weakens:** liveness, scheduling fairness, "feels responsive" — behaviour over time formalises poorly. Comparator freezes interfaces and invariants; it does not prove an OS is good. TempleOS-scale ambition needs the audit half (known cases: real workloads) more than the hash half.

### 3.3 AI agents and computer use — Strong, and urgent

blood-qasida-dive is a computer-use agent. BUADive parity slices 1–5 are done; the remaining risk is not features, it is **false completion**. Statement-first design for agents:

- **Task challenge.** Before acting, the agent writes a frozen, checkable statement of done: "file X exists with hash Y", "window titled Z is focused", "element labelled Save is gone" (our semantic waits are literally this). After acting, a separate checker — ideally not the same model — verifies against the statement, not against the agent's narration.
- **Permitted-actions budget.** Permitted axioms = permitted tools, paths, network destinations, spend. An agent that curls an unpinned installer has introduced an unlisted axiom. Our Qasida `Untrusted<T>` gate and dive's safety gate are the beginnings; comparator thinking says enumerate the budget in one file, hash it, and reject on excess rather than warn.
- **No-replay / agenda as proof term.** Slice 2's dispatched-log (resume never replays) is a proof-term idea: evidence of what already happened, checked on resume, instead of trusting the agent's memory of the conversation.
- **Timeline export as inert evidence.** Slice 5's export is the NDJSON proof export analogue: a third party can replay step-for-step. Add redaction (already there) and artifact binding and it becomes an audit trail a user can actually trust.
- **PVI connection.** This is where it meets PVI research. PVI's thesis — convention heterogeneity, latent-convention decoding — is about agents silently operating under different conventions. A frozen challenge file is an *explicit* convention: the shared statement both agents must answer to, instead of each decoding the other's latent intent. Comparator is, in PVI terms, a convention made inspectable. That sentence belongs in the paper's future-work or discussion, carefully, as a design implication — not as a claimed result.

**Limit:** the checker for "did the agent really do the task" often needs perception (screenshots, AT-SPI trees), which is itself fallible. Independence is partial. Say so.

### 3.4 Machine learning — training — Medium-strong, mostly about leakage

ML's version of weakening the promise is almost never editing a contract; it is **contaminating the evaluation**. Comparator discipline translates as:

- **Frozen evaluation challenge.** Test set, metric code, and scoring script hash-pinned before training starts; training code is the untrusted solution; any change to the challenge after seeing results is a promise change requiring explicit justification. This is just good science, but making it mechanical (hashes in the repo, CI rejects challenge edits without approval) is what stops an agent loop — or a tired human — from nudging the split.
- **Permitted-data budget.** Permitted axioms = permitted training corpora, permitted pretrained checkpoints, permitted synthetic data generators. "Trained from scratch" vs "fine-tuned from X" is an axiom list. For the 183M OpenMythos run and any successor, a comparator-style manifest (data hashes, tokenizer, config, seed, checkpoint hashes) is what makes the result a claim instead of a vibe. Note the 183M notebook outcome is still unchecked — a frozen manifest would have made that check trivial and unambiguous.
- **Known-cases audit.** A small set of hand-checked examples the model must get right (or must fail on, honestly) — the definitions audit for ML. Aggregate metrics hide meaning drift; known cases catch it. Planet-search injections (24/24) are the same idea in astronomy dress.
- **Mutation testing.** The contract suggestion applies verbatim: mutants that must be killed. A model that passes the benchmark but fails a trivially mutated version (shuffled labels, paraphrased prompts) has memorised the challenge, not met it.

**Limit:** generalisation is not a theorem. Comparator can prove the evaluation did not move; it cannot prove the model learned the concept. The definitions audit (is this benchmark measuring what its name claims?) remains human and is where most ML self-deception lives.

### 3.5 Machine learning — inference, deployment, and model claims — Medium

- **Model card as challenge.** Input/output contract, latency/accuracy budgets, permitted hardware, failure modes — frozen per release, solution = the deployed artifact, comparator = automated checks binding the artifact hash to the card. "The new version is on your machine" failing repeatedly is exactly an unbound verdict: pushed ≠ released ≠ installed. Bind the verdict to the artifact seal hash and that class of confusion dies.
- **Quantisation / distillation equivalence.** "The small model matches the big model on this frozen probe set within epsilon" is a challenge statement with a recheckable export. Without the frozen probe set, every distillation claim is marketing.
- **Safety evaluations.** A frozen red-team challenge set, hash-pinned, with permitted-refusal budget, run by a checker the model team does not control. The moment the eval set is editable by the people being evaluated, it is `ensures true`.

### 3.6 Scientific computing and the planet hunt — Strong, already half-built

The planet hunt is, without anyone naming it, already a comparator system:

- **Challenge:** the vet gates — period, depth, SDE, shuffle, injection recovery, neighbour-pixel localisation, FPP/NFPP disclosure. Frozen criteria a candidate must meet.
- **Solution:** pipeline output (QLP, Kaggle kernels) — untrusted, versioned, rerun.
- **Permitted axioms:** permitted data (SPOC vs QLP light curves — the raw-flux trap was an unlisted axiom), permitted priors in TRICERATOPS, disclosure of raw FPP/NFPP always.
- **Definitions audit:** "is this dip a planet?" is not answered by gates passing. Pinho-first novelty, HERESY-first, raw rates disclosed, odds as honest ranges (75–80%, not "discovered") — that is the audit, done well.
- **Evidence export:** Kaggle-generated figures in the repo, provenance in README, verdict text only in chat. Already the right shape.

What comparator thinking adds: **freeze the gates before the run, hash them, and make gate changes explicit promise changes.** The reverse method — "try to prove this is not a planet" — is adversarial checking, the scientific version of an independent kernel. Formalising gate-freezing would make the hunt's honesty mechanical rather than dependent on discipline at 3 AM, and it is exactly the kind of methods contribution that could stand alone even if no candidate confirms. A frozen-gates manifest is data-first about the process itself.

### 3.7 Formal mathematics and research claims — Strong by construction, audit-bound

This is gln's home. Examples: PVI formalisation, a self-hosting fixed point, any future Lean/Coq work. The lesson is not "formalise everything" — it is **state first, in a file a sceptic can read without the proof, and keep the definitions audit separate and visible.** A PVI challenge file (definitions of convention, heterogeneity, decoding, stated precisely) would force the paper's central terms to be inspectable — and would have caught, early, any drift between the paper's prose meaning and its formal meaning. That is worth more than another experiment.

### 3.8 Security — Strong for policy, medium for systems

- **Policy as challenge.** "This service may read these tables, call these hosts, spend this much" — frozen, hashed, checker-enforced. Broken access control is precisely a system whose effective permitted-axioms list diverged from its stated one, with no comparator to reject the divergence.
- **Supply chain.** Permitted dependencies with pinned hashes; a new transitive dependency is a new axiom and must be approved as a promise change. The mint-blood-suite findings (unpinned `curl|sh`, clipboard watcher autostart, no licence) are a catalogue of unlisted axioms.
- **Capability diff** in Qasida is already this idea at language level. Comparator generalises it to releases and deployments.
- **Limit:** comparator checks stated policy against declared behaviour. It does not find the backdoor nobody declared. ERP write-route remains unproven; no hash check proves a negative about a vendor's server. Audit and adversarial testing still carry that weight.

### 3.9 Databases, APIs, and distributed systems — Strong for contracts, medium for behaviour

- **Schema/API contracts.** Frozen OpenAPI/protobuf schema + compatibility checker in CI is comparator already, widely deployed. The gln upgrade is the assumption budget: permitted breaking changes = none, enumerated, not vibes.
- **Migration safety.** Challenge: invariants that must hold before and after migration (row counts, checksums, referential integrity). Solution: migration script. Evidence: before/after export. 
- **Distributed systems.** Deterministic simulation (the Will Wilson talk sent 1 Jan) is the evidence-export idea for concurrency: every failure replayable from a seed. Freeze the invariant challenge (linearisability, no lost writes), run the simulator as untrusted solution, export seeds as proof terms. FoundationDB's method and gln's method are cousins: both refuse to trust the run you happened to see.
- **Limit:** performance, availability under real load, and operational behaviour do not freeze well. Freeze contracts and invariants; measure the rest.

### 3.10 Education and grading — Medium, and personally immediate

A coursework miniature makes the point. The live rubric is the challenge; the draft is the solution; a recheck can catch a statement mismatch that a content-only check missed. And a submission with correct code can still lose heavily for missing documentation — what happens when the challenge contains a criterion that the solution-side check did not enumerate. **Lesson, stated as a rule: extract every rubric line into a checklist challenge before writing, including the boring lines.** Documentation, word count, citations, screenshots — boring lines are where marks die.

### 3.11 Where NOT to use it — weak / cargo-cult

Honesty section. Comparator thinking harms when:

- **The promise is genuinely exploratory.** Early research, design exploration, a new language feature whose shape is the question. Freezing first strangles it. Freeze at the point of commitment (release, submission, claim), not at the point of curiosity.
- **The audit is the whole game.** If definitions are contested (what is "fairness", what is "intelligence", what is "a planet"), a green comparator adds false confidence. Spend the effort on the audit, not the hash.
- **Scale theatre.** Streaming/dedup/sharding exports at 50 KB scale (a cargo-cult risk), multi-kernel independence for a homework script, Ed25519 signing for a personal repo. The machinery must be smaller than the trust problem.
- **Semantic equivalence is actually needed.** Refactoring a contract to an equivalent form will false-reject. That is the deliberate price; if a team cannot tolerate it, they need a prover, not a comparator, and should budget accordingly.
- **It becomes a score.** The moment "comparator green" is a marketing badge rather than a change-control gate, it will be gamed like every metric. Keep verdicts boring, three-valued, and bound to artifacts.

---

## 4. The definitions audit — the half that actually decides

Every domain above has the same failure mode: the challenge passes and means nothing. The audit toolkit, assembled from gln and graded-work/planet-search practice:

1. **Vacuity check.** Can the promise be met by `return lo`, `ensures true`, an empty model, a constant predictor? If yes, the promise is weak, however green.
2. **Known cases.** Hand-picked examples with known answers, hash-pinned like the challenge (pin `known_cases` too, or the audit itself drifts).
3. **Mutation testing.** Deliberately broken solutions must be rejected. If a mutant passes, the challenge — not the mutant — is at fault.
4. **Anchored definitions.** Every term in the challenge either is primitive, is defined in the challenge, or is imported from a pinned trusted source. No solution-owned vocabulary. Spec functions with frozen bodies (a frozen `spec fn`) where a helper is unavoidable.
5. **Transitive closure.** Everything the promise references is part of the promise. Unlisted aliases and helpers are where drift hides.
6. **Coverage ratchet.** New public surface must enter the challenge or be explicitly waived; otherwise the frozen promise quietly becomes a shrinking subset of reality (dead `clamp` while callers use `clamp2`).
7. **Artifact binding.** The verdict names the exact artifact hash it covers. Pushed, released, and installed are three different claims — say which one, every time.

A useful examiner's question for any challenge file, in any domain: **"Show me a bad solution that passes this."** If nobody can construct one after honest effort, the challenge is probably meaningful. If somebody can, fix the challenge before blaming solutions.

---

## 5. What this means for these projects — priority order

Not everything at once. Ranked by (trust problem size) × (cheapness) × (deadline pressure):

| # | Project | Comparator move | Cost | Why now |
|---|---|---|---|---|
| 1 | Finals + remaining graded work | Rubric-line challenge checklist before any submission; boring lines enumerated | Minutes per item | Another documentation-style loss is costly |
| 2 | Qasida beat-Blood loop | Thin freeze-check on battery declarations only G0 decision first | ~1 day | Agent loop is actively incentivised to game its own score; full comparator waits for syntax freeze |
| 3 | Planet hunt | Freeze vet gates + permitted data/priors per run, hash in repo; gate change = explicit promise change | Hours | Honesty already practised; making it mechanical protects it and strengthens any methods write-up |
| 4 | blood-qasida-dive | Task-done statements + permitted-actions budget + verdict bound to installed artifact hash | Days, incremental | Repeated "still not working" reports were unbound verdicts; this kills that class |
| 5 | ML runs (OpenMythos successors) | Frozen eval + data manifest + known cases before training | Hours per run | 183M outcome unchecked is the symptom; manifest makes claims checkable |
| 6 | MOON-OS | Syscall/ABI challenge when ABI stabilises; not before | Later | Freezing a moving ABI is the exploratory-freeze mistake |
| 7 | PVI | Definitions challenge file for convention/heterogeneity/decoding terms | Days | Forces prose/formal meaning alignment before submission; audit value high |
| 8 | Qasida stdlib/releases | Release-surface comparator per version | After comparator exists | 765 modules need stability discipline, but stdlib churns until language settles (both reviewers: stdlib last) |

Explicitly **not** now: full Qasida comparator S1–S7, multi-kernel independence claims, signing infrastructure, gln-scale export engineering. External review said thin-or-park; nothing in this analysis overturns that. It widens the *idea's* reach, not the *build's* scope.

---

## 6. Research and PhD angle — how to talk about this honestly

For direct-PhD applications, this material is useful only if claimed at exactly its true strength:

- **Claimable:** "I study how statement-first verification (challenge/solution/comparator separation, as in recent Lean formalisation practice) transfers to agent-built software: freezing promises so autonomous loops cannot weaken them, with definitions audits and artifact-bound verdicts." That is a research direction connecting PVI (conventions between agents), Qasida (contracts/capabilities/Untrusted), and dive (agent task verification). It is coherent, grounded in actual work, and no part of it overclaims.
- **Not claimable:** kernel-grade independence for Qasida (no proof terms), "comparator proves correctness" (it proves promise stability), any gln mathematics (mirror, anonymous authorship, definitions audit open — credit exactly that way, as the README now does).
- **Evidence to accumulate:** one thin freeze-check actually running in CI with a recorded catch (a real drift it rejected); planet-hunt gate manifests in the repo; dive verdicts bound to release hashes. Three small true artifacts beat one grand spec.
- **Reading path:** Sutherland's gln checks (independent kernels, inert export), Lean comparator tooling, FoundationDB deterministic simulation, Unison content-addressed code (Merkle hashing of resolved references), and the property-based / mutation testing literature for the audit half.

---

## 7. Bottom line

gln's mathematics may or may not survive its definitions audit; that is for mathematicians. Its **architecture** is already proven useful by the shape of our own failures: every time a promise drifted while tests stayed green — a weakened contract, a missing documentation line, an unreleased slice, an unchecked notebook, a gate relaxed for a candidate — the missing piece was a frozen statement, an enumerated assumption budget, and a verdict bound to an artifact.

Steal the separation. Keep the checker small and boring. Audit the definitions like an examiner. Name claims at their true strength. And never, in any domain, let the worker own the definition of done.

---

*Sources: this repository's README and a Qasida comparator spec v1.1 with external review feedback (30–31 Dec 2026). No new external claims about gln's mathematics are made; headline results are the original project's claims, definitions audit open.*
