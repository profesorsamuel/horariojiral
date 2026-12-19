# Horario Jiral 2027

Programa para organizar los horarios de 7.º, 8.º y 9.º (nueve salones) del C.E.B.G. El Jiral: docentes, asignación de materias por salón, propuesta automática de horarios sin choques, y descarga de horarios por salón y por docente.

## Archivos

- `index.html`: la aplicación completa (un solo archivo, sin instalación).
- `horario_jiral_supabase.sql`: crea la tabla y la función de guardado en Supabase (ejecutar una vez).
- `horario_jiral_2027_instalacion.txt`: pasos para activar el guardado en todos los dispositivos.
- `CAMBIOS.md`: qué se corrigió y qué se mejoró en esta versión.

## Uso rápido

1. **Docentes**: agrega o corrige nombres.
2. **Asignaciones**: elige un docente y asigna las materias por salón.
3. **Horarios**: pide una propuesta automática o ubica las clases manualmente.
4. **Revisión**: revisa cargas, avisos y errores.
5. **Por profesor**: horario individual y descarga en PDF o ZIP.

La barra superior muestra en todo momento los errores (choques de profesor, horas bloqueadas, repeticiones en el mismo día, cargas mayores a 30 clases). Mientras existan errores críticos no se pueden descargar PDF ni ZIP.

## Reglas que el programa cuida

- Un profesor nunca está en dos salones a la misma hora.
- Una materia no se repite el mismo día, salvo su bloque doble.
- Ciencias Naturales tiene al menos un bloque doble; Agropecuaria, Educación Física, Artística y Familia y Desarrollo tienen sus dos clases juntas.
- Cada docente tiene como máximo una consejería y no más de 30 clases semanales.
- No existe mínimo de horas por docente: la carga depende de sus materias y salones.

## Notas

- Los tramos de 7.º tienen una duración distinta a los de 8.º y 9.º (algunos son de 25 minutos). Confirma esa duración con el centro antes de presentar cargas en horas de reloj.
- El horario se guarda en el navegador de inmediato. La sincronización entre dispositivos requiere completar los pasos de `horario_jiral_2027_instalacion.txt`.
