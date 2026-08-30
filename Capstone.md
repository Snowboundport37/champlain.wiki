# Capstone, as built

Champlain College senior capstone. Team repo, private. Authors on the git history: Snowboundport37, seraphim, seraphimgerber, ConnorEast. Ask me in person which playbooks I wrote.

This page describes the system that exists in the tree, not the original proposal. The proposal targeted Splunk-style SIEM language and a sub-48-hour MTTR. What shipped is Ansible + Semaphore + Velociraptor + in-guest PowerShell, with WannaCry cleanup typically finishing in tens of seconds to a few minutes once the guest agent is up.

## Problem

Manual malware cleanup in a teaching lab is slow and inconsistent. Hidden persistence (Run keys, services, tasks, leftover files) survives a casual AV pass. We wanted a repeatable path: infect an isolated VM, observe it, clean or rebuild it, and write down what happened.

## What it does

- Deploys isolated Windows and Linux VMs on Proxmox from golden images
- Runs a PowerShell behavioral detector inside Windows guests through QEMU guest agent (no RDP required)
- Scores file, persistence, process, and PowerShell-log signals
- Optionally destroys a flagged VM and clones the golden image back onto the same VMID
- Family playbooks for WannaCry and LokiBot (Agent Tesla is sketched)
- Velociraptor server plus agents as the collector, not Splunk

## What it is not

- Not Splunk
- Not Cuckoo Sandbox
- Not YARA (the detector is behavioral PowerShell + IOC lists, not YARA rules)
- Not a production EDR
- Not public source yet. Lab credentials were committed to git. That has to be stripped first.

## Safety

Authorized lab use only. Isolated segment. No internet during detonation. Snapshots before and after. Malware binaries are not published. IOC hashes may be.

## Read next

- [Architecture](Capstone-Architecture)
- [Detection and rebuild](Capstone-Detection)
- [WannaCry](Capstone-WannaCry)
- [LokiBot](Capstone-LokiBot)
