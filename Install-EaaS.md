The following instructions are based on the results of an [EaaS install workshop](https://notepad.rhizome.org/eaas-install-party).

Installations were successfully completed on systems running Ubuntu 22.04 (including WSL) and Ubuntu 24.04. 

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

## Installation preparation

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

4. ⚠️ If you're on Ubuntu 24.04, you need to edit the file `/eaas-installer/eaas/ansible/roles/eaas-docker/tasks/main.yaml`:
   ```bash
   nano /eaas-installer/eaas/ansible/roles/eaas-docker/tasks/main.yaml
   ```
   Remove the final list item (you can press `Ctrl`+`K` in nano to delete lines):
   ```yaml
   - name: install python bindings
     become: yes
     when: "unsupported_os is undefined"
     pip:
       name:
       - requests<2.29
       - urllib3<2
       - docker
       state: present
   ```

The final installation command is configured with 4 variables:

### `domain`

#### No network access 
If unset, it will be assumed that the EaaS service can needs to be accessible via `http://localhost`. It won't be accessible from another host or another network.

#### Access on local network
The variable can be set to a local network name, so that EaaS is accessible within a local network. A machine's local network name is typically identical with its host name. The host name is typically included in the command prompt, but is also stored in `/etc/hostname`:
```bash
despens@flake:~$ cat /etc/hostname
flake
```

Example: `domain=flake`

#### Global network access
If the EaaS host is globally accessible on the web, set the variable to the domain name. A public DNS record needs to point to your host for this to work.

Example: `domain=eaas.despens.digital`

### `https`

By default this variable is unset, and the EaaS deployment will be accessible via unencrypted HTTP. Set to `1` if you want the EaaS deployment use the HTTPS protocol.

The HTTPS protocol requires an SSL certificate.

This option is not required when exposing EaaS on `localhost` only, and difficult to set up when using a local network name. Only use this option when you set the `domain` variable to a global network access and a public DNS record points to the host's IP address. In this case, set the variable `acmesh` (see below) to fetch a SSL certificate from Let's Encrypt.

Example: `https=1`

### `acmesh`

By default this variable is unset and the EaaS deployment won't try to acquire a SSL certificate to support the HTTPS protocol. Set to `1` if you want to request a SSL certificate from Let's Encrypt. Only use this option together with a globally accessible DNS name set in `domain`, a DNS record pointing to the host's IP address, and the `https` variable set to `1`.

Example: `acmesh=1`

### `setup_keycloak`

By default this variable is unset and the EaaS deployment won't use password protection. If set to `1`, keycloak password protection will be installed. Note that when the EaaS deployment doesn't support HTTPS, passwords might be intercepted on the network. It is highly recommended to activate keycloak for EaaS deployments accessible on the public web.

Example: `setup_keycloak=1`

### default variables

Variables `LC_ALL=C.UTF-8` and  `show_summary=1` should always be set like this, different configurations would make little sense.


## Running installation

The installation is started by stating variables and running `/eaas-installer/scripts/install-test-server.py` in one go.

### A system just running on localhost

```bash
LC_ALL=C.UTF-8 show_summary=1 /eaas-installer/scripts/install-test-server.py
```

Access completed deployment at <http://localhost/> from the same computer.

### On a local network, with password protection

```bash
domain=mycomputer setup_keycloak=1 LC_ALL=C.UTF-8 show_summary=1 eaas-installer/scripts/install-test-server.py
```

Access completed deployment at <http://mycomputer/> from any computer in the same network.

### On the public web, with HTTPS and password protection

```bash
domain=eaas.institution.org https=1 acmesh=1 setup_keycloak=1 LC_ALL=C.UTF-8 show_summary=1 eaas-installer/scripts/install-test-server.py
```

Access completed deployment at <https://eaas.instituion.org/>

## After installing

### Files and services

EaaS files are stored in the directory `/eaas-home`.

EaaS is available as a systemd service, and can be started, stopped, and examined via regular systemd commands:

```bash
sudo systemctl start eaas
sudo systemctl stop eaas
sudo systemctl status eaas
sudo journalctl -u eaas
```

(Sometimes the `journalctl` command won't work on Digital Ocean VMs, see [workaround](https://serverfault.com/questions/1058259/journalctl-stops-working-randomly-after-boot-on-digitalocean-droplet).)

Java logs are written to `/eaas-home/log/server/server.log`.

### Configuration

#### keycloak

If you installed the password gateway keycloak, set up user credentials by visiting `http://localhost/auth` if you did not specify the domain variable, or `http://<yourdomain>/auth` if you specified a domain. The initial login: user `superadmin`, password `superadmin`.

You can change the password for the "regular" user `admin`, and most importantly, for `superadmin` here.

#### Installing emulators

Visit https://beta.emulation-archive.org/ for a list of available emulators. Every emulator lists an **EaaS emulator image (for "Import Emulator")**, in the form of a container registry address, for instance `registry.gitlab.com/emulation-as-a-service/emulators/fs-uae-eaas`. This string can be used to install an emulator in the EaaS deployment.

### Renew TLS certificate

`sudo systemctl stop eaas; sudo /root/.acme.sh/acme.sh --cron -f; sudo /eaas-installer/scripts/deploy.sh`