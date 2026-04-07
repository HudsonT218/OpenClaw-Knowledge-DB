# Azure Deployment

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/azure.md

---

## Overview

Set up an Azure Linux VM with the Azure CLI, apply Network Security Group (NSG) hardening, configure Azure Bastion for SSH access, and install OpenClaw.

**Key features:**
- VM with no public IP (secured behind Azure Bastion)
- NSG rules restricting SSH to Bastion subnet only
- ~20-30 minutes setup time

---

## Prerequisites

- Azure subscription with permission to create compute and network resources
- Azure CLI installed
- An SSH key pair

---

## Step 1: Sign in to Azure CLI

```bash
az login
az extension add -n ssh  # Required for Azure Bastion native SSH tunneling
```

## Step 2: Register resource providers (one-time)

```bash
az provider register --namespace Microsoft.Compute
az provider register --namespace Microsoft.Network

# Wait until both show "Registered"
az provider show --namespace Microsoft.Compute --query registrationState -o tsv
az provider show --namespace Microsoft.Network --query registrationState -o tsv
```

## Step 3: Set deployment variables

```bash
RG="rg-openclaw"
LOCATION="westus2"
VNET_NAME="vnet-openclaw"
VNET_PREFIX="10.40.0.0/16"
VM_SUBNET_NAME="snet-openclaw-vm"
VM_SUBNET_PREFIX="10.40.2.0/24"
BASTION_SUBNET_PREFIX="10.40.1.0/26"
NSG_NAME="nsg-openclaw-vm"
VM_NAME="vm-openclaw"
ADMIN_USERNAME="openclaw"
BASTION_NAME="bas-openclaw"
BASTION_PIP_NAME="pip-openclaw-bastion"
VM_SIZE="Standard_B2as_v2"
OS_DISK_SIZE_GB=64
```

Notes:
- Adjust names and CIDR ranges to fit your environment
- The Bastion subnet must be at least `/26`
- `Standard_B2as_v2`: start smaller and scale up if needed

List available VM sizes for your region:
```bash
az vm list-skus --location "${LOCATION}" --resource-type virtualMachines -o table
```

## Step 4: Select SSH key

```bash
SSH_PUB_KEY="$(cat ~/.ssh/id_ed25519.pub)"
# If you don't have one: ssh-keygen -t ed25519 -a 100 -f ~/.ssh/id_ed25519
```

## Step 5: Create the resource group

```bash
az group create -n "${RG}" -l "${LOCATION}"
```

## Step 6: Create the Network Security Group

```bash
az network nsg create -g "${RG}" -n "${NSG_NAME}" -l "${LOCATION}"

# Allow SSH from the Bastion subnet only
az network nsg rule create -g "${RG}" --nsg-name "${NSG_NAME}" \
  -n AllowSshFromBastionSubnet --priority 100 \
  --access Allow --direction Inbound --protocol Tcp \
  --source-address-prefixes "${BASTION_SUBNET_PREFIX}" \
  --destination-port-ranges 22

# Deny SSH from the public internet
az network nsg rule create -g "${RG}" --nsg-name "${NSG_NAME}" \
  -n DenyInternetSsh --priority 110 \
  --access Deny --direction Inbound --protocol Tcp \
  --source-address-prefixes Internet \
  --destination-port-ranges 22

# Deny SSH from other VNet sources
az network nsg rule create -g "${RG}" --nsg-name "${NSG_NAME}" \
  -n DenyVnetSsh --priority 120 \
  --access Deny --direction Inbound --protocol Tcp \
  --source-address-prefixes VirtualNetwork \
  --destination-port-ranges 22
```

Rules evaluate lowest priority first: Bastion allowed at 100, all other SSH blocked at 110/120.

## Step 7: Create the Virtual Network and subnets

```bash
az network vnet create \
  -g "${RG}" -n "${VNET_NAME}" -l "${LOCATION}" \
  --address-prefixes "${VNET_PREFIX}" \
  --subnet-name "${VM_SUBNET_NAME}" \
  --subnet-prefixes "${VM_SUBNET_PREFIX}"

# Attach the NSG to the VM subnet
az network vnet subnet update \
  -g "${RG}" --vnet-name "${VNET_NAME}" \
  -n "${VM_SUBNET_NAME}" --nsg "${NSG_NAME}"

# AzureBastionSubnet — name is required by Azure
az network vnet subnet create \
  -g "${RG}" --vnet-name "${VNET_NAME}" \
  -n AzureBastionSubnet \
  --address-prefixes "${BASTION_SUBNET_PREFIX}"
```

## Step 8: Create the VM (no public IP)

```bash
az vm create \
  -g "${RG}" -n "${VM_NAME}" -l "${LOCATION}" \
  --image "Canonical:ubuntu-24_04-lts:server:latest" \
  --size "${VM_SIZE}" \
  --os-disk-size-gb "${OS_DISK_SIZE_GB}" \
  --storage-sku StandardSSD_LRS \
  --admin-username "${ADMIN_USERNAME}" \
  --ssh-key-values "${SSH_PUB_KEY}" \
  --vnet-name "${VNET_NAME}" \
  --subnet "${VM_SUBNET_NAME}" \
  --public-ip-address "" \
  --nsg ""
```

`--public-ip-address ""` prevents public IP assignment. `--nsg ""` skips per-NIC NSG (subnet-level NSG handles security).

## Step 9: Create Azure Bastion

```bash
az network public-ip create \
  -g "${RG}" -n "${BASTION_PIP_NAME}" \
  --sku Standard --allocation-method Static -l "${LOCATION}"

az network bastion create \
  -g "${RG}" -n "${BASTION_NAME}" \
  --public-ip-address "${BASTION_PIP_NAME}" \
  --vnet-name "${VNET_NAME}" \
  -l "${LOCATION}" \
  --sku Standard --enable-tunneling
```

Bastion deployment takes ~5 minutes.

## Step 10: Connect via Bastion SSH tunnel

```bash
az network bastion tunnel \
  --name "${BASTION_NAME}" \
  --resource-group "${RG}" \
  --target-resource-id "$(az vm show -g ${RG} -n ${VM_NAME} --query id -o tsv)" \
  --resource-port 22 \
  --port 2222 &

ssh -p 2222 ${ADMIN_USERNAME}@localhost -i ~/.ssh/id_ed25519
```

## Step 11: Install OpenClaw

Once SSH'd into the VM:

```bash
sudo apt update && sudo apt install -y curl
curl -fsSL https://openclaw.ai/install.sh | bash
openclaw onboard --install-daemon
```

---

## Cleanup

To remove all resources:

```bash
az group delete -n "${RG}" --yes --no-wait
```
