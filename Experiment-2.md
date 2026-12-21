# EXPERIMENT NO. 2

## Title
**Exploring the Boot Process of UNIX/Linux Operating System**

---

## 1. Aim
To study and understand the boot process of UNIX/Linux operating systems, including the stages involved and their significance in system initialization.

---

## 2. Apparatus / Software Required

- A computer or virtual machine with a UNIX/Linux-based operating system (Ubuntu, CentOS, Fedora, etc.).
- Terminal access (local or SSH).
- System logs and boot-related tools (`dmesg`, `journalctl`, `systemd-analyze`).
- Internet connection for documentation and reference.

---

## 3. Theory

When a computer is powered on or restarted, the operating system goes through several stages before it is ready for user interaction. The major stages of the UNIX/Linux boot process are described below.

### 3.1 BIOS/UEFI Initialization
- BIOS (Basic Input/Output System) or UEFI (Unified Extensible Firmware Interface) initializes the hardware components.
- It performs initial hardware checks and identifies available boot devices.
- It transfers control to the bootloader.

### 3.2 Bootloader (GRUB/LILO)
- The bootloader loads the operating system kernel into memory.
- GRUB (Grand Unified Bootloader) is commonly used in Linux systems.
- It may provide options to select different operating systems or kernel versions.

### 3.3 Kernel Initialization
- The Linux kernel is loaded into RAM.
- It initializes the CPU, memory, device drivers and other hardware components.
- It prepares the system to run the first user-space process.

### 3.4 Initial RAM File System (initramfs/initrd)
- Provides a temporary root file system during the early boot stage.
- Contains the essential drivers and utilities required to access the actual root file system.
- Helps the kernel locate and mount the actual root file system.

### 3.5 System Initialization (init/systemd)
- The init system starts and manages essential system processes and services.
- Traditional Linux systems used SysVinit. Modern distributions commonly use systemd.
- The first user-space process generally runs with Process ID (PID) 1.

### 3.6 Runlevel / Target Configuration
- SysVinit systems use **runlevels** to define the operating state.
- systemd systems use **targets**, which determine the services and components to start (for example, multi-user and graphical targets).

### 3.7 User Login and Shell Access
- The system presents a command-line or graphical login interface.
- Users authenticate with their credentials and can then interact with the operating system.

### 3.8 Linux Boot Sequence

Students must understand and draw the following sequence.

```mermaid
flowchart TD
    A["Power ON"] --> B["BIOS / UEFI"]
    B --> C["Bootloader (GRUB)"]
    C --> D["Linux Kernel"]
    D --> E["initramfs"]
    E --> F["Init Process, PID 1 (systemd)"]
    F --> G["System Services"]
    G --> H["Login Interface"]
    H --> I["User Session"]
```

---

## 4. Research and Practical Tasks

Perform the following activities and document your findings.

### Task 1: Study the Stages of the Boot Process

Research and explain the following:

1. BIOS and UEFI.
2. Bootloader: GRUB and LILO.
3. Linux kernel.
4. initramfs and initrd.
5. Init process and systemd.
6. Runlevels and systemd targets.
7. User login and shell initialization.

**Activities**

- Explain the purpose of each stage and the sequence in which they execute.
- Draw a neat flowchart of the complete Linux boot process.
- Differentiate between BIOS and UEFI.
- Differentiate between SysVinit and systemd.
- Explain the difference between runlevels and systemd targets.

### Task 2: Explore System and Kernel Information

| Sr. No. | Command | Activity to Perform |
|---|---|---|
| 1 | `uname -a` | Display complete system and kernel information |
| 2 | `uname -r` | Identify the running kernel version |
| 3 | `cat /etc/os-release` | Identify the Linux distribution and its version |
| 4 | `hostnamectl` | Display hostname and operating system information |
| 5 | `lsblk` | Explore storage devices and partitions |

**Activities**

1. Identify the Linux distribution installed on your system.
2. Record the kernel version and system architecture.
3. Record the hostname.
4. Identify the available storage devices.

### Task 3: Identify the Init Process and System Initialization

| Sr. No. | Command | Activity to Perform |
|---|---|---|
| 1 | `ps -p 1 -f` | Identify the process running with PID 1 |
| 2 | `pstree -p` | Explore the process hierarchy |
| 3 | `systemctl get-default` | Identify the default system target |
| 4 | `systemctl list-units --type=service` | Display loaded service units |
| 5 | `systemctl list-units --type=target` | Explore active system targets |

