# Complete Setup Encyclopedia: Hardware, Arch Linux, KDE Plasma, and Custom Projects

Welcome to the comprehensive documentation of my working environment and all my projects! Here, every single detail is gathered: from the exact hardware specifications of the processor and SSD on my Fujitsu laptop to the intricacies of the Arch Linux setup, the KDE Plasma desktop environment, and plans for transitioning to low-level systems like Plan 9.

## 1. Hardware Base: Fujitsu Lifebook A512

The legendary **Fujitsu Lifebook A512** laptop serves as the primary working tool. This is reliable, solid hardware that, when configured correctly, easily outperforms modern budget office typing machines.

### Detailed Hardware Specifications:

* **Processor (CPU):** Intel(R) Core(TM) i3-3110M running at 2.40 GHz. This is a dual-core processor with Hyper-Threading support (totaling 4 logical threads) built on the Ivy Bridge architecture. The CPU handles everyday tasks, compilation, and terminal work exceptionally well.

* **Random Access Memory (RAM):** Equipped with **16 GB** of RAM. For an older laptop, this is a massive buffer that allows running heavy environments, virtual machines, and numerous browser tabs without any stuttering. The system detects about 15.5 GB of usable memory.

* **Storage (SSD):** A fast **Kingston SKC600256G** solid-state drive with a capacity of **239 GB**. It ensures instantaneous operating system boots, fast application launches, and great responsiveness for the file system on the Kingston SSD.

* **Graphics (GPU):** Integrated **Intel HD Graphics 4000** with a dynamic frequency up to 1.00 GHz. Fully supported by modern graphics stacks and Wayland.

* **Network Interfaces:** A wired **Realtek PCIe GbE Family Controller** (Ethernet), providing stable and fast network connectivity.

## 2. Software Environment: Arch Linux and KDE Plasma

**Arch Linux** was chosen as the primary operating system—a distribution for those who want total control over their hardware, prefer to build a system tailored to themselves, and refuse to tolerate bloatware.

### Software Configuration Details:

* **Linux Kernel:** Uses the stable and time-tested `Linux 6.18.53-1-lts` kernel. This guarantees excellent hardware compatibility with the Fujitsu laptop and maximum stability without unexpected breakages during updates.

* **Desktop Environment (DE):** **KDE Plasma 6.7.5**. A modern, beautiful, and incredibly customizable desktop environment that consumes minimal resources while offering maximum functionality.

* **Window Manager (WM):** **KWin**, running under the **Wayland** display server protocol. It provides smooth animations, perfect font clarity, and a modern approach to graphics compositing.

* **Command-Line Shell:** **fish** (Friendly Interactive Shell). Used instead of standard bash thanks to smart command auto-completion, helpful syntax error highlighting, and overall comfort during daily terminal work.

* **Terminal Emulator:** **kitty** version 0.48.2—a fast, lightweight terminal featuring hardware-accelerated GPU rendering.

* **File System:** The modern and reliable **btrfs** file system, supporting snapshots, on-the-fly compression, and efficient disk space management on the Kingston SSD.

## 3. My Projects, Modifications, and Customization

Aside from configuring the ideal environment on Arch Linux, I actively engage in low-level hardware modifications, consoles, and vintage devices:

* **Apple and Legacy iOS Kit:** Performing downgrades on older Apple devices. A prime example is successfully lowering an iPad Air (Wi-Fi) down to iOS 10 using the Legacy iOS Kit tool.

* **Developing my own Cydia Repository:** Creating and maintaining a personal repository of tweaks and customizations for jailbroken iOS devices.

* **Game Console Modifications:**

  * **PlayStation 2:** Setting up homebrew execution via **FunTuna**.

  * **Xbox 360:** Performing modifications and customizations through **BadAvatar**.

* **Web Development:** Creator of the `fuck-up-your-chromebook.github.io/fuyCB` website dedicated to customizing and repurposing Chromebooks.

* **Deep Systems Plans:** Studying the possibility of moving away from traditional heavy systems toward experimental and academic solutions, specifically detailed research and preparation for installing **Plan 9 from Bell Labs** onto the Fujitsu Lifebook, accompanied by proper human-readable documentation instead of archaic last-century manuals.