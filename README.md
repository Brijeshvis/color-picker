# Color Picker

## Project Description
The Color Picker contract enables users to select and store their preferred colors on the Stellar blockchain. It allows addresses to pick and store colors, creating a permanent record of color preferences. This blockchain-based storage ensures that color selections cannot be lost or accidentally changed, making it ideal for applications that need to maintain user preferences or color settings permanently. The contract provides a simple and efficient way to store color data on-chain.

This contract is perfect for applications that need to maintain user preferences across sessions or devices. Whether you're building a design tool, a theme customization system, or a user profile application, this contract ensures that color preferences are stored permanently and cannot be lost. The decentralized nature means that preferences are not tied to a specific server or service, providing long-term reliability.

**Key Benefits:**
- **Permanent Storage**: Color preferences are stored permanently on the blockchain
- **No Data Loss**: Preferences cannot be lost or accidentally deleted
- **Cross-Platform**: Access preferences from any device or application
- **User Control**: Users have complete control over their color preferences
- **Decentralized**: No dependency on a central server or service
- **Cost-Effective**: Low storage costs for maintaining user preferences

![Contract Explorer](img/contract-explorer.png)

**Contract Address:** `CCIEDN5DSD4RUH2HZSXKDE3GLM6EUTDBIXZ5F74MKXFCKZQNMVHZ57D2`

**View on Stellar Expert:** [https://stellar.expert/explorer/testnet/contract/CCIEDN5DSD4RUH2HZSXKDE3GLM6EUTDBIXZ5F74MKXFCKZQNMVHZ57D2](https://stellar.expert/explorer/testnet/contract/CCIEDN5DSD4RUH2HZSXKDE3GLM6EUTDBIXZ5F74MKXFCKZQNMVHZ57D2)

## Features
- Simple getter function to retrieve color preferences
- Simple setter function to set color preferences
- Basic storage model using address-to-color mapping
- Minimal, gas-efficient logic

## Functions
- `set_color(address, color)` - Sets the selected color for an address
- `get_color(address)` - Returns the selected color for an address

## Building the Contract

To build use:
```bash
stellar contract build
```

## Deploy to Testnet
Run:

```bash
stellar contract deploy \
  --wasm target/wasm32v1-none/release/project-8.wasm \
  --source-account alice \
  --network testnet \
  --alias project-8
```