**Activities**

1. Identify the process running with PID 1 and explain why it is important during initialization.
2. Identify whether your system uses systemd.
3. Find the default system target.
4. Identify at least five active services and research their purpose.
5. Explore the process hierarchy using `pstree`.

### Task 4: Explore Boot Information and Logs

Linux keeps logs of system startup and kernel activity.

| Sr. No. | Command | Activity to Perform |
|---|---|---|
| 1 | `who -b` | Display the last system boot time |
| 2 | `uptime` | Display how long the system has been running |
| 3 | `dmesg` | Display kernel-related messages |
| 4 | `journalctl -b` | Display logs from the current boot |
| 5 | `journalctl -b -p err` | Display error-level messages from the current boot |
| 6 | `journalctl --list-boots` | Display available boot records |

**Activities**

1. Find the date and time of the last boot and the total uptime.
2. Explore the kernel messages generated during booting.
3. Identify any three important messages from the current boot logs.
4. Check whether any error-level messages are present.
5. Explain the difference between `dmesg` and `journalctl`.

> **Note:** Output may differ depending on the Linux distribution, permissions and system configuration.

### Task 5: Analyse Linux Boot Time

| Sr. No. | Command | Activity to Perform |
|---|---|---|
| 1 | `systemd-analyze` | Display the boot-time summary |
| 2 | `systemd-analyze blame` | Display the time taken by individual services |
| 3 | `systemd-analyze critical-chain` | Display the critical chain of services involved in booting |

**Activities**

1. Find the total boot time reported by systemd.
2. Identify the kernel and userspace times, wherever reported.
3. Identify the five services that took the longest to start.
4. Identify the critical chain of services.
5. Explain why some services take longer to start than others.

> **Note:** Boot-time analysis may not be available in some virtualized, containerized or non-systemd environments.

---

## 5. Observations and Results

Record the actual observations from your Linux system.

### Observation Table 1: System Information

| Sr. No. | Parameter | Observation |
|---|---|---|
| 1 | Linux Distribution | |
| 2 | Distribution Version | |
| 3 | Kernel Version | |
| 4 | System Architecture | |
| 5 | Hostname | |
| 6 | Storage Devices | |

### Observation Table 2: System Initialization

| Sr. No. | Parameter | Observation |
|---|---|---|
| 1 | Process ID 1 | |
| 2 | Default System Target | |
| 3 | Number of Active Services | |
| 4 | Names of Any Five Active Services | |
| 5 | Last Boot Date and Time | |
| 6 | System Uptime | |

### Observation Table 3: Boot Time Analysis

| Sr. No. | Parameter | Observation |
|---|---|---|
| 1 | Kernel Time | |
| 2 | Userspace Time | |
| 3 | Total Boot Time | |
| 4 | Service Taking the Longest Time | |
| 5 | Time Taken by That Service | |

---

## 6. Analysis and Discussion

Answer the following based on your research and practical execution.

1. Explain the complete sequence of events when a Linux computer is powered on.
2. What is the difference between BIOS and UEFI?
3. What is the role of GRUB in the Linux boot process?
4. Why does the Linux kernel require initramfs?
5. What is the significance of PID 1?
6. What is the difference between SysVinit and systemd?
7. Differentiate between runlevels and systemd targets.
8. What is the difference between `dmesg` and `journalctl`?
9. What information is provided by `systemd-analyze blame`?
10. Why is understanding the boot process important for system administrators?

---

## 7. Conclusion

Write a brief conclusion based on your understanding of the boot process and the practical activities performed. It should mention:

- The stages involved in Linux booting.
- The role of the bootloader, kernel and system initialization process.
- The commands used to investigate system startup.
- Your observations from the boot logs and boot-time analysis.

---

## 8. Submission Instructions

1. Prepare the practical journal in the prescribed format.
2. Write the theory in your own words after referring to appropriate resources.
3. Draw a neat and labelled Linux boot sequence flowchart.
4. Include the commands, their purpose and actual execution outputs.
5. Attach screenshots of practical execution.
6. Complete all observation tables using your own system results.
7. Answer the analysis and discussion questions.
8. Be prepared to explain the boot process and demonstrate the commands during the practical session.

> **Important:** Do not modify GRUB configuration, kernel parameters, bootloader settings or system services. This experiment is for observation and analysis only.