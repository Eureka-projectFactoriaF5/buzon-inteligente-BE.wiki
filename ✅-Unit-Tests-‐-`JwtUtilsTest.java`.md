

Este documento describe la cobertura y estructura de la clase de pruebas unitarias para la utilidad de JWT (`JwtUtils`) del proyecto.

## 🎯 Objetivo de los Tests

La clase `JwtUtilsTest` asegura que todas las funcionalidades críticas relacionadas con la generación, validación y extracción de tokens JWT están correctamente cubiertas, garantizando la fiabilidad del sistema de autenticación.

Se han aplicado buenas prácticas de:
- Extracción de datos comunes a variables de clase para evitar duplicaciones.
- Nombres de métodos descriptivos para mejorar la legibilidad.
- Cobertura completa de excepciones y flujos válidos e inválidos.

---

## 🧩 Estructura del Test

- **Tecnologías usadas:**
  - JUnit 5
  - Mockito para mocks (`HttpServletRequest`)
  - ReflectionTestUtils para inyectar dependencias internas

- **Dependencias mockeadas:**
  - `HttpServletRequest`: para simular la cabecera de autorización.

- **Configuración común:**
  - `jwtSecret`: clave secreta para firmar el token.
  - `jwtExpirationMs`: tiempo de expiración del token.
  - `validToken`: token generado en el `@BeforeEach` reutilizable en múltiples pruebas.

---

## ✅ Cobertura de Funcionalidades

| Test | Descripción | Resultado esperado |
|------|-------------|------------------|
| `testShouldGenerateNonNullJwtToken` | Generación básica de un token JWT | Token no debe ser null |
| `testShouldValidateJwtTokenSuccessfully` | Validación de un token válido | Token debe ser válido |
| `testShouldExtractUsernameAndClaimsFromJwtToken` | Extracción de username y claims (`role`, `dni`) | Valores extraídos coinciden con los esperados |
| `testShouldDetectExpiredJwtToken` | Token con expiración inmediata | Token detectado como expirado, excepción lanzada |
| `testShouldExtractJwtFromAuthorizationHeader` | Extracción del token desde la cabecera HTTP Authorization | Token extraído correctamente |
| `testShouldReturnNullWhenAuthorizationHeaderIsMissingBearerPrefix` | Cabecera Authorization sin prefijo "Bearer" | Token extraído es `null` |
| `testShouldDetectMalformedJwtToken` | Token con estructura inválida | Token inválido detectado |
| `testShouldDetectUnsupportedJwtToken` | Token con algoritmo no soportado ("none") | Token inválido detectado |
| `testShouldDetectEmptyJwtToken` | Token vacío | Token inválido detectado |
| `testShouldReturnNullWhenAuthorizationHeaderIsNull` | Cabecera Authorization ausente | Token extraído es `null` |

---

## 📈 Cobertura de Excepciones

La clase de tests cubre todas las excepciones manejadas en `validateJwtToken()`:

- ✅ `MalformedJwtException`
- ✅ `ExpiredJwtException`
- ✅ `UnsupportedJwtException`
- ✅ `IllegalArgumentException`

Así garantizamos que todos los flujos de error están correctamente validados y reportados.

---

## 🚀 Mejores prácticas aplicadas

- ✅ Variables reutilizables de clase para eliminar duplicación.
- ✅ Inicialización centralizada en `@BeforeEach`.
- ✅ Nombres de test descriptivos y coherentes.
- ✅ Cobertura completa de flujos normales y excepcionales.
- ✅ Preparado para futura parametrización de tests.

---

## 🛠️ Recomendaciones futuras

- 💡 Considerar parametrizar los tests de tokens inválidos para mayor mantenimiento.
- 💡 Integrar estos tests en la pipeline de CI/CD para validación automática en cada cambio.
- 💡 Explorar cobertura de seguridad avanzada (ej. tokens manipulados externamente, claims maliciosos).

---

## 📝 Contribuciones

Este archivo de pruebas está abierto a mejoras continuas para mantener altos estándares de calidad del proyecto.

---

## 🧩 Autor

*Proyecto de pruebas unitarias desarrollado como parte de la implementación de la seguridad JWT en el proyecto `buzon_inteligente_BE`.*

---

