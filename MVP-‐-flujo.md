# 🔄 Flujo Completo MVP – Proyecto Buzón Inteligente

---

## 🌐 WEB

### 🏠 1. Home Page (pública)

**Botones:**
- Iniciar Sesión (`/login`)
- Registrarse (`/registro`)

---

### 📝 2. Vista Registro (`/registro`)

Formulario con los siguientes campos:
- Nombre
- Apellidos
- DNI
- Email
- Contraseña

➡ Registro sin validación externa.  
➡ Al registrarse → redirección a Login.

---

### 🔐 3. Vista Login (`/login`)

Formulario con:
- Email
- Contraseña

Enlace: “¿Olvidaste tu contraseña?”  
➡ Al iniciar sesión → redirección a `/dashboard`.

---

### 🧑‍💼 4. Dashboard (`/dashboard`)

**Contenido:**
- Bienvenida al usuario (nombre).
- 🔔 Campanita de notificaciones con badge dinámico.  
  Ej: `🔔 3` si hay 3 sin leer → click muestra `/notificaciones`.

**Listado de pedidos:**
- Nombre del paquete  
- Código  
- Estado  
- Botón "Ver detalles" → redirige a `/detalle-pedido/:id`

**Botón "Generar nuevo pedido"** → abre modal:
- Input: Nombre del paquete
- Botón "Añadir más" → más inputs
- Botón "Generar código" → genera un único código para todos los paquetes

➡ Al guardar: actualiza lista de pedidos

---

### 📦 5. Vista Detalles de Pedido (`/detalle-pedido/:id`)

**Información mostrada:**
- Nombre del paquete
- Código generado
- Fecha
- Estado: `Pendiente` / `Entregado` / `Entrega parcial`
- Número de Locker (si aplica)
- Iconos de estado: ✅ / ⏳ / ⚠

---

### 🔔 6. Vista Notificaciones (`/notificaciones`)

Lista ordenada por fecha (más reciente primero).

**Cada notificación muestra:**
- 📅 Fecha
- 📦 Nombre del paquete
- Código
- Estado: `Entregado` / `Entrega Parcial` / `Error`

➡ Al entrar: se marcan como leídas automáticamente  
➡ El badge de notificaciones se actualiza

---

## 📦 LOCKER

### 🖥️ Pantalla de Inicio

**Botones:**
- Realizar entrega (flujo repartidor)
- Recoger pedido (flujo destinatario)

---

## 🚚 REPARTIDOR — FLUJO DE ENTREGA

### 1. Pantalla de Inicio
Mensaje: “Introduce el código de entrega”  
→ Campo de texto para código generado por el usuario.

---

### 2. Validación del Código

El sistema verifica:
- ¿El código existe?
- ¿Tiene paquetes pendientes?

❌ Si no es válido → “Código incorrecto o ya entregado”  
🔘 Botón: “Contactar destinatario” (sin mostrar datos)

---

### 3. Selección de Compartimento

Mensaje: “¿Qué tamaño necesita?”  
Opciones: `Pequeño / Mediano / Grande`

⚠ Si no hay compartimento disponible → mensaje + sugerencias

---

### 4. Apertura del Compartimento

Se abren automáticamente los compartimentos de los paquetes seleccionados.  
Instrucción: “Recoge tu(s) paquete(s) y cierra la puerta”

---

### 5. Tras el Cierre

Opciones en pantalla:
- ➕ Depositar otro paquete (mismo código)
- ✅ Finalizar entrega
- ❌ Cancelar entrega (por cierre accidental)

---

### 6. Notificación al Usuario

🟢 Se envía notificación push:  
“Paquete entregado el [fecha], código: XXXX”  
🟢 Estado del pedido en dashboard → `Entregado` o `Entregado Parcialmente`

---

## 👤 DESTINATARIO — FLUJO DE RECOGIDA

### 1. Pantalla de Inicio

Mensaje: “Introduce tu credencial permanente”  
→ Campo para introducirla

---

### 2. Validación del Código

El sistema verifica:
- ¿El código es válido?
- ¿Hay paquetes pendientes?

❌ Si no es válido → mensaje de error

---

### 3. Lista de Paquetes Asociados

Se muestra:
- Nombre del paquete
- Código

✅ Usuario selecciona cuáles recoger (checkbox)

---

### 4. Apertura del Compartimento

➡ Se abren automáticamente los compartimentos seleccionados  
Instrucción: “Recoge tu(s) paquete(s) y cierra la puerta”

---

### 5. Tras el Cierre

Opciones:
- ✅ Confirmar recogida  
- ⏳ Posponer recogida  
- 🔁 Reabrir compartimento

---

### 6. Estado y Notificación

- Si todos los paquetes se recogen → `Recogido`
- Si solo algunos → `Recogida Parcial`

🔔 Notificación generada en la web:  
“Has recogido el paquete: [nombre] – Fecha: [fecha]”
