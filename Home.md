# Usine Hollyhock SDK Wiki

Welcome to the **Usine Hollyhock SDK** documentation wiki. This SDK allows you to create custom user modules for the [Usine Hollyhock](https://www.brainmodular.com) modular environment using C++.

## Quick Navigation

### Getting Started
- [Getting Started](getting-started) — Overview of the SDK, prerequisites, and your first module
- [Writing User Modules on Windows](writing-user-modules-windows) — Step-by-step Visual Studio setup
- [Writing User Modules on macOS](writing-user-modules-macos) — Step-by-step Xcode setup

### Architecture & Reference
- [SDK Class Diagram](class-diagram) — Complete Mermaid class diagram of the SDK
- [Module Architecture](module-architecture) — How modules work, lifecycle, and data flow
- [Module Conventions](module-conventions) — Files, naming, errors and style followed by every example
- [UserModuleBase Class](user-module-base) — The base class every module inherits from
- [UsineEventClass](usine-event-class) — The main data container class
- [Data Types & Constants](data-types) — All SDK types, structs, enums, and constants
- [SDK Functions](sdk-functions) — Global utility functions (audio, threads, files, etc.)
- [Utility Functions](utility-functions) — Color, geometry, and numeric helpers
- [Release Notes](https://github.com/brainmodular/USINE-SDK-PUBLIC/blob/master/RELEASENOTES.md) — SDK version history, and what to change in a module written for an older SDK

### Examples

#### Templates
- [TemplateModule](template-module) — Full template with all callback stubs

#### Audio Processing
- [AudioVolume](audio-volume) — Multi-channel gain control with mute
- [RingMod](ring-mod) — Ring modulator effect
- [RingModMultithread](ring-mod-multithread) — Ring modulator with parallel threading
- [Reverb](reverb) — Freeverb-based reverb processor
- [Granulator](granulator) — Granular synthesis engine
- [ArrayDelay](array-delay) — Per-element array delay line

#### Data & MIDI Processing
- [DataMultiply](data-multiply) — Simple data multiplication
- [DataSampler](data-sampler) — Data recording and playback
- [MidiTranspose](midi-transpose) — MIDI note transposition

#### Graphics & Visualization
- [DataOscilloscope](data-oscilloscope) — Scrolling waveform display
- [DragAndDrop](drag-and-drop) — Files dropped on the panel
- [DrawBox](draw-box) — Interactive rectangle drawing
- [DrawTrajectoryBox](draw-trajectory-box) — Trajectory drawing with bezier curves
- [SimplePad](simple-pad) — Multi-pad XY controller
- [VideoDimmer](video-dimmer) — Video frame processing

#### System & Advanced
- [BackgroundJob](background-job) — Background job on its own thread
- [MultiThreading](multithreading) — Thread creation and synchronization
- [GlobalArray](global-array) — Shared global array manipulation
- [UsineChunks](usine-chunks) — Chunk-based data persistence
- [UsineObjects](usine-objects) — Remote object access API
- [UsinePointers](usine-pointers) — Raw pointer data passing
- [ErrorHandling](error-handling) — Registered errors, warnings and infos with verbosity filtering

---

**SDK Version:** 703008 (Hollyhock 7)  
**License:** MIT  
**Copyright:** BrainModular / Adamson
