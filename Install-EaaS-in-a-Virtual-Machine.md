# Introduction
Why would one want to install EaaS in a virtual machine? Reasons might be:
* The host computer is used for other purposes, too, not only for EaaS
* If the EaaS installation fails, the VM can be deleted without affecting the host computer installations
* Once, the EaaS VM is installed, it can be copied or migrated to other computers

These instructions describe how to install a local VM that can be remotely accessed through the internet through a VPN.

# Prerequisites
See [Prerequisites](https://github.com/rhizomedotorg/eaas-installer/wiki/Install-EaaS#pre-requisites) of the standard installation.

These instructions are made for an [Incus](https://linuxcontainers.org/incus/) Virtual Machine. Incus is a container and VM management system for Linux. A very similar system is [LXD](https://canonical.com/lxd). While the instructions are written for Incus, it would be easy to adapt them for LXD.

