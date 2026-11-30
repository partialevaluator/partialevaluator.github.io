---
title: "Partially Out of Order"
date: 1970-01-02T00:00:00Z
draft: false
summary: "Execution order is not a binary choice between in-order and out-of-order. Using the minimal scalar machine from Dataflow and Control Flow, we separate program order, issue order, and retire order to see where partial out-of-order execution lives."
ShowToc: true
---

This post continues from [The Expressiveness of Dataflow and Controlflow](/posts/expressiveness-of-dataflow-and-controlflow/), using the same minimal scalar machine to examine what out of order executions.

## Three Orders of Execution

For any machine executing a stream of instructions, there are three orders to track:

1. **Program order:** the order of instruction encoding in memory.
2. **Issue order:** the order in which instructions **start execution**.
3. **Retire order:** the order in which instructions commit their state transitions.

A quick note on terminology: "issue" is sometimes used to mean *dispatch*—the moment an instruction leaves the instruction queue and enters a reorder buffer or reservation station. Here, **issue** strictly means **start of execution**.

Program order (`1`) is always fixed by the instruction stream. The interesting question is how issue order (`2`) and retire order (`3`) relate to it—and to each other.

## Single-Issue (`1 = 2 = 3`)

A single-issue machine is trivially and strictly in-order, regardless of whether it is a **Dataflow** or **Control Flow** machine. Instructions are fetched, started, and retired one at a time in the exact sequence they appear in memory. Program order, issue order, and retire order all collapse into the same order (`1 = 2 = 3`).

## Multi-Issue Dataflow Machines: When Retire Order Does Not Matter

Once we move to multi-issue, Dataflow and Control Flow diverge.

In our minimal scalar machine's **Dataflow** tier, there is no dynamic branching and no dynamic addressing. Every instruction in the stream is guaranteed to execute on the true path—there is **no control-flow speculation** (no branch misprediction or dynamic address aliasing to roll back).

That has a direct consequence for Order `3`: **retire order does not matter**. Once an instruction's data dependencies are satisfied and it finishes executing, its result can commit immediately. Nothing needs to be held back to retire in program order.

Consider a simple Dataflow loop that multiplies and accumulates two 4-element arrays into a third:

```ocaml
for k = 0 to 3 do
  c.(k) <- a.(k) * b.(k) + c.(k)
done
```

In our minimal scalar machine's Dataflow tier, using `repeat` (deterministic static branching):

```txt
repeat k in 0..4 {
  load  r1, [A + k]
  load  r2, [B + k]
  load  r3, [C + k]
  mul   r4, r1, r2
  add   r5, r4, r3
  store [C + k], r5
}
```

Unrolling the `repeat` block gives a flat stream of static-address instructions:

```txt
load  r1, [A + 0]     // k=0, i=0
load  r2, [B + 0]     // k=0, i=1
load  r3, [C + 0]     // k=0, i=2
mul   r4, r1, r2      // k=0, i=3
add   r5, r4, r3      // k=0, i=4
store [C + 0], r5     // k=0, i=5

load  r1, [A + 1]     // k=1, i=6
load  r2, [B + 1]     // k=1, i=7
load  r3, [C + 1]     // k=1, i=8
mul   r4, r1, r2      // k=1, i=9
add   r5, r4, r3      // k=1, i=10
store [C + 1], r5     // k=1, i=11

load  r1, [A + 2]     // k=2, i=12
load  r2, [B + 2]     // k=2, i=13
load  r3, [C + 2]     // k=2, i=14
mul   r4, r1, r2      // k=2, i=15
add   r5, r4, r3      // k=2, i=16
store [C + 2], r5     // k=2, i=17

load  r1, [A + 3]     // k=3, i=18
load  r2, [B + 3]     // k=3, i=19
load  r3, [C + 3]     // k=3, i=20
mul   r4, r1, r2      // k=3, i=21
add   r5, r4, r3      // k=3, i=22
store [C + 3], r5     // k=3, i=23
```

Every memory address is known upfront, and the four iterations have no true data dependencies on each other. However, assume the machine has **no extra physical registers for register renaming**, and that each instruction **reads its source registers at issue** and **writes its destination register at retire**. Because the loop reuses `r1`–`r5`, **false dependencies** (WAR and WAW hazards) appear across iterations:

