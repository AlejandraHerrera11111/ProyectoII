# Especificación de la funcionalidad de panel de administración

**Rama** `002-panel-administracion`  
**Fecha** 2026-12-18  
**Estado** Borrador  
**Solicitud original** La protectora dispone de un panel de administración desde el que puede gestionar los animales disponibles para adopción, añadir nuevos animales, modificar sus datos, eliminarlos y actualizar su estado de adopción. También puede consultar las solicitudes de adopción recibidas, visualizar los datos de los solicitantes y gestionar el estado de cada solicitud. La interfaz debe ser responsive y de fácil navegación.

## Escenarios de usuario y pruebas

### Historia 1. Revisar y gestionar las solicitudes de adopción (P1)

Como miembro del equipo de la protectora, quiero ver las solicitudes recibidas con los datos de cada solicitante y cambiar su estado para organizar las adopciones.

**Prioridad.** Organizar las solicitudes es la necesidad principal de la protectora; sin esta historia, las solicitudes enviadas desde el catálogo no tienen quien las atienda.

**Prueba independiente.** Preparar solicitudes para varios animales en distintos estados y comprobar el listado, el detalle y los cambios de estado.

1. **Dadas** solicitudes recibidas para varios animales, **cuando** abro el apartado de solicitudes, **entonces** veo todas, de la más reciente a la más antigua, con el nombre del animal, el nombre del solicitante, la fecha de recepción y su estado.
2. **Dado** el listado de solicitudes, **cuando** filtro por estado o por animal, **entonces** solo veo las que cumplen todos los filtros activos y puedo retirarlos para volver al listado completo.
3. **Dada** una solicitud, **cuando** la abro, **entonces** veo el nombre y el correo del solicitante, el animal al que corresponde, la fecha de recepción y su estado actual.
4. **Dada** una solicitud pendiente, **cuando** cambio su estado a «En revisión», «Aprobada» o «Rechazada», **entonces** el nuevo estado se guarda, se muestra una confirmación y el listado refleja el cambio.
5. **Dada** una solicitud aprobada, **cuando** se guarda el cambio, **entonces** el animal correspondiente pasa a «Reservado» si estaba «Disponible», y el resto de sus solicitudes conservan su estado.

### Historia 2. Dar de alta y editar animales (P1)

Como miembro del equipo de la protectora, quiero añadir animales nuevos y corregir sus datos para que el catálogo público esté completo y al día.

**Prioridad.** Sin altas ni ediciones, el catálogo público no se puede mantener sin intervención técnica.

**Prueba independiente.** Dar de alta un animal con datos válidos e inválidos, editarlo y comprobar el resultado en el panel y en el catálogo público.

1. **Dado** el apartado de animales, **cuando** lo abro, **entonces** veo todos los animales, en cualquier estado, con su nombre, especie, estado y una fotografía en miniatura.
2. **Dado** el formulario de alta, **cuando** introduzco nombre, especie, edad, tamaño, descripción y al menos una fotografía válidos y guardo, **entonces** el animal se registra como «Disponible», aparece en el listado del panel y en el catálogo público.
3. **Dado** un campo obligatorio vacío o un valor fuera de rango, **cuando** intento guardar, **entonces** cada campo afectado muestra un mensaje, se conservan los datos introducidos y el animal no se registra ni se modifica.
4. **Dado** un animal existente, **cuando** modifico sus datos o sus fotografías y guardo, **entonces** los cambios se muestran en el panel y en su ficha pública.
5. **Dado** un formulario con cambios sin guardar, **cuando** intento salir de él, **entonces** se me pide confirmación antes de descartar los cambios.

### Historia 3. Actualizar el estado de adopción de un animal (P2)

Como miembro del equipo de la protectora, quiero cambiar el estado de un animal para que el catálogo solo ofrezca los animales que realmente se pueden adoptar.

**Prioridad.** Mantiene el catálogo fiel a la realidad; se puede suplir de forma temporal editando el animal, pero es una tarea frecuente que debe ser rápida.

**Prueba independiente.** Cambiar el estado de animales preparados y comprobar su visibilidad en el catálogo público y en el formulario de solicitud.

