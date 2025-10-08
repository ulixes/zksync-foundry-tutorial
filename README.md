# ZKsync & Lens Testnet Smart Contract Deployment Guide

This repository demonstrates how to deploy smart contracts to ZK-EVM chains (ZKsync and Lens Protocol) using Foundry-ZKsync.

## 📋 Table of Contents
- [Understanding ZK-EVM](#understanding-zk-evm)
- [Project Setup](#project-setup)
- [Configuration](#configuration)
- [Contract Code](#contract-code)
- [Deployment Process](#deployment-process)
- [Key Differences: ZKsync vs EVM](#key-differences-zksync-vs-evm)
- [Deployment Results](#deployment-results)

---

## 🔍 Understanding ZK-EVM

### What is ZK-EVM?

**ZK-EVM** (Zero-Knowledge Ethereum Virtual Machine) is a virtual machine that executes smart contracts while generating zero-knowledge proofs of execution. This allows for:

1. **Scalability**: Transactions are batched and proven off-chain, reducing on-chain data
2. **Security**: Cryptographic proofs ensure validity without re-executing transactions
3. **EVM Compatibility**: Most Ethereum smart contracts work with minimal changes

### How ZK-EVM Differs from Standard EVM

| Aspect | Standard EVM | ZK-EVM (ZKsync/Lens) |
|--------|-------------|----------------------|
| **Execution** | Direct on-chain execution | Off-chain execution with proof generation |
| **Compiler** | `solc` only | `zksolc` + `solc` (dual compilation) |
| **Bytecode** | EVM bytecode | EraVM bytecode (ZK-optimized) |
| **Deployment** | CREATE/CREATE2 opcodes | `CONTRACT_DEPLOYER` system contract |
| **Storage** | Standard EVM storage | Key-value storage with special layouts |
| **Gas Model** | Standard gas calculation | Different gas costs for ZK operations |
| **Factory Dependencies** | Not required | All contract bytecodes must be provided upfront |

### ZKsync Architecture

```
┌─────────────────────────────────────────────┐
│           Solidity Contract                 │
└─────────────────┬───────────────────────────┘
                  │
        ┌─────────┴──────────┐
        │                    │
    ┌───▼────┐         ┌─────▼──────┐
    │  solc  │         │   zksolc   │
    └───┬────┘         └─────┬──────┘
        │                    │
   ┌────▼────┐         ┌─────▼──────┐
   │ EVM     │         │ EraVM      │
   │ Bytecode│         │ Bytecode   │
   └─────────┘         └────┬───────┘
                            │
                    ┌───────▼────────┐
                    │ ZK Proof       │
                    │ Generation     │
                    └───────┬────────┘
                            │
                    ┌───────▼────────┐
                    │ L1 Verification│
                    └────────────────┘
```

---

## 🚀 Project Setup

### Step 1: Initialize ZKsync Foundry Project

**Command:**
```bash
forge init --zksync --force
```

**What this does:**
- Initializes a new Foundry project with ZKsync support
- Installs `forge-std` (standard Foundry library)
- Installs `forge-zksync-std` (ZKsync-specific library)
- Creates project structure: `src/`, `test/`, `script/`, `lib/`

**Output:**
```
Installing forge-std in ./lib/forge-std
    Installed forge-std tag=v1.11.0
Installing forge-zksync-std in ./lib/forge-zksync-std
    Installed forge-zksync-std
    Initialized forge project
```

**Why `--zksync` flag is critical:**
- Enables dual compilation (EVM + ZKsync)
- Installs ZKsync-specific dependencies
- Configures project for ZK-EVM compatibility

---

## ⚙️ Configuration

### foundry.toml

**File:** `foundry.toml`

```toml
[profile.default]
src = "src"
out = "out"
libs = ["lib"]

[profile.default.zksync]
compile = true
startup = true
```

**Configuration Breakdown:**

| Setting | Value | Purpose |
|---------|-------|---------|
| `[profile.default.zksync]` | - | ZKsync-specific configuration section |
| `compile = true` | `true` | **Enables dual compilation** (solc + zksolc) |
| `startup = true` | `true` | **Enables ZK-VM at startup** for testing |

**How Dual Compilation Works:**

1. **First Pass**: `solc` compiles to EVM bytecode (stored in `out/`)
2. **Second Pass**: `zksolc` compiles to EraVM bytecode (stored in `zkout/`)
3. Both outputs are generated in parallel
4. Deployment uses the appropriate bytecode based on `--zksync` flag

**Additional Available Options:**
```toml
[profile.default.zksync]
compile = true
startup = true
zksolc = "1.5.0"              # Specific zksolc version
optimizer = true               # Enable optimizer (default: true)
optimizer_mode = "3"           # Optimization level: '0','1','2','3','s','z'
enable_eravm_extensions = false
force_evmla = false
```

### Environment Variables

**File:** `.env`

```env
ZKSYNC_SEPOLIA_RPC_URL=https://sepolia.era.zksync.dev
LENS_SEPOLIA_RPC_URL=https://rpc.testnet.lens.dev
CHAIN=
PRIVATE_KEY=0x75b0e38643cce66c6219ead70b75c7ae714eceb0382794e0b0f96fa4616e2a7f
```

**Variable Breakdown:**

| Variable | Value | Purpose |
|----------|-------|---------|
| `ZKSYNC_SEPOLIA_RPC_URL` | `https://sepolia.era.zksync.dev` | ZKsync Sepolia testnet RPC endpoint |
| `LENS_SEPOLIA_RPC_URL` | `https://rpc.testnet.lens.dev` | Lens Protocol testnet RPC (also ZK-EVM) |
| `PRIVATE_KEY` | `0x75b0e3...` | Deployer wallet private key |

⚠️ **Security Note**: Never commit `.env` files with real private keys. Use `.env.example` for templates.

---

## 📝 Contract Code

**File:** `src/Counter.sol`

```solidity
// SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.13;

contract Counter {
    uint256 public number;

    function setNumber(uint256 newNumber) public {
        number = newNumber;
    }

    function increment() public {
        number++;
    }
}
```

**Contract Analysis:**

| Component | Type | Description |
|-----------|------|-------------|
| `uint256 public number` | State Variable | Stores counter value; `public` auto-generates getter |
| `setNumber(uint256)` | Function | Sets counter to specific value |
| `increment()` | Function | Increments counter by 1 |

**ZK-EVM Compatibility:**
- ✅ This contract is 100% compatible with both EVM and ZK-EVM
- No special modifications needed for ZKsync deployment
- Standard Solidity code works seamlessly

**Gas Considerations on ZK-EVM:**
- Storage operations (`number`) have different gas costs in ZK-EVM
- ZKsync uses key-value storage model internally
- Gas costs optimized for proof generation efficiency

---

## 🚢 Deployment Process

### Deployment to ZKsync Sepolia Testnet

**Command:**
```bash
source .env && forge create \
  --zksync \
  --rpc-url $ZKSYNC_SEPOLIA_RPC_URL \
  --private-key $PRIVATE_KEY \
  --chain zksync-testnet \
  --broadcast \
  src/Counter.sol:Counter
```

**Command Breakdown:**

| Flag/Argument | Value | Purpose |
|---------------|-------|---------|
| `source .env` | - | Load environment variables into shell |
| `forge create` | - | Foundry command to deploy contracts |
| `--zksync` | - | **CRITICAL**: Enables ZKsync mode; uses EraVM bytecode |
| `--rpc-url` | `$ZKSYNC_SEPOLIA_RPC_URL` | Target network RPC endpoint |
| `--private-key` | `$PRIVATE_KEY` | Deployer's private key |
| `--chain` | `zksync-testnet` | Chain identifier (required for ZKsync) |
| `--broadcast` | - | Actually sends transaction (without it, only simulation) |
| `src/Counter.sol:Counter` | - | Path and contract name to deploy |

**Deployment Output:**
```
Compiling 1 files with zksolc and solc 0.8.26
zksolc and solc 0.8.26 finished in 117.33ms
Compiler run successful!
Deployer: 0x0eAbE2b2f1Aa7D704599DB64d68F106781B923C2
Deployed to: 0xc38403eC41c15B62f1154CFBcd51FB146F69812A
Transaction hash: 0x5e46281d913e9012aac1fc9f8ec94f04519a524f82310a475eed1e7e275cf756
```

**What Happens During Deployment:**

1. **Compilation Phase**:
   ```
   Compiling 1 files with zksolc and solc 0.8.26
   ```
   - `solc 0.8.26` compiles to EVM bytecode
   - `zksolc` compiles to EraVM bytecode
   - Dual compilation ensures compatibility

2. **Transaction Construction**:
   - Uses `CONTRACT_DEPLOYER` system contract (address: `0x0000000000000000000000000000000000008006`)
   - Packages factory dependencies (all contract bytecodes)
   - Signs transaction with provided private key

3. **Deployment Execution**:
   - Transaction sent to ZKsync sequencer
   - Contract deployed via ZKsync's deployment mechanism
   - Proof generated for transaction inclusion

4. **Result**:
   - Contract address: `0xc38403eC41c15B62f1154CFBcd51FB146F69812A`
   - Transaction hash: `0x5e46281d913e9012aac1fc9f8ec94f04519a524f82310a475eed1e7e275cf756`

### Deployment to Lens Testnet

**Command:**
```bash
source .env && forge create \
  --zksync \
  --rpc-url $LENS_SEPOLIA_RPC_URL \
  --private-key $PRIVATE_KEY \
  --chain lens-testnet \
  --broadcast \
  src/Counter.sol:Counter
```

**Output:**
```
No files changed, compilation skipped
Deployer: 0x0eAbE2b2f1Aa7D704599DB64d68F106781B923C2
Deployed to: 0xc38403eC41c15B62f1154CFBcd51FB146F69812A
Transaction hash: 0x3bc67be76958de1a6bfc47eefb754bf129cb36cc1fdd7c4a735bd425640f3e6a
```

**Key Observations:**

1. **Compilation Skipped**:
   ```
   No files changed, compilation skipped
   ```
   - Contract already compiled from previous deployment
   - Foundry caches compilation artifacts
   - Uses existing `zkout/` bytecode

2. **Same Contract Address**:
   - Both deployments: `0xc38403eC41c15B62f1154CFBcd51FB146F69812A`
   - **Why?** Deterministic deployment based on:
     - Deployer address
     - Nonce
     - Contract bytecode
   - Same deployer + same nonce = same address across chains

3. **Different Transaction Hash**:
   - ZKsync: `0x5e46281d913e9012...`
   - Lens: `0x3bc67be76958de1a6bfc...`
   - Each chain has independent transaction history

---

## 🔄 Key Differences: ZKsync vs EVM

### Compilation Process

**Standard EVM Foundry:**
```bash
forge create src/Counter.sol:Counter  # No --zksync flag
# Compiles with solc only
# Output: out/Counter.sol/Counter.json
```

**ZKsync Foundry:**
```bash
forge create --zksync src/Counter.sol:Counter  # WITH --zksync flag
# Compiles with BOTH solc and zksolc
# Output:
#   - out/Counter.sol/Counter.json (EVM)
#   - zkout/Counter.sol/Counter.json (ZK-EVM)
```

### Contract Deployment Mechanism

**Standard EVM:**
```
User → CREATE opcode → Contract Address
```

**ZKsync:**
```
User → CONTRACT_DEPLOYER system contract → Contract Address
       (0x0000...8006)
```

The `CONTRACT_DEPLOYER` handles:
- Bytecode validation
- Factory dependencies management
- Nonce management (deployment vs transaction nonces)
- Contract address computation

### Storage Access

**Standard EVM:**
```solidity
// Storage slot calculation
uint256 slot = 0;  // First variable at slot 0
```

**ZKsync:**
```
// Internal key-value storage
// Key = hash(address, slot)
// Abstracted by zksolc compiler
```

### Transaction Structure

**Standard EVM Transaction:**
```json
{
  "to": "0x...",
  "data": "0x...",
  "value": "0",
  "gas": "21000"
}
```

**ZKsync Transaction:**
```json
{
  "to": "0x0000000000000000000000000000000000008006",
  "data": "0x...",
  "factoryDeps": ["0x..."],  // ← Additional field!
  "gas": "...",
  "gasPerPubdata": "..."     // ← ZK-specific gas
}
```

### Cheatcodes Differences

When testing with Foundry:

**EVM Mode:**
```solidity
vm.zkVm(false);  // Explicitly use EVM
// Standard REVM executor
```

**ZK-EVM Mode:**
```solidity
vm.zkVm(true);   // Explicitly use ZK-VM
// ZKsync EraVM executor
// State translation occurs
```

---

## 📊 Deployment Results

### ZKsync Sepolia Testnet

| Property | Value |
|----------|-------|
| **Network** | ZKsync Sepolia Testnet |
| **Chain ID** | 300 |
| **RPC URL** | https://sepolia.era.zksync.dev |
| **Deployer Address** | `0x0eAbE2b2f1Aa7D704599DB64d68F106781B923C2` |
| **Contract Address** | `0xc38403eC41c15B62f1154CFBcd51FB146F69812A` |
| **Transaction Hash** | `0x5e46281d913e9012aac1fc9f8ec94f04519a524f82310a475eed1e7e275cf756` |
| **Block Explorer** | https://sepolia.explorer.zksync.io/address/0xc38403eC41c15B62f1154CFBcd51FB146F69812A |

### Lens Protocol Testnet

| Property | Value |
|----------|-------|
| **Network** | Lens Sepolia Testnet |
| **RPC URL** | https://rpc.testnet.lens.dev |
| **Deployer Address** | `0x0eAbE2b2f1Aa7D704599DB64d68F106781B923C2` |
| **Contract Address** | `0xc38403eC41c15B62f1154CFBcd51FB146F69812A` |
| **Transaction Hash** | `0x3bc67be76958de1a6bfc47eefb754bf129cb36cc1fdd7c4a735bd425640f3e6a` |
| **Block Explorer** | https://block-explorer.testnet.lens.dev/address/0xc38403eC41c15B62f1154CFBcd51FB146F69812A |

---

## 🔧 Common Commands Reference

### Compilation

```bash
# Compile for both EVM and ZKsync
forge build --zksync

# Compile for EVM only (without ZKsync)
forge build
```

### Testing

```bash
# Run tests on ZK-VM
forge test --zk

# Run tests on standard EVM
forge test
```

### Deployment

```bash
# Deploy to ZKsync network
forge create --zksync \
  --rpc-url <RPC_URL> \
  --private-key <PRIVATE_KEY> \
  --chain <CHAIN_NAME> \
  --broadcast \
  src/Contract.sol:ContractName

# Deploy to standard EVM network (no --zksync)
forge create \
  --rpc-url <RPC_URL> \
  --private-key <PRIVATE_KEY> \
  --broadcast \
  src/Contract.sol:ContractName
```

### Contract Verification

```bash
# Verify on ZKsync Block Explorer
forge verify-contract \
  --zksync \
  --chain zksync-testnet \
  --verifier zksync \
  --verifier-url https://explorer.sepolia.era.zksync.dev/contract_verification \
  <CONTRACT_ADDRESS> \
  src/Counter.sol:Counter
```

---

## 🧠 Key Takeaways

### 1. **Always Use `--zksync` Flag**
   - For deployment: `forge create --zksync`
   - For testing: `forge test --zk`
   - For verification: `forge verify-contract --zksync`

### 2. **Dual Compilation is Automatic**
   - Set `zksync.compile = true` in `foundry.toml`
   - Foundry handles both `solc` and `zksolc` compilation
   - No manual compiler management needed

### 3. **Chain Specification Required**
   - Must specify `--chain <chain-name>` for ZKsync deployments
   - Valid chains: `zksync-testnet`, `lens-testnet`, etc.
   - See `forge create --help` for full chain list

### 4. **Same Code, Different Chains**
   - Standard Solidity contracts work on ZK-EVM
   - No code changes needed for ZKsync compatibility
   - Deploy to multiple chains with same codebase

### 5. **Different Bytecode, Same Logic**
   - EVM bytecode: `out/` directory
   - EraVM bytecode: `zkout/` directory
   - Both execute identical contract logic

---

## 📚 Additional Resources

- **Foundry ZKsync GitHub**: https://github.com/matter-labs/foundry-zksync
- **ZKsync Documentation**: https://docs.zksync.io
- **Lens Protocol Docs**: https://docs.lens.xyz
- **ZKsync Block Explorer**: https://explorer.zksync.io
- **Lens Block Explorer**: https://block-explorer.testnet.lens.dev

---

## 🎯 Summary of Commands Used

```bash
# 1. Initialize project
forge init --zksync --force

# 2. Deploy to ZKsync Sepolia
source .env && forge create \
  --zksync \
  --rpc-url $ZKSYNC_SEPOLIA_RPC_URL \
  --private-key $PRIVATE_KEY \
  --chain zksync-testnet \
  --broadcast \
  src/Counter.sol:Counter

# 3. Deploy to Lens Testnet
source .env && forge create \
  --zksync \
  --rpc-url $LENS_SEPOLIA_RPC_URL \
  --private-key $PRIVATE_KEY \
  --chain lens-testnet \
  --broadcast \
  src/Counter.sol:Counter
```

**Total Deployments**: 2 chains ✅
**Total Contracts**: 1 contract (Counter)
**Success Rate**: 100%

---

## 🔐 Security Best Practices

1. **Never commit private keys**
   - Add `.env` to `.gitignore`
   - Use hardware wallets for mainnet

2. **Verify contracts after deployment**
   ```bash
   forge verify-contract --zksync ...
   ```

3. **Test thoroughly on testnet first**
   - ZKsync Sepolia for ZKsync mainnet
   - Lens Testnet for Lens mainnet

4. **Use environment variables**
   - Keep sensitive data in `.env`
   - Use `.env.example` for templates

---

**Made with ⚡ Foundry-ZKsync**
