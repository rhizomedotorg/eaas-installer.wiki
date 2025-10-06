# Introduction
Why would one want to install EaaS in a virtual machine? Reasons might be:
* The host computer is used for other purposes, too, not only for EaaS
* If the EaaS installation fails, the VM can be deleted without affecting the host computer installations
* Once, the EaaS VM is installed, it can be copied or migrated to other computers

These instructions describe how to install a local VM that can be remotely accessed through the internet through a VPN.

# Prerequisites
See [Prerequisites](https://github.com/rhizomedotorg/eaas-installer/wiki/Install-EaaS#pre-requisites) of the standard installation.

These instructions are made for an [Incus](https://linuxcontainers.org/incus/) Virtual Machine. Incus is a container and VM management system for Linux. A very similar system is [LXD](https://canonical.com/lxd). While the instructions are written for Incus, it would be easy to adapt them for LXD.

To install Incus, follow [these instructions](https://linuxcontainers.org/incus/docs/main/installing/). Keep in mind that the EaaS-VM requires quite a lot of space on the hard drive as it will host numerous emulations.

# Network Configuration
There are three network configurations possible:
* WiFi - for mobility
* Simple Ethernet - for basic wired internet
* Bridge Ethernet - for containers / VMs

These instructions show how to configure the Bridge Ethernet, because a bridge provides a VM with its own IP-address. This makes the containers/VMS accessible via the local network.
The bridge does not need to be installed separately — it is part of the standard network tools and was only configured via Netplan. With a bridge networking setup, you do not need to configure static IPs for containers and VMs. The bridge does this automatically together with DHCP.

Create a configuration file:
```shell
sudo nano /etc/netplan/01-bridge.yaml
```
Add the following content to the configuration file:
```shell
  network: 
    version: 2 
    renderer: networkd 
  ethernets: 
    eno1: 
      dhcp4: no 
      dhcp6: no 
    bridges: 
      br0: 
        interfaces: [eno1] 
        dhcp4: yes 
        dhcp6: yes 
        parameters: 
          stp: false 
          forward-delay: 0
```

Save the file /etc/netplan/01-bridge.yaml 

Disable the other yaml files in the /etc/netplan directory by adding .bak (for backup) to the end of the file name (after *.yaml). Netplan will then not recognize the files as configuration files.

# Creating a profile for an Incus-VM that is accessible from the local network

This profile - we call it eaas-lan - requires that the network bridge br0 is configured (see [Network configurations](https://github.com/rhizomedotorg/eaas-installer/wiki/Install-EaaS-in-a-Virtual-Machine#network-configuration)). A VM based on this profile will be accessible from the local network.

To create the profile eaas-lan type:
```shell
incus profile create eaas-lan
```
To edit the eaas-lan profile type:
```shell
incus profile edit eaas-lan
```
Ad the following lines to the profile:
```shell
config:
  boot.autostart: "false"
  limits.cpu: "4"
  limits.memory: 32GB
  security.secureboot: "false"
description: EAAS VM Profile - 4 CPU, 32GB RAM, 300GB Storage, Web-accessible
devices:
  eth0:
    name: eth0
    nictype: bridged
    parent: br0
    type: nic
  root:
    boot.priority: "10"
    path: /
    pool: default
    size: 300GB
    type: disk
name: eaas-lan
used_by:
- /1.0/instances/eaas-lan
```
To test the profile type:
```shell
incus profile list
incus profile show eaas-lan
```
# Create the VM

The basic command to create an Incus VM is:
```shell
incus launch [<remote>:]<image> [<remote>:][<name>] [flags]
```
But first, you need to look for Ubuntu 24.02 images in the [Incus image repository](https://images.linuxcontainers.org/). Ubuntu 24.02 corresponds to Ubuntu Noble.
```shell
incus remote list 
```
As the list is very long, grab the OS you need:
```shell
incus image list images: | grep ubuntu/noble
```

Hence, the command to create a VM with an Ubuntu Noble installation is:
```shell
incus launch images:ubuntu/noble/amd64 eaas-lan --vm --profile eaas-lan
```
The VM is called "eaas-lan" in this example. It runs Ubuntu Noble (24.04), nothing else. The incus profile "eaas-lan" created further up is applied. The flag --vm is important. If the flag --vm is missing a container instead of a virtual machine is created. However, incus containers cannot do nested virtualisation, yet. In other words, EaaS does not work in a container.

# Handling Incus VMs
You might want to save the VM no: --> make a snapshot of the VM.
```shell
incus snapshot create eaas-lan snapshotname
```
"eaas-lan" is the name of the VM, "snapshotname" is the name of the snapshot.

To list all snapshots of the "eaas-lan" VM, type:
```shell
incus info eaas-lan
```
To restore a snapshot of the "eaas-lan" VM, type:
```shell
incus snapshot restore eaas-lan snapshotname
```
To stop the VM "eaas-lan" type:
```shell
incus stop eaas-lan
```
To start the VM "eaas-lan" type:
```shell
incus start eaas-lan
```
If the VM is already running and you want to restart it type:
```shell
incus restart eaas-lan
```
To enter the "eaas-lan" VM, type:
```shell
incus exec eaas-lan bash
```
To leave a VM type  "Ctl. d"

# Installation of EaaS on the Incus-VM
You created a VM with the Guest OS Ubuntu 24.04 (see section [above](https://github.com/rhizomedotorg/eaas-installer/wiki/Install-EaaS-in-a-Virtual-Machine#create-the-vm)).

Check that the VM is assigned an iP address (both IP4 and IP6). For instance, type: 
```shell
incus list
```
This lists all the incus containers and VMs and shows their assigned IP addresses.

To be able to install something on the "eaas-lan" VM, you have to enter it:
```shell
incus exec eaas-lan bash
```
Now you are within the container, and you are root (user root).


Now we follow the basic EaaS installation instructions (Step:[installation preparation](https://github.com/rhizomedotorg/eaas-installer/wiki/Install-EaaS#installation-preparation)):

Install git:
```shell
sudo apt install git
```

If you are not root, type:
```shell
sudo -i
```
Switch to the system's root directory and clone the installer git repository:
```shell
cd /
git clone --recursive https://github.com/rhizomedotorg/eaas-installer
```
As you are on Ubuntu 24.04, you need to edit the `/eaas-installer/eaas/ansible/roles/eaas-docker/tasks/main.yaml`:
   ```bash
   nano /eaas-installer/eaas/ansible/roles/eaas-docker/tasks/main.yaml
   ```
   Remove the following final list item (you can press `Ctrl`+`K` in nano to delete lines):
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
After edit (or patching), make a snapshot of the "eaas-lan" VM:
```bash
incus snapshot create eaas-lan after_patch
```
after_patch is the snapshot name.

Now you can follow the instructions for "[On a local network, with password protection](https://github.com/rhizomedotorg/eaas-installer/wiki/Install-EaaS#on-a-local-network-with-password-protection)". The installation “A system just running on localhost” does not work for VMs, as you will not be able to access the EaaS from the browser later.


Check the **IP of the container/VM** (enp5s0) on the host:
```bash
incus list
```
The IP-address(enp5s0) of the eaas-lan container is: 12.44.47.142 (example)

Enter the container with:
```bash
incus exec eaas-lan bash
```
Then type and replace the IP-address with the IP-address of your VM before you run the command.:
```bash
domain=12.44.47.142 setup_keycloak=1 LC_ALL=C.UTF-8 show_summary=1 eaas-installer/scripts/install-test-server.py
```
After installation, leave the container, for instance with ctl. d

# Access EaaS from the Web browser of a computer in the local network

1. Open the web browser on the host computer or any other computer in the same local network and enter the IP-address of the VM in the URL-field: `http://IP-of-VM/`
2. If you installed the password gateway keycloak, set up user credentials by visiting `http://IP-of-VM/auth`. The initial login is: user `superadmin`, password `superadmin`.
3. You can change the password for the "regular" user `admin`, and most importantly, for `superadmin` here.

# Access EaaS from the Web browser of any computer (outside the local network)
If you want to access the eaas-lan VM from outside the local network, you have to create a VPN. You can do this by installing **Tailscale**.
In addition, **open-ssh** with **SOCKS proxy** has to be used on the client computer (the access computer with the web browser).

1. Install Tailscale on the host computer (Linux) of the eaas-lan VM. Follow these [installation instructions](https://tailscale.com/kb/1031/install-linux) depending on the Linux OS you use for the host.
2. Install Tailscale on the access computer you want to access the eaas-lan VM from. For example, [install Tailscale on a MacBook](https://tailscale.com/kb/1016/install-mac).
3. If not already installed on both computers: Install open-ssh on Linux host and client (for instance Macbook) and configure it.
4. Configure the Web browser on your client machine. For instance on Firefox: Go to Settings --> Network Settings --> Configure Proxy Access to the Internet --> **Use system proxy settings**. It will then use the settings of your MacOS.
5. Make sure Tailscale is switched on on both computers. On Linux computer check with `tailscale status`. On the MacBook, switch Tailscale on in the toolbar on the top right corner. Both devices have now a Tailscale-IP-address. The IP-address of the Linux host computer can be checked as follows:
```bash
tailscale ip -4
```
--> Output: **Tailscale-IP-address of host computer**

6. Create a SOCKS-Proxy on the MacBook and enter the Tailscale-IP-address of the host computer
```bash
ssh -D 1080 username@"Tailscale-IP-address of host computer"
```
-D means dynamic port forwarding.    
1080 is the local port for a SOCKS proxy.    
username is the user name you use to login in your host computer of the VM.    

7. Go to the settings of the MacOS and search for "proxies". Switch on SOCKS-Proxy. Server is: 127.0.0.1, Port is 1080.


**Note: If the SOCKS-Proxy is activated, you can access your EaaS-VM through the internet. However, you will not be able to access other websites. If you want to access other websites from the client computer (MacBook), you have to switch off the SOCKS-Proxy in the MacOS Settings.**

8. Deactivate SOCKS-Proxy: in the ssh-terminal, type: 
```bash
exit
```
In the MacOS Settings, switch off the SOCKS-Proxy.

The Tailscale-IP is permanent. Hence, once you have installed and configured Tailscale, Open-ssh and the Web browser, you only have to do steps 5 to 7 if you want to access your EaaS-VM.