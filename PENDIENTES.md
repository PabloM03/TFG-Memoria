# Pendientes de la memoria

Lista viva de lo que falta. En el `.tex`, cada punto que necesita al autor está
marcado con un comentario `% PENDIENTE (autor)`. Esos comentarios no salen en el PDF.
Para encontrarlos todos, busca `PENDIENTE` en Overleaf (Ctrl+Shift+F).

## Datos que solo puede dar el autor

- [ ] **Normativa de la universidad.** Plantilla oficial (si la hay), extensión
      máxima, apartados obligatorios, portada (tutor/a, convocatoria) y estilo de
      citas. Si hay plantilla, el contenido se pasa a ella sin reescribirlo.
- [ ] **Uso de IA.** Cómo declarar el asistente de programación (sección 14.5 y
      resumen). Hay un párrafo provisional.
- [ ] **Valoración personal** (17.4): qué has aprendido, qué harías distinto y qué
      competencias del grado has aplicado.
- [ ] **Desarrollo previo a mayo de 2025** (apéndice C).
- [ ] **Horas de trabajo por fase**, si piden planificación temporal o presupuesto.
- [ ] **Modelo de móvil** de las pruebas (15.2).
- [ ] **Licencias de terceros.** Procedencia y licencia del escenario de la arena,
      de la música y de las fuentes Heraldic Shadows y Circus Age (10.2 y 8.2).
- [ ] **Región de Firestore** (12.3).
- [ ] **Narrativa.** Confirmar que el trasfondo (Valdren, Ignite...) sigue vigente (4).

## Pruebas pendientes de confirmar en el juego

Actualizar el estado en la tabla de casos de prueba (15.3):
PR-05 (giro bloqueado en espadazos), PR-07 (invocar muerto viendo a un aliado),
PR-08 (Warroks pequeños contra grandes), PR-09 (cadáver en el suelo),
PR-16 (cerrar a mitad de asalto), PR-21 (marca y récord en otro dispositivo),
PR-23 (cerrar sesión borra datos locales), PR-26 (correos con el remitente nuevo),
PR-28 (pergamino de información del menú).

## Contenido por desarrollar

- [ ] **Pruebas automatizadas reales** (Unity Test Framework): puntuación,
      generación de asaltos, distancia "como iguales", guardado de asaltos y final
      de partida. Después, actualizar la sección 15.6 con los resultados y, si se
      integran en GitHub Actions, la 13.3.
- [x] **Estado del arte** (sección 3, `secciones/02b-estado-arte.tex`): juegos de
      referencia, soluciones de red y servicios en la nube, con referencias
      comprobadas el 18/10/2026. Falta que el autor diga por qué descartó Unity
      Gaming Services (comentario `PENDIENTE` en la sección).
- [ ] **Evolución del flujo de trabajo** (14.2): confirmar el orden y las fechas de
      los servidores (primer servidor manual, Unity Cloud con Windows, AWS, Oracle),
      qué servicio de Unity se usó, quién ponía la máquina Windows y qué problemas
      dieron las migraciones.
- [ ] **Planificación y costes.** Diagrama de Gantt por bloques (datos del
      apéndice C) y presupuesto. Infraestructura: Oracle Free Tier y Firebase dentro
      de la capa gratuita (0 €). Google Play: cuenta de 25 $. Coste de personal:
      según las horas (pendiente).
- [ ] **Diagramas UML adicionales**, si los piden: clases detalladas del combate,
      secuencia del registro e inicio de sesión, despliegue.
- [ ] **Evaluación con usuarios.** Solo si se hace de verdad: no hay datos y no se
      inventan.
- [ ] **Capturas nuevas**, si alguna sección las necesita (no usar capturas de la
      consola de Firebase: se ve el correo).

## Cuando haya cambios en el juego

El dossier de datos sigue en `shadowSteelClash`, rama `memoria`, fichero `memoria.md`.
Si el juego cambia, se actualizan ese dossier y la sección afectada de esta memoria.
