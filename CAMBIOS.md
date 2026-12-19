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
