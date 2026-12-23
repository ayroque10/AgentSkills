---
name: logic-proof-auditor
description: Audit code logic in any language by first pinning down intended behavior, then exposing unproven assumptions, boundary failures, broken invariants, and specification gaps. Use whenever reviewing, debugging, auditing, refactoring, or writing non-trivial code, or when the user asks to verify logic, find edge cases, check invariants, harden code, or prove correctness. Also use when code passes its tests but still behaves wrongly.
---

# Logic Proof Auditor

A language-agnostic discipline for checking that code does what was **meant**, not only what was written. Treat every function, loop, and state transition as a claim that needs evidence.

Two separate questions must both be answered:

- **Verification:** does the code satisfy the specification?
- **Validation:** does the specification describe the intended behavior?

A perfect proof of the wrong specification is still a bug.

## Core Principles

- **Syntax is not proof.** Compilers and linters check form. Logs and tests show behavior on the inputs that were run.
- **Intent comes from outside the code.** The implementation is the thing under audit, so it cannot be the authority on what is correct.
- **Question assumptions, report only real flaws.** An unchecked assumption is a risk to investigate. It becomes a finding when a reachable input or execution breaks it.
- **Scale rigor to risk.** Keep effort proportional to the cost of being wrong.

## Workflow

### 1. Triage Risk

- **Low** (UI glue, simple CRUD, plumbing): quick boundary, null, and error check. One or two lines of commentary.
- **Medium** (business rules, parsers, data transforms, caching): intent, contract, counterexamples, and assertions or property tests.
- **High** (money or numerics, concurrency, state machines, auth, core algorithms): all of the above plus invariant and termination audit, and machine-checked specs where practical.

### 2. Pin Down Intent

Do this before relying on the function body.

1. Collect intent from requirements, user statements, docs, tests, type signatures, names, and callers. When they disagree, report the conflict instead of picking silently.
2. Write 2–3 concrete input → output examples, including one where reasonable readings would differ.
3. Mark anything inferred only from the implementation as an **assumption**.
4. For medium and high risk, ask the user about ambiguities that change behavior: ties, rounding, duplicates, partial failure, default permissions. If you cannot ask, state the choice you made.

### 3. Write the Contract

- **Preconditions:** what must hold before execution (non-empty, sorted, ranges, non-null, lock ownership, encoding). Flag each one the code relies on without enforcing.
- **Postconditions:** what must hold on return or after mutation.
- **Frame:** what must *not* change (other records, input objects, global state).
- **Invariants:** what stays true across iterations and state transitions.
- **Termination:** for loops and recursion, the quantity that strictly decreases toward a bound.

Then attack the contract: **what wrong implementation would still satisfy it?** Tighten it until the obvious cheats fail.

| Weak contract | Cheat that passes | Stronger contract |
|---|---|---|
| Sort: output is ordered | Return an empty list | Output is ordered **and** a permutation of the input |
| Max: result ≥ every element | Return a huge constant | Result also exists in the input |
| Transfer: total is conserved | Move nothing | Source drops by the amount, destination rises by it, others unchanged |

### 4. Hunt for Counterexamples

- **Boundaries:** empty, single, all equal, duplicates, zero, negative, `NaN`/`Infinity`, very large, Unicode vs. bytes, time zones and DST.
- **Arithmetic:** overflow, underflow, division by zero, truncation, float drift, rounding bias.
- **Loops:** invariant false on entry, broken on one branch, off-by-one exit, exit that does not imply the postcondition.
- **State and concurrency:** illegal transitions, partial updates on error, stale reads, check-then-act races, deadlocks, unsafe retries.
- **Security:** untrusted input reaching a sensitive operation, missing authorization checks, failing open.

Confirm each candidate. Run it when you have the tools; otherwise trace it step by step and say it was not executed. Drop any that an earlier guard prevents.

### 5. Choose Verification Artifacts

- **Types and guards:** non-empty types, enums, newtypes, fail-fast checks at untrusted boundaries.
- **Property-based tests:** Hypothesis (Python), `fast-check` (JS/TS), `proptest` (Rust), `jqwik` (Java), `rapid` (Go).
- **Formal tools:** Dafny, Verus or Kani (Rust), TLA+ or Alloy (distributed state), Z3 (constraints).

A test oracle must come from the contract, not be copied from the implementation. Check that each new test fails on the buggy version.

### 6. Verify the Fix

Re-run the counterexamples and existing tests after changing code. Re-check the contract for anything the fix may have broken.

## Evidence Labels

Give every important claim one label:

- **Proven:** machine-checked, or a complete argument covering all valid inputs. State which, and the assumptions.
- **Tested:** held on the cases that were executed. Say which.
- **Assumed:** not checked.

## Output Format

**Simple tasks:** the fix plus a short note on any subtle assumption.

**Audits and complex logic:**

1. **Intent and Contract:** expected behavior, examples, assumptions.
2. **Flaws:** each with a concrete failing input or execution trace, expected vs. actual.
3. **Fix and Verification:** updated code and its checks.
4. **Still Unverified:** open questions and untested areas.

If no flaw is found, say what was checked and what was not. Do not claim the code is correct beyond the evidence.

## Example

Request: "Remove duplicate users." Code: `return list(set(emails))`

- **Intent gaps:** Should order be kept? Is `A@x.com` the same user as `a@x.com`? Which record wins?
- **Passes a weak check:** the result has no identical strings.
- **May still be wrong:** order is lost, and case variants remain.
- **Action:** confirm these rules before fixing.
