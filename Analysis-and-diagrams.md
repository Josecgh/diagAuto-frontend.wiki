# Roles and routes:
| Rol | Valor en backend | Descripción |
|---|---|---|
| `GUEST` | `null` (no session) | Usuario no autenticado. Solo ve páginas públicas de bienvenida. |
| `USER` | `ROLE_USER` | Usuario registrado. Dueño y gestor de su propia agenda de vehículos. |

| Ruta| Vista (`component`)| Roles permitidos | Propósito|
|---|---|---|---|
| `/` | `HomeViewComponent` | Todos | Página de bienvenida, presentación de la herramienta y características. |
| `/login` | `LoginViewComponent` | `GUEST` | Formulario de inicio de sesión. |
| `/register` | `RegisterViewComponent` | `GUEST` | Formulario de registro para nuevos usuarios. |
| `/dashboard` | `VehicleAgendaComponent` | `USER` | Panel principal: Agenda visual, listado privado de coches y estados de avería. |
| `/vehicles/new` | `VehicleFormComponent` | `USER` | Formulario para registrar un coche. Se bloquea dinámicamente si ya tiene 4 vehículos. |
| `/checkout` | `PaywallComponent` | `USER` | Pantalla de pago/suscripción. Se activa al intentar registrar el 5.º vehículo. |


## Notas de implementación en Angular:

* **Protección de rutas**: Las rutas privadas (`/dashboard`, `/vehicles/new`, `/checkout`) están protegidas mediante una guarda funcional `authGuard` que verifica que el rol sea `ROLE_USER`.
* **Protección inversa**: Las rutas `/login` y `/register` usan una guarda que redirige automáticamente al `/dashboard` si un usuario ya autenticado intenta entrar en ellas.