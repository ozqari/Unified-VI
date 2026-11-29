\# GTA 6 PC Port Projects Explained: Static Recompilation vs. Compatibility Layers vs. Emulation — And the Unified Memory Problem



I've been looking into the different GTA 6 reverse-engineering and PC port projects on GitHub, and one thing I've noticed is that people often use terms like \*recompiler\*, \*emulator\*, \*compatibility layer\*, and \*native port\* interchangeably.



However, these approaches are technically very different.



There is also another major challenge that I think deserves more attention: \*\*the Xbox Series X|S unified memory architecture and how these projects deal with it when running on a conventional Windows PC.\*\*



I wanted to put together a breakdown of the different approaches, their advantages, limitations, and memory-related challenges.



\## 1. Static Recompilation / Native Port



Static recompilation attempts to translate the original Xbox executable's machine code into code that can run natively on Windows.



Instead of emulating the Xbox CPU, the project analyzes the original executable and translates its functions into native Windows code.



The intended result is a new executable that can run on PC.



Potential advantages:

\- Native CPU execution.

\- Potentially better performance than full hardware emulation.

\- More control over optimization.

\- Possibility of generating a standalone Windows executable.



Projects to investigate:

\- Xbox2Windows: https://github.com/R0Y00/Xbox2Windows

\- Project ReCity: https://github.com/ProjectReCity/ProjectReCity

\- G6Recomp: https://github.com/Kajcsi/G6Recomp



\### Unified memory problem



Static recompilation does not automatically solve the Xbox unified memory problem.



Xbox Series X|S uses a shared physical memory architecture where the CPU and GPU access the same system memory pool.



A conventional desktop PC with a dedicated NVIDIA or AMD GPU generally has:

\- System RAM for the CPU.

\- Dedicated VRAM for the GPU.

\- Separate memory allocation and transfer mechanisms.



This creates several challenges:



1\. Translating Xbox memory allocations into Windows memory allocations.

2\. Handling GPU resources that are directly accessible to the CPU on Xbox.

3\. Reproducing memory address mapping and alignment.

4\. Maintaining CPU/GPU memory coherency.

5\. Translating synchronization, barriers and resource transitions.

6\. Managing memory bandwidth and avoiding unnecessary copies.



Even if the CPU instructions are successfully recompiled, the resulting executable still needs a compatible memory architecture.



A static recompiler must therefore either reproduce the original memory behavior through a runtime or translate it into an equivalent PC memory model.



\## 2. Compatibility Layer / Runtime



A compatibility layer takes a different approach.



Instead of translating the entire game executable, it attempts to run the original Xbox executable while recreating the Xbox operating-system functionality that the game expects.



This includes:

\- Xbox kernel APIs.

\- Memory management.

\- File system and storage.

\- Audio and input.

\- Graphics APIs.

\- Shader translation.



The original x86-64 CPU instructions can execute directly on a compatible PC processor.



Projects to investigate:

\- XCL: https://github.com/xcl-dev/xcl

\- VIctory: https://github.com/marvisak/victory

\- Leonida: https://github.com/ProjectLeonida/Leonida

\- OpenScarlett: https://github.com/californiaAlmonds/OpenScarlett



\### Unified memory problem



This approach has to deal with the memory architecture directly.



It needs to reproduce Xbox memory allocation and GPU resource behavior using Windows APIs.



For example, when GTA 6 allocates memory that is accessible to both the CPU and GPU on Xbox, the compatibility layer must provide an equivalent arrangement on PC.



Possible approaches include:



\- Mapping shared memory into both CPU and GPU address spaces.

\- Using Direct3D 12 shared resources.

\- Using GPU-visible system memory.

\- Mapping dedicated VRAM into the CPU address space where supported.

\- Translating memory allocations into separate PC RAM and VRAM allocations.

\- Introducing explicit copies when direct sharing is unavailable.



The last option can introduce performance overhead.



\*\*Important:\*\* XCL already documents an implementation for title graphics memory shared between the CPU and GPU without copies, supporting up to 16 GB through 4 GiB mapping windows. This is an example of a compatibility layer actively addressing the unified-memory problem rather than simply ignoring it.



Repository: https://github.com/xcl-dev/xcl



However, implementing shared memory does not mean every PC GPU has the same bandwidth, latency or memory behavior as an Xbox Series GPU.



\## 3. Emulation



Traditional hardware emulation attempts to reproduce the original console's hardware and execution environment in software.



This is fundamentally different from a compatibility layer.



An emulator may need to reproduce:

\- CPU behavior.

\- GPU behavior.

\- Memory architecture.

\- Hardware-specific instructions.

\- Console peripherals and system functionality.



Full hardware emulation is generally a much more complicated approach, especially for modern consoles.



\### Unified memory problem



Hardware emulation has to reproduce the console's memory behavior as accurately as necessary.



The Xbox CPU and GPU share physical memory, but a conventional PC emulator host may have separate RAM and VRAM.



This introduces several problems:



\- Reproducing shared memory semantics.

\- Translating console physical memory addresses.

\- Handling CPU/GPU synchronization.

\- Reproducing memory barriers and cache behavior.

\- Avoiding expensive transfers between system RAM and VRAM.

\- Maintaining correct GPU resource visibility.



An emulator could simulate the console memory model while internally using separate host memory allocations, but that doesn't make the performance characteristics identical.



An important distinction: Some projects advertise themselves as Xbox emulators even though they are actually high-level compatibility layers rather than complete hardware emulators.



\## 4. Static Recompilation vs. Native Loading



These two concepts are particularly important because they are easy to confuse.



\*\*Static recompilation:\*\*

\- Analyzes the original executable.

\- Translates machine-code functions.

\- Generates new native Windows code.

\- Can potentially produce a new Windows executable.



\*\*Native loading:\*\*

\- Loads the original Xbox executable into a Windows process.

\- Executes its original CPU code.

\- Reimplements the Xbox APIs and system services it depends on.

\- Does not necessarily generate a new executable.



For example, G6Recomp has a static recompiler, but its current main execution approach is based on native loading.



\### Unified memory implications



Neither approach eliminates the memory problem.



Static recompilation changes how CPU code executes, while native loading preserves the original CPU instructions.



Both still need to handle:

\- Xbox virtual and physical memory behavior.

\- CPU/GPU shared allocations.

\- GPU-visible memory.

\- Memory synchronization.

\- Resource transitions.

\- Differences between Xbox and Windows memory management.



The main difference is where the compatibility work happens, not whether it is necessary.



\## 5. The Most Important Project: XCL



XCL deserves particular attention because it is a general-purpose Xbox compatibility layer rather than a GTA 6-specific project.



Repository: https://github.com/xcl-dev/xcl



Its responsibilities include:

\- Loading Xbox executables.

\- Implementing Xbox kernel and system APIs.

\- Handling memory management.

\- Translating Xbox graphics functionality.

\- Translating RDNA2 shaders into PC-compatible formats.

\- Handling audio, input and storage.



The interesting part is that XCL does not emulate the Xbox CPU. It executes the original x86-64 code directly on the PC processor.



\### Why XCL is particularly interesting for unified memory



Its documented memory implementation supports title graphics memory shared between the CPU and GPU without copies, using 4 GiB mapping windows.



This is particularly important because the Xbox memory architecture is not simply a matter of allocating an equivalent amount of PC RAM and VRAM.



The compatibility layer must also reproduce the addressability and synchronization behavior expected by the game.



XCL is therefore worth following not only for its GTA 6 compatibility work, but also for its memory-management implementation.



However, its shared-memory implementation does not eliminate hardware differences between desktop GPUs and Xbox hardware.



\## 6. Unified Memory: Xbox vs. PC



