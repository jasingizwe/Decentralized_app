ERC-20 Token DApp Documentation
Overview

This DApp (Decentralized Application) allows users to:

Connect their Ethereum wallet (e.g., MetaMask).

Check the balance of a specific ERC-20 token.

Transfer tokens to other Ethereum addresses.

The application is implemented in HTML, CSS, and JavaScript, using the Ethers.js library to interact with the Ethereum blockchain.

Structure
1. HTML Layout

Title: My ERC-20 TOKEN DAPP

Wallet Connection Section:

Button: Connect Wallet

Display: Your Address → Shows the connected wallet address

Token Balance Section:

Button: Get Balance

Display: Balance → Shows the ERC-20 token balance of the connected wallet

Token Transfer Section:

Input: Recipient address

Input: Amount to send

Button: Send

All these elements are wrapped in a styled container <div class="box">.

2. CSS Styling

Body:

Font: Times New Roman

Background: Light green (#e8f3e8)

Flexbox for center alignment

Box Container:

White background with rounded corners and shadow

Width: 450px, padding: 28px

Dark green border (#0a4d0a)

Buttons:

Full width, rounded corners, dark green background

Hover effect: slightly darker green

Inputs:

Full width with rounded borders

Light styling for user-friendly input fields

3. JavaScript Functionality
3.1 Initial Setup

provider: Ethereum provider from MetaMask

signer: Used to sign transactions

contract: Ethers.js contract instance

TOKEN_ADDRESS: The deployed ERC-20 token address

ABI: Minimal ERC-20 ABI to call balanceOf and transfer

const TOKEN_ADDRESS = "0x7f3be564f453318c8f7f4454a1042d400c463de3";
const ABI = [
  { "constant": true, "inputs": [{"name":"_owner","type":"address"}], "name": "balanceOf", "outputs": [{"name":"balance","type":"uint256"}], "type": "function" },
  { "constant": false, "inputs": [{"name":"_to","type":"address"},{"name":"_value","type":"uint256"}], "name": "transfer", "outputs": [{"name":"success","type":"bool"}], "type": "function" }
];

3.2 Wallet Connection

Checks if MetaMask (window.ethereum) is installed.

Requests wallet connection (eth_requestAccounts).

Initializes provider, signer, and contract objects.

Updates the UI with the connected wallet address.

document.getElementById("connectBtn").onclick = async () => {
  ...
};

3.3 Checking Token Balance

Retrieves the user address from signer.

Calls contract.balanceOf(address) to get the ERC-20 balance.

Updates the balance display.

document.getElementById("balanceBtn").onclick = async () => {
  ...
};

3.4 Transferring Tokens

Reads recipient address and amount from input fields.

Calls contract.transfer(to, amount) to initiate a token transfer.

Waits for transaction confirmation (tx.wait()).

Alerts the user on submission and successful completion.

document.getElementById("sendBtn").onclick = async () => {
  ...
};

Usage Instructions

Open the DApp in a browser with MetaMask installed.

Connect your wallet using the "Connect Wallet" button.

Check your token balance by clicking "Get Balance."

Transfer tokens:

Enter the recipient address.

Enter the amount to send.

Click "Send" and wait for confirmation.