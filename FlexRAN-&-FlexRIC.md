# FlexRIC

The FlexRIC is a component of the OpenAirInterface project → with the objective of providing an ecosystem of open source 4G/5G service platforms, towards Open RAN and Open CN: openness and interoperability between equipment from different vendors.

FlexRIC follows the Mosaic5G design principles to be multi-RAT, multi-vendor and multi-service.


💡 Flexible RIC (RAN Inteligent controller) and E2 Agent SDK


<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/image-4.png" alt="flexric" width="700">

The RIC is a central component in the O-RAN architecture. It is designed to bring flexibility to the control of the Radio Access Network (RAN). So flexRIC is designed in such a way that developers and network operators can create custom software-defined RAN controllers.

The E2 Agent SDK is a Software Development Kit designed to facilitate the development of agents that use the E2 interface in the O-RAN architecture: 

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/image-5.png" alt="flexric" width="700">


💡 E2 Interface: standard connection that enables comms between the RIC and the RAN hardware (gNodeB’s or eNodeB).


**Also, the RIC uses this E2 interface to monitor and control the RAN in real-time.**

Additionally we have the FlexCN, a separate component but with the same principles: SD-CN controller.

### Metrics and Features:

Features by component and per service model: 

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/image-6.png" alt="flexric" width="700">

- KPM (Key Performance Metric): This metric refers to key performance parameters measured in cellular networks, such as throughput, latency, or packet loss.
- RC (Radio Controller): The software component responsible for managing radio resources in the network, including frequency spectrum allocation and transmission power.
- RLC (Radio Link Control): A protocol in the radio control layer that is responsible for organizing reliable data transmission between base stations (BS) and user devices (UE).
- PDCP (Packet Data Convergence Protocol): A protocol in the packet datagram protocol layer responsible for data compression and decompression, as well as providing security functions in mobile networks.
- MAC (Medium Access Control): A protocol in the medium access control layer that regulates access to physical channels in cellular networks, including time and frequency allocation.
- SLICE: This term refers to the concept of network slicing in 5G networks, where the network infrastructure can be divided into virtual chunks that can be organized independently to support different types of services with different qualities.
- TC (Traffic Classifier): A component used to classify network traffic based on certain types or characteristics, such as application or service type.
- GTP (GPRS Tunneling Protocol): A protocol used to transmit data packet traffic between nodes in a mobile network, such as between gateway nodes and base nodes.

**These are some of the RAN monitoring service models (examples):** 

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/image-7.png" alt="flexric" width="700">

*Also, FlexRIC from a memory and storage stanpoint:*

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/image-8.png" alt="flexric" width="400">

- Fine-grained monitoring (thanks to advanced service models)
- Slicing control, traffic control, mobility control
- Network store
- Realtime down to sub ms
- Extendable and plug-and-play service models
- Command line interface application
- Built using C/C++ and Python with support for x64 Linux Systems

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/image-9.png" alt="flexric" width="400">

# FlexRAN (SD-RAN):

As we already know, SDN or Software Defined Networking is one of the key technologies in 5G and evolving mobile networks. These SDN principals are normally accompanied by: 

- Separation of control plane and data plane via a well defined API
- Support for real-time control (essential to many RAN operations)
- Easily implement new control functions
- Dynamically adapt the control scheme to the network requirements

💡 Essentially, what we look forward is a platform that can perform all these operations

The **FlexRAN** platform , from the Mosaic5G platform is made up of two main components: FlexRAN Control Plane & FlexRAN Agent API. 

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/image-10.png" alt="flexric" width="400">

The FlexRAN control is composed by a **Master Controller** connected to a number of **FlexRAN Agents -** one connected to each eNodeB. The FlexRAN Agent API acts as a southbound API → interface that connects and communicates with components that are lower in the hierarchy. 

*Note: the Master Controller can also be denominated as Real-Time Controller?*

For the communication between the master controller and the agents we have the FlexRAN Protocol.

> *In one direction, the agent sends relevant messages to the master with eNodeB statistics, configurations and events, while in the other direction the master can issue appropriate control commands that define the operation of the agents.*
> 

On top we have a northbound API which allows RAN Apps to control and modify the state of underlying components such as eNodeBs and UEs based on **statistics and events gathered from the eNodeBs in the FlexRAN control plane.** 

**Flow of operations:** 

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/image-11.png" alt="flexric" width="700">

- **FlexRAN Agent**: This component collects statistics and notifications (protocol messages) from the underlying network or RAN. These messages contain essential data about the network's current state.
- **RIB Updater**: The FlexRAN Agent sends the collected stats and notifications to the RIB Updater. The RIB Updater processes these inputs and generates the necessary updates for the RIB.
- **RIB (Routing Information Base)**: The RIB stores the current state and configuration of the network. The RIB Updater makes RIB update calls to modify the RIB's content based on the latest data from the FlexRAN Agent.
- **Events Notification Service**: This service monitors the RIB and responds to any changes or queries made by applications. It is responsible for notifying applications about significant events or changes in the RIB.
- **Application**: The application queries the RIB to get the current state or configuration of the network. It relies on the Events Notification Service to stay updated on any changes to the RIB that might affect its operation.

