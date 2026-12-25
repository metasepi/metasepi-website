---
title: Formal methods in practice for OS kernel development
description: Starting from real defects, and choosing between Z3, TLA+ and herdtools7 to keep them from coming back
tags: takibi, kernel, formal, z3, tlaplus, herdtools7
---

I prepared a 30-minute talk for [Proof Summit 2026](https://proof-summit.connpass.com/event/415499/) in Tokyo on December 26, 2026. The slides are below.

<div class="slide-deck">
  <iframe src="/doc/talks/2026-12-26-proof-summit/index.html"
          title="Formal methods in practice for OS kernel development -- Detecting defects with Z3, TLA+ and herdtools7"
          loading="lazy"
          allow="autoplay; fullscreen"
          allowfullscreen></iframe>
</div>

<p class="slide-deck-links">
  <a href="/doc/talks/2026-12-26-proof-summit/index.html">Open slides in a new tab</a>
  &middot;
  <a href="/doc/talks/2026-12-26-proof-summit/slides.pdf">Download PDF</a>
  &middot;
  <a href="https://github.com/takibi-lang/takibi/tree/main/docs/talks/2026-12-26-proof-summit">View Markdown source</a>
</p>

Case studies of formal methods often pick a method, apply it, and report the bugs it found. This talk goes the other way: **a defect comes first, and then I choose the cheapest method that keeps the whole class from coming back**.

The defects come from [Takibi](https://github.com/takibi-lang/takibi), a language and a Linux-compatible kernel that I am building together. Three tools appear, each looking at a different layer.

## Z3: values

The Takibi compiler omits a bounds check when it can infer that an index is in range. It once judged `max(a - b, 0)` safe for unsigned integers, forgetting that the subtraction wraps around. A compiler test had even pinned the wrong answer as correct.

Now the compiler writes its range decisions out as SMT-LIB, and Z3 re-checks them. On its first day, this found another defect, in constant division.

## TLA+: the order of steps

A shell slept on although its input had arrived: a lost wakeup. Each step was correct, and only the order was wrong. The same gap turned up in other places, so I started to model such protocols in TLA+ and let the TLC model checker try every order.

The models had problems of their own. One defect sat in a path that a model had listed as omitted, without saying why. Another model passed without checking anything, because its device was never handed a DMA buffer. Both led to new automated checks.

## herd7: memory ordering

This one was proactive. My TLA+ models assume that steps happen in the order written, and QEMU does not reproduce weak memory ordering defects, so neither could see such a defect in a lock-free log. herd7, part of herdtools7, tells whether the Arm memory model allows a bad result. Weaken a single instruction, and its answer changes from `Never` to `Sometimes`.

## Lessons so far

- **Start from defects**, not from a method.
- **Choose the cheapest method first.** If types can express it, use types. Of the 474 kernel defects that got a prevention measure, only 7% ended up at model checking.
- **Keep broken versions.** A check that passes proves little until the version with the old defect fails.
- **Notice drift.** A model is useful only while it matches the code, so the build should stop when they part. Write down what you still trust, too.

None of this proves the whole kernel correct. The aim is to approach high quality at a realistic cost, one prevented defect class at a time.

## Resources

- [Takibi](https://github.com/takibi-lang/takibi)
- [Z3](https://github.com/Z3Prover/z3)
- [TLA+](https://lamport.azurewebsites.net/tla/tla.html)
- [herdtools7](https://github.com/herd/herdtools7)
