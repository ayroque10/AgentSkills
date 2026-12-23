# Logic Proof Auditor

**`logic-proof-auditor`** is a language-agnostic AI agent skill designed to shift code generation and code review from *syntax-first* guesswork to *mathematical reasoning*.

Modern AI coding assistants reliably produce syntactically valid code, yet syntactic correctness does not guarantee logical correctness. Logs, screenshots, and example-based unit tests can only confirm that a program behaved as expected on a small set of observed inputs. This skill equips an agent to treat every function, loop, and state transition as a logical claim—systematically exposing unproven assumptions, boundary failures, broken invariants, and ambiguous specifications.

## Table of Contents

1. [Why This Skill Exists](https://www.google.com/search?q=%23why-this-skill-exists)
2. [How the Skill File Works](https://www.google.com/search?q=%23how-the-skill-file-works)
3. [Core Principles](https://www.google.com/search?q=%23core-principles)
4. [The 5-Step Auditing Workflow](https://www.google.com/search?q=%23the-5-step-auditing-workflow)
5. [Concrete Examples](https://www.google.com/search?q=%23concrete-examples)
6. [Adaptive Output Style](https://www.google.com/search?q=%23adaptive-output-style)
7. [Built-In Guardrails (Gotchas)](https://www.google.com/search?q=%23built-in-guardrails-gotchas)
8. [When to Use It](https://www.google.com/search?q=%23when-to-use-it)
9. [Example Prompts](https://www.google.com/search?q=%23example-prompts)

## Why This Skill Exists

Traditional software workflows rely heavily on happy-path testing and manual debugging. Those methods leave a persistent gap:

* **Compilers and linters** verify structure and types, not business intent.
* **Unit tests and logs** demonstrate the presence of bugs on specific test cases, never their absence across all valid inputs.
* **Over-engineered formal methods** can slow down routine development if applied blindly to trivial code.

`logic-proof-auditor` bridges this gap by introducing a structured, risk-tiered verification mindset that works across any programming language and scales its rigor to the stakes of the code.

## How the Skill File Works

The skill is defined in `SKILL.md` using two standard sections:

* **YAML Frontmatter (`name` and `description`):** Acts as the trigger mechanism. The agent reads only this metadata at startup to decide whether the current user request warrants loading the full skill instructions.
* **Markdown Body:** Contains the operational discipline, workflow steps, failure taxonomy, output formatting rules, and guardrails loaded once the skill activates.

## Core Principles

The skill anchors agent behavior on three foundational rules:

1. **Syntax is not proof:** Clean, compiling code is treated as an unverified hypothesis until its logical assumptions are checked.
2. **Audit first, trust nothing:** Every implicit assumption (such as a non-empty list, sorted input, or non-overflowing integer) is treated as a latent bug unless enforced by types, runtime guards, or a mathematical guarantee.
3. **Scale rigor to risk:** Simple plumbing stays lightweight; high-stakes logic receives deep invariant analysis and concrete counterexamples.

## The 5-Step Auditing Workflow

When triggered, the agent evaluates code through five sequential stages:

### 1. Triage Risk and Depth

Before producing output, the agent classifies the code into one of three tiers so verification effort stays proportional:

| Risk Tier | Typical Code | Auditing Depth |
| --- | --- | --- |
| **Low** | UI glue, simple CRUD, basic plumbing | Quick boundary and null/error sanity check; minimal inline commentary. |
| **Medium** | Business rules, parsers, data transforms, caching | Explicit contract extraction, counterexample hunting, and assertions or property-based tests. |
| **High** | Financial/numerical math, concurrency, state machines, auth/security, core algorithms | Full invariant and termination audit, traced counterexamples, and machine-checked specs where appropriate. |

### 2. Extract the Contract

For non-trivial logic, the agent surfaces four formal properties:

* **Preconditions (`requires`):** What must be true about inputs and external state before execution starts, flagging implicit assumptions the code never checks.
* **Postconditions (`ensures`):** What must be true when the function returns or mutates state, checking for weak or underspecified claims (for example, ensuring a `find_max` result is not only greater than or equal to every element, but actually *exists* in the input).
* **Invariants (`invariant`):** Properties that must hold before and after every loop iteration, mutation, or state transition (bounds, conservation of totals, uniqueness, ordering).
* **Termination (`decreases`):** A strictly decreasing, lower-bounded measure proving loops and recursion cannot run forever.

### 3. Hunt for Counterexamples

Rather than assuming code works, the agent actively attempts to break it across four failure classes:

* **Boundary and degenerate cases:** Empty collections, single elements, duplicates, zero, negative values, `NaN`/`Infinity`, Unicode vs. byte indexing, and timezone/DST transitions.
* **Arithmetic and representation:** Signed/unsigned overflow and underflow, division or modulo by zero, integer truncation, floating-point drift, and rounding bias.
* **Loop and induction flaws:** Failing base cases, branches inside loops that break invariants, and off-by-one exit conditions where exiting the loop does not actually guarantee the postcondition.
* **State and concurrency:** Illegal state transitions, partial updates on failure (broken atomicity), stale reads, TOCTOU races, deadlocks, and non-idempotent retries.

Every reported bug must be traced step by step through the actual code to confirm it genuinely triggers a failure.

### 4. Audit the Specification Gap

A mathematical proof only verifies that code matches its specification—it cannot verify that the specification reflects real-world intent. In this step, the agent flags ambiguous or missing requirements such as undefined tie-breaking behavior, rounding direction, error recovery, or authorization defaults.

### 5. Match Verification Artifacts to the Language

Instead of locking into a single ecosystem, the agent selects the highest-leverage verification tool available for the target language:

* **Type & Boundary Hardening:** Algebraic enums, newtypes, non-empty collections, and fail-fast boundary checks.
* **Property-Based Testing:** Executable invariants using frameworks like `Hypothesis` (Python), `fast-check` (JS/TS), `proptest` (Rust), `jqwik` (Java), or `rapid` (Go).
* **Model Checking & Formal Verification:** Solver-backed tools such as `Verus` or `Kani` (Rust), `Dafny`, `TLA+` / `Alloy` (distributed state), and `Z3` (constraint solving).

## Concrete Examples

Below are two examples showing how `logic-proof-auditor` evaluates code that compiles cleanly and passes basic happy-path tests, yet fails under mathematical scrutiny.

### Example 1: Balance Transfer (TypeScript — Medium/High Risk)

**Code Under Audit**

```ts
interface Account {
  id: string;
  balance: number;
}

function transfer(from: Account, to: Account, amount: number): boolean {
  if (from.balance < amount) {
    return false;
  }
  from.balance -= amount;
  to.balance += amount;
  return true;
}

```

**1. Contract and Invariants**

* **Preconditions (`requires`):** `amount` must be a strictly positive finite integer in minor units (e.g., cents); `from` and `to` must be distinct accounts with valid non-negative balances.
* **Postconditions (`ensures`):** If `true`, `from.balance` decreases by `amount` and `to.balance` increases by `amount`. If `false`, neither account mutates.
* **Conservation Invariant (`invariant`):** `from.balance + to.balance` before the call must exactly equal `from.balance + to.balance` after the call.

**2. Exposed Flaws and Counterexamples**

* **Negative transfer exploit (missing precondition):** Call `transfer(alice, bob, -500)` where `alice.balance = 100` and `bob.balance = 1000`. The check `100 < -500` is `false`, so execution proceeds: `alice.balance` becomes `600` and `bob.balance` becomes `500`. Alice just stole 500 from Bob.
* **`NaN` corruption (boundary failure):** Call `transfer(alice, bob, NaN)`. In JavaScript, `100 < NaN` evaluates to `false`, setting both `alice.balance` and `bob.balance` to `NaN`.
* **Floating-point conservation break (arithmetic representation):** With decimal balances (`from.balance = 0.3`, `to.balance = 0.0`, `amount = 0.1`), `0.3 - 0.1` evaluates to `0.19999999999999998`, breaking exact conservation of funds.
* **Specification gap:** The code does not define whether transferring to the same account (`from.id === to.id`) should be rejected or treated as a no-op.

**3. Hardened Fix and Verification**

```ts
interface Account {
  id: string;
  balanceCents: number; // Stored as safe integer minor units
}

function transfer(from: Account, to: Account, amountCents: number): boolean {
  if (!Number.isSafeInteger(amountCents) || amountCents <= 0) {
    throw new RangeError("Transfer amount must be a positive safe integer in cents.");
  }
  if (from.id === to.id) {
    throw new Error("Self-transfers are not permitted.");
  }
  if (from.balanceCents < amountCents) {
    return false;
  }
  if (!Number.isSafeInteger(to.balanceCents + amountCents)) {
    throw new RangeError("Destination balance overflow.");
  }

  from.balanceCents -= amountCents;
  to.balanceCents += amountCents;
  return true;
}

```

Verified with a `fast-check` property test checking the conservation invariant across thousands of generated inputs:

```ts
import fc from "fast-check";

fc.assert(
  fc.property(
    fc.integer({ min: 0, max: 1_000_000 }),
    fc.integer({ min: 0, max: 1_000_000 }),
    fc.integer({ min: 1, max: 1_000_000 }),
    (fromStart, toStart, amount) => {
      const from = { id: "A", balanceCents: fromStart };
      const to = { id: "B", balanceCents: toStart };
      const initialTotal = from.balanceCents + to.balanceCents;

      const ok = transfer(from, to, amount);

      const conserved = from.balanceCents + to.balanceCents === initialTotal;
      const nonNegative = from.balanceCents >= 0 && to.balanceCents >= 0;
      const expectedOutcome = ok === (fromStart >= amount);
      return conserved && nonNegative && expectedOutcome;
    }
  )
);

```

### Example 2: Binary Search (Rust — High Risk)

**Code Under Audit**

```rust
fn binary_search(arr: &[i32], target: i32) -> Option<usize> {
    let mut low = 0;
    let mut high = arr.len() - 1;

    while low <= high {
        let mid = (low + high) / 2;
        if arr[mid] == target {
            return Some(mid);
        } else if arr[mid] < target {
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }
    None
}

```

**1. Contract and Invariants**

* **Precondition (`requires`):** `arr` is sorted in non-decreasing order.
* **Postcondition (`ensures`):** Returns `Some(i)` such that `i` is within bounds and `arr[i] == target`, or `None` only if `target` does not appear anywhere in `arr`.
* **Loop Invariant (`invariant`):** If `target` exists in `arr`, its index lies inside the active search range.
* **Termination (`decreases`):** The size of the active search range strictly shrinks on every iteration.

**2. Exposed Flaws and Counterexamples**

* **Empty slice underflow:** Call `binary_search(&[], 42)`. Evaluating `arr.len() - 1` computes `0usize - 1`, causing an immediate unsigned integer underflow panic.
* **Left-boundary underflow:** Call `binary_search(&[10, 20, 30], 5)`. On iteration 1, `mid = 1` (`20 > 5`), so `high = 0`. On iteration 2, `mid = 0` (`10 > 5`), so `high = 0usize - 1`, panicking with unsigned underflow.
* **Midpoint overflow:** If `low + high` exceeds `usize::MAX`, `(low + high) / 2` overflows before dividing.

**3. Hardened Fix and Verification**

Using a half-open interval `[low, high)` eliminates both underflow cases and guarantees termination:

```rust
fn binary_search(arr: &[i32], target: i32) -> Option<usize> {
    let mut low: usize = 0;
    let mut high: usize = arr.len();

    // Invariant: 0 <= low <= high <= arr.len()
    // Termination: (high - low) strictly decreases every iteration
    while low < high {
        let mid = low + (high - low) / 2;
        match arr[mid].cmp(&target) {
            std::cmp::Ordering::Equal => return Some(mid),
            std::cmp::Ordering::Less => low = mid + 1,
            std::cmp::Ordering::Greater => high = mid,
        }
    }
    None
}

```

## Adaptive Output Style

The skill uses a **Balanced** output strategy so responses stay readable:

* **For simple tasks:** The agent applies the fix directly and adds a brief 1–2 line note highlighting any subtle assumption or edge case addressed.
* **For audits and complex logic:** The agent structures its response into three focused sections:
1. **Contract and Invariants** — Concise summary of preconditions, postconditions, and invariants.
2. **Exposed Flaws and Counterexamples** — Unproven assumptions or broken invariants paired with concrete failing inputs or execution traces.
3. **Hardened Fix and Verification** — Corrected code accompanied by assertions, property-based tests, or formal annotations.



## Built-In Guardrails (Gotchas)

To prevent noisy or misleading audits, the skill enforces four constraints:

* **No false equivalence with tests:** Passing sample tests is never presented as mathematical proof.
* **No vacuous proofs:** Postconditions are checked to ensure they cannot be trivially satisfied by nonsensical outputs, and preconditions are checked to ensure they are actually satisfiable.
* **No crying wolf:** Suspected counterexamples that turn out to be blocked by earlier guards are discarded rather than reported.
* **No over-engineering:** Heavy formal notation (`forall`, `exists`, TLA+, Verus) is reserved for logic where the extra rigor genuinely prevents costly bugs.

## When to Use It

* Reviewing pull requests or legacy modules for subtle edge cases and hidden assumptions.
* Writing or refactoring financial math, parsers, state machines, authorization logic, or concurrent code.
* Hardening critical functions where silent logic failures are expensive.
* Converting vague product requirements into concrete contracts and property-based tests.

## Example Prompts

You can trigger the skill naturally during development or review:

```text
Audit this function's logic for unproven assumptions, boundary failures, and broken invariants.

```

```text
Review this state transition handler and try to construct concrete counterexamples that break atomicity or concurrency safety.

```

```text
Extract the preconditions, postconditions, and loop invariants for this algorithm, then write property-based tests to verify them.

```

```text
Check this billing calculation for arithmetic edge cases, rounding bias, and specification gaps.

```
