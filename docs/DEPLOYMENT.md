# Deploying Smart Contracts to Stellar Testnet

This guide provides step-by-step instructions for building, configuring, funding, and deploying the FacilPay Soroban smart contracts to the **Stellar Testnet** using the `stellar-cli`.

---

## Prerequisites & Setup

Ensure you have installed the necessary dependencies before starting:

* **Rust & Cargo**: Up to date (`rustup update`)
* **WASM Target**: `rustup target add wasm32-unknown-unknown`
* **Stellar CLI**: `cargo install --locked stellar-cli`

---

## Step 1: Configure Environment & Deployer Identity

### 1. Generate a Deployer Identity
Create a keypair called `alice` (or any label of your choice) to act as the contract deployer and administrator:

```bash
stellar keys generate alice --global

