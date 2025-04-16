# Configuración del Entorno para el Proyecto Buzón Inteligente

Esta guía describe los pasos necesarios para configurar el entorno de desarrollo, la conexión a MySQL y la documentación de los endpoints protegidos, incluyendo detalles sobre las variables de entorno que deben configurarse.

## 1. Variables de Entorno

Antes de iniciar la aplicación, asegúrate de definir las siguientes variables de entorno. Puedes hacerlo mediante un archivo .env  Ejemplo de configuración:

```json
{
  "JWT_SECRET": "YxJjXpizG6SVrUyezu3mh8kAcxmSWXzuZjJA+cUnuYavIXeR8boB9IbsIA7YL+LiaT5rHa+Y5IPsDsj2xXTKGQ==",
  "JWT_EXPIRATION": "86400000",
  "DATABASE_USERNAME": "root",
  "DATABASE_PASSWORD": "clavedemysql"
}
```
Para generar el JWT_SECRET puedes escribir en la consola o copiar el que tenemos en el ejemplo : 

```ini
openssl rand -base64 64
```

En nuestro archivo application.properties, asegúrate de que la URL de conexión a la base de datos esté configurada así:

```ini
spring.datasource.url=jdbc:mysql://${MYSQL_HOST:localhost}:3306/buzoninteligente
spring.datasource.username=${DATABASE_USERNAME}
spring.datasource.password=${DATABASE_PASSWORD}
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```

## 2. Guía para la Instalación y Configuración de MySQL

### 2.1. Descarga e Instalación

```ini
**Descargar MySQL Community Server:**
```

https://dev.mysql.com/downloads/mysql/8.0.html

- Visita la página oficial de MySQL Community Server y descarga la versión correspondiente a tu sistema operativo.

Durante la instalación, el asistente te pedirá configurar:

- **Hostname:** Ingresa localhost para instalaciones locales.
- **Puerto:** El puerto por defecto es 3306.
- **Usuario:** Se creará un usuario root.
- **Contraseña:** Define una contraseña para el usuario root. Esta contraseña debe coincidir con la variable de entorno DATABASE_PASSWORD (por ejemplo, clavedemysql).

**Instalación de MySQL Workbench (opcional pero recomendado):**

- Descarga MySQL Workbench desde MySQL Workbench.
- Esta herramienta gráfica te permitirá gestionar tus bases de datos de forma visual.

### 2.2. Configuración de la Conexión en MySQL Workbench

**Crear una Nueva Conexión:**

1. Abre MySQL Workbench.
2. Haz clic en el icono para crear una nueva conexión.
3. Configura los siguientes parámetros:
   - **Hostname:** localhost
   - **Port:** 3306
   - **Username:** root
   - **Password:** Ingresa la contraseña que configuraste durante la instalación (por ejemplo, clavedemysql).
4. Haz clic en Test Connection para verificar que la conexión sea exitosa.

**Crear la Base de Datos:**

1. Una vez conectado, abre una nueva pestaña de Query y ejecuta:

```sql
CREATE DATABASE buzoninteligente;
```

2. Verifica que la base de datos se creó correctamente ejecutando:

```sql
SHOW DATABASES;
```

Asegúrate de que la base de datos se llame buzoninteligente para que coincida con la URL configurada en application.properties.



## 3. Resumen de Configuración en la Aplicación

**Variables de entorno:**
- Se deben definir para JWT y la conexión a MySQL.

**Conexión a MySQL:**
- Asegúrate de que spring.datasource.url apunte a `jdbc:mysql://${MYSQL_HOST:localhost}:3306/buzoninteligente` y que las variables DATABASE_USERNAME y DATABASE_PASSWORD coincidan con la configuración del servidor MySQL.


