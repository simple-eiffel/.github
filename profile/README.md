<p align="center">
  <img src="https://raw.githubusercontent.com/simple-eiffel/.github/main/profile/assets/logo.png" alt="Simple Eiffel" width="300">
</p>

# Simple Eiffel

**143 Eiffel libraries and applications for modern software development, on Windows, Linux and macOS**

[![Libraries](https://img.shields.io/badge/libraries-143-blue)](https://github.com/simple-eiffel)
![Windows: tests pass](https://img.shields.io/badge/Windows-tests%20pass-0078D6?logo=windows&logoColor=white) ![Linux: 122 of 127 pass](https://img.shields.io/badge/Linux-122%20of%20127%20pass-FCC624?logo=linux&logoColor=black) ![macOS: 121 of 127 pass](https://img.shields.io/badge/macOS-121%20of%20127%20pass-000000?logo=apple&logoColor=white)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Eiffel](https://img.shields.io/badge/Eiffel-25.02-orange)](https://www.eiffel.org/)

---

## What's New (late November 2026): signal processing, GPU models, safer dependencies

**[simple_dsp](https://github.com/simple-eiffel/simple_dsp)** (new) is signal processing for Eiffel, which no simple_* library had: an FFT of any length, window functions, the short-time Fourier transform, mel and logarithmic filterbanks, and a polyphase resampler with four quality settings. Its front ends match the Python references that audio models are trained on. The Beat This! beat tracker's mel filterbank comes out bit for bit identical to the official file, and the ADTOF drum transcriber's features are within 0.0000006 of its own code. The resampler keeps the signal clean to 143 to 149 decibels. A 4-minute song resamples in a quarter of a second. All 25 tests pass on Windows, Linux and macOS.

**[simple_onnx](https://github.com/simple-eiffel/simple_onnx) 1.3.0** runs models on NVIDIA graphics cards through ONNX Runtime's plug-in providers, using NVIDIA's TensorRT for RTX. On an RTX 5070 Ti, a beat tracker and a drum-stem separator ran about 30 times faster than on the processor, within 0.13 percent of the processor's output. The 1.2.0 release before it moved to ONNX Runtime 1.32.0, and it now reports an older runtime DLL instead of crashing on it.

**[simple_audio](https://github.com/simple-eiffel/simple_audio) 1.2.0** decodes to floating point, tells the end of a file apart from an error, writes floating-point WAV files, and reports how far the device has really played. All 27 tests pass on Windows, Linux and macOS.

Together these are the base for a drum-practice application now under way: slow a song down without changing its pitch, loop a passage, and see the drum part transcribed.

**Security fixes:**
- simple_smtp 1.2.0 refuses header and SMTP command injection.
- simple_web 0.6.0 closes static-file path traversal and curl argument injection.

**One version of each DLL across the libraries:** where a library ships a DLL, every library that ships it now ships the same version from the same source. Six applications dropped a stray cairo 1.17.2. The shared builds now carry:
- FreeType 2.14.3, Expat 2.9.0 and libpng 1.6.59
- curl 8.23.0 and xz 5.8.3
- a current TIFF stack: libtiff 4.7.2, zstd 1.6.0, libdeflate 1.26, Lerc 4.3.0 and libjpeg-turbo 3.2.1
- Graphviz 16.1.2, the WebView2 SDK 1.0.4370.26 and ONNX Runtime 1.32.0

---

## What's New (November 2026): one GUI program, three platforms

**[simple_gui](https://github.com/simple-eiffel/simple_gui)** is a GUI API for Eiffel: write the program once, and it is GTK 4 on Linux, AppKit on macOS, and [simple_widgets](https://github.com/simple-eiffel/simple_widgets) (the drawn Cairo look) on Windows. On Linux and macOS every control is the platform's own; nothing is drawn to imitate it.

**[simple_graph_calc](https://github.com/simple-eiffel/simple_graph_calc)**, a scientific graphing calculator, is the proof: one program, unchanged, on all three.

| | Linux (GTK 4) | macOS (AppKit) | Windows (simple_widgets) |
|---|---|---|---|
| simple_gui's shared test suite (Nov 15) | 240 of 240 | 240 of 240 | 240 of 240 |
| The calculator's own tests | 19 of 19 | 19 of 19 | 19 of 19 |
| Dark, two functions | ![Linux](https://raw.githubusercontent.com/simple-eiffel/simple_graph_calc/main/docs/gallery/linux/gallery_4_dark.png) | ![macOS](https://raw.githubusercontent.com/simple-eiffel/simple_graph_calc/main/docs/gallery/macos/gallery_4_dark.png) | ![Windows](https://raw.githubusercontent.com/simple-eiffel/simple_graph_calc/main/docs/gallery/windows/gallery_4_dark.png) |
| Hebrew interface, mirrored | ![Linux](https://raw.githubusercontent.com/simple-eiffel/simple_graph_calc/main/docs/gallery/linux/gallery_5_hebrew.png) | ![macOS](https://raw.githubusercontent.com/simple-eiffel/simple_graph_calc/main/docs/gallery/macos/gallery_5_hebrew.png) | ![Windows](https://raw.githubusercontent.com/simple-eiffel/simple_graph_calc/main/docs/gallery/windows/gallery_5_hebrew.png) |

**Controls in simple_gui:** windows, menus and context menus, labels, buttons, check boxes, text fields and areas, lists, sortable multi-select tables (lazy if you like: rows are asked for only as they come into view, with an optional session cache, kept in a scratch file or SQLite, and optionally encrypted), trees, tabs, splitters, grids and stacks, a Cairo canvas at the screen's scale, file and message dialogs. Since then: docking panes; editable table cells with validation; navigation (sidebar, wizard, pagination, breadcrumbs); custom dialogs; a grid view, a code editor, a print dialog and preferences; per-widget styling and theming; animation (fades, page transitions, smooth scrolling); adaptive layout (breakpoints, flow boxes, columns, overlays, sticky headers); images (a zoom-and-pan viewer, a lens, a before-and-after compare, a lightbox, effects); app services (open a URL or file, reveal a file, network status, monitors); locale formatting of numbers, dates and money, the same on every platform; loading placeholders; and app and window icons. A media player (Media Foundation, GTK and AVKit) passes on all three and merges next. Light and dark follow the system, any window can turn right to left, every control is accessible, and a test driver clicks, types and takes pictures as a user would. GUI work runs on SCOOP: workers never call into the GUI, they post to its mailbox.

**A Mac application:** the calculator builds into "Eiffel Graphing Calculator.app", 8.1 MB, with cairo and the 15 libraries it needs inside, so it runs on a Mac without Homebrew. English and Hebrew, with an icon. Apple silicon only, and signed ad hoc; it is not notarized, by design: anyone else builds the libraries and the app from source on their own Mac.

**The drawn toolkit off Windows:** [simple_shell](https://github.com/simple-eiffel/simple_shell), the platform layer under simple_widgets, now has an AppKit half that keeps the Windows contract (the same events, device pixels, a cairo image for the window). Its GTK 4 half does the same on Linux. So simple_widgets applications run unchanged on all three: all 832 of simple_widgets' tests pass on Windows, Linux and macOS (Nov 14), and the 7GUIs app runs.

**The web view off Windows:** [simple_browser](https://github.com/simple-eiffel/simple_browser) 0.2.0 runs on Linux (WebKitGTK 6) and macOS (WKWebView) as well as Windows, with a shared event loop.

**Not yet:** screen readers off Windows (VoiceOver, Orca), which come last; on Linux, printing, spelling and the tray, checked so far only where WSL can host them; a simple_gui widget for the web view.

---

## What's New (November 2026): Linux and macOS

The simple_* libraries now build and pass their tests on **Linux and macOS**, not only Windows.

| Platform | Libraries that build and pass all their tests |
|---|---|
| Windows 11 (x86-64) | the home platform: every library reviewed in the port passes |
| Linux (Ubuntu 24.04 under WSL, x86-64) | 122 of 127 |
| macOS (Apple silicon, M4) | 121 of 127 |

**How it was checked:** every library was built from source with EiffelStudio 25.02, with contracts kept on, and its whole test suite was run on real machines. A build alone did not count as a pass. Counts leave out the Windows-only libraries below and four that need outside services to test (Docker, Kubernetes, a GitHub runner, a real installer). simple_postgres counts with a live PostgreSQL server.

**Still in progress:** simple_narrate's Studio passes on the Mac with a fix in review. simple_gui, simple_shell, simple_widgets and simple_browser run on all three (see above). simple_vision is retired; its users moved to simple_gui. simple_postgres builds on all three and has passed against a live server on each.

**Windows only, by design:**
- simple_bible, simple_reel, simple_prompter and simple_ocr_capture are applications built around Windows.
- simple_registry wraps the Windows registry.
- simple_taskman reads Windows process and performance data.

**Found and fixed along the way:**
- **Security:** simple_email now encrypts with TLS on every platform, checked against a real mail server, and simple_smtp sends through it. simple_grpc's `set_tls` now refuses to call a plain connection "https".
- **Hidden failures:** simple_process's other result names (`exit_code`, `succeeded` and the rest) reported fixed values, so callers in several libraries could not see a failed program. A program that cannot start now reports exit code 127, the POSIX shell's code.
- **Tests that never ran:** an audit of the test runners found tests no gate called. simple_sql now runs all 425 of its tests in the gate (83 before), plus its five example applications, and all pass on Windows, Linux and macOS. Fixes for thirteen more libraries, which make them run the tests they had skipped, pass on macOS and are going through their Windows and Linux runs; running those tests found a real macOS bug in simple_notebook and two tests that rewrote committed files, fixed in the same changes.
- **Gobo 26.10.18:** simple_gobo is on the current Gobo release; its seven consumers pass on all three platforms.
- **Speed, found by measuring:** contracts that rebuilt whole models on every call made some operations far slower than they should be. simple_diff's worst case went from 419 seconds to 11; marking 2,000 spans in simple_widgets from 102 seconds to under one; and filling a simple_sql vector of 1,000 values from 51 seconds to under one.

---

## What's New (February to October 2026): 25 libraries and applications

### Reasoning and developer tools
- **simple_smt** - native binding to the Z3 SMT solver: build formulas, decide satisfiability, extract models, prove theorems
- **simple_autospec** - hardens specifications with Z3-backed feasibility, vacuity and subsumption checks
- **simple_graphify** - knowledge graphs for Eiffel projects, with deterministic extraction
- **simple_bnf** - the ECMA-367 grammar of Eiffel as objects: 224 BNF-E production factories

### Images, documents and machine learning
- **simple_image** - image editing: RGBA images and masks, C kernels under contracts, cairo drawing
- **simple_image_ai** - AI helpers for simple_image on simple_onnx, such as person cutout
- **simple_tensor** - tensors, autograd and optimizers with CPU and Vulkan GPU backends
- **simple_document** - a rich document model: Unicode text blocks with inline styles and links

### Data, networking and speech
- **simple_warp** - event-driven data integration
- **simple_winhttp** - HTTPS client for Windows, Linux and macOS: synchronous exchanges, failures as results
- **simple_voice** - voice synthesis and cloning with Qwen 3 TTS

### Desktop GUI (Windows, Linux and macOS)
- **simple_widgets** - a drawn widget toolkit above simple_cairo: themed and contract-checked
- **simple_shell** - the platform shell: window and message pump, clipboard, keys, speller, desktop grab
- **simple_shaping** - text shaping: bidi, itemization, glyph shaping and font fallback (Windows, Linux and macOS)

### Applications
- **simple_speed_reader** - an RSVP speed reader with a comprehension-recovery loop
- **simple_narrate** - essay to narrated audio, entirely on your own machine
- **simple_bible** *(Windows)* - a free Bible-study workbench: Hebrew, Greek and English, every fact sourced
- **simple_reel** *(Windows)* - chapter-to-video render orchestrator over ComfyUI, ffmpeg, Manim and Blender
- **simple_prompter** *(Windows)* - a voice-following teleprompter and take studio
- **simple_taskman** *(Windows)* - a diagnostic task manager that names the cause of a slowdown
- **simple_ocr_capture** *(Windows)* - screen-region OCR capture with local vision models

### Eiffel on Android
- **simple_eif_phone** - write an Android app in Eiffel and get a signed APK from one command
- **simple_phone_calc** - a calculator for Android in Eiffel, with a step-by-step guide
- **sb_phone_eiffel** - SB Phone, the offline Bible-study app for Android, rebuilt in Eiffel
- **sb_phone** - the original SB Phone app, in Kotlin

**Design records, no code yet:** simple_dot, simple_langchain, simple_loop, simple_observability, simple_playwright and simple_tasks hold research and specifications for libraries not yet built.

---

## What's New (January 2026) — 29 libraries

### Template & Code Generation
- **simple_template** *(Dec 6 + Jan)* - Mustache + Evolicity directives, expression evaluator, filters, compiled templates (116 tests)
- **simple_code** *(Jan 14)* - AI-assisted code generation with Inno Setup builder

### Data & Persistence
- **simple_persist** *(Jan 20)* - SCOOP-safe object persistence with contracts
- **simple_zstring** *(Jan 19)* - Unicode strings with Eiffel-Loop integration (182 tests)
- **simple_container** *(Jan 20)* - LINQ-style collection operations (51 tests)
- **simple_sorter** *(Jan 20)* - Sorting algorithms integrated into simple_math

### Testing & Development
- **simple_mml** *(Jan 21)* - Mathematical Model Library for contracts (26 tests)
- **simple_mock** *(Jan 18)* - HTTP mock server for integration testing (34 tests)
- **simple_diff** *(Jan 18)* - Myers diff algorithm (19 tests)
- **simple_reflection** *(Jan 19)* - Runtime introspection (36 tests)
- **simple_factory** *(Jan 19)* - Object factory patterns (53 tests)
- **simple_encoding** *(Jan 19)* - Character encoding detection v2.0.0 (83 tests)

### Contract Hardening (X03)
- **25 libraries** updated with MML integration and model postconditions

### Graphics (Experimental)
- **simple_vulkan** *(Jan 15)* - Vulkan graphics API bindings
- **simple_sdf** *(Jan 15)* - Signed distance field rendering
- **simple_shaderc** *(Jan 15)* - Shader compilation

*January effort: ~220 hours over 20 days (includes work on Vox and other personal Eiffel projects)*

---

## December 2025 — 87 libraries (The Expansion)

### Core Data Formats
- **simple_csv** *(Dec 5)* - RFC 4180 CSV parsing with streaming
- **simple_xml** *(Dec 6)* - XML parsing with XPath support
- **simple_yaml** *(Dec 10)* - YAML 1.2 parser
- **simple_toml** *(Dec 10)* - TOML configuration files
- **simple_markdown** *(Dec 6)* - Markdown to HTML conversion

### Web & Networking
- **simple_http** *(Dec 7)* - HTTP client with Win32 WinHTTP
- **simple_websocket** *(Dec 6)* - WebSocket client/server
- **simple_smtp** *(Dec 5)* - Email sending
- **simple_grpc** *(Dec 13)* - gRPC protocol support

### Security & Auth
- **simple_jwt** *(Dec 5)* - JWT token creation/validation
- **simple_encryption** *(Dec 7)* - AES, RSA, hashing via Win32 CNG
- **simple_hash** *(Dec 5)* - SHA-256, MD5, HMAC
- **simple_base64** *(Dec 5)* - Base64 encoding/decoding
- **simple_uuid** *(Dec 5)* - UUID generation

### Data Storage
- **simple_cache** *(Dec 6)* - LRU cache + Redis client
- **simple_mq** *(Dec 13)* - Message queue abstraction
- **simple_registry** *(Dec 7)* - Windows registry access

### Device & Hardware
- **simple_ffmpeg** *(Dec 27)* - Video/audio transcoding via FFmpeg
- **simple_usb** *(Dec 27)* - USB/HID device access
- **simple_audio** *(Dec 27)* - Real-time audio I/O (WASAPI)
- **simple_serial** *(Dec 26)* - COM port communication
- **simple_bluetooth** *(Dec 26)* - Bluetooth SPP

### AI & Knowledge
- **simple_kb** *(Dec 24)* - Knowledge base with RAG search
- **simple_speech** *(Dec 28)* - Speaker diarization, AI correction
- **simple_rosetta** *(Dec 22)* - 273 Rosetta Code algorithms

### Developer Tools
- **simple_oracle** *(Dec 9)* - AI development memory/context system
- **simple_lsp** *(Dec 9)* - VS Code language server
- **simple_pkg** *(Dec 14)* - Package manager
- **simple_notebook** *(Dec 19)* - Interactive Eiffel REPL
- **simple_testing** *(Dec 7)* - Test framework
- **simple_eiffel_parser** *(Dec 10)* - Eiffel source parser
- **simple_cli** *(Dec 7)* - Command-line argument parsing
- **simple_console** *(Dec 7)* - Terminal colors and formatting
- **simple_env** *(Dec 7)* - Environment variable management
- **simple_config** *(Dec 7)* - Configuration file handling
- **simple_logger** *(Dec 6)* - Structured logging

### Infrastructure
- **simple_docker** *(Dec 16)* - Docker container management
- **simple_k8s** *(Dec 17)* - Kubernetes orchestration
- **simple_scheduler** *(Dec 13)* - Job scheduling, cron
- **simple_telemetry** *(Dec 13)* - Tracing and metrics

### Document Generation
- **simple_pdf** *(Dec 7)* - PDF generation with music notation
- **simple_cairo** *(Dec 29)* - 2D graphics, PDF surfaces

### Utilities
- **simple_file** *(Dec 6)* - File operations facade
- **simple_datetime** *(Dec 6)* - Date/time utilities
- **simple_regex** *(Dec 6)* - Regular expressions
- **simple_validation** *(Dec 6)* - Input validation
- **simple_archive** *(Dec 7)* - ZIP/TAR archive handling
- **simple_ipc** *(Dec 7)* - Inter-process communication
- **simple_mmap** *(Dec 7)* - Memory-mapped files
- **simple_fraction** *(Dec 11)* - Rational number arithmetic
- **simple_decimal** *(Dec 11)* - Decimal number support
- **simple_math** *(Dec 13)* - Mathematical functions
- **simple_graph** *(Dec 13)* - Graph data structures

*December effort: ~330 hours over 30 days*

---

## November 2025 — 5 libraries (The Founding)

The Simple Eiffel ecosystem began on **November 11, 2025** with the creation of simple_json.

- **simple_json** *(Nov 11)* - JSON parser with Schema, Patch, Pointer support - **the first library**
- **simple_web** *(Nov 21)* - Web framework with routing and middleware
- **simple_sql** *(Nov 22)* - SQLite database with fluent query API
- **simple_ai_client** *(Nov 23)* - Multi-provider AI client (OpenAI, Anthropic, Google, Ollama)

*November effort: ~130 hours over 12 days*

---

## Ecosystem Totals

| Period | Libraries | Hours | Days |
|--------|-----------|-------|------|
| November 2025 | 5 | ~130h | 12 |
| December 2025 | 87 | ~330h | 30 |
| January 2026 | 29 | ~220h | 20 |
| **Total** | **121** | **~680h** | **71** |

*Built collaboratively by Larry Rix and Claude (Anthropic) — Human+AI development*

### Why This Isn't "AI Slop"

**AI slop** = code that looks functional but fails on inspection: missing error handling, null bugs, untested, uncompiled, abandoned.

The Eiffel compiler will happily compile poorly-designed code with empty contracts. **What prevents slop is the entire methodology:**

**Design Excellence**
- Proper inheritance hierarchies (not copy-paste)
- Effective use of generics (type-safe reuse)
- Command-query separation (predictable behavior)
- Single-responsibility classes (maintainable code)

**Contract Excellence**
- Meaningful preconditions (not just `True`)
- Verifiable postconditions (not wishful thinking)
- Class invariants that capture real constraints
- Contracts that specify *intent*, not just syntax

**Testing Excellence**
- Unit tests for happy paths
- Adversarial tests that try to break contracts
- Stress tests for edge cases and volume
- Regression testing multiple times per day

**The Human+AI Workflow**
1. **Human** designs architecture and writes specifications
2. **Human** reviews AI output for design quality
3. **AI** implements to satisfy contracts
4. **Compiler** enforces void safety and types
5. **Runtime** verifies contracts on every call
6. **Tests** prove behavior under real conditions
7. **Human** iterates until the design is right

**~680 hours** of this cycle — not "generate and ship."

The compiler catches *some* slop (null bugs, type errors). But excellent software requires excellent specifications, excellent design, and relentless testing. That's the real work.

---

## Built With Simple Eiffel — Applications in Practice

The libraries aren't just a catalog — they compose. These are real applications built
*on top of* the ecosystem, each one wiring several libraries together to do a job.

### [simple_reel](https://github.com/simple-eiffel/simple_reel) — chapter-to-video render orchestrator

A console app that turns a markdown source into a captioned film whose visuals are
timed to the narration. It drives ComfyUI (Wan 2.2 i2v + SDXL stills), ffmpeg,
edge-tts, resvg, Manim and Blender from a single storyboard — and it's assembled
almost entirely from ecosystem parts:

| Library | Job in the pipeline |
|---------|---------------------|
| [simple_process](https://github.com/simple-eiffel/simple_process) | launch and manage ffmpeg / ComfyUI / helper processes |
| [simple_http](https://github.com/simple-eiffel/simple_http) | talk to the ComfyUI render API |
| [simple_json](https://github.com/simple-eiffel/simple_json) | read storyboards, timing files and render graphs |
| [simple_file](https://github.com/simple-eiffel/simple_file) | manage stills, clips and output artifacts |
| [simple_datetime](https://github.com/simple-eiffel/simple_datetime) | timing and scheduling of the render passes |
| [simple_logger](https://github.com/simple-eiffel/simple_logger) | structured run logs |

**See it in action:** [NOUS — Finding the Mind of Christ](https://www.youtube.com/playlist?list=PLc044q4oRJJw) — an 18-film narrated series (intro + 17 chapters, two movements) produced end-to-end by simple_reel.

*A worked example that the "121 libraries" number doesn't capture: simple_reel is an
**application**, not a counted library — proof the pieces fit together in anger.*

---

## Quick Start

### Windows

1. Install [EiffelStudio 25.02](https://www.eiffel.org/downloads)
2. Set environment variable: `setx SIMPLE_EIFFEL D:\path\to\simple_eiffel`
3. Add to your ECF:
   ```xml
   <library name="simple_json" location="$SIMPLE_EIFFEL/simple_json/simple_json.ecf"/>
   ```

### macOS (Apple silicon)

1. Install EiffelStudio: `brew install eiffelstudio`
2. Set the environment (for example in `~/.zprofile`). `macosx-x86-64` is EiffelStudio's platform name, even on Apple silicon:
   ```bash
   export ISE_EIFFEL=/opt/homebrew/opt/eiffelstudio
   export ISE_PLATFORM=macosx-x86-64
   export ISE_LIBRARY="$ISE_EIFFEL"
   export SIMPLE_EIFFEL=~/path/to/simple_eiffel
   export PATH="$ISE_EIFFEL/studio/spec/$ISE_PLATFORM/bin:$PATH"
   ```
3. Install the C libraries a library links with Homebrew, for example `brew install openssl@3 cairo`.
4. Add it to your ECF exactly as on Windows.

### Linux (Ubuntu 24.04)

1. Download EiffelStudio 25.02 for Linux from [eiffel.org](https://www.eiffel.org/downloads) and unpack it.
2. Set the environment (for example in `~/.bashrc`):
   ```bash
   export ISE_EIFFEL=~/Eiffel_25.02
   export ISE_PLATFORM=linux-x86-64
   export ISE_LIBRARY="$ISE_EIFFEL"
   export SIMPLE_EIFFEL=~/path/to/simple_eiffel
   export PATH="$ISE_EIFFEL/studio/spec/$ISE_PLATFORM/bin:$PATH"
   ```
3. Install a C compiler and the development packages a library links, for example `sudo apt install build-essential pkg-config libssl-dev libcairo2-dev`. For simple_gui: `libgtk-4-dev`, and for its media player `libgtk-4-media-gstreamer gstreamer1.0-libav`. For simple_browser: `libwebkitgtk-6.0-dev`.
4. Add it to your ECF exactly as on Windows.

**On macOS and Linux, a few libraries build a small C object of their own once after cloning:** run `make -C Clib` in eiffel_sqlite_2025, simple_env, simple_ipc, simple_mmap, simple_system, simple_watcher, simple_vulkan and simple_speech, and `make -C c_lib` in simple_archive. simple_speech also needs whisper.cpp (`brew install whisper-cpp` on macOS; build whisper.cpp 1.9.5 from source on Ubuntu) and `SHERPA_ONNX_DIR` pointing at sherpa-onnx 1.12.20's shared release for your platform.

### Package Manager

```bash
simple_pkg install simple_json
simple_pkg install all     # Install entire ecosystem
```

---

## Featured Libraries

### Recently Updated

| Library | Description | Tests |
|---------|-------------|-------|
| [simple_template](https://github.com/simple-eiffel/simple_template) | Mustache + Evolicity directives, compiled templates | 116 |
| [simple_persist](https://github.com/simple-eiffel/simple_persist) | SCOOP-safe object persistence | 24 |
| [simple_zstring](https://github.com/simple-eiffel/simple_zstring) | Unicode strings (Eiffel-Loop integration) | 182 |
| [simple_container](https://github.com/simple-eiffel/simple_container) | LINQ-style collection operations | 51 |
| [simple_mock](https://github.com/simple-eiffel/simple_mock) | HTTP mock server for testing | 34 |
| [simple_diff](https://github.com/simple-eiffel/simple_diff) | Myers diff algorithm | 19 |

### AI & Speech

| Library | Description | Tests |
|---------|-------------|-------|
| [simple_ai_client](https://github.com/simple-eiffel/simple_ai_client) | OpenAI, Anthropic, Google, Ollama | 12 |
| [simple_speech](https://github.com/simple-eiffel/simple_speech) | Speaker diarization, AI correction | 6 |
| [simple_onnx](https://github.com/simple-eiffel/simple_onnx) | ONNX Runtime models, on NVIDIA GPUs through TensorRT for RTX | 24 |
| [simple_dsp](https://github.com/simple-eiffel/simple_dsp) | FFT, STFT, mel and logarithmic filterbanks, resampler | 25 |

### Device Libraries

| Library | Description | Tests |
|---------|-------------|-------|
| [simple_ffmpeg](https://github.com/simple-eiffel/simple_ffmpeg) | Video/audio transcoding, metadata | 19 |
| [simple_usb](https://github.com/simple-eiffel/simple_usb) | USB/HID devices, gamepads | 29 |
| [simple_audio](https://github.com/simple-eiffel/simple_audio) | Real-time audio I/O and decoding on Windows, Linux and macOS | 27 |
| [simple_serial](https://github.com/simple-eiffel/simple_serial) | COM port communication | 6 |
| [simple_bluetooth](https://github.com/simple-eiffel/simple_bluetooth) | Bluetooth SPP | 11 |

### simple_kb - AI Knowledge Base

Searchable Eiffel knowledge base with AI-enhanced RAG:
- **4,613 classes** and **87,780 features** indexed
- **31 compiler error codes** with causes and fixes
- **14 design patterns** with Eiffel idioms

```bash
kb search "void safety"
kb error VEVI
kb pattern singleton
```

### simple_rosetta - Algorithm Library

273 Rosetta Code solutions in Eiffel with contracts.

---

## Library Categories

### Data Formats
| Library | Description |
|---------|-------------|
| [simple_json](https://github.com/simple-eiffel/simple_json) | JSON with Schema, Patch, Pointer |
| [simple_csv](https://github.com/simple-eiffel/simple_csv) | RFC 4180 CSV parsing |
| [simple_xml](https://github.com/simple-eiffel/simple_xml) | XML parsing with XPath |
| [simple_yaml](https://github.com/simple-eiffel/simple_yaml) | YAML 1.2 parser |
| [simple_toml](https://github.com/simple-eiffel/simple_toml) | TOML configuration |

### Web and Networking
| Library | Description |
|---------|-------------|
| [simple_http](https://github.com/simple-eiffel/simple_http) | HTTP client |
| [simple_web](https://github.com/simple-eiffel/simple_web) | Web framework |
| [simple_websocket](https://github.com/simple-eiffel/simple_websocket) | WebSocket client/server |
| [simple_smtp](https://github.com/simple-eiffel/simple_smtp) | Email sending |
| [simple_grpc](https://github.com/simple-eiffel/simple_grpc) | gRPC protocol |

### Security and Auth
| Library | Description |
|---------|-------------|
| [simple_jwt](https://github.com/simple-eiffel/simple_jwt) | JWT tokens |
| [simple_encryption](https://github.com/simple-eiffel/simple_encryption) | AES, RSA, hashing |

### Data and Storage
| Library | Description |
|---------|-------------|
| [simple_sql](https://github.com/simple-eiffel/simple_sql) | SQLite with fluent API |
| [simple_cache](https://github.com/simple-eiffel/simple_cache) | LRU cache + Redis |
| [simple_mq](https://github.com/simple-eiffel/simple_mq) | Message queues |

### AI and Knowledge
| Library | Description |
|---------|-------------|
| [simple_kb](https://github.com/simple-eiffel/simple_kb) | Knowledge base with RAG |
| [simple_ai_client](https://github.com/simple-eiffel/simple_ai_client) | OpenAI, Anthropic, Google, Ollama |
| [simple_rosetta](https://github.com/simple-eiffel/simple_rosetta) | 273 algorithm implementations |

### Infrastructure
| Library | Description |
|---------|-------------|
| [simple_docker](https://github.com/simple-eiffel/simple_docker) | Container management |
| [simple_k8s](https://github.com/simple-eiffel/simple_k8s) | Kubernetes orchestration |
| [simple_scheduler](https://github.com/simple-eiffel/simple_scheduler) | Job scheduling, cron |
| [simple_telemetry](https://github.com/simple-eiffel/simple_telemetry) | Tracing, metrics |

### Developer Tools
| Library | Description |
|---------|-------------|
| [simple_mml](https://github.com/simple-eiffel/simple_mml) | Mathematical Model Library for contracts |
| [simple_lsp](https://github.com/simple-eiffel/simple_lsp) | VS Code language server |
| [simple_pkg](https://github.com/simple-eiffel/simple_pkg) | Package manager |
| [simple_notebook](https://github.com/simple-eiffel/simple_notebook) | Interactive Eiffel |
| [simple_testing](https://github.com/simple-eiffel/simple_testing) | Test framework |
| [simple_eiffel_parser](https://github.com/simple-eiffel/simple_eiffel_parser) | Eiffel source parser |

### Document Generation
| Library | Description |
|---------|-------------|
| [simple_pdf](https://github.com/simple-eiffel/simple_pdf) | PDF generation with music notation |
| [simple_cairo](https://github.com/simple-eiffel/simple_cairo) | 2D graphics, PDF surfaces |

---

## VS Code Integration

Install **Simple Eiffel LSP** from the VS Code marketplace:
- Syntax highlighting and Go to definition
- **DbC Heatmap** - Visualize contract coverage

---

## Design Principles

- **Design by Contract** - Preconditions, postconditions, invariants
- **Void Safety** - Compile-time null protection
- **SCOOP Compatible** - All libraries work with Eiffel concurrency
- **Human+AI Development** - Built collaboratively with Claude (Anthropic)

---

## Documentation

- **Website**: [simple-eiffel.github.io](https://simple-eiffel.github.io)
- **Each library**: `https://simple-eiffel.github.io/{library}/`

---

## Contributing

Issues and pull requests welcome. All code follows Design by Contract.

---

*143 libraries. One ecosystem. Modern Eiffel.*
