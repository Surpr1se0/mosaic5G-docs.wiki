# OAI

## **Implementations**

### 1. OAI-CN Deployment

> 4GB memory, 8 processors, 25GB disk (15 used for CN) - [Ubuntu 22.04 LTS](https://releases.ubuntu.com/22.04/ubuntu-22.04.4-desktop-amd64.iso)

#### Prerequisites

We start by installing docker for ubuntu.

```bash
sudo apt install -y git net-tools putty

# install docker for ubuntu.
# https://docs.docker.com/engine/install/ubuntu/
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update

sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Add your username to the docker group, otherwise you will have to run in sudo mode.
sudo usermod -a -G docker $(whoami)
reboot 
```

#### Config Files

Download the configuration files from: `https://gitlab.eurecom.fr/oai/openairinterface5g/-/archive/develop/openairinterface5g-develop.zip?path=doc/tutorial_resources/oai-cn5g.`


This file contains:

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/img.png" alt="flexric" width="700">

Docker compose contains:

1. **mysql**:
    - **container_name**: "mysql"
    - **image**: mysql:8.0
    - **volumes**:
      - Create an initial SQL script (`oai_db.sql`) to start the database.
      - Create a healthcheck script (`mysql-healthcheck.sh`) to monitor the health of the MySQL service.
    - **environment**: Sets environment variables such as time zone and database credentials.
    - **healthcheck**: Specifies a command to check the health of the MySQL service.
    - **networks**: Assigns a static IP address to the container in `public_net`.
2. **ims** (IP Multimedia Subsystem):
    - **container_name**: "ims"
    - **image**: oaisoftwarealliance/ims
    - **volumes**: Mounts SIP configuration files and users.
    - **healthcheck**: Uses `pgrep` to check if the `asterisk` process is running.
    - **networks**: Assigns a static IP address to the container in `public_net`.
3. **oai-udr** (Unified Data Repository):
    - **container_name**: "oai-udr"
    - **image**: oaisoftwarealliance/oai-udr
    - ** volumes **: Mounts a configuration file `config.yaml`.
    - **environment**: Defines the time zone.
    - **depends_on**: Specifies dependencies on other containers (mysql, oai-nrf).
    - **networks**: Assigns a static IP address to the container in `public_net`.
4. **oai-udm** (Unified Data Management):
    - Similar to `oai-udr`, but depends on `oai-udr`.
5. **oai-ausf** (Authentication Server Function):
    - Similar to `oai-udm`, but depends on `oai-udm`.
6. **oai-nrf** (Network repository function):
    - Similar to `oai-udr`, but without additional dependencies.
7. **oai-amf** (Access and Mobility Management Function):
    - Similar to `oai-udr`, but depends on several services (`mysql`, `oai-nrf`, `oai-ausf`).
8. **oai-smf** (Session Management Function):
    - Similar to `oai-udr`, but depends on `oai-nrf` and `oai-amf`.
9. **oai-upf** (User plan function):
    - Similar to `oai-udr`, but with additional capabilities (`NET_ADMIN`, `SYS_ADMIN`) and is privileged.
    - Depends on `oai-nrf` and `oai-smf`.
10. **oai-ext-dn** (External Data Network):
    - **privileged**: true, indicates that the container has high privileges.
    - **init**: true, ensures that the init system is used.
    - **container_name**: oai-ext-dn
    - **image**: oaisoftwarealliance/trf-gen-cn5g
    - **entrypoint**: Adds an IP route and keeps the container running.
    - **healthcheck**: Checks if the IP route is configured correctly.
    - **networks**: Assigns a static IP address to the container in `public_net`.
11. **public_net**: Defines a bridge network called `oai-cn5g-public-net` with a specified subnet (`192.168.70.128/26`).


```bash
wget -O ~/oai-cn5g.zip https://gitlab.eurecom.fr/oai/openairinterface5g/-/archive/develop/openairinterface5g-develop.zip?path=doc/tutorial_resources/oai-cn5g
unzip ~/oai-cn5g.zip
mv ~/openairinterface5g-develop-doc-tutorial_resources-oai-cn5g/doc/tutorial_resources/oai-cn5g ~/oai-cn5g
rm -r ~/openairinterface5g-develop-doc-tutorial_resources-oai-cn5g ~/oai-cn5g.zip
```

#### Starting services:


```bash
cd ~/oai-cn5g
docker compose up -d
```

### 2. Full-Stack Implementation

#### 0. Minimum requirements:

> 4GB of memory, 8 processors, 20GB of disk - [Ubuntu 22.04 LTS](https://releases.ubuntu.com/22.04/ubuntu-22.04.4-desktop-amd64.iso). Implementation of AMF, SMF, UPF = Core. gNB and EU.
>


#### 1. Installation Prerequisites:

```bash
git clone https://gitlab.eurecom.fr/oai/openairinterface5g.git
```

 - *Docker Install - see last tutorial*

#### 2. Pull the different Images:


This step is optional, as we *up* the different containers they will fetch the corresponding images. Even so, we do:


```bash
$ docker pull mysql:8.0
$ docker pull oaisoftwarealliance/oai-amf:v2.0.0
$ docker pull oaisoftwarealliance/oai-smf:v2.0.0
$ docker pull oaisoftwarealliance/oai-upf:v2.0.0
$ docker pull oaisoftwarealliance/trf-gen-cn5g:focal

$ docker pull oaisoftwarealliance/oai-gnb:develop
$ docker pull oaisoftwarealliance/oai-nr-ue:develop
```

**The definition of each container can be found below:**

- **`mysql:8.0`**
  - It is used to store persistent 5G network data, such as subscriber information and network configuration.
- **`oaisoftwarealliance/oai-amf:v2.0.0`**
  - Access and Mobility Management Function is responsible for managing connections and mobility. This image is used to start the AMF service, which manages the connection of mobile devices to the network and coordinates mobility between different radio cells.
- **`oaisoftwarealliance/oai-smf:v2.0.0`**
  - Session Management Function is responsible for managing sessions and routing packets in the 5G network. This image is used to start the SMF service, which manages data sessions, including creating, modifying, and deleting data sessions.
- **`oaisoftwarealliance/oai-upf:v2.0.0`**
  - User Plane Function is responsible for routing user data on the 5G network. This image is used to start the UPF service, which handles user data traffic, forwarding packets between the radio network and the external network.
- **`oaissoftwarealliance/trf-gen-cn5g:focal`**
  - Contains a traffic generation tool. It is used to simulate user data traffic and test the capacity and performance of the implemented 5G network.
- **`oaisoftwarealliance/oai-gnb:develop`**
  - This image is used to start the gNB service, which implements the 5G radio network base station, managing communication between mobile devices and the core.
- **`oaisoftwarealliance/oai-nr-ue:develop`**
  - This image is used to launch a 5G user device simulator, which simulates a mobile device connecting and communicating with the 5G network.

At the end we can confirm that all containers are running with `docker-compose ps -a`.

#### 3. Deployment Scheme


<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/image-1.png" alt="flexric" width="700">

- **OAI-NR-UE**
  - **Function:** User equipment simulator (UE).
- **OAI-gNB (rfsim)**
  - **Function:** 5G base station simulator (gNB).
- **MySQL Server**
  - **Function:** Database that stores information about users and network configuration.
  - **Connection:** Interacts with OAI-AMF and other components to provide configuration and authentication data.
- **OAI-AMF**
  - **Function:** Access and Mobility Management Function.
  - **Connection:** Connects to MySQL Server, OAI-gNB and OAI-SMF
- **OAI-SMF**
  - **Function:** Session Management Function.
  - **Connection:** Connects to OAI-AMF, OAI-UPF and OAI-NRF.
- **OAI-UPF (OAI-SPGWU)**
  - **Function:** User Plan Function.
  - **Connection:** Connects to OAI-SMF and OAI-EXT-DN to provide internet access.
- **OAI-NRF**
  - **Function:** Network Function Registration Function.
  - **Connection:** Registers other network functions, including AMF and SMF, and provides service discovery.
- **OAI-EXT-DN**
  - **Function:** External Data Network that provides internet connectivity.
  - **Connection:** Connects to the OAI-UPF to forward users' data traffic to the internet.

**💡 In the case of using the *monolithic mode* all gNB functions are integrated into a single entity - that is, the control unit and distributed unit are contained in a single component.**

The folder where we run the containers from now on is important.

#### 2.1. 5G Core Deployment:

```bash
cd ci-scripts/yaml_files/5g_rfsimulator
docker-compose up -d mysql oai-amf oai-smf oai-upf oai-ext-dn
```

By doing this, we are also creating virtual networks that allow communication between different containers. If we do `ifconfig`, we can see that we have two networks - **rfsim5g-traffic & rfsim5g-public:** virtual public network used by containers, and the network used by containers to manage data traffic - this is between the core components for example.

#### 2.2. gNB deployment:

**💡 Essentially we are using the **RF Simulator mode here,** this because the radio frequencies, signals and radio channel conditions are being simulated instead of using the same radio hardware (*solves the problem you had of not having the physical equipment .*)**


```bash
docker-compose up -d oai-gnb
```

To check if the gNB connected to the AMF:

```bash
docker logs rfsim5g-oai-amf
```

#### 2.3. Implementation of the NR-UE

```bash
docker-compose up -d oai-nr-ue
```

When performing this deployment, we should check whether the UE is connected:


```bash
docker exec -it rfsim5g-oai-nr-ue /bin/bash
root@bb4d400a832d:/opt/oai-nr-ue# ifconfig

# in the output there must be an interface such as:
oaitun_ue1
```


The `oaitun_ue1` interface is an end-to-end tunnel that goes from the UE to the core network that is in another container.

#### 2.4. Implementation of the Second NR-UE

In the tutorial it is requested that a second entity, or a new UE, be created. In our case, all entities were already created in the `docker-compose.yaml` file. So we just need to do:

```bash
docker-compose up -d oai-nr-ue2

# and check again if you are connected to the core:
docker exec -it rfsim5g-oai-nr-ue2 /bin/bash
root@bb4d400a832d:/opt/oai-nr-ue# ifconfig
```

#### 3.1. Internet connectivity:

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/image-2.png" alt="flexric" width="700">


**💡 What we essentially want is to check if our UE can reach the internet through our core network, all through containers.**


```
$ docker exec -it rfsim5g-oai-nr-ue /bin/bash
root@bb4d400a832d:/opt/oai-nr-ue# ping -I oaitun_ue1 -c 10 www.google.com
```

Since this doesn't work, it indicates that I have to modify the DNS values ​​in docker-compose. I couldn't find which values ​​he refers to. For more information about this problem, see the [problems with the implementation.](#problems-with-the-implementations) section.

However, alternatively when using:

```
$ docker exec -it rfsim5g-oai-nr-ue /bin/bash
root@bb4d400a832d# ping -I oaitun_ue1 -c 2 192.168.72.135
```

I was able to run without any problems.

**💡 This test is between the UE and an element outside the core. This proves that we can have communication between the elements of the network.**

#### 3.2. Tests with the iperf server:

*We have to do this test on two different terminals*!

**To connect the iperf server inside the UE container:**

```
docker exec -it rfsim5g-oai-nr-ue /bin/bash
root@bb4d400a832d:/opt/oai-nr-ue# iperf -B 12.1.1.2 -u -i 1 -s
```

**To connect the iperf client inside the ext-dn container:**

```
docker exec -it rfsim5g-oai-ext-dn /bin/bash
root@f239e31a0bd0:/# iperf -c 12.1.1.2 -u -i 1 -t 20 -b 500K
```

With this test, we used `iperf` to prove that there is indeed a data flow coming from the external network to the UE device, in addition to that we were also able to communicate with a second UE, performing a simple ping.

### 3. Full Stack w/FlexRIC:

[Inserir]

#### Additional notes:

- We have to first ensure that the UE is recognized in our main network, especially in the database and AMF.
- The operator key, which identifies the AMF, must match the OPC that is in the UE.
- The identification values ​​for each “sim card” are found in: `~/openairinterface5g/ci-scripts/conf_files$ vim nrue.uicc.conf.`
  - IMSI: sim identifier
  - Key
  - OPC.
  - DNN: network name
  - NSSAI_SST - type of service slide the UE should use
  > These values ​​should appear in the sql database, after we do docker-compose.

In docker-compose.yaml, we can configure these parameters with the following directives, being the volumes parameter, where the file with the UICC configuration (the sim card) is contained.

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/image-3.png" alt="flexric" width="700">

## **Problems with Implementation**

First of all, it is recommended to download the images, especially `gnb` and `ue` directly to the latest tag instead of using the `development` tag.

**Problem Definition #1:** After executing the `docker-compose up gnb` command, while in XenOrchestra, the following error occurs:

```bash
===================================
/proc/sys/kernel/core_pattern=|/usr/share/apport/apport -p%p -s%s -c%c -d%d -P%P -u%u -g%g -- %E
No configuration file found: please mount to /opt/oai-gnb/etc/gnb.conf
[INFO tini (1)] Spawned child process '/opt/oai-gnb/bin/entrypoint.sh' with pid '7'
[INFO tini (1)] Main child exited normally (with status '255')
```
Essentially it states that the `gnb.conf` configuration file is not being found/mounted for the corresponding container as desired.

### Resolution:

Essentially it said that the gnb.conf configuration file is not being found/mounted to the container as it should be

Resolution:

- Shut down the container

 ```bash
 docker-compose down oai-gnb
 ```

- Use the previously mentioned gnb image: instead of `develop`
- Give docker permissions to be able to read the file (optional and not tested) through `chmod`
- change the format of `.yaml` file inside docker-compose.yaml in gnb section to .conf instead of .yaml extension in both files.
- Reconnect the container.
- Check the logs:

 ```bash
 docker logs oai-gnb
 ```

- Additionally, check the `amf` *logs* to ensure that **enodeb** is already connected.

***

**Problem Definition #2:** DNS cannot resolve addresses over the interface created by the OAI 5G deployment. Other than that, it works as expected. Despite this, it is possible to connect to digital interfaces and different networks, as evidenced in the tests mentioned above.

### Attempt #1:

These were the steps followed to try to resolve or diagnose the problem:

- Check if the problem could be with DHCP, the virtual machine (and not the docker instance):

 ```bash
 sudo apt install isc-dhcp-client
 sudo journalctl -u systemd-networkd | grep ens33
 sudo journalctl -u systemd-networkd
 sudo systemctl restart systemd-networkd
 sudo nano /etc/netplan/01-network-manager-all.yaml

 network:
 version: 2
 renderer: networkd
 Ethernet:
 ens33:
 dhcp4: yes

 sudo netplan apply
 sudo dhclient -v ens33

 # essentially we force dhcp
 # from the client making a DHCP request to obtain
 # an IP address with new DNS information
 ```

 Docker-compose was run again but without resolution.

- Check the `resolv.conf` and `named.conf` file to check the DNS servers the instances are created with - the file is automatically generated by docker-compose and cannot be edited.
- Trying to insert options into docker-compose, as the documentation suggests - proved impossible as there is no information on which parameters we should insert, and in which components of docker-compose.
- Try running other simulations - the problem does not exist as they do not mention attempts to communicate with external devices.
- Force recording a known DNS server in the `resolv.conf` file via `echo >` - also without success.
- Try to run the simulation with a different version of Ubuntu - the rest of the components do not run


### Attempt #2:

***


- docker-compose.yaml, in the `ue` section, put the following, and restart the container.

```bash
dns:
  - 8.8.8.8
```
- Despite this, we continue to have connectivity with `ext-dn`.

- Make the following change:

```bash
oai-smf:
  container_name: "rfsim5g-oai-smf"
  image: oaisoftwarealliance/oai-smf:v2.0.0
  environment:
  - TZ=Europe/Paris
  volumes:
  - ./mini_nonrf_config.yaml:/openair-smf/etc/config.yaml depends_on:
  - hi-amf
  networks:
  public_net:
  ipv4_address: 192.168.71.133

#VERSUS

oai-smf:
 container_name: "rfsim5g-oai-smf"
 image: oaisoftwarealliance/oai-smf:v2.0.0
 environment:
 - TZ=Europe/Paris
 - DEFAULT_DNS_IPV4_ADDRESS=172.21.3.100
 volumes:
 - ./mini_nonrf_config.yaml:/openair-smf/etc/config.yaml depends_on:
 - hi-amf
 networks:
 public_net:
 ipv4_address: 192.168.71.133
```

- Even so, we don't have a positive result.

- Go directly to `mini_nonrf_config.yaml` - smf volume configuration file. Change one of the DNS values, do `docker-compose down && up` to restart. It didn't work.

- Do `iptables -L` to see the host's routing rules. Insert the following rule:

```bash
iptables -A FORWARD -p icmp --icmp-type echo-request -j ACCEPT
```
- Additionally check `tail -f /var/log/ufw.log` to check if there was any blocking. If applicable, do `ufw disable`. There is no longer any blocking but the ping still does not work.

- `ip route` inside the `ue` container. Enable packet forwarding via ` sudo sysctl -w net.ipv4.ip_forward=1`. Configure NAT `sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE`.

- Still without positive results.

### Attempt #3 - Fixed:

***
<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/problems/image.2.png" alt="flexric" width="500">

Let's look at the architecture, but more specifically all of the connections.

- `NR UE`: 12.1.1.1
- `UPF`: 12.1.1.2
    - 71.134 - *incoming* form demo_private.
    - 72.134  - *connection* to  SGI e EXT-DN

Let's check the pings:

-  12.1.1.1 → 12.1.1.2 **Works**

- From 12.1.1.1 → 192.168.72.134 **Works**

Then: 

- Ping *from* `NR-UE` → `EXT_DN` **Works**

But: 

- Ping *from* `NR-UE` → `Internet` **Does not Work**

The `UPF` has **3** interfaces:

- **ETH0**: connection to `demo_private`.
- **ETH1**: connection to `demo_public` → *outwards* and `extdn`
- **TUN0**: connection com o `UE`

**💡According to the `UPF` container: all traffic that does not have a defined route is being sent by the `gw` `X.X71.129`, through the `eth0` interface.**

If `UE` sends a ping to `google.com`: 

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/problems/image-3.png" alt="flexric" width="500">

`UPF` gets:

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/problems/image-4.png" alt="flexric" width="500">


In `ETH0` we can also see this: 

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/problems/image-5.png" alt="flexric" width="500">


In `ETH1` we get:

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/problems/image.png" alt="flexric" width="500">


**We don't see any traffic come trough...***

With this said, insert the following commands:


```bash
ip route del default via 192.168.71.129 dev eth0
ip route add 12.1.1.0/24 via 192.168.72.134 dev eth1
```

Fazer masquerade aos pacotes que vêm do UE, com destino ao ext-dn: 
Masquerande incoming packets from the `UE` with destiny to `ext-dn`: 

```bash
sudo iptables -t nat -A POSTROUTING -s 12.1.1.0/24 -o eth1 -j MASQUERADE
```

Let's add the route, in the `UPF`, so tht everytime traffic not specified in the bellow networks get out by *default behaviour* in the `X.X.72.135`, which leads to `ext-dn`, through the correct interface:

```bash
ip route add default via 192.168.72.135 dev eth1
```