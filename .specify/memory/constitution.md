<!--
Sync Impact Report
- Version change: plantilla sin versión → 1.0.0
- Modified principles: ninguna; se crean los principios iniciales
- Added sections: Principios 1-5, Restricciones técnicas y calidad, Flujo de desarrollo,
  Gobernanza
- Removed sections: placeholders sin contenido
- Follow-up TODOs: ninguno
-->
# Demo Copilot Constitution

## Core Principles

### I. Pruebas automaticas en toda funcionalidad nueva

Toda funcionalidad nueva debe incluir pruebas automaticas antes de considerarse completa.
Las pruebas deben cubrir los casos principales, los errores esperados y los limites relevantes.
Las integraciones tambien deben verificarse mediante pruebas adecuadas a su contrato.
Esta regla garantiza que el comportamiento esperado sea verificable y reduce regresiones.

### II. Cobertura minima del 70 %

La cobertura minima global de pruebas debe ser del 70 %. Cada cambio debe mantener o mejorar
el nivel de cobertura existente y no puede introducir codigo sin pruebas si reduce el
resultado por debajo del umbral.
El reporte de cobertura debe ejecutarse en el flujo de validacion y los incumplimientos deben
bloquear la aceptacion del cambio.

### III. Dependencias justificadas

No se puede incorporar una dependencia nueva sin documentar su necesidad, las alternativas
consideradas y el coste de mantenimiento o seguridad asociado. Las dependencias existentes
deben evitarse cuando una solucion local pequena y mantenible satisfaga el requisito.
Las dependencias deben mantenerse actualizadas y se deben registrar licencias, seguridad y
compatibilidad antes de aprobar su incorporacion.

### IV. Calidad verificable

El codigo debe ser legible, mantenible y comprobable. Las reglas de formato, compilacion,
tipado y analisis disponibles en el proyecto deben pasar antes de aceptar un cambio.
Las comprobaciones deben automatizarse siempre que sea posible y no deben depender de
instrucciones manuales no reproducibles.

### V. Simplicidad y alcance minimo

Cada cambio debe resolver el requisito aprobado sin incorporar comportamiento innecesario.
Las abstracciones, configuraciones y extensiones solo son admisibles cuando responden a una
necesidad presente y documentada.
La complejidad introducida debe ser justificada en el plan o la revision correspondiente.

## Restricciones tecnicas y calidad

- Toda funcionalidad nueva debe incluir pruebas automaticas.
- La cobertura minima global es del 70 %.
- Ninguna dependencia nueva puede incorporarse sin una justificacion registrada.
- Los secretos, credenciales y datos sensibles no pueden incluirse en el codigo ni en
  archivos versionados.
- Las interfaces publicas deben tener una descripcion clara de entradas, resultados y errores.

## Flujo de desarrollo

- El trabajo debe partir de una especificacion o requisito verificable.
- Las pruebas deben definirse para el comportamiento requerido y ejecutarse antes de aceptar
  la implementacion.
- Los cambios deben revisarse como unidades pequenas y reproducibles.
- Cada revision debe confirmar cumplimiento de esta constitucion: pruebas, cobertura,
  dependencias, seguridad y simplicidad.
- Los fallos reproducibles deben registrarse como pruebas antes de corregirse cuando sea
  practico hacerlo.

## Governance

Esta constitucion gobierna las decisiones de especificacion, implementacion, revision y
entrega del proyecto. Las practicas locales solo pueden aplicarse si cumplen estas reglas.

Las modificaciones requieren una propuesta registrada, revision de las partes afectadas y
un plan de migracion cuando cambia el comportamiento existente. El texto debe conservar
principios declarativos, medibles y sin ambiguedades.

- Una enmienda MAYOR aumenta la version en el primer numero y redefine o elimina principios
  o reglas incompatibles.
- Una enmienda MENOR aumenta la version en el segundo numero y agrega principios o secciones
  sustanciales.
- Una correccion de redaccion o una aclaracion sin cambio semantico aumenta la version en el
  tercer numero.
- Toda revision debe actualizar la version, la fecha de modificacion y el informe de impacto
  de sincronizacion antes de la confirmacion.
- Las revisiones periodicas deben comprobar que las pruebas, la cobertura y las dependencias
  siguen cumpliendo esta constitucion.

**Version**: 1.0.0 | **Ratified**: 2026-11-27 | **Last Amended**: 2026-11-27