RAN control applications can be developed both on the top of the RAN runtime and RTC SDK allowing to monitor, control and coordinate the state of RAN infrastructure. Such applications could vary from soft real-time application including monitoring that obtain statistics reporting to more sophisticated distributed applications that modify the state of the RAN in real-time (e.g. MAC scheduler). All the produced RAN data and APIs are open to be consumed by 3rd parties.

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/image-12.png" alt="flexric" width="400">

- Plug & Play control apps
    - SDK for App-to-App and App-to-RAN
- FlexRAN Master Controller
    - Top level controller/orchestrator
    - eNB/UE state and resources
- FlexRAN Runtime
    - Abstraction and programmability of network functions
    - Extendable RAN APIs
    - Virtualized resources and states
    - Local controller
    - Support for heterogeneous deployments
- FlexRAN Protocol
    - Statistics
    - Configurations
    - Commands
    - Event Trigger
    - Control delegation

### Metrics and Features:

- Control and data plane separation
- Centralized & real-time control: control plane is centralized which simplifies coordination among BS
- Virtualized Control Functions
- Control Delegation & policy reconfiguration: dynamic delegation of control functions and real time reconfiguration of their behavior - also can be implemented using non real time configurations and operations
- User Equipment (UE) Transparency: full transparency to the user equipment ensuring compatibility
- Support of RAN, Content and Device/Provider optimization use cases
- Built using C++ with support for x64 Linux Systems (Master Controller); C for the agent.

**Protocol API:** 

<img src="https://github.com/Surpr1se0/mosaic5G-docs/blob/main/img/image-13.png" alt="flexric" width="700">


# FlexRIC Implementation

In this portion of the wiki page we will install the **FlexRIC** component. This process encompasses the installation of pre-requisites/dependencies, cloning the repository, code compilation and initial configuration of the system in different 
methodologies. 

