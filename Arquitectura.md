# Contexto del sistema:
**DiagAuto** utiliza una arquitectura desacoplada. Este repositorio contiene únicamente la aplicación de página única (SPA - Single Page Application) del frontend, la cual consume la API REST del backend a través de HTTPS/JSON.
* **Frontend (Este Repositorio)**: SPA desarrollada en **Angular 19** servida localmente por el servidor de desarrollo CLI (Esbuild/Vite) en `https://localhost:4200`.
* **Repositorio Backend**: API REST (Spring Boot / Node.js / etc.) alojada en `https://localhost:8443`, con todos sus endpoints estructurados bajo la ruta `/api/v1`.
* **Comunicación**: Intercambio de datos en formato JSON a través de HTTPS; la sesión de usuario se gestiona de forma segura mediante cookies JWT con atributos `httpOnly` y protección mediante tokens XSRF.


## Stack Tecnológico (Tech Stack)

* Lenguaje: TypeScript (ES Modules) | Sintaxis moderna con tipado estricto, programación asíncrona (async/await) y programación reactiva.
* Framework: Angular 19+ | Arquitectura moderna basada en componentes autónomos (Standalone Components) y gestión del estado reactivo mediante la Signals API.
• Herramienta de Compilación: Angular CLI (Esbuild/Vite builder bundle) | Servidor de desarrollo optimizado con recarga en caliente (HMR), HTTPS local y empaquetado de producción de alto rendimiento.
• Enrutamiento: Angular Router | Vistas con carga perezosa (Lazy-loaded views), rutas protegidas para la sección privada del usuario y guardas funcionales (CanActivateFn).
• Estado: Angular Signals | Estado reactivo local y global modularizado a través de servicios inyectables (AuthService, VehicleService, BillingService).
• HTTP: Angular HttpClient | Cliente HTTP integrado y nativo de Angular con soporte para interceptores globales (inyección de tokens, manejo de XSRF y control de errores).
• Estilos: Tailwind CSS 4 | Framework de CSS basado en utilidades generadas a partir de los design tokens (paleta de colores para alertas mecánicas y estados de vehículos) del proyecto.
• Pruebas (Testing): Jasmine + Karma | Framework de pruebas unitarias guiado por comportamiento (BDD) y ejecutor de tests en navegadores reales con reportes de cobertura locales.
• CI (Integración Continua): GitHub Actions | Pipeline automatizado que ejecuta la suite de pruebas unitarias y verifica los umbrales mínimos de cobertura en cada Pull Request hacia las ramas principales.
