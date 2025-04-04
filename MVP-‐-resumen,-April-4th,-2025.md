# 📄 Briefing Final – Proyecto Buzón Inteligente

---

## 🎯 1. Objetivo del Proyecto

El buzón inteligente está diseñado para optimizar la recepción de paquetes y la gestión de entregas mediante un sistema automatizado. Gracias a su integración con la nube y el uso de credenciales permanentes de acceso, permite un flujo eficiente y seguro tanto para repartidores como para destinatarios, reduciendo errores y mejorando la experiencia del usuario.

---

## ⚙️ 2. Características Principales

### 👥 Roles de Usuario
- Usuario (destinatario de paquetes)  
- Repartidor (persona que realiza la entrega)

### 📝 Registro de Usuarios
- Registro exclusivo desde la app móvil (sin validación)  
- Datos requeridos: nombre, apellidos, DNI, email y contraseña

### 🔐 Login
- Acceso con email y contraseña  
- Opción de recuperación de contraseña: “¿Ha olvidado su contraseña?”

### 🧾 Credenciales
- Solo credenciales permanentes y códigos generados por la web para pedidos  
- La recogida se valida mediante la credencial

### 🔔 Notificaciones
- Solo a través de la app móvil

### 📱 Compatibilidad de la App
- Solo disponible para dispositivos Android

### 🔑 Generación de Códigos de Acceso
- Generados automáticamente desde la web  
- Asociados a paquetes específicos  
- Un mismo código puede aplicarse a varios paquetes de una compra  
- Formulario para añadir nombre(s) al/los paquete(s)

### 📦 Mis Pedidos
- Visualización de paquetes generados  
- Datos mostrados: nombre del paquete, código del pedido, estado

### 🔍 Detalles del Pedido
- Incluye: nombre del paquete, código, fecha y estado  
- Si está entregado, también muestra número del Locker

---

## 📤 Entrega por el Repartidor (Locker)

- Acceso mediante pantalla táctil del locker  
- Introducción del código proporcionado por el usuario  
- Si no hay compartimentos disponibles → mensaje en pantalla  
- Selección del tamaño del compartimento (sugerencias si no hay espacio)  
- El compartimento se abre automáticamente  
- Al cerrar la puerta:  
  - Depositar otro paquete  
  - Finalizar entrega  
  - Cancelar entrega (por cierre accidental)

---

## 📲 Notificación al Destinatario

- Notificación push en la app móvil  
- Datos mostrados: fecha de entrega, estado, nombre asignado y código  
- Estado actualizado a:  
  - “Entregado”  
  - “Entregado Parcialmente” (si faltan paquetes)

---

## 📥 Identificación y Recogida de Paquetes (Locker)

- Identificación mediante código de entrega  
- App muestra paquetes disponibles para recogida  
- Usuario selecciona mediante checkbox qué recoger  
- Compartimentos correspondientes se abren  
- Al cerrar puertas, opciones:  
  - Confirmar recogida  
  - Posponer recogida (por tamaño o peso)  
  - Reabrir en caso de cierre accidental

---

## 🧱 3. Infraestructura Técnica

### 🛠️ Hardware
- Taquilla metálica modular con 3 tamaños de compartimentos *(a confirmar)*  
- Pantalla táctil, conexión a internet, cerraduras electromecánicas  
- Apertura manual con llave en caso de fallo  
- Cámara de seguridad opcional  
- Nomenclatura de los Lockers *(a confirmar)*

### 💻 Software de Usuario
- App Android con acceso a:  
  - Registro  
  - Generación de credenciales  
  - Consulta de estado de paquetes

- Estados del paquete:  
  - pendiente  
  - entrega fallida  
  - entregado  
  - entrega parcial  
  - recogido  
  - recogida parcial  
  - pospuesto  
  - no recogido