Useful links used in the making of this tutorial:
- [Official Docs for FlexRIC](https://gitlab.eurecom.fr/mosaic5g/flexric/-/blob/dev/README.md#21-test-with-emulators)
- [FlexRIC Integration](https://gitlab.eurecom.fr/oai/openairinterface5g/-/blob/develop/openair2/E2AP/README.md)
- [docker-compose for FlexRIC](https://gitlab.eurecom.fr/oai/openairinterface5g/-/blob/develop/ci-scripts/yaml_files/5g_rfsimulator/docker-compose.yaml)
- [docker-compose for 5G full-stack architecture](https://gitlab.eurecom.fr/oai/openairinterface5g/-/blob/develop/ci-scripts/yaml_files/5g_rfsimulator_flexric/docker-compose.yml)
- [Configuration Files for gNB](https://gitlab.eurecom.fr/oai/openairinterface5g/-/blob/develop/ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.flexric.conf)
- [Non-Official Tutorial](https://hackmd.io/@RaffieWinata/SyrHDsL1C?utm_source=preview-mode&utm_medium=rec)

## Pre-requisites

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

## FlexRIC Implementation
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

By default the SMs are installed in `usr/local/lib/flexric`. The configuration file is located in `usr/local/etc/flexric`. Before testing anything, make sure you are using the correct **IP address** in the **configuration file**. 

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

## Integration with the oai-gNB

Even though the OpenAirInterface framework provides a `docker-compose.yml` file responsible for the implementation with a gNB, in a first instance it is better to compile our own gNB and run it together with the just now created FlexRIC. *This approach will be tested later on.*

Firstly, in order to place both of the gNB and flex-ric containers communicating let's create a virtual network: 

```bash
# By default it will be a bridge network
docker network create rfsim5g-oai-public-net
```

> We don't have the need to assign a IP subnet to it.

With this made we can use `docker network ls` in order to confirm if the network is created. To remove it we use `docker network rm rfsim5g-oai-public-net`.


Let's `git-clone` the original repository for the gNB. 
```bash
git clone https://gitlab.eurecom.fr/oai/openairinterface5g.git
cd openairinterface5g

# to compile the project we use:
cd cmake_targets/

./build_oai -I -w SIMU --gNB --build-e2 --ninja

# This process can take a long time, so don't panic and Ctrl+c out of the running script.
```
| **Parameters**      | **Description**                                                                                           |
|---------------------|-------------------------------------------------------------------------------------------------------|
| `./build_oai`       | Main script to build the OpenAirInterface software.                                    |
| `-I`                | Starts the installation of the necessary dependencies before the build process.                |
| `-w SIMU`           | Specifies the build mode for the simulator (**SIMU**).                                          |
| `--gNB`             | Indicates that the component to be built is the **gNB** (gNodeB).          |
| `--build-e2`        | Activates the build with support to protocol **E2**, used for the communication with the E2 Agent|
| `--ninja`           | Uses the build with **Ninja**, a tool for the management of builds.         |

💡**The usage of the `e2` flag is major, since it will be responsible for creating an E2-Agent compatible gNB**.

After compiling the gNB we can start it. Don't forget to install some extra dependencies:

```bash
# in here we can see the gNB files
cd openairinterface5g/cmake_targets/ran_build/build/

# extra dependencies may be needed:
sudo apt-get install build-essential cmake ninja-build libpthread-stubs0-dev libconfig-dev libmnl-dev libsctp-dev iproute2 net-tools iputils-ping

# let's run the gNB (1!)
sudo ./nr-softmodem -O /home/admin/oai/openairinterface5g/ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.flexric.conf --rfsim -E
```

In **(1!)** we can see the different files used for the gNB startup: 
- `./nr-softmodem`
  - main binary file for the oai-gNB
- `-O /home/admin/oai/openairinterface5g/ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.flexric.conf`
  - the configuration file specified for the gNB. In our case it is similar to the ones used in the `docker-compose` approach mentioned in latter wiki pages, but with a small addition: 
  ```bash
  e2_agent = {
    near_ric_ip_addr = "192.168.70.150";
    #sm_dir = "/path/where/the/SMs/are/located/"
    sm_dir = "/usr/local/lib/flexric/"
  };
  ``` 
  With this addition, we specify the IP of the Flex-RIC, communicating via *E2AP* protocol. The sm_dir refers to the *Service Models* directory.

- `--rfsim`
  - Activates the radio simulator

- `-E`
  - Activates the E2AP extensions to integrate with a near-RT RIC



## Docker Images Deployment

In order to follow the same trend as the previous implementations, we will not be using the compiled method. In order to remain true to the docker methodology we will have to create a **custom image of gNB** and use the **available docker file available in the flex-ric project** folder to create these two images.

In order to do this, let's firstly create the **docker gnb images**.

### Build the gNB container

For better organization we will be creating some folders firstly:
```bash
mkdir oai && mkdir oai/oai-gnb
mkdir oai/bin && mkdir oai/etc && mkdir oai/flexric
```
Inside the `oai/oai-gnb` folder we create the dockerfile for oai-gnb using `vim`: 

```yml
# Install necessary dependencies
RUN apt-get update && apt-get install -y \
    libpthread-stubs0-dev \
    libconfig-dev \
    libmnl-dev \
    libsctp-dev \
    iproute2 \
    net-tools \
    iputils-ping \
    && apt-get clean

# Copy compiled binaries
COPY ./bin/nr-softmodem /opt/oai-gnb/bin/
COPY ./etc /opt/oai-gnb/etc/

# Copy the Service Models
COPY ./flexric /usr/local/lib/flexric

# Copy the library libparams_libconfig.so
COPY ./bin/libparams_libconfig.so /usr/local/lib/

# Copy the remaining libraries
COPY ./bin/ /usr/local/lib

# Update the LD_LIBRARY_PATH to include /usr/local/lib
ENV LD_LIBRARY_PATH="/usr/local/lib"
```

We have to copy some files that are necessary for the creation of the oai-gNB. To assure we use a gNB that is E2 compatible we can copy all of the files previously compiled. 

```bash
cp /home/admin/oai/openairinterface5g/cmake_targets/ran_build/build/* /home/admin/oai/oai-gnb/bin

cp -r /home/admin/oai/openairinterface5g/targets/ etc/

cp -r /usr/local/lib/flexric flexric/

mv /home/admin/oai/openairinterface5g/ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.flexric.conf /home/admin/oai/oai-gnb/etc/

cp gnb.sa.band78.106prb.rfsim.flexric.conf gnb.conf
```

> Some of these may be in different locations in your case.


This should be more or less the structure of the folder: 

```plaintext
.
├── bin/          
├── Dockerfile       
├── etc/            
├── flexric/         
    ├── src/         
    ├── include/     
    ├── examples/    
    └── lib/        
``` 

In order to build the docker container we use `sudo docker build -t oai-gnb:custom .` if you are inside the folder. To run the container use: 

```bash 
sudo docker run --rm -it --name oai-gnb \
  --network rfsim5g-oai-public-net \
  -v ~/oai/oai-gnb/etc/gnb.conf:/opt/oai-gnb/etc/gnb.conf \
  -v ~/oai/oai-gnb/flexric:/usr/local/lib/flexric \
  oai-gnb:custom \
  -O /opt/oai-gnb/etc/gnb.conf -E --rfsim
```

### Build the FlexRIC container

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
```

## Docker-Compose Deployment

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

To run the different executables inside the container, as we did previously, in [this step](#build-the-flexric-container). 