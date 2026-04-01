# AI-Based Early Warning System for Account Takeover (ATO)

## Project Overview
This project is a fully functional, full-stack Proof of Concept (POC) for an intelligent Early Warning System designed to detect, monitor, and prevent Account Takeover (ATO) attacks in real-time. It continuously evaluates the contextual risk of every login attempt, alerting administrators to suspicious behavior and actively blocking high-threat actors before they can breach an account.

### Core Security Features
* **Contextual Risk Evaluation:** Scores logins based on impossible travel, unrecognized devices, and temporal anomalies.
* **Global Threat Intelligence:** Integrates with the Have I Been Pwned (HIBP) API to detect passwords exposed in known data breaches (k-Anonymity model).
* **Active Network Defense:** Detects VPNs, Proxies, and Tor exit nodes. Features a toggleable "Strict Killswitch" to hard-reject masked traffic.
* **Forensic Device Parsing:** Translates raw User-Agent strings into clean SOC data for incident response.
* **Brute-Force Protection:** Automatically locks accounts after 5 consecutive failed attempts.

---

## Initialization & Setup Steps

### Prerequisites
1. **Node.js** installed on your machine.
2. A free **Ngrok** account and authtoken.

### 1. Install Dependencies
Clone the repository and install the required Node packages:
```bash
npm install
Gemini said
Here is exactly what you need to get this pushed cleanly to GitHub.

1. The .gitignore File
Create a new file in the root of your project named exactly .gitignore (don't forget the dot at the start). Paste this inside:

Plaintext
# Node dependencies
node_modules/

# Local database (Do not push test users, passwords, or local history)
database.sqlite

# Executables and Binaries (Too heavy for Git, users should download their own)
ngrok.exe

# OS generated files
.DS_Store
Thumbs.db
Why we do this: You never want to push node_modules because it's massive (anyone who downloads your code will just run npm install to generate it). You also don't want to push database.sqlite because it contains your local test data, or ngrok.exe because it's a binary file.

2. The README.md File
Create a file named README.md in your root folder. This combines the professional summary we wrote earlier with the exact steps your professor (or anyone else) needs to run it.

Markdown
# AI-Based Early Warning System for Account Takeover (ATO)

## Project Overview
This project is a fully functional, full-stack Proof of Concept (POC) for an intelligent Early Warning System designed to detect, monitor, and prevent Account Takeover (ATO) attacks in real-time. It continuously evaluates the contextual risk of every login attempt, alerting administrators to suspicious behavior and actively blocking high-threat actors before they can breach an account.

### Core Security Features
* **Contextual Risk Evaluation:** Scores logins based on impossible travel, unrecognized devices, and temporal anomalies.
* **Global Threat Intelligence:** Integrates with the Have I Been Pwned (HIBP) API to detect passwords exposed in known data breaches (k-Anonymity model).
* **Active Network Defense:** Detects VPNs, Proxies, and Tor exit nodes. Features a toggleable "Strict Killswitch" to hard-reject masked traffic.
* **Forensic Device Parsing:** Translates raw User-Agent strings into clean SOC data for incident response.
* **Brute-Force Protection:** Automatically locks accounts after 5 consecutive failed attempts.

---

## Initialization & Setup Steps

### Prerequisites
1. **Node.js** installed on your machine.
2. A free **Ngrok** account and authtoken.

### 1. Install Dependencies
Clone the repository and install the required Node packages:
```bash
npm install
(This will install express, sqlite3, bcryptjs, cors, axios, and ua-parser-js).

2. Configure Ngrok
If you haven't already, link your Ngrok account to your local machine using your authtoken:

Bash
ngrok config add-authtoken YOUR_AUTH_TOKEN
3. Launch the Application
You will need two terminal windows to run this system properly.

Terminal 1: Start the Backend Server

Bash
npm start
(The server will create a fresh local database.sqlite file and run on port 3000).

Terminal 2: Start the Secure Tunnel

Bash
npx ngrok http 3000
(Or run .\ngrok.exe http 3000 if using the standalone Windows executable).

4. Access the Dashboard
Copy the public Forwarding URL from your Ngrok terminal (e.g., https://xyz.ngrok-free.app).

Paste this URL into your web browser. Do not use localhost:3000, as the risk engine needs to analyze real network headers.

Register a test account and monitor the dynamic risk assessments on the dashboard!