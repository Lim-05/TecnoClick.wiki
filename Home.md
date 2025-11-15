#> # Titulo
> ## TecnoClick

> ## Descripción
> # TecnoClick es un e-commerce diseñado para la venta de material academico, accesorios personalizados de la universidad, libros, etc. El proyecto está orientado a estudiantes, profesores y personal administrativo que buscan adquirir artículos oficiales de manera fácil y rápida.

> # Estado del proyecto
> ## * En desarollo
> ## * Se esta implementando codigo QR que mostrara los detalles de la compra cuando el usuario acuda a la tienda a recoger su pedido y autenticación de usuarios.


5. Arquitectura / Diseño
Descripción del flujo

Usuario usa el navegador para interactuar con el Frontend (React).
El frontend envía peticiones HTTP usando Axios al Backend (Node + Express).
El backend gestiona lógica de negocio, seguridad básica y validaciones.
El backend se comunica con PostgreSQL mediante:
Consultas SQL desde los models O bien usando PostgREST si se requiere consumo directo desde endpoints autogenerados.
La base de datos regresa información al backend.
El backend envía la respuesta al frontend, que la muestra al usuario.

Componentes del sistema

Frontend (React + Vite + Tailwind)
Interfaz del usuario, componentes, rutas, carrito, checkout.
Backend (NodeJS + Express)
Maneja productos, usuarios, reseñas, pedidos y pagos.
Base de Datos (PostgreSQL)
Guarda productos, usuarios, pedidos, reseñas, pagos.
PostgREST (opcional del proyecto)
Permite exponer automáticamente todas las tablas como API REST.

Estructura de carpetas:

Frontend/
│  index.html
│  package.json
│  vite.config.js
│
├─ public/
│   └─ imagenes_productos/
│        (imágenes de los productos del catálogo)
│
└─ src/
    ├─ components/
    │    Navbar.jsx
    │    ProductoCard.jsx
    │    Footer.jsx
    │    CarritoItem.jsx
    │
    ├─ pages/
    │    Home.jsx
    │    Producto.jsx
    │    Carrito.jsx
    │    Checkout.jsx
    │    AdminDashboard.jsx
    │
    ├─ services/
    │    api.js      (axios configurado)
    │    productos.js
    │    usuarios.js
    │    reseñas.js
    │
    ├─ hooks/
    │    useCarrito.js
    │    useAuth.js
    │
    └─ App.jsx

backend/
│  server.js          (punto de entrada del servidor)
│  package.json
│
├─ routes/
│     productosRoutes.js
│     usuariosRoutes.js
│     pedidosRoutes.js
│     pagosRoutes.js
│     reseñasRoutes.js
│
├─ controllers/
│     productosController.js
│     usuariosController.js
│     pagosController.js
│     reseñasController.js
│
├─ models/
│     productosModel.js
│     usuariosModel.js
│     pedidosModel.js
│     reseñasModel.js
│
└─ middlewares/
      validarCampos.js
      manejarErrores.js

Patrones de diseño utilizados
Backend: MVC (Modelo - Vista - Controlador)
El backend utiliza un patrón claro:
Models → Interactúan con PostgreSQL
Controllers → Contienen la lógica
Routes → Reciben peticiones del cliente y redirigen a un controlador
Views → Solo usadas para panel o pruebas (no son parte del frontend principal)

Frontend: Component-Based (Patrón de React)
React usa un patrón de componentes reutilizables.
Componentes en /components/
Vistas en /pages/
Hooks personalizados para manejar:
  Carrito
  Autenticación
  Peticiones API
Separación de responsabilidades
Frontend y backend totalmente separados.

Patrón Service
En /src/services/ se centralizan las llamadas HTTP.
Esto evita repetir código y facilita mantenimiento.

Estado local + Hooks personalizados
El carrito funciona sin API externa, usando estado de React.




























11.Recursos/referencias

React
https://react.dev/

Vite
https://vitejs.dev/guide/

TailwindCSS
https://tailwindcss.com/docs

Node.js
https://nodejs.org/en/docs

Express
https://expressjs.com/

pgAdmin
https://www.pgadmin.org/docs/