# Documentación API REST Buzón Inteligente

## 1. Introducción

Esta documentación define los endpoints del backend para el MVP del Proyecto Buzón Inteligente en fase de desarrollo local.
El propósito es que el equipo de frontend conozca:

- La URL base y los endpoints disponibles.
- Los métodos HTTP a utilizar.
- El formato JSON esperado en las peticiones (Request) y las respuestas (Response).
- Los códigos de estado HTTP y ejemplos de error.

## 2. Base URL

Para el entorno de desarrollo local, la API estará disponible en:

**Base URL**: `http://localhost:8080`

## 3. Endpoints de Autenticación

Los endpoints de autenticación se agrupan bajo el path `/api/auth`.
En este grupo se incluyen las funcionalidades de registro y login.

**Nota de Seguridad**:
- Los endpoints bajo `/api/auth/**` son públicos, por lo que no requieren token.
- Los demás endpoints (por ejemplo, `/user/**`) estarán protegidos y requerirán incluir el header:
  `Authorization: Bearer <token>`

### 3.1. Registro de Usuario

**Endpoint**:
```
POST http://localhost:8080/api/auth/register
```

**Descripción**:
Registra un nuevo usuario en el sistema. Se espera que el frontend envíe los datos del usuario codificados correctamente según lo especificado (la contraseña en Base64).

**Formato del Request Body (JSON)**:
```json
{
  "userDni": "12345678A",
  "userName": "Juan",
  "userSurname": "Pérez",
  "userEmail": "juan.perez@example.com",
  "userPassword": "cGFzc3dvcmQ=" // La contraseña se debe enviar codificada en Base64
}
```

**Proceso Interno del Registro**:

1. Se verifica que el email no esté registrado.
2. Se decodifica la contraseña de Base64.
3. La contraseña decodificada se encripta con BCrypt (usando el bean PasswordEncoder definido en SecurityConfig).
4. Se crea la entidad User usando un constructor sin userId (este se genera automáticamente).
5. Se establecen valores por defecto para credentialId y lockerId (por ejemplo, 0L).
6. Se guarda la entidad en la base de datos.

**Formato del Response Body (JSON)**:
```json
{
  "message": "Success"
}
```

**Códigos de Estado HTTP**:

- **201 Created**: Registro exitoso.
- **400 Bad Request**: Si el email ya está registrado o se produce un error (por ejemplo, al decodificar la contraseña).

**Ejemplos de Error**:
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

### 3.2. Login de Usuario

**Endpoint**:
```
POST http://localhost:8080/api/auth/login
```

**Descripción**:
Autentica al usuario utilizando sus credenciales (email y contraseña en Base64) y genera un token JWT, que se utilizará para acceder a los endpoints protegidos del sistema.

**Formato del Request Body (JSON)**:
```json
{
  "email": "juan.perez@example.com",
  "password": "cGFzc3dvcmQ=" // Contraseña codificada en Base64.
}
```

**Proceso Interno del Login**:

1. Se utiliza el LoginService y el AuthenticationManager para autenticar al usuario.
2. Si la autenticación es exitosa, se genera un token JWT mediante la utilidad JwtUtils.
3. Se devuelve un objeto DTO con el token generado.

**Formato del Response Body (JSON)**:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Códigos de Estado HTTP**:

- **200 OK**: Autenticación exitosa y se retorna el token.
- **401 Unauthorized**: Si las credenciales son incorrectas o no se encuentra el usuario.

**Ejemplo de Error**:
```json
{
  "error": "Invalid email or password"
}
```

## 4. Endpoints de Perfil de Usuario

Los endpoints de perfil se agrupan bajo el path `/api/profile`.
Estos endpoints permiten obtener y gestionar la información del perfil de usuario.

**Nota de Seguridad**:
Todos los endpoints bajo `/api/profile/**` están protegidos y requieren autenticación usando el token JWT.

### 4.1. Obtener Perfil de Usuario

**Endpoint**:
```
GET http://localhost:8080/api/profile/user/{userId}
```

**Descripción**:
Recupera la información del perfil asociado a un usuario específico mediante su ID.

**Headers Requeridos**:
```
Content-Type: application/json
Authorization: Bearer <tu_token_jwt>
```

**Formato del Response Body (JSON)**:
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

**Detalles de Implementación**:
Este objeto se genera utilizando el DTO UserProfileResponseDTO, que consolida la información esencial de la entidad User (excluyendo el userId) junto con la permanentCredential de la entidad Profile.

**Códigos de Estado HTTP**:

- **200 OK**: Perfil recuperado exitosamente.
- **404 Not Found**: Si no se encuentra el perfil para el usuario especificado.
- **401 Unauthorized**: Si no se proporciona un token válido.
- **403 Forbidden**: Si el token no tiene permisos para acceder al perfil solicitado.

### 4.2. Editar Perfil de Usuario (En proceso mejora para que en la respuesta solo se requiera el campo que se debe actualizar)

**Endpoint**:
```
PUT http://localhost:8080/api/profile/user/{userId}
```

**Descripción**:
Permite actualizar los datos del usuario (DNI, nombre, apellidos, email y contraseña) desde el perfil, excepto la credencial permanente (permanentCredential), que es inmutable.

