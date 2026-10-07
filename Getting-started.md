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

# 3. Create the local HTTPS certificates:
The backend runs over HTTPS and sends the session in secure cookies (`SameSite=None`), so the frontend must also run over HTTPS. Angular development server looks for the certificates in a `certs` folder next to the repository folder:
```
Visual Studio/                      # (or any parent folder)
├── certs/
│   ├── localhost+2.pem
│   └── localhost+2-key.pem
└── diagAuto-frontend/
```
```
# From the parent folder of the repository
mkdir certs
cd certs
mkcert -install                     # only the first time: trusts the local CA
mkcert localhost 127.0.0.1 ::1      # creates localhost+2.pem and localhost+2-key.pem
```
> ⚠️ Important: The certificates are never committed. If they are missing, Angular will fallback to plain HTTP, but the authentication session cookies will not work against the HTTPS backend.

# 4. Configure the environment: