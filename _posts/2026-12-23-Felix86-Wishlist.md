---
layout: post
title: The felix86 hardware feature wishlist
snow: true
---

It's almost Christmas! This Christmas, we want some good RISC-V hardware. 

Here's a list of all hardware features that would help with x86 emulation on RISC-V. A lot of these features have many other use cases, of course.

<img class="hide-on-mobile" src="{{ site.baseurl }}/images/felix86NoThoughtsSanta.webp" alt="Felix and Pebbles wearing Santa hats" style="position: fixed; right: 5vw; bottom: 0; max-width: 12vw; pointer-events: none"/>

# The existing or upcoming bits

### Dynamic TSO

A lot of games rely on TSO emulation. Apple solved this in their M-series chips during their transition from x86 to ARM with a toggleable TSO mode.
RISC-V has a similar extension called `Ssdtso`. This is a very important extension for accurate and performant x86 emulation. RISC-V is actually better positioned than ARM in this case, as it has an extension, whereas there's no standard ARM extension that does the same.

Unfortunately this extension gets [a lot of pushback](https://lkml.iu.edu/2601.0/06171.html) with concerns such as app developers being lazy and enabling TSO, leading to fragmentation. While true, hardware that implements such an extension and allows userspace software to switch to it will enjoy much faster x86 emulation.

It is important to note that dynamic TSO gives us proper x86 semantics. Alternatives like `Zalasr`, which can be used for accelerating TSO emulation, fall short due to lacking RCpc acquire loads.

### 48-bit address space

Lots of x86 programs assume a 48-bit address space. From games like DEATH STRANDING to stuff like proot or Easy Anti-Cheat.

### Unaligned atomics

The perfect scenario for felix86 would be allowing unaligned atomics, even if they cross cache lines, as do both Intel and AMD x86 processors. The second best option would be within a 64-byte boundary. Cross cache line atomics are very rare in x86 programs, so allowing unaligned atomics within a cache line would help a lot.

### 128-bit CAS

This exists in the `Zacas` extension, which (unfortunately) isn't mandatory in RVA23. A bunch of games use `CMPXCHG16B` all the time. We currently emulate them with striped locks, which aren't atomically correct with regards to other memory operations, but are good enough to get a bunch of games to work.

### 8 and 16-bit AMOs

Those are needed not only for performance, but 16-bit AMOs are also necessary for accesses that cross the `LR.D` boundary, when in combination with unaligned atomics support. There's the `Zabha` extension for it.

### PEXT/PDEP equivalents

For emulating PEXT/PDEP obviously, but also has many other uses. There's a fast track extension for this called `Zvbec`.

# Things we'll likely have to wait many years for

### `vfround.v`

This is the world's most obvious instruction. You want to round, but converting from float to int and back to float may overflow/underflow, so you have a rounding instruction instead of handling those cases in software. It exists on x86 and ARM because it's clearly useful, however it doesn't exist on RISC-V because... I don't know. You have `fround` but not `vfround.v`, it's completely unreasonable. It [was also suggested](https://github.com/riscvarchive/riscv-v-spec/issues/773) multiple times during ISA development. Anyway, no such instruction exists, we'll be stuck with hardware without it for a long time.

### FTZ/DAZ

Assuming denormals are zero or flushing result to zero is way faster to do in hardware than with software checks on every floating point SIMD instruction. ARM has a DAZ equivalent in `FEAT_AFP`, and had FTZ since ARMv8.

### x86 NaN propagation

Passing through the NaNs in operations is again much faster to do in hardware than software. As expected, it is one of the ARM `FEAT_AFP` features.

### Denormal exception bit

RISC-V has the IEEE-754 exception bits, but x86 has an extra one for when a denormal is an input to an instruction. It's much faster to do this check in hardware and set a bit than in software for every SSE/AVX floating point operation. And yes, `FEAT_AFP` covers this too.

### Agnostic zeroing of masked or tail bits

ARM in this case had the opposite problem, they wanted a way to preserve the upper bits, and they got it with `FEAT_AFP`. On RISC-V there's no way to zero masked or tail bits. Zeroing masked bits would help with AVX-512 emulation or with AVX instructions like `VMASKMOVPS`. Zeroing tail bits would help with zeroing the top bits during AVX operations on XMMs.

### Better shuffling instructions

We go through a lot of trouble of emulating shuffles in as few instructions as possible, and yet some x86 shuffles still take multiple `vrgather.vv` instructions to emulate. Shuffling instructions that embed the immediate in the instruction itself like `PSHUFD` does would be useful.

### Single-instruction far jumps

`J` can only branch +-1MiB. Multiple instruction branches are not safe to replace while other threads are potentially running them (which is the case on block linking/unlinking/relinking). `Zijf` adds +-8MiB branches, which are not wide enough for large shared code caches. ARM has +-128MiB single-instruction branches, x86 has +-2GiB. RISC-V could get very big ones with 48-bit instructions, but that will take a long time until we see it in hardware. See [this comment](https://github.com/riscv/riscv-isa-manual/pull/3269#issuecomment-6352588044) for a more detailed explanation as to why we need it.

# We're never ever getting these but we can dream

The things in this list are quite crazy ideas, and it's hard to imagine them being ratified.

### FPU signaling exceptions, and denormal exceptions

RISC-V chose to not have FPU exceptions. If we want to accurately emulate those we'll have to pay the price. Luckily it is very rare they are needed.

### FEAT_RPRES equivalent

Formally "increased RCP and RSQRT precision", this ARM extension makes the reciprocal and reciprocal square root instructions behave exactly like Intel CPUs. I can't see this ever getting ratified. This would be a good candidate for a custom extension, as an opt-in mode. Rosetta 2 uses this to get perfect RCP/RSQRT emulation for free.
