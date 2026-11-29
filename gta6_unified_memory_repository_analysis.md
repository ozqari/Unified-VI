# GTA 6 Xbox-to-PC Repositories: Detailed Unified-Memory Analysis

**Research snapshot:** 29 November 2026  
**Scope:** The nine GitHub repositories supplied in the request. This document focuses on how each project handles (or does not yet clearly document handling) the Xbox Series unified-memory model when executing the Xbox version of GTA VI on a conventional PC.

> **Important distinction:** “Unified memory support” can mean several different things. It may mean reproducing the game's CPU/GPU shared-memory semantics, mapping the same backing storage into CPU and GPU address spaces, avoiding redundant RAM-to-VRAM copies, or simply managing a limited VRAM budget. Those are related problems, but they are not the same implementation. This document separates them rather than treating every memory optimization as UMA emulation.

---

## 1. The underlying problem: Xbox unified memory vs. a conventional PC

The Xbox Series X|S uses a unified physical memory architecture. CPU and GPU workloads use a shared physical memory pool. The GPU can access data that the CPU has placed in that pool, and the CPU can access data used by the GPU, subject to the console's mapping, synchronization and cache rules.

A typical desktop PC with a discrete GPU is different:

- The CPU normally works with system DDR4/DDR5 RAM.
- The GPU normally works with its own dedicated GDDR VRAM.
- The GPU can access system RAM over PCIe, but this is not equivalent to having the Xbox's shared physical GDDR pool.
- The CPU may be able to access some VRAM through a PCIe BAR / Resizable BAR mapping, but that does not turn the PC into an Xbox-style UMA system.
- Windows also reports “shared GPU memory”. That normally means system RAM that Windows can make available to the GPU; it should not be confused with dedicated VRAM or with Xbox unified memory.

A compatibility runtime therefore needs to preserve the *behaviour* expected by the game, not merely allocate the same number of gigabytes on the PC. Among other things, it needs to handle:

1. **Addressability:** the title may expect a memory range or GPU virtual address to refer to data that is also available to the CPU.
2. **Aliasing:** more than one GPU view or descriptor may refer to overlapping pages of the same title memory.
3. **Coherency:** CPU writes and GPU writes must become visible to the other processor at the correct time.
4. **Residency:** resources needed by a GPU command must be resident in a usable memory location.
5. **Transfer cost:** when memory is mirrored between RAM and VRAM, the runtime must know what changed and avoid copying large unchanged ranges every frame.
6. **Budgeting:** GTA VI may select Series X or Series S resource budgets, texture detail and streaming behaviour. The PC must accommodate those allocations within its own RAM, VRAM and driver limits.

A runtime can solve some of these through direct/shared mappings, and other parts through mirrors, change tracking, copies, page tables, residency control or texture streaming. It does not need to use one technique for every allocation.

### A terminology warning

“Shared memory” in GPU shader documentation can also mean *thread-group local memory* (for example, AMD LDS). That is not the same thing as Xbox CPU/GPU unified memory. A setting that fixes shader LDS bounds or shader shared-memory atomics is a GPU correctness fix, not proof that the runtime has recreated the console's unified physical-memory architecture.

---

## 2. At-a-glance comparison

