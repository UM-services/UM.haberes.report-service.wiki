# Issues Cerrados - Servicio de Reportes

## #35: Creacion del reporte Novedades docentes pendientes
**Creado:** 2025-04-13T14:44:56+00:00
**Cerrado:** 2025-04-19T22:52:37+00:00

**Milestone:** Migración de reportes

**Labels:** enhancement

# Creacion del reporte Novedades docentes pendientes

## Descripción
Se ha creado el reporte de novedades docentes pendientes

---

## #34: 2025 03 25 docente designacion
**Creado:** 2025-04-06T11:12:03+00:00
**Cerrado:** 2025-04-06T11:15:12+00:00

**Milestone:** Migración de reportes

**Labels:** enhancement

Sin descripción

---

## #33: docs: actualización de versiones y mejora de documentación
**Creado:** 2025-03-29T14:52:03+00:00
**Cerrado:** 2025-03-29T14:53:05+00:00

**Milestone:** Keep project dependencies updated

**Labels:** documentation, enhancement

- Actualización de versiones en dependencias principales

- Implementación de CHANGELOG.md

- Mejora en la documentación del README

- Agregado soporte para Docker

- Corrección del nombre de la aplicación

Closes #32

---

## #32: Actualización de Versiones y Mejora de Documentación
**Creado:** 2025-03-29T14:46:44+00:00
**Cerrado:** 2025-03-29T14:53:06+00:00

**Milestone:** Keep project dependencies updated

**Labels:** documentation, enhancement

# Actualización de Versiones y Mejora de Documentación

## Descripción
Se han realizado actualizaciones de versiones en las dependencias del proyecto y se ha mejorado la documentación con la implementación de un sistema de seguimiento de cambios.

## Cambios Realizados

### 1. Actualización de Versiones en pom.xml
- Spring Boot: 3.4.3 → 3.4.4
- Kotlin: 2.1.10 → 2.1.20
- Spring Cloud: 2024.0.0 → 2024.0.1
- SpringDoc OpenAPI: 2.8.5 → 2.8.6

### 2. Mejoras en README.md
- Actualización de la versión de Maven a 3.8.8+
- Adición de nuevas dependencias:
  - Spring Boot Mail
  - SpringDoc OpenAPI 2.8.6
- Corrección del nombre de la aplicación: `um-report-service` → `haberes-report-service`
- Expansión de la sección de configuración con:
  - Configuración completa de correo electrónico (SMTP)
  - Configuración detallada de Eureka
- Nueva sección de Docker con instrucciones para:
  - Construcción local usando Dockerfile.local
  - Construcción para producción

### 3. Nuevo CHANGELOG.md
- Implementación del formato Keep a Changelog
- Documentación inicial de:
  - Funcionalidades agregadas
  - Cambios de versiones
  - Lista completa de dependencias
- Sección [Unreleased] con cambios pendientes
- Versión inicial [0.0.1-SNAPSHOT]

## Impacto
- Mejora en la mantenibilidad del proyecto
- Mejor trazabilidad de cambios
- Documentación más completa y actualizada
- Proceso de construcción más claro con instrucciones de Docker

## Próximos Pasos
- [ ] Verificar compatibilidad de las nuevas versiones
- [ ] Actualizar la documentación de la API con OpenAPI
- [ ] Implementar pruebas de integración para las nuevas configuraciones
- [ ] Configurar el proceso de CI/CD para las nuevas versiones de Docker

## Labels
- dependencies
- documentation
- enhancement
- maintenance

## Asignado a
@maintainer

## Estado
- [ ] En revisión
- [ ] Aprobado
- [ ] Implementado

---

## #31: achica la letra del aporte jubilatorio
**Creado:** 2025-02-26T20:03:58+00:00
**Cerrado:** 2025-02-26T20:04:27+00:00

**Milestone:** Bonos de Sueldos

**Labels:** enhancement

Sin descripción

---

## #30: refactor: mejorar formato del recibo y manejo de nulos
**Creado:** 2025-02-26T18:51:54+00:00
**Cerrado:** 2025-02-26T18:53:12+00:00

**Milestone:** Bonos de Sueldos

**Labels:** enhancement

- Agrega validaciones de nulos usando Objects.requireNonNull()
- Reorganiza y mejora el formato del período liquidado
- Aumenta tamaño de fuente para mejor legibilidad
- Optimiza el formato de números y fechas
- Mejora el manejo de colecciones usando getFirst()
- Reorganiza la estructura del documento para mejor presentación

