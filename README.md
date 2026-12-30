# Building a Secure 2-Tier Web Application

## Overview

In this lab, I built a classic IaaS architecture in Azure. I created a virtual network with two subnets: a public subnet for a web server and a private subnet for a database server. I then used a Network Security Group (NSG) to make sure the database server could only be reached from the web subnet, and I confirmed that the two servers could communicate.

**Skills demonstrated**

- Designing a virtual network with public and private subnets
- Deploying Linux virtual machines in specific subnets
- Keeping a server off the internet by giving it no public IP address
- Securing traffic between tiers with a Network Security Group rule
- Connecting to a private server by jumping through a public one

## Architecture

![Architecture diagram of the 2-tier application: the internet reaches vm-web-01 in the public subnet, which can reach vm-db-01 in the private subnet](architecture.svg)

| Component | Purpose |
|---|---|
| Resource group | Holds all of the lab resources |
| Virtual network (`vnet-lab02`) | Private network that connects the two servers |
| `snet-web` | Public subnet for the web server |
| `snet-db` | Private subnet for the database server |
| `vm-web-01` | Web server with a public IP address |
| `vm-db-01` | Database server with no public IP address |
| Network Security Group | Controls which traffic can reach `vm-db-01` |

## Resource Names

| Setting | Value |
|---|---|
| Resource group | `rg-lab02-auvy` |
| Region | East US |
| Virtual network | `vnet-lab02` (`10.0.0.0/16`) |
| Public subnet | `snet-web` (`10.0.1.0/24`) |
| Private subnet | `snet-db` (`10.0.2.0/24`) |
| Web VM | `vm-web-01` |
| Database VM | `vm-db-01` |
| SSH key pair | `key-lab02` |

## Deployment Process

### 1. Built the network foundation

I created a virtual network named `vnet-lab02` in East US, in a new resource group named `rg-lab02-auvy`. I set the address space to `10.0.0.0/16` and added two subnets:

- **`snet-web`:** `10.0.1.0/24`
- **`snet-db`:** `10.0.2.0/24`

![The vnet-lab02 virtual network showing the snet-web and snet-db subnets](screenshots/vnet-subnets.png)

### 2. Deployed the web server

I created a virtual machine with these settings:

- **Resource group:** `rg-lab02-auvy`
- **Name:** `vm-web-01`
- **Region:** East US
- **Image:** Ubuntu Server 24.04 LTS
- **Size:** Standard_B1s
- **SSH key pair name:** `key-lab02` (I downloaded the private key `.pem` file)
- **Public inbound ports:** HTTP (80) and SSH (22)
- **Subnet:** `snet-web`
- **Public IP:** New (Standard)

![The vm-web-01 overview page showing it running in vnet-lab02/snet-web with a public IP](screenshots/vm-web-overview.png)

### 3. Deployed the database server

I created a second virtual machine with these settings:

- **Resource group:** `rg-lab02-auvy`
- **Name:** `vm-db-01`
- **Region:** East US
- **Image:** Ubuntu Server 24.04 LTS
- **Size:** Standard_B1s
- **SSH key pair name:** the existing `key-lab02`
- **Public inbound ports:** SSH (22)
- **Virtual network:** `vnet-lab02`
- **Subnet:** `snet-db`
- **Public IP:** None, so the server isn't reachable from the internet

![The vm-db-01 overview page showing it running in vnet-lab02/snet-db with no public IP](screenshots/vm-db-overview.png)

### 4. Validated connectivity

Because `vm-db-01` has no public IP, I couldn't connect to it from my own computer. Instead, I tested the connection from the web server:

1. In the Azure Portal, I found the private IP address of `vm-db-01`, which was `10.0.2.4`.
2. From my terminal, I connected to the web server over SSH using its public IP:

   ```bash
   ssh -i key-lab02.pem azureuser@<public-ip-of-vm-web-01>
   ```

3. From inside `vm-web-01`, I pinged the database server:

   ```bash
   ping 10.0.2.4
   ```

4. I received replies, which confirmed that the two servers can communicate inside the virtual network. I stopped the ping with `Ctrl + C`.

![Terminal inside vm-web-01 showing ping replies from 10.0.2.4 with 0% packet loss](screenshots/ping-test.png)

### 5. Configured the Network Security Group

On the Networking tab of `vm-db-01`, I opened its Network Security Group and added an inbound security rule to allow traffic from the web subnet:

| Setting | Value |
|---|---|
| Source | IP Addresses |
| Source IP addresses/CIDR ranges | `10.0.1.0/24` (the `snet-web` range) |
| Source port ranges | `*` |
| Destination | Any |
| Service | Custom |
| Destination port ranges | `*` |
| Action | Allow |
| Priority | `100` |
| Name | `Allow-Web-Subnet` |

`vm-db-01` has no public IP, so internet traffic couldn't reach it already. This rule explicitly allows traffic from the web subnet.

![The Allow-Web-Subnet inbound rule on vm-db-01-nsg](screenshots/nsg-rule.png)

## Common Issues

| Issue | Resolution |
|---|---|
| Ping fails | Both VMs must be in the same virtual network, and `vm-db-01` must be in the `snet-db` subnet |
| Can't SSH into `vm-db-01` from my computer | This is expected, since the server has no public IP. I'd have to connect to `vm-web-01` first and connect to the database server from there |
