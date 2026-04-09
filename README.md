# Smart Split Keyboard (SoM-based)

## 📌 Overview

This project aims to design and build a high-performance, split mechanical keyboard powered by a **Seeed Studio STM32MP157C** System on Module (SoM).

Unlike traditional micro-controller-based keyboards, this design leverages a **heterogeneous architecture** (Cortex-A7 + Cortex-M4) to separate high-level networking tasks from low-level, real-time keystroke processing.

## 🏗️ System Architecture

The core idea is to utilize the dual-nature of the STM32MP1:

### 1. Real-Time Layer (Cortex-M4)

- **Responsibility:** Low-level matrix scanning, debouncing, and immediate keypress handling.
- **Goal:** Ensure zero-latency typing and high reliability, independent of the Linux OS state.

### 2. Application Layer (Cortex-A7 / Embedded Linux)

- **OS Framework:** A custom, minimal Linux distribution built using the **Yocto Project**. This ensures a lightweight footprint and full control over the kernel and user-space components.
- **Responsibility:** Managing the high-level logic, USB HID communication, and networking stack.
- **Connectivity:** Implementation of **USB Tethering** via a USB-C port. This allows the keyboard to bridge a connection from a smartphone to establish a secure network environment.
- **Remote Management:** A lightweight **SSH server** will run on the Linux side, enabling remote access to update `keymaps` and system configurations on-the-fly without physical reconnection.

## 🚀 Technical Goals

- [ ] **Yocto Integration:** Create a custom BSP (Board Support Package) and layers to build a minimal, optimized Linux image for the STM32MP1.
- [ ] **Bootstrapping:** Successfully boot the custom Yocto-built image on the hardware.
- [ ] **Inter-Processor Communication (IPC):** Establish a stable communication link between the M4 and A7 cores.
- [ ] **Networking:** Implement USB Tethering support to allow smartphone-to-SoM connectivity.
- [ ] **Dynamic Reconfiguration:** Create a workflow to push new keymaps via SSH and reload them instantly.

## 🛠️ Technical Stack (Planned)

- **SoM:** Seeed Studio STM32MP157C (Cortex-A7 + Cortex-M4).
- **OS Build System:** **Yocto Project** (BitBake, Metadata layers).
- **Connectivity:** USB-C (Power + Data/Tethering).
- **Communication:** SSH, IPC (Inter-Processor Communication).

## 📈 Roadmap

- [x] Hardware procurement.
- [ ] Yocto environment setup & BSP configuration.
- [ ] Minimal Linux boot (Custom image).
- [ ] Core-to-Core communication test.
- [ ] USB Tethering integration.
- [ ] Final assembly and firmware optimization.

---

_Note: This project is currently in the early development/design phase._
