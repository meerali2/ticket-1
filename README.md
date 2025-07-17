# 🔧 SOP: Kernel Parameter Tuning with `sysctl` (Linux Performance & Security)

| Created     | Last Updated | Version | Author      | Reviewer     |
|-------------|---------------|---------|-------------|--------------|
| 17-07-2025  | 17-07-2025    | 1.0     | Your Name   | Reviewer XYZ |

---

## 📚 Table of Contents

1. [Overview](#1-overview)  
2. [What is sysctl?](#2-what-is-sysctl)  
3. [Why Tune Kernel Parameters?](#3-why-tune-kernel-parameters)  
4. [Check Current Kernel Parameters](#4-check-current-kernel-parameters)  
5. [Make Temporary Changes](#5-make-temporary-changes)  
6. [Make Permanent Changes](#6-make-permanent-changes)  
7. [Tuning Examples](#7-tuning-examples)  
   - [Memory & File Limits](#memory--file-limits)  
   - [Network Optimization](#network-optimization)  
   - [Security Hardening](#security-hardening)  
8. [Verify Changes](#8-verify-changes)  
9. [Best Practices](#9-best-practices)  
10. [Rollback Guide](#10-rollback-guide)  
11. [Summary](#11-summary)  
12. [Contributors](#12-contributors)  
13. [References](#13-references)

---

## 1. 🧾 Overview

This SOP provides a hands-on guide for Linux system administrators to view, change, and persist kernel parameters using `sysctl` for better performance tuning and system security.

---

## 2. ⚙️ What is `sysctl`?

`sysctl` is a command-line tool that allows live reading and updating of Linux kernel parameters stored in `/proc/sys/`. It enables admins to modify system behavior **without rebooting**, such as how memory, networking, and process limits are managed.

---

## 3. ❓ Why Tune Kernel Parameters?

Linux systems have default settings that may not match your workload. Tuning kernel parameters allows you to:

- Optimize memory usage and I/O  
- Enhance networking throughput  
- Improve file descriptor limits  
- Harden the system against attacks

---

## 4. 🔍 Check Current Kernel Parameters

### ✅ View a specific parameter:
```bash
sysctl net.ipv4.ip_forward
