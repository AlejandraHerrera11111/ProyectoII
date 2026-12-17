# Especificación de la funcionalidad de catálogo y solicitudes de adopción

**Rama** `001-catalogo-adopcion`  
**Fecha** 2026-12-11  
**Estado** Borrador  
**Solicitud original** Los usuarios pueden consultar un catálogo de animales disponibles para adopción, realizar búsquedas y aplicar filtros por especie, edad y tamaño. Cada animal dispone de una ficha detallada con fotografías, nombre, características, descripción y estado de adopción. Los usuarios pueden enviar solicitudes de adopción mediante un formulario con validación de campos obligatorios y recibir una confirmación del envío. La interfaz debe ser responsive, adaptándose a móviles.

## Escenarios de usuario y pruebas

### Historia 1. Encontrar animales disponibles (P1)

Como persona interesada en adoptar, quiero consultar el catálogo y acotar los resultados para encontrar animales que encajen con mis preferencias.

**Prioridad.** El catálogo permite descubrir qué animales están disponibles.

**Prueba independiente.** Usar un conjunto de animales con distintas especies, edades, tamaños y estados, y comparar los resultados con los datos preparados.

1. **Dado** un catálogo con animales en distintos estados, **cuando** lo abro, **entonces** aparecen todos los disponibles, identificados por su nombre.
2. **Dados** «Luna» y «Lunita» como animales disponibles, **cuando** busco « LUN », **entonces** aparecen ambos junto con cualquier otro disponible cuyo nombre contenga «lun».
3. **Dada** una búsqueda, **cuando** aplico uno o varios filtros de especie, intervalo de edad o tamaño, **entonces** solo veo animales que cumplen el texto y todos los filtros activos. Puedo usar los filtros con la búsqueda vacía.
4. **Dada** una combinación sin coincidencias, **cuando** veo el resultado, **entonces** aparece un mensaje que lo indica y puedo limpiar la búsqueda y los filtros para recuperar el catálogo completo.

### Historia 2. Consultar la ficha de un animal (P1)

Como persona interesada en adoptar, quiero ver las fotografías, características y estado del animal para decidir si solicito su adopción.

**Prioridad.** La ficha ofrece la información necesaria para tomar esa decisión.

**Prueba independiente.** Abrir una ficha preparada con fotografías, características, descripción y estado conocidos.

1. **Dado** un animal del catálogo, **cuando** lo selecciono, **entonces** veo la ficha correspondiente con sus fotografías, nombre, especie, edad, tamaño, descripción y estado de adopción.
2. **Dada** una ficha de un animal que ha dejado de estar disponible, **cuando** vuelvo a abrirla, **entonces** veo el estado actualizado y la opción de solicitar la adopción está deshabilitada o ausente.

### Historia 3. Enviar una solicitud de adopción (P1)

Como persona interesada en un animal disponible, quiero enviar una solicitud y saber si la protectora la ha recibido.

**Prioridad.** El envío permite a la protectora ponerse en contacto con la persona solicitante.

**Prueba independiente.** Abrir el formulario desde una ficha disponible y probar envíos válidos, inválidos y fallidos.

1. **Dada** una ficha disponible, **cuando** abro el formulario, **entonces** veo el nombre del animal y qué campos son obligatorios.
2. **Dado** un nombre vacío o compuesto solo de espacios, o un correo vacío o con formato inválido, **cuando** intento enviar, **entonces** cada campo afectado muestra un mensaje, se conservan los datos introducidos y la solicitud queda sin registrar.
3. **Dados** un nombre y un correo válidos, **cuando** el envío se registra, **entonces** la solicitud queda asociada al animal y aparece una confirmación con su nombre.
4. **Dado** un fallo de registro, **cuando** recibo el resultado, **entonces** se informa del fallo, se conservan los datos y puedo reintentar el envío si el animal sigue disponible.
5. **Dado** que el animal deja de estar disponible mientras completo el formulario, **cuando** intento enviarlo, **entonces** se informa del cambio y la solicitud queda sin registrar.
6. **Dada** una pantalla móvil de 320 o 390 píxeles de ancho, **cuando** recorro el catálogo, busco, filtro, abro una ficha y envío una solicitud, **entonces** puedo leer los resultados, los mensajes y la confirmación, y usar los controles sin desplazamiento horizontal de la página.

