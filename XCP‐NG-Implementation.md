# Introduction:

XCP-ng is an open source type 2 hypervisor with capabilities to create and manage Virtual Machines, from a remote host. XO (XenOrchestra) is the web-based management platform, virtual application or "dashboard" of XCP-ng in which we can perform various operations on VM's, storage units, network, create templates, etc.

In the context of 5G and Mosaic5G/OpenAirInterface, this tool can be a valuable asset to remotely insert docker files and test them, without using personal resources.

## Implementation:

### 1. Tutorial followed:

[Install XCP-ng | XCP-ng documentation](https://docs.xcp-ng.org/installation/install-xcp-ng/)

### 2. Enabling SSH for remote communications:

[Enable SSH on XCP-ng](https://support.citrix.com/s/article/CTX238295-how-to-enabledisable-ssh-on-xenserver-host?language=en_US)

### 3. Web UI Installation (XOA):

*Note: the connection to the DEI VPN already needs to be made - OpenVPN was used*

[Xen Orchestra Web UI | XCP-ng Documentation](https://docs.xcp-ng.org/management/manage-at-scale/xo-web-ui/)

A virtual application that should appear in the form of a new VM in the dashboard. Done through this link: https://vates.tech/deploy/ (as root).

From now on, we can access the dashboard via the link: https://[ip_da_máquina].

### 4. Installation of XCP-ng Center (optional)

https://github.com/xcp-ng/xenadmin

> *This software is deprecated*

### 5. Download ISO ubuntu 22.04 LTS:

[Ubuntu 22.04.5 LTS (Jammy Jellyfish)](https://releases.ubuntu.com/jammy/)

### 6. Insert a new .iso file remotely (without access to NFS, iSCSI, … servers/services):

**First Step:** Create a new storage unit

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/xcp-ng img/Screenshot_3.png" alt="flexric" width="500">


**Second Step:** Configure storage

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/xcp-ng img/Screenshot_2.png" alt="flexric" width="500">


**Third Step:** Import a new disk (this will be our . iso)

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/xcp-ng img/Screenshot_4.png" alt="flexric" width="500">


**Fourth Step:** Drag and drop the .iso file

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/xcp-ng img/Screenshot_5.png" alt="flexric" width="500">


## Additional Steps:

### 6. Enabling SSH on the VM (ubuntu):

```bash
sudo apt update
sudo apt upgrade
sudo apt install openssh-server
systemctl enable ssh
systemctl start ssh
vi /etc/ssh/sshd_config
  #Change the PermitRootLogin to ON
systemctl restart ssh
  # Always login with User and then Root.
```

## Useful Links:

[Virtual Machines (VMs) | XCP-ng Documentation](https://docs.xcp-ng.org/vms/)

[xe command reference | XCP-ng Documentation](https://docs.xcp-ng.org/appendix/cli_reference/)

## Problems

### Problem #1:

- After starting the eNodeB and UE - both containers are exited and the gNB logs report this:

```
== Starting gNB soft modem
Additional option(s): --sa -E --rfsim --log_config.global_log_options level,nocolor,time
/opt/oai-gnb/bin/nr-softmodem -O /opt/oai-gnb/etc/gnb.conf --sa -E --rfsim --log_config.global_log_options level,nocolor,time
[INFO tini (1)] Spawned child process '/opt/oai-gnb/bin/entrypoint.sh' with pid '6'
[INFO tini (1)] Main child exited with signal (with 'Illegal instruction' signal)
```

Cause: Current OpenAirInterface.org software requires Intel architecture-based PCs
for eNB or UE targets. This requirement is due to optimized DSP functions
which make heavy use of integer SIMD instructions (SSE, SSE2, SSS3, SSE4, and AVX2).
The software has currently been tested on the following processor families:

Generation 3/4/5/6 Intel Core i5,i7
Generation 2/3/4 Intel Xeon
Intel Atom Rangeley, E38xx, x5-z8300

Our server's CPU is from a previous generation, we can check it using the command (executed directly on the hypervisor) ```x and host-cpu-info```.

- [CPU Specs Info](https://ark.intel.com/content/www/us/en/ark/products/47925/intel-xeon-processor-e5620-12m-cache-2-40-ghz-5-86-gt-s-intel-qpi.html)

- [OAI System Requirements](https://gitlab.eurecom.fr/oai/openairinterface5g/-/wikis/OpenAirSystemRequirements)


***

### Problem #2:

- /var/ folder got filled with 50gb of files - maybe implement logrotate, and evaluate the necessary space for the docker-compose and the implications of running docker-compose various times.

[View history of commands run in terminal - Ask Ubuntu](https://askubuntu.com/questions/624848/view-history-of-commands-run-in-terminal)

[logrotate(8) - Linux Manual Page (man7.org)](https://man7.org/linux/man-pages/man8/logrotate.8.html)

[Rotate and archive logs with the logrotate command Linux | Opensource.com](https://opensource.com/article/21/10/linux-logrotate)

[How To Manage Logfiles with Logrotate on Ubuntu 20.04 | DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-manage-logfiles-with-logrotate-on-ubuntu-20-04)


> "Solved" using one of the snapshots created after configuring the OAI docker-compose and restoring the space.

> Potentially, this problem may be caused by leaving the containers running