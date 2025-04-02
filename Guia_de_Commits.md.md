# Guía de Commits para el Backend con Spring Boot 🔧

Esta guía define los tipos de commits que utilizaremos en el desarrollo del backend del proyecto **Buzón Inteligente**. El formato de cada mensaje de commit debe seguir la siguiente estructura:

```
<tipo>: <título breve> 
<cuerpo opcional que detalla el cambio>
```

**Ejemplo:**

```
feat: Implementar registro de usuarios 
Se añadió la funcionalidad para registrar usuarios y generar un código único, permitiendo la integración con el módulo de entrega.
```

## Tipos de Commits

| Commit Type | Título | Descripción |
|-------------|--------|-------------|
| **feat** | Funcionalidad | Se añade una nueva funcionalidad o endpoint al backend. |
| **fix** | Corrección de error | Se corrige un bug en la lógica del backend o en la integración con otros módulos. |
| **docs** | Documentación | Cambios en la documentación técnica, comentarios en el código o en la API. |
| **style** | Estilo | Cambios en la estructura del código que no afectan la funcionalidad (formato, indentación, etc.). |
| **refactor** | Refactorización | Mejoras en el código sin añadir funcionalidades ni corregir errores, buscando mayor legibilidad o mantenimiento. |
| **perf** | Rendimiento | Modificaciones para optimizar el rendimiento del backend. |
| **test** | Pruebas | Adición o corrección de pruebas unitarias o de integración. |
| **build** | Construcción | Cambios que afectan la configuración del proyecto o las dependencias (por ejemplo, actualizaciones en Maven o Gradle). |
| **ci** | Integración continua | Ajustes en la configuración de CI/CD, scripts o herramientas de integración. |
| **chore** | Tareas generales | Otras tareas que no modifican la lógica del código (limpieza, refactorización de scripts, etc.). |
| **revert** | Reversión | Se revierte un commit anterior. |

## Ejemplos de Commits

### Ejemplo 1: Commit de Funcionalidad

```
feat: Implementar endpoint de registro de usuarios
 Se creó el endpoint POST /api/usuarios para registrar nuevos usuarios. Se valida la entrada y se genera un código único para la apertura del buzón.
```

### Ejemplo 2: Commit de Corrección de Error

```
fix: Corregir error en la generación de códigos
 Se solucionó un bug que provocaba la duplicación de códigos al registrar usuarios, garantizando la unicidad de cada código.
```

### Ejemplo 3: Commit de Documentación

```
docs: Actualizar documentación de la API de usuarios
Se agregó la descripción y ejemplos de uso para el endpoint de registro de usuarios en el archivo README.md.
```

### Ejemplo 4: Commit de Pruebas

```
test: Añadir pruebas unitarias para el servicio de registro Se incorporaron pruebas unitarias para validar la lógica de generación de códigos y manejo de errores en el servicio de registro.
```

## Recomendaciones Adicionales

* **Claridad:** Asegúrate de que el mensaje del commit sea claro y descriptivo. El título debe resumir el cambio en pocas palabras y el cuerpo, si es necesario, detallar el "porqué" y "cómo".
* **Consistencia:** Utiliza siempre el mismo formato para facilitar la revisión y el seguimiento de la historia del proyecto.
* **Referencias:** Si el commit está relacionado con un ticket Jira, incluye la referencia al mismo (por ejemplo, `PROY-123`) en el cuerpo del mensaje.
