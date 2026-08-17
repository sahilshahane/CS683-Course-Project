# Mitigating $\mu$-op Cache Pollution via Targeted Alternate-Path Eviction

> **CS683: Advanced Computer Architecture — Course Project**  
> **Indian Institute of Technology Bombay (IIT Bombay)**  
> **Team:** *Bit by Bit*  
> **Members:** Neel Parekh ([25m0791@iitb.ac.in](mailto:25m0791@iitb.ac.in)), Mohit Thorat ([25m0765@iitb.ac.in](mailto:25m0765@iitb.ac.in)), Sahil Shahane ([25m0825@iitb.ac.in](mailto:25m0825@iitb.ac.in))  
> **Base Paper:** *"Alternate Path $\mu$-op Cache Prefetching"* (ISCA 2024)  
> **Repository:** [NeelParekh17/CS683-Course-Project](https://github.com/NeelParekh17/CS683-Course-Project)

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Background & Motivation](#background--motivation)
3. [The $\mu$-op Cache Pollution Dilemma](#the-mu-op-cache-pollution-dilemma)
4. [Hardware Pipeline Architecture & Tag Propagation](#hardware-pipeline-architecture--tag-propagation)
5. [Eviction Policy Evolution (Base $\to$ Change 1 $\to$ Change 2)](#eviction-policy-evolution)
6. [Detailed Code Modifications](#detailed-code-modifications)
7. [Experimental Setup & Benchmark Workloads](#experimental-setup--benchmark-workloads)
8. [Comprehensive Evaluation & Results](#comprehensive-evaluation--results)
9. [Correlation Analysis & Architectural Insights](#correlation-analysis--architectural-insights)
10. [Repository Structure & How to Run](#repository-structure--how-to-run)

---

## Executive Summary

Modern superscalar Out-of-Order (OoO) processors employ a **$\mu$-op (Micro-Operation) Cache** to bypass instruction fetch and decode latency and reduce frontend power dissipation. The state-of-the-art ISCA 2024 paper introduces **Alternate Path $\mu$-op Prefetching**, which speculatively preloads decoded micro-ops along the alternate (not-taken/mispredicted) paths of hard-to-predict branches. 

While prefetching along alternate paths hides misprediction recovery penalties, it introduces severe **$\mu$-op cache pollution** when speculative prefetches evict critical demand instructions or actively executing loops.

In this project, we designed, implemented, and evaluated targeted **eviction policies** in ChampSim to intelligently manage alternate-path prefetch entries:
1. **Change 1 (Global Alternate-Path Eviction):** Prioritized evicting any alternate-path prefetch across the entire cache set. This proved **overly aggressive**, prematurely evicting useful prefetches and degrading critical hit rates ($84.13\% \to 81.65\%$) and IPC.
2. **Change 2 (Bounded LRU-4 Alternate-Path Eviction):** Constrained alternate-path eviction priority strictly to the **bottom 4 Least Recently Used (LRU-4)** entries of each set. This provided a retention grace period for young prefetches while successfully purging stale, unreferenced speculative lines.

### Key Results (Across 307 Trace Workloads)
* **Geomean IPC:** **+0.027%** improvement over Baseline ($2.9560 \to 2.9568$).
* **$\mu$-op Cache Hit Rate:** **+0.203%** improvement over Baseline ($74.381\% \to 74.584\%$).
* **FTQ Stalls:** Reduced from **6.779 to 6.739 MPKI** ($-0.040$).
* **Eviction Control:** Tamed aggressive prefetch eviction from $14.98\%$ (Change 1) back down to a stable $11.53\%$.

---

## Background & Motivation

In high-performance processors (such as Intel Alder Lake/Golden Cove and AMD Zen 4), the instruction frontend is a major performance and energy bottleneck. Variable-length x86 decoding is resource-intensive and adds multiple pipeline stages.

```
+-------------------------------------------------------------------------------+
|                             Processor Frontend                                |
|                                                                               |
|  +--------------------+         +-------------------+         +------------+  |
|  | Branch Predictor / |         |  L1-I Cache &     |         | Multi-Byte |  |
|  | Fetch Target Queue | ------> |  Instruction Fetch| ------> | x86 Decode |  |
|  +--------------------+         +-------------------+         +------------+  |
|            |                                                         |        |
|            |                      +-----------------------+          |        |
|            +--- (Hit Bypass) ---> |      μ-op CACHE       | <--------+        |
|                                   | (Decoded Instructions)|                   |
|                                   +-----------------------+                   |
|                                               |                               |
|                                               v                               |
|                                     +--------------------+                    |
|                                     |    Rename / ROB    |                    |
|                                     | Execution Pipeline |                    |
|                                     +--------------------+                    |
+-------------------------------------------------------------------------------+
```

* **$\mu$-op Cache:** Acts as an L0/L1 decoded instruction cache. When instructions hit in the $\mu$-op cache, the CPU bypasses the L1-I cache, instruction translation, and complex decode logic, delivering high instruction bandwidth directly to the rename/dispatch stages.
* **Alternate-Path Speculative Prefetching (ISCA 2024):** Exploits branch confidence mechanisms. When a branch is recognized as low-confidence/hard-to-predict, the processor issues prefetch requests along its *alternate path* so that if the branch mispredicts, the recovery instructions are already decoded and resident in the $\mu$-op cache.

---

## The $\mu$-op Cache Pollution Dilemma

Although alternate-path prefetching boosts misprediction recovery, $\mu$-op caches are small (typically $1.5\text{ KB} - 4\text{ KB}$ capacity, organized into sets and ways). 

Uncontrolled alternate path prefetching creates severe **cache pollution**:
1. Speculative alternate-path prefetches compete directly for ways against active, high-demand execution paths.
2. Under standard LRU replacement, newly inserted alternate-path prefetches are placed at the Most Recently Used (MRU) position, inadvertently pushing out critical demand instructions or hot loop iterations.
3. If the branch predictor was actually *correct* (or if the alternate path is delayed), these speculative entries occupy valuable ways without ever being referenced.

---

## Hardware Pipeline Architecture & Tag Propagation

To enforce alternate-path-aware eviction policies inside the $\mu$-op cache, the processor must track whether an instruction originated from an alternate-path prefetch throughout the entire frontend memory hierarchy.

### End-to-End Metadata Propagation Flow

```mermaid
flowchart TD
    BP["Branch Predictor / Alt-Path Trigger<br/>(Low-confidence branch detected)"] -->|"is_alternate_path = true"| IPQ["ip_pref_entry Queue<br/>(OOO CPU)"]
    
    IPQ -->|"increment_alternate_path()"| MSHR["UOP_CACHE_MSHR Entry<br/>(Coalesces requests per cache line)"]
    
    MSHR -->|"CACHE::update_dib_from_prefetch()"| PDB["cache_pref_decode_buffer / PRF_DECODE_BUFFER<br/>(Instruction bytes fetched from L1-I)"]
    
    PDB -->|"O3_CPU::decode_prefetched_instruction()"| INSERT["m_microop_cache_ptr->Insert(..., is_alternate_path)"]
    
    INSERT -->|"Tagged on insertion"| ENTRY["uop_cache_entry_t<br/>alternate_path_prefetch = true"]
    
    ENTRY -->|"On Demand Hit: Lookup()"| RESET["Reset on Access<br/>alternate_path_prefetch = false<br/>(Treated as confirmed demand line)"]
    
    ENTRY -->|"On Conflict: Eviction Triggered"| EVICT["EvictLRU_AlternatePath()<br/>(Applies eviction policy)"]

    classDef stage fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc;
    classDef action fill:#0f172a,stroke:#f59e0b,stroke-width:2px,color:#f8fafc;
    class BP,IPQ,MSHR,PDB,ENTRY stage;
    class INSERT,RESET,EVICT action;
```

### Key Architectural Mechanisms:
* **MSHR Aggregation Policy:** In `O3_CPU::increment_alternate_path()`, if any instruction within a requested line belongs to an alternate path, the entire coalesced MSHR entry is tagged with `is_alternate_path = true`.
* **Dynamic Tag Promotion (Reset-on-Access):** Speculative lines are not penalized permanently. If an instruction with `alternate_path_prefetch == true` is accessed on a true execution path during `Lookup()`, its alternate-path bit is immediately cleared (`false`), treating it as a verified demand line from that point forward.

---

## Eviction Policy Evolution

```
====================================================================================================
  1. BASELINE (Standard LRU)
     [ Way 0 ] [ Way 1 ] [ Way 2 ] [ Way 3 ] [ Way 4 ] [ Way 5 ] [ Way 6 ] [ Way 7 (LRU) ]
                                                                                   │
                                                                         Evicts absolute LRU
====================================================================================================
  2. CHANGE 1 (Global Alternate-Path Priority) - TOO AGGRESSIVE
     [ Way 0 (Alt) ] [ Way 1 ] [ Way 2 (Alt) ] [ Way 3 ] [ Way 4 ] [ Way 5 ] [ Way 6 ] [ Way 7 ]
            │                          │
            └──────────────────────────┴────────> Evicts Way 2 (Oldest Alt) immediately,
                                                  even if just recently prefetched!
====================================================================================================
  3. CHANGE 2 (Bounded LRU-4 Alternate-Path Priority) - BALANCED & OPTIMAL
     [ Way 0 (MRU) ] [ Way 1 ] [ Way 2 ] [ Way 3 ] | [ Way 4 (Alt) ] [ Way 5 ] [ Way 6 (Alt) ] [ Way 7 (LRU) ]
                                                    | <--------------- LRU-4 Window --------------->
                                                    |                         │
                                                    |       Evicts Way 6 (Oldest Alt within LRU-4).
                                                    |   If no Alt in LRU-4, evicts Way 7 (Standard LRU).
====================================================================================================
```

### Comparative Logic Flowchart

```mermaid
flowchart TD
    START(["Need Eviction in Set (Way Conflict)"]) --> POLICY{"Eviction Policy"}

    subgraph Base ["Base (Standard LRU)"]
        B1["Find entry with minimum last_used timestamp"] --> B2["Evict absolute LRU entry"]
    end

    subgraph Change1 ["Change 1 (Global Alt Priority)"]
        C1{"Any way in set has<br/>alternate_path_prefetch == true?"}
        C1 -->|Yes| C2["Find oldest alternate-path entry in entire set"]
        C1 -->|No| C3["Find standard LRU entry"]
        C2 --> C4["Evict entry (Risk: Premature eviction of young prefetches)"]
        C3 --> C4
    end

    subgraph Change2 ["Change 2 (Bounded LRU-4 Alt Priority)"]
        D1["Collect all ways and sort by last_used timestamp"] --> D2["Isolate the bottom 4 LRU entries (LRU-4 window)"]
        D2 --> D3{"Any entry in LRU-4 has<br/>alternate_path_prefetch == true?"}
        D3 -->|Yes| D4["Prioritize and evict oldest alternate-path entry within LRU-4"]
        D3 -->|No| D5["Evict absolute LRU entry within LRU-4"]
        D4 --> D6["Evict chosen victim (Protects young prefetches in MRU half)"]
        D5 --> D6
    end

    POLICY -->|Base| B1
    POLICY -->|Change 1| C1
    POLICY -->|Change 2| D1

    classDef decision fill:#3b0764,stroke:#d8b4fe,stroke-width:2px,color:#faf5ff;
    classDef block fill:#1e1b4b,stroke:#818cf8,stroke-width:2px,color:#e0e7ff;
    classDef term fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#f8fafc;
    class C1,D3,POLICY decision;
    class B1,B2,C2,C3,C4,D1,D2,D4,D5,D6 block;
    class START term;
```

---

## Detailed Code Modifications

### 1. [`inc/micro_op_cache.h`](file:///home/neel/Desktop/assignments/architecture/Project/UCP_ISCA24/inc/micro_op_cache.h)
* Added `bool alternate_path_prefetch = false;` to `struct uop_cache_entry_t`.
* **Dynamic Reset on Access (`Lookup`)**:
  ```cpp
  if (getTag(ip) == getTag(way->ip)) {
      hit = true;
      if (way->alternate_path_prefetch) {
          way->alternate_path_prefetch = false; // Promoted to demand status
      }
      // ...
  }
  ```
* **Bounded LRU-4 Eviction Implementation (`EvictLRU_AlternatePath`)**:
  ```cpp
  uop_cache_t::iterator EvictLRU_AlternatePath(uop_cache_t::iterator begin, uop_cache_t::iterator end)
  {
    std::vector<std::pair<uop_cache_t::iterator, uint64_t>> entries;
    for (auto it = begin; it != end; ++it) {
      entries.push_back({it, it->last_used});
    }

    // Sort by last_used to isolate the bottom LRU-4 candidates
    std::sort(entries.begin(), entries.end(), [](const auto &a, const auto &b) {
      return a.second < b.second;
    });

    auto lru4_end = entries.begin() + std::min(4UL, entries.size());

    // Prioritize alternate path entries strictly within LRU-4
    auto victim = std::min_element(entries.begin(), lru4_end, [](const auto &a, const auto &b) {
      if (a.first->alternate_path_prefetch != b.first->alternate_path_prefetch) {
        return a.first->alternate_path_prefetch;
      }
      return a.second < b.second;
    });

    return victim->first;
  }
  ```

### 2. [`inc/cache.h`](file:///home/neel/Desktop/assignments/architecture/Project/UCP_ISCA24/inc/cache.h) & [`inc/ooo_cpu.h`](file:///home/neel/Desktop/assignments/architecture/Project/UCP_ISCA24/inc/ooo_cpu.h)
* Added `bool is_alternate_path = false;` to:
  * `struct uop_mshr_entry` ([`inc/cache.h`](file:///home/neel/Desktop/assignments/architecture/Project/UCP_ISCA24/inc/cache.h#L125))
  * `struct prefetch_decode_entry` ([`inc/cache.h`](file:///home/neel/Desktop/assignments/architecture/Project/UCP_ISCA24/inc/cache.h#L201) & [`inc/ooo_cpu.h`](file:///home/neel/Desktop/assignments/architecture/Project/UCP_ISCA24/inc/ooo_cpu.h#L159))
  * `struct ip_pref_entry` ([`inc/ooo_cpu.h`](file:///home/neel/Desktop/assignments/architecture/Project/UCP_ISCA24/inc/ooo_cpu.h#L405))

### 3. [`src/ooo_cpu.cc`](file:///home/neel/Desktop/assignments/architecture/Project/UCP_ISCA24/src/ooo_cpu.cc) & [`src/cache.cc`](file:///home/neel/Desktop/assignments/architecture/Project/UCP_ISCA24/src/cache.cc)
* Forwarded `is_alternate_path` flags during MSHR merging, instruction buffer feeding, and $\mu$-op cache insertion.

---

## Experimental Setup & Benchmark Workloads

* **Simulator:** ChampSim (ISCA 2024 UCP release with Intel Alder Lake golden configuration `alder_lake_oc.json`).
* **Workload Suite:** **307 trace workloads** comprising diverse execution characteristics:
  * `compute_int_*` (Integer-intensive compute benchmarks)
  * `compute_fp_*` (Floating-point compute benchmarks)
  * `srv_*` (Cloud and server workloads with large instruction footprints)
  * `crypto_*` (Cryptographic kernels)
* **Simulation Parameters:**
  * **Warmup Instructions:** 1,000,000 instructions
  * **Simulation Instructions:** 1,000,000 instructions

---

## Comprehensive Evaluation & Results

### Quantitative Summary Across All 307 Benchmarks

| Metric | Base (LRU) | Change 1 (Global Alt) | Change 2 (LRU-4 Alt) | Change 2 vs. Base |
| :--- | :---: | :---: | :---: | :---: |
| **Geomean IPC** | **2.9560** | 2.9554 | **2.9568** | **+0.027%** ($\uparrow$) |
| **Arithmetic Mean IPC** | 3.1168 | 3.1161 | **3.1174** | **+0.019%** ($\uparrow$) |
| **$\mu$-op Cache Hit Rate (%)** | 74.381% | 74.211% | **74.584%** | **+0.203%** ($\uparrow$) |
| **Critical Hit Rate (%)** | **84.126%** | 81.654% | 84.125% | Parity ($\approx$) |
| **FTQ Stalls (MPKI)** | 6.779 | 6.837 | **6.739** | **-0.040 MPKI** ($\downarrow$ better) |
| **Evict Prefetch Used (%)** | 10.986% | 14.975% | 11.525% | Controlled & Bounded |
| **Evict Prefetch Not Used (%)** | ~0.000% | ~0.000% | ~0.000% | High prefetch utility |
| **L1-I Useful Prefetches** | 103,048 | 124,714 | 105,855 | Balanced pressure |
| **Switch Stalls (MPKI)** | 7.961 | 8.427 | 8.009 | Stable |

---

## Correlation Analysis & Architectural Insights

We performed Pearson correlation analysis ([`analysis.py`](file:///home/neel/Desktop/assignments/architecture/Project/UCP_ISCA24/work_done/analysis.py)) across all metrics with IPC to understand the performance dynamics:

```
========================================================================
  Metric vs. IPC Correlation (Base vs. Change 1 vs. Change 2)
========================================================================
  Metric                       Base Corr     Change 1      Change 2
  ----------------------------------------------------------------------
  EVICT_DEMAND_PERC            +0.5733       +0.5584       +0.5711
  INSTR_TILL_MISS_RESTEER      +0.3813       +0.3510       +0.3791
  UOP_CACHE_HIT_RATE           +0.0948       +0.0909       +0.0892
  CRITICAL_HIT_RATE            +0.0095       +0.0125       +0.0086
  EVICT_PREF_NOT_USED_PERC     -0.0517       -0.0501       -0.0476
  SWITCH_STALLS_MPKI           -0.3777       -0.3892       -0.3770
  L1I_PREFETCH_USEFUL          -0.4643       -0.4386       -0.4565
  FTQ_STALLED_MPKI             -0.5380       -0.5426       -0.5397
  EVICT_PREF_USED_PERC         -0.5733       -0.5584       -0.5711
========================================================================
```

### Key Architectural Takeaways:
1. **Evicting Useful Prefetches Directly Destroys IPC ($-0.571$ Correlation):**
   * There is a strong negative correlation between IPC and `EVICT_PREF_USED_PERC`. When a policy evicts prefetched lines that *would have been useful*, the processor incurs costly frontend stalls. Change 1 failed because it drove `EVICT_PREF_USED` up to $14.98\%$. Change 2 tamed this down to $11.53\%$, protecting performance.
2. **FTQ Stalls are the Dominant Bottleneck ($-0.540$ Correlation):**
   * Fetch Target Queue stalls heavily degrade instruction throughput. By increasing $\mu$-op cache hit rate to $74.58\%$, Change 2 reduced FTQ stalled MPKI to $6.739$, directly translating to higher Geomean IPC.
3. **Alternate Path Prefetches Have High Intrinsic Utility:**
   * Across all 307 traces, `EVICT_PREF_NOT_USED_PERC` remained near $0.000\%$. This demonstrates that the base ISCA 2024 alternate-path prefetcher generates highly accurate prefetches; they just require sufficient cache residency time to prove useful.

---

## Repository Structure & How to Run

### Directory Tree
```
├── CS683 - Course Project .pptx  # Final presentation slide deck
├── CS683 - Course Project .pdf   # Exported slide deck PDF
├── UCP_ISCA24/                   # ChampSim simulator root with ISCA 2024 UCP
│   ├── inc/
│   │   ├── micro_op_cache.h      # μ-op cache implementation & eviction policies
│   │   ├── cache.h               # MSHR definitions & cache pipeline
│   │   └── ooo_cpu.h             # CPU structures & prefetch queues
│   ├── src/
│   │   ├── ooo_cpu.cc            # Instruction decoding & alternate-path dispatch
│   │   └── cache.cc              # Cache MSHR completion logic
│   ├── work_done/
│   │   ├── Base.csv              # 307 trace benchmark results (Base LRU)
│   │   ├── Change_1.csv          # 307 trace benchmark results (Change 1)
│   │   ├── Change_2.csv          # 307 trace benchmark results (Change 2)
│   │   ├── analysis.py           # Statistical analysis & correlation script
│   │   ├── commands.txt          # Reference build and run commands
│   │   └── update_details.txt    # Chronological implementation log
│   ├── run_all_traces.sh         # Batch trace execution script
│   └── champsim_config_original.json # Baseline configuration
```

### Build & Execution Instructions

#### 1. Configure and Build ChampSim
```bash
cd UCP_ISCA24
make configclean
make clean
./config.sh champsim_config_original.json
make -j$(nproc)
```

#### 2. Run a Single Trace Simulation
```bash
./bin/champsim \
  --warmup_instructions 1000000 \
  --simulation_instructions 1000000 \
  /path/to/trace.xz
```

#### 3. Run Entire Trace Suite & Analyze
```bash
# Execute batch runs across all traces
./run_all_traces.sh

# Run statistical correlation analysis
cd work_done
python3 analysis.py
```