Closes #29

---

## #29: Mejoras en el formato del recibo de haberes y manejo de nulos
**Creado:** 2025-02-26T18:45:04+00:00
**Cerrado:** 2025-02-26T18:53:14+00:00

**Milestone:** Bonos de Sueldos

**Labels:** enhancement

# Mejoras en el formato del recibo de haberes y manejo de nulos

## Descripción
Se requieren realizar mejoras en el formato del recibo de haberes y agregar validaciones de nulos para evitar posibles NullPointerException en la generación de PDFs.

## Cambios necesarios

### Mejoras de formato
1. Reorganizar la información del período liquidado y aporte jubilatorio
2. Aumentar el tamaño de fuente del período liquidado para mejor legibilidad
3. Mejorar el espaciado y alineación de elementos en el recibo

### Manejo de nulos
1. Agregar validaciones usando Objects.requireNonNull() para:
   - LegajoId
   - Dependencia
   - Categoría
   - Fechas (pago, desde, hasta, depósito)
   - CargoClase y sus propiedades relacionadas
   - Códigos y sus propiedades

## Detalles técnicos
- Usar Objects.requireNonNull() para validar objetos que no deben ser nulos
- Actualizar el formato de números eliminando conversiones innecesarias a String
- Reemplazar get(0) por getFirst() en colecciones de índices
- Reorganizar la estructura del documento PDF para mejor presentación

## Beneficios
- Mayor robustez del código al manejar valores nulos
- Mejor legibilidad del recibo de haberes
- Prevención de errores en tiempo de ejecución

## Tipo de cambio
- [x] Mejora de código existente
- [x] Mejora de formato
- [x] Corrección de bugs potenciales

## Checklist
- [ ] Implementar validaciones de nulos
- [ ] Actualizar formato del recibo
- [ ] Probar generación de PDFs con datos reales
- [ ] Verificar que no haya regresiones en el formato
- [ ] Validar la legibilidad del recibo generado

---

## #28: feat: actualizar dependencias y agregar Spring Boot Validation
**Creado:** 2025-02-21T22:45:52+00:00
**Cerrado:** 2025-02-21T22:46:02+00:00

**Milestone:** Keep project dependencies updated

**Labels:** enhancement

- Actualiza Spring Boot de 3.4.2 a 3.4.3
- Actualiza springdoc-openapi-starter-webmvc-ui de 2.7.0 a 2.8.5
- Agrega dependencia spring-boot-starter-validation para soporte de validaciones
- Actualiza documentación en README.md

Closes #27

---

## #27: Actualización de dependencias y adición de Spring Boot Validation
**Creado:** 2025-02-21T22:43:58+00:00
**Cerrado:** 2025-02-21T22:46:03+00:00

**Milestone:** Keep project dependencies updated

**Labels:** documentation, enhancement

# Actualización de dependencias y adición de Spring Boot Validation

## Descripción
Se requiere actualizar las versiones de algunas dependencias del proyecto y agregar soporte para validaciones mediante Spring Boot Validation.

## Cambios necesarios
1. Actualizar Spring Boot de 3.4.2 a 3.4.3
2. Actualizar springdoc-openapi-starter-webmvc-ui de 2.7.0 a 2.8.5
3. Agregar dependencia spring-boot-starter-validation

## Detalles técnicos
- Actualizar la versión del parent en pom.xml a 3.4.3
- Actualizar la versión de springdoc-openapi en pom.xml a 2.8.5
- Agregar la nueva dependencia de validation en pom.xml
- Actualizar README.md para reflejar los cambios en las dependencias

## Beneficios
- Mejoras de seguridad y rendimiento con las últimas versiones
- Soporte para validaciones de datos mediante anotaciones
- Documentación actualizada de la API con la última versión de OpenAPI

## Tipo de cambio
- [x] Actualización de dependencias
- [x] Nueva funcionalidad (validation)
- [x] Documentación

## Checklist
- [ ] Actualizar pom.xml
- [ ] Actualizar README.md
- [ ] Probar que la aplicación compile correctamente
- [ ] Verificar que los endpoints existentes funcionen correctamente
- [ ] Verificar que la documentación OpenAPI se genere correctamente

---

## #26: add FusionDocente Controller and Service
**Creado:** 2025-02-18T16:46:28+00:00
**Cerrado:** 2025-02-18T16:46:40+00:00

**Milestone:** Migración de reportes