1. **Dado** un animal no archivado, **cuando** cambio su estado entre «Disponible», «Reservado» y «Adoptado» desde el listado o desde su ficha en el panel, **entonces** el nuevo estado se guarda con una sola acción de confirmación.
2. **Dado** un animal que pasa a «Reservado» o «Adoptado», **cuando** se guarda el cambio, **entonces** deja de aparecer como disponible en el catálogo público y no admite nuevas solicitudes.
3. **Dado** un animal que vuelve a «Disponible», **cuando** se guarda el cambio, **entonces** vuelve a aparecer en el catálogo público y admite solicitudes.

### Historia 4. Archivar y eliminar animales (P3)

Como miembro del equipo de la protectora, quiero archivar los animales que dejan de estar disponibles por motivos ajenos a la adopción y eliminar los que no deben figurar, sin perder solicitudes que aún no se han atendido.

**Prioridad.** Es una operación poco frecuente; el cambio de estado cubre la mayoría de los casos de retirada.

**Prueba independiente.** Archivar y eliminar animales sin solicitudes, con solicitudes ya gestionadas y con solicitudes pendientes o en revisión, y comprobar el resultado en el panel, en el catálogo público y en el apartado de solicitudes.

1. **Dado** un animal, **cuando** pido archivarlo, **entonces** debo indicar el motivo («Fallecido», «Trasladado» u «Otro», con una descripción obligatoria en este último caso) y se muestra una confirmación que informa de que dejará de aparecer en el catálogo público y de cuántas solicitudes pendientes o en revisión se cerrarán.
2. **Dada** esa confirmación, **cuando** confirmo, **entonces** el animal pasa a «Archivado» con su motivo, deja de aparecer en el catálogo público, conserva sus datos y solicitudes en el panel, y sus solicitudes «Pendiente» o «En revisión» pasan a «Cerrada» con el motivo del archivo como motivo de cierre.
3. **Dado** un animal sin solicitudes, **cuando** pido eliminarlo, **entonces** se muestra una confirmación con su nombre que advierte de que la eliminación es definitiva y, si confirmo, desaparece del panel y del catálogo público.
4. **Dado** un animal cuyas solicitudes están todas gestionadas («Aprobada», «Rechazada» o «Cerrada»), **cuando** pido eliminarlo, **entonces** la confirmación advierte de que también se eliminarán definitivamente sus N solicitudes y, si confirmo, se eliminan el animal y todas sus solicitudes.
5. **Dado** un animal con al menos una solicitud «Pendiente» o «En revisión», **cuando** pido eliminarlo, **entonces** la eliminación se impide, se indica cuántas solicitudes quedan por gestionar y se ofrece archivarlo como alternativa.
6. **Dada** cualquier confirmación de archivo o eliminación, **cuando** la cancelo, **entonces** el animal y sus solicitudes se conservan sin cambios.

### Historia 5. Usar el panel desde el móvil (P2)

Como miembro del equipo de la protectora, quiero usar el panel desde el móvil para atender solicitudes y actualizar animales sin depender de un ordenador.

**Prioridad.** El equipo trabaja con frecuencia fuera de la oficina; afecta a todas las historias anteriores.

**Prueba independiente.** Recorrer las historias 1 a 4 en pantallas de 320 y 390 píxeles de ancho y en una pantalla de escritorio.

1. **Dada** una pantalla móvil de 320 o 390 píxeles de ancho, **cuando** consulto solicitudes, cambio estados, doy de alta, edito o elimino un animal, **entonces** puedo leer el contenido y usar los controles con el dedo sin desplazamiento horizontal de la página.
2. **Dada** cualquier pantalla del panel, **cuando** quiero ir a otro apartado, **entonces** llego a «Animales» o «Solicitudes» con una sola acción desde un menú siempre accesible.

### Casos límite

