## Requirements
Make sure you have the following installed:
* **Angular CLI** — `ng v` (Global installation recommended: `npm install -g @angular/cli`)
* **Node.js 22 LTS** — `node -v` (Same version used in the CI pipeline)
* **npm** — `npm -v`
* **Git**
* **mkcert** — to create trusted local HTTPS certificates (installation guide)
* **DiagAuto Backend** running locally on `https://localhost:8443` — see the backend repository
* **An IDE of your choice** (VS Code recommended) with the **Angular Language Service** extension installed
* **Chrome or Edge** — required for specific diagnostic features (Web Speech API / OBD web features)

# 1. Clone repository:
```
git clone https://github.com/Josecgh/diagAuto-frontend
cd diagAuto-frontend
```
# 2. Install dependencies:
```
npm install
```