This is one of the biggest architectural differences between the target console and a typical gaming PC.



| Feature | Xbox Series X | Typical desktop PC |

|---|---|---|

| CPU memory | Shared GDDR6 | System DDR4/DDR5 |

| GPU memory | Shared GDDR6 | Dedicated GDDR6/GDDR7 VRAM |

| Physical memory pool | Unified | Usually separate |

| CPU/GPU sharing | Native shared physical memory | Requires supported shared-memory mechanisms |

| Memory bandwidth | Console-specific | Depends on RAM and GPU |

| GPU memory access | Shared pool | Dedicated VRAM and supported host-memory access |

| Resource synchronization | Console-specific APIs | Windows/Direct3D 12/Vulkan mechanisms |



There are exceptions: AMD APUs and other integrated GPUs can use unified system memory, and some discrete GPUs support CPU-visible VRAM or shared-memory mechanisms.



However, these configurations still don't automatically reproduce the Xbox memory architecture.



\### Why this matters for GTA 6



A game designed around a unified memory architecture may assume certain memory allocation, address mapping and CPU/GPU sharing behaviors.



On a desktop PC, translating those behaviors incorrectly could result in:



\- Increased memory consumption.

\- Additional CPU-to-GPU transfers.

\- Performance degradation.

\- GPU synchronization problems.

\- Incorrect resource access.

\- Crashes or graphical corruption.



The challenge is not necessarily that PC hardware has insufficient memory. It is that the game expects memory behavior that differs from the host platform.



\## 7. How These Projects Fit Together



Here is how I understand the different approaches:



| Approach | Projects | Main purpose | Unified memory challenge |

|---|---|---|---|

| Static recompilation | Xbox2Windows, Project ReCity | Translate original machine code into native Windows code | Reproduce memory semantics after recompilation |

| Native loading | G6Recomp | Load and execute the original executable | Implement Xbox memory APIs and GPU-visible allocations |

| Compatibility layer | XCL, VIctory, OpenScarlett | Reimplement Xbox system functionality | Translate unified memory and GPU resource behavior |

| GTA-specific port | Leonida | Bring GTA 6 to Windows | Reproduce Xbox memory and graphics behavior |

| PS5 translation | GTAVI-Recomp | Adapt the PS5 version for Windows | Translate PS5 memory and GPU resource behavior |

| Asset extraction | PercyStar, SixNG | Extract and inspect game resources | Generally not relevant to running the game |



These technologies can also complement each other. For example, a compatibility layer can use shader translators, executable loaders and other components developed by separate projects.



\## 8. What I'm Interested in Discussing



A few questions for people following these projects:



1\. Which approach do you think has the best long-term potential for GTA 6 on PC: static recompilation or compatibility layers?

2\. Could static recompilation eventually produce a fully standalone Windows executable without requiring Xbox-specific runtime components?

3\. Would combining XCL's compatibility work with a static recompiler make sense?

4\. Which projects are actually sharing code or collaborating, and which are independently implementing the same functionality?

5\. How significant do you think the Xbox unified memory architecture will be for GTA 6 performance on desktop PCs?

6\. Can Direct3D 12 shared resources, GPU-visible system memory and memory mapping reproduce the Xbox memory behavior efficiently?

7\. Would a PC with unified memory, such as an AMD APU, have a significant advantage over a conventional desktop with dedicated VRAM?

8\. Are there any promising GTA 6 reverse-engineering or PC port repositories that I've missed?



I'm particularly interested in the technical differences between these projects, rather than just which one currently gets the furthest into the game.



\*\*Useful starting points:\*\*



\- https://github.com/Ahmet-Dedeler/awesome-gta6-reverse-engineering

\- https://github.com/xcl-dev/xcl

\- https://github.com/ProjectLeonida/Leonida

\- https://github.com/Kajcsi/G6Recomp

\- https://github.com/R0Y00/Xbox2Windows