- **WAR (Write-After-Read):** `i=6` (`load r1, [A + 1]`) writes `r1` at retire, while `i=3` (`mul r4, r1, r2`) reads `r1` at issue. Without renaming, `i=6` cannot issue until `i=3` has **issued** (latching `r1`)—otherwise a fast `i=6` could retire and clobber `r1` before `i=3` ever reads it. Similarly, `i=7` waits until `i=3` issues (`r2`), and `i=8` waits until `i=4` issues (`r3`).
- **WAW (Write-After-Write):** `i=9` (`mul r4, r1, r2`) writes `r4`, which `i=3` also writes and `i=4` reads, so `i=9` waits until `i=3` has **retired** and `i=4` has **issued** (note that for `i=6`, WAW with `i=0` is already satisfied once `i=3` issues, since `i=3` could not issue before `i=0` retired). Likewise, `i=10` waits until `i=4` has **retired** and `i=5` has **issued**.

Even with these register constraints, instructions can still overlap and finish out of order (for example, `i=0`, `i=1`, and `i=2` are independent loads, and `i=6` can start as soon as `i=3` issues—even while `i=3`, `i=4`, and `i=5` are still in flight). Depending on how instructions are issued, multi-issue Dataflow gives us two distinct regimes:

### In-Order Multi-Issue Dataflow (`1 = 2 ≠ 3`)

A multi-issue machine can keep multiple instructions in flight at once. If it issues them in program order—starting each instruction in sequence and stalling when an operand is not yet ready—then program order and issue order remain identical (`1 = 2`).

Retirement, however, diverges (`≠ 3`). Consider iteration `k=0` in our unrolled loop:

- `i=0` (`load r1, [A + 0]`), `i=1` (`load r2, [B + 0]`), and `i=2` (`load r3, [C + 0]`) have no dependencies on each other, so they issue in program order: `0 → 1 → 2`. The machine then stalls on `i=3` (`mul r4, r1, r2`) until both `r1` and `r2` arrive.
- Suppose `[A + 0]` misses in cache (slow), while `[B + 0]` and `[C + 0]` hit (fast). Then `i=1` and `i=2` finish and retire before `i=0`:

```txt
Program order (1): 0, 1, 2
Issue order   (2): 0, 1, 2
Retire order  (3): 1, 2, 0
```

Because there is no control-flow speculation, `i=1` and `i=2` commit their results to `r2` and `r3` immediately without waiting for `i=0`. This is already **partially out of order**: in-order issue, out-of-order retire.

### Out-of-Order Multi-Issue Dataflow (`1 ≠ 2 ≠ 3`)

If we let instructions start execution as soon as their operands and execution units are ready—regardless of where they sit in memory—then issue order breaks away from program order (`1 ≠ 2`).

Using the same unrolled loop (still without register renaming):

- Suppose `i=0` and `i=1` have retired so `i=3` (`mul r4, r1, r2`) **issues** (latching `r1` and `r2`), while `i=4` (`add r5, r4, r3`) is still waiting on a slow `i=2` (`load r3, [C + 0]`). Because `i=0` and `i=1` have retired and `i=3` has already read `r1` and `r2`, an out-of-order issuer does not stall behind `i=4`: it can issue `i=6` (`load r1, [A + 1]`) and `i=7` (`load r2, [B + 1]`) *before* `i=4` and `i=5`.
- Now suppose `i=2` and `i=3` retire, `i=4` issues and retires, and `i=5` (`store [C + 0], r5`) **issues** (latching `r5`), but the store itself is very slow to complete in memory. Because `i=3` and `i=4` have retired and `i=5` has already read `r5`, instructions `i=6` through `i=10` can all finish and retire while `i=5` is still in flight:

```txt
Program order (1): 4, 5, 6, 7, 8, 9, 10
Issue order   (2): 6, 7, 4, 5, 8, 9, 10
Retire order  (3): 4, 6, 7, 8, 9, 10, 5
```

Since retirement is still unconstrained by control-flow speculation, instructions retire whenever they finish (`≠ 3`). All three orders—program, issue, and retire—are now independent of one another.

## Multi-Issue Control-Flow (`1 = 3 ≠ 2`)

Now add the **Control Flow** tier (`jnz`, `jump as`, `to_addr`, and dynamic memory access) to a multi-issue machine. In [Post 1](/posts/expressiveness-of-dataflow-and-controlflow/), we showed that dynamic branching and dynamic addressing are interconvertible: dynamic branching reshapes **which nodes** exist in the dataflow graph, while dynamic addressing reshapes **which edges** connect them through memory.

To keep a multi-issue control-flow machine busy, it must speculate past both kinds of uncertainty (`1 ≠ 2`)—and either capability alone is enough to pull retire order back to program order (`1 = 3`).

### Dynamic Branching