**Headers Requeridos**:
```
Content-Type: application/json
Authorization: Bearer <tu_token_jwt>
```

**Formato del Request Body (JSON)**:
```json
{
  "userDni": "99999999Z",
  "userName": "Nuevo Nombre",
  "userSurname": "Nuevo Apellido",
  "userEmail": "nuevo.email@example.com",
  "userPassword": "nuevacontraseña" // este campo es opcional
}
```

**Formato del Response Body (JSON)**:
```json
{
  "userDni": "99999999Z",
  "userName": "Nuevo Nombre",
  "userSurname": "Nuevo Apellido",
  "userEmail": "nuevo.email@example.com",
  "permanentCredential": "ABC123XY"
}
```

**Códigos de Estado HTTP**:

- **200 OK**: Actualización exitosa.
- **404 Not Found**: Si no se encuentra el usuario.
- **400 Bad Request**: Si los datos son inválidos.
- **401 Unauthorized** / **403 Forbidden**: Si no tiene permiso.

## 5. Endpoints de Códigos de Acceso (AccessCode)

Los códigos de acceso permiten a los usuarios gestionar la entrega y recogida de paquetes mediante un identificador temporal. Cada código está asociado a un perfil de usuario, tiene un nombre asignado, un estado y un valor booleano locked que indica si está activo o no.

### 5.1. Generar Código de Acceso

**Endpoint**:
```
POST http://localhost:8080/api/accesscode
```

**Descripción**:
Genera un nuevo código de acceso para un perfil. Este código es único, tiene un nombre identificador y se crea con estado "Pendiente" por defecto y con locked = false.

**Headers Requeridos**:
```
Content-Type: application/json
Authorization: Bearer <tu_token_jwt>
```

**Request Body (JSON)**:
```json
{
  "profileId": 1,
  "accessCodeName": "Entrega programada"
}
```

**Significado de Campos**:

- **profileId**: ID del perfil que solicita el código.
- **accessCodeName**: Nombre personalizado para identificar el código en el historial.

**Response Body (JSON)**:
```json
{
  "accessCodeId": 3,
  "accessCode": "X7F4A9BZ",
  "accessCodeName": "Entrega programada",
  "accessCodeStatus": {
    "accessCodeStatusId": 1,
    "accessCodeStatusName": "Pendiente"
  },
  "updateOn": "2025-04-24T11:45:00",
  "locked": false
}
```

**Detalles importantes**:

- **accessCode**: código generado automáticamente de 8 caracteres.
- **accessCodeStatus**: Estado actual del código.
- **locked**:
  - **false** significa que el código está activo y puede ser utilizado.
  - **true** significa que el código ha sido bloqueado por uso, caducidad u otra lógica de negocio.

**Estados posibles del campo accessCodeStatusName**:

- Pendiente
- Entrega fallida
- Entregado
- Recogido
- Pospuesto
- No recogido
- Entregado parcialmente
- Recogido parcialmente

**Códigos de Estado HTTP**:

- **201 Created**: Código generado correctamente.
- **400 Bad Request**: Datos mal enviados o falta de campos.
- **404 Not Found**: Perfil no existe.

### 5.2. Obtener Códigos de Acceso por Perfil

**Endpoint**:
```
GET http://localhost:8080/api/accesscode/profile/{profileId}
```

**Descripción**:
Devuelve la lista de códigos de acceso creados por un usuario (a través de su perfil).

**Headers Requeridos**:
```
Content-Type: application/json
Authorization: Bearer <tu_token_jwt>
```

**Response Body (JSON)**:
```json
[
  {
    "accessCodeId": 1,
    "accessCode": "ABC123",
    "accessCodeName": "Código Juan",
    "accessCodeStatus": {
      "accessCodeStatusId": 1,
      "accessCodeStatusName": "Pendiente"
    },
    "updateOn": "2025-04-24T10:30:00",
    "locked": false
  },
  {
    "accessCodeId": 2,
    "accessCode": "XYZ789",
    "accessCodeName": "Entrega urgente",
    "accessCodeStatus": {
      "accessCodeStatusId": 3,
      "accessCodeStatusName": "Entregado"
    },
    "updateOn": "2025-04-25T09:00:00",
    "locked": true
  }
]
```

**Consideraciones para el Frontend**:

- Si **locked: false**, el código está activo.
- Si **locked: true**, deshabilitar su uso o mostrarlo como expirado.
- El campo **updateOn** puede usarse para ordenar los códigos por fecha de uso o creación.

**Códigos de Estado HTTP**:

- **200 OK**: Lista obtenida correctamente.
- **404 Not Found**: Perfil inexistente o sin códigos asociados.

### 5.3. Actualizar el estado del Códigos de Acceso y crear paquete en su caso

PUT http://localhost:8080/api/accesscode/{accessCodeId}

*Descripción*: Actualiza el estado del accessCode y realiza las acciones pertinentes para cada estado.

*Headers Requeridos*:

Content-Type: application/json

