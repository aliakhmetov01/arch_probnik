# Computer Architecture — Practice Final Exam, Variant 1
**KBTU · Fall 2026 · 180 minutes · 60 questions**
Part A: 40 Multiple Choice · Part B: 10 True/False · Part C: 10 Fill in the blank
*Answer key is at the end — don't scroll down until you finish!*

---

## Part A — Multiple Choice (choose one answer)

**1.** According to Moore's Law, the number of transistors on a chip doubles approximately every:
a. 6 months
b. 2 years
c. 5 years
d. 10 years

**2.** Which class of Flynn's taxonomy is the rarest in practice?
a. SISD
b. SIMD
c. MISD
d. MIMD

**3.** Multicore processors and cloud clusters belong to which class of Flynn's taxonomy?
a. MIMD
b. SISD
c. SIMD
d. MISD

**4.** Which is a typical characteristic of RISC architectures?
a. Variable-length instructions
b. Heavy use of microprogramming
c. Arithmetic instructions that operate directly on memory operands
d. Load/store architecture with fixed-length instructions

**5.** In x86-64, which register holds the address of the next instruction to be executed?
a. RSP
b. RBP
c. RIP
d. RAX

**6.** CPU time is calculated as:
a. Instruction count × CPI × Clock cycle time
b. Instruction count / CPI × Clock rate
c. CPI × Clock rate / Instruction count
d. Instruction count + CPI + Clock cycle time

**7.** A program runs in 24 seconds on machine X and 8 seconds on machine Y. How many times faster is Y than X?
a. 2
b. 3
c. 16
d. 0.33

**8.** What does DVFS stand for?
a. Dynamic Virtual Frequency System
b. Direct Voltage Fan Scaling
c. Dual Voltage Frequency Switching
d. Dynamic Voltage and Frequency Scaling

**9.** A cache has a hit time of 1 ns, a miss rate of 5% and a miss penalty of 20 ns. What is the AMAT?
a. 1.05 ns
b. 2 ns
c. 21 ns
d. 5 ns

**10.** A cache miss that occurs on the very first access to a block is called a:
a. Compulsory miss
b. Capacity miss
c. Conflict miss
d. Coherence miss

**11.** In a direct-mapped cache, each set contains:
a. All blocks of the cache
b. Two blocks
c. Exactly one block
d. Four blocks

**12.** How many transistors does a standard SRAM cell use?
a. 1
b. 4
c. 8
d. 6

**13.** What does TLB stand for?
a. Translation Lookaside Buffer
b. Table Lookup Bus
c. Transfer Load Buffer
d. Thread Level Buffer

**14.** VMware ESXi, which runs directly on the hardware without a host operating system, is an example of a:
a. Type 2 hypervisor
b. Emulator
c. Type 1 hypervisor
d. Container engine

**15.** Soft errors in memory caused by cosmic rays are typically handled by:
a. Spare rows
b. ECC (Error-Correcting Code)
c. Larger caches
d. Hardware prefetching

**16.** Which cache optimization sends the requested word to the processor first, before the rest of the block arrives?
a. Way prediction
b. Merging write buffer
c. Loop interchange
d. Critical word first

**17.** What is the correct order of the stages of the classic 5-stage pipeline?
a. Fetch, Decode, Execute, Memory, Write-back
b. Decode, Fetch, Execute, Memory, Write-back
c. Fetch, Execute, Decode, Memory, Write-back
d. Fetch, Decode, Memory, Execute, Write-back

**18.** A RAW (Read After Write) dependence is also called:
a. Antidependence
b. Output dependence
c. True (flow) dependence
d. No dependence

**19.** Register renaming eliminates which hazards?
a. RAW only
b. WAR and WAW
c. Control hazards
d. Structural hazards

**20.** In a VLIW architecture, who is responsible for scheduling instructions to run in parallel?
a. The hardware at run time
b. The operating system
c. The compiler
d. The branch predictor

**21.** In a 2-bit branch predictor, the state "11" means:
a. Strongly not taken
b. Weakly not taken
c. Weakly taken
d. Strongly taken

**22.** In Tomasulo's algorithm, results are broadcast to all waiting reservation stations through the:
a. Common Data Bus (CDB)
b. Reorder Buffer (ROB)
c. Branch Target Buffer (BTB)
d. Translation Lookaside Buffer (TLB)

**23.** How does the gshare predictor index its table of 2-bit counters?
a. Using the branch address only
b. Using the global history XORed with the branch address
c. Using local history only
d. Using a random number

**24.** Which feature allows the number of elements processed by a vector instruction to change at run time?
a. Mask register
b. Stride
c. Vector length register
d. Chaining

