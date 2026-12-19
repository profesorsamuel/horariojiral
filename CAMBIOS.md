# Cambios en esta versión

## Errores corregidos
- **Criterio de "en proceso" contradictorio**: el programa dice que no existe mínimo de 24 horas, pero el estado de cada docente seguía usando ese umbral (un docente con 20 clases aparecía "en proceso" para siempre). Ahora un docente es "pendiente" si no tiene clases y "con asignaciones" en cuanto tiene alguna.
- **Consejería bloqueada no se detectaba**: si un docente tenía bloqueada la hora de la consejería (lunes, primera clase), el aviso no aparecía. Ahora sí.
- **Importación de copias JSON incompletas**: una copia antigua o dañada sin la lista de horas bloqueadas de cada docente podía romper la aplicación al abrirla. Ahora se valida antes de cargarla.

## Mejoras
- **Barra de alarma permanente**: aparece en todas las pestañas. Muestra en rojo los errores críticos (con los primeros seis listados), en amarillo lo pendiente y en verde cuando todo está bien. Al aparecer un error nuevo emite un pitido corto y vibración si el dispositivo lo permite.
- **Descargas bloqueadas por cualquier error crítico**: antes solo se bloqueaban por choques de profesor. Ahora también por horas bloqueadas, materias repetidas el mismo día, bloques dobles rotos, exceso de clases o cargas mayores a 30.
- **README real**: el anterior solo contenía texto de prueba.

## Pendiente (no modificado)
- El script de Supabase se carga con `@supabase/supabase-js@2`, sin versión fija. Conviene fijar una versión exacta para que una actualización externa no rompa la aplicación.

# Segunda revisión

## Errores corregidos
- **Las descargas por docente no revisaban errores.** El PDF de un docente y el ZIP de todos los docentes se generaban aunque hubiera choques, horas bloqueadas o cargas excedidas, lo que contradecía el aviso de la barra roja. Ahora usan la misma validación que las de salones.
- **La celda de la consejería (lunes, primera hora) aceptaba materias** desde la lógica interna, aunque la interfaz no la muestra. Ahora la rechaza.

## Mejoras
- **ZIP completo** en la pestaña 5. Horarios: una sola descarga con la carpeta «salones» (HTML y PDF conjunto de los nueve salones) y la carpeta «docentes» (un PDF por docente, numerado).
- **Disponibilidad del docente** muestra también el horario de 7.º cuando es distinto (por ejemplo, «1. 12:20–12:55 (7.º: 12:00–12:25)»), para no bloquear una hora equivocada.

## Revisado y sin problemas
- Lógica de sincronización con Supabase (revisiones, conflictos, reintentos). Sin errores encontrados.
- Script SQL: tabla, políticas RLS y función de guardado con control de revisión. Sin errores encontrados.
- 400 operaciones aleatorias sobre el horario (mover clases, bloques dobles, candados, deshacer/rehacer, reasignar, arrastrar): sin excepciones y con las cuotas y bloques intactos.
- Generación automática: el horario resultante cumple todas las reglas en una validación independiente.

# Tercera revisión: disponibilidad del docente

- **Rediseño completo** de la sección. Ahora es una tabla con días en columnas y horas en filas, con cada casilla legible: «Disponible» o «No disponible», y debajo el salón donde el docente tiene clase.
- **Bloqueo rápido**: tocar un día bloquea o libera toda su columna; tocar una hora (1.ª, 2.ª…) bloquea o libera toda su fila. La recreo no se puede bloquear.
- **Resumen con cifras**: horas bloqueadas, disponibles y advertencia si alguna hora bloqueada ya tiene clase asignada. Incluye leyenda.
- **Horario de 7.º** se muestra junto a la hora cuando es distinto, en lugar de amontonarlo en la casilla.
- **Copiar disponibilidad** a otro docente y **Dejar todo disponible**, ambos con confirmación.
- Las horas bloqueadas con clase asignada se marcan también en la barra de alarma, como antes.

# Cuarta revisión: resaltar materias

- **El resaltado no se veía.** La función marcaba las casillas con clases CSS que nunca tuvieron estilo, así que solo cambiaba el contador. Ahora la materia elegida se marca con un borde amarillo y las demás se atenúan.
- **Panel compacto.** Los botones de materias ocupaban varias filas. Ahora es un selector «Resaltar materia» en la barra de herramientas de la pestaña 5. Horarios, junto al selector de salón, con el contador a su lado.

# Quinta revisión: espacio debajo de la tabla

- **El párrafo «Reglas que el programa cuida»** ocupaba unas cinco líneas debajo de la tabla de horarios. Ahora está en un desplegable «Ver reglas que cuida el programa» junto al título de la pestaña 5. Horarios; se abre con un clic.

# Sexta revisión: espacio antes de la tabla

- **Panel «Mover un bloque doble»** (unos 148 píxeles) ahora es un desplegable cerrado. Se abre con un clic y su funcionamiento no cambia.
- **Aviso «Bloques dobles obligatorios»** pasó al desplegable «Ver reglas que cuida el programa».
- **Aviso de estado** por defecto ocupa una sola línea.
- Altura antes de la tabla: de unos 434 a unos 187 píxeles.
