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

## Clean Up
 
Delete the lab resources when you're finished so they don't keep generating charges. All of them are in one resource group, so you only need to delete that group.
  
1. In the Azure Portal, search for **Resource groups**.
2. Select `rg-lab02-auvy` and review the resource list to confirm it holds only lab resources.
3. Select **Delete resource group**.
4. Type `rg-lab02-auvy` to confirm, then select **Delete**.
5. When the deletion notification appears, refresh the **Resource groups** list and confirm the group is gone.
 
Or use the Azure CLI:
 
```bash
az group delete --name rg-lab02-auvy
az group exists --name rg-lab02-auvy   # returns false once deleted
```
 
Finally, delete the local copy of `key-lab02.pem` if you no longer need it. Never commit a private key to GitHub.
 
## Lessons Learned
 
- **No public IP is a strong first layer.** `vm-db-01` can't be reached directly from the internet because it has no public address.
- **An Allow rule doesn't block anything else.** Every NSG includes a default rule, `AllowVnetInBound` (priority 65000), that permits traffic from anywhere in the virtual network. My `Allow-Web-Subnet` rule documents the intended access, but limiting access to the web subnet also requires a Deny rule.
- **Rule order matters.** Azure checks rules from the lowest priority number to the highest and stops at the first match.

## Possible Improvements
 
### 1. Allow only the web subnet
 
Add this inbound rule to `vm-db-01-nsg`, keeping `Allow-Web-Subnet` at priority 100:
 
| Setting | Value |
|---|---|
| Source | Any |
| Source port ranges | `*` |
| Destination | Any |
| Destination port ranges | `*` |
| Protocol | Any |
| Action | Deny |
| Priority | `200` |
| Name | `Deny-All-Other-Inbound` |
 
To verify it, ping `10.0.2.4` from `vm-web-01` again. Then use **Network Watcher > IP flow verify** to test inbound TCP port 22 on `vm-db-01` from an address outside the web subnet, such as `10.0.3.4`. The result should be **Access denied**.
 
### 2. Restrict SSH on the web server
 
Change the source of the SSH (22) rule on `vm-web-01` from **Any** to your own public IP address. Leave HTTP (80) open for web visitors.
 
### 6. Automate the deployment
 
Define the environment in Terraform so it can be rebuilt and removed consistently.
 
