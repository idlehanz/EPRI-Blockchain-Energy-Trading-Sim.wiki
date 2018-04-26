# Cluster setup
This document is specific to our testing environment and might need to be adapted.

## Installation

-   Install Raspbian
-   Enable ssh
    -   Can be done by putting a file named 'ssh' in the boot partition
-   Expand partition
-   Change password
-   Copy SSH keys

## Provisioning

-   Set up Ansible inventory
-   Run Ansible playbook setup.yml to provision
-   Set things in 'vars.yml'.
-   Run playbook cluster.yml

# Ethereum setup notes

## Build images

### Registry

This needs documenting.

### Geth

Image needs to be built on ARM.

This is simple:

    git clone https://github.com/ethereum/go-ethereum.git
    cd go-ethereum
    git checkout release/1.8
    docker build -t geth-arm .

For alltools:

    docker build -t geth-arm-alltools -f Dockerfile.alltools .

## Set up images

### Set up local registry

After the registry image is built (as registry-arm):

    docker run -d -p 192.168.15.1:5000:5000 --restart=always --name registry registry-arm

### Push images

Assuming private registry is at 192.168.15.1:5000.
Main:

    docker tag geth-arm 192.168.15.1:5000/armbuilds/client
    docker push 192.168.15.1:5000/armbuilds/client

Alltools:

    docker tag geth-arm 192.168.15.1:5000/armbuilds/client-all
    docker push 192.168.15.1:5000/armbuilds/client-all

## Adding swarm configs

### Genesis block

This is just a file

    docker config create genesis_block ./genesis.json

### Bootnode

Run boot.sh, get boot.url and boot.key.
Use these for configs bootnode\_url and bootnode\_key, respectively.

    boot.sh
    docker config create bootnode_url ./boot.url
    docker config create bootnode_key ./boot.key

## Deploy stack

    docker stack deploy -c ./simnet.yml simnet

