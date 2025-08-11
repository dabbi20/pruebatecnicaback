# API de Usuarios con Node.js y MongoDB

API RESTful para gestión de usuarios con autenticación JWT.

## Requisitos

- Node.js 14+
- MongoDB
- npm o yarn

## Instalación

1. Clona el repositorio
2. Instala las dependencias:
   ```bash
   npm install
   ```
3. Crea un archivo `.env` en la raíz del proyecto con las siguientes variables:
   ```
   PORT=3000
   MONGODB_URI=mongodb://localhost:27017/usersdb
   JWT_SECRET=tu_clave_secreta_muy_segura
   ```
4. Inicia el servidor:
   ```bash
   npm start
   ```

## Endpoints

### Autenticación

- `POST /api/users/register` - Registrar un nuevo usuario
- `POST /api/users/login` - Iniciar sesión

### Usuarios (requiere autenticación)

- `GET /api/users/me` - Obtener usuario actual
- `GET /api/users` - Obtener todos los usuarios
- `GET /api/users/:id` - Obtener usuario por ID
- `PUT /api/users/:id` - Actualizar usuario
- `DELETE /api/users/:id` - Eliminar usuario

## Ejemplos de peticiones

### Registro
```http
POST /api/users/register
Content-Type: application/json

{
  "username": "usuario1",
  "email": "usuario@example.com",
  "password": "password123"
}
```

### Login
```http
POST /api/users/login
Content-Type: application/json

{
  "email": "usuario@example.com",
  "password": "password123"
}
```

### Obtener perfil (requiere token)
```http
GET /api/users/me
Authorization: Bearer <token>
```
