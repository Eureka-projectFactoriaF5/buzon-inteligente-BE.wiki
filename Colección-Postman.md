## 📬 Colección Postman – Buzón Inteligente

Esta colección contiene  los endpoints que vamos actualizando en la API del proyecto **Buzón Inteligente**, organizados por carpetas temáticas para facilitar el testing.

### 📁 Estructura de la colección

- `0 - Auth`: Registro y login de usuarios *(no requiere token)*.
- `1 - Perfiles (protegido)`: Gestión del perfil y credencial *(requiere token)*.
- `2 - Códigos de Acceso (protegido)`: Generar y consultar códigos *(requiere token)*.
- `3 - Mailbox`: Endpoints públicos utilizados por el dispositivo físico (locker).
- `4 - Otros Públicos`: Espacio para endpoints no protegidos futuros.

---

### 🔗 Enlace para importar la colección en Postman

[👉 Haz clic aquí para importar la colección en Postman](https://www.postman.com/research-participant-94265531/buzn-inteligente-api-testing/collection/fubrubl/buzn-inteligente-endpoints?action=share&creator=39934580)

---

### ✅ Instrucciones para usar la colección

1. Abre Postman e importa la colección usando el enlace anterior (`Import > Link`).
2. Ejecuta primero el endpoint `POST Login` y copia el token JWT del cuerpo de la respuesta.
3. En las peticiones protegidas, abre la pestaña `Authorization`, selecciona `Bearer Token` y pega tu token.
4. Puedes usar estos **usuarios de prueba** ya preconfigurados en la base de datos:

| Email                        | Contraseña (en texto plano) | Base64 de la contraseña |
|-----------------------------|-----------------------------|--------------------------|
| `bobesponja@example.com`    | `bob12345`                  | `Ym9iMTIzNDU=`           |
| `freddiemercury@example.com`| `mercu12345`                | `bWVyY3UxMjM0NQ==`       |

⚠️ **Importante**: Desde Postman debes enviar la contraseña en **Base64** al hacer login. Si usas texto plano, obtendrás error.

---

### 🛠 Consideraciones

- Todos los datos se reinician cada vez que se reinicia el backend, para facilitar las pruebas.
- Si creas un nuevo usuario, funcionará en la sesión actual, pero no se guarda tras reiniciar el servidor.
- Si usas endpoints protegidos sin token, obtendrás un `401 Unauthorized`.

---

Si tienes dudas, consulta al equipo de backend.