- Si no hay animales o no hay solicitudes, el apartado correspondiente muestra un mensaje de listado vacío; si hay datos pero ninguno cumple los filtros, muestra un mensaje de búsqueda sin resultados y permite limpiar los filtros.
- Si una fotografía no se puede subir (formato no admitido o tamaño excesivo), se informa del motivo y se conservan el resto de datos del formulario.
- Si falla el guardado de cualquier cambio, se informa del fallo, se conservan los datos y se puede reintentar; nunca se muestra una confirmación de un cambio que no se ha guardado.
- Si se activa varias veces la acción de guardar o eliminar mientras se procesa, el cambio se aplica una sola vez.
- Si dos miembros del equipo modifican el mismo animal o la misma solicitud a la vez, prevalece el último cambio guardado y el panel muestra siempre el estado guardado tras recargar.
- Si una solicitud corresponde a un animal «Reservado», «Adoptado» o «Archivado», sigue visible en el apartado de solicitudes con el estado actual del animal.
- Quien intente abrir cualquier pantalla del panel sin haber introducido la contraseña, o tras cerrar la sesión, es enviado a la pantalla de acceso y no ve ningún dato del panel.
- Si llega una nueva solicitud para un animal mientras se está archivando o eliminando, la solicitud no se registra o queda incluida en el cierre o la eliminación; nunca queda una solicitud pendiente asociada a un animal archivado o eliminado.

## Requisitos

### Requisitos funcionales

- **FR-001.** Restringir el acceso al panel y a todas sus operaciones mediante una única contraseña compartida por el equipo de la protectora. Con una contraseña incorrecta se muestra un mensaje de error sin revelar ningún dato. El panel ofrece una opción para cerrar la sesión. Los datos de los solicitantes nunca deben ser accesibles desde las páginas públicas.
- **FR-002.** Listar todos los animales en cualquier estado, con nombre, especie, estado y fotografía en miniatura, y permitir buscar por nombre y filtrar por estado.
- **FR-003.** Permitir dar de alta un animal con nombre, especie, edad, tamaño, descripción y al menos una fotografía. Todos los campos son obligatorios; el animal se crea con estado «Disponible».
- **FR-004.** Validar los datos de alta y edición: nombre con al menos un carácter distinto de espacio, especie y tamaño dentro de los valores admitidos, edad no negativa y fotografías en formato de imagen admitido y con tamaño máximo de 5 MB cada una. Ante errores, indicar los campos afectados y conservar los datos introducidos.
- **FR-005.** Permitir modificar cualquier dato de un animal existente, añadir y quitar fotografías y conservar siempre al menos una.
- **FR-006.** Permitir cambiar el estado de adopción de un animal no archivado entre «Disponible», «Reservado» y «Adoptado». Solo los animales «Disponible» aparecen como disponibles en el catálogo público y admiten nuevas solicitudes. El estado «Archivado» solo se asigna mediante la acción de archivar (FR-007).
- **FR-007.** Permitir archivar un animal indicando el motivo («Fallecido», «Trasladado» u «Otro» con descripción obligatoria). Un animal archivado pasa a «Archivado», deja de aparecer en el catálogo público, no admite solicitudes y conserva sus datos y solicitudes en el panel. Sus solicitudes «Pendiente» o «En revisión» pasan automáticamente a «Cerrada», con el motivo del archivo como motivo de cierre.
- **FR-007a.** Permitir eliminar definitivamente un animal solo si no tiene solicitudes «Pendiente» ni «En revisión». La eliminación borra también todas sus solicitudes asociadas. Si tiene solicitudes pendientes o en revisión, impedir la eliminación, indicar cuántas quedan por gestionar y ofrecer archivarlo.
- **FR-007b.** Antes de archivar o eliminar un animal, pedir confirmación mostrando su nombre y las consecuencias de la acción: visibilidad en el catálogo, número de solicitudes que se cerrarán o se eliminarán y, en la eliminación, que es irreversible.
- **FR-008.** Listar las solicitudes de la más reciente a la más antigua, con animal, nombre del solicitante, fecha de recepción y estado, y permitir filtrarlas por estado y por animal de forma combinada.
- **FR-009.** Mostrar el detalle de una solicitud con el nombre y el correo del solicitante, el animal, su estado actual, la fecha de recepción y el estado de la solicitud.
- **FR-010.** Permitir cambiar el estado de una solicitud entre «Pendiente», «En revisión», «Aprobada» y «Rechazada». Las solicitudes nuevas llegan como «Pendiente». El estado «Cerrada» solo lo asigna el archivo de un animal, se muestra con su motivo de cierre y no se puede cambiar.
- **FR-011.** Al aprobar una solicitud de un animal «Disponible», cambiar el animal a «Reservado». El resto de solicitudes de ese animal conservan su estado hasta que el equipo las gestione.
- **FR-012.** Mostrar una confirmación tras cada cambio guardado e informar de los fallos sin perder los datos introducidos. Aplicar como máximo una vez cada acción aunque se active repetidamente mientras se procesa.
- **FR-013.** Pedir confirmación antes de descartar cambios sin guardar en un formulario.
- **FR-014.** Ofrecer en todas las pantallas del panel un menú siempre accesible para ir a «Animales» y «Solicitudes» con una sola acción.
- **FR-015.** Adaptar todas las pantallas del panel a pantallas de 320 píxeles de ancho en adelante, con controles utilizables con el dedo y sin desplazamiento horizontal de la página.

