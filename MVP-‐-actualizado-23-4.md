# Objetivo del Proyecto

El buzón inteligente está diseñado para optimizar la recepción de paquetes y la gestión de entregas mediante un sistema automatizado. La solución se centra en facilitar tanto la entrega como la recogida de paquetes, utilizando una plataforma web para el registro de usuarios y la generación de códigos de acceso. La pantalla táctil de la taquilla se dedicará exclusivamente a gestionar la entrega y la recogida.

---

# Características Principales

## Registro de Usuarios

### Plataforma Web:
- Registro y administración de usuarios únicamente desde la web.
- A cada usuario se le asigna una credencial permanente para futuras gestiones de recogida.

### Pantalla Táctil:
- Se utiliza exclusivamente para la entrega y la recogida de paquetes, sin interacciones administrativas.

## Generación de Códigos de Acceso y Asociación con Compras

### Creación del Código:
- Al realizar una compra, se genera un código de acceso de forma automática en la plataforma web.
- El usuario creará un **nombre identificativo** para el código, facilitando la relación con la compra.

### Relación con la Compra:
- Cada código está asociado a una compra, pudiendo estar vinculado a varios paquetes.
- Debido a esta posibilidad de múltiples asociaciones, se han añadido los estados **"Entregado parcial"** y **"Recogido parcial"**.

### Seguridad:
- Los códigos de acceso son **alfanuméricos** para mayor protección.

---

# Proceso de Entrega (para Repartidores)

### Inicio de la Entrega:
- El repartidor accede a la opción **"Entregar paquete"** en la pantalla táctil de la taquilla.

### Ingreso del Código de Acceso:
- El repartidor introduce el código de acceso proporcionado en la dirección de entrega.

### Validación:
- Si el código es inválido, el usuario debe verificarlo con el remitente y corregir el error.

### Falta de Compartimentos Libres:
- Cuando no haya compartimentos disponibles, el sistema indicará que la taquilla está llena y se generará un justificante de entrega fallida.

### Selección y Apertura del Compartimento:
- El sistema ofrece **cuatro tamaños**: **Pequeño, Mediano, Grande y XL**.
- Si el tamaño seleccionado no está disponible, se ofrece la opción de un compartimento mayor.
- Se abre automáticamente una puerta disponible del tamaño elegido.

### Depósito del Paquete:
- Si el paquete no encaja, el repartidor podrá cancelar la operación y seleccionar otro compartimento antes de cerrar la puerta.

### Cierre y Confirmación:
- El sistema detecta el cierre de la puerta, pero el justificante de entrega solo se generará cuando el repartidor **confirme la entrega** del paquete.

---

# Proceso de Recogida (para Usuarios)

### Autenticación Web:
- El usuario ingresa a la plataforma web con su credencial permanente para gestionar la recogida de sus paquetes.

### Selección de Paquetes:
- La plataforma muestra los códigos de acceso con estado **"Entregado"** o **"Entregado parcial"** y su ubicación.
- El usuario selecciona el paquete a recoger.

### Acción en la Taquilla:
- La pantalla táctil de la taquilla se encarga de abrir el compartimento correspondiente una vez que se confirme la recogida.

### Cierre y Registro:
- Tras retirar el paquete y cerrar la puerta, la acción se registra en la web, actualizando el estado correspondiente.

---

# Estados de los Paquetes

- **Pendiente:** Código generado y a la espera de ser recibido.
- **Entrega Fallida:** No fue posible entregar el paquete por falta de espacio en la taquilla.
- **Entregado:** El paquete se encuentra en la taquilla en espera de ser recogido.
- **Entregado Parcial:** Algunos (pero no todos) los paquetes asociados a una compra han sido entregados.
- **Recogido:** El paquete ha sido retirado de la taquilla.
- **Recogido Parcial:** Solo una parte de los paquetes vinculados a la compra han sido recogidos.
- **Pospuesto:** La recogida se ha aplazado por decisión del usuario.
- **No Recogido:** El paquete permanece en la taquilla por superar el tiempo máximo de espera.

---

# Infraestructura Técnica

## Hardware

- Armario metálico modular con compartimentos de cuatro tamaños: **Pequeño, Mediano, Grande y XL**.
- Sistema de apertura manual con llave para casos de avería.
- Pantalla táctil dedicada a la gestión de entrega y recogida.
- Conexión a internet mediante cable o tarjeta SIM.
- Teclado alfanumérico virtual.
- Cerraduras electromecánicas para cada compartimento.
- Cámara de seguridad (opcional).

## Software

### Plataforma Web:
- Gestión de usuarios, generación de códigos de acceso y actualización del estado de los paquetes.

### Pantalla Táctil:
- Exclusivamente para gestionar la entrega y la recogida de paquetes en la taquilla.
