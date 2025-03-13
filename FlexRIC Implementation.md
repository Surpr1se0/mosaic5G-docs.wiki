# Intro

In this wiki page we will install the **FlexRIC** component following different architectures and methodologies. This process encompasses the installation of pre-requisites/dependencies, cloning the repository, code compilation and initial configuration of the system in different methodologies. 

Useful links used in the making of these tutorials:
- [Official Docs for FlexRIC](https://gitlab.eurecom.fr/mosaic5g/flexric/-/blob/dev/README.md#21-test-with-emulators)
- [FlexRIC Integration](https://gitlab.eurecom.fr/oai/openairinterface5g/-/blob/develop/openair2/E2AP/README.md)
- [docker-compose for FlexRIC](https://gitlab.eurecom.fr/oai/openairinterface5g/-/blob/develop/ci-scripts/yaml_files/5g_rfsimulator/docker-compose.yaml)
- [docker-compose for 5G full-stack architecture](https://gitlab.eurecom.fr/oai/openairinterface5g/-/blob/develop/ci-scripts/yaml_files/5g_rfsimulator_flexric/docker-compose.yml)
- [Configuration Files for gNB](https://gitlab.eurecom.fr/oai/openairinterface5g/-/blob/develop/ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.flexric.conf)
- [Non-Official Tutorial](https://hackmd.io/@RaffieWinata/SyrHDsL1C?utm_source=preview-mode&utm_medium=rec)

# FlexRIC Service Implementation

## Pre-Requisites
As per stated in the official **FlexRic** documentation, the pre-requisites are:

- Portainer should be used, not mandatory but highly recommended. Refer to Portainer Implementation in this [wiki page](./Portainer%20Implementation.md).
- Cmake: at least `v3.22`

- SWIG: at least `v4.1`
- gcc: `gcc-10, 12, 13` 
    - > `gcc-10` is not supported

To install these run the following commands. We will start with **gcc**:

```bash
sudo apt update
sudo apt upgrade

sudo apt install build-essential

# This will probably install version 11 - not supported
gcc --version

sudo apt install software-properties-common

# Update the repository
sudo add-apt-repository ppa:ubuntu-toolchain-r/test

sudo apt update

sudo apt install gcc-12 g++-12 

# Let's make the priority of gcc-12 higher. Same applies to gcc-13
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-12 12 --slave /usr/bin/g++ g++ /usr/bin/g++-12

sudo update-alternatives --config gcc

sudo apt install libmpfr-dev libgmp3-dev libmpc-dev -y

# Check if correct version is gcc-12
gcc --version
```

For the **SWIG** installation we use: 

```bash
# Git-clone the repository
git clone https://github.com/swig/swig.git

# We will need these tools in order to compile SWIG
sudo apt install automake libpcre2-dev bison ibsctp-dev python3 cmake-curses-gui libpcre2-dev python3-dev
 
cd swig/

git checkout release-4.1

./autogen.sh

./configure --prefix=/usr/

sudo make install
```

With all of our dependencies installed we finally can **reboot** the system using `sudo reboot` and move on the FlexRIC installation.

## Installation
```bash
# Install remaining dependencies
sudo apt install python3-dev python3-pip

# Git-clone the project from original sources
git clone https://gitlab.eurecom.fr/mosaic5g/flexric.git 

cd flexric

git checkout release-2.0.0

# if the previously mentioned dependencies are installed this should run without problems. This process can take several minutes
mkdir build && cd build && cmake .. && make -j8 

# This should install all of the services models in the host
sudo make install
```

By default, the SMs are installed in `usr/local/lib/flexric`. The configuration file is located in `usr/local/etc/flexric`. Before testing anything, make sure you are using the correct **IP address** in the **configuration file**. 

```bash 
cd usr/local/etc/flexric

vim flexric.conf
```

Inside the file: 
```bash
[NEAR-RIC]
NEAR_RIC_IP = 127.0.0.1

[XAPP]
DB_DIR = /tmp/
```

In order to test the FlexRIC some scripts are provided by OpenAirInterface. You can run them, using different terminals, and checking the output. 

```bash
./build/examples/ric/nearRT-RIC

./build/examples/emulator/agent/emu_agent_gnb

./build/examples/xApp/c/monitor/xapp_kpm_moni

# Test all of the compiled binaries and files
ctest -j8 --output-on-failure
```

Description of the scripts:

| **Command**                          | **Component**              | **Function**                                                                                  | **Description**                                                                                                       |
|--------------------------------------|-----------------------------|--------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| `./build/examples/ric/nearRT-RIC`    | near-RT RIC                 | Near real-time controller for the RAN                                                     | Manages real-time functions in the network, communicating with E2 Agents and xApps in order to retrieve data e apply policies.       |
| `./build/examples/emulator/agent/emu_agent_gnb` | Agent Emulator (gNB)    | Simulates the behavior of a gNB                                                 | Represents a 5G BS, communicating with the near-RT RIC for testing and development without physical hardware.     |
| `./build/examples/xApp/c/monitor/xapp_kpm_moni` | xApp (KPM Monitor)          | Retrieves and analyzes key performance metrics (KPMs)          | Interacts with the near-RT RIC in order to process metrics sent by the agents, monitoring the performance in the network.     |


Different scripts are used for the different xAPPs, also containing different measurements: 
```bash
# start the KPM monitor xApp
./build/examples/xApp/c/monitor/xapp_kpm_moni

#start the RC monitor xApp - aperiodic subscription for "UE RRC State Change"
./build/examples/xApp/c/monitor/xapp_rc_moni

#start the RC control xApp - RAN control function "QoS flow mapping configuration" (e.g. creating a new DRB)

./build/examples/xApp/c/kpm_rc/xapp_kpm_rc

#start the (MAC + RLC + PDCP + GTP) monitor xApp
./build/examples/xApp/c/monitor/xapp_gtp_mac_rlc_pdcp_moni
```

# FlexRIC container

The FlexRIC Dockerfile is located in `/home/admin/oai/flex-ric/test/docker/ubuntu22`. After selecting this folder, run: 

```bash
docker build -t flexric:latest .

docker run --rm -it --name flexric --network rfsim5g-oai-public-net flexric:latest /bin/bash
```

When inside the container, some aditional steps must be made:

```bash
# change the config, with your prefered IP
vim /usr/local/etc/flexric/flexric.conf

# Run the RIC, as previously stated 
./build/examples/ric/nearRT-RIC

# Don't forget to run some SMs in order to see the FlexRIC in action
```

# Docker-Compose Deployment

For the deployment using a `docker-compose` file, we use the provided one, located in `cd openairinterface5g/ci-scripts/yaml_files/5g_rfsimulator_flexric/`.

This docker file implements 3 elements: `flexric`, `oai-gnb`, and a `oai-nr-ue`: 

In order to run the file use:

```bash
docker-compose up
```

Errors related to the creation of `rf5gsim-public-net` docker-network can ocurr. With some minor changes to the file, the docker runs:

```yaml
networks:
    public_net:
        driver: bridge
        name: oai-cn5g-public-net
        ipam:
            config:
                - subnet: 192.168.70.128/26
        driver_opts:
            com.docker-network.bridge.name: "rfsim5g-public"
```

The different containers will begin to startup. In order to run the different xApps tests one can use: 

```bash
docker exec -it flexric /bin/bash
```

To run the different executables inside the container, as we did previously, in [this step](FlexRAN-&-FlexRIC.md#build-the-flexric-container).