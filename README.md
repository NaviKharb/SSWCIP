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