**Labels:** enhancement

Sin descripción

---

## #25: 2025 01 21 add comparaciones de codigos
**Creado:** 2025-02-18T16:42:19+00:00
**Cerrado:** 2025-02-18T16:43:20+00:00

**Milestone:** Migración de reportes

**Labels:** enhancement

Sin descripción

---

## #24: fix(docs): corrige URLs de documentación en README
**Creado:** 2025-02-16T16:49:58+00:00
**Cerrado:** 2025-02-16T16:50:09+00:00

**Milestone:** Documentación

**Labels:** bug, documentation

- Actualiza URL de documentación a UM.haberes.report-service
- Actualiza URL de wiki a UM.haberes.report-service
- Corrige mayúsculas/minúsculas para coincidir con el nombre del repo

Este cambio asegura que los enlaces a la documentación y wiki sean accesibles al usar las URLs con las mayúsculas correctas, evitando errores 404.

Closes #23

---

## #23: Corrección de URLs en la documentación
**Creado:** 2025-02-16T16:48:21+00:00
**Cerrado:** 2025-02-16T16:50:10+00:00

**Milestone:** Documentación

**Labels:** bug, documentation

## Corrección de URLs en la documentación

### Descripción
Los enlaces a la documentación y wiki del proyecto en el README.md contienen URLs incorrectas debido a diferencias en las mayúsculas/minúsculas. Esto puede causar problemas de acceso ya que GitHub distingue entre mayúsculas y minúsculas en las URLs.

### Cambios Necesarios
- [x] Actualizar URL de la documentación:
  - De: `um-services.github.io/um.haberes.report-service`
  - A: `um-services.github.io/UM.haberes.report-service`
- [x] Actualizar URL de la wiki:
  - De: `github.com/UM-services/um.haberes.report-service/wiki`
  - A: `github.com/UM-services/UM.haberes.report-service/wiki`

### Impacto
- Asegura que los usuarios puedan acceder correctamente a la documentación
- Mantiene consistencia con el nombre real del repositorio
- Evita errores 404 al acceder a los enlaces

### Tipo
🐛 Bug Fix

### Etiquetas sugeridas
- documentation
- bug
- quick-fix

---

## #22: 21 implementación de documentación automática y GitHub pages
**Creado:** 2025-02-16T16:30:09+00:00
**Cerrado:** 2025-02-16T16:30:19+00:00

Sin descripción

---

## #21: Implementación de Documentación Automática y GitHub Pages
**Creado:** 2025-02-16T13:46:42+00:00
**Cerrado:** 2025-02-16T16:30:20+00:00

**Milestone:** Documentación

**Labels:** documentation, enhancement

## Implementación de Documentación Automática y GitHub Pages

### Descripción
Se requiere implementar un sistema de documentación automática usando GitHub Pages y Wiki, que se mantenga actualizado con los cambios del proyecto, issues y milestones.

### Tareas
- [x] Configurar GitHub Actions workflow para GitHub Pages
- [x] Implementar scripts Python para:
  - Recolección de datos de GitHub (issues y milestones)
  - Generación de documentación
  - Actualización automática de Wiki
- [x] Configurar Jekyll para GitHub Pages
- [x] Actualizar README con información detallada del proyecto
- [x] Actualizar banner del servicio
- [x] Actualizar dependencias del proyecto

### Archivos Afectados
- `.github/workflows/pages.yml`
- `README.md`
- `docs/_config.yml`
- `docs/index.md`
- `scripts/fetch_github_data.py`
- `scripts/generate_docs.py`
- `scripts/generate_wiki.py`
- `src/main/resources/banner.txt`
- `pom.xml`

### Beneficios
- Documentación actualizada automáticamente
- Mejor visibilidad del estado del proyecto
- Integración continua con GitHub Pages
- Mantenimiento automático de Wiki
- Mejor experiencia para desarrolladores y usuarios

### Tipo
✨ Feature

### Etiquetas sugeridas
- documentation
- automation
- github-pages
- enhancement

---

## #20: Add totales generales
**Creado:** 2025-01-16T10:35:17+00:00
**Cerrado:** 2025-01-16T10:35:26+00:00

Sin descripción

---

## #19: build(deps): bump spring-boot-starter-parent from 3.4.0 to 3.4.1
**Creado:** 2024-12-29T00:53:25+00:00
**Cerrado:** 2024-12-29T00:53:38+00:00

Sin descripción

---