| Repository | Main lineage / role | What its documented memory approach is | Does the public documentation demonstrate a complete Xbox UMA replacement? |
|---|---|---|---|
| [ProjectLeonida/mandy](https://github.com/ProjectLeonida/mandy) | GTA VI-specific Windows runtime; D3D12 renderer descended from VIctory and its forks | Tracks title-memory changes, moves large memory comparisons to the GPU, handles aliased/page-backed texture updates, and has an optional CPU-mapped-VRAM / BAR path for eligible windows | **No complete physical UMA clone is claimed.** It documents several concrete compatibility and copy-reduction mechanisms. |
| [fxceless/victory-fork](https://github.com/fxceless/victory-fork) | VIctory fork; current tree moved to VIctory-NVIDIA | As of 27 Nov 2026, based on VIctory-NVIDIA's tree; inherits GPU-side comparisons and VRAM budgeting / frame-generation reservation | **No separate UMA design documented.** Current memory behaviour is largely inherited. |
| [Marvisak/VIctory](https://github.com/Marvisak/VIctory) | Original VIctory runtime | Runs native x64 title code; represents title memory and bridges it to host D3D12 GPU resources; README describes changed-memory copies and substantial RAM + VRAM use | **Not a no-copy UMA model.** Its documented design still has host-side memory and GPU-side resource/transfer work. |
| [xcl-dev/xcl](https://github.com/xcl-dev/xcl) | General Xbox Series-to-Windows compatibility layer | Explicitly documents title graphics memory shared by CPU and GPU without copies, up to 16 GB, using 4-GiB windows; reports GPU tests for loads, stores and atomics | **The clearest explicit no-copy shared-title-memory implementation in this list**, though that does not make PC hardware physically identical to Xbox GDDR. |
| [zortos293/XSEmu](https://github.com/zortos293/XSEmu) | Launcher and experimental runner built on XCL | Uses XCL's loader, kernel/runtime shims, title memory and D3D12.X translation | **Inherited from XCL rather than a distinct UMA design.** The repo explicitly says XCL's results are XCL's, not XSEmu's own compatibility results. |
| [cyberclanker/victory-rhi](https://github.com/cyberclanker/victory-rhi) | VIctory-derived fork; current README identifies the program as “foxhound” | VRAM planning budget, full-detail vs. demand texture loading, tiled-heap soft views/copies, write-combined copy-back controls and buffer preallocation | **No.** Primarily a discrete-VRAM and resource-transfer management strategy. |
| [itzwayago/VIctory-Tux](https://github.com/itzwayago/VIctory-Tux) | Linux build of VIctory under Wine/Proton + vkd3d-proton | Optimizes 8-GB VRAM, small PCIe BAR1, resource residency, mip selection, placement reuse, texture queues and copy-back | **No.** Focuses on the discrete GPU memory/PCIe bottlenecks on Linux. |
| [trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) | NVIDIA-focused VIctory fork; incorporates foxhound work | Moves memory comparisons to the GPU, budgets texture memory and reserves part of the budget for DLSS Frame Generation; exposes RAM/VRAM/copy metrics | **No full UMA mapping documented.** It reduces synchronization/copy overhead and manages the discrete VRAM budget. |
| [Keel62155/VIctoryUnified](https://github.com/Keel62155/VIctoryUnified) | Combined VIctory fork with optimizations from several branches | CPU/GPU synchronization and residency improvements, texture mip reduction, Resizable BAR support and memory-transfer telemetry | **Not demonstrated as complete.** Its roadmap still lists demand-driven synchronization and eliminating redundant RAM-to-VRAM transfers as upcoming goals; Xbox UMA translation is listed as an area of interest. |

---

# 3. Repository-by-repository analysis

## 3.1 [ProjectLeonida/mandy](https://github.com/ProjectLeonida/mandy)

**Role:** GTA VI-specific Xbox-to-Windows runtime. Its current README says the game’s x86-64 code runs natively, Xbox system software is reimplemented, and graphics programs are translated for the PC GPU. The current game-facing runtime is the `d3d12/` runtime, which grew from VIctory and its forks.

**Most relevant documentation:**
- [Main README](https://github.com/ProjectLeonida/mandy/blob/main/README.md)
- [D3D12 runtime README](https://github.com/ProjectLeonida/mandy/blob/main/d3d12/README.md)
- [GPU memory/page tracking: `crates/leonida-gpu/src/`](https://github.com/ProjectLeonida/mandy/tree/main/d3d12/crates/leonida-gpu/src)
- [Shader lowering: `crates/leonida-shader/src/emit/lower.rs`](https://github.com/ProjectLeonida/mandy/blob/main/d3d12/crates/leonida-shader/src/emit/lower.rs)

### The approach

Mandy does not simply try to allocate a single PC memory block and call it Xbox UMA. Its renderer has to make Xbox title memory and the PC's D3D12 resources behave consistently. The documented approach combines several mechanisms:

#### A. Keep title memory semantics and maintain GPU-side representations

The runtime runs the title's original x64 code in the Windows process. The renderer translates the console's graphics operations into host D3D12 operations. In this design, the title's memory is still meaningful to the game as title memory, while the GPU backend needs host D3D12 resources and correct visibility of the data.

The repository documents cases where the same title memory can be reached through multiple views or page mappings. A simple “copy the buffer once” approach would be incorrect: a CPU-side refresh could overwrite more recent data that a shader wrote through another GPU view. The runtime therefore has to track writes and refreshes at the right granularity and at the right point in the frame.

#### B. Move large memory-change comparisons onto the GPU

One of the most significant optimizations is the `LEONIDA_CARD_BUFFERS_MIN_MB` / `LEONIDA_CARD_BUFFERS_MB` path.

The D3D12 README describes the previous CPU-side cost as comparing about **190 MB of title memory per frame** to determine what the title had changed. For copies of 1 MiB or larger, the runtime can move the comparisons onto the graphics card. The README reports that, in its measured test, copy-back time fell from roughly **27 ms to 10 ms per frame**, while the frame rate rose from about **11 to 21.8 FPS** after the relevant configuration was enabled.

This is important, but it is not the same as eliminating RAM/VRAM separation. The runtime is optimizing the process of finding changed data and deciding what must be copied or refreshed. The fact that it moves comparisons to the GPU shows that synchronization and data movement remain real costs.

#### C. Deal with aliases and page-backed texture updates

Mandy's D3D12 README documents several correctness mechanisms for title memory that can be viewed or modified through different GPU mappings:

- `LEONIDA_PAGE_WRITES`: catches certain texture writes that occur before normal upload/DirectStorage paths have filled the relevant data, then refreshes the affected textures.
- `LEONIDA_HEAP_RECHECK_EVERY`: periodically rechecks textures selected through descriptor-heap indices, to catch data that changed through another view.
- `LEONIDA_PARTIAL_WRITTEN`: refreshes partially mapped textures after writes are detected, instead of leaving stale texels from a previous page occupant.
- `LEONIDA_PAINTED_EVERY`: periodically inspects memory under different slots to detect changes that were not otherwise signalled.
- `LEONIDA_PICKED_WRITES`: prevents a refresh from copying older title-memory bytes over buffers that shaders are currently writing through heap-selected views.

These are primarily **memory-coherency and alias-tracking measures**. They are essential when converting a console's page/heap model to PC D3D12 resources. They should not be confused with the GPU's tiny thread-group LDS shared memory.

#### D. Use CPU-mapped VRAM windows where supported (BAR / Resizable BAR path)

This is a particularly interesting Mandy feature.

The D3D12 README documents `LEONIDA_WINDOWS_BAR_MB` / `-WindowsBarMB`. It says a cap of **3072 MiB** lets eligible title-memory windows use CPU-mapped VRAM while the graphics card has room. It recommends Resizable BAR for this path.

The motivation is a reported failure on a PC with **16 GB of system RAM and an RTX 3060**: Windows shared-GPU-memory usage approached its limit during world loading, followed by `0x8007000E` and a driver fault. The README says the launcher enables this BAR path automatically on PCs with less than 24 GB RAM and leaves it off on larger-RAM systems by default.

This is not the same as the Xbox physical-memory pool. It is a PC-specific way to expose eligible GPU-local memory to the CPU through a BAR mapping, under a configurable budget. It can reduce reliance on system-RAM-backed shared GPU memory and/or copies for the mapped ranges, but it remains subject to the host GPU, driver, BAR aperture, PCIe link and D3D12 implementation.

#### E. Preserve console-specific memory budgets

The Series S and Series X profiles are not just resolution switches. Mandy's README notes that the title selects different levels of detail, effects and memory budgets according to the console profile. This matters because a Series X profile can request more resources than a Series S profile even at the same render resolution.

### What Mandy does not prove

Mandy documents meaningful memory compatibility work, including GPU-side comparisons and an optional BAR-mapped path. It does **not** claim that a normal PC with separate RAM and VRAM has become physically identical to the Xbox's shared GDDR6 architecture. The same README still describes tens of megabytes of title-memory transfers per frame and shows that PCIe bandwidth can affect performance.

**Assessment:** The most detailed GTA VI-specific memory-bridging strategy in this list. It combines alias/coherency handling, GPU-assisted change detection, copy reduction and optional CPU-visible VRAM mapping. It is a hybrid translation strategy, not a literal recreation of the Xbox memory hardware.

---

## 3.2 [fxceless/victory-fork](https://github.com/fxceless/victory-fork)

**Role:** A VIctory fork whose current public state changed substantially on 27 November 2026.

**Most relevant documentation:**
- [README](https://github.com/fxceless/victory-fork/blob/main/README.md)
- [Current repository history](https://github.com/fxceless/victory-fork/commits/main)
- [VIctory-NVIDIA base](https://github.com/trustno1-coder/VIctory-NVIDIA)

### Important repository-history detail

The README says that, as of **27 November 2026**, this repository is based on `trustno1-coder/VIctory-NVIDIA` at commit `959dcaf`, and that this tree replaced the fork's own previous line of work. The stated reason is that VIctory-NVIDIA performed better in the maintainer's comparison on the development PC. Therefore, the current `victory-fork` should not be described as a wholly independent memory architecture.

### The approach in its current state

Its current memory behaviour is largely inherited from VIctory-NVIDIA and the foxhound line:

1. **Host-side title memory plus GPU-side resource management:** it uses the same broad VIctory runtime model rather than turning the PC into an Xbox UMA device.
2. **GPU-side memory comparisons:** it inherits the optimisation that moved large memory comparisons from the CPU to the GPU, reducing CPU work associated with finding changed title-memory ranges.
3. **VRAM budget management:** textures are admitted up to a configured GPU-memory budget rather than allowing all texture resources to consume every last byte of VRAM.
4. **Frame-generation reservation:** the README says that when Frame Generation is enabled from startup, the launcher reserves about one fifth of the budget (slightly less while Frame Generation is merely prepared). This leaves room for the frame-generation resources.
5. **Telemetry:** the F3 panel reports copies, RAM and VRAM, making it easier to see whether the runtime is running into system-memory or GPU-memory pressure.

The repository warns that enabling Frame Generation after the textures have already filled a 12-GB card can still put the memory use over budget and produce uneven behaviour. This is a VRAM budgeting issue, not evidence that the game is using Xbox-style unified memory on the PC.

### What is not independently demonstrated

The current README does not describe a separate no-copy UMA mapping system unique to fxceless/victory-fork. It explicitly records the move to the VIctory-NVIDIA tree. Any comparison of its current memory strategy should therefore give credit to the inherited upstream work rather than treating the branch as an independent implementation.

**Assessment:** A downstream integration of the NVIDIA-focused memory strategy. Its key contributions in the current snapshot are the inherited GPU-side comparisons, VRAM budgeting, Frame Generation reservation and monitoring—not a distinct Xbox UMA replacement.

---

## 3.3 [Marvisak/VIctory](https://github.com/Marvisak/VIctory)

**Role:** The original VIctory runtime, which runs the Xbox title's x86-64 code unchanged inside a Windows process and supplies the console platform underneath it.

**Most relevant documentation:**
- [Main README](https://github.com/Marvisak/VIctory/blob/main/README.md)
- [Architecture](https://github.com/Marvisak/VIctory/blob/main/docs/architecture.md)

### The approach

VIctory's architecture divides the work between the title, compatibility services and a host D3D12 renderer:

- `victory-loader` maps and starts the title's native x86-64 executable and DLLs.
- `victory-hle` implements console APIs or forwards compatible calls to Windows.
- `victory-gpu` implements D3D12.X objects, command lists and the conversion of GPU memory behaviour into host D3D12 resources.
- `victory-shader` translates Xbox shader programs for the host GPU.
- `victory-formats` deals with console texture layout, tiling and detiling.

### Unified-memory handling

VIctory does not document a complete no-copy Xbox UMA pool. Its README describes a bridge between title memory and host GPU resources:

- In the menu path, the renderer draws and presents on host D3D12 and copies only changed title memory.
- In the world path, the renderer can access title memory by address from GPU work, and creates textures when shaders first read them.
- Its README reports a run using around **33 GB of Windows commit** (RAM plus page file) and about **10 GB of video memory**.

That RAM/VRAM footprint is important. It shows why “the PC has enough total memory” is not by itself a solution. A 32-GB RAM + 12-GB VRAM PC does not provide one interchangeable 44-GB memory pool. The runtime has to keep title memory, graphics resources, address mappings and their synchronization correct within the limits of Windows and the GPU driver.

The architecture document labels the GPU crate's role as “GPU memory → host D3D12”. The documented design should therefore be understood as a host-memory / host-GPU resource bridge, not as physical UMA equivalence.

### Current status and limitations

The main README reports that the game reaches the world and renders it, but the status snapshot still lists very low world frame rates and substantial remaining GPU work. The memory path is part of a research runtime, not a fully optimized final port.

**Assessment:** The foundational VIctory approach is to emulate the console's memory and graphics interfaces over host Windows memory and D3D12 resources. It can preserve title-memory address semantics and transfer changed data, but the public documentation does not claim a full copy-free UMA implementation.

---

## 3.4 [xcl-dev/xcl](https://github.com/xcl-dev/xcl)

**Role:** General Xbox Series X|S-to-Windows compatibility layer. Unlike the VIctory repositories, XCL is designed as a general runtime rather than a GTA VI-specific renderer.

**Most relevant documentation:**
- [Main README](https://github.com/xcl-dev/xcl/blob/main/README.md)
- [XCL design specification](https://github.com/xcl-dev/xcl/blob/main/docs/specs/2026-11-20-xcl-design.md)
- [Handoff / implementation status](https://github.com/xcl-dev/xcl/blob/main/HANDOFF.md)
- [Source tree](https://github.com/xcl-dev/xcl/tree/main/crates/xcl)

### The approach

XCL runs the game's x64 code as-is on the host CPU. Calls into Xbox console libraries go to XCL's own implementations. It replaces the console-specific loader/runtime and translates D3D12.X / RDNA2 shader functionality to Windows D3D12 and DXIL.

### The explicit shared-memory implementation

XCL's README is the clearest of these nine repositories on the exact subject. Its status table marks the Memory feature as implemented and describes:

- Title graphics memory shared by the CPU and GPU **without copies**.
- Support up to **16 GB**.
- Use of **4-GiB windows**.
- GPU tests for loads, stores and atomic operations across windows.

XCL separately says its `kernelx` implementation handles title memory, including the budget from `MicrosoftGame.Config` and physical pages. That is distinct from the graphics-memory entry: one part emulates the title's system/kernel memory model, while another exposes graphics memory to both CPU and GPU.

### Why this matters

The key difference from a simple RAM-to-VRAM mirror is that XCL claims to provide the CPU/GPU-visible title graphics memory through a shared backing arrangement, avoiding a copy for the tested memory-access path. The reported GPU tests for loads, stores and atomics across the windows are relevant because reads alone would not be enough; the GPU must also be able to update shared data correctly.

### What “without copies” should and should not mean

It is reasonable to describe this as XCL's **no-copy shared title-graphics-memory implementation** because that is what the project's own status table says. It is not reasonable to infer that:

- the PC has become physically identical to an Xbox Series console;
- every GPU, driver and Windows configuration supports identical behaviour;
- all of the game's allocations use this path;
- texture streaming, resource residency, decompression and every other graphics transfer become free;
- the PC now has the same memory bandwidth, latency or contention behaviour as Xbox GDDR6.

It is a software compatibility implementation of the relevant shared-memory behaviour, not a change to the physical memory hardware in the PC.

**Assessment:** The strongest explicitly documented no-copy shared title-graphics-memory solution among the repositories in this request. It is the best one to inspect when the question is specifically “how can an Xbox title's graphics memory be accessible to both CPU and GPU on Windows without repeatedly copying it?”

---

## 3.5 [zortos293/XSEmu](https://github.com/zortos293/XSEmu)

**Role:** Windows launcher and experimental Xbox Series title runner built on XCL.

**Most relevant documentation:**
- [Main README](https://github.com/zortos293/XSEmu/blob/main/README.md)
- [How it works](https://github.com/zortos293/XSEmu/blob/main/README.md#how-it-works)
- [Source layout](https://github.com/zortos293/XSEmu/blob/main/README.md#repository-layout)
- [Upstream and licence](https://github.com/zortos293/XSEmu/blob/main/README.md#upstream-and-licence)

### The approach

XSEmu is not a separate physical Xbox emulator. Its own README says that XSEmu Core uses XCL to run a game's x64 code on the PC and provide the console libraries that Windows does not have. It explicitly says it does not emulate the Xbox CPU or hardware.

The documented path is:

1. Map the title executable and DLLs into the XSEmu process.
2. Run the title's native x64 code on the host CPU.
3. Route console-library imports through XCL's high-level replacements.
4. Translate D3D12.X calls into real PC D3D12 objects.
5. Translate console RDNA2 shaders into HLSL/DXIL.
6. Use the title-memory path for file/DirectStorage data decompression and GPU resource operations.

### Unified-memory handling

XSEmu's memory implementation is inherited from XCL. Its source layout identifies `crates/xcl` as the Core, and its README says the project started from XCL commit `f311ca5` and merges general fixes from XCL.

That means the relevant shared-memory approach is the XCL implementation described in section 3.4—not a new independent memory architecture invented by XSEmu.

There is also an important qualification in XSEmu's own README: it says that compatibility results recorded in the upstream XCL README are XCL's results, not XSEmu's. Therefore, do not automatically attribute XCL's GTA/title test results or validation status to XSEmu itself.

**Assessment:** Treat XSEmu as an XCL-based runner and launcher. It inherits XCL's memory code, but its own project status and test evidence need to be evaluated separately.

---

## 3.6 [cyberclanker/victory-rhi](https://github.com/cyberclanker/victory-rhi)

**Role:** A VIctory-derived renderer fork. One repository detail is worth noting: the current README identifies the project/program as **foxhound**, even though the GitHub repository URL is `victory-rhi`.

**Most relevant documentation:**
- [Main README](https://github.com/cyberclanker/victory-rhi/blob/main/README.md)
- [Repository history](https://github.com/cyberclanker/victory-rhi/commits/main)

### The approach

This project focuses much more on managing limited discrete-GPU memory and reducing the overhead of the PC renderer than on providing a new unified-memory model.

Its documented controls include:

#### A. Explicit VRAM planning budget

The launcher has a VRAM limit setting, with Auto or user-selected values from 6 to 24 GB. The associated `VICTORY_VRAM_BUDGET_MB` setting is described as the maximum video memory the layer plans with. It is a planning budget, not a guarantee that Windows or the driver will never allocate anything outside that number.

#### B. All textures vs. demand-loaded detail

The launcher offers:

- **All detail loaded:** intended for 12 GB VRAM or more.
- **Detail on demand:** for cards with less VRAM; it can result in blur while detail arrives.

This is a form of memory pressure management: keep less texture detail resident when the card cannot hold the full working set.

#### C. Tiled heap page mappings / “soft views”

`VICTORY_SOFT_VIEWS=copies` is documented as keeping the title's tiled-heap page mappings without Windows views, avoiding freezes at scene cuts. This is a compatibility workaround around how the console's page-mapped/tiled resources are represented in the Windows runtime. It should be viewed as a software mapping/copy strategy, not as physical UMA.

#### D. Control which data is copied back

`VICTORY_WC_NO_BACK` and its minimum-size setting prevent shader writes into large write-combined copies from being copied back under the configured conditions. This is a transfer optimization: avoid a costly reverse copy when that write-back is not needed for the next consumer.

#### E. Pre-create buffers

`VICTORY_BUFFERS_AHEAD` controls a background thread that makes 64-KiB buffers before the title asks for thousands of them in a frame. This reduces allocation work and spikes, but it is not a shared-memory mapping mechanism.

#### F. Leave room for Frame Generation

The README says DLSS Frame Generation adds about **1.4 GB of VRAM**. The runtime therefore needs enough room beyond the title's texture and render-target allocations.

### What the measurements suggest

The README reports a test on a 12-GB RTX 4070 SUPER with around **19 GB RAM in use**, **28 GB committed** and **11.9 GB VRAM in use**. That is a practical illustration of the mismatch between the title's total working set and the discrete GPU's VRAM capacity.

**Assessment:** This is a VRAM-budgeting, texture-streaming, page-mapping and copy-back optimisation path. It does not document an Xbox-style CPU/GPU no-copy memory pool. It is useful for understanding how a VIctory renderer can survive on a discrete GPU with finite VRAM.

---

## 3.7 [itzwayago/VIctory-Tux](https://github.com/itzwayago/VIctory-Tux)

**Role:** A Linux-oriented VIctory build using Wine/Proton and vkd3d-proton, with a particular focus on GPUs that have 8 GB VRAM.

**Most relevant documentation:**
- [Main README](https://github.com/itzwayago/VIctory-Tux/blob/main/README.md)
- [Linux guide](https://github.com/itzwayago/VIctory-Tux/tree/main/docs)
- [Benchmark and hardware details](https://github.com/itzwayago/VIctory-Tux/blob/main/README.md)

### The approach

VIctory-Tux is not trying to make PC memory physically unified. It addresses two separate bottlenecks:

1. The cost of mapping, synchronizing and copying resources through the Linux Wine/Proton/vkd3d-proton stack.
2. The limited VRAM and small PCIe BAR1 aperture on mainstream discrete GPUs.

The README describes a test configuration with an RTX 2060 SUPER 8 GB and **256 MiB PCIe BAR1**. It combines several strategies:

#### A. Reduce the number and size of GPU buffers

The `VICTORY_CARD_BUFFERS_MIN_KB=256` configuration is described as applying a 1-GiB cap to card buffers. `VICTORY_CARD_ROOM_FOR_TARGETS_MB=1024` reserves 1 GiB for render targets and related graphics resources.

#### B. Drop oversized texture mip levels selectively

For 8-GB GPUs, the project can drop selected mip levels for textures at or above 2048 pixels. This lowers VRAM consumption and texture upload pressure without indiscriminately lowering every texture's quality.

#### C. Reuse small placements and prioritize texture streaming

The README describes:

- 4-KiB placement reuse;
- a three-tier `TextureQueue` priority system;
- `WAIT_RESIDENT=0`, avoiding long waits for resources to become resident;
- settings aimed at preventing “no-room” eviction storms.

The reported result is eliminating long residency pauses and repeated no-room evictions in the tested scenes. These changes address the host GPU's residency and allocation limits; they do not create an Xbox-style unified memory pool.

#### D. Reduce CPU/GPU copy-back and descriptor overhead

The Linux port also works around Wine and vkd3d-proton overhead. The README reports improvements from `VICTORY_WC_NO_BACK`, asynchronous texture readback, batched view/copy work, in-place operations and asynchronous command submission. It reports lower copy-back time and fewer off-element view copies.

These optimizations are relevant to the broader UMA problem because copying and synchronizing data between host memory and GPU resources is expensive. But they optimize the transfer path rather than eliminating the underlying PC distinction between system RAM and discrete VRAM.

### What makes this repository different

VIctory-Tux focuses on the Linux compatibility stack and the constraints of smaller GPUs. Its BAR1 discussion is particularly relevant: a 256-MiB aperture can become a bottleneck for some CPU-visible GPU-memory operations, even when the card has 8 GB of local VRAM.

**Assessment:** The most targeted repository in this list for **8-GB VRAM + small BAR1 + Linux residency/copy overhead**. It is a strong discrete-memory optimisation project, not a complete UMA implementation.

---

## 3.8 [trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA)

**Role:** NVIDIA-focused VIctory fork, built from several VIctory community branches and later incorporating the foxhound renderer line.

**Most relevant documentation:**
- [Main README](https://github.com/trustno1-coder/VIctory-NVIDIA/blob/main/README.md)
- [Foxhound design and findings referenced by the README](https://github.com/trustno1-coder/VIctory-NVIDIA/tree/main/docs)

### The approach

VIctory-NVIDIA is centred on improving the performance and stability of the VIctory renderer on NVIDIA GPUs. Its memory-related changes are primarily **GPU-side tracking and VRAM budget management**.

#### A. Move title-memory comparisons to the GPU

The README specifically lists “memory compares moved to the card” as a performance improvement. Its reported measurement shows a change from roughly 11 to 22 FPS after this and other optimisations in the measured base scenario.

The practical rationale is that the CPU should not spend a large part of every frame scanning or comparing large title-memory regions to discover which data changed. Doing more of that comparison work on the GPU reduces CPU-side work and can lower the cost of preparing the next frame.

This is not the same as having one physical memory pool. The runtime still needs a mechanism to represent title data and host GPU resources, and to keep them coherent.

#### B. Budget texture memory around Frame Generation

The README explains that the layer fills the card with textures up to its budget. When Frame Generation is enabled from startup, the launcher holds back about **one fifth of the budget** (slightly less while Frame Generation is only prepared), leaving room for the additional resources it needs.

If Frame Generation is enabled after a 12-GB card is already full, the budget can still be exceeded and performance may become uneven. The F3 panel reports RAM, VRAM and copy statistics to help diagnose this.

#### C. Expose memory and transfer telemetry

The F3 overlay reports the GPU and submitting thread load, copies, RAM and VRAM. This is useful because a low frame rate may come from CPU-side comparison/copy work, VRAM pressure or GPU execution rather than simply from a lack of raw GPU compute power.

### What is not documented

The public README does not claim that VIctory-NVIDIA has XCL's explicit no-copy shared-title-graphics-memory mapping. Its documented strengths are moving comparisons to the GPU, reserving VRAM for frame generation, tuning resource budgets and measuring memory activity.

**Assessment:** A renderer optimisation and NVIDIA compatibility branch. It reduces the CPU cost of handling title memory and manages the GPU's separate VRAM pool, but it should not be described as a full Xbox UMA replacement.

---

## 3.9 [Keel62155/VIctoryUnified](https://github.com/Keel62155/VIctoryUnified)

**Role:** A combined VIctory fork that brings together renderer, shader, NVIDIA and memory-related work from several community repositories.

**Most relevant documentation:**
- [Main README](https://github.com/Keel62155/VIctoryUnified/blob/main/README.md)
- [Development roadmap](https://github.com/Keel62155/VIctoryUnified/blob/main/README.md#development-roadmap)
- [Progress document](https://github.com/Keel62155/VIctoryUnified/blob/main/PROGRESS.md)

### The approach

VIctoryUnified explicitly advertises CPU/GPU memory-synchronization improvements, texture streaming and residency optimizations, Resizable BAR support and special attention to GPUs with 8 GB VRAM.

Its public README describes several concrete features:

#### A. Reduce GPU texture memory demand

It can lower eligible texture resolution inside the graphics runtime:

| Mode | Texture resolution | Approximate memory for eligible textures |
|---|---:|---:|
| Full | Original | 100% |
| Half | Half width and height | 25% |
| Quarter | Quarter width and height | 6.25% |

The percentages are theoretical savings for eligible textures, not total GPU memory savings. Render targets and other incompatible resources are excluded. The goal is to reduce the stored high-resolution mip levels, allocations, upload work and VRAM pressure.

#### B. Improve synchronization and residency

The README lists:

- CPU/GPU memory synchronization improvements;
- texture streaming and residency optimizations;
- asynchronous command submission;
- multithreaded graphics command translation;
- optimized descriptor synchronization;
- Resizable BAR support.

These are relevant to translating the Xbox resource model onto a PC with separate RAM and VRAM. They can reduce stalls, redundant work and the cost of keeping resources available to the GPU.

#### C. Monitor both dedicated and shared GPU memory

The F3 statistics overlay is documented as reporting memory-transfer activity and dedicated/shared GPU-memory usage. That telemetry can help distinguish local VRAM pressure from use of Windows shared GPU memory.

However, Windows “shared GPU memory” is not the same thing as the Xbox's shared physical GDDR pool. A telemetry field for shared GPU memory does not, by itself, establish that the runtime has reproduced Xbox UMA.

#### D. Be careful about what is implemented vs. planned

This is the key qualification in VIctoryUnified's README. Under **Upcoming Goals**, it still lists:

- demand-driven memory synchronization;
- elimination of redundant RAM-to-VRAM transfers;
- more efficient asynchronous buffer uploads.

Under **Areas of particular interest** for contributors, it also lists **Xbox unified memory translation** and memory residency/allocation.

Therefore, although VIctoryUnified reports existing synchronization/residency improvements and texture memory controls, its own roadmap indicates that further memory synchronization and redundant-transfer elimination remain work to do. The README does not establish that a full no-copy UMA implementation is already complete.

**Assessment:** A broad optimisation bundle that makes the VIctory renderer more practical on mainstream PCs, especially 8-GB GPUs. It addresses memory pressure and transfer overhead, but its own roadmap treats deeper UMA translation as ongoing research rather than a finished feature.

---

# 4. What is actually different between the approaches?

These repositories can be grouped into four broad approaches.

## A. Shared backing / no-copy title graphics memory

**Best documented example:** XCL.

The project explicitly says title graphics memory is shared by CPU and GPU without copies, up to 16 GB using 4-GiB windows, and reports GPU tests for loads, stores and atomics. XSEmu inherits this implementation from XCL.

This approach attempts to preserve the shared-memory behaviour directly, rather than maintaining a separate RAM copy and VRAM copy for every relevant allocation.

## B. Host memory plus GPU-side mirrors, change detection and selective transfers

**Examples:** Marvisak/VIctory, Mandy/Leonida and VIctory-NVIDIA.

The runtime represents the title's memory on the PC and makes graphics data available to the GPU through host D3D12 resources, mappings, mirrors or other GPU-visible representations. It tracks what changed and attempts to avoid unnecessary copies. Mandy and VIctory-NVIDIA specifically move some comparison work onto the GPU. Mandy additionally documents alias/page-write tracking and a BAR-based CPU-visible-VRAM path.

This is a hybrid approach: some operations can be mapped or GPU-visible, while others still require copies or refreshes. Its performance depends on how much memory changes each frame and how efficiently the runtime tracks it.

## C. Discrete-VRAM budgeting, residency and streaming

**Examples:** foxhound / `victory-rhi`, VIctory-Tux and parts of VIctoryUnified and VIctory-NVIDIA.

These projects assume that the PC has finite dedicated VRAM. They reserve space for render targets and Frame Generation, choose which textures remain resident, drop or delay mip levels, reuse allocations and avoid long residency waits.

These optimizations can make a large Xbox working set fit on an 8-GB or 12-GB GPU more reliably. They do not, by themselves, recreate the Xbox shared-memory pool.

## D. An inherited implementation rather than a new memory architecture

**Examples:** XSEmu and the current fxceless/victory-fork tree.

XSEmu is based on XCL. The current fxceless/victory-fork tree is based on VIctory-NVIDIA. Their memory behaviour should be analysed as inherited from those projects unless the fork documents a specific new change.

---

# 5. Practical conclusions

### Which repository is most interesting for actual unified-memory translation?

**XCL** is the clearest starting point because its README explicitly documents CPU/GPU-shared title graphics memory without copies, a 16-GB capacity using 4-GiB windows, and GPU load/store/atomic tests.

**XSEmu** is worth examining as an XCL-based runner, but do not attribute XCL's test results to XSEmu without separate evidence.

### Which GTA VI-specific repository has the most detailed memory-bridging work?

**ProjectLeonida/mandy**. Its D3D12 README describes page/alias write tracking, GPU-side comparisons of large title-memory regions, a CPU-mapped-VRAM/BAR option and the effect of PCIe bandwidth on frame preparation. It is a useful implementation to study for the practical problems of translating a console title to a discrete-GPU PC.

### Which project is focused on reducing RAM-to-VRAM transfer overhead?

Mandy, VIctory-NVIDIA and VIctory-Tux all document work aimed at reducing CPU-side comparison/copy work. VIctoryUnified also lists further reductions in redundant RAM-to-VRAM transfers as an upcoming goal.

### Which project is focused on fitting the game into smaller VRAM capacities?

VIctory-Tux is particularly explicit about 8-GB GPUs, a 256-MiB BAR1 aperture, texture mip selection, placement reuse and residency. The `victory-rhi` / foxhound line is also explicit about VRAM budgets and demand-loaded texture detail.

### Does Resizable BAR solve unified memory?

No. Resizable BAR can allow the CPU to map a larger portion of a discrete GPU's local VRAM address space. This can be useful for specific access patterns and is relevant to Mandy and VIctoryUnified. It does not merge the PC's system RAM and GPU VRAM into a single physical pool, nor does it guarantee Xbox-like bandwidth and latency.

### Does having 32 GB RAM plus 12 GB VRAM mean the PC has 44 GB of equivalent memory?

No. The two pools have different performance and addressing properties. Some resources can be mapped or shared, but the game/runtime still has to manage where they live, how the GPU accesses them and when copies or synchronization are needed.

---

# 6. Important questions for further source-code review

For a deeper implementation comparison, these are the questions worth asking while reading the Rust/C++ code:

1. **What is the backing allocation?** Is title graphics memory backed by ordinary system pages, a D3D12 upload/readback heap, default GPU-local memory, or another shared resource mechanism?
2. **How are CPU and GPU virtual addresses related?** Does the runtime expose one backing allocation through multiple mappings, or keep separate host and GPU copies?
3. **How is a GPU write made visible to the CPU?** Is it coherent automatically, explicitly invalidated, copied back, or detected by scanning/comparing?
4. **How are aliased pages handled?** Can two descriptors or tiled-heap mappings refer to the same physical title-memory pages, and does a write through one alias invalidate other views?
5. **What is the unit of tracking?** Whole allocation, page, tile, descriptor, buffer range, or modified byte range?
6. **How much data is copied per frame?** Look for copy-back counters, GPU compare bytes, staging-buffer sizes and readback timings.
7. **What happens under VRAM pressure?** Does the runtime evict, stream lower mips, wait for residency, use host-visible memory or fail allocation?
8. **Does the path depend on ReBAR / BAR1?** If so, what happens on GPUs with a small BAR aperture or without Resizable BAR?
9. **Which tests validate correctness?** Look for cross-window loads/stores/atomics, aliasing tests, write-after-read tests, texture page-remap tests and actual game results.
10. **Are measured results from the repository itself?** A fork may inherit source code but not inherit the same tested hardware, benchmark route or compatibility status.

---

# 7. Source links

The analysis above is based primarily on the repositories' own READMEs, architecture documents and technical status descriptions. The most useful source links are collected here for follow-up:

1. [ProjectLeonida/mandy — main README](https://github.com/ProjectLeonida/mandy/blob/main/README.md)
2. [ProjectLeonida/mandy — D3D12 runtime README](https://github.com/ProjectLeonida/mandy/blob/main/d3d12/README.md)
3. [fxceless/victory-fork — README and 27 November 2026 lineage note](https://github.com/fxceless/victory-fork/blob/main/README.md)
4. [Marvisak/VIctory — README](https://github.com/Marvisak/VIctory/blob/main/README.md)
5. [Marvisak/VIctory — architecture](https://github.com/Marvisak/VIctory/blob/main/docs/architecture.md)
6. [xcl-dev/xcl — README](https://github.com/xcl-dev/xcl/blob/main/README.md)
7. [xcl-dev/xcl — design specification](https://github.com/xcl-dev/xcl/blob/main/docs/specs/2026-11-20-xcl-design.md)
8. [xcl-dev/xcl — implementation handoff](https://github.com/xcl-dev/xcl/blob/main/HANDOFF.md)
9. [zortos293/XSEmu — README](https://github.com/zortos293/XSEmu/blob/main/README.md)
10. [cyberclanker/victory-rhi — README](https://github.com/cyberclanker/victory-rhi/blob/main/README.md)
11. [itzwayago/VIctory-Tux — README](https://github.com/itzwayago/VIctory-Tux/blob/main/README.md)
12. [trustno1-coder/VIctory-NVIDIA — README](https://github.com/trustno1-coder/VIctory-NVIDIA/blob/main/README.md)
13. [Keel62155/VIctoryUnified — README](https://github.com/Keel62155/VIctoryUnified/blob/main/README.md)
14. [Keel62155/VIctoryUnified — progress document](https://github.com/Keel62155/VIctoryUnified/blob/main/PROGRESS.md)

**Interpretation note:** This is a repository-documentation review, not a full independent audit of every source file or a benchmark run on all nine projects. Statements about implementation status and performance are attributed to each repository's own documentation. In particular, a feature being listed in a README is not proof that it works on every GPU, driver or memory configuration.
