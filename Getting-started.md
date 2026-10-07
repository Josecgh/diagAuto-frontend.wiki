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
```bash
git clone https://github.com/Josecgh/diagAuto-frontend
cd diagAuto-frontend
```

# 2. Install dependencies:
```bash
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
Angular uses the `src/environments/` folder for configuration.
Create your local environment file from the template:
```
cp src/environments/environment.example.ts src/environments/environment.development.ts
```
> Set the backend URL (HTTPS) inside `environment.development.ts`:
```
export const environment = {
  production: false,
  apiUrl: 'https://localhost:8443'
};
```
> Never store production private keys or credentials inside environment files as they end up in the public browser bundle.

## Dependencies list:

**Framework:** Angular 19+ · **Build tool:** Angular CLI (Esbuild/Vite builder bundle)

### Core & state

| Dependency | Purpose |
|---|---|
| `@angular/core` | Component-based framework using Signals API |
| `@angular/router` | Client-side routing, lazy loading, and functional route guards |
| `@angular/common/http` | Built-in HTTP client for REST API interaction and interceptors |
| `rxjs` | Reactive programming library for stream-based event handling |

### Styling

| Dependency | Purpose |
|---|---|
| `tailwindcss` | Utility-first CSS framework for interface layouts |

### Testing

| Dependency | Purpose |
|---|---|
| `jasmine-core` | Behavior-driven development testing framework |
| `karma` | Test runner for executing component unit tests |

# 5. Run the development server:
```bash
ng serve
```
```bash
ng serve -o
```
The app starts on `https://localhost:4200` (SSL options configured locally inside angular.json referencing your `../certs/` folder).

## Common issues
| Issue | Likely cause |
|---|---|
| *"Cannot load fleet data" + net::ERR_CONNECTION_REFUSED* + `net::ERR_CONNECTION_REFUSED` | The backend server is not running, or the apiUrl in your environment file is incorrect. |
| *Blocked by CORS policy* | The backend only accepts requests from `https://localhost:4200`. Verify that Angular is explicitly serving over HTTPS on port 4200. |
| *NET::ERR_CERT_AUTHORITY_INVALID* | `mkcert -install` was not executed properly, or your browser needs a full restart to trust the newly created local CA certificate. |
| *Login returns 403 / Session cookies not saved* | The browser blocks cross-site cookies on localhost. In Chrome, click the eye icon in the address bar and explicitly allow cookies for `localhost:8443`. |

## Useful commands

```bash
npm run dev             # start the dev server
npm run build           # production build in /dist
npm run preview         # serve the production build locally
npm run test            # run the whole test suite once
npm run test:watch      # run tests in watch mode while developing
npm run test:coverage   # run tests with coverage report (terminal + coverage/index.html)
```