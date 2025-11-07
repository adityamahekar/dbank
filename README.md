# 🏦DBank (Decentralised Bank) 
## Overview
- **DBank** is a decentralised banking web application built on the **Internet Computer (ICP)** platform.  
- It allows users to **Top-Up**, **Withdraw**, and **Check Balances** securely on the blockchain.  
- The backend is implemented in **Motoko**, while the frontend uses **HTML**, **CSS**, **JavaScript**, and **Node.js modules**.

## Note
- Interest rate: 1%
- Compounds: Every 1 second (demo speed)
- Purpose: Quick visual demo of compound growth, not real banking timing.
  
---

## Technologies Used

| Language / Tool | Description |
|------------------|-------------|
| Motoko | Smart contract backend on the Internet Computer and to create Canister |
| HTML | Defines the structure of the frontend |
| CSS | Styles and layouts the user interface |
| JavaScript | Adds interactivity and communicates with the backend canister |
| Node Modules | Provides dependencies and Webpack configuration |

---

## Features
- Top-Up funds to your decentralised account  
- Withdraw funds securely  
- Refresh the page to check the updated balance  
- Automatic interest calculation using compound interest formula  

---

## Compound Interest Formula


![Formula](./imgg/fr.png)



| Symbol | Description |
|---------|-------------|
| A | Final Amount |
| P | Principal (Initial Deposit) |
| r | Interest Rate (in decimal) |
| n | Number of times interest is compounded per unit time |
| t | Time duration |

---

## ⚠️ Limitation
- The balance update may take **2–3 seconds** due to blockchain processing latency caused by the **update call in Motoko** (as update calls are asynchronous and take longer to finalize on the Internet Computer network).

---
## 🖼️ Project Screenshots

| DBank Home Page | Withdrawal Interface |
|-----------------|------------------|
| ![DB1](./imgg/db1.png) | ![DB2](./imgg/db2.png) |

|  Top-Up Interface| Updated Balance Display |
|-----------------|------------------|
| ![DB3](./imgg/db3.png) | ![DB4](./imgg/db4.png) |

---

## How to Run the Project

1. Install Dependencies [Server Terminal]
```bash
npm i
```
2. Make sure dfx is running  [Server Terminal]

```
dfx start --clean
```

3. Deploy the project  [Canister Terminal]
```
dfx deploy
```

4. Start NPM  [Canister Terminal]
```
npm start
```
5. Open in Browser

👉 http://localhost:8080/



