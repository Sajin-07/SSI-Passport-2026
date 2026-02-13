

# Hyperledger Fabric DID Network Setup Guide

This guide details the step-by-step process for setting up the environment, installing dependencies, and deploying the **Fabric DID Network**.

## Table of Contents

* [Section 1: Environment Setup](https://www.google.com/search?q=%23section-1-environment-setup)
* [1. Directory Setup](https://www.google.com/search?q=%231-directory-setup)
* [2. Install Docker](https://www.google.com/search?q=%232-install-docker)
* [3. Install Fabric Binaries](https://www.google.com/search?q=%233-install-fabric-binaries)
* [4. Install Go](https://www.google.com/search?q=%234-install-go)
* [5. Install Node.js](https://www.google.com/search?q=%235-install-nodejs)
* [6. Verification & Version Checks](https://www.google.com/search?q=%236-verification--version-checks)


* [Section 2: Network Deployment](https://www.google.com/search?q=%23section-2-network-deployment)
* [1. Setup Project Files](https://www.google.com/search?q=%231-setup-project-files)
* [2. Execute Network Scripts](https://www.google.com/search?q=%232-execute-network-scripts)
* [3. Network Management & Troubleshooting](https://www.google.com/search?q=%233-network-management--troubleshooting)
* [4. Service Access Points](https://www.google.com/search?q=%234-service-access-points)




## UseCase 1
## Section 1: Environment Setup

### 1. Directory Setup

First, create a working directory in your Linux home folder.

```bash
cd ~
mkdir SifatSajin
cd SifatSajin

```

### 2. Install Docker

**Target Version:** 28.3.3

Run the following commands to install Docker and configure user permissions:

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER

```

*Note: You may need to log out and log back in for the user group changes to take effect.*

### 3. Install Fabric Binaries

Install the Hyperledger Fabric binaries, docker images, and samples.

```bash
curl -sSL https://raw.githubusercontent.com/hyperledger/fabric/main/scripts/install-fabric.sh | bash -s -- binary docker

```

#### Configure Environment Paths

You need to add the Fabric `bin` folder to your PATH.

1. Get your current directory path:
```bash
# Inside ~/SifatSajin
pwd

```


2. Open your `.bashrc` file:
```bash
nano ~/.bashrc

```


3. Add the following line to the bottom of the file (replace `/home/thesis-student/SifatSajin/bin` with your actual path if different):
```bash
export PATH=$PATH:/home/thesis-student/SifatSajin/bin

```


4. **Save and Exit:** Press `Ctrl+O` → `Enter` → `Ctrl+X`.
5. Apply changes:
```bash
source ~/.bashrc

```



### 4. Install Go

**Version:** 1.21.5

```bash
wget https://go.dev/dl/go1.21.5.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.21.5.linux-amd64.tar.gz

```

#### Update Path for Go

1. Open `.bashrc`:
```bash
nano ~/.bashrc

```


2. Add the following line at the bottom:
```bash
export PATH=$PATH:/usr/local/go/bin

```


3. **Save and Exit:** Press `Ctrl+O` → `Enter` → `Ctrl+X`.
4. Apply changes:
```bash
source ~/.bashrc

```



### 5. Install Node.js

**Version:** 24.11.1

Install via NVM (Node Version Manager):

```bash
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc

# Verify NVM
nvm --version

# Install Specific Node Version
nvm install 24.11.1
nvm alias default 24.11.1
nvm use 24.11.1

```

**Verify Installation:**

```bash
node -v
# Expected: v24.11.1
npm -v

```

---

### 6. Verification & Version Checks

Ensure all components are installed correctly and compatible.

#### Check Peer Version

```bash
peer version

```

**Expected Output:**

```text
passport-research@administrator-MS-7E13:~/SifatSajin$ peer version
peer:
 Version: v2.5.14
 Commit SHA: 24767ba
 Go version: go1.25.2
 OS/Arch: linux/amd64
 Chaincode:
  Base Docker Label: org.hyperledger.fabric
  Docker Namespace: hyperledger

```

#### Check Orderer Version

```bash
orderer version

```

**Expected Output:**

```text
passport-research@administrator-MS-7E13:~/SifatSajin$ orderer version
orderer:
 Version: v2.5.14
 Commit SHA: 24767ba
 Go version: go1.25.2
 OS/Arch: linux/amd64

```

#### Check Fabric CA Client

```bash
fabric-ca-client version

```

**Expected Output:**

```text
passport-research@administrator-MS-7E13:~/SifatSajin$ fabric-ca-client version
fabric-ca-client:
 Version: v1.5.17
 Go version: go1.25.7
 OS/Arch: linux/amd64

```

#### Check Configtxgen

```bash
configtxgen version

```

**Expected Output:**

```text
passport-research@administrator-MS-7E13:~/SifatSajin$ configtxgen version
2026-02-13 14:51:35.190 +06 0001 INFO [common.tools.configtxgen] main -> Loading configuration

```

#### Verify Docker Images

```bash
docker images | grep hyperledger/fabric

```

**Expected Output:**

```text
hyperledger/fabric-ca             1.5       0548296e36d4   6 days ago      244MB
hyperledger/fabric-ca             1.5.17    0548296e36d4   6 days ago      244MB
hyperledger/fabric-ca             latest    0548296e36d4   6 days ago      244MB
ghcr.io/hyperledger/fabric-ca     1.5.17    0548296e36d4   6 days ago      244MB
hyperledger/fabric-tools          latest    7c1c48a10be3   4 months ago    572MB
ghcr.io/hyperledger/fabric-peer   2.5.14    86565c641d12   4 months ago    153MB
hyperledger/fabric-peer           2.5       86565c641d12   4 months ago    153MB
hyperledger/fabric-peer           2.5.14    86565c641d12   4 months ago    153MB
hyperledger/fabric-peer           latest    86565c641d12   4 months ago    153MB
hyperledger/fabric-orderer        2.5       7e333420b191   4 months ago    119MB
hyperledger/fabric-orderer        2.5.14    7e333420b191   4 months ago    119MB
hyperledger/fabric-orderer        latest    7e333420b191   4 months ago    119MB
ghcr.io/hyperledger/fabric-orderer 2.5.14   7e333420b191   4 months ago    119MB

```

#### Verify Running Peer Container (Optional)

If the network is running, you can check the version directly from inside the container:

```bash
docker exec peer0.bangladesh.did-network.com peer version

```

**Expected Output:**

```text
peer:
 Version: v2.5.14
 Commit SHA: 24767ba
 Go version: go1.25.2
 OS/Arch: linux/amd64
 Chaincode:
  Base Docker Label: org.hyperledger.fabric
  Docker Namespace: hyperledger

```

#### Verify NPM Packages

```bash
npm info fabric-network
npm info fabric-network@2.2.20

```

---

## Section 2: Network Deployment

### 1. Setup Project Files
**Source Code:** [Download fabric-did-network.zip](https://drive.google.com/drive/folders/1R-EF_bAN0kpi9_CdOgd4RtImpbgLqFCr?usp=sharing)

Unzip the project archive and navigate to the scripts directory.

```bash
sudo apt install unzip
unzip fabric-did-network.zip
cd fabric-did-network/scripts

```

### 2. Execute Network Scripts

Run the following scripts in order to bring up the network.

**Step 1: Generate Certificates**

```bash
./generate-crypto.sh

```

**Step 2: Generate Channel Artifacts**

```bash
./generate-artifacts.sh

```

**Step 3: Start Network**

```bash
./start-network.sh

```

**Step 4: Create Channel**

```bash
./create-channel.sh

```

**Step 5: Deploy Chaincode**

```bash
./deploy-chaincode.sh

```

**Step 6: Start API Gateway**
Open a **new terminal**, navigate to the API folder, and start the server:

```bash
cd ../api-gateway
npm install
npm start

```

### 3. Network Management & Troubleshooting

#### Docker Permissions Check

If you encounter permission issues:

```bash
newgrp docker
docker ps

```

#### Complete Network Restart

If the network becomes unstable or you need to reset the environment, follow this sequence:

```bash
# 1. Tear down existing containers and volumes
docker compose down -v

# 2. Bring up containers in detached mode
docker compose up -d

# 3. Re-initialize the network
cd fabric-did-network/scripts
./create-channel.sh
./deploy-chaincode.sh

# 4. Restart the API
cd ../api-gateway
npm install
npm start

```

### 4. Service Access Points

#### CouchDB Interfaces

You can access the CouchDB web interface for each organization using the credentials below:

* **User:** `admin`
* **Password:** `adminpw`

| Organization | URL |
| --- | --- |
| **Bangladesh** | [http://localhost:5984/_utils](https://www.google.com/search?q=http://localhost:5984/_utils) |
| **Canada** | [http://localhost:6984/_utils](https://www.google.com/search?q=http://localhost:6984/_utils) |
| **Argentina** | [http://localhost:7984/_utils](https://www.google.com/search?q=http://localhost:7984/_utils) |
| **Russia** | [http://localhost:8984/_utils](https://www.google.com/search?q=http://localhost:8984/_utils) |


# 

# **Hyperledger Fabric DID Network (4 nodes)**.

## **Base Configuration**

* **Base URL:** `http://localhost:3000`
* **Content-Type:** `application/json`
* **Default Org:** If you do not provide an `org` parameter, the system defaults to `bangladesh`.

### **Concept: The `org` Parameter**

In every request, the `org` parameter tells the API Gateway **which Admin Wallet** to use to sign the transaction.

* **Options:** `'bangladesh'`, `'canada'`, `'argentina'`, `'russia'`.
* **Rule:** You generally must use the `org` that matches the country you are trying to modify (e.g., use `'canada'` to create a DID starting with `did:fabric:canada:`).

---

## **1. DID Management**

### **Create a New DID**

Creates a new Decentralized Identifier on the blockchain.

* **Method:** `POST`
* **Endpoint:** `/api/did`
* **Access Control:** The `didID` prefix must match the `org` provided (e.g., `did:fabric:canada:...` requires `org: "canada"`).

| Parameter | Type | Description |
| --- | --- | --- |
| `didID` | String | **Required.** Must start with `did:fabric:<country>:`. |
| `controller` | String | **Required.** The entity controlling this DID (e.g., "Passport Office"). |
| `publicKey` | String | **Required.** The cryptographic public key. |
| `country` | String | **Required.** The country name (e.g., "Canada"). |
| `type` | String | **Optional.** Default is "Citizen". Use "Issuer" for government nodes. |
| `org` | String | **Optional.** The organization signing the transaction. |

**cURL Example (Creating a Visa Center):**

```bash
curl -X POST http://localhost:3000/api/did \
  -H "Content-Type: application/json" \
  -d '{
    "didID": "did:fabric:canada:YaHf64GDpoNHsy7RCMWdQH",
    "controller": "Canada Visa Application Center",
    "publicKey": "MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA...",
    "country": "Canada",
    "type": "Issuer",
    "org": "canada"
  }'

```

### **Update an Existing DID**

Updates the controller or public key of an existing DID.

* **Method:** `PUT`
* **Endpoint:** `/api/did/:didID`

| Parameter | Type | Description |
| --- | --- | --- |
| `controller` | String | **Required.** New controller name. |
| `publicKey` | String | **Required.** New public key. |
| `org` | String | **Optional.** |

**cURL Example:**

```bash
curl -X PUT http://localhost:3000/api/did/did:fabric:canada:YaHf64GDpoNHsy7RCMWdQH \
  -H "Content-Type: application/json" \
  -d '{
    "controller": "Canada Visa Application Center (Updated)",
    "publicKey": "NEW_ROTATED_KEY_MIIBIjANBgkqhki...",
    "org": "canada"
  }'

```
Important: You cannot update the didID itself. In Blockchain, the ID is the primary key. If you need to change the ID, you must deactivate the old one and create a brand new one.

However, you can rotate the publicKey or change the controller name using the PUT method.

Why org: canada? You must use the Canada wallet to sign the update. If you tried org: bangladesh, the chaincode would reject it because Bangladesh cannot modify Canada's data.
### **Deactivate (Revoke) a DID**

Soft-deletes a DID by setting `active: false`. This effectively revokes the passport/credential.

* **Method:** `DELETE`
* **Endpoint:** `/api/did/:didID`

This does not delete the record (blockchain is immutable). Instead, it sets active: false and updates the timestamp. Any verification checks (like the Immigration check) will fail for this DID after this command is run.

**cURL Example:**

```bash
curl -X DELETE "http://localhost:3000/api/did/did:fabric:canada:YaHf64GDpoNHsy7RCMWdQH?org=canada"

```
Note: For the DELETE route, the org is passed as a URL Query Parameter (?org=canada), not in the body.

---

## **2. Querying Data**

### **Get Specific DID**

Retrieves the DID document from the ledger.

* **Method:** `GET`
* **Endpoint:** `/api/did/:didID`

**cURL Example:**

```bash
curl "http://localhost:3000/api/did/did:fabric:bangladesh:user001?org=bangladesh"

```

### **Get All DIDs**

Retrieves every DID stored in the world state.

* **Method:** `GET`
* **Endpoint:** `/api/dids`

**cURL Example:**

```bash
curl "http://localhost:3000/api/dids?org=bangladesh"

```

### **Get DIDs by Country**

Performs a CouchDB query to find all DIDs belonging to a specific country.

* **Method:** `GET`
* **Endpoint:** `/api/dids/country/:country`

**cURL Example:**

```bash
curl "http://localhost:3000/api/dids/country/Canada?org=bangladesh"

```

### **Get DID History**

Returns the blockchain history (audit trail) for a specific DID.

* **Method:** `GET`
* **Endpoint:** `/api/did/:didID/history`

**cURL Example:**

```bash
curl "http://localhost:3000/api/did/did:fabric:bangladesh:user001/history?org=bangladesh"

```

---

## **3. Verification & Policy**
### **Update Sovereign Policy (Ban List)**

Allows a country to set its list of "Banned Countries".

* **Method:** `POST`
* **Endpoint:** `/api/policy`
* **Note:** The `org` parameter determines *which* country's policy is updated. If `org` is `bangladesh`, it updates Bangladesh's config.

| Parameter | Type | Description |
| --- | --- | --- |
| `bannedCountries` | Array | List of country strings to reject (e.g., `["Israel", "North Korea"]`). |
| `org` | String | **Required.** The country setting the policy. |

**cURL Example (Bangladesh bans Israel):**

```bash
curl -X POST http://localhost:3000/api/policy \
  -H "Content-Type: application/json" \
  -d '{
    "bannedCountries": ["Israel"],
    "org": "bangladesh"
  }'

```

## **Immigration Verification (3-Step Check)**


Here is how wew simulate the exact scenario from your research paper (6.2.1 Building Trusted Issuer List) using the api.




This scenario simulates an immigration verification system where:
1. Is the **Issuer** in the Trusted List?
2. Is the **Citizen's** DID Active (Not Revoked)?
3. Is the **Citizen's Country** banned by the Verifier?

#### Implementation Notes

We use `org: russia` to simulate Israel because we don't have an Israel node in the test network. The chaincode logic allows this through the following code block in `__did-chaincode.go__`:

```go
else if strings.HasPrefix(didID, "did:fabric:israel:") && clientMSPID != "RussiaOrgMSP" {
    return fmt.Errorf("Authorization Failed...")
}
```

## Step 1: Register the Israel Issuer

Register the Israeli government as a DID issuer.

```bash
curl -X POST http://localhost:3000/api/did \
  -H "Content-Type: application/json" \
  -d '{
    "didID": "did:fabric:israel:gov",
    "controller": "Israel Gov",
    "publicKey": "GOV_KEY",
    "country": "Israel",
    "type": "Issuer",
    "org": "russia"
  }'
```

## Step 2: Register the Israel Citizen

Register an Israeli citizen (the traveler).

```bash
curl -X POST http://localhost:3000/api/did \
  -H "Content-Type: application/json" \
  -d '{
    "didID": "did:fabric:israel:citizen01",
    "controller": "Israel Citizen",
    "publicKey": "CITIZEN_KEY",
    "country": "Israel",
    "type": "Citizen",
    "org": "russia"
  }'
```

## Step 3: Bangladesh Updates Policy

Bangladesh implements a policy to ban travelers from Israel.

```bash
curl -X POST http://localhost:3000/api/policy \
  -H "Content-Type: application/json" \
  -d '{
    "bannedCountries": ["Israel"],
    "org": "bangladesh"
  }'
```

## Step 4: Verify Immigration (3-Step Check)

Bangladeshi immigration officer scans the passport and performs verification.

### Verification Parameters

- **Citizen DID**: `did:fabric:israel:citizen01`
- **Issuer DID**: `did:fabric:israel:gov`
- **Verifier Country**: Bangladesh
* **Method:** `POST`
* **Endpoint:** `/api/immigration/verify`

| Parameter | Type | Description |
| --- | --- | --- |
| `citizenDID` | String | The DID of the traveler presenting proof. |
| `issuerDID` | String | The DID of the authority that issued the credential. |
| `verifierCountry` | String | The country performing the check (e.g., "Bangladesh"). |
| `org` | String | The organization performing the query. |

### API Call

```bash
curl -X POST http://localhost:3000/api/immigration/verify \
  -H "Content-Type: application/json" \
  -d '{
    "citizenDID": "did:fabric:israel:citizen01",
    "issuerDID": "did:fabric:israel:gov",
    "verifierCountry": "Bangladesh",
    "org": "bangladesh"
  }'
```

### Expected Result

```json
{
  "success": false,
  "status": "REJECTED",
  "reason": "Step 3 Fail: Israel is on the Rejected Country List of Bangladesh"
}
```
### Response Example (If Valid):

```json
{
    "success": true,
    "status": "APPROVED"
}
```

## Verification Process

The system performs a 3-step verification process:

**Step 1**: Check whether Israel’s passport office DID is present in the list.
**Step 2**: Determine if the citizen’s DID has been revoked by Israel’s government.
**Step 3**: Check if the issuer's country is on the verifier's (Bangladesh) banned country list

In this scenario, the verification fails at Step 3 because Israel is on Bangladesh's banned country list.

## 
# SSI Credential Issuance & Verification Workflows

This part outlines the procedures for **UseCase 2 (Passport Acquisition)**, **UseCase 3 (Visa Acquisition)**, and **UseCase 4 (Immigration Verification)**. These workflows utilize **ACA-Py (Aries Cloud Agent Python)** for credential exchange and **Hyperledger Fabric** as the decentralized trust registry.

---

## Prerequisites: Ngrok Setup

Since ACA-Py agents require public endpoints to communicate with mobile wallets, we use **ngrok** to tunnel local ports.

### 1. Installation & Authentication

1. **Sign up:** Go to [ngrok.com](https://ngrok.com/) and retrieve your Auth Token.
2. **Install on Ubuntu:**
```bash
curl -s https://ngrok-agent.s3.amazonaws.com/ngrok.asc | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null && echo "deb https://ngrok-agent.s3.amazonaws.com buster main" | sudo tee /etc/apt/sources.list.d/ngrok.list && sudo apt update && sudo apt install ngrok

```


3. **Authenticate:**
```bash
ngrok config add-authtoken <YOUR_AUTH_TOKEN>

```



### 2. Configuration

We must configure ngrok to expose two specific ports: **8020** (Agent Endpoint) and **9999** (Webhooks).

1. Locate the config file (Hidden file): `~/.config/ngrok/ngrok.yml`
2. Edit the file and replace its content with the following:

```yaml
version: "2"
authtoken: <YOUR_AUTH_TOKEN>
tunnels:
    acapy-agent:
        addr: 8020
        proto: http
    acapy-webhooks:
        addr: 9999
        proto: http

```

### 3. Start Tunnel

Run the following command to start the tunnels:

```bash
ngrok start --all

```

**Expected Output:**
Copy the `https` URLs forwarding to port **8020** and **9999**. You will need these for the ACA-Py agents.

```text
Session Status                online
Account                       sifat.jahan.sajin@g.bracu.ac.bd (Plan: Free)
Version                       3.36.0
Region                        India (in)
Web Interface                 http://127.0.0.1:4040
Forwarding                    https://1741-118-179-57-95.ngrok-free.app -> http://localhost:9999
Forwarding                    https://b8be-118-179-57-95.ngrok-free.app -> http://localhost:8020

Connections                   ttl     opn     rt1     rt5     p50     p90
                              231     0       0.00    0.00    6.00    6.03

```

> **Note:** In this example:
> * **AGENT_ENDPOINT:** `https://b8be-118-179-57-95.ngrok-free.app`
> * **WEBHOOK_URL:** `https://1741-118-179-57-95.ngrok-free.app/webhooks`
> 
> 

---

## UseCase 2: Acquire Passport

**Goal:** Issue a Verifiable Credential (Passport) from the Issuer to the Holder (Mobile Wallet).

**Source Code:** [Download Passport-ACA-Py.zip](https://drive.google.com/drive/folders/1R-EF_bAN0kpi9_CdOgd4RtImpbgLqFCr?usp=sharing)

### 1. Setup Controller

Unzip the project and start the Node.js controller.

```bash
sudo apt install unzip
unzip Passport-ACA-Py.zip

# Navigate to Controller
cd Passport-ACA-Py/Controller

# Set Node Version
nvm alias default 24.11.1
nvm use 24.11.1

# Install & Start
npm i
npm start

```

### 2. Run Faber Agent

Open a **new terminal**, navigate to the python demo folder, and run the agent.

```bash
cd Passport-ACA-Py/aries-cloudagent-python/demo

# Run Agent (Replace URLs with your actual Ngrok outputs)
LEDGER_URL=http://test.bcovrin.vonx.io \
AGENT_ENDPOINT=https://b8be-118-179-57-95.ngrok-free.app \
WEBHOOK_URL=https://1741-118-179-57-95.ngrok-free.app/webhooks \
./run_demo faber

```

---

## UseCase 3: Acquire Visa

**Goal:** Issue a Verifiable Credential (Visa) based on the possession of a valid Passport.

**Source Code:** [Download Visa-ACA-Py.zip](https://drive.google.com/drive/folders/1R-EF_bAN0kpi9_CdOgd4RtImpbgLqFCr?usp=sharing)

### 1. Setup Controller

```bash
unzip Visa-ACA-Py.zip

# Navigate to Controller
cd Visa-ACA-Py/Controller

# Set Node Version
nvm alias default 24.11.1
nvm use 24.11.1

# Install & Start
npm i
npm start

```

### 2. Run Faber Agent

Open a **new terminal**, navigate to the python demo folder, and run the agent.

```bash
cd Visa-ACA-Py/aries-cloudagent-python/demo

# Run Agent
LEDGER_URL=http://test.bcovrin.vonx.io \
AGENT_ENDPOINT=https://b8be-118-179-57-95.ngrok-free.app \
WEBHOOK_URL=https://1741-118-179-57-95.ngrok-free.app/webhooks \
./run_demo faber

```

---

## UseCase 4: Immigration Verification

**Goal:** Verify the traveler's Passport and Visa using the Fabric Blockchain as a Root of Trust.

**Source Code:** [Download Immigration-ACA-Py.zip](https://drive.google.com/drive/folders/1R-EF_bAN0kpi9_CdOgd4RtImpbgLqFCr?usp=sharing)

### 1. Setup Controller

```bash
unzip immigration-ACA-Py.zip

# Navigate to Controller
cd immigration-ACA-Py/Controller

# Set Node Version
nvm alias default 24.11.1
nvm use 24.11.1

# Install & Start
npm i
npm start

```

### 2. Run Faber Agent (Verifier)

Open a **new terminal**, navigate to the python demo folder, and run the agent.

```bash
cd immigration-ACA-Py/aries-cloudagent-python/demo

# Run Agent
LEDGER_URL=http://test.bcovrin.vonx.io \
AGENT_ENDPOINT=https://b8be-118-179-57-95.ngrok-free.app \
WEBHOOK_URL=https://1741-118-179-57-95.ngrok-free.app/webhooks \
./run_demo faber

```

---

## The Verification Process

NOTE: In Use Case 2 and 3, we acquired the Passport and Visa as Verifiable Credentials. In my case, the passport and visa issuer DIDs were:

BD Passport Office DID: As8N1ikLNtDDrBGJ7pE5G4
Argentina Passport Office DID: KwQpuCvxLc7ER7RHFYg36T
Canadian Visa DID: YaHf64GDpoNHsy7RCMWdQH

I added these to the Fabric blockchain in Use Case 1. During passport and visa verification, a proof request is generated. When I scan the QR code using the mobile wallet, the webhook retrieves the issuer DIDs from my passport and visa credentials and compares them with the stored DIDs in the Fabric blockchain (Trusted Issuer List). If the DID matches, the process proceeds; otherwise, it is rejected.

### Trusted Issuers List

The following DIDs have been recorded in the Fabric Blockchain (via Chaincode in UseCase 1):

| Organization | Role | DID (Decentralized Identifier) |
| --- | --- | --- |
| **Bangladesh Passport Office** | Passport Issuer | `As8N1ikLNtDDrBGJ7pE5G4` |
| **Argentina Passport Office** | Passport Issuer | `KwQpuCvxLc7ER7RHFYg36T` |
| **Canadian Visa Authority** | Visa Issuer | `YaHf64GDpoNHsy7RCMWdQH` |