## #18: Actualización de Spring Boot a la versión 3.4.1
**Creado:** 2024-12-29T00:52:32+00:00
**Cerrado:** 2024-12-29T00:53:39+00:00

**Labels:** enhancement

## 📦 Actualización de Spring Boot a la versión 3.4.1

### Descripción
Actualización de la versión de Spring Boot de 3.4.0 a 3.4.1 en el archivo `pom.xml`.

### Cambios realizados
- Se modificó la versión del `spring-boot-starter-parent` de `3.4.0` a `3.4.1`

### Motivación
Mantener el proyecto actualizado con la última versión de Spring Boot para beneficiarnos de:
- Correcciones de bugs
- Mejoras de seguridad
- Optimizaciones de rendimiento

### Tipo de cambio
- [x] Actualización de dependencia
- [ ] Nueva funcionalidad
- [ ] Corrección de bug
- [ ] Documentación

### Checklist
- [ ] Ejecutar suite de tests
- [ ] Verificar que la aplicación inicia correctamente
- [ ] Revisar logs en busca de errores
- [ ] Actualizar documentación si es necesario

### Referencias
- [Spring Boot 3.4.1 Release Notes](https://github.com/spring-projects/spring-boot/releases/tag/v3.4.1)

---

## #17: Upgrading versions spring boot 3.4.0 - spring cloud 2024.0.0 - spring…
**Creado:** 2024-12-06T07:57:19+00:00
**Cerrado:** 2024-12-06T07:57:26+00:00

…doc 2.7.0

---

## #16: Upgrading versions
**Creado:** 2024-11-16T15:38:49+00:00
**Cerrado:** 2024-11-16T15:38:58+00:00

Sin descripción

---

## #15: Upgrading versions
**Creado:** 2024-10-02T09:11:06+00:00
**Cerrado:** 2024-10-02T09:11:13+00:00

Sin descripción

---

## #14: Configuration changed
**Creado:** 2024-09-11T18:31:03+00:00
**Cerrado:** 2024-09-11T18:31:13+00:00

Sin descripción

---

## #13: Thining Dockerfile
**Creado:** 2024-09-09T07:55:58+00:00
**Cerrado:** 2024-09-09T07:56:04+00:00

Sin descripción

---

## #12: Updating maven dependencies
**Creado:** 2024-08-08T23:43:52+00:00
**Cerrado:** 2024-08-08T23:43:58+00:00

Sin descripción

---

## #11: Update README.md
**Creado:** 2024-08-08T23:43:38+00:00
**Cerrado:** 2024-08-08T23:43:44+00:00

Sin descripción

---

## #10: Report cursos docentes sent to report-service
**Creado:** 2024-07-28T23:59:16+00:00
**Cerrado:** 2024-07-28T23:59:22+00:00

Sin descripción

---

## #9: Pipeline improved
**Creado:** 2024-07-27T16:50:29+00:00
**Cerrado:** 2024-07-27T16:50:34+00:00

Sin descripción

---

## #8: other attempt with new maven.yml, this time using correct name for de…
**Creado:** 2024-07-22T11:28:58+00:00
**Cerrado:** 2024-07-22T11:29:02+00:00

…ployment

---

## #7: other attempt with new maven.yml, this time with -
**Creado:** 2024-07-22T11:25:17+00:00
**Cerrado:** 2024-07-22T11:25:24+00:00

Sin descripción

---

## #6: other attempt with new maven.yml
**Creado:** 2024-07-22T11:22:12+00:00
**Cerrado:** 2024-07-22T11:22:17+00:00

Sin descripción

---

## #5: maven.yml changed
**Creado:** 2024-07-22T11:16:52+00:00
**Cerrado:** 2024-07-22T11:16:59+00:00

Sin descripción

---

## #4: Send Bono added
**Creado:** 2024-07-22T10:57:48+00:00
**Cerrado:** 2024-07-22T10:57:56+00:00

Sin descripción

---

## #3: Deploy name changed
**Creado:** 2024-07-22T01:05:57+00:00
**Cerrado:** 2024-07-22T01:06:03+00:00

Sin descripción

---

## #2: Deploy name changed
**Creado:** 2024-07-22T01:01:08+00:00
**Cerrado:** 2024-07-22T01:01:13+00:00

Sin descripción

---

## #1: 2024 07 19 going to gateway
**Creado:** 2024-07-21T23:51:31+00:00
**Cerrado:** 2024-07-21T23:51:37+00:00

Sin descripción

---

