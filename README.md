# UrbanStyle Web (React + Vite)

Tienda en línea de ropa streetwear y zapatillas exclusivas, desarrollada para la **Evaluación Parcial 3 — Desarrollo Fullstack II (`DSY1104`) — Duoc UC**[cite: 8, 9].

> Proyecto basado en el **Caso 4: "UrbanStyle" – Boutique de Moda Urbana y Calzado**, integrado con el backend REST desarrollado en **Spring Boot** (`urbanBack`) y persistencia en **MongoDB Atlas**.

---

## 1. Descripción General

**UrbanStyle Web** consume la API REST del backend (`http://localhost:8081`) y organiza la aplicación en vistas y componentes React:

- **Tienda pública:** catálogo por categoría, detalle de producto, carrito de compras, blogs, nosotros, contacto y modal de registro/inicio de sesión.
- **Panel de administración (`/admin`):** gestión de catálogo (productos) y de usuarios, restringida según el rol autenticado mediante **JWT**[cite: 1, 2, 13, 14].

---

## 2. Roles y Control de Acceso

La interfaz adapta rutas, pestañas y acciones visibles según el rol del usuario autenticado:

| Rol | Panel `/admin` | Gestión de Productos | Gestión de Usuarios | Edición de Blogs |
| :--- | :--- | :--- | :--- | :--- |
| **`SUPERVISOR`** | Habilitado | Sí | Sí | Sí |
| **`COMERCIAL`** | Habilitado | Sí | No | Sí |
| **`CLIENTE`** | No disponible | Consulta / compra | No | No |

---

## 3. Autenticación y Persistencia de Sesión

- Al iniciar sesión, el frontend recibe el usuario y el token **JWT** desde el backend y los guarda en `localStorage` bajo la clave **`sesionActiva`**.
- Las peticiones protegidas envían el token en la cabecera `Authorization: Bearer <token>`[cite: 18].
- Al recargar la página (`F5`), la sesión y el token se recuperan desde `localStorage` (`sesionActiva`), manteniendo el estado autenticado[cite: 18].

---

## 4. Tecnologías y Estructura

- **Frontend:** React + Vite + Bootstrap 5 + CSS propio.
- **Backend asociado:** Spring Boot (puerto `8081`), Spring Security + JWT, SpringDoc OpenAPI (Swagger) y MongoDB Atlas[cite: 18].
- **Control de versiones:** Git y GitHub (`https://github.com/JohansBit/urban.git`)[cite: 18].

```text
urban/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── pages/
│   ├── data/
│   ├── utils/
│   ├── test/
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
├── index.html
├── package.json
└── README.md