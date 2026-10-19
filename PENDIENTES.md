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
- [ ] **Licencias de terceros** (sección 18, "Créditos y derechos de autor").
      Falta el origen y la licencia de:
      - el escenario de la arena (`main-hall`) y las texturas de las partículas;
      - Blockade Labs SDK;
      - las fuentes Heraldic Shadows y Circus Age. Circus Age es una versión
        **DEMO**: hay que comprobar que su licencia permite usarla;
      - los efectos de sonido sin identificar (golpes, gruñidos, patada, escudo,
        rugido, fuego, muerte y latido);
      - la música de las partidas (fichero "CABALLERO-DRAGON...");
      - la licencia exacta de "Silhouette of War" (Keys of Moon Music);
      - el vídeo del escudo y la ilustración de castillos (el emblema y el logo de
        Montero SL los hizo el autor con ChatGPT; ya está en la sección 18).
- [ ] **Sonido de espada con licencia CC BY-NC 4.0** (mickfire, Freesound). Sirve para
      el TFG citando al autor, pero no para una versión comercial: sustituirlo o pedir
      permiso antes de Google Play.
- [ ] **Región de Firestore** (12.3).
- [ ] **Narrativa.** Confirmar que el trasfondo (Valdren, Ignite...) sigue vigente (4).
- [ ] **Errores del esqueleto en las animaciones** (retos). Ya está documentado el pie
      izquierdo del ataque aéreo (reto 66: referencia del avatar girada 92°). Si hubo
      otros, falta su detalle (qué se veía, causa y arreglo) y, si las hay, capturas.
- [ ] **Por qué se descartó Unity Gaming Services** (estado del arte).

## Pruebas pendientes de confirmar en el juego

Actualizar el estado en la tabla de casos de prueba (15.3):
- PR-05: giro bloqueado en los espadazos.
- PR-07: invocar con el caballero muerto mientras se observa a un aliado.
- PR-08: Warroks pequeños contra Warroks grandes.
- PR-09: el cadáver queda en el suelo.
- PR-16: cerrar el juego a mitad de un asalto.
- PR-21: marca y récord en otro dispositivo.
- PR-23: cerrar sesión borra los datos locales.
- PR-26: correos con el remitente nuevo.
- PR-28: pergamino de información del menú.
- PR-31: combos y ataque aéreo.
- PR-32: esquiva al saltar.
- PR-33: reacciones y muertes según la orientación.
- PR-34: la curación se interrumpe al moverse.
- PR-35: desconexión y vuelta en línea.
- PR-36: nueva marca y nuevo récord globales.
- Arreglos del Warrok (retos 67 y 68): no celebra durante su entrada y no golpea al
  morir. Están en el código; falta confirmarlos en el juego.

## Contenido por desarrollar

- [ ] **Pruebas automatizadas reales** (Unity Test Framework). Candidatas: la
      puntuación, la generación de asaltos, la distancia "como iguales", el guardado
      de asaltos y el final de partida. Después, actualizar la sección 15.6 con los
      resultados y, si se integran en GitHub Actions, la 13.3.
- [ ] **Planificación y costes.**
      - Diagrama de Gantt por bloques, con los datos del apéndice C.
      - Presupuesto. Infraestructura: Oracle Free Tier y Firebase dentro de la capa
        gratuita (0 €). Google Play: cuenta de 25 $. Coste de personal: según las
        horas (pendiente).
- [ ] **Diagramas UML adicionales**, si los piden: clases detalladas del combate,
      secuencia del registro e inicio de sesión, despliegue.
- [ ] **Evaluación con usuarios.** Solo si se hace de verdad: no hay datos y no se
      inventan.
- [ ] **Captura del duelo de caballeros** (figura del modo Multijugador). El pie
      izquierdo del caballero de la derecha está retocado en la imagen. La animación
      ya está corregida en el juego (reto 66): conviene sacar una captura nueva y
      quitar la nota del retoque del pie de figura.
- [ ] **Versión 1.0.0 en el juego.** La memoria ya dice 1.0.0. Falta poner
      `bundleVersion` = 1.0.0 en Player Settings antes de la entrega.

## Hecho

- [x] **Estado del arte** (sección 3), con las herramientas elegidas marcadas en
      cada comparación y una tabla resumen.
- [x] **Evolución del flujo de trabajo** (14.2).
- [x] **Objetivos reescritos** (O1–O9, con los pendientes O8 y O9) y evolución de los
      objetivos.
- [x] **Requisitos y casos de uso completos:** 35 RF y 15 CU, todos detallados.
- [x] **Catálogo de scripts completo,** una fila por script.
- [x] **Estados y eventos de animación** de los dos personajes, con descripción
      emergente en los visores de PDF que la admiten.
- [x] **Filosofía de los scripts principales** y elección de cliente o servidor.
- [x] **Sección de créditos y derechos de autor** (sección 18).

## Cuando haya cambios en el juego

El dossier de datos está en `fuentes/dossier.md` (copia) y en `shadowSteelClash`, rama
`memoria`, fichero `memoria.md` (original). Si el juego cambia, se actualizan el
dossier y la sección afectada de esta memoria.