**25.** Gather and scatter operations in vector architectures are used for:
a. Sparse / indexed (indirect) memory accesses
b. Branch prediction
c. Cache coherence
d. Reducing power consumption

**26.** What does chaining allow in a vector processor?
a. Vector registers to be shared between threads
b. A dependent vector operation to start as soon as the first elements of the previous result are available
c. Some elements of a vector to be skipped using a mask
d. Vector registers to be stored directly to disk

**27.** How wide are the ZMM registers introduced with AVX-512?
a. 64 bits
b. 128 bits
c. 256 bits
d. 512 bits

**28.** What does CUDA stand for?
a. Central Unified Device Access
b. Core Unit Data Accelerator
c. Computer Universal Display Adapter
d. Compute Unified Device Architecture

**29.** In the Roofline model, a kernel with low arithmetic intensity (few FLOPs per byte) is usually:
a. Compute-bound
b. Latency-free
c. Memory-bound
d. Branch-bound

**30.** Which statement correctly describes threads belonging to the same process?
a. Each thread has its own completely separate virtual memory space
b. They share the process's virtual memory space but each has its own registers and stack
c. They can never run concurrently
d. They can exist only on GPUs

**31.** Intel Hyper-Threading is an implementation of:
a. Fine-grained multithreading
b. Chip multiprocessing (CMP)
c. Vector chaining
d. Simultaneous multithreading (SMT)

**32.** What is cache coherence concerned with?
a. Ensuring all processors see the same value for the same memory address
b. Defining the order in which accesses to different addresses become visible
c. Increasing the clock frequency of the caches
d. Compressing data stored in the cache

**33.** Which type of coherence protocol scales better to a very large number of processors?
a. Snooping-based
b. Directory-based
c. Both scale equally well
d. Neither can be used with many processors

**34.** In the MESI protocol, what does the Exclusive (E) state mean?
a. The block is modified and dirty
b. The block is invalid
c. The block is clean and present only in this cache
d. The block is shared by several caches

**35.** Under sequential consistency:
a. The result is as if all memory operations executed in some sequential order that respects each processor's program order
b. Writes may be freely reordered by the hardware
c. Only one processor is allowed to run at a time
d. Caches must be disabled

**36.** A data center consumes 1000 kW in total, of which 500 kW goes to the IT equipment. What is its PUE?
a. 0.5
b. 1.5
c. 2.0
d. 500

**37.** In the Google File System (GFS), what does the master server store?
a. The actual file data
b. Metadata, such as the namespace and chunk locations
c. Only backup copies
d. User passwords

**38.** In data centers, what does CRAC stand for?
a. Central Rack Access Controller
b. Cache Read After Clear
c. Cooling Rack Air Channel
d. Computer Room Air Conditioning unit

**39.** What is the core computing element of Google's TPU?
a. A systolic array of multiply-accumulate units
b. A tournament branch predictor
c. A vector length register
d. A shingled magnetic recording disk

**40.** Which activation function outputs values in the range from −1 to 1?
a. ReLU
b. Sigmoid
c. Softmax
d. tanh

---

## Part B — True / False

**41.** Flash memory is non-volatile.

**42.** DRAM needs periodic refresh, while SRAM does not.

**43.** In a write-through cache, data is written only to the cache, and memory is updated only when the block is replaced.

**44.** A Type 2 hypervisor runs directly on bare metal without a host operating system.

**45.** Loop unrolling reduces loop overhead and exposes more instruction-level parallelism.

**46.** Amazon's Dynamo is built around a single centralized master.

**47.** Cache coherence and memory consistency describe exactly the same concept.

**48.** SIMD is more energy efficient than MIMD because it fetches only one instruction for many data operations.

**49.** A PUE value closer to 1.0 means a more energy-efficient data center.

**50.** A program stored on disk has its own virtual memory space.

---

## Part C — Fill in the blank

**51.** TLB stands for Translation ________ Buffer. *(1 word)*

**52.** The law that gives the maximum overall speedup when only a fraction of a program is improved is called ________ Law. *(1 word)*

**53.** Stacked DRAM placed on an interposer and used in high-end GPUs is called ________. *(3 words)*

**54.** A cache that stores the predicted target addresses of branches is called a ________. *(3 words)*

**55.** The hardware buffer that holds instructions until they commit in program order is called the ________. *(2 words)*

**56.** SISD stands for Single Instruction, ________. *(2 words)*

**57.** The distance separating the elements gathered into a single vector register is called the ________. *(1 word)*

**58.** In a directory-based protocol, the node where a memory block and its directory entry reside is called the ________. *(2 words)*

