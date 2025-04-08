# Example: SONiC
This is a complete and detailed demonstration to apply `dind_maker` to build SONiC.

## What is SONiC?
Software for Open Networking in the Cloud (SONiC).  

By the [wiki](https://github.com/sonic-net/sonic/wiki) of SONiC:  
> SONiC is an open source project for network routers and switches.

To build SONiC, one can follow the [Building Guide](https://github.com/sonic-net/SONiC/wiki/Building-Guide) to build an [(ONIE)](https://github.com/opencomputeproject/onie) compatible network operating system (NOS) installer image for network switches.

## Why use SONiC as an example?
**Docker-in-Docker (DinD) is needed**  
During the process of building SONiC, many Docker images (and containers) will be created, containing the packages or modules required to build SONiC. This is a great example of building a Docker image for SONiC, which requires DinD. The outer Docker container sets up the necessary environment for building SONiC, while the inner Docker containers (automatically created by SONiC) handle the required packages and modules. We can easily achieve this with `dind_maker`.

**Large and complex enough**  
We use SONiC as an example to demonstrate that the DinD implemented by `dind_maker` can indeed be used to build projects as large and complex as SONiC.

## Step-by-step instruction
**Clone `dind_maker`**  
First we clone the `dind_maker`:  
```bash
~$ git clone https://github.com/luckykk273/dind_maker.git
```
In the folder `dind_maker/Example`, well-tested files are provided to build SONiC.

**Make some changes**  
Because it is recommended to build SONiC on Ubuntu 20.04:  
> A good choice of OS for building SONiC is currently Ubuntu 20.04.

We first change the base image to `ubuntu:20.04` in the Dockerfile:  
```Dockerfile
# Set the base image
FROM ubuntu:20.04
```

Beside some necessary packages, because `pip` and `jinja` are both needed; also, `wget` and `modprobe` will be used later, we should also install them:
```Dockerfile
RUN DEBIAN_FRONTEND=noninteractive apt-get install -y \
    curl \
    sudo \
    vim \
    make \
    apt-utils \
    python3-pip \
    wget \
    kmod

RUN pip3 install jinjanator
```

`overlay` module will be probed later, to suppress the fatal error, we have to mount `/lib/modules` when running the container:
```Makefile
docker_run:
    ...
    else \
        docker run $(RUN_MODE) \
            -v $(CURRENT_DIR):$(CURRENT_DIR) \
            -v $(DOCKER_SOCKET_FILE):$(DOCKER_SOCKET_FILE) \
            -v /lib/modules:/lib/modules \
    ...
```

After modifying the Dockerfile, now just follow the building guide to modify the entrypoint.sh:  
```bash
# Clone the code repository recursively.
git clone --recurse-submodules https://github.com/sonic-net/sonic-buildimage.git

cd sonic-buildimage

# Ensure the 'overlay' module is loaded on your development system
sudo modprobe overlay

# (Optional) Checkout a specific branch. By default, it uses master branch.
# For example, to checkout the branch 201911, use "git checkout 201911"
# git checkout [branch_name]

# Modify cache directory to prevent from permission denied error
sed -i 's|^SONIC_DPKG_CACHE_SOURCE ?= /var/cache/sonic/artifacts$|SONIC_DPKG_CACHE_SOURCE ?= $(shell pwd)/cache/sonic/artifacts|' "rules/config"

# Execute make init once after cloning the repo,
# or after fetching remote repo with submodule updates
make init

# Execute make configure once to configure ASIC
make configure PLATFORM=broadcom

# Build SONiC image with 4 jobs in parallel.
# Note: You can set this higher, but 4 is a good number for most cases
#       and is well-tested.
make SONIC_BUILD_JOBS=4 target/sonic-broadcom.bin
```

Because it is the SONiC project, change the `PROJECT_PREFIX` in Makefile to `sonic` for `dind_maker`:  
```Makefile
PROJECT_PREFIX ?= sonic
```

**Start to build**  
Now we can start a new daemon, create the image and run the container:
```bash
~/dind_maker$ cd Example
~/dind_maker/Example$ make docker_daemon_start
~/dind_maker/Example$ make docker_daemon_check
~/dind_maker/Example$ make docker_build
~/dind_maker/Example$ make docker_run
```

Of course one can just pass the argument when making the target instead of modifying the variable `PROJECT_PREFIX` in the Makefile. For example:  
```bash
~/dind_maker/Example$ make docker_daemon_start PROJECT_PREFIX=sonic
~/dind_maker/Example$ make docker_daemon_check PROJECT_PREFIX=sonic
~/dind_maker/Example$ make docker_build PROJECT_PREFIX=sonic
~/dind_maker/Example$ make docker_run PROJECT_PREFIX=sonic
```
But it is a little bit annoyed.

**At the end**  
After executing `make docker_run`, SONiC will be built successfully. We can clean all resources used in this build process:
```bash
~/dind_maker/Example/sonic-buildimage$ exit # we are now still in the container
~/dind_maker/Example$ make docker_remove_all
~/dind_maker/Example$ make docker_daemon_stop
~/dind_maker/Example$ make docker_daemon_check
```




