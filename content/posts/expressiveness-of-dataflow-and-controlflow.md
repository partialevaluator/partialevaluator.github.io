---
title: "The Expressiveness of Dataflow and Controlflow"
date: 1970-01-01T00:00:00Z
draft: false
summary: "Dataflow is a first-order transition of states; control flow is a second-order transition of dataflow. Using a minimal scalar machine, we show why dynamic addressing and dynamic branching are interconvertible, and why static branching cannot cross into dynamic control flow."
ShowToc: true
---

When we talk about the expressiveness of an abstract machine, the conversation usually stops at Turing completeness. If a machine can emulate a RISC-V core or run Haskell, we call it "expressive enough" and move on.

Turing completeness tells us what *can* be computed in principle, but it tells us almost nothing about how a machine structures computation, or what breaks when we strip a capability away. To study expressiveness more sharply, we need a vocabulary that separates **changing state** from **choosing how state changes**.

The central thesis of this post is simple:

- **Dataflow is a first-order transition:** it is a transition of states.
- **Control flow is a second-order transition:** it is a transition of dataflow.

## Defining Dataflow and Control Flow

To make this distinction concrete, we can define two contrasting regimes, a **dataflow machine** and a **control-flow machine**, based on whether the routing of data and instructions is fixed upfront or decided dynamically at runtime.

### The Dataflow Machine (First-Order)

A pure **dataflow machine** executes state-to-state transitions over a fixed stream of instructions. Values are read, combined, moved, and written along predetermined paths. Crucially, a pure dataflow machine **cannot do dynamic branching** and **cannot do dynamic address computation** (it has no Address Generation Units). Without dynamic branching, the sequence of active transitions is fixed rather than conditionally diverted. Without dynamic address computation, the slots in registers or memory that an instruction touches are static rather than selected at runtime.

### The Control-Flow Machine (Second-Order)

A **control-flow machine** introduces two dynamic capabilities on top of a dataflow machine: **dynamic branching** and **dynamic address generation**.

- **Dynamic branching** lets runtime state decide *which* instruction executes next.
- **Dynamic address generation** lets runtime state decide *which* memory location a load or store accesses, or *which* target a jump lands on.

In both cases, the machine is no longer just updating state values in place, it is **reshaping which dataflow transitions happen**. That is what makes control flow a second-order transition.

### Static vs. Dynamic Branching

Not every jump in a program is true second-order control flow. Consider a loop that repeats a block of code 100 times. Although it uses a branch instruction at the machine level, the path it takes is completely deterministic: we could unroll it into 100 sequential copies of the body and eliminate the branch altogether.

Deterministic (static) branching is purely syntactic sugar for code size; the underlying dataflow graph is still fixed upfront. Dynamic branching, where a runtime value determines whether a branch is taken, cannot be unrolled away.

The same boundary separates static addressing from dynamic addressing. Accessing a fixed offset like `[base + 4]`, or even sweeping sequentially through `a[0]` to `a[99]` inside a fixed-bound loop, may still rely on address arithmetic in hardware, yet every memory slot it touches is completely predetermined before execution begins. Once the loop is unrolled, each load or store collapses into a hardcoded constant address, leaving the underlying wiring fixed upfront. Dynamic addressing, indexing `mem[i]` with a runtime-computed value, or following a pointer whose target depends on input data, cannot be resolved away: the runtime value itself chooses which memory slot enters the dataflow.

To make it concrete, and to show that pairing addressing with branching is not an arbitrary convention, we need a small, well-defined machine where we can inspect these mechanisms directly. Next, we introduce a minimal scalar machine and use it to demonstrate explicit translations at both tiers: between static addressing and static branching, as well as between dynamic addressing and dynamic branching.

## A Minimal Scalar Machine as a Laboratory

To test these definitions without getting bogged down in hardware quirks, we can define a minimal scalar machine. The goal is a model that is sufficiently abstract to analyze cleanly, adequately concrete to feel like a real architecture, and structured so it can later scale to vector and tensor machines.

### Machine State and Types

The machine has two arbitrary-sized, word-indexable stores, **registers** and **memory**, which together form the machine state. Every word belongs to one of two primitive types:

- **`value`**: raw data that participates in arithmetic.
- **`address`**: a location handle used to index memory or target jumps.

There are no sub-word vectors and no commitment to specific bit widths (no `int16`, `int64`, or `float32` distinctions yet).

### Instruction Set

