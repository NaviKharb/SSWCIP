SSWCIP: Synchronization Sensitive WCIP Extension for Multi-Core Chronos
Overview

SSWCIP (Synchronization Sensitive Worst-Case Interference Placement) is an extension to the Multi-Core Chronos framework for performing  Worst-Case Execution Time (WCET) analysis in multicore systems.

This repository contains the implementation of the SSWCIP approach developed by extending the original Multi-Core Chronos tool. The implementation introduces modifications to the cache analysis and execution flow to support shared cache-aware WCET estimation.

Implementation

The SSWCIP, IP, WCIP and CCN approach has been implemented by modifying the following source files:

Multi-CoreChronos/
└── sudiptac-multi-core-chronos-59ac6dedee45/
└── chronos-multi-core-final/
└── est/
├── sharedcache.c
└── main.c



These files contain the core implementation of the proposed and baseline approaches.

The corresponding compiled object files are also provided for convenience.

Location of object files:

Multi-CoreChronos/
└── sudiptac-multi-core-chronos-59ac6dedee45/
└── chronos-multi-core-final/
└── est/
├── sharedcache.o
└── main.o

These object files correspond to the modified source files implementing the proposed and baseline approaches.

Extended Benchmark Programs

The benchmark programs used for evaluating the SSWCIP implementation are included in this repository.

Location:

Multi-CoreChronos/
└── sudiptac-multi-core-chronos-59ac6dedee45/benchmarks

The benchmark suite has been extended to support experiments performed for the proposed SSWCIP methodology.


## Synchronization-Sensitive Partition Metadata

The SimpleScalar compilation environment used in the present implementation does not directly support the required synchronization primitives, such as wait() and notify().

Consequently, synchronization dependencies are manually represented through concurrent- and competing-partition metadata specified using instruction ranges.

The corresponding partition files for the evaluated benchmark programs are provided in this repository. These files are used for partition-specific overlap-factor computation, interference-budget adjustment, and worst-case interference placement.

Automatic extraction of synchronization-sensitive partition information from application source code is not supported in the current implementation.



## Metadata File Configuration

The SSWCIP implementation requires additional benchmark-specific metadata for synchronization-sensitive shared instruction-cache interference analysis.

The corresponding metadata file paths are specified in `est/sharedcache.c`. Users should modify these paths according to the location of the metadata files in their local environment, where necessary.

The modified source files must be recompiled after updating the file paths.


## Processor and Taskgraph Configuration Files

The processor and taskgraph configuration files used in the experimental evaluation are included in the repository.

**Processor configuration files:**

`chronos-multi-core-final/processor_config/exp_cache_sens_L2/`

These files specify the processor architecture and cache configurations used in the experimental evaluation.

**Taskgraph configuration files:**

`chronos-multi-core-final/task_config/exp_cache_sens_L2/`

These files specify the taskgraph configurations corresponding to the benchmark programs.

Users should select the appropriate processor and taskgraph configuration files according to the benchmark and experimental configuration under consideration.



## Installation, Usage and Experimental Reproducibility

Detailed instructions for installing, configuring, compiling, and executing the extended Multi-Core Chronos framework are provided in the accompanying Installation and Usage document.

The benchmark programs, synchronization-sensitive partition metadata, processor configurations, and taskgraph configurations required for the experimental evaluation are provided in this repository.

## Current Limitations

The current implementation relies on a legacy 32-bit SimpleScalar toolchain, which limits compatibility with modern Linux environments.

Synchronization-sensitive partition metadata must be manually specified, as automatic extraction of synchronization information is not currently supported.

Modernization of the toolchain and containerization of legacy dependencies are considered directions for future development to improve software portability and usability.
