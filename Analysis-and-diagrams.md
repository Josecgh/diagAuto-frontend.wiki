# Roles and routes:
| Role | Backend value |
|---|---|
| `GUEST` | `null` (no session) |
| `USER` | `ROLE_USER` |
| `ADMIN` | `ROLE_ADMIN` |

| Route | View | Roles allowed | Purpose |
|---|---|---|---|
| `/` | `News` | Everyone | Hero + home page |
| `/admin` | `AdminHomeView` | Admin | Administration sections |
| `/login` | `LoginView` | Guest | Login |
| `/register` | `RegisterView` | Guest | Registration |
