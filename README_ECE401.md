# ECE 401 Victim Cache Project

## Project Overview

This project reproduces the central victim-cache idea from:

Norman P. Jouppi, “Improving Direct-Mapped Cache Performance by the
Addition of a Small Fully-Associative Cache and Prefetch Buffers,”
Proceedings of the 17th Annual International Symposium on Computer
Architecture (ISCA), 1990.

The implementation adds a custom C++ `VictimCache` SimObject to gem5.
It is placed between a direct-mapped L1 cache and the memory bus. Blocks
displaced from L1 are inserted into the fully-associative victim cache.
When an L1 miss hits in the victim cache, ownership is transferred back
to L1, implementing an exclusive swap.

This is not only a configuration of the built-in cache. The project adds
a dedicated gem5 cache component, strict exclusivity validation, and
victim-cache-specific statistics.

## Implemented Features

- RV64 gem5 syscall-emulation baseline.
- `RiscvTimingSimpleCPU` running at 1 GHz.
- Separate 4 KiB direct-mapped L1 instruction and data caches.
- 16-byte cache lines, matching Jouppi’s baseline.
- Configurable 1, 2, 4, or 8-entry fully-associative victim cache.
- Clean and dirty displaced-block handling.
- Strict validation that a victim hit transfers the block out of the
  victim cache.
- Custom statistics:
  - `victimHits`
  - `victimMisses`
  - `insertions`
  - `swaps`
- Targeted clean, dirty, and configurable conflict-set workloads.
- Automated parameter sweep and CSV generation.
- Automated performance and Figure 3-5 trend plots.

## Tested Environment

- Apple Silicon MacBook Pro
- macOS
- 10 CPU cores
- 24 GiB memory
- gem5 26.0.0.0
- Base gem5 commit:
  `9d368896ce119c17e1289dcbb18f33624724b843`
- Apple Clang 21.0.0
- SCons 4.11.1
- RISC-V GCC 16.2.0

## Install Dependencies on Apple Silicon macOS

Install Homebrew first if it is not already installed. Then install the
required packages:

```bash
brew install \
    scons \
    m4 \
    protobuf \
    python@3.15 \
    riscv64-elf-binutils \
    riscv64-elf-gcc

```

Confirm the required tools:

```bash
clang --version
python3 --version
scons --version
m4 --version
protoc --version
riscv64-elf-gcc --version
```

## Build gem5

From the root of the gem5 repository:

```bash
scons build/RISCV/gem5.opt -j6
```

The completed simulator is:

```text
build/RISCV/gem5.opt
```

Warnings about KVM, Capstone, HDF5, libpng, or tcmalloc do not prevent
the RISC-V syscall-emulation experiments used by this project.

## Run the Automated Conflict Sweep

The experiment script compiles four RISC-V conflict workloads and runs
the baseline plus 1, 2, 4, and 8-entry victim-cache configurations:

```bash
python3 scripts/ece401/run_conflict_sweep.py
```

The script evaluates cyclic same-index working sets containing 2, 3, 5,
and 9 conflicting blocks. It performs 20 gem5 simulations in total.

The generated CSV file is:

```text
results/ece401_conflict_sweep/summary.csv
```

The `results/` directory and compiled workload binaries are intentionally
ignored by Git because they can be regenerated.

## Generate the Plots

Create an isolated Python environment and install Matplotlib:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install matplotlib
```

Generate the plots:

```bash
.venv/bin/python scripts/ece401/plot_conflict_sweep.py
```

The generated plots are:

```text
results/ece401_conflict_sweep/victim_cache_sweep.png
results/ece401_conflict_sweep/victim_cache_sweep.pdf
results/ece401_conflict_sweep/jouppi_figure_3_5_reproduction.png
results/ece401_conflict_sweep/jouppi_figure_3_5_reproduction.pdf
```

The Figure 3-5 reproduction plots the percentage of synthetic conflict
misses removed as the victim-cache entry count increases.

## Focused Verification Tests

### Clean Conflict Test

Compile:

```bash
riscv64-elf-gcc \
    -march=rv64gc \
    -mabi=lp64d \
    -O2 \
    -nostdlib \
    -static \
    -msmall-data-limit=0 \
    -fno-pic \
    -Wl,--no-relax \
    -Wl,-e,_start \
    -Wl,-Ttext=0x10000 \
    -o workloads/ece401/conflict_test \
    workloads/ece401/conflict_test.c
