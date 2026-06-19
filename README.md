# AFK Tool – Advanced Autoclicker, Macro Recorder & Telemetry Suite

A powerful, high-performance automation and game utility built entirely in AutoHotkey v2. An all-in-one suite designed to handle everything from intense click tasks to complex macro automation and live network tracking.

---

## 🤔 What Is This Tool For? (Purpose)

The **AFK Tool** bridges the gap between basic, single-purpose autoclickers and heavy, resource-draining macro software. It is built specifically for power users and gamers who need down-to-the-millisecond automation execution without slowing down their computer or dealing with clunky third-party configuration software. 

Whether you are optimizing repetitive UI testing workflows, stress-testing local server builds, or automating resource cycles in games, this utility acts as a unified hub for your inputs and network visibility.

---

## 🛠️ How Do the Features Work Under the Hood?

### 1. High-Precision Autoclicker Matrix
* **The Magic Behind µs Precision:** Standard system clocks struggle to time actions smaller than 15 milliseconds cleanly. The AFK Tool utilizes Windows High-Performance Counters via native kernel `DllCall` configurations. By calculating CPU clock frequency ticks dynamically, it creates ultra-precise sleep cycles (`HP_Sleep`), allowing execution intervals to hit precise millisecond and microsecond values safely.
* **Smart Burst Logic:** When selecting multi-click modes (like Triplet or Vigintuple), the script groups click events into atomic execution blocks inside memory before firing them off, maximizing your local input throughput layout cleanly.

### 2. Live Input Capture Macro Recorder
* **Low-Level Key Hooks:** Instead of spawning heavy background listener threads, the recording module binds directly to the system's structural input stream using the AHK `InputHook("V L0 I1")` API. This allows it to capture every keyboard interaction transparently without locking or interrupting your physical typing flow.
* **TickCount Delta Tracking:** The recorder measures time deltas using hardware-level up-time tracking (`A_TickCount`). When you strike a key or click your mouse, the tool compares the current time frame stamp directly against the previous action's stamp, calculating a human-exact delay pattern automatically.

### 3. Process Control Switch (The Game Freeze Matrix)
* **Native Thread Suspension:** Unlike tools that merely try to hide windows or drop window priority, the Freeze tab calls Windows NT system-level kernel functions (`ntdll\NtSuspendProcess`). It opens a direct, temporary access pipe to the target executable's PID.
* **The Result:** The target process freeze instantly pauses all asset rendering, network request streams, and ticking cycles in place—allowing you to simulate lag spikes, inspect static frame data behavior, or preserve game engine states instantly before resuming safely via `NtResumeProcess`.

### 4. Background Diagnostic Telemetry
* **Asynchronous Web Requests:** To track speed indicators without choking your primary auto-click click loop, the Network tab calls an asynchronous COM Object interface (`Msxml2.XMLHTTP`). Every few seconds, it fires off a tiny, lightweight web query to pull a standard structural text file (`robots.txt`) from a CDN server.
* **Dynamic Calculations:** By measuring the precise time delta between the request launch and response receipt against the payload volume length, it outputs an on-the-fly estimated link connection status directly into your bottom debug console frame.

---

## 🎲 Random Technical Trivia & Details
* **High-Priority Process Allocation:** Upon startup, the script calls `ProcessSetPriority "High"`. This tells the Windows OS Scheduler to prioritize your macro execution queues over normal background tasks, shielding your automated actions from frame jitter or input stuttering.
* **Dynamic Memory Truncation:** To keep your system memory footprint clean during long-running tasks, the continuous console log window tracks characters manually. If the debug report history exceeds 15,000 characters, it automatically prunes old lines to prevent memory-leak degradation.
* **Context-Free Floating Controls:** Standard tab layouts in software capture nested child buttons entirely. This script explicitly implements a custom break-out rule (`tabs.UseTab()`) during structural GUI compilation. This unique design pattern ensures your log screen and network diagnostics remain permanently pinned and visible no matter which setting tab you are using.

---

## ⌨️ Default Hotkey Binds
* **F6:** Trigger Autoclicker (Supports Toggle or Hold modes seamlessly)
* **F7:** Start / Stop Live Macro Recording Engine 
* **F8:** Execute / Test Recorded Structural Sequence
* **F9:** Toggle Process Suspend/Resume Matrix Instantly