The instruction set is split into two nested tiers, plus termination. The Dataflow core has fixed wiring, every memory slot and execution trace is known before the program starts. The Control Flow extension adds every instruction that lets a runtime value alter that wiring.

1. **Dataflow**
   All operations mutate `value` registers along paths fixed statically at compile time (let `R[r]` denote register `r`, `M[a]` memory word `a`, and `c`, `base`, `stride`, `N` compile-time constants):
   - **Arithmetic & Logic:** Standard ALU operations taking `value` registers and writing to a `value` register.
     ```txt
     op rd, rs1, rs2                 // R[rd] ← op(R[rs1], R[rs2]),  op ∈ {add, sub, and, cmp, ...}
     ```
   - **Immediate Load:** Loading a compile-time constant into a `value` register (register copy is redundant since it is just adding `0`).
     ```txt
     imm rd, c                       // R[rd] ← c
     ```
   - **Static Memory Access (a):** Reading and writing hardcoded constant addresses, never a computed register.
     ```txt
     load  rd, [c]                   // R[rd] ← M[c]
     store [c], rs                   // M[c]  ← R[rs]
     ```
   - **Deterministic Control (Syntactic Sugar):** Fixed-bound loops and unconditional jumps to static labels. A backward `jump L` creates an infinite loop (much like a streaming dataflow pipeline running forever), which is still completely deterministic: no runtime value ever chooses the next instruction, and the execution trace is fixed upfront (unrollable into a finite straight-line graph for `repeat`, or an infinite periodic one for backward `jump L`).
     ```txt
     repeat k in 0..N { B(k) }       // unrolls to B(0); B(1); ...; B(N - 1)
     jump L                          // PC ← L  (static label L; backward jumps form infinite loops)
     ```
   - **Static Memory Access (b) (Syntactic Sugar):** Inside a `repeat` block, `load` and `store` addresses may depend on the deterministic loop index `k`. Because every value of `k` from `0` to `N - 1` is known upfront, unrolling the `repeat` block collapses each indexed access into Static Memory Access (a), without ever depending on a runtime `value` register.
     ```txt
     load  rd, [base + stride * k]   // R[rd] ← M[base + stride * k],  0 ≤ k < N
     store [base + stride * k], rs   // M[base + stride * k] ← R[rs],  0 ≤ k < N
     ```

   Crucially, this tier has no `address` registers, no `value` → `address` conversion, and no way for a runtime value to influence which instruction or memory slot runs next.
2. **Control Flow**
   Built on top of the Dataflow core, we introduce `address` registers (let `A[a]` denote address register `a`) and allow runtime values to dynamically route data and execution:
   - **Dynamic Address Generation (Data Routing):** Converting explicitly between `value` and `address` registers (so all address arithmetic stays in the `value` ALU), plus indirect memory access through an `address` register.
     ```txt
     to_addr  ad, rs                 // A[ad] ← to_addr(R[rs])
     to_value rd, as                 // R[rd] ← to_value(A[as])
     load     rd, [as]               // R[rd] ← M[A[as]]
     store    [as], rs               // M[A[as]] ← R[rs]
     ```
   - **Dynamic Branching (Instruction Routing):** Conditional jumps driven by a runtime `value` register and indirect jumps targeting an `address` register.
     ```txt
     jnz  rs, L                      // PC ← L if R[rs] ≠ 0, else PC + 1
     jump as                         // PC ← A[as]
     ```
3. **Termination:**
   - `exit`

## Why Dynamic Addressing Is Secretly Control Flow

In our minimal scalar machine, **dynamic branching and dynamic addressing are interconvertible**.

### 1. Dynamic Branching → Dynamic Addressing

Imagine stripping address computation out of the machine so every `load` and `store` can only target a hardcoded, static address. You can still emulate a dynamic read `mem[base + i]`, you just have to unroll it into a chain of conditional branches:

```txt
// Emulating: load r, [base + i]  (for i in 0..2)
// Only static memory accesses and branches are used:

sub  t, i, 0           // t == 0 iff i == 0
jnz  t, L_check_1
load r, [0]            // hardcoded static slot for base + 0
jump L_done            // static unconditional jump

L_check_1:
sub  t, i, 1
jnz  t, L_check_2
load r, [1]            // hardcoded static slot for base + 1
jump L_done

L_check_2:
load r, [2]            // hardcoded static slot for base + 2

L_done:
```

(A dynamic write `store [base + i], val` unrolls in the exact same way.) A dynamic load `load r, [base + i]` is simply a hardware-compressed branch tree.

