<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=shark&color=0:0b1f4b,55:0874f2,100:38bdf8&height=190&section=header&text=Payooo%20Mobile%20Bank%20App&fontSize=38&fontColor=ffffff&fontAlignY=40&desc=Mobile%20Financial%20Services%20(MFS)%20Web%20App%20%E2%80%A2%20Tailwind%20v4%20%2B%20DaisyUI%20v5&descAlignY=66&descSize=15" alt="Payooo Mobile Bank App Banner" width="100%" />
</p>

<p align="center">
  <a href="https://shariar-ahamed.github.io/payooo-mobile-bank-app/">
    <img src="https://img.shields.io/badge/Live_Demo-Launch_Payooo-0874F2?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4.1-38BDF8?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/DaisyUI-v5-5A0EF8?style=for-the-badge&logo=daisyui&logoColor=white" alt="DaisyUI v5" />
  <img src="https://img.shields.io/badge/JavaScript-ES6_DOM-F7DF1E?style=for-the-badge&logo=javascript&logoColor=141414" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Vite-v7.1-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite v7" />
</p>

---

## 💳 Overview

**Payooo Mobile Bank App** is a mobile-first **FinTech / Mobile Financial Services (MFS)** web application built with **Tailwind CSS v4**, **DaisyUI v5**, **Vite**, and **Vanilla JavaScript (ES6)**. Designed with a clean smartphone wallet interface (`max-w-lg`), it simulates core digital banking workflows including PIN-based authentication, live balance tracking, bank deposits (*Add Money*), agent withdrawals (*Cash Out*), and session logout.

---

## 🔑 Demo Login Credentials

Try the live application immediately at **[shariar-ahamed.github.io/payooo-mobile-bank-app](https://shariar-ahamed.github.io/payooo-mobile-bank-app/)**:

| Field | Demo Value |
| :--- | :--- |
| **Mobile Number** | `12345678912` |
| **4-Digit PIN** | `1234` |
| **Initial Wallet Balance** | `$45,000` |

---

## 🔄 Banking Workflow Architecture

```mermaid
flowchart LR
    A["🔐 Login Screen\n(index.html)"] -->|Valid Mobile & PIN| B["📱 Wallet Dashboard\n(home.html — $45,000)"]
    B --> C["💰 Add Money\n(AB / IFIC / Dutch Bangla)"]
    B --> D["💸 Cash Out\n(11-Digit Agent + Balance Guard)"]
    C --> E["⚡ Live Balance Update\n(setInnerText Helper)"]
    D --> E
    B -->|Log Out| A
```

---

## ✨ Core Features

| Module | Capabilities & Validation Logic |
| :--- | :--- |
| **🔐 Wallet Authentication** | Validates 11-digit mobile number (`12345678912`) and 4-digit PIN (`1234`) in `script.js` before granting dashboard access. |
| **💰 Add Money (Bank Deposit)** | Supports selecting partner banks (*AB Bank*, *IFIC Bank*, *Dutch Bangla Bank*), checks 11-digit account length & PIN verification, and credits the wallet balance instantly. |
| **💸 Cash Out (Agent Withdrawal)** | Enforces exact 11-digit numeric agent number validation (`!isNaN`), PIN authentication, and overdraft protection (`amount > availableBalance`). |
| **🔀 Dynamic Service Switching** | Interactive MFS service grid (*Add Money*, *Cashout*, *Transfer Money*, *Get Bonus*, *Pay Bill*, *Transactions*) with zero-reload view toggling. |
| **♻️ Reusable DOM Helpers** | Modular `getInnerText()` and `setInnerText()` utilities in `home.js` for clean state reads and real-time balance updates. |
| **🚪 Session Logout** | Clean logout action returning the user directly to the authentication screen (`index.html`). |

---

## 🛠️ Tech Stack

- **Styling & UI Components:** Tailwind CSS `^4.1.12`, DaisyUI `v5`, Poppins (Google Fonts), Font Awesome
- **Logic & Interactivity:** Vanilla JavaScript (ES6 DOM Manipulation & Form Validation)
- **Build & Tooling:** Vite `^7.1.3`, PostCSS `^8.5.6` (`@tailwindcss/postcss`)

---

## 📁 Project Structure

```text
payooo-mobile-bank-app/
├── assets/
│   ├── payoo.png           # App favicon & brand emblem
│   ├── Group.png           # Payooo wallet logo
│   ├── bg.png              # Login card backdrop graphic
│   └── *.png               # MFS service icons (wallet, send, money, bonus, purse, transaction)
├── index.html              # Mobile wallet login interface
├── script.js               # Login credential validation & routing
├── home.html               # Dashboard UI, service grid, Add Money & Cash Out forms
├── home.js                 # Balance helpers, Add Money, Cash Out, view toggling & logout
├── style.css               # Tailwind CSS v4 entry (@import "tailwindcss")
├── postcss.config.mjs      # PostCSS configuration
├── package.json            # Vite & Tailwind v4 dependencies
└── README.md               # Project documentation
```

---

## 🚀 Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/Shariar-Ahamed/payooo-mobile-bank-app.git
cd payooo-mobile-bank-app

# 2. Install dependencies
npm install

# 3. Start Vite development server
npm run dev
```

*(Alternatively, open `index.html` directly in a modern browser — Tailwind v4 & DaisyUI v5 CDN links are configured.)*

---

## 👨‍💻 Author

**Shariar Ahamed**  
🌐 Portfolio: [https://www.shariarahamed.com](https://www.shariarahamed.com) • 💻 GitHub: [@Shariar-Ahamed](https://github.com/Shariar-Ahamed)