### Casos límite

- Si el catálogo carece de animales disponibles, muestra un mensaje de catálogo vacío. Si hay animales disponibles pero quedan fuera de la selección, muestra un mensaje de búsqueda sin resultados.
- Si una fotografía falla, la ficha conserva el resto de la información y muestra un texto alternativo para la imagen afectada.
- Si el usuario activa el envío varias veces mientras se está procesando el mismo intento, se registra como máximo una solicitud.

## Requisitos

### Requisitos funcionales

- **FR-001.** Mostrar en el catálogo los animales disponibles para adopción y permitir abrir su ficha por nombre.
- **FR-002.** Buscar por coincidencia parcial del nombre, ignorando mayúsculas y espacios al principio y al final. Una consulta vacía carece de efecto sobre el listado.
- **FR-003.** Permitir aplicar y retirar de forma independiente los filtros por especie, intervalo de edad y tamaño. Los resultados deben cumplir todos los criterios activos, incluida la búsqueda.
- **FR-004.** Permitir limpiar la búsqueda y los filtros, y distinguir entre un catálogo vacío y una búsqueda sin coincidencias.
- **FR-005.** Mostrar en la ficha las fotografías, el nombre, la especie, la edad, el tamaño, la descripción y el estado de adopción. Mostrar texto alternativo si falla una fotografía.
- **FR-006.** Permitir abrir el formulario desde la ficha de un animal disponible. Identificar al animal y marcar como obligatorios el nombre y el correo electrónico de la persona solicitante.
- **FR-007.** Exigir un nombre con al menos un carácter distinto de espacio y un correo con formato válido. Ante errores de validación, indicar los campos afectados y conservar los datos introducidos.
- **FR-008.** Registrar la solicitud válida asociada al animal y mostrar una confirmación en pantalla con su nombre únicamente después del registro. Registrar como máximo una solicitud por intento, incluso si se activa repetidamente el envío mientras se procesa.
- **FR-009.** Si falla el registro, informar del fallo y conservar los datos para que se pueda reintentar si el animal sigue disponible.
- **FR-010.** Impedir el registro para animales que ya no estén disponibles. Informar del estado en la ficha y, si cambia mientras el formulario está abierto, al intentar el envío.
- **FR-011.** Adaptar el catálogo, la ficha y el formulario a pantallas móviles de 320 píxeles de ancho en adelante, con controles y mensajes utilizables sin desplazamiento horizontal de la página.

### Entidades principales

- **Animal.** Nombre, especie, edad, tamaño, fotografías, descripción y estado de adopción.
- **Solicitud de adopción.** Animal al que corresponde, nombre y correo de la persona solicitante y fecha de recepción. Cada solicitud corresponde a un único animal.

## Criterios de éxito

### Resultados medibles

- **SC-001.** En el 100 % de los casos preparados, se muestran exactamente los animales disponibles que coinciden con la búsqueda y los filtros activos, incluidos los casos de búsqueda vacía y sin resultados.
- **SC-002.** El 100 % de las fichas de prueba muestran los campos requeridos y el estado correcto. Si falla una fotografía, se sigue mostrando el resto de la ficha y el texto alternativo.
- **SC-003.** El 100 % de los envíos válidos registrados muestran una confirmación para el animal correspondiente. Los intentos inválidos, fallidos o dirigidos a animales que ya no están disponibles generan cero confirmaciones.
- **SC-004.** En una prueba de uso móvil, al menos 4 de 5 personas encuentran un animal que cumpla los criterios indicados y completan una solicitud en menos de 3 minutos, sin ayuda. El recorrido completo es utilizable a 320 y 390 píxeles de ancho.

## Supuestos

- La protectora aporta los datos, las fotografías y el estado de adopción de cada animal. La gestión de esas fichas y la revisión de solicitudes por la protectora quedan fuera de esta entrega.
- El catálogo y el formulario son públicos. Se solicita nombre y correo como datos mínimos de contacto y se confirma la recepción en pantalla. El inicio de sesión, los avisos por correo y el seguimiento de solicitudes quedan fuera de esta entrega.
- La búsqueda se acota al nombre. Los tres filtros se pueden combinar entre sí y con el texto de búsqueda.