### 2. Dynamic Addressing → Dynamic Branching

Now flip it. Imagine stripping out conditional branches (`jnz`) while keeping dynamic addressing. Assume `cond` is a runtime `value` normalized to `0` (false) or `1` (true). Even without a single conditional branch instruction, we can recover conditional reads, conditional writes, and full conditional dispatch:

**Conditional Select (`r = cond ? y : x`)**

Place both candidates at contiguous static slots and use `cond` as a dynamic offset to route the load:

```txt
// Setup: place both candidates at contiguous static addresses
store [base + 0], x
store [base + 1], y

// Dynamic addressing replaces the if/else branch
addr = to_addr(base + cond)   // base + 0 if false, base + 1 if true
load r, [addr]                // r now holds x or y
```

**Conditional Store (`if (cond) mem[target] = new_val`)**

Conditional branching doesn't just pick data, it can suppress a side effect. Dynamic addressing emulates that too, by routing the store to either the real target or a throwaway scratch slot:

```txt
// Setup: a 2-entry address table at static slots
store [table + 0], scratch    // dummy sink
store [table + 1], target     // real destination

// Route the write destination dynamically
entry_addr = to_addr(table + cond)
load dest_addr, [entry_addr]  // loads scratch if 0, target if 1
store [dest_addr], new_val    // either commits to target or discards to scratch
```

**Conditional Branching (`if (cond) goto L1 else goto L0`)**

With even a single unconditional indirect jump, dynamic addressing recovers full conditional control flow via a 2-entry jump table:

```txt
// Setup: store instruction addresses in a static table
store [jtable + 0], L0
store [jtable + 1], L1

// Dispatch without a conditional branch instruction
entry_addr = to_addr(jtable + cond)
load next_pc, [entry_addr]
jump next_pc
```

Notice what happened in all three cases: we never asked the machine to evaluate a conditional branch. We only converted a runtime value into an address (`base + cond`), and the memory system did the routing for us.

Taken together, the two translations show that dynamic branching and dynamic addressing express the same second-order capability from opposite sides of the machine. Dynamic branching fixes the memory slots inside each instruction and lets a runtime value steer which instruction executes next (`PC`); dynamic addressing fixes the instruction stream and lets a runtime value steer which memory word enters the computation (`M[A[as]]`). Because either mechanism can reconstruct the other, removing conditional branches alone is not enough to restrict a machine to pure dataflow. As long as `to_addr` lets a runtime `value` index memory or `PC`, the dataflow graph itself remains dynamic at runtime.

## Why Static Branching Cannot Simulate Dynamic Branching

We just saw that within Control Flow, dynamic branching and dynamic addressing are interconvertible. What about across the boundary between tiers? Can pure Dataflow (with `repeat` and static `jump L`) simulate dynamic branching?

There is an important nuance here. If a branch or lookup is **bounded (compile-time constant upper limit)** ahead of time, pure Dataflow actually *can* emulate it in the `value` domain using arithmetic masking (assuming `cond` is normalized to `0` or `1`):

```txt
// Bounded conditional select in pure Dataflow (no jnz, no to_addr):
// r = cond ? y : x
r = cond * y + (1 - cond) * x

// Bounded dynamic read in pure Dataflow (O(N) scan over 0..N-1):
acc = 0
repeat k in 0..N {
    load x, [base + k]
    eq  = (i == k)             // 1 if i == k, else 0
    acc = acc + eq * x
}
```

Notice what happens in both snippets: the dataflow graph itself never changes. Pure Dataflow can only fake selection by executing **every** branch or touching **every** candidate memory slot, then zeroing out the unwanted results. It pays `O(N)` work instead of `O(1)` and can never skip an untaken path.

Where static branching hits an absolute wall is **unbounded, data-dependent iteration and termination**, such as a `while (cond)` loop or conditional `exit`. Because every pure Dataflow program has an execution trace fixed before its inputs arrive, only two outcomes are possible:

- It terminates after a hardcoded constant number of steps `T`, independent of the input values (making it equivalent to a fixed-size combinational circuit).
- It hits a backward static `jump L` and loops forever without ever reaching `exit`.

A pure Dataflow machine can never decide *how many steps to run* or *when to stop* based on runtime state. No translation from static branching can recover general `while` loops or Turing completeness. That is why the split between Tier 1 (Dataflow) and Tier 2 (Control Flow) marks a genuine jump in expressiveness, not merely a syntactic convenience.

## Looking Ahead: From Scalars to Vectors and Tensors

To be continued.
