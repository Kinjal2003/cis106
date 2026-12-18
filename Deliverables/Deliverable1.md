# Deliverable 1: Foundational Technologies & Concepts

**Student Name:** Kinjal Maheshwaria
**Course:** CIS 106  
**Date:** December 10, 2026  

---

## Task 1: Core Concepts & Questions

### 1. What is a web server? (In the context of software, e.g., Apache)
In software terms, a **web server** is a program that listens for incoming network requests (typically over **HTTP** or **HTTPS**), processes those requests, and returns web resources—such as HTML pages, CSS stylesheets, JavaScript files, images, or dynamic responses—to a client (such as a web browser). It can serve static files directly from disk or pass dynamic requests to application backends and reverse proxies.

### 2. Different Web Server Applications

* **Apache HTTP Server (`httpd` / `apache2`)**
  * **Definition:** A widely used, modular, open-source web server supporting virtual hosts, `.htaccess` directory configuration, TLS/SSL, reverse proxying, and dynamic modules.
  * **Website / Download:** [https://httpd.apache.org/](https://httpd.apache.org/) (also available through OS package managers like `apt` on Debian/Ubuntu).
  * **Operating Systems:** Linux, Windows, macOS, and Unix-like systems.
  * **Latest Version:** `2.4.72` (released December 9, 2026).

* **NGINX (`nginx`)**
  * **Definition:** A high-performance, event-driven web server widely used for serving static content, reverse proxying, load balancing, and HTTP caching.
  * **Website / Download:** [https://nginx.org/](https://nginx.org/).
  * **Operating Systems:** Linux, Windows, macOS, and BSD / Unix-like systems.
  * **Latest Version:** Mainline `1.31.11` and Stable `1.30.9` (as of December 2026 listings).

* **Caddy**
  * **Definition:** An extensible web server written in Go known for simple configuration (such as the `Caddyfile`) and automatic HTTPS certificate provisioning and renewal.
  * **Website / Download:** [https://caddyserver.com/](https://caddyserver.com/).
  * **Operating Systems:** Linux, Windows, macOS, and BSD variants.
  * **Latest Version:** `v2.11.9` (as of late 2026 release listings).

### 3. What is virtualization?
**Virtualization** is the use of software (a **hypervisor** or virtual machine monitor) to abstract physical computer hardware—such as CPU, memory, storage, and network interfaces—so multiple isolated virtual environments can run on a single physical machine. It improves hardware utilization, isolation, snapshotting, and testing flexibility.

### 4. What is VirtualBox?
**Oracle VirtualBox** is a cross-platform virtualization application (a hosted hypervisor) that lets you create, run, configure, and manage virtual machines on desktop or server operating systems such as Windows, macOS, and Linux.

### 5. What is a virtual machine?
A **virtual machine (VM)** is a software-emulated computer that runs its own guest operating system and applications inside an isolated virtualized environment, using virtualized CPU, RAM, disk, and network resources allocated from the underlying hardware.

### 6. Host machine vs. guest machine
* **Host machine:** The physical computer (and its base operating system) running the virtualization software such as VirtualBox.
* **Guest machine:** The virtual machine running inside the virtualization software, with its own guest operating system (for example, Debian).

### 7. What is Debian?
**Debian** is a free, open-source Linux operating system distribution known for stability, security, and its `APT` (`.deb`) package management system. It is widely used on servers, VMs, and workstations, with **Debian 13 ("trixie")** as the current stable release branch (point release `13.8`, November 21, 2026).

### 8. What is a firewall?
A **firewall** is a network security control (host-based software like `ufw`/`nftables` or a network appliance) that monitors and filters incoming and outgoing network traffic based on defined rules—such as allowing SSH or HTTP while blocking unauthorized ports.

### 9. What is SSH?
**SSH (Secure Shell)** is a cryptographic network protocol used to securely log in to and run commands on a remote machine (such as a Linux VM or server) over a network, encrypting authentication and session traffic.

### 10. What is an IP address?
An **IP (Internet Protocol) address** is a numerical label assigned to a device connected to a network that uses IP for communication, allowing packets to be routed to the right host. Common versions are **IPv4** (e.g., `192.168.1.10`) and **IPv6**.

### 11. What is a network mask?
A **network mask** (or subnet mask, e.g., `255.255.255.0` or CIDR `/24`) divides an IPv4 address into a **network portion** and a **host portion**, determining which IP addresses belong to the same local subnet and how traffic is routed.

### 12. What is a port? (in networking/computers)
In networking, a **port** is a 16-bit logical endpoint number (`0`–`65535`) paired with an IP address and transport protocol (**TCP** or **UDP**) to direct incoming data to a specific service or application on a device (for example, `22` for SSH, `80` for HTTP, `443` for HTTPS).

### 13. What is port forwarding?
**Port forwarding** maps traffic arriving at a specific IP address and port on one network interface or gateway (such as a host machine or router) to a designated IP address and port on another target device (such as a guest VM), enabling external or host-side access to a service inside a private/isolated network.

### 14. What is `localhost`? (in networking/computers)
`localhost` is the standard hostname that resolves to the **local computer itself**—the machine you are currently working on—rather than another computer on the network.

### 15. What does `127.0.0.1` represent?
`127.0.0.1` is the standard **IPv4 loopback address**. Traffic sent to `127.0.0.1` loops back immediately inside the local machine's TCP/IP stack without leaving the host over a physical network interface, making it useful for local testing and diagnostics.

### 16. What is Git?
**Git** is a distributed version control system that tracks changes to files over time, supports branches and commits, lets you inspect history or revert mistakes, and allows developers to work locally and merge changes cleanly.

### 17. What is GitHub?
**GitHub** is a cloud-based hosting and collaboration platform for Git repositories that adds web interfaces, remote backups, pull requests, code review, issue tracking, and project workflows on top of Git.

---

## Task 2: Tutorial Concepts to Research

Read through the lab tutorial and record any unfamiliar terms, commands, or configuration steps below along with what you found:

| Concept / Term from Tutorial | Where It Appeared | What I Learned / Notes |
| :--- | :--- | :--- |
| `[Example: VirtualBox Bridged vs. NAT]` | `[Section / Step]` | `[Summary of how it works and why it's used]` |
| `[Add unfamiliar concept]` | `[Section / Step]` | `[Research notes]` |

---

## Formatting & Image Sizing Note

If you include screenshots in your Markdown file, use HTML `<img>` tags with a controlled `width` so images stay crisp and don't overflow when exported to PDF:

```html
<img src="screenshot.png" alt="Description of screenshot" width="650" />
```