```

Run the baseline:

```bash
./build/RISCV/gem5.opt \
    -d results/baseline_conflict \
    configs/ece401/baseline_riscv.py \
    workloads/ece401/conflict_test
```

Run the 1-entry victim cache:

```bash
./build/RISCV/gem5.opt \
    -d results/victim1_conflict \
    configs/ece401/victim_riscv.py \
    workloads/ece401/conflict_test \
    --victim-entries 1
```

### Dirty Conflict Test

Compile:

```bash
riscv64-elf-gcc \
    -march=rv64gc \
    -mabi=lp64d \
    -O2 \
    -nostdlib \
    -static \
    -msmall-data-limit=0 \
    -fno-pic \
    -Wl,--no-relax \
    -Wl,-e,_start \
    -Wl,-Ttext=0x10000 \
    -o workloads/ece401/conflict_write_test \
    workloads/ece401/conflict_write_test.c
```

Run:

```bash
./build/RISCV/gem5.opt \
    -d results/victim1_conflict_write \
    configs/ece401/victim_riscv.py \
    workloads/ece401/conflict_write_test \
    --victim-entries 1
```

Inspect the custom statistics:

```bash
grep -E \
"victimHits|victimMisses|insertions|swaps" \
results/victim1_conflict_write/stats.txt
```

## Source Changes

The project-specific implementation is contained in:

- `src/mem/cache/victim_cache.hh`
  - Defines the custom C++ victim-cache component and statistics.
- `src/mem/cache/victim_cache.cc`
  - Enforces full associativity and exclusive transfer behavior.
  - Counts hits, misses, insertions, and swaps.
- `src/mem/cache/Cache.py`
  - Registers the `VictimCache` SimObject.
- `src/mem/cache/SConscript`
  - Adds the component to the gem5 build.
- `configs/ece401/caches.py`
  - Defines the L1 and ECE 401 victim-cache configuration classes.
- `configs/ece401/baseline_riscv.py`
  - Defines the matched RISC-V baseline.
- `configs/ece401/victim_riscv.py`
  - Defines the modified system and the `--victim-entries` option.
- `workloads/ece401/`
  - Contains focused clean, dirty, and configurable conflict workloads.
- `scripts/ece401/`
  - Contains the experiment and plotting scripts.

## Key Directed-Test Results

| Conflict blocks | Required entries | Baseline cycles | Victim-cache cycles | Speedup |
|---:|---:|---:|---:|---:|
| 2 | 1 | 2,273,339 | 320,383 | 7.10x |
| 3 | 2 | 3,385,430 | 460,506 | 7.35x |
| 5 | 4 | 6,279,341 | 1,360,559 | 4.62x |
| 9 | 8 | 11,212,232 | 2,400,787 | 4.67x |

When the victim cache is large enough, nearly all non-compulsory
same-index conflict misses are removed. When it is too small, it can
produce no hits and slightly reduce performance because of the added
lookup latency.

## Relationship to Jouppi Figure 3-5

The project reproduces the central trend of Jouppi Figure 3-5: additional
victim-cache entries remove conflicts involving progressively larger
sets of blocks.

The numerical values are not expected to match the 1990 paper exactly.
The paper used six long application traces and a different processor and
memory hierarchy. This project uses RV64 gem5 execution and deterministic
synthetic conflict sets. Therefore, the synthetic results form sharp
capacity thresholds, while the original benchmark curves improve more
gradually.

## Repository

[View the ECE 401 Victim Cache project on GitHub](https://github.com/orientation10/ECE401-Victim-Cache)

## Team Contributions

- **Zhuoran Liu** reviewed Jouppi’s paper and developed the victim-cache design and gem5 integration.
- **Shuangshi Qi** prepared the conflict workloads, ran the parameter sweep, and generated the performance and memory-traffic plots.
- **Zexuan Li** validated the RV64 gem5 setup on WSL2 and contributed to the final report and presentation.
