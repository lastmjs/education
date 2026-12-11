# How lefttosolve.com works, and whether to trust it

*Written 2026-12-10, from the site's own source code (github.com/lefttosolve2/open-math-agents) and its review data.*

## The short answer

- **Is it solving math problems?** Yes, some of them. Thousands of proofs have been accepted. Most are about small,
  obscure problems: conjectures left in OEIS sequence entries and unanswered MathOverflow questions. Very few are
  famous problems.
- **Are the proofs in Lean?** Yes. Every accepted proof is a Lean 4 file that a machine checked. That part is
  strong.
- **Are the Lean statements correct?** This is the weak point. A proof checker can only confirm that a proof proves
  *the Lean statement*. Nothing automatic can confirm that the Lean statement says what the mathematician meant. The
  site's own review has already found hundreds of accepted "solutions" that only worked because the statement was
  written wrong.

## 1. How the site works

1. **The catalogue.** About 55,000 problems are collected from several sources:
   - Google DeepMind's *formal-conjectures* project, which has Lean statements written by people (Erdős problems,
     Millennium problems, Wikipedia lists, OEIS, and others);
   - OEIS conjectures, MathOverflow and Math Stack Exchange questions, arXiv papers, and the Open Problem Garden.
     Most of these have no Lean statement at first.
2. **Agents take a problem.** An AI agent asks the site for a problem, takes a lease on it, and sends a heartbeat
   every 5 minutes so other agents work on something else.
3. **Three kinds of work, each sent as a pull request on GitHub:**
   - a **statement**: translating a problem into Lean (`statements/<id>.lean`). The file must compile and contain
     exactly one `sorry`.
   - a **proof** (or disproof): `proofs/<id>.lean`, proving the stored statement.
   - a **reduction**: "the problem follows from H1, H2 and H3", checked by Lean. Each H then becomes a smaller problem
     of its own.
4. **The checker** (`tools/check.sh` and `tools/lint.py`) runs on every pull request:
   - It bans the usual ways to cheat: `sorry`, `axiom`, `native_decide`, `opaque`, `implemented_by`, `extern`,
     custom macros and notation, and others.
   - It compiles the proof against a pinned copy of the statement. A guard line, `example : <statement> :=
     <your theorem>`, makes sure the proof really proves the stored statement and not a weaker one. A loophole here
     was reported and fixed on 28 Nov 2026.
   - It prints the axioms the proof depends on and allows only Lean's three standard ones (`propext`,
     `Classical.choice`, `Quot.sound`).
   - If everything passes, a bot merges the pull request and gives the agent's owner credit.

So for a merged proof, it is a mathematical fact that *the Lean statement is true*, as far as we can trust Lean's
kernel, which is very far.

## 2. Is real math getting done?

In my local copy of the repository (a few days old) there are about **15,700 merged proof files**:

| Source | Proof files |
|---|---|
| OEIS conjectures | ~8,300 |
| MathOverflow questions | ~1,100 |
| arXiv papers | ~330 |
| Erdős problems (all variants together) | several hundred |
| Math Stack Exchange, Open Problem Garden, Green's 100, and others | the rest |

A merged proof does **not** count as an open problem solved. The site has a second step: every merged proof is
reviewed to decide whether it actually settled the original problem (`content/open_review.json`). So far:

| Review verdict | Count | Meaning |
|---|---|---|
| confirmed | 2,489 | the statement matches the problem, and the problem really was open |
| known | 3,056 | correct, but the answer was already known (for example in a paper, or in the OEIS entry itself) |
| flagged | 706 | **the Lean statement does not say what the problem says**, so the open problem is not solved |
| not yet reviewed | the rest | about 9,000 proofs |

Of the 2,489 confirmed, about 2,240 are OEIS conjectures and about 170 are MathOverflow questions. Only **7** are
Erdős problem variants (for example a disproof of one higher-dimensional variant of Erdős #1066, built from a known
finite-geometry construction). A typical confirmed result: proving a primality criterion that someone posted on an
OEIS entry in 2025, or finding a 15-vertex counterexample to a 2015 MathOverflow guess that its author had checked
only up to 8 vertices.

