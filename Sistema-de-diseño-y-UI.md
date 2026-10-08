## Sistema de Diseño (Design System)
La identidad visual de **DiagAuto** está definida de forma centralizada en `src/styles.css` y se reutiliza en toda la aplicación. Los tokens de diseño están declarados dentro del bloque `@theme` de Tailwind CSS 4, por lo que cada uno se convierte automáticamente en una clase utilitaria (`bg-primary`, `text-on-surface`, etc.).
```
En Tailwind v4, **solo las variables declaradas dentro de `@theme` generan clases utilitarias**. Las variables normales en `:root` se pueden seguir usando con `var(--name)` en CSS tradicional, pero no crean clases automáticas.
```

## Paleta de colores (neutros e industriales)
| Token | Valor | Uso | Ejemplo de clase |
|---|---|---|---|
| `primary` | `#1e293b` | Acciones principales, azul pizarra oscuro | `bg-primary`, `text-primary` |
| `on-primary` | `#ffffff` | Texto sobre fondos primarios | `text-on-primary` |
| `brand-accent` | `#2563eb` | Enlaces, botones interactivos y llamadas a la acción | `bg-brand-accent`, `text-brand-accent` |
| `success` | `#059669` | Estado disponible / Vehículo sin averías | `text-success`, `bg-success` |
| `warning` | `#d97706` | Avisos / Alerta de límite Freemium alcanzado | `text-warning`, `bg-warning` |
| `error` | `#dc2626` | Vehículo averiado / Acciones destructivas | `text-error`, `bg-error` |
| `background` / `surface` | `#f8fafc` | Fondo gris neutro claro de la aplicación | `bg-surface` |
| `surface-container` | `#ffffff` | Fondo de las tarjetas de la agenda y paneles | `bg-surface-container` |
| `on-surface` | `#0f172a` | Texto principal de alta legibilidad | `text-on-surface` |
| `on-surface-varian` | `#475569` | Texto secundario y etiquetas informativas | `text-on-surface-variant` |
| `outline` / `outline-variant` | `#cbd5e1` / `#e2e8f0` | Bordes finos, separadores y divisiones limpias | `border-outline` |