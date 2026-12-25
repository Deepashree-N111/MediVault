# MediVault – Decentralized Healthcare Record Management System

MediVault is a secure medical record management application that combines blockchain technology, IPFS and Artificial Intelligence to support decentralized healthcare record storage and controlled access.

## Key Features

- **Patient Portal:** Upload and manage medical records.
- **Doctor Portal:** Access patient records with permission.
- **Encryption:** Encrypt medical documents using Fernet encryption.
- **IPFS Integration:** Store encrypted medical documents on IPFS.
- **Local Backup:** Store encrypted document copies in SQLite.
- **Access Control:** Patients can grant and revoke doctor access.
- **Blockchain Integration:** Smart contracts for access management.
- **AI Assistant:** Ask questions about medical records using Ollama.

## Technologies Used

- Python
- Streamlit
- SQLite
- Ollama
- IPFS
- Solidity
- Hardhat
- Web3
- Fernet Encryption

## Project Structure

    MediVault/
    +-- app.py
    +-- ipfs_helper.py
    +-- requirements.txt
    +-- .gitignore
    +-- .streamlit/
    +-- blockchain/
        +-- contracts/
        +-- ignition/
        +-- scripts/
        +-- package.json
        +-- hardhat.config.ts

## Installation

### 1. Clone the repository

    git clone https://github.com/Deepashree-N111/MediVault.git
    cd MediVault

### 2. Install Python dependencies

    pip install -r requirements.txt

### 3. Install and start Ollama

Download Ollama from https://ollama.com/

Pull the model:

    ollama pull phi3:mini

### 4. Install and start IPFS Desktop

Download IPFS Desktop from https://docs.ipfs.tech/install/ipfs-desktop/

Keep the local IPFS node running while using IPFS uploads.

### 5. Run the application

    streamlit run app.py

## Blockchain Setup

Navigate to the blockchain directory:

    cd blockchain

Install dependencies:

    npm install

Compile the smart contract:

    npx hardhat compile

## Important Notes

- Medical documents are encrypted before IPFS upload.
- The application also maintains an encrypted SQLite backup.
- Configure blockchain network credentials using environment variables.
- Never upload private keys, passwords, patient records or database files.
- This project is a demonstration and should undergo independent security review before real-world clinical use.

## Author

Developed as a Decentralized Healthcare Record Management project.
