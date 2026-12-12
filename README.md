# Pizzanini — Pedidos de pizzería online

Aplicación web full stack para pedir pizza: catálogo por categorías, carrito, checkout con dirección, autenticación de usuarios y panel de administración para gestionar productos, ingredientes, pedidos y clientes.

**Demo:** [pizzanini.vercel.app](https://pizzanini.vercel.app)

![Next.js](https://img.shields.io/badge/Next.js-16-000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06b6d4?logo=tailwindcss&logoColor=white)

---

## Funcionalidades

**Tienda**
- Home con hero, pizzas populares, categorías y servicios.
- Menú filtrable por categorías con tarjetas de producto.
- Carrito global (Context API) con panel lateral y control de cantidades.
- Checkout con dirección: ciudad, sector y referencia.
- Página de pedidos del usuario con detalle y estado.

**Cuentas**
- Registro, inicio y cierre de sesión.
- Recuperación y restablecimiento de contraseña.
- Sesión con token JWT almacenado en cookie.

**Administración**
- Dashboard con métricas y gráficos.
- CRUD de productos (crear, editar, listar) con subida de imágenes.
- Gestión de ingredientes.
- Gestión de pedidos y cambio de estado.
- Listado de usuarios.

**UI/UX**
- Diseño responsive con Tailwind CSS y componentes shadcn/ui.
- Formularios validados con React Hook Form + Zod.
- Notificaciones con Sonner.
- Tipografía y assets propios (logos en SVG).

---

## Stack

| Capa | Tecnología |
|------|------------|
| Framework | Next.js 16 (App Router) |
| UI | React 19, Tailwind CSS 4, shadcn/ui (Radix) |
| Lenguaje | TypeScript |
| Formularios | React Hook Form + Zod |
| Estado del carrito | React Context |
| Sesión | JWT en cookie (`js-cookie`) |
| Gráficos | Recharts |
| Carrusel | Embla Carousel |
| Notificaciones | Sonner |
| API | REST externa (configurable por variable de entorno) |

---

## Estructura del proyecto

```
app/
├── (website)/          # Tienda pública: home, menú, about
│   └── menu/
│       └── _components/   # Carrito, checkout, tarjetas de producto
├── (auth)/             # Login, registro, recuperar/restablecer contraseña
├── admin/              # Panel: dashboard, productos, ingredientes, pedidos, usuarios
│   └── products/
└── orders/             # Historial de pedidos del cliente
components/
├── header/  footer/  ui/  providers/
lib/                    # Clientes de API: auth, orders, admin, users, address, city
data/                   # Datos estáticos del menú y la landing
```

---

## Cómo ejecutarlo

### Requisitos
- Node.js 20 o superior
- Una API REST compatible (por defecto en `http://localhost:8000/api`)

### Pasos

```bash
git clone https://github.com/Ramerlinj/Pizzeria-app.git
cd Pizzeria-app
npm install
```

Crea un archivo `.env.local` en la raíz:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000/api
```

Levanta el servidor de desarrollo:

```bash
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000).

### Scripts disponibles

| Comando | Descripción |
|---------|-------------|
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Build de producción |
| `npm run start` | Servir el build |
| `npm run lint` | Linter (ESLint) |

### Endpoints que consume el frontend

`/auth/login`, `/auth/register`, `/auth/me`, `/auth/logout`,
`/auth/forgot-password`, `/auth/reset-password`,
`/products`, `/orders`, `/orders/{id}`, `/orders/{id}/payments`,
`/orders/{id}/status` y las rutas de administración definidas en `lib/admin-api.ts`.

---

## Autor

**Ramerlin Castillo** — Desarrollador Frontend Junior
[GitHub](https://github.com/Ramerlinj) · [LinkedIn](https://www.linkedin.com/in/ramerlin-jose-castillo-rodriguez-3286742b7/) · ramerlinc@gmail.com
