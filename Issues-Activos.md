# Issues Activos - Servicio de Reportes

## #27: Actualización de dependencias y adición de Spring Boot Validation
**Creado:** 2025-02-21T22:43:58+00:00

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

