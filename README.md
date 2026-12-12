![discernible logo banner](./discernible-banner.png)

# RODiT: Policy-Rich Token Contract for API Access on NEAR

**Contract Version**: Discernible-genaaaa-identyclaw-com-20260404  
**Example Account**: `genaaaa-identyclaw-com.near`  
**Controlling Domain**: `identityclaw.com`

Living backlog: [`TODO-clean-relax-bud.md`](TODO-clean-relax-bud.md).

---

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Contract Architecture](#contract-architecture)
- [Token Metadata Guide](#token-metadata-guide)
- [Distinguished Name Format](#distinguished-name-format)
- [Security Features](#security-features)
- [API Reference](#api-reference)
- [Deployment Guide](#deployment-guide)
- [Discernible Ecosystem](#discernible-ecosystem)

---

## Overview

RODiT (Rich Online Digital Token) is a NEAR smart contract that manages API access tokens with comprehensive policy metadata. The Discernible DEV API forge creates sets of RODiT tokens with all the configuration and subscription information necessary to set up Discernible TUN API calls.

Authentication between API clients and server uses Public Key Cryptography (PKC) with a twist: ownership of the RODiTs is double-checked with the NEAR Protocol in real time, and the PKC pair used is the key pair of the RODIT token itself.

Read more: https://vaceituno.medium.com/unleashing-the-power-of-public-key-cryptography-with-non-fungible-tokens-513286d47524

### What is RODiT?

A production-ready NEAR smart contract for managing API-access tokens with strong metadata semantics, security features, and upgrade discipline.

**Core Features**:
- **Token Minting**: Create API access tokens with comprehensive metadata including rate limits, CIDR restrictions, JWT duration, and permissioned routes
- **Token Transfer**: Transfer tokens between NEAR accounts with event logging
- **Token Burning**: Destroy tokens with automatic storage refunds
- **Fee Management**: Configurable initialization fees, contract fee percentages, and storage costs
- **Rate Limiting**: Prevent spam with 200 mints per 2-hour window per account
- **Signature Verification**: Ed25519 signature verification for fee authorization
- **Time-Locked Upgrades**: Configurable delay mechanism for secure contract upgrades (default: 24 hours, adjustable via `set_upgrade_delay`)
- **Storage Management**: Automatic tracking and refunding of storage costs
- **Event Logging**: NEP-297-style standardized event emission
- **JSON-LD Metadata**: Semantic interoperability with DID:wba vocabulary
- **Irreversible Minting Kill Switch**: Owner-only permanent disable mechanism that persists across upgrades
- **Capacity Threshold Logging**: Automatic events at 50%, 55%, 60%, 65%+ utilization milestones

**Security Features**:
- Checks-effects-interactions pattern to prevent reentrancy attacks
- Arithmetic overflow protection with checked operations
- Rate limiting to prevent spam and DoS attacks
- Time-delayed contract upgrades (configurable delay, default 24 hours)
- Comprehensive input validation on all metadata fields
- Owner-only access control for administrative functions
- 1 yoctoNEAR deposit requirement on state-changing functions to prevent function-call access key misuse
- Irreversible minting kill switch for emergency protocol halts

---

## Quick Start

### Prerequisites

**Required Tools**:
- **NEAR CLI**: Install the Rust-based NEAR CLI
  ```bash
  cargo install near-cli-rs
  ```
- **Rust Toolchain**: Required for building the contract
  ```bash
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  rustup target add wasm32-unknown-unknown
  ```
- **NEAR Account**: You need a NEAR account with sufficient balance
  - Testnet: Create at https://testnet.mynearwallet.com/
  - Mainnet: Create at https://app.mynearwallet.com/

**Account Balance Requirements**:
- **Testnet**: ~1-2 NEAR for contract deployment and storage
- **Mainnet**: ~1-2 NEAR for contract deployment and storage

### Build the Contract

```bash
# Clone the repository
git clone <repository-url>
cd mintidclawcontractapi-rodit

# Build the contract (this creates the WASM file)
cargo near build non-reproducible-wasm --no-abi
```

The compiled contract will be at: `./target/near/rodit_near.wasm`

---

## Deployment Guide

### Testnet Deployment

#### Option 1: Using the Deploy Script (Recommended)

`scripts/deploy.sh` handles initial deployment and upgrades automatically:

```bash
# Deploy to testnet with default RPC
./scripts/deploy.sh your-account.testnet testnet

# Or use FastNEAR RPC for better performance
./scripts/deploy.sh your-account.testnet testnet-fastnear
```

**What the script does**:
1. Checks Rust environment and installs `wasm32-unknown-unknown` if needed
2. Builds the contract with `cargo near build`
3. Checks if contract is already initialized
4. If not initialized:
   - Deploys the WASM code
   - Calls `init()` to initialize the contract
5. If already initialized (upgrade flow):
   - Proposes upgrade
   - Waits for upgrade delay period (24 hours)
   - Finalizes upgrade
   - Deploys new contract code
   - Resumes contract

#### Option 2: Manual Deployment

**Step 1: Deploy the contract code**
```bash
near contract deploy your-account.testnet \
  use-file ./target/near/rodit_near.wasm \
  without-init-call \
  network-config testnet \
  sign-with-legacy-keychain \
  send
```

**Step 2: Initialize the contract**
```bash
near call your-account.testnet init \
  '{"owner_id":"your-account.testnet","metadata":null}' \
  --use-account your-account.testnet \
  --network-id testnet \
  --gas 100000000000000 \
  --deposit 0
```

**Step 3: Verify deployment**
```bash
near view your-account.testnet get_contract_status \
  network-config testnet now
```

---

### Mainnet Deployment

#### Option 1: Using the Deploy Script (Recommended)

**Important**: Mainnet deployment requires your account credentials in `~/.near-credentials/mainnet/`

```bash
# Deploy to mainnet using FastNEAR RPC (recommended for reliability)
./scripts/deploy.sh your-account.near mainnet-fastnear

# Or use Lava RPC
./scripts/deploy.sh your-account.near mainnet-lava

# Or use custom RPC endpoint
./scripts/deploy.sh your-account.near mainnet https://rpc.mainnet.near.org
```

**Available Mainnet RPC Endpoints**:
- `mainnet-fastnear`: https://free.rpc.fastnear.com/ (recommended)
- `mainnet-lava`: https://near.lava.build/
- Custom: You can specify any mainnet RPC URL

**Deployment Process**:
1. The script uses `sign-with-legacy-keychain` to read credentials from `~/.near-credentials/mainnet/your-account.near.json`
2. Builds the contract
3. Deploys and initializes (or upgrades if already deployed)
4. Provides transaction links to NEAR Explorer

#### Option 2: Manual Mainnet Deployment

**Step 1: Ensure you have credentials**
```bash
# Check if credentials exist
ls ~/.near-credentials/mainnet/your-account.near.json
```

**Step 2: Deploy the contract**
```bash
near contract deploy your-account.near \
  use-file ./target/near/rodit_near.wasm \
  without-init-call \
  network-config mainnet-fastnear \
  sign-with-legacy-keychain \
  send
```

**Step 3: Initialize the contract**
```bash
near call your-account.near init \
  '{"owner_id":"your-account.near","metadata":null}' \
  --use-account your-account.near \
  --network-id mainnet-fastnear \
  --gas 100000000000000 \
  --deposit 0
```

**Step 4: Verify deployment**
```bash
near view your-account.near get_contract_status \
  network-config mainnet-fastnear now

# Check contract configuration
near view your-account.near get_config \
  network-config mainnet-fastnear now
```

---

### Post-Deployment Configuration

#### 1. Add Authorized Signers

For fee signature verification, add authorized public keys:

```bash
# Add a signer (public key must be 64-character lowercase hex)
near call your-account.near add_authorized_signer \
  '{"public_key_hex":"your_64_char_hex_public_key"}' \
  --use-account your-account.near \
  --network-id mainnet-fastnear \
  --gas 100000000000000 \
  --deposit 0.000000000000000000000001
```

Authorized signers are 64-character lowercase hex Ed25519 public keys. Adding and removing them is owner-only and requires a 1 yoctoNEAR deposit. List the keys on chain with `view_authorized_signers` or `./scripts/list_authorized_signers.sh`. The list script takes the account as an argument, from `CONTRACT_NAME`, or from an untracked local `account.env` that contains only `CONTRACT_NAME=<account>.near`.

```bash
export CONTRACT_NAME=your-contract.near
./scripts/list_authorized_signers.sh
```

`./scripts/deploy.sh add-signers` adds one or more keys. After any change, list the keys again, confirm SignPortal and signclient still use an authorized key, and rotate any key that may have been exposed. Do not commit `account.env` or `~/.near-credentials/`, do not share signer private keys in issues, chat, or CI logs, and do not leave unused or unknown public keys authorized on mainnet.

#### 2. Configure Fees (Optional)

```bash
# Set initialization fee (in yoctoNEAR)
near call your-account.near set_initialize_fee \
  '{"new_fee":"50000000000000000000000"}' \
  --use-account your-account.near \
  --network-id mainnet-fastnear \
  --gas 100000000000000 \
  --deposit 0.000000000000000000000001

# Set contract fee percentage (0-10%)
near call your-account.near set_contract_fee_percentage \
  '{"new_percentage":1}' \
  --use-account your-account.near \
  --network-id mainnet-fastnear \
  --gas 100000000000000 \
  --deposit 0.000000000000000000000001
```

#### 3. Verify Configuration

```bash
# View all fees
near contract call-function as-read-only genaaaa-identyclaw-com.near get_fees \
network-config mainnet now

# View complete configuration
near contract call-function as-read-only genaaaa-identyclaw-com.near get_config \
  network-config mainnet-fastnear now
```
---

### Upgrading an Existing Contract

The upgrade process uses a time-locked mechanism for security:

**Using the deploy script** (handles everything automatically):
```bash
./scripts/deploy.sh your-account.near mainnet-fastnear
```

**Manual upgrade process**:

```bash
# Step 1: Propose upgrade
near call your-account.near propose_upgrade '{}' \
  --use-account your-account.near \
  --network-id mainnet-fastnear \
  --gas 100000000000000 \
  --deposit 0

# Step 2: Wait for upgrade delay (default: 24 hours, configurable via set_upgrade_delay)
# Check remaining time:
near view your-account.near get_upgrade_status \
  network-config mainnet-fastnear now

# Step 3: Finalize upgrade
near call your-account.near finalize_upgrade '{}' \
  --use-account your-account.near \
  --network-id mainnet-fastnear \
  --gas 100000000000000 \
  --deposit 0

# Step 4: Deploy new contract code
near contract deploy your-account.near \
  use-file ./target/near/rodit_near.wasm \
  with-init-call upgrade \
  json-args '{}' \
  prepaid-gas '30.0 Tgas' \
  attached-deposit '0 NEAR' \
  network-config mainnet-fastnear \
  sign-with-legacy-keychain \
  send

# Step 5: Resume contract
near call your-account.near resume_contract '{}' \
  --use-account your-account.near \
  --network-id mainnet-fastnear \
  --gas 100000000000000 \
  --deposit 0.000000000000000000000001
```

---

### Troubleshooting

**Issue**: `Failed to get network config`
- **Solution**: Check the network name spelling (e.g., `mainnet` not `mainnnet`)

**Issue**: `Failed to fetch access key list`
- **Solution**: Verify credentials exist in `~/.near-credentials/mainnet/your-account.near.json`
- **Solution**: Try a different RPC endpoint (e.g., `mainnet-fastnear` instead of `mainnet`)

**Issue**: `error while sending payload`
- **Solution**: RPC endpoint may be down or rate-limited, try alternative endpoints:
  - `mainnet-fastnear`
  - `mainnet-lava`
  - Custom RPC URL

**Issue**: Interactive prompts during deployment
- **Solution**: Pre-configure network connections or use existing ones like `mainnet-fastnear`
- **Solution**: The deploy script now uses `sign-with-legacy-keychain` to avoid keychain prompts

---

### Network Configuration

View available network connections:
```bash
near config show-connections
```

Add a custom network connection:
```bash
near config add-connection \
  --network-name mainnet \
  --connection-name my-mainnet \
  --rpc-url https://rpc.mainnet.near.org \
  --wallet-url https://app.mynearwallet.com/ \
  --explorer-transaction-url https://explorer.near.org/transactions/
```

### 5. Jump Start Your Server Account

In your API Endpoints and API Clients, install near and create an implicit account ID and a key pair:

```bash
near generate-key
```

**Output example**:
- Key pair with ed25519:BNcExLS7k84HswwFHpB49jZnh1y6bsRS7P51FVmeBBxs public key for an ACCOUNT "9a1de9b4aa4ddd4a3091f43f1de680a9f5405d70e8ca69c3fb5daa96b5cd1270"
- Resulting in the key pair stored in: `~/.near-credentials/testnet/9a1de9b4aa4ddd4a3091f43f1de680a9f5405d70e8ca69c3fb5daa96b5cd1270.json`
- From your NEAR wallet send some 0.01 Near to the newly generated implicit account ID to activate it

### 6. Input the Discernible Configuration

Input values for:
- **Number of clients**: No default value
- **API Provider**: No default value / IT CAN BE EMPTY
- **API Service Description**: No default value / IT CAN BE EMPTY
- **Date of Expiration of API Service**: 1 year in the future from today / IT CAN BE EMPTY
- **Date of Start of API Service**: today
- **IPv4 addresses range of the API clients**: 10.0.0.1/24
- **Port where the API server listens**: A random number between 49152 and 65535
- **DNS server IPv4 address**: No default value / IT CAN BE EMPTY
- **Initial IPv4 address for API clients**: 0.0.0.0/0, ::/0
- **IPv4 address of the API server where the clients connect**: No default value
- **Maximum KB per second of each API connection**: 100000
- **Private key in Base58 of the server for signatures**: No default value
- **Implicit account of the service provider in HEX**: No default value

---

## Contract Architecture

The RODiT contract is structured as a modular Rust smart contract with the following components:

### File Structure

```
src/
├── lib.rs              # Main contract logic and state
├── token_validation.rs # Token metadata validation
├── events.rs           # NEP-297 event emission
├── storage.rs          # Storage cost management
└── upgrade.rs          # Time-locked upgrade mechanism
```

### Contract State (`Contract` struct)

The main contract state includes:

```rust
pub struct Contract {
    pub owner_id: AccountId,                                    // Contract owner
    pub tokens_per_owner: LookupMap<AccountId, Vector<String>>, // Owner → token IDs
    pub tokens_by_id: LookupMap<String, Token>,                 // Token ID → token
    pub token_metadata_by_id: UnorderedMap<String, TokenMetadata>, // Token ID → metadata
    pub metadata: RoditContractMetadata,                        // Contract metadata
    pub status: ContractStatus,                                 // Active/Paused/Upgrading
    pub stats: ContractStats,                                   // Supply, timestamps
    pub authorized_signers: UnorderedSet<Vec<u8>>,             // Ed25519 public keys
    pub upgrade_config: ContractUpgrade,                        // Upgrade state
    pub fees: ContractFees,                                     // Fee configuration
    pub mint_rate_limits: LookupMap<AccountId, Vec<u64>>,      // Rate limiting
    pub minting_permanently_disabled: bool,                     // Irreversible kill switch
}
```

### Key Constants

Defined in `src/lib.rs`:

- `RODIT_METADATA_SPEC`: `"Discernible-genaaaa-identyclaw-com-20260427"` - Contract version
- `CONTRACT_NAME`: `"genaaaa-identyclaw-com"` - Issuer identifier
- `DEFAULT_INITIALIZE_FEE`: 0.05 NEAR - Default initialization fee (covers one transfer + gas)
- `DEFAULT_CONTRACT_FEE_PERCENTAGE`: 1% - Default contract fee
- `RATE_LIMIT_WINDOW`: 7200 seconds (2 hours)
- `MAX_MINTS_PER_WINDOW`: 200 mints per account per 2-hour window
- `CONTRACT_CAPACITY`: 50400 tokens - Maximum recommended supply for capacity tracking

### Core Data Types

**ContractStatus** (enum):
```rust
pub enum ContractStatus {
    Active,      // Normal operations
    Paused,      // Operations suspended
    Upgrading    // Upgrade in progress
}
```

**TokenMetadata** (struct):
```rust
pub struct TokenMetadata {
    pub openapijson_url: String,              // OpenAPI specification URL
    pub not_after: String,                    // Expiration date
    pub not_before: String,                   // Start date
    pub max_requests: String,                 // Request limit
    pub maxrq_window: String,                 // Time window for limits
    pub webhook_url: String,                  // Webhook endpoint
    pub webhook_cidr: String,                 // Webhook IP restrictions
    pub userselected_dn: String,              // User-selected Distinguished Name (RFC 2253-style)
    pub allowed_cidr: String,                 // Allowed IP ranges
    pub allowed_iso3166list: String,          // Allowed countries
    pub jwt_duration: String,                 // JWT validity period
    pub permissioned_routes: String,          // JSON of allowed routes
    pub subjectuniqueidentifier_url: String,  // Subject identifier
    pub serviceprovider_id: String,           // Service provider ID
    pub serviceprovider_signature: String,    // Provider signature
}
```

### Main Functions

#### Token Lifecycle

1. **`rodit_mint()`** - Create new tokens
   - Validates metadata fields
   - Checks rate limits
   - Verifies Ed25519 signature on fee data
   - Handles storage deposits and fees
   - Emits mint event

2. **`rodit_transfer()`** - Transfer tokens
   - Requires 0.01 NEAR deposit (funds transfer storage costs)
   - Validates ownership
   - Updates state atomically
   - Emits transfer event

3. **`rodit_burn()`** - Destroy tokens
   - Requires 1 yoctoNEAR deposit
   - Refunds storage costs
   - Updates supply
   - Emits burn event

#### Query Functions

- `rodit_token(token_id)` - Get single token with metadata
- `rodit_tokens(from_index, limit)` - Paginated token list
- `rodit_tokens_for_owner(account_id, from_index, limit)` - Owner's tokens
- `rodit_supply_for_owner(account_id)` - Token count per owner
- `rodit_total_supply()` - Total token count
- `rodit_metadata()` - Contract metadata
- `get_contract_status()` - Current contract status
- `get_contract_stats()` - Supply and timestamps
- `get_fees()` - Current fee configuration
- `get_config()` - Complete contract configuration
- `is_minting_permanently_disabled()` - Check if minting is permanently disabled

#### Administrative Functions

**Contract Management**:
- `pause_contract()` - Suspend operations (owner only)
- `resume_contract()` - Resume operations (owner only)
- `recover_token(token_id, destination)` - Recover lost tokens (owner only)
- `disable_minting_permanently()` - Permanently disable minting (irreversible, persists across upgrades)

**Upgrade Management** (time-locked):
- `propose_upgrade()` - Start upgrade process (configurable delay, default 24 hours)
- `cancel_upgrade()` - Cancel pending upgrade
- `finalize_upgrade()` - Complete upgrade after delay
- `get_upgrade_status()` - Check remaining time
- `upgrade()` - Migration function called during deployment

**Signer Management**:
- `add_authorized_signer(public_key_hex)` - Add Ed25519 public key
- `remove_authorized_signer(public_key_hex)` - Remove public key

**Fee Management**:
- `set_initialize_fee(new_fee)` - Update initialization fee
- `set_contract_fee_percentage(new_percentage)` - Update contract fee (0-10%)
- `set_storage_cost_per_byte(new_cost)` - Update storage cost

### Security Patterns

1. **Checks-Effects-Interactions**: All state changes happen before external calls
2. **Reentrancy Protection**: State updates complete before Promise calls
3. **Arithmetic Safety**: All arithmetic uses checked operations
4. **Access Control**: Owner-only functions use `assert_owner()`
5. **Rate Limiting**: Per-account mint limits prevent spam
6. **Input Validation**: Comprehensive validation in `token_validation.rs`
7. **1 yoctoNEAR Pattern**: Prevents function-call access key misuse

### Module Breakdown

**`token_validation.rs`**:
- Validates all token metadata fields
- Checks URL formats, date formats, CIDR notation
- Validates JSON structures for permissioned routes

**`events.rs`**:
- NEP-297 compliant event emission
- Events: mint, transfer, burn, recover, signer_added, signer_removed, contract_status_change, minting_disabled, capacity (at 5% thresholds above 50%)

**`storage.rs`**:
- Calculates storage costs
- Handles fee distribution
- Manages storage deposits and refunds

**`upgrade.rs`**:
- Time-locked upgrade state machine
- Configurable delay (default 24 hours, adjustable via `set_upgrade_delay`)
- Prevents unauthorized upgrades

### Roles

- **Contract Owner**: Deploys, configures, and manages the contract lifecycle
- **Token Holders**: Own, transfer, and burn tokens
- **Authorized Signers**: Sign fee data for minting operations
- **Integrators**: Query contract data via view functions

### Core Types

**In `src/lib.rs`**:
- `Token` with `owner_id: AccountId`
- `TokenMetadata` with API-policy fields (e.g., `openapijson_url`, `permissioned_routes`, `jwt_duration`, `serviceprovider_id`)
- `JsonToken` view wrapper (token_id, owner_id, metadata)
- `RoditContractMetadata` with embedded JSON-LD context `DID_WBA_JSON_LD`
- `ContractStatus`: `Active | Paused | Upgrading`
- `ContractStats`: `created_at`, `last_updated_at`, `total_supply`

### Storage Layout

**In `src/lib.rs`**:
- `tokens_by_id: LookupMap<String, Token>`
- `token_metadata_by_id: UnorderedMap<String, TokenMetadata>`
- `tokens_per_owner: LookupMap<AccountId, Vector<String>>` (ordered per owner)
- `authorized_signers: UnorderedSet<Vec<u8>>`
- `upgrade_config: upgrade::ContractUpgrade`
- `mint_rate_limits: LookupMap<AccountId, Vec<u64>>`

### Code Layout

- **`src/lib.rs`**: Main contract, state, endpoints, and views
- **`src/events.rs`**: NEP-297-style event emitters
- **`src/storage.rs`**: Storage and fee handling (`handle_account_fees_and_storage()`)
- **`src/token_validation.rs`**: Metadata validation for minting
- **`src/upgrade.rs`**: Time-locked upgrade configuration and helpers

### Contract Constants

- `RODIT_METADATA_SPEC = "Discernible-genaaaa-identyclaw-com-20260427"`
- Issuer URL: `"genaaaa-identyclaw-com"`

---

## Token Metadata Guide

### TokenMetadata Structure

All fields are strings on-chain for robust, uniform serialization:

- **`openapijson_url`**: URL to the OpenAPI (or equivalent) JSON describing the signing/API service
- **`not_after`**: Expiration date in `YYYY-MM-DD` (use `1970-01-01` to indicate no limit)
- **`not_before`**: Activation date in `YYYY-MM-DD`
- **`max_requests`**: Integer as string (0 = unlimited)
- **`maxrq_window`**: Integer as string representing the rate-window seconds (0 = unlimited window)
- **`webhook_url`**: HTTPS endpoint to receive event callbacks
- **`webhook_cidr`**: CIDR(s) allowed to deliver webhooks
- **`userselected_dn`**: User-selected Distinguished Name in RFC 2253-style format (see [Distinguished Name Format](#distinguished-name-format))
- **`allowed_cidr`**: CIDR(s) allowed for runtime usage (environment-bound)
- **`allowed_iso3166list`**: JSON string, e.g. `{"allow":["WLD"]}` indicating country policy
- **`jwt_duration`**: Integer as string; JWT validity seconds (0 = unlimited)
- **`permissioned_routes`**: JSON string describing entity/method permissions
- **`subjectuniqueidentifier_url`**: URL pointing to a stable identity/subject descriptor for the token's subject
- **`serviceprovider_id`**: An internal identifier string for the issuing service
- **`serviceprovider_signature`**: Issuer's signature over fee/issuance data

### Distinguished Name Format

The `userselected_dn` field uses an RFC 2253-style format with custom attributes. This allows users to encode identity and contact information in a structured, validated format.

#### Format

```
NNSWF=NameNotSharedWithFamily,NSWF=NameSharedWithFamily,ContactURI=scheme:authority:identifier,taxRes=XX,...
```

#### Supported Attributes

| Attribute | Required | Description | Format | Example |
|-----------|----------|-------------|--------|---------|
| **NNSWF** | **Yes** | Name Not Shared With Family (given name) | UTF-8, 1-50 chars | `John` |
| NSWF | No | Name Shared With Family (surname) | UTF-8, max 50 chars | `Smith` |
| ContactURI | No | Generic identifier | `scheme:authority:identifier` | `twitter:x.com:user` |
| taxRes | No | Tax residence country | ISO 3166-1 alpha-2 | `US`, `GB`, `DE` |
| inceptDateTime | No | Incept date/time | `YYYYMMDDHHMMSSZ` or `YYYY-MM-DD` or `-YYYY...-MM-DD` | `19900315120000Z`, `2026-01-01`, `-0044-03-15` |
| inceptPlace | No | Incept place | Plus Code | `9F4MGCH7+R6` |
| taxCode | No | Tax code/ID | Alphanumeric, max 30 chars | `123-45-6789` |
| address | No | Contact address | Plus Code | `87G8Q23F+XF` |
| Creature | No | Descriptive label | Printable UTF-8, max 50 chars | `Friendly Being` |
| AvatarURL | No | Avatar media URL | HTTPS URL | `https://example.com/avatar.png` |
| EmojiURL | No | Emoji asset URL | HTTPS URL | `https://example.com/emoji.svg` |

#### ContactURI Attribute Format

The `ContactURI` attribute uses a flexible `scheme:authority:identifier` format to represent identifiers across different systems:

| Type | Example |
|------|---------|
| Twitter/X | `twitter:x.com:username` |
| Email | `email:gmail.com:user` |
| Telegram | `telegram:telegram.com:username` |
| Phone | `phone:ES:34683493049` |
| LinkedIn | `linkedin:linkedin.com:userid` |
| GitHub | `github:github.com:username` |

#### Plus Code Format

Plus Codes (Open Location Codes) are used for `inceptPlace` and `address` attributes:
- Format: `8FVC9G8F+6W` (area code + local code)
- Reference: https://plus.codes/

#### Incept Date Formats

The `inceptDateTime` accepts either:
- X.509 GeneralizedTime: `YYYYMMDDHHMMSSZ` (example: `19900315120000Z`)
- Date text: `YYYY-MM-DD` (example: `2026-01-01`)
- BCE date text: `-YYYY...-MM-DD` (example: `-0044-03-15`)

#### Escaping Special Characters

RFC 2253 special characters must be escaped with backslash:
- Characters: `, + " \ < > ; = #`
- Example: `NSWF=Smith\, Jr.` for surname "Smith, Jr."

#### Examples

**Minimal (required field only):**
```
NNSWF=Alice
```

**With contact information:**
```
NNSWF=John,NSWF=Smith,ContactURI=email:gmail.com:jsmith,taxRes=US
```

**Full format:**
```
NNSWF=John,NSWF=Smith,ContactURI=twitter:x.com:jsmith,taxRes=US,inceptDateTime=19900315120000Z,inceptPlace=9F4MGCH7+R6,taxCode=123-45-6789,address=87G8Q23F+XF,Creature=Friendly Being,AvatarURL=https://example.com/avatar.png,EmojiURL=https://example.com/emoji.svg
```

#### Validation Rules

- Maximum total DN length: 1024 bytes
- Only `NNSWF` is required; all other attributes are optional
- Unknown attributes are allowed for extensibility
- Empty DN string is valid (no identity information provided)

### Token Profiles

#### 1) Root RODiT (mint root)
- **Environment**: Private Server / Private network
- **Purpose**: Top-level authority for a service provider

**Key Defaults**:
- `not_after`: `1970-01-01` (no limit)
- `max_requests`: `0` (no limit)
- `allowed_cidr`: `0.0.0.0/0` for unconstrained lab testing
- `jwt_duration`: `0` (no limit)
- `serviceprovider_id`: `bc=near.org;sc=genaaaa-identyclaw-com.near;id=<token_id>`

#### 2) Server RODiT (mint server)
- **Environment**: Private network
- **Purpose**: Server-side token used to authorize issuance/operations for client tokens

**Key Defaults**:
- `not_after`: `1970-01-01` (no limit)
- `jwt_duration`: `3600`
- Inherits `serviceprovider_id` from root

#### 3) Client RODiT (mint client)
- **Environment**: Public Internet
- **Purpose**: End-client/API-consumer token tied to actual API routing and limits

**Key Defaults**:
- `max_requests`: Numeric as string (has a cost)
- `maxrq_window`: Numeric as string (has a cost)
- `jwt_duration`: `3600` (policy-driven)
- `webhook_url`: `https://not-set.example.com/webhook` if unused

### JSON Examples

#### Root Example
```json
{
  "openapijson_url": "https://root.internal.example/api-docs",
  "not_after": "1970-01-01",
  "not_before": "2026-08-29",
  "max_requests": "0",
  "maxrq_window": "0",
  "webhook_url": "https://not-set.example.com/webhook",
  "webhook_cidr": "0.0.0.0/0",
  "userselected_dn": "NNSWF=RootAdmin",
  "allowed_cidr": "0.0.0.0/0",
  "allowed_iso3166list": "{\"allow\":[\"WLD\"]}",
  "jwt_duration": "0",
  "permissioned_routes": "{\"entities\":{\"name\":\"thing\",\"methods\":{\"/crud/onemethod\":\"+0\",\"/crud/anothermethod\":\"+0\"}}}",
  "subjectuniqueidentifier_url": "https://root.internal.example/subject",
  "serviceprovider_id": "bc=near.org;sc=genaaaa-identyclaw-com.near;id=<ROOT_TOKEN_ID>",
  "serviceprovider_signature": "<signature>"
}
```

#### Client Example
```json
{
  "openapijson_url": "https://api.public.example/api-docs",
  "not_after": "1970-01-01",
  "not_before": "2026-08-29",
  "max_requests": "100000",
  "maxrq_window": "86400",
  "webhook_url": "https://not-set.example.com/webhook",
  "webhook_cidr": "203.0.113.0/24",
  "userselected_dn": "NNSWF=ClientApp,ContactURI=email:example.com:client,taxRes=US,Creature=Friendly Bot",
  "allowed_cidr": "203.0.113.0/24",
  "allowed_iso3166list": "{\"allow\":[\"WLD\"]}",
  "jwt_duration": "3600",
  "permissioned_routes": "{\"entities\":{\"name\":\"thing\",\"methods\":{\"/crud/onemethod\":\"+0\",\"/crud/anothermethod\":\"+0\"}}}",
  "subjectuniqueidentifier_url": "https://subjects.example/clients/123",
  "serviceprovider_id": "bc=near.org;sc=genaaaa-identyclaw-com.near;id=<ROOT_OR_SERVER_TOKEN_ID>",
  "serviceprovider_signature": "<signature>"
}
```

### Operational Layers

- **Portal Sanctum FE**: Root profile inputs (operator UI), authenticates to Signroot
  - URL: https://testnet-serverfe.discernible.net:6443/
- **Signroot**: Root RODiT ("mint root"), produces serviceprovider_id and signature
  - URL: https://dev-api.discernible.net:8443
- **Server FE**: Server RODiT ("mint server"), authenticates to Sanctum
  - URL: https://testnet-serverfe.discernible.net:2443/
- **Signserver**: Server RODiT issuance (backend signer)
  - URL: https://dev-api.discernible.net:8443
- **Client FE**: Client RODiT ("mint client"), authenticates to Server
  - URL: mint.APIURL:4443
- **Signclient**: Client RODiT issuance (backend signer), sanitizes permissioned_routes
  - URL: sign.APIURL:8443
- **Signportal**: Client onboarding via Portal
  - URL: https://testnet-clientfe.discernible.net:6443/

---

## Security Features

### Security Fixes Applied

#### ✅ Signature Binding to Parameters (CRITICAL)
- Fee signature is bound to function parameters `token_id`, `mintingfeeaccount`, `mintingfee_value`, and optional `owneraccount_id`
- Contract double-checks the caller-provided `mintingfee_value`, signed JSON payload, and attached deposit all match
- Prevents replay of signed fee payloads across different minting operations while preserving existing caller expectations
- Verifies `token_id`, `mintingfeeaccount`, and `owneraccount_id` match before signature verification

#### ✅ 1 Yocto Guards (HIGH)
- All state-changing functions now require 1 yocto deposit
- Prevents misuse with function-call access keys
- Applied to: transfer, burn, recover, signer management, fee management, pause/resume

#### ✅ Rate-Limit Storage Leak Fixed (HIGH)
- Changed from `Vector<u64>` to `Vec<u64>` to eliminate storage leaks
- Eliminates orphaned storage and reduces storage costs per account

#### ✅ Self-Transfer Removed (MEDIUM)
- Removed redundant transfer of contract fees to itself
- Saves ~2.5 Tgas per mint operation

#### ✅ JSON-LD Context Fixed (MEDIUM)
- Removed JavaScript-style comments from `DID_WBA_JSON_LD` constant
- Now parseable by standard JSON parsers

#### ✅ Configuration Introspection Added (MEDIUM)
- New `get_config()` view function
- Returns contract account ID, owner, status, version, signer count, and fee configuration
- Helps prevent misconfiguration issues (e.g., adding signers to wrong contract)

### Security Improvements

#### ✅ Upgrade Delay Enhancement (Done)
- Default upgrade delay is now 24 hours (86400 seconds)
- Minimum allowed delay is also 24 hours

#### 🚧 Conditional Debug Logging (Deferred)
- Goal: gate verbose logging behind `#[cfg(debug_assertions)]`
- Current builds retain existing logging behavior for compatibility
- Re-enable once deployment story is settled

#### ✅ Configurable Fee System (MEDIUM)
- **ContractFees struct**: Stores configurable fee values
- **Fee management functions**:
  - `set_initialize_fee()`: Update initialization fee (0.00001 - 1 NEAR)
  - `set_contract_fee_percentage()`: Update contract fee (0% - 10%)
  - `set_storage_cost_per_byte()`: Update storage costs (0.000001 - 0.0001 NEAR)
  - `get_fees()`: View current fee configuration

#### ✅ Rate Limiting System (HIGH)
- **Rate limit window**: 2 hours (7200 seconds)
- **Maximum mints per window**: 200 mints per account
- **Automatic cleanup**: Old timestamps are removed from tracking
- Prevents spam attacks and abuse

#### ✅ Irreversible Minting Kill Switch (CRITICAL)
- **Function**: `disable_minting_permanently()` - Owner-only, cannot be reversed
- **Persistence**: State survives contract upgrades (field is preserved in the `upgrade()` migration)
- **Enforcement**: All minting attempts fail immediately if disabled
- **Event**: `rodit_minting_disabled` emitted when activated
- **Use case**: Emergency protocol halt or service discontinuation

#### ✅ Capacity Threshold Logging (MEDIUM)
- **Stateless tracking**: No persistent state required, calculated on each mint
- **Thresholds**: Events emitted at 50%, 55%, 60%, 65%, 70%, etc. utilization
- **Calculation**: Integer percentage = `(total_supply * 100) / CONTRACT_CAPACITY`
- **Emission logic**: Only emits when crossing a new 5% threshold above 50%
- **Event payload**: Includes total_supply, capacity, percentage_used, and threshold_percent
- **Capacity constant**: 50400 tokens (configurable via CONTRACT_CAPACITY)

#### ✅ Storage Cost Management (MEDIUM)
- **Automatic storage calculation**: Storage costs calculated from actual usage during minting
- **Included in minting fee**: No pre-deposit required
- **Direct refunds on burn**: Storage refunded directly to the user when tokens are burned
- **Transparent tracking**: Storage usage is logged
- **Transfer deposit**: 0.01 NEAR required on each transfer (retained by contract for storage)

#### ✅ Enhanced Input Validation (MEDIUM)
- **URL Validation**: Enforces HTTPS-only, validates domain structure
- **Date Validation**: Validates YYYY-MM-DD format, checks year/month/day ranges
- **CIDR Validation**: Validates CIDR notation format, checks IP octet ranges
- **Numeric Validation**: Prevents leading zeros, ensures valid u64 range

---

## Fee System Guide

### Overview

The RODiT contract implements a configurable fee system that allows the contract owner to adjust costs for initialization, contract operations, and storage. This section explains how the fee system works and how to manage it.

### 1. Fee Structure (ContractFees)

The contract stores three configurable fees in the `fees` field:

```rust
pub struct ContractFees {
    pub initialize_fee: u128,        // Fee paid to implicit account
    pub contract_fee_percentage: u128, // Percentage kept by contract (1-10%)
    pub storage_cost_per_byte: u128,  // Cost per byte of storage
}
```

### 2. Default Values (Set at Contract Initialization)

When the contract is deployed via `init()`, these defaults are set:

- **`initialize_fee`**: 0.05 NEAR (50,000,000,000,000,000,000,000 yoctoNEAR)
- **`contract_fee_percentage`**: 1%
- **`storage_cost_per_byte`**: 0.00001 NEAR per byte

### 3. How to Configure Fees (Owner-Only Functions)

As the contract owner, you can update these fees using three functions:

#### a) Update Initialize Fee

```bash
near call YOUR_CONTRACT.testnet set_initialize_fee \
  '{"new_fee": "200000000000000000000"}' \
  --accountId YOUR_OWNER_ACCOUNT.testnet \
  --deposit 0.000000000000000000000001
```

- **Range**: 0.00001 NEAR to 1 NEAR
- **Purpose**: Fee paid to the implicit account when minting

#### b) Update Contract Fee Percentage

```bash
near call YOUR_CONTRACT.testnet set_contract_fee_percentage \
  '{"new_percentage": "2"}' \
  --accountId YOUR_OWNER_ACCOUNT.testnet \
  --deposit 0.000000000000000000000001
```

- **Range**: 0% to 10%
- **Purpose**: Percentage of remaining funds kept by the contract

#### c) Update Storage Cost Per Byte

```bash
near call YOUR_CONTRACT.testnet set_storage_cost_per_byte \
  '{"new_cost": "15000000000000000000"}' \
  --accountId YOUR_OWNER_ACCOUNT.testnet \
  --deposit 0.000000000000000000000001
```

- **Range**: 0.000001 NEAR to 0.0001 NEAR per byte
- **Purpose**: Cost per byte of on-chain storage

### 4. How to View Current Fees

View current fee configuration:

```bash
near view YOUR_CONTRACT.testnet get_fees
```

Or use the comprehensive config view (includes current `fees`, compile-time `fee_defaults`, `fee_bounds`, and `transfer_deposit_yocto`):

```bash
near view YOUR_CONTRACT.testnet get_config
```

### 5. How Fees Are Used in Minting

When someone calls `rodit_mint()`, the `handle_account_fees_and_storage()` function uses these configurable values to calculate and distribute fees:

1. **Storage Cost**: `storage_cost_per_byte × bytes_used`
2. **Initialize Fee**: Transferred to the implicit account
3. **Contract Fee**: `(remaining_after_storage_and_init) × contract_fee_percentage / 100`
4. **Provider Fee**: Whatever remains goes to the minting fee account

**Example Fee Calculation**:
```
Total deposit: 1.0 NEAR
- Storage cost: 0.05 NEAR (based on token size)
- Initialize fee: 0.05 NEAR (configurable; covers one transfer + gas)
- Contract fee: 0.009 NEAR (1% of 0.9 NEAR remaining)
- Provider fee: 0.891 NEAR (remainder)
```

### 6. Security Features

The fee system includes multiple security protections:

- ✅ **Owner-only**: Only the contract owner can change fees
- ✅ **Bounds checking**: Fees must be within safe ranges
- ✅ **1 yoctoNEAR deposit**: Prevents misuse with function-call access keys
- ✅ **Overflow protection**: All calculations check for overflows
- ✅ **Transparent tracking**: All fee payments emit events for auditing

### 7. Fee Management Best Practices

**Initial Setup**:
1. Deploy contract with default fees
2. Monitor actual storage costs and usage patterns
3. Adjust fees based on real-world data

**Ongoing Management**:
- Review fees periodically as NEAR price fluctuates
- Keep `initialize_fee` low enough to encourage adoption
- Set `contract_fee_percentage` to cover operational costs
- Adjust `storage_cost_per_byte` if NEAR storage costs change

**Before Changing Fees**:
- Announce changes to users in advance
- Use `get_config()` to verify current settings
- Test new fee values on testnet first
- Monitor the impact after changes

---

## API Reference

Machine-readable **NEAR ABI** for this contract: [`docs/abi-contract.json`](docs/abi-contract.json).

Regenerate it after changing public methods or types:

```bash
./scripts/generate-contract-api.sh
```

Deploy builds may still use `--no-abi` so the on-chain WASM stays lean; ABI docs are a separate artifact.

### Fee Management Functions

#### Set Initialize Fee
```bash
near call <contract_id> set_initialize_fee '{"new_fee": "50000000000000000000000"}' --accountId <owner_account>
```
**Range**: 0.00001 NEAR to 1 NEAR (in yoctoNEAR)

#### Set Contract Fee Percentage
```bash
near call <contract_id> set_contract_fee_percentage '{"new_percentage": 2}' --accountId <owner_account>
```
**Range**: 0% to 10%

#### Set Storage Cost Per Byte
```bash
near call <contract_id> set_storage_cost_per_byte '{"new_cost": "10000000000000000000"}' --accountId <owner_account>
```
**Range**: 0.000001 NEAR to 0.0001 NEAR (in yoctoNEAR)

#### View Current Fees
```bash
near view <contract_id> get_fees
```

### Rate Limiting Functions

#### Check Remaining Mints
```bash
near view <contract_id> get_remaining_mints '{"account_id": "user.testnet"}'
```
**Returns**: Number of mints remaining in current 2-hour window (max 200)

**Rate Limit Details**:
- **Window**: 2 hours (7200 seconds)
- **Max mints per window**: 200 per account
- **Automatic**: Rate limit is checked automatically during minting

### Upgrade Management Functions

#### Propose Upgrade
```bash
near call <contract_id> propose_upgrade --accountId <owner_account>
```
**Note**: Starts the configured delay period (default 24 hours)

#### Check Upgrade Status
```bash
near view <contract_id> get_upgrade_status
```
**Returns**: Remaining seconds until upgrade can be finalized (or null if no upgrade pending)

#### Cancel Upgrade
```bash
near call <contract_id> cancel_upgrade --accountId <owner_account>
```

#### Finalize Upgrade
```bash
near call <contract_id> finalize_upgrade --accountId <owner_account>
```
**Note**: Can only be called after the configured delay period has elapsed

#### Set Upgrade Delay
```bash
near call <contract_id> set_upgrade_delay '{"new_delay": 172800}' --accountId <owner_account>
```
**Minimum**: 86400 seconds / 24 hours (no upper bound)

### Query Functions

#### Get Contract Status
```bash
near view <contract_id> get_contract_status
```
**Returns**: `Active`, `Paused`, or `Upgrading`

#### Get Contract Stats
```bash
near view <contract_id> get_contract_stats
```
**Returns**: Creation time, last update time, and total supply

#### View Authorized Signers
```bash
near view <contract_id> view_authorized_signers
```
**Returns**: Array of public key hex strings

#### Get Configuration
```bash
near view <contract_id> get_config
```
**Returns**: Contract account ID, owner, status, version, signer count, and fee configuration

### Token Operations

#### Mint Token
```bash
near call <contract_id> rodit_mint '{"token_id":"<token_id>","metadata":{...},"fee_data_json":"<fee_json>","fee_signature_base64url":"<signature>","mintingfee_account":"<account>","owneraccount_id":"<owner>"}' --accountId <account> --amount <fee>
```

#### Transfer Token
```bash
near call <contract_id> rodit_transfer '{"receiver_id":"<receiver>.testnet","token_id":"<token_id>","memo":null}' --accountId <owner_account> --amount 0.01
```

#### Burn Token
```bash
near call <contract_id> rodit_burn '{"token_id":"<token_id>"}' --accountId <owner_account> --depositYocto 1
```

#### View Token
```bash
near view <contract_id> rodit_token '{"token_id":"<token_id>"}'
```

#### View Tokens for Owner
```bash
near view <contract_id> rodit_tokens_for_owner '{"account_id":"<account_id>","from_index":"0","limit":10}'
```

#### View All Tokens
```bash
near view <contract_id> rodit_tokens '{"from_index":"0","limit":10}'
```

#### View Metadata JSON-LD
```bash
near view <contract_id> rodit_metadata_jsonld
```

### Event Schema (NEP-297 Style)

All events use this envelope:

```json
{
  "standard": "PENDING nepXXX",
  "version": "IdentityClaw-near.org-20260404",
  "event": "<event_name>",
  "data": [ { /* event-specific object */ } ]
}
```

**Event Types**:
- `rodit_mint`: Token minted
- `rodit_transfer`: Token transferred
- `rodit_burn`: Token burned
- `rodit_recover`: Token recovered
- `rodit_storage_payment`: Storage payment made
- `rodit_contract_fee`: Contract fee collected
- `rodit_provider_fee`: Provider fee collected
- `rodit_signer_added`: Authorized signer added
- `rodit_signer_removed`: Authorized signer removed
- `rodit_status_change`: Contract status changed

### Gas Cost Estimates

| Operation | Estimated Gas | Notes |
|-----------|--------------|-------|
| `rodit_mint` (with rate limit) | ~50-70 TGas | Includes rate limit check and storage |
| `rodit_burn` | ~10-15 TGas | Includes storage refund |
| `set_initialize_fee` | ~3-5 TGas | Owner-only, simple update |
| `get_remaining_mints` | <1 TGas | View function |
| `get_fees` | <1 TGas | View function |

**Note**: Gas costs in production (release mode) are lower due to removed debug logging.

---

## Deployment Notes

When `CONTRACT_NAME=genaaaa-identyclaw-com.near`, replacing `-` with `.` gives
`pub const CONTRACT_NAME: &str = "identityclaw.com";` where `identityclaw.com` is the controlling domain for the contract.

### Changing the Contract Account Name

The contract account name (e.g., `genaaaa-identyclaw-com.near`) is derived from a
small number of source-of-truth files. Most other files pick it up automatically.

#### What to edit (3 touch points)

| File | What to change | Propagates to |
|------|----------------|---------------|
| `account.env` | `CONTRACT_NAME=<name>.near` | `scripts/deploy.sh` (help text, default account), `scripts/monitor_contract.sh` (default account), `src/lib.rs` `CONTRACT_NAME` constant (via `build.rs` at compile time) |
| `Cargo.toml` | `name = "contract-<name>-near"` | `Cargo.lock` (auto-regenerated), wasm artifact filename (auto-derived by `scripts/deploy.sh`) |
| `src/lib.rs` | `RODIT_METADATA_SPEC` constant | Contains a versioned spec string with a date suffix; update when cutting a release |

#### Documentation-only references (no runtime effect)

These appear in `README.md` and in doc-comments in `src/token_validation.rs`.
They should be updated for accuracy but do not affect contract behaviour:

- `README.md` header (Contract Version, Example Account)
- `README.md` CLI examples (`get_fees`, `get_config`)
- `README.md` Key Constants tables
- `README.md` JSON examples (`serviceprovider_id`)
- `src/token_validation.rs` doc-comment examples for `validate_face_token_id`

For build and deploy instructions, see [Deployment Guide](#deployment-guide) above.

### Deployment Checklist

Use this list before every deploy or upgrade. Prefer testnet first.

**Before build**

- [ ] Working tree is clean, or the exact commit under review is recorded
- [ ] `Cargo.lock` matches the intended dependency set
- [ ] `account.env` is local-only (not tracked) if you use it for convenience
- [ ] Signer list for this environment is reviewed

**Build**

- [ ] Build with `./scripts/deploy.sh` or `cargo near build non-reproducible-wasm --no-abi`
- [ ] Record the WASM SHA-256 of the artifact you intend to deploy
- [ ] Confirm network selection is explicit (`NEAR_NETWORK_CONFIG`, a named connection, or an `rpc_url` argument). `scripts/deploy.sh` logs the `RPC selection` source

**Pre-upgrade / pre-deploy**

- [ ] `get_contract_status`, `get_config`, and `get_upgrade_status` look sane on the target account
- [ ] Upgrade delay is at least 24 hours on mainnet (`86400` seconds)
- [ ] Fee and minting status match operator intent
- [ ] The same artifact has been rehearsed on testnet when changing mainnet
- [ ] Compile in release mode when debug logs must be absent
- [ ] Run the test suite, including rate-limit and storage-refund checks

**Deploy / upgrade**

- [ ] Deploy or propose the upgrade with owner credentials, and attach 1 yoctoNEAR where the method requires it
- [ ] Wait the full upgrade delay before finalizing a mainnet upgrade
- [ ] Re-run `./scripts/deploy.sh verify <account> <network>` (or `status`) after the change

**Post-deploy**

- [ ] Spot-check mint, pause, and resume paths appropriate to the change
- [ ] Confirm authorized signers still match the intended set
- [ ] Archive the WASM hash and commit SHA in the operator log

### Migration from Previous Version

If upgrading from an older contract version:

1. **State Migration**: The `upgrade()` function handles state migration
2. **New Fields**: All new fields are initialized with safe defaults
3. **New Features**: Available immediately after upgrade

**Post-Upgrade Checklist**:
- [ ] Verify fees are set correctly: `get_fees`
- [ ] Check upgrade delay: `get_upgrade_status`
- [ ] Test rate limiting with a test mint
- [ ] Verify storage refunds work correctly on burn

---

## Troubleshooting

### "Rate limit exceeded" Error
**Solution**: Wait for the rate limit window to reset (up to 2 hours) or check remaining mints with `get_remaining_mints`.

### "Upgrade delay period has not passed" Error
**Solution**: Wait for the full configured delay period before calling `finalize_upgrade`. Check remaining time with `get_upgrade_status`.

### "Only the contract owner can call this function" Error
**Solution**: Fee management and upgrade functions can only be called by the contract owner account.

### "No authorized signers configured" Error
**Solution**: Ensure you're adding signers to the correct contract that the frontend actually calls. Check the contract address in your configuration files.

---

## Licensing & Compliance

- Licensed under the GNU Affero General Public License v3.0 only ([AGPL-3.0-only](LICENSE)).
- Copyright (c) 2026 Discernible IO.
- Questions: **rodit@identityclaw.com**

---

## Additional Resources

- **Security Documentation**: All security fixes and improvements documented above
- **Contract Source**: Review `src/lib.rs` for implementation details
- **Validation Logic**: See `src/token_validation.rs` for input validation
- **Event Logging**: See `src/events.rs` for NEP-297 event implementation
- **Storage Management**: See `src/storage.rs` for fee and storage handling
- **Upgrade System**: See `src/upgrade.rs` for time-locked upgrade mechanism

---

## Tips for Developers

1. **Testing**: Always test on testnet before mainnet deployment
2. **Monitoring**: Set up monitoring for rate limit violations
3. **Storage**: Storage costs are automatically handled in minting fees
4. **Fees**: Start with default fees and adjust based on usage patterns
5. **Upgrades**: Communicate upgrade proposals to users in advance
6. **Configuration**: Use `get_config()` to verify correct contract configuration
 
---

## Facial `token_id` Encoding and Mapping

This contract uses a compact facial `token_id` encoding for each minted token. The `token_id` is:

- 12 characters using position-specific safe character sets (no vowels or ambiguous letters)
- Positions **0–10**: indices for 11 facial categories (in fixed order)
- Position **11**: checksum letter

### Character Sets

Alternating character sets (no vowels or ambiguous letters):
- **CHARSET_EVEN**: `b, c, l, s, z, g` (6 chars) — positions 0, 2, 4, 6, 8, 10
- **CHARSET_ODD**: `d, f, h, j, k, m, n, p, q, r, t, v, w, x, y` (15 chars) — positions 1, 3, 5, 7, 9, 11 (checksum)

### Encoding rules

- For each category position `i` in `0..=10`:
  - Use the position-specific character set (EVEN or ODD) to encode the index
  - Index must be `<` the number of values in that category (see tables below)
- Position **11** (checksum):
  - Compute `sum_indices = Σ idx_i` for `i = 0..10`
  - Compute `checksum_index = sum_indices % 15` (CHARSET_ODD length)
  - Checksum letter is `CHARSET_ODD[checksum_index]`

### Category order (positions 0–10)

Categories are ordered by value count to optimize charset usage:

0. `overall_structure`  
1. `face_shape`  
2. `age_related`  
3. `regional_bone_structure`  
4. `lips`  
5. `hair_color`  
6. `eyebrow_style`  
7. `eyes`  
8. `skin_conditions`  
9. `skin_tones`  
10. `nose`  

### `overall_structure` (position 0, 3 values, uses CHARSET_EVEN: b,c,l,s,z,g)

| Index | Letter | Value        |
|-------|--------|--------------|
| 0     | b      | masculine    |
| 1     | c      | feminine     |
| 2     | l      | androgynous  |

### `face_shape` (position 1, 7 values, uses CHARSET_ODD: d,f,h,j,k,m,n,p,q,r,t,v,w,x,y)

| Index | Letter | Value                 |
|-------|--------|-----------------------|
| 0     | d      | oval-faced            |
| 1     | f      | round-faced           |
| 2     | h      | square-faced          |
| 3     | j      | rectangular-faced     |
| 4     | k      | heart-shaped-face     |
| 5     | m      | diamond-shaped-face   |
| 6     | n      | pear-shaped-face      |

### `age_related` (position 2, 4 values, uses CHARSET_EVEN: b,c,l,s,z,g)

| Index | Letter | Value        |
|-------|--------|--------------|
| 0     | b      | teenage      |
| 1     | c      | young-adult  |
| 2     | l      | middle-aged  |
| 3     | s      | senior       |

### `regional_bone_structure` (position 3, 12 values, uses CHARSET_ODD: d,f,h,j,k,m,n,p,q,r,t,v,w,x,y)

| Index | Letter | Value            |
|-------|--------|------------------|
| 0     | d      | Nordic           |
| 1     | f      | Mediterranean    |
| 2     | h      | Slavic           |
| 3     | j      | East-Asian       |
| 4     | k      | Southeast-Asian  |
| 5     | m      | South-Asian      |
| 6     | n      | West-African     |
| 7     | p      | East-African     |
| 8     | q      | Native-American  |
| 9     | r      | Polynesian       |
| 10    | t      | Middle-Eastern   |
| 11    | v      | Central-Asian    |

### `lips` (position 4, 5 values, uses CHARSET_EVEN: b,c,l,s,z,g)

| Index | Letter | Value           |
|-------|--------|-----------------|
| 0     | b      | thin-lips       |
| 1     | c      | full-lips       |
| 2     | l      | bow-shaped-lips |
| 3     | s      | wide-lips       |
| 4     | z      | downturned-lips |

### `hair_color` (position 5, 8 values, uses CHARSET_ODD: d,f,h,j,k,m,n,p,q,r,t,v,w,x,y)

| Index | Letter | Value        |
|-------|--------|--------------|
| 0     | d      | black-hair   |
| 1     | f      | brown-hair   |
| 2     | h      | auburn-hair  |
| 3     | j      | red-hair     |
| 4     | k      | blonde-hair  |
| 5     | m      | gray-hair    |
| 6     | n      | white-hair   |
| 7     | p      | bald         |

### `eyebrow_style` (position 6, 5 values, uses CHARSET_EVEN: b,c,l,s,z,g)

| Index | Letter | Value             |
|-------|--------|-------------------|
| 0     | b      | thick-eyebrows    |
| 1     | c      | thin-eyebrows     |
| 2     | l      | arched-eyebrows   |
| 3     | s      | straight-eyebrows |
| 4     | z      | unibrow           |

### `eyes` (position 7, 10 values, uses CHARSET_ODD: d,f,h,j,k,m,n,p,q,r,t,v,w,x,y)

| Index | Letter | Value               |
|-------|--------|---------------------|
| 0     | d      | deep-set-eyes       |
| 1     | f      | prominent-eyes      |
| 2     | h      | close-set-eyes      |
| 3     | j      | wide-set-eyes       |
| 4     | k      | almond-shaped-eyes  |
| 5     | m      | upturned-eyes       |
| 6     | n      | downturned-eyes     |
| 7     | p      | monolid-eyes        |
| 8     | q      | hooded-eyes         |
| 9     | r      | round-eyes          |

### `skin_conditions` (position 8, 5 values, uses CHARSET_EVEN: b,c,l,s,z,g)

| Index | Letter | Value      |
|-------|--------|------------|
| 0     | b      | freckled   |
| 1     | c      | scarred    |
| 2     | l      | wrinkled   |
| 3     | s      | clear      |
| 4     | z      | pockmarked |

### `skin_tones` (position 9, 7 values, uses CHARSET_ODD: d,f,h,j,k,m,n,p,q,r,t,v,w,x,y)

| Index | Letter | Value          |
|-------|--------|----------------|
| 0     | d      | fair-skinned   |
| 1     | f      | golden-skinned |
| 2     | h      | olive-skinned  |
| 3     | j      | bronze-skinned |
| 4     | k      | brown-skinned  |
| 5     | m      | dark-skinned   |
| 6     | n      | ruddy-skinned  |

### `nose` (position 10, 6 values, uses CHARSET_EVEN: b,c,l,s,z,g)

| Index | Letter | Value            |
|-------|--------|------------------|
| 0     | b      | straight-nose    |
| 1     | c      | aquiline-nose    |
| 2     | l      | upturned-nose    |
| 3     | s      | bulbous-nose     |
| 4     | z      | flat-bridged-nose|
| 5     | g      | pinched-nose     |

---

## Security Best Practices

### For Contract Operators

#### 1. **Credential Security**
- **Never commit private keys** to version control
- Store credentials in `~/.near-credentials/` with 600 permissions
- Run `./scripts/secure_credentials.sh` after creating/updating credentials
- Ensure `account.env` is in `.gitignore`

#### 2. **Deployment Security**
- Review the [Deployment Checklist](#deployment-checklist) before each deployment
- Test all changes on testnet first
- Use `./scripts/monitor_contract.sh` to verify deployment
- Document all configuration changes

#### 3. **Operational Security**
- Monitor contract status regularly: `./scripts/monitor_contract.sh`
- Review authorized signers periodically
- Keep deployment scripts updated
- Have emergency response plan ready

#### 4. **Emergency Procedures**
- Pause contract if issues detected: call `pause_contract` with 1 yoctoNEAR deposit
- Remove compromised signers immediately
- Document all security incidents
- Notify users of security-related changes

### Security Scripts

| Script | Purpose | Usage |
|--------|---------|-------|
| `scripts/secure_credentials.sh` | Set proper permissions on credential files | `./scripts/secure_credentials.sh` |
| `scripts/monitor_contract.sh` | Check contract status and configuration | `./scripts/monitor_contract.sh [account] [network]` |
| `scripts/list_authorized_signers.sh` | List on-chain fee-signer public keys | `./scripts/list_authorized_signers.sh [account] [network]` |
| `scripts/emergency_pause.sh` | Pause minting immediately | `./scripts/emergency_pause.sh [account] [network]` |

### Key Security Features

1. **Access Control**: Owner-only admin functions with 1 yoctoNEAR protection
2. **Rate Limiting**: 200 mints per 2-hour window per account
3. **Signature Verification**: Ed25519 signatures bound to parameters
4. **Time-Locked Upgrades**: Configurable delay (default 24 hours, adjustable via `set_upgrade_delay`)
5. **Arithmetic Safety**: All operations use checked math
6. **Reentrancy Protection**: Checks-effects-interactions pattern

### Reporting Security Issues

Do not open public GitHub issues for vulnerabilities in this contract or its operator scripts.

Email **rodit@identityclaw.com** with:

- Affected contract account and network (testnet or mainnet)
- A description of the issue and impact
- Steps to reproduce, or a proof of concept when it is safe to share
- A preferred contact for follow-up

Reports are acknowledged within a few business days, and a fix and disclosure timeline is coordinated from there.

In scope: on-chain logic under `src/`, operator scripts under `scripts/`, and committed CI configuration.

Out of scope unless they lead to a contract compromise: third-party NEAR RPC providers, wallets, or explorers; social engineering against operators; denial of service against public RPC endpoints.

---

## Suggested Improvements for Future Releases

The following enhancements are recommended for implementation in upcoming versions:

### 1. Permanent Minting Shutdown (Security)
- **Purpose**: Provide owner with irreversible "kill switch" to block unauthorized mints
- **Implementation**: Add `minting_closed: bool` field to contract state, initialize to `false`
- **Function**: `close_minting_forever()` (owner-only, 1 yocto guard) to flip flag once
- **Behavior**: `rodit_mint` aborts if flag is set; transfers, burns, and views unaffected
- **Benefit**: Prevents minting after security incident while keeping contract operational

### 2. Implicit Account Funding (Operational)
- **Purpose**: Ensure newly minted tokens show up in user wallets immediately
- **Implementation**:
  - Define `MIN_ACCOUNT_CREATION_TRANSFER = 0.00125 NEAR` (NEAR's implicit account minimum)
  - Set `DEFAULT_INITIALIZE_FEE` to this value
  - In fee handler, transfer `max(initialize_fee, MIN_ACCOUNT_CREATION_TRANSFER)` to recipient
- **Benefit**: Implicit accounts are created on first mint; tokens visible in wallets without manual funding

### 3. README Length Optimization (Documentation)
- **Purpose**: Reduce verbosity while retaining critical information
- **Changes**:
  - Consolidate metadata field examples into single table
  - Move detailed validation rules to separate `VALIDATION.md`
  - Shorten deployment examples to essential commands
  - Use collapsible sections for advanced topics
- **Benefit**: Faster onboarding; easier maintenance

---

## License

GNU Affero General Public License v3.0 only (AGPL-3.0-only). Copyright (c) 2026 Discernible IO. See [LICENSE](LICENSE).

---

**Last Updated**: 2026-05-11

<!-- discernible-io:product-links -->
## Links

Maintained by [Discernible](https://www.discernible.io/).

- **Product:** [discernible.io](https://www.discernible.io/)
- **Get a Passport:** [purchase.identyclaw.com](https://purchase.identyclaw.com) (buy once — no subscription)
- **Verify HOLA:** [verify.identyclaw.com](https://verify.identyclaw.com)
<!-- /discernible-io:product-links -->
