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

### Core

| Dependency | Version | Purpose |
|---|---|---|
| `vue` | `^3.5.41` | Reactive UI framework (Composition API) |
| `vue-router` | `^5.3.1` | Client-side routing and role-based route guards |
| `pinia` | `^4.0.3` | Global state management (auth, cart, checkout, offers, last order) |
| `axios` | `^1.20.0` | HTTP client for the REST API |

### Styling

| Dependency | Version | Purpose |
|---|---|---|
| `tailwindcss` | `^4.3.3` | Utility-first CSS framework (`@theme` design tokens) |
| `@tailwindcss/vite` | `^4.3.3` | Tailwind integration with Vite |

### Development Tools

| Dependency | Version | Purpose |
|---|---|---|
| `vite` | `^8.2.2` | Dev server with hot module replacement and production build |
| `@vitejs/plugin-vue` | `^6.0.8` | Compiles Vue Single File Components |

### Testing

| Dependency | Version | Purpose |
|---|---|---|
| `vitest` | `^5.0.0` | Test runner (Vite-native, Jest-compatible API) |
| `@vue/test-utils` | `^2.5.0` | Mounting and interacting with Vue components in tests |
| `jsdom` | `^30.1.1` | Simulated browser environment for tests |
| `@vitest/coverage-v8` | `^5.0.0` | Code coverage reports (v8 provider) |