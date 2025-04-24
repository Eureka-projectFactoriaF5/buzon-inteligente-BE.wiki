## 1. Introducción

Esta documentación define los endpoints del backend para el MVP del Proyecto Buzón Inteligente en fase de desarrollo local.

El propósito es que el equipo de frontend conozca:

- La URL base y los endpoints disponibles.
- Los métodos HTTP a utilizar.
- El formato JSON esperado en las peticiones (Request) y las respuestas (Response).
- Los códigos de estado HTTP y ejemplos de error.

---

## 2. Base URL

Para el entorno de desarrollo local, la API estará disponible en:

**Base URL:**

```
http://localhost:8080
```

---

## 3. Endpoints de Autenticación

Los endpoints de autenticación se agrupan bajo el path `/api/auth`.

En este grupo se incluyen las funcionalidades de registro y login.

**Nota de Seguridad:**  
Los endpoints bajo `/api/auth/**` son públicos, por lo que no requieren token.  
Los demás endpoints (por ejemplo, `/user/**`) estarán protegidos y requerirán incluir el header:

```
Authorization: Bearer <token>
```

---

### 3.1. Registro de Usuario

**Endpoint:**

```
POST http://localhost:8080/api/auth/register
```

**Descripción:**

Registra un nuevo usuario en el sistema. Se espera que el frontend envíe los datos del usuario codificados correctamente según lo especificado (la contraseña en Base64).

**Formato del Request Body (JSON):**

```json
{
  "userDni": "12345678A",
  "userName": "Juan",
  "userSurname": "Pérez",
  "userEmail": "juan.perez@example.com",
  "userPassword": "cGFzc3dvcmQ=" // La contraseña se debe enviar codificada en Base64
}
```

---

**Proceso Interno del Registro:**

- Se verifica que el email no esté registrado.
- Se decodifica la contraseña de Base64.
- La contraseña decodificada se encripta con BCrypt (usando el bean `PasswordEncoder` definido en `SecurityConfig`).
- Se crea la entidad `User` usando un constructor sin `userId` (este se genera automáticamente).
- Se establecen valores por defecto para `credentialId` y `lockerId` (por ejemplo, `0L`).
- Se guarda la entidad en la base de datos.

**Formato del Response Body (JSON):**

```json
{
  "message": "Success"
}
```

**Códigos de Estado HTTP:**

- `201 Created`: Registro exitoso.
- `400 Bad Request`: Si el email ya está registrado o se produce un error (por ejemplo, al decodificar la contraseña).

**Ejemplos de Error:**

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

### 3.2. Login de Usuario

**Endpoint:**

```
POST http://localhost:8080/api/auth/login
```

**Descripción:**

Autentica al usuario utilizando sus credenciales (email y contraseña en Base64) y genera un token JWT, que se utilizará para acceder a los endpoints protegidos del sistema.

**Formato del Request Body (JSON):**

```json
{
  "email": "juan.perez@example.com",
  "password": "cGFzc3dvcmQ=" // Contraseña codificada en Base64.
}
```

---

**Proceso Interno del Login:**

- Se utiliza el `LoginService` y el `AuthenticationManager` para autenticar al usuario.
- Si la autenticación es exitosa, se genera un token JWT mediante la utilidad `JwtUtils`.
- Se devuelve un objeto DTO con el token generado.

**Formato del Response Body (JSON):**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Códigos de Estado HTTP:**

- `200 OK`: Autenticación exitosa y se retorna el token.
- `401 Unauthorized`: Si las credenciales son incorrectas o no se encuentra el usuario.

**Ejemplo de Error:**

```json
{
  "error": "Invalid email or password"
}
```

---

## 4. Endpoints de Perfil de Usuario

Los endpoints de perfil se agrupan bajo el path `/api/profile`.

Estos endpoints permiten obtener y gestionar la información del perfil de usuario.

**Nota de Seguridad:**  
Todos los endpoints bajo `/api/profile/**` están protegidos y requieren autenticación usando el token JWT.

### 4.1. Obtener Perfil de Usuario

**Endpoint:**

```
GET http://localhost:8080/api/profile/user/{userId}
```

**Descripción:**

Recupera la información del perfil asociado a un usuario específico mediante su ID.

**Headers Requeridos:**

```
Content-Type: application/json
Authorization: Bearer <tu_token_jwt>
```

**Formato del Response Body (JSON):**

```json
{
  "userDni": "12345678A",
  "userName": "Juan",
  "userSurname": "Pérez",
  "userEmail": "juan.perez@example.com",
  "role": "USER",
  "permanentCredential": "ABC123XY"
}
```

**Detalles de Implementación:**

Este objeto se genera utilizando el DTO UserProfileResponseDTO, que consolida la información esencial de la entidad User (excluyendo el userId) junto con la permanentCredential de la entidad Profile.

**Códigos de Estado HTTP:**

- `200 OK`: Perfil recuperado exitosamente.
- `404 Not Found`: Si no se encuentra el perfil para el usuario especificado.
- `401 Unauthorized`: Si no se proporciona un token válido.
- `403 Forbidden`: Si el token no tiene permisos para acceder al perfil solicitado.

---

## 5. Consideraciones Adicionales

### Headers Requeridos:

Todas las peticiones deben enviar el header:

```
Content-Type: application/json
```

### Autorización en Endpoints Protegidos:

Para acceder a endpoints fuera de `/api/auth/**` (por ejemplo, `/api/profile/**` o `/user/**`), el frontend debe incluir en el header:

```
Authorization: Bearer <token>
```

El token se obtiene tras un login exitoso.

### Formato de Contraseñas:

Las contraseñas se envían en Base64 para el transporte y se decodifican en el backend.  
Asegurarse de la codificación correcta antes de enviar los datos.

### Configuración del Entorno:

En desarrollo, la Base URL es:

```
http://localhost:8080
```

Pero se debe actualizar según el entorno de despliegue.

---

## 6. Resumen de Endpoints

### Autenticación

#### Registro de Usuario

- **Método HTTP:** POST  
- **URL Completa:** `http://localhost:8080/api/auth/register`  
- **Request Body:** (ver ejemplo arriba)  
- **Response Body:** `{ "message": "Success" }`  
- **Código de Estado:** `201` en caso de éxito, `400` en caso de error

#### Login de Usuario

- **Método HTTP:** POST  
- **URL Completa:** `http://localhost:8080/api/auth/login`  
- **Request Body:** (ver ejemplo arriba)  
- **Response Body:** `{ "token": "<JWT token>" }`  
- **Código de Estado:** `200` en caso de éxito, `401` en caso de error

### Perfil de Usuario

#### Obtener Perfil de Usuario

- **Método HTTP:** GET  
- **URL Completa:** `http://localhost:8080/api/profile/user/{userId}`  
- **Headers:** `Content-Type: application/json` y `Authorization: Bearer <token>`  
- **Response Body:** (ver ejemplo arriba)  
- **Código de Estado:** `200` en caso de éxito, `404` si no existe, `401` o `403` para errores de autenticación

### Mailboxes 

#### Obtener Buzón Disponible

- **Método HTTP:** GET  
- **URL Completa:** `http://localhost:8080/api/mailboxes/available?mailboxSizeId={mailboxSizeId}`  
- **Headers:** `Content-Type: application/json`
- **Response Body:**  
  ```json
  {
    "mailboxId": 12,
    "sizeId": 1,
    "lockerId": 3,
    "statusId": 1,
    "mailboxNumber": 4
  }

- **Código de Estado:** `200` en caso de éxito, `404` No hay buzones libres del tamaño solicitado ni de tamaños superiores, `401` o `403` para errores de autenticación
