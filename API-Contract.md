## 1. Introducción

Esta documentación define los endpoints del backend para el MVP del Proyecto Buzón Inteligente en fase de desarrollo local.

El propósito es que el equipo de frontend conozca:

- La URL base y los endpoints disponibles  
- Los métodos HTTP a utilizar  
- El formato JSON esperado en las peticiones (Request) y respuestas (Response)  
- Los códigos de estado HTTP y ejemplos de error  

---

## 2. Base URL

En entorno de desarrollo local:

```
http://localhost:8080
```

---

## 3. Endpoints de Autenticación

Todos los endpoints relacionados con autenticación se agrupan bajo:

```
/api/auth
```

> ⚠️ **Nota de seguridad:**  
Los endpoints bajo `/api/auth/**` son públicos (no requieren token).  
Los demás endpoints (como `/user/**`) requerirán:

```
Authorization: Bearer <token>
```

---

### 3.1 Registro de Usuario

**Endpoint:**

```
POST http://localhost:8080/api/auth/register
```

**Descripción:**

Registra un nuevo usuario. La contraseña debe ser enviada en Base64.

**Request Body (JSON):**

```json
{
  "userDni": "12345678A",
  "userName": "Juan",
  "userSurname": "Pérez",
  "userEmail": "juan.perez@example.com",
  "userPassword": "cGFzc3dvcmQ="
}
```

**Proceso interno:**

- Verifica si el email ya está registrado  
- Decodifica la contraseña desde Base64  
- Encripta con BCrypt  
- Crea entidad `User` (sin `userId`, se genera automáticamente)  
- Establece `credentialId` y `lockerId` en 0L  
- Guarda en base de datos  

**Response Body (éxito):**

```json
{
  "message": "Success"
}
```

**Códigos de estado:**

- `201 Created` – registro exitoso  
- `400 Bad Request` – email duplicado o error en la codificación

**Ejemplos de error:**

```json
{
  "error": "El email ya está registrado"
}
```

```json
{
  "error": "Error decoding password from Base64"
}
```

---

### 3.2 Login de Usuario

**Endpoint:**

```
POST http://localhost:8080/api/auth/login
```

**Descripción:**

Autentica al usuario y genera un token JWT para acceder a endpoints protegidos.

**Request Body (JSON):**

```json
{
  "email": "juan.perez@example.com",
  "password": "cGFzc3dvcmQ="
}
```

**Proceso interno:**

- Usa `LoginService` + `AuthenticationManager` para autenticar  
- Si es válido → se genera token JWT (usando `JwtUtils`)  
- Se devuelve DTO con el token

**Response Body (éxito):**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Códigos de estado:**

- `200 OK` – autenticación exitosa  
- `401 Unauthorized` – credenciales incorrectas o usuario no encontrado

**Ejemplo de error:**

```json
{
  "error": "Invalid email or password"
}
```

---

## 4. Consideraciones Adicionales

### Headers requeridos:

```
Content-Type: application/json
Authorization: Bearer <token>   // para endpoints protegidos
```

### Contraseñas:

Se deben enviar codificadas en Base64 desde el frontend.  
Luego se decodifican y encriptan en backend.

### Entorno:

En desarrollo, usar:

```
http://localhost:8080
```

En producción → actualizar la URL según despliegue.

---

## 5. Resumen de Endpoints

### Registro de Usuario

- **Método:** POST  
- **URL:** `http://localhost:8080/api/auth/register`  
- **Body:** ver ejemplo  
- **Respuesta:** `{ "message": "Success" }`  
- **Códigos:** `201` (éxito), `400` (error)

---

### Login de Usuario

- **Método:** POST  
- **URL:** `http://localhost:8080/api/auth/login`  
- **Body:** ver ejemplo  
- **Respuesta:** `{ "token": "<JWT>" }`  
- **Códigos:** `200` (éxito), `401` (error)