Take our original loop, and replace the fixed bound `4` with a dynamic loop count `n` loaded from memory:

```ocaml
let n = !len in
for k = 0 to n - 1 do
  c.(k) <- a.(k) * b.(k) + c.(k)
done
```

Because `n` is only known at runtime, we can no longer unroll the loop into pure Dataflow. Instead, the program computes addresses dynamically (`to_addr`) and jumps backward with a dynamic branch (`jnz`) at the end of each iteration:

```txt
imm     rk, 0
load    rn, [N]           // dynamic loop bound (assume n >= 1)

L_loop:
add     t1, rk, A
to_addr a1, t1
load    r1, [a1]          // load a[k]
...
add     r5, r4, r3
store   [a3], r5          // store c[k]
add     rk, rk, 1         // k <- k + 1
sub     rt, rn, rk        // remaining = n - k
jnz     rt, L_loop        // jump back to L_loop if remaining != 0
```

Now trace the dynamic instruction stream across the boundary from `k=0` to `k=1`:

```txt
store   [a3], r5          // k=0, i=11
add     rk, rk, 1         // k=0, i=12 (rk becomes 1; independent of rn)
sub     rt, rn, rk        // k=0, i=13 (stalled on slow load rn, [N])
jnz     rt, L_loop        // k=0, i=14 (unresolved dynamic branch)

// Speculatively fetched by predicting jnz is taken (k=1):
add     t1, rk, A         // k=1, i=15 (speculative)
to_addr a1, t1            // k=1, i=16 (speculative)
load    r1, [a1]          // k=1, i=17 (speculative)
```

Suppose `load rn, [N]` misses in cache, stalling `i=13` and `i=14`, while `i=12` (`add rk, rk, 1`) has already retired so `rk = 1` is ready (and `k=0` has already freed `t1`, `a1`, and `r1`). Predicting that the loop will continue (`jnz` taken), the machine speculatively issues `i=15`, `i=16`, and `i=17` ahead of `i=13` and `i=14`.

Even if `i=15`–`i=17` finish computing first, they **cannot retire** yet: if `rn` turns out to be `1`, `rt` is `0`, `jnz` falls through out of the loop, and iteration `k=1` never existed. Their results must be buffered and only committed after `i=13` and `i=14` retire in program order (or squashed if the prediction was wrong):

```txt
Program order (1): 13, 14, 15, 16, 17
Issue order   (2): 15, 16, 17, 13, 14
Retire order  (3): 13, 14, 15, 16, 17
```

### Dynamic Addressing

Now strip `jnz` back out. Keep the fixed loop bound `0..3` so the loop unrolls completely with **zero dynamic branches**, and introduce `to_addr` only on the store destination via an index array `idx`:

```ocaml
for k = 0 to 3 do
  c.(idx.(k)) <- a.(k) * b.(k) + c.(k)
done
```

Unrolling `k=0` and the start of `k=1` gives a branch-free instruction stream:

```txt
// k=0
load    r1, [A + 0]       // k=0, i=0
load    r2, [B + 0]       // k=0, i=1
load    r3, [C + 0]       // k=0, i=2
mul     r4, r1, r2        // k=0, i=3
add     r5, r4, r3        // k=0, i=4  (retires; r1..r4 are now free)
load    rp, [IDX + 0]     // k=0, i=5  (slow: cache miss on idx[0])
add     tp, rp, C         // k=0, i=6  (stalled on rp)
to_addr ap, tp            // k=0, i=7  (stalled on tp)
store   [ap], r5          // k=0, i=8  (stalled on ap: target address unknown)

// k=1 (unrolled directly after k=0; no branch)
load    r1, [A + 1]       // k=1, i=9
load    r2, [B + 1]       // k=1, i=10
load    r3, [C + 1]       // k=1, i=11 (speculative: does ap == C + 1?)
```

Here, every instruction in `k=1` is guaranteed to exist—there is no branch to mispredict. Suppose `i=0`–`i=4` have retired (freeing `r1`–`r4`), while `i=5` (`load rp, [IDX + 0]`) misses in cache, stalling `i=6`, `i=7`, and `i=8` (`store [ap], r5`).

Until `ap` is computed, the machine does not know whether `i=8` writes to `[C + 1]`—that is, whether a **memory dependency edge** connects `i=8` to `i=11` (`load r3, [C + 1]`). Predicting no aliasing (`ap ≠ C + 1`), it speculatively issues `i=9`, `i=10`, and `i=11` ahead of `i=6`–`i=8`. Even if they finish first, they **cannot retire** until `ap` resolves in program order: if `idx.(0)` turns out to be `1`, then `ap = C + 1`, `i=11` read stale memory along the wrong dataflow graph, and its result must be rolled back:

