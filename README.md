# Cyber Security Lab

A beginner-friendly, isolated environment for learning defensive security concepts. The lab is intended for systems you own or have explicit permission to use. It starts with virtual machines and log analysis; it does not provision vulnerable services or automate security testing.

## Lab goals

- Learn basic Linux administration and security hygiene.
- Observe authentication and system logs and practice documenting findings.
- Understand how network isolation and snapshots reduce lab risk.

## Requirements

### Host computer

- A 64-bit computer with hardware virtualization enabled in firmware.
- 8 GB RAM and 40 GB free disk space minimum; 16 GB RAM and 60 GB free disk space are recommended.
- A supported hypervisor, such as VirtualBox, VMware Workstation/Fusion, or UTM.

### Lab software

- Two Ubuntu Server LTS virtual machines, downloaded from the official Ubuntu website:
  - **Monitor**: reviews logs and records observations.
  - **Workstation**: generates ordinary system and authentication logs for review.
- Allocate at least 2 virtual CPUs, 2 GB RAM, and 20 GB disk to each VM. Increase memory if the host has room.
- Optional: a text editor for recording observations and findings.

No separate vulnerable target, cloud account, or third-party service is required.

## Network and safety requirements

1. Create a dedicated **host-only** or **internal** virtual network for the lab. Keep both VMs on that network.
2. Do not use bridged networking. Do not connect this lab to a workplace, school, or other shared network.
3. If a VM needs internet access to install updates, temporarily enable the hypervisor's NAT adapter for that update only. Disable it before exercises; never expose a VM to the public internet.
4. Take a clean snapshot of each VM after installation and updates. Revert to it if a VM becomes misconfigured.
5. Use disposable lab accounts and passwords that are not reused elsewhere. Do not store real personal, organizational, or customer data in the lab.
6. Only inspect the two lab VMs and data you are authorized to use. Do not scan or test public or third-party systems.

## Setup

1. Install and launch your chosen hypervisor using its official installation guide. Enable hardware virtualization if prompted.
2. Create a host-only or internal network in the hypervisor's network settings. Leave DHCP enabled if the hypervisor provides it; otherwise assign private addresses within the isolated network.
3. Download the Ubuntu Server LTS ISO from [ubuntu.com/download/server](https://ubuntu.com/download/server).
4. Create two VMs named `monitor` and `workstation`. Attach the ISO, set the resources listed above, and connect each VM only to the isolated lab network.
5. Install Ubuntu Server on both VMs. Create unique, disposable lab user accounts. Do not install or enable services you do not need.
6. If needed, use NAT temporarily to install operating-system updates. Turn NAT off afterward and confirm that each VM is connected only to the isolated network.
7. Record each VM's private lab address and verify that both VMs can reach only the host and lab peers. Confirm they cannot access the public internet before continuing.
8. Take a clean snapshot of each VM and name it `clean-install`.

Hypervisor menus vary by operating system and version; consult the selected hypervisor's official documentation for creating VMs, configuring host-only/internal networking, and taking snapshots.

## First exercise: review system logs

1. Sign in to `workstation` and perform ordinary actions such as logging in and out.
2. On `workstation`, review the system-provided authentication and system logs. Do not copy real account credentials into notes.
3. Use `monitor` to record the event time, event type, affected lab VM, and a short explanation of what the event shows.
4. Revert a VM to its `clean-install` snapshot if you want to repeat the exercise.

Keep all exercise activity within these two VMs. This starter lab does not include attack simulation or instructions for testing external systems.

## Verification and troubleshooting

- Confirm both VMs are powered on and attached to the same host-only/internal network.
- Confirm each VM has a private address for that network. If it does not, check the hypervisor's DHCP/network settings.
- Confirm NAT and bridged adapters are disabled before exercises.
- If an exercise leaves a VM in an unexpected state, shut it down and restore its `clean-install` snapshot.

## Teardown

Shut down both VMs, then delete them and their virtual disks from the hypervisor when finished. Remove the dedicated virtual network if it is no longer needed. Keep or delete snapshots according to your storage needs.

## Project status

This repository currently contains the lab setup guide only; it does not include provisioning scripts, VM images, or automated exercises.
