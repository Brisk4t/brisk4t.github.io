---
title: ESP-MLIR
description: Making an Xtensa SIMD Assembly Compiler in MLIR.
longDescription: Making an Xtensa SIMD Assembly Compiler in MLIR.
pubDate: 2026-12-09T12:30:00Z
heroImage: https://raw.githubusercontent.com/Brisk4t/ESP-MLIR/raw/main/images/MLIRESP.png
tags: [MLIR, Compilers, AI, ESP32]
links:
  - {label: ESP-MLIR Github, url: https://github.com/Brisk4t/ESP-MLIR}
pinned: true
---

<div align="center">

<h1>
ESP-MLIR
<br>
<sub>An MLIR compiler that generates ESP32-S3 vector PIE kernels.


![MLIRESP](https://raw.githubusercontent.com/Brisk4t/ESP-MLIR/raw/main/images/MLIRESP.png)


</div>

<div align="center">

<a href="https://www.espressif.com/"><img src="https://img.shields.io/badge/Espressif-E7352C.svg?style=for-the-badge&amp;logo=espressif&amp;logoColor=white&amp;logoSize=auto" alt="Espressif"></a> <a href="https://llvm.org/"><img src="https://img.shields.io/badge/LLVM-262D3A.svg?style=for-the-badge&amp;logo=llvm&amp;logoColor=white&amp;logoSize=auto" alt="LLVM"></a> <a href="https://mlir.llvm.org/"><img src="https://img.shields.io/badge/MLIR-1B466C.svg?style=for-the-badge&amp;logoSize=auto" alt="MLIR"></a> <img src="https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white&logoSize=auto" alt="C++"/>  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3776AB.svg?style=for-the-badge&amp;logo=python&amp;logoColor=ffdd54&amp;logoSize=auto" alt="Python"></a>

The ESP32-S3 has vector SIMD instructions for DSP / ML workloads but they are not exposed through the vendor API. The only option to use them is to either write custom assembly or use ESP-DL, the high-level wrapper around it. Even then not all operators are supported through these.

**ESP-MLIR** aims to bridge the gap between the vendor-specific assembly instructions and higher level code (just MLIR dialects right now) by emitting .S and .h files that can be imported into programs with bespoke kernel op requirements. 

</div>

# What are these words?

While working on my final assignment for a compiler design course at university, I ended up asking my professor if using MLIR to emit optimized assembly for vendor-specific instructions was a good use case. 

Turns out it was, and there are existing projects like [IREE](https://iree.dev/) that aim to do exactly this in a far more polished way. 

However, if you've seen any of my other projects, doing things the polished way isn't my thing. I wanted to push things to the limit to learn as much as possible. 

I decided I wanted to find out how far I could push my favorite MCU the ESP32-S3. Espressif claimed that the tiny chip was made for "Edge AI" applications, and that already set off more than a few alarms in my head. Usually all that means is that there's a half-baked ML-like library that mayyyyyyyybe runs an image classifier like YOLOv3 or something else equally archaic. 

Alas, that was indeed the case (sorta). 


# The ESP32-S3 and Xtensa PIE

[The ESP32S3 Technical Reference](https://documentation.espressif.com/esp32-s3_technical_reference_manual_en.pdf) actually does detail several vector SIMD operations and vector registers. These are part of their `PIE - Platform Instruction Extensions` which is a Espressif's marketing/engineering term for SIMD instructions similar to ARM's `NEON` and RISC-V's `RISC-V "V"`.

![XtensaPIE](/blog/espmlir/esppie_doc.png)

While they are only capable of basic INT-8 arithmetic acceleration it isn't a complete lie I guess. However this isn't exactly great. 

Modern LLMs (broadly anything that uses [attention](https://en.wikipedia.org/wiki/Attention_(machine_learning))) largely use floating-point operations, so the int-only Xtensa PIE wasn't going to be a clean fit.

The SIMD (Single Instruction Multiple Data) operations and the vector registers do still have a place here though.

# And someone's already done it

While I was investigating this, [Andris Gauračs already published](https://github.com/andrisgauracs/whistle-esp32) a project that ran [Cactus Compute's Whistle Speech-to-Text model](https://cactuscompute.com/blog/whistle) on an ESP32-S3.

> "Welp, guess its time to move on."
>
> \- Me

Or so I thought. But before throwing in the towel, I decided to take a look at the engine from Andris' repo to see if it actually used any PIE acceleration. To my surprise, it didn't. All the kernels used raw c. 

> BINGPOT!
>
> \- Also me.

# So what do we do about this

Now that I had a reason to write the Assembly PIE kernels, I went hunting for Espressif's own API. 
[ESP-DL](https://github.com/espressif/esp-dl) does have some of these kernels ready to use. However they're very NN focused and don't contain much of what we need to get Whistle running any faster. 

So I had 2 options:

1. Write the remaining Whistle operations by hand in assembly (fun but tedious).
2. Use MLIR to write the high-level operations in CPP and emit the ESP32-S3 optimized assembly.

You can probably guess which one I picked.


# Step 1: Create the Dialect
# Step 2: Lowerings
# Step 3: Allocating Registers
# Step 4: Assembly Time

# Results (Preliminary)

Against hand written kernels the MLIR-generated assembly handily beats every operator that can take advantage of the ESP32-S3's vector instructions.

**ESP-MLIR shows a mean improvement of ~3.5x as benchmarked with `/benchmarker`**

More optimized MLIR kernels might fare better, however I'm leaning toward adding Torch-MLIR support so that kernels themselves don't need to be written in MLIR dialects.

![Speedup](https://raw.githubusercontent.com/Brisk4t/ESP-MLIR/raw/main/images/Benchmarker.png)

## Getting Started

The compiler can output two files:

- `ee_kernels.S`: the kernels, as assembly the ESP-IDF toolchain accepts
- `ee_kernels.h`: their C declarations, with each buffer's shape

```text
compiler/      the MLIR compiler: kernel builders → passes → .S and .h
benchmarker/   ESP-IDF firmware that checks and times the kernels on a board
```

To start benchmarking things, you will need an ESP32-S3, preferably an **N16R8** (16MB QSPI flash and 8MB PSRAM) if you also plan on running a small STT transformer model on it. 
