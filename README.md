<div align="center">

# 🗞️ THE DEVOPS CHRONICLE

### *Investigations in Infrastructure, Automation & Cloud Systems*

**Editor:** Suhani Nagwani

![Linux](https://img.shields.io/badge/Linux-System%20Engineering-yellow)
![Git](https://img.shields.io/badge/Git-Version%20Control-orange)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-red)
![AWS](https://img.shields.io/badge/AWS-Cloud-blue)
![Terraform](https://img.shields.io/badge/Terraform-IaC-purple)

</div>

---

<div style="background-color:#fff8dc;padding:20px;border-radius:8px;font-family:Georgia, 'Times New Roman', serif;">

## 📰 Editor’s Foreword

Welcome to **The DevOps Chronicle**, a technical newspaper documenting a series of engineering investigations into modern infrastructure and automation systems.

Each report explores practical integrations between tools commonly used in **DevOps engineering**, including Linux systems, CI/CD pipelines, cloud platforms, and infrastructure automation frameworks.

**My latest side quest - Linux installation and recovery system - is ama-zing. It is the first one at The Top. Do check out that repo. I AM TELLING YOU. This Is A Must Read.**

The reports below are organized into investigative departments [Click on arrows to see the reports].


</div>

---

# 🧾 Version Control Records

<details>
<summary><b>📁 Case File — Git Fundamentals & Workflow</b></summary>

### Investigation

Exploration of distributed version control systems and collaborative development workflows using Git.

### Concepts Covered

* branching strategies
* commit history management
* merge and rebase workflows
* remote repositories

### Repository

🔗 [https://github.com/cheesecakecodez/DevOps-Git]

</details>

---

# ⚙️ Automation Bureau

<details>
<summary><b>📁 Case File — Jenkins CI/CD Pipeline</b></summary>

### Investigation

Implementation of automated build and deployment pipelines using Jenkins.

### Concepts Covered

* CI pipeline architecture
* automated build triggers
* pipeline stages
* deployment automation

### Repository

🔗 [https://github.com/cheesecakecodez/DevOps-Jenkins]

</details>

---

# 🐧 Infrastructure Desk

<details>
<summary><b>📁 Case File — Linux System Operations</b></summary>

### Investigation

Hands-on exploration of Linux system administration and command-line operations.

### Concepts Covered

* shell commands
* system processes
* permissions and users
* package management

### Repository

🔗 [https://github.com/cheesecakecodez/DevOps-Linux]

</details>

---

# ☁️ Cloud Dispatch

<details>
<summary><b>📁 Case File — AWS Cloud Services</b></summary>

### Investigation

Deployment and management of infrastructure within AWS environments.

### Concepts Covered

* EC2 instance management
* networking fundamentals
* cloud service architecture

### Repository

🔗 [https://github.com/cheesecakecodez/DevOps-AWS]

</details>

---

<details>
<summary><b>📁 Case File — AWS CLI Automation</b></summary>

### Investigation

Automation of cloud operations through command-line interaction with AWS services.

### Concepts Covered

* CLI configuration
* resource provisioning via CLI
* automation scripts

### Repository

🔗 [Add AWS CLI Repo Link]

</details>

---

# 🏗 Infrastructure Automation Bureau

<details>
<summary><b>📁 Case File — Terraform Infrastructure as Code</b></summary>

### Investigation

Automated provisioning of infrastructure using declarative configuration through Terraform.

### Concepts Covered

* infrastructure as code principles
* resource provisioning
* state management
* reproducible environments

### Repository

🔗 [Add Terraform Repo Link]

</details>

---

<div style="background-color:#fff8dc;padding:20px;border-radius:8px;font-family:Georgia, 'Times New Roman', serif;">

---

# 🧭 Side Quests

Minor experiments and utility scripts discovered during larger DevOps investigations.

These smaller explorations often focus on **automation, scripting, and system utilities** that support the main infrastructure workflows.

---
<details>
<summary>📁 Side Quest — Linux Installation & System Recovery</summary>

### Description

What started as a simple Linux installation turned into a full system-level debugging experience involving networking issues, bootloader failure, and environment configuration.

---

### Investigation Log

* Initial Linux installation resulted in **no WiFi connectivity** due to driver limitations
* Established temporary internet access using **USB tethering**
* Attempted removal of Linux from dual boot → resulted in **bootloader corruption (GRUB issue)**
* System became unbootable with persistent black screen

---

### Recovery Operation

* Interrupted Windows boot sequence intentionally
* Accessed recovery CLI environment
* Identified and removed corrupted boot configuration
* Successfully restored Windows boot functionality

---

### Reinstallation & Stabilization

* Reinstalled Linux with active internet access via USB tethering
* Integrated **WiFi dongle** for stable networking
* Achieved fully functional Linux environment

---

### Extended Investigation — Display Systems

Months later, explored video wallpaper implementation:

* Attempted `xwinwrap` → failed due to X11 compatibility issues
* Attempted `mpvpaper` → encountered dependency and compositor limitations
* Identified constraints within GNOME (Wayland/X11 behavior)

---

### Final Resolution

* Migrated to **KDE Plasma desktop environment**
* Utilized native plugin system for video wallpapers
* Achieved stable and functional animated desktop setup

---

### Concepts Practiced

* Linux installation & recovery workflows
* Boot process understanding (Firmware → Bootloader → OS)
* GRUB troubleshooting
* Network configuration & hardware compatibility
* Display systems: X11 vs Wayland
* Desktop environments: GNOME vs KDE
* Dependency management & source builds

---

### Repository

🔗 https://github.com/cheesecakecodez/linux-installation

</details>

---

<details>
<summary>📁 Side Quest — Jenkins Automation</summary>

### Description
A collection of shell scripts and automation experiments used alongside Jenkins environments.

### Concepts Practiced
- shell scripting
- task automation
- Jenkins workflow experimentation

### Repository
🔗 https://github.com/cheesecakecodez/jenkins01

</details>

---

<details>
<summary>📁 Side Quest — System Manager Script</summary>

### Description
A Linux system management script (`sys_manager.sh`) designed to automate common administrative tasks. Midsem exam of DevOps.

### Concepts Practiced
- bash scripting
- system monitoring
- Linux utilities
- automation workflows

### Repository
🔗 https://github.com/cheesecakecodez/devops-mid

</details>

---

## 🧰 Engineering Toolkit

Across these investigations the following technologies appear frequently:

Linux
Git
Jenkins
AWS
AWS CLI
Terraform

These tools form the foundation of modern **DevOps infrastructure engineering**.

</div>

---

<div align="center">

### ✍️ Editor

**Suhani Nagwani**
DevOps & Infrastructure Engineering Explorer

*"Automation reduces chaos. Infrastructure should be reproducible."*

</div>