*Request Body (JSON)*:
```json
[
	{
	  "mailboxId": 1,
	  "accessCodeStatusId": 3
	}
]
```
En caso de que el estado sea el 2, "Entrega fallida", no hay que poner el mailbox.
```json
[
	{
	  "accessCodeStatusId": 2
	}
]
```

*Response Body (JSON)*:

```json
{
    "accessCodeId": 1,
    "updateOn": "2025-04-25T19:27:17.1075943",
    "accessCodeStatus": {
        "accessCodeStatusId": 6,
        "accessCodeStatusName": "Recogido parcialmente"
    },
    "userName": "Bob",
    "userSurname": "Esponja",
    "userDni": "756666666A"
}
```

*Consideraciones para el Frontend*:

| Estado                 | Id  | Acciones                                                                              |
| ---------------------- | --- | ------------------------------------------------------------------------------------- |
| Entrega fallida        | 2   |                                                                                       |
| Entregado parcialmente | 3   | Crea el paquete y  cambia estado del buzón a ocupado                                  |
| Entregado              | 4   | Crea el paquete, cambia el estado del buzón a ocupado y del accessCode a locked= true |
| Pospuesto              | 5   |                                                                                       |
| Recogido parcialmente  | 6   | Cambia el estado del buzón a libre                                                    |
| Recogido               | 7   | Cambia el estado del buzón a libre                                                    |
- El estado 8, "No recogido", se gestiona de otra forma.

*Códigos de Estado HTTP*:

- *200 OK*: Lista obtenida correctamente.

## 6. Mailboxes ( En desarrollo)

### 6.1. Obtener Buzón Disponible

**Endpoint**:
```
GET http://localhost:8080/api/mailboxes/available?mailboxSizeId={mailboxSizeId}
```

**Headers Requeridos**:
```
Content-Type: application/json
```

**Response Body (JSON)**:
```json
{
  "mailboxId": 12,
  "sizeId": 1,
  "lockerId": 3,
  "statusId": 1,
  "mailboxNumber": 4
}
```

**Códigos de Estado HTTP**:

- **200 OK**: Buzón encontrado correctamente.
- **404 Not Found**: No hay buzones libres del tamaño solicitado ni de tamaños superiores.
- **401 Unauthorized** / **403 Forbidden**: Para errores de autenticación.

## 7. Consideraciones Adicionales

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

## 8. Resumen de Endpoints

### Autenticación

#### Registro de Usuario

- **Método HTTP**: POST
- **URL Completa**: http://localhost:8080/api/auth/register
- **Request Body**: (ver ejemplo arriba)
- **Response Body**: `{ "message": "Success" }`
- **Código de Estado**: 201 en caso de éxito, 400 en caso de error

#### Login de Usuario

- **Método HTTP**: POST
- **URL Completa**: http://localhost:8080/api/auth/login
- **Request Body**: (ver ejemplo arriba)
- **Response Body**: `{ "token": "<JWT token>" }`
- **Código de Estado**: 200 en caso de éxito, 401 en caso de error

### Perfil de Usuario

#### Obtener Perfil de Usuario

- **Método HTTP**: GET
- **URL Completa**: http://localhost:8080/api/profile/user/{userId}
- **Headers**: Content-Type: application/json y Authorization: Bearer <token>
- **Response Body**: (ver ejemplo arriba)
- **Código de Estado**: 200 en caso de éxito, 404 si no existe, 401 o 403 para errores de autenticación

#### Editar Perfil de Usuario

- **Método HTTP**: PUT
- **URL Completa**: http://localhost:8080/api/profile/user/{userId}
- **Headers**: Content-Type: application/json y Authorization: Bearer <token>
- **Request Body**: (ver ejemplo arriba)
- **Response Body**: (ver ejemplo arriba)
- **Código de Estado**: 200 en caso de éxito, 404 si no existe, 400 para datos inválidos, 401 o 403 para errores de autenticación

### Códigos de Acceso

#### Generar Código de Acceso

- **Método HTTP**: POST
- **URL Completa**: http://localhost:8080/api/accesscode
- **Headers**: Content-Type: application/json y Authorization: Bearer <token>
- **Request Body**: (ver ejemplo arriba)
- **Response Body**: (ver ejemplo arriba)
- **Código de Estado**: 201 en caso de éxito, 400 para datos inválidos, 404 si el perfil no existe

#### Obtener Códigos de Acceso por Perfil

- **Método HTTP**: GET
- **URL Completa**: http://localhost:8080/api/accesscode/profile/{profileId}
- **Headers**: Content-Type: application/json y Authorization: Bearer <token>
- **Response Body**: (ver ejemplo arriba)
- **Código de Estado**: 200 en caso de éxito, 404 si no existe el perfil o no tiene códigos asociados

### Mailboxes

#### Obtener Buzón Disponible

- **Método HTTP**: GET
- **URL Completa**: http://localhost:8080/api/mailboxes/available?mailboxSizeId={mailboxSizeId}
- **Headers**: Content-Type: application/json
- **Response Body**: (ver ejemplo arriba)
- **Código de Estado**: 200 en caso de éxito, 404 No hay buzones libres del tamaño solicitado ni de tamaños superiores, 401 o 403 para errores de autenticación