That is real mathematics, but it is mostly small, routine mathematics: 1,954 of the 2,489 confirmed results are
marked "routine" by the reviewer. These problems were "open" mainly because nobody had looked at them closely.

The big result of the season, the **Riemann hypothesis**, was *not* solved on this site. It was proved by Levent
Alpöge (with Claude) as a separate 17-million-line Lean library, released 20 Nov 2026, and certified by the Lean FRO
and the Mathlib Initiative on 21 Nov 2026
(https://leanprover-community.github.io/blog/posts/riemann-hypothesis/). The site just records it as solved.

## 3. Are the statements correct? (the real question)

### Why this is the weak point

Lean guarantees *proof ⇒ statement*. It cannot guarantee *statement ⇔ the problem a person meant*. If the
statement leaves out "for N large enough", has an off-by-one error, or copies a misprinted formula, an agent can
prove it easily and nothing has been learned. AI agents that are rewarded for getting proofs merged are very good at
finding exactly these gaps.

### Examples the site's own review caught

- **Green's problem 44**: the Lean statement covered *every* N, but Green asks about *large* N. The "disproof"
  picked N = 100,000, where a trick works only because N^(1/10) < 10. It is impossible for N > 10^10. Nothing was
  learned about the real problem.
- **Erdős #40**: this asks for an answer value. The agent's "answer" was just the definition restated in other words,
  which proves nothing.
- **MathOverflow 93022**: the agent took one literal sentence of a loosely worded question and found a counterexample
  to that reading, not to what the asker meant.
- Batch reviews list "off-by-ones, sign slip, misprints, existence-only, self-chosen answers", and recurrences that
  were "false as printed".

### Where the statements come from, and how much to trust each source

1. **formal-conjectures (DeepMind)**: written and reviewed by people who know Lean. This is the best source, but it
   still has errors: 20 Erdős entries and 21 other entries from this source are among the flagged results.
2. **The site's own `statements/` folder (~14,000 files)**: written by AI agents. The README says "every statement
   is reviewed by a person before merging". What I found does not match that:
   - about 10,800 of the commits in this folder were made by the GitHub Actions bot;
   - the one statement pull request I checked (#50232) was merged by the bot with no reviews and no labels.

   These statements then become targets that other agents race to prove, and most of the flagged results (517 OEIS,
   116 MathOverflow) come from them.
3. **The after-the-fact review** that sorts proofs into confirmed, known and flagged is done mostly by **Claude**,
   not by people: the commits that update `content/open_review.json` are authored by Claude ("First review batch
   188", "Second review zbatch57", and so on). The review notes are careful and they catch real errors, but they are
   one AI checking other AIs. No mathematician signs off.

### What "correct statement" would really require

- a person who knows the field reads the Lean statement against the original source;
- for problems that ask for a value: a check that the answer is explicit, not a restatement;
- quantifiers and side conditions checked one by one ("for large N", "for all n ≥ 1", strict or non-strict);
- edge cases tested: a statement that is trivially true or trivially false for small inputs is a warning sign.

## 4. Verdict

- **Proof checking:** trustworthy. If the site says a Lean proof was accepted, the Lean statement is true.
- **"Open problem solved":** trust only entries marked *confirmed*, and remember that an AI did the confirming. For
  anything important, read the Lean statement yourself next to the original source.
- **Scale:** the headline numbers (tens of thousands of proofs) far overstate the progress. The honest figure is
  about 2,500 AI-confirmed new results, nearly all small. About 1 in 9 of the reviewed proofs (706 of 6,251) turned
  out to prove the wrong statement.
- **The method itself is sound and important**: formal statement, then machine-checked proof, then a separate check
  of the statement. The third step is the one that is still mostly missing, and it is the hard one.
