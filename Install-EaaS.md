The following instructions are based on the results of an [EaaS install workshop](https://notepad.rhizome.org/eaas-install-party).

## Pre-requisites

- This process has been tested on Ubuntu 22.04 and 24.04, including their WSL versions.
- A dedicated VM or bare metal machine is required, that system should not be planned to use for anything else.
- Full root access is required.
- Everything is done on the terminal, no GUI access required.

### Machine and network configuration

- EaaS currently only works on Intel architecture systems.
- Virtualization must be enabled. You can test if that's the case by looking for the kvm device:
  ```shell
  $ ls /dev/kvm
  dev/kvm
  ```
- EaaS is served via the web, you will need to allow access to the machine on port `80`.
- To use WebRTC audio, make sure ports `3478/tcp` and `3478/udp` (STUN/TURN) are accessible.
- If you want to use HTTPS on a public instance…
  - port `443` must be accessible as well,
  - the machine needs a public IP address, and
  - the machine needs a DNS name assigned to the public IP address. (Usual precautions apply: wait some minutes for the DNS information to distribute on the network before using the DNS name to access the machine in any way, otherwise a "name not assigned" DNS reply might be cached for an even longer time somewhere in the resolving chain.)

## Installation process

1. Install `git`:
   ```bash
   sudo apt install git
   ```
2. Switch to the `root` user:
   ```bash
   sudo -i
   ```
   (You will need to enter your user's password.)
3. Switch to the system's root directory and clone the installer git repository:
   ```bash
   cd /
   git clone --recursive https://github.com/rhizomedotorg/eaas-installer
   ```

