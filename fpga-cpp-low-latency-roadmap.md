# Low-Latency C++, FPGA & HFT Engineering Roadmap

A project-driven, 12-month curriculum for building a hardware-accelerated futures trading system. The focus is modern C++, CPU architecture, Linux, networking, CME Globex protocols, digital design, SystemVerilog and FPGA/host integration.

**Suggested commitment:** 10–15 hours per week. Start with a Linux computer and simulation tools; specialist FPGA and NIC hardware can wait. The timeline is a planning estimate, not a guarantee of professional proficiency.

## Contents

- [Target architecture](#target-architecture)
- [12-month roadmap](#12-month-roadmap)
- [C++ and CPU engineering](#cpp-and-cpu-engineering)
- [Linux and measurement](#linux-and-measurement)
- [Networking and kernel bypass](#networking-and-kernel-bypass)
- [Exchange protocols](#exchange-protocols)
- [FPGA and digital design](#fpga-and-digital-design)
- [FPGA networking and integration](#fpga-networking-and-integration)
- [MiniHFT capstone](#minihft-capstone)
- [Weekly routine and completion criteria](#weekly-routine-and-completion-criteria)

## Target architecture

```mermaid
flowchart TD
    RX[Exchange market data] --> MAC[Ethernet / IP / UDP]
    MAC --> DEC[MDP / SBE decoder]
    DEC --> SEQ[Sequence and validity checks]
    SEQ --> BOOK[Order book]
    BOOK --> PRICE[Spread / fair value]
    PRICE --> SIG[Quote decision]
    SIG --> RISK[Pre-trade risk]
    RISK --> ENC[Order encoder and session transport]
    ENC --> TX[Simulated exchange]
    HOST[C++ host: configuration, positions, recovery, monitoring] <-->|PCIe / DMA / control| BOOK
    HOST --> RISK
    TX -->|Acknowledgments / fills| HOST
```

The diagram is a conceptual target, not a deployed exchange gateway. Implement the entire path in software first. Move selected deterministic hot-path functions into RTL only after measuring the software baseline. Real order entry also requires session management, transport, recovery, certification and authorized connectivity.

## 12-month roadmap

| Month | Study | Deliverable |
| --- | --- | --- |
| 1 | Modern C++ | Binary parser |
| 2 | CPU, caches, assembly | Benchmarks and SPSC queue |
| 3 | Linux, perf, NUMA | Latency harness |
| 4 | Ethernet, UDP, multicast | Market-data receiver |
| 5 | CME MDP and SBE | Replayable book builder |
| 6 | AF_XDP, DPDK, Onload | Kernel-bypass comparison |
| 7 | Digital logic, SystemVerilog | Registers, FSMs, FIFO |
| 8 | Verification, timing | Tested streaming pipeline |
| 9 | Ethernet on FPGA | Ethernet/IP/UDP parser |
| 10 | SBE on FPGA | Market-data decoder |
| 11 | FPGA book and pricing | BBO and spread engine |
| 12 | Host/FPGA integration | MiniHFT end-to-end simulator |

## CPP and CPU engineering

### Phase 1: Modern C++ (weeks 1–6)

- [ ] C++17/20/23 fundamentals, pointers, references, ownership and RAII.
- [ ] Object lifetime, alignment, padding, endianness and integer widths.
- [ ] Templates, move semantics, `constexpr`, `std::span`, `std::array` and containers.
- [ ] Atomics, acquire/release, relaxed and sequentially consistent memory ordering.
- [ ] GCC, Clang, CMake, GDB, sanitizers and generated assembly.

```cpp
#include <cstdint>
struct Order {
    std::uint64_t order_id;
    std::int64_t price;
    std::uint32_t quantity;
    std::uint8_t side;
};
```

Inspect `sizeof(Order)`, `alignof(Order)`, member offsets, allocation behavior, inlining and the generated assembly. Do not assume that the in-memory struct is identical to a wire format; decode bytes explicitly and check bounds.

| Resource | Purpose |
| --- | --- |
| [LearnCpp](https://www.learncpp.com/) | Structured C++ lessons |
| [cppreference](https://en.cppreference.com/w/) | Language and library reference |
| [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) | Correctness and design |
| [Compiler Explorer](https://godbolt.org/) | Inspect assembly |
| [Memory ordering](https://en.cppreference.com/w/cpp/atomic/memory_order) | Atomic synchronization |
| [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) | Build systems |
| [Google Benchmark](https://github.com/google/benchmark) | Microbenchmarking |
| [CppCon talks](https://www.youtube.com/@CppCon) | Advanced C++ lectures |

### Phase 2: CPU microarchitecture (weeks 4–10)

Understand registers, L1/L2/L3 caches, RAM and remote NUMA memory; instruction fetch, decoding, branch prediction, out-of-order execution, register renaming, execution ports and retirement.

Study cache lines, false sharing, TLB misses, prefetching, instruction-level parallelism, SIMD/AVX, load/store buffers, memory bandwidth and CPU frequency. Separate frequently written producer/consumer counters when appropriate, and measure rather than assume the result.

- [Agner Fog optimization manuals](https://www.agner.org/optimize/) — advanced C++, assembly, instruction tables and microarchitecture.
- [Intel optimization reference manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel64-and-ia32-architectures-optimization.html) — CPU architecture and optimization.
- [Intel software developer manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — instruction and system reference.
- [Hardware interference size](https://en.cppreference.com/w/cpp/thread/hardware_destructive_interference_size) — cache-line separation guidance.
- [uops.info](https://uops.info/) — measured instruction throughput and latency.
- [Algorithmica HPC](https://en.algorithmica.org/hpc/) — practical high-performance computing.

**Build:** benchmark array versus pointer-heavy traversal, branchy versus branchless code, AoS versus SoA and false sharing. Compare assembly and hardware counters.

### Phase 3: Low-latency component design (weeks 10–16)

Prefer preallocated memory, bounded queues and predictable work on the critical path. Avoid unnecessary allocations, blocking syscalls, contended locks, synchronous logging, copying and indirect dispatch where measurements justify it. These are not blanket prohibitions for the control plane.

```mermaid
flowchart LR
    P[Producer] --> Q[Bounded preallocated SPSC ring]
    Q --> C[Consumer]
```

- [ ] Implement a single-producer/single-consumer ring with atomic head/tail indices.
- [ ] Explain acquire/release publication, ownership and wraparound.
- [ ] Test full/empty behavior, overflow policy, ordering and stress conditions.
- [ ] Build an event loop, memory pool and asynchronous logging path.
- [ ] Compare single-threaded and multi-threaded designs; thread handoffs can add latency.

Resources: [LMAX Disruptor](https://lmax-exchange.github.io/disruptor/), [Rigtorp SPSCQueue](https://github.com/rigtorp/SPSCQueue), [C++ concurrency reference](https://en.cppreference.com/w/cpp/thread).

## Linux and measurement

### Phase 4: Benchmarking (weeks 6–12)

Measure cycles, instructions, IPC, branch misses, cache/TLB misses, context switches, page faults, scheduler migrations and CPU frequency.

```bash
perf stat ./your_benchmark
perf record -g ./your_benchmark
perf report
```

The executable is a placeholder for your own benchmark. Access to hardware counters depends on permissions and platform support.

- [Brendan Gregg: Linux perf](https://www.brendangregg.com/perf.html)
- [Linux perf-stat manual](https://man7.org/linux/man-pages/man1/perf-stat.1.html)
- [Intel VTune](https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler.html)
- [AMD uProf](https://www.amd.com/en/developer/uprof.html)
- [Google Benchmark](https://github.com/google/benchmark)
- [HdrHistogram](https://github.com/HdrHistogram/HdrHistogram)

Record p50, p99, p99.9, maximum, throughput and drops. Measure under realistic bursts and sustained load. Record compiler flags, CPU, clock source, affinity, sample count and timestamp overhead. Account for coordinated omission and distinguish stage latency from end-to-end latency.

### Phase 5: Linux low-latency engineering (weeks 14–20)

- [ ] CPU and IRQ affinity, NUMA placement, scheduler jitter.
- [ ] Isolated CPUs, `nohz_full`, RCU callbacks and housekeeping cores.
- [ ] Huge pages, page faults, memory prefaulting, frequency governors, C/P-states.
- [ ] Compare baseline versus tuned configurations on a dedicated test machine.

Example logical allocation (not a universal recommendation): cores 0–1 housekeeping, 2 NIC IRQ, 3 market data, 4 strategy, 5 order entry, 6 logging, 7 monitoring. Validate physical core/SMT topology, NUMA locality and whether a single hot-path thread is faster.

Resources: [Linux IRQ affinity](https://docs.kernel.org/core-api/irq/irq-affinity.html), [NO_HZ](https://docs.kernel.org/timers/no_hz.html), [DPDK Linux requirements](https://doc.dpdk.org/guides/linux_gsg/sys_reqs.html), [Linux huge pages](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html).

## Networking and kernel bypass

### Phase 6: Ethernet and sockets (months 4–6)

Learn Ethernet, VLANs, IPv4, UDP, TCP, multicast, IGMP, checksums, network byte order and packet capture. A basic Ethernet header is 14 bytes, IPv4 is at least 20 bytes and UDP is 8 bytes; handle variable headers and VLANs rather than hard-coding all offsets.

- [ ] Build a UDP multicast receiver using sockets.
- [ ] Parse PCAP Ethernet/IP/UDP frames with bounds checking.
- [ ] Compare `recvfrom()` with `recvmmsg()` and different batch sizes.
- [ ] Test malformed, truncated, reordered, duplicated and lost packets.
- [ ] Learn NIC queues, RSS, timestamps, PTP and PCIe DMA.

Resources: [Beej's networking guide](https://beej.us/guide/bgnet/), [Wireshark documentation](https://www.wireshark.org/docs/), [TCP/IP RFCs](https://www.rfc-editor.org/), [recvmmsg](https://man7.org/linux/man-pages/man2/recvmmsg.2.html), [Linux timestamping](https://docs.kernel.org/networking/timestamping.html).

### Phase 7: Kernel bypass

```mermaid
flowchart LR
    A[NIC] --> B[Kernel driver and stack] --> C[Socket application]
    D[NIC] --> E[Userspace packet queues] --> F[Polling application]
```

Compare standard sockets, AF_XDP, DPDK, ef_vi and OpenOnload. These are alternative approaches, not necessarily successive layers. Zero-copy support and achievable latency depend on hardware and drivers.

| Resource | Focus |
| --- | --- |
| [DPDK programmer guide](https://doc.dpdk.org/guides/prog_guide/) | Poll-mode drivers, RX/TX, memory |
| [DPDK examples](https://doc.dpdk.org/guides/sample_app_ug/) | Practical applications |
| [AF_XDP](https://docs.kernel.org/networking/af_xdp.html) | XDP sockets and UMEM |
| [OpenOnload](https://github.com/Xilinx-CNS/onload) | Accelerated sockets and ef_vi |
| [AMD Onload user guide](https://docs.amd.com/r/en-US/ug1586-onload-user) | Tuning and usage |

**Build:** replace the transport in the same replay/receiver pipeline and compare latency percentiles, throughput, drops and CPU consumption. Use an isolated lab network, not a production NIC.

## Exchange protocols

### Phase 8: CME Globex and Nasdaq

CME MDP 3.0 is a direct market-data interface. Learn redundant UDP multicast feeds, packet/message sequencing, SBE, security definitions, incremental refreshes, MBP/MBO, snapshots and recovery. Use the exchange's channel-specific schemas and documentation.

```mermaid
flowchart LR
    R[Replay or multicast] --> D[Packet and SBE decoder]
    D --> S[Sequence / recovery manager]
    S --> B[MBO or MBP book]
    B --> V[BBO / spread / signal]
    V --> K[Risk]
    K --> O[Simulated order gateway]
```

- [CME Develop to Globex](https://www.cmegroup.com/solutions/market-access/globex/develop-to-globex.html) — MDP, iLink, Drop Copy and certification entry point.
- [CME Market Data Platform](https://www.cmegroup.com/market-data/distributor/market-data-platform.html) — market-data overview.
- [FIX Simple Binary Encoding](https://www.fixtrading.org/standards/sbe/) — SBE standard.
- [Aeron SBE reference implementation](https://github.com/aeron-io/simple-binary-encoding) — generated codecs.
- [Nasdaq TotalView ITCH specification](https://nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/NQTVITCHSpecification.pdf) — order-book practice protocol.
- [Nasdaq OUCH](https://nasdaqtrader.com/Trader.aspx?id=OUCH) — order-entry practice protocol.

#### Market-data project

- [ ] Implement security definitions and integer tick-based prices.
- [ ] Decode multiple messages per packet and handle schema versions.
- [ ] Maintain MBO orders by ID or MBP price levels as appropriate.
- [ ] Verify BBO, aggregate quantities and update/delete semantics.
- [ ] Detect gaps, duplicates and invalid state; stop quoting until recovery.
- [ ] Replay synthetic or legitimately obtained data deterministically.

#### Order-entry project

Learn iLink 3 SBE/FIXP session concepts, CGW/MSGW access, order IDs, new/modify/cancel, acknowledgments, rejects, fills, reconciliation and disconnect/recovery. Learn Nasdaq OUCH alongside ITCH as a second protocol family. Build a mock gateway first. Real exchange connections, licensed market data and certification may require commercial access and permissions.

#### Futures spreads

Implement a two-leg spread, then a butterfly (1:-2:1 example). Keep contract ratios, price multipliers, tick sizes, signed quantities and rounding rules explicit. Compare synthetic bid/ask with executable depth; do not confuse synthetic pricing with exchange-native implied matching. Test partial fills, stale legs and hedge exposure.

## FPGA and digital design

### Phase 9: RTL fundamentals (months 5–8, overlapping with C++)

Learn SystemVerilog before high-level synthesis. C++ typically expresses computation executed by a processor; RTL describes concurrent hardware and clocked state.

- [ ] Boolean logic, combinational logic, flip-flops, registers, counters.
- [ ] FSMs, synchronous reset, blocking/nonblocking assignment.
- [ ] LUTs, BRAM, DSP blocks, FIFOs, fixed-point arithmetic.
- [ ] Pipelining, ready/valid, backpressure and initiation interval.
- [ ] Clock domain crossing (CDC), synchronizers, metastability, asynchronous FIFOs.
- [ ] Setup/hold, critical paths, constraints, WNS/TNS, placement and routing.

| Resource | Purpose |
| --- | --- |
| [MIT 6.111](https://ocw.mit.edu/courses/6-111-introductory-digital-systems-laboratory-spring-2006/) | Digital systems laboratory |
| [Berkeley EECS 151](https://www2.eecs.berkeley.edu/Courses/EECS151/) | Digital design |
| [Nandland](https://nandland.com/) | Beginner RTL and FPGA projects |
| [HDLBits](https://hdlbits.01xz.net/wiki/Main_Page) | Interactive Verilog exercises |
| [ZipCPU](https://zipcpu.com/tutorial/) | RTL and formal verification |
| [Verilator](https://verilator.org/guide/latest/) | RTL simulation with C++ |
| [cocotb](https://docs.cocotb.org/en/stable/) | Python testbenches |
| [Yosys](https://yosyshq.readthedocs.io/) | Open-source synthesis |
| [SymbiYosys](https://symbiyosys.readthedocs.io/) | Formal verification |
| [Vivado getting started](https://docs.amd.com/r/en-US/ug910-vivado-getting-started) | Vendor design flow |
| [Vivado methodology](https://docs.amd.com/r/en-US/ug949-vivado-design-methodology) | Timing closure and constraints |
| [Vitis HLS](https://docs.amd.com/r/en-US/ug1399-vitis-hls) | C/C++ high-level synthesis, later |

### RTL project ladder

1. LED counter and button synchronizer/debouncer.
2. UART RX/TX with FIFO and FSM.
3. Streaming Ethernet header parser.
4. IPv4 and UDP parser.
5. ITCH or SBE field decoder.
6. Small order book or BBO engine.
7. Spread calculator, signal, risk gate and simulated order encoder.

### Verification workflow

```mermaid
flowchart TD
    RTL[RTL] --> SIM[Simulation / cocotb / Verilator]
    RTL --> FORM[Assertions and formal checks]
    SIM --> SYN[Synthesis]
    FORM --> SYN
    SYN --> IMPL[Place and route]
    IMPL --> STA[Static timing analysis]
    STA --> HW[Hardware testing]
```

Use a C++ or Python reference model, randomized tests, waveforms and assertions. Test reset, backpressure, malformed frames, FIFO overflow and clock crossing. RTL simulation alone does not validate physical timing or CDC safety.

### Pipeline and timing example

At 300 MHz, the clock period is approximately 3.33 ns. Six register-to-register processing cycles take about 20 ns, excluding serialization, PHY/MAC, queueing, transport and other delays. This is an illustrative calculation, not a measured FPGA trading latency.

| Cycle | Stage 1 | Stage 2 | Stage 3 |
| --- | --- | --- | --- |
| 1 | A | — | — |
| 2 | B | A | — |
| 3 | C | B | A |
| 4 | D | C | B |

A full pipeline can accept a new item each cycle if its interface and stages support initiation interval 1; a packet may require multiple words/cycles. Distinguish latency from throughput. Timing closure requires valid constraints and acceptable setup and hold results after implementation.

### High-level synthesis comes later

Use Vitis HLS after understanding RTL, BRAM/DSP mapping, pipelining, dataflow and initiation interval. Compare C simulation, synthesis, C/RTL co-simulation, resource reports and timing. C++ source compiled to hardware is not equivalent to ordinary host C++ execution.

## FPGA networking and integration

Study these open-source systems after completing basic RTL:

- [Corundum FPGA NIC](https://github.com/corundum/corundum) — Ethernet, PCIe DMA, hardware queues and timestamping.
- [AMD OpenNIC](https://github.com/Xilinx/open-nic) — NIC shell and host drivers for custom RTL.
- [Verilog Ethernet](https://github.com/alexforencich/verilog-ethernet) — reference packet-processing modules; check its maintenance status before adopting.
- [Taxi transport library](https://github.com/fpganinja/taxi) — related modern transport RTL; review licensing and hardware support.

```mermaid
flowchart LR
    W[Wire] --> M[MAC]
    M --> P[Custom RTL parser / book]
    P --> D[DMA / PCIe]
    D --> H[C++ host]
    H -->|Configuration / control| P
```

Learn AXI-Stream, AXI-Lite, MMIO, descriptors, DMA buffers, PCIe BARs, interrupts, polling, reset and versioned host/FPGA interfaces. Compare streaming directly to hardware order logic versus crossing PCIe for each event. Keep recovery, monitoring, reconciliation, configuration and independent risk controls in the system design.

## MiniHFT capstone

### A. Pure C++ baseline

PCAP/replay → Ethernet/IP/UDP → SBE → MBO book → spread/fly calculator → signal → risk → mock iLink order.

### B. Networking acceleration

Replace the socket receiver with one supported kernel-bypass mechanism. Preserve the same parsing/strategy behavior and benchmark against A.

### C. FPGA parser

Move Ethernet/IP/UDP and a subset of SBE decoding to RTL. Compare decoded output byte-for-byte with the host reference model. Transfer decoded events over a simulated or physical host interface.

### D. FPGA book

Implement bounded instrument/order capacity, BBO state and deterministic update logic. Test collisions, overflow, gap recovery and reset. Move only the necessary state to hardware.

### E. FPGA pricing and simulated execution

Move a fixed-point spread calculation, quote decision and bounded risk gate into RTL. Keep session management in C++ initially; add hardware transport only as a separate advanced project. Use an independent disable/kill path, position and outstanding-order limits, stale-data checks and recovery reconciliation. Never route live orders from this learning project without authorization and proper controls.

### Suggested repository layout

```text
minihft/
  README.md
  cpp/
    feed/
    book/
    pricing/
    risk/
    gateway/
  rtl/
    parser/
    fifo/
    book/
    pricing/
  sim/
  tests/
  benchmarks/
  docs/
  data/           # Synthetic or authorized fixtures only
```

### Benchmark report template

| Stage | p50 (ns) | p99 (ns) | p99.9 (ns) | Max (ns) |
| --- | --- | --- | --- | --- |
| UDP receive | TBD | TBD | TBD | TBD |
| SBE decode | TBD | TBD | TBD | TBD |
| Book update | TBD | TBD | TBD | TBD |
| Strategy | TBD | TBD | TBD | TBD |
| Risk | TBD | TBD | TBD | TBD |
| Order encode | TBD | TBD | TBD | TBD |
| End-to-end | TBD | TBD | TBD | TBD |

Report throughput, packet drops, clock source, hardware, software versions and workload alongside this table. Do not sum independent stage percentiles to estimate total p99; measure end-to-end directly.

## Weekly routine and completion criteria

Suggested 12-hour week: 3 hours reading, 5 hours implementation, 2 hours testing/benchmarking, 2 hours documenting findings. Keep code and benchmark reports in Git from day one.

- [ ] Month 1: binary parser with malformed-input tests.
- [ ] Month 2: SPSC queue and CPU benchmark report.
- [ ] Month 3: repeatable latency harness and Linux tuning comparison.
- [ ] Month 4: UDP multicast receiver and PCAP replay.
- [ ] Month 5: validated exchange order book and gap detection.
- [ ] Month 6: kernel-bypass comparison (or document hardware limitations).
- [ ] Month 7: SystemVerilog FSM, FIFO and tests.
- [ ] Month 8: verified streaming pipeline and timing report where supported.
- [ ] Month 9: Ethernet/IP/UDP RTL parser.
- [ ] Month 10: SBE RTL decoder checked against software.
- [ ] Month 11: FPGA BBO and spread engine with fixed-point tests.
- [ ] Month 12: integrated MiniHFT demo, benchmark report and recovery tests.

### Three core engineering skills

1. **Measurement:** explain observed latency, jitter and throughput with reproducible evidence.
2. **Hardware model:** understand CPU caches, memory ordering, RTL pipelines and timing.
3. **Protocol model:** understand exchange messages, sequencing, book semantics, session recovery and risk.

Start with software and free RTL simulation. Hardware purchase is optional until networking integration. The capstone is deliberately a simulator, not a production-ready trading system. Resource links are curated from the earlier roadmap and supplementary documentation; selected primary sources were checked on November 30, 2026, but not every URL, tool version or licensing condition was individually revalidated.