### Entidades principales

- **Animal.** Nombre, especie, edad, tamaño, descripción, una o varias fotografías y estado («Disponible», «Reservado», «Adoptado» o «Archivado»). Si está archivado, guarda el motivo del archivo. Puede tener varias solicitudes.
- **Solicitud de adopción.** Animal al que corresponde, nombre y correo del solicitante, fecha de recepción, estado («Pendiente», «En revisión», «Aprobada», «Rechazada» o «Cerrada») y, si está cerrada, motivo del cierre. Cada solicitud corresponde a un único animal.

## Criterios de éxito

### Resultados medibles

- **SC-001.** Un miembro del equipo da de alta un animal completo, con fotografía, en menos de 3 minutos, y el animal aparece en el catálogo público inmediatamente después de guardarlo.
- **SC-002.** Un miembro del equipo localiza una solicitud concreta y cambia su estado en menos de 1 minuto desde que abre el panel.
- **SC-003.** En el 100 % de los casos preparados, el catálogo público muestra como disponibles exactamente los animales en estado «Disponible» tras cualquier alta, edición, cambio de estado o eliminación.
- **SC-004.** El 100 % de los intentos de acceso no autorizado al panel y a los datos de solicitantes son rechazados sin mostrar ningún dato.
- **SC-005.** En el 100 % de los casos preparados, archivar o eliminar un animal nunca deja solicitudes «Pendiente» ni «En revisión» asociadas a él, y ninguna eliminación se completa sin la confirmación previa del equipo.
- **SC-006.** En una prueba de uso, al menos 4 de 5 miembros del equipo completan sin ayuda, desde el móvil, el alta de un animal y la gestión de una solicitud, a 320 y 390 píxeles de ancho.

## Supuestos

- El panel lo usan unas pocas personas del equipo de la protectora (menos de 10) y todas tienen los mismos permisos; no se distinguen roles ni se registra quién hace cada cambio.
- La contraseña compartida se define en la configuración del servidor, fuera de la aplicación; el panel no ofrece cambiarla ni recuperarla.
- Un animal archivado no se puede reactivar ni cambiar de estado desde el panel en esta entrega; sí se puede consultar y eliminar según FR-007a.
- Los datos de los solicitantes son los que recoge el formulario del catálogo (especificación 001): nombre, correo y fecha de recepción. El panel no permite crear ni editar solicitudes, solo cambiar su estado.
- Los valores de especie y tamaño son los mismos que usa el filtro del catálogo público (especificación 001).
- Cambiar el estado de una solicitud no notifica al solicitante; los avisos por correo quedan fuera de esta entrega, como indica la propuesta del proyecto. El contacto con el solicitante se hace fuera de la aplicación con el correo mostrado en el panel.
- No se guarda un historial de cambios de estado; solo el estado actual.
- No se exige que el animal tenga solicitudes aprobadas para marcarlo como «Adoptado»: el equipo puede registrar adopciones gestionadas fuera de la aplicación.