```txt
Program order (1): 6, 7, 8, 9, 10, 11
Issue order   (2): 9, 10, 11, 6, 7, 8
Retire order  (3): 6, 7, 8, 9, 10, 11
```

## A grid meme: What is OoO

|                             | **Issue Purist** (`1 = 2`)                      | **Issue Neutral** | **Issue Rebel** (`1 ≠ 2`)                           |
| :-------------------------- | :---------------------------------------------- | :---------------- | :-------------------------------------------------- |
| **Retire Purist** (`1 = 3`) | **Single-Issue In-Order** (`1 = 2 = 3`)         | *Coming soon*     | **Multi-Issue Control-Flow** (`1 = 3 ≠ 2`)          |
| **Retire Neutral**          | *Coming soon*                                   | *Coming soon*     | *Coming soon*                                       |
| **Retire Rebel** (`1 ≠ 3`)  | **In-Order Multi-Issue Dataflow** (`1 = 2 ≠ 3`) | *Coming soon*     | **Out-of-Order Multi-Issue Dataflow** (`1 ≠ 2 ≠ 3`) |

<!-- 
| | **Issue Purist** (`1 = 2`) | **Issue Neutral** *(Static / Scoped)* | **Issue Rebel** (`1 ≠ 2`) |
| :--- | :--- | :--- | :--- |
| **Retire Purist** (`1 = 3`) | **Single-Issue In-Order** (`1 = 2 = 3`) — *"One at a time, as intended."* | **VLIW / Static Scheduling** — *"The compiler already reordered it—trust me."* | **Classic OoO CPU (ROB)** (`1 = 3 ≠ 2`) — *"Chaos inside, pretend it was in-order at commit."* |
| **Retire Neutral** *(Fences / Barriers)* | **In-Order + Non-Blocking Loads** — *"Line up at the door, sync at the fence."* | **GPU / SIMT + Scoreboard** — *"Overlap everything, meet at `bar.sync`."* | **Decoupled Access / Execute** — *"Address and value streams racing independently."* |
| **Retire Rebel** (`1 ≠ 3`) | **In-Order Multi-Issue Dataflow** (`1 = 2 ≠ 3`) — *"Enter in order, leave whenever you're done."* | **Systolic Array / CGRA** — *"What is a program counter?"* | **Out-of-Order Multi-Issue Dataflow** (`1 ≠ 2 ≠ 3`) — *"Program order is a social construct."* | -->

*(Notice the fifth mathematical partition of `{1, 2, 3}`—`1 ≠ 2 = 3`—is absent as a design regime. Tying retirement to a dynamic issue order rather than `1` neither recovers program causality for Control Flow nor frees execution for Dataflow; it only appears by coincidence inside `1 ≠ 2 ≠ 3` when every instruction happens to have identical latency.)*

Stepping back from hardware mechanisms, the three orders play fundamentally different roles:

- **Program order (`1`)** is a *total order* of description—how transitions are serialized into a linear stream.
- **Issue order (`2`)** is the order of *evaluation*—when a transition computes its result.
- **Retire order (`3`)** is the order of *commitment*—when a transition permanently mutates state.

In **Dataflow (first-order)**, both the nodes and the edges of the transition graph are fixed upfront. Execution is governed only by the *partial order* of data dependencies, never by the *total order* of encoding (`1`). Once transitions overlap, commitment (`3`) has no obligation to preserve `1` (`1 = 2 ≠ 3`), and freeing evaluation (`2`) as well erases `1` from execution altogether (`1 ≠ 2 ≠ 3`).

In **Control Flow (second-order)**, transitions dynamically reshape that graph—deciding whether subsequent transitions *exist* (dynamic branching) or which state dependencies *connect* them (dynamic addressing). Both bind validity back to `1`: whether transition `i` evaluated the right node on the right inputs is only settled after every prior second-order transition in `1` has resolved. A machine can still untether evaluation (`2`) from `1` by computing transitions speculatively (`1 ≠ 2`), **but it cannot untether commitment (`3`) from `1`**. Until the graph ahead of it is confirmed in program order, a completed transition is only a hypothesis, not a state change (`1 = 3`). What we call "out-of-order execution" in conventional CPU context (`1 = 3 ≠ 2`) is therefore only **partially out of order**—unordered in evaluation, strictly ordered in commitment, and dual to `1 = 2 ≠ 3`. 
