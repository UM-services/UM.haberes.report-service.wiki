# Issues Activos - Servicio de Reportes

## #29: Mejoras en el formato del recibo de haberes y manejo de nulos
**Creado:** 2025-02-26T18:45:04+00:00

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

