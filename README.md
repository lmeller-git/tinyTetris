# tinyTetris

 A classic game of Tetris running natively in userspace on tinyOS.

## Overview

`tinyTetris` is a very basic implementation of Tetris built explicitly to demonstrate the real-time capabilities of the **[tinyOS](https://github.com/lmeller-git/tinyos)** userspace ecosystem.

Rather than just being a simple arcade clone, this project serves as a practical integration test for the OS, proving the stability of:
* **Interactive Input:** Real-time keyboard event handling via the native system call layer.
* **TUI Graphics:** Smooth, frame-buffered rendering utilizing **Ratatui** on top of the custom `libtinygraphics` library.
* **Process Scheduling:** Stable execution loops under tinyOS's preemptive scheduler.

---

## Technical Composition

The game is written in Rust and interacts with the hardware entirely through the standard tinyOS software stack:
* **`libtinyos`**: For polling user input and interacting with system timers.
* **`libtinygraphics`**: For managing the graphics.
* **Ratatui**: For rendering the terminal-based game grid, falling blocks, and UI layout.

---

## How to Play

`tinyTetris` is included by default as part of the standard tinyOS userspace payload. You don't need to compile or configure it separately.

1. Launch tinyOS using the core repository instructions (either via Docker or local execution):

```bash
   make run RUST_PROFILE=release
```

After the system has booted, execute the game with

```
  ram/bin/tinyTetris
```

---

## Quick Links

* **[tinyOS Core](https://github.com/lmeller-git/tinyos)** — The main operating system kernel and build orchestrator.
* **[libtinyos](https://github.com/lmeller-git/libtinyos)** — The core userspace libraries, ABI wrappers, and C bindings used to write these programs.

