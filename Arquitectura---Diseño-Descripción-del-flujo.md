
# 5. Arquitectura / Diseño

## 5.1 Diagrama de Arquitectura — Flujo de Datos

1. El usuario accede a la aplicación desde su navegador.
2. El Frontend (React) envía peticiones HTTP usando Axios al backend.
3. El Backend (Node + Express) procesa lógica de negocio, validaciones y seguridad básica.
4. El backend se comunica con PostgreSQL mediante:
   - Consultas SQL desde los models
   - O usando PostgREST para exponer tablas como endpoints REST
5. PostgreSQL responde con la información solicitada.
6. El backend envía la respuesta al frontend.
7. El frontend muestra los datos al usuario.

## Componentes del Sistema

### Frontend (React + Vite + Tailwind)
- Interfaz del usuario
- Componentes reutilizables
- Rutas
- Carrito y checkout

### Backend (NodeJS + Express)
- Manejo de productos, usuarios, reseñas, pedidos y pagos
- Lógica de negocio y validaciones

### Base de Datos (PostgreSQL)
- Almacena productos, usuarios, pedidos, reseñas y pagos

### PostgREST (opcional)
- Expone tablas como API REST automáticamente

---

## 5.2 Estructura de Carpetas

### Frontend
```
Frontend/
│  index.html
│  package.json
│  vite.config.js
│
├─ public/
│   └─ imagenes_productos/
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
    │    api.js
    │    productos.js
    │    usuarios.js
    │    reseñas.js
    │
    ├─ hooks/
    │    useCarrito.js
    │    useAuth.js
    │
    └─ App.jsx
```

### Backend
```
backend/
│  server.js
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
```

---

## 5.3 Patrones de Diseño Utilizados

### Backend — MVC
- Models → Interactúan con la base de datos  
- Controllers → Lógica del negocio  
- Routes → Definen rutas y conectan con controladores  
- Views → Solo para paneles de prueba  

### Frontend — Component-Based
- Componentes reutilizables  
- Vistas (pages)  
- Hooks personalizados  

### Patrón Service
- API centralizada en `/src/services/`

### Hooks Personalizados
- Manejo del carrito  
- Manejo de autenticación  

---

<div align="center">

### TecnoClick — Proyecto académico de e-commerce  
 utilizando tecnologías modernas.

**Frontend:** React + Vite + Tailwind  
**Backend:** NodeJS + Express  
**Base de Datos:** PostgreSQL  

</div>
