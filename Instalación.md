### **Requisitos previos: **
_* Windows con WSL2 habilitado_
_* Distribución Ubuntu (WSL)_
_* Node.js v18 o superior_
_* npm (incluido con Node)_
_* React (CRA o Vite según su implementación)_
_* PostgreSQL instalado en Windows o WSL_
_* PgAdmin para administración de la base de datos_
_* Editor recomendado: VS Code_


### **Guía paso a paso: **
1. **Clonar el repositorio**
```bash
git clone https://github.com/Lim-05/TecnoClick.git
cd TecnoClick

2. **Instalar dependencias del backend (Node.js)**
cd backend
npm install

3. **Instalar dependencias del frontend (React)**
cd Frontend
npm install

4. **Configurar la base de datos (PostgreSQL)**
En PgAdmin:
Crear una base de datos llamada 'TecnoClick'
Crear las tablas necesarias:
<img width="1058" height="410" alt="image" src="https://github.com/user-attachments/assets/8e73553f-ba02-4137-ac04-1155da28d4a0" />
<img width="1041" height="291" alt="image" src="https://github.com/user-attachments/assets/9c5bdcae-4635-4a2d-997c-f058b82d5ac3" />
<img width="781" height="776" alt="image" src="https://github.com/user-attachments/assets/c92f07c3-98ac-4a65-b40c-e91dfdb3d852" />

5. **Configurar variables de entorno**
En /backend crear un archivo .env:
> DB_HOST=localhost
> DB_PORT=5432
> DB_USER=postgres
> DB_PASSWORD=Tu_Password
> DB_NAME=TecnoClick
> # Configuración del servidor
> PORT=3000

6. **Ejecutar la aplicación**
Backend (Node.js + MVC):
> cd backend
> npm run dev
Frontend (React)
cd Frontend
npm run dev

7. **Acceso a la aplicación:**
Local:   http://localhost:5173/