**59.** In BigTable, column keys are grouped into sets called ________. *(2 words)*

**60.** The metric defined as total facility power divided by IT equipment power is called ________. *(3 words)*

---
---
---

# ANSWER KEY

### Part A — Multiple Choice

| # | Ans | Short explanation |
|---|-----|-------------------|
| 1 | b | Gordon Moore (1965): doubling every ~2 years |
| 2 | c | MISD is rare (stream processors are only an imperfect example) |
| 3 | a | MIMD is the dominant class: multicore, clusters, cloud |
| 4 | d | RISC = load/store, fixed-length instructions, many registers |
| 5 | c | RIP = instruction pointer (RSP = stack pointer, RBP = base pointer) |
| 6 | a | CPU time = IC × CPI × CT |
| 7 | b | Speedup = 24 / 8 = 3 |
| 8 | d | Dynamic Voltage and Frequency Scaling |
| 9 | b | AMAT = 1 + 0.05 × 20 = 2 ns |
| 10 | a | Compulsory (cold-start) miss, one of the 3 C's |
| 11 | c | Direct-mapped = 1 block per set; fully associative = 1 set |
| 12 | d | 6T cell: 2 pass transistors + 2 cross-coupled inverters |
| 13 | a | Translation Lookaside Buffer |
| 14 | c | Type 1 = bare metal (ESXi); Type 2 = on a host OS (VirtualBox) |
| 15 | b | Soft errors → ECC; hard errors → spare rows |
| 16 | d | Critical word first (related: early restart) |
| 17 | a | IF → ID → EX → MEM → WB |
| 18 | c | RAW = true / flow; WAR = anti; WAW = output |
| 19 | b | Renaming removes the name dependences WAR and WAW |
| 20 | c | VLIW = static scheduling by the compiler |
| 21 | d | 11 = strongly taken, 00 = strongly not taken |
| 22 | a | CDB = Common Data Bus |
| 23 | b | gshare: global history XOR branch address |
| 24 | c | VLR = Vector Length Register |
| 25 | a | Gather/scatter = indexed loads/stores for sparse data |
| 26 | b | Chaining forwards elements between dependent vector ops |
| 27 | d | MMX 64 → SSE 128 (XMM) → AVX 256 (YMM) → AVX-512 512 (ZMM) |
| 28 | d | Compute Unified Device Architecture (NVIDIA, 2006) |
| 29 | c | Low FLOPs/byte → limited by memory bandwidth |
| 30 | b | Threads share the address space; each has its own registers and stack |
| 31 | d | Hyper-Threading = Intel's SMT |
| 32 | a | Coherence = same address; consistency = ordering across addresses |
| 33 | b | Directory avoids broadcast, so it scales better |
| 34 | c | E = clean and only in this cache (M = dirty, S = shared, I = invalid) |
| 35 | a | Definition of sequential consistency |
| 36 | c | PUE = 1000 / 500 = 2.0 |
| 37 | b | Master holds metadata; chunkservers hold the data (3 replicas) |
| 38 | d | Computer Room Air Conditioning unit |
| 39 | a | TPU = systolic array of MACs, 8-bit integers |
| 40 | d | tanh: −1..1; sigmoid: 0..1; ReLU: max(0, x) |

### Part B — True / False

| # | Ans | Why |
|---|-----|-----|
| 41 | True | Flash keeps data without power (USB, SSD) |
| 42 | True | DRAM 1T1C leaks charge → refresh (~every 8 ms); SRAM 6T does not |
| 43 | False | That describes write-back. Write-through writes to memory on every write |
| 44 | False | That is Type 1. Type 2 runs on top of a host OS |
| 45 | True | Fewer branch/counter instructions, more independent work for scheduling |
| 46 | False | Dynamo is decentralized; BigTable is the one centered around a master |
| 47 | False | Coherence = one location; consistency = order across locations |
| 48 | True | One instruction fetch/decode drives many data operations |
| 49 | True | PUE = 1.0 would mean all power goes to IT equipment |
| 50 | False | A **process** has its own virtual memory space; a program is just a file |

### Part C — Fill in the blank

| # | Answer |
|---|--------|
| 51 | Lookaside |
| 52 | Amdahl's |
| 53 | High Bandwidth Memory (HBM) |
| 54 | Branch Target Buffer (BTB) |
| 55 | Reorder Buffer (ROB) |
| 56 | Single Data |
| 57 | stride |
| 58 | home node |
| 59 | column families |
| 60 | Power Usage Effectiveness (PUE) |

**Scoring:** 1 point per question → 60 raw points. To match the real 40-point scale: raw × 40 / 60.
