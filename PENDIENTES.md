# Pendientes de la memoria

Lista viva de lo que falta. Última revisión: 27/12/2026, tras adaptar la memoria a los
comentarios del tutor.

## Para entregar

- [ ] **Escribir la valoración personal** (sección 10.4, fichero
      `secciones/10-conclusiones.tex`). La escribe Pablo. Hay un recuadro rojo en el
      PDF para que no se olvide y una guía en los comentarios del `.tex`. Al terminar,
      borrar el recuadro.
- [ ] **Revisar la portada.** El tutor, el título, la escuela y el logo salen del
      contrato del TFG. Si en Moodle hay una plantilla oficial, adaptarla. Los datos
      son las macros `\tfg...` de `main.tex`.
- [ ] **Revisar los datos estimados**, porque los puso el asistente y no el autor:
      - prioridad (alta, media o baja) de los requisitos (4.2 y 4.3);
      - umbral del 5 % de CPU de RNF-03;
      - coste de personal (3.3): 26 270 €/año de Indeed entre 1 800 h/año;
      - público objetivo y los cuatro pilares del juego (5.1 y 5.2).
- [ ] **Releer lo que está escrito en primera persona** y confirmar que es lo que piensa
      Pablo, sobre todo: motivación (1.1), por qué el enfoque iterativo (3.1), uso de IA
      (3.7), pilares y público (5.1 y 5.2) y conclusiones (10.1).
- [ ] **Versión 1.0.0 en el juego.** La memoria dice 1.0.0 y el proyecto de Unity,
      0.3.0. Cambiar `bundleVersion` en Player Settings antes de la entrega.

## Mejoras opcionales

- [ ] **Captura del duelo de caballeros** (figura 5.8). El pie del caballero de la
      derecha está retocado en la imagen. La animación ya está corregida en el juego:
      conviene sacar una captura nueva y quitar la nota del pie de figura.
- [ ] **Captura del menú de Personalizada** (figura 5.6): es anterior a los carteles de
      madera (el botón dice "JUGAR" y el texto, "¡Pelear!").
- [ ] **Pruebas automatizadas** (8.7), con el Unity Test Framework. Toca el repositorio
      del juego: preguntar antes al autor.
- [ ] **Evaluación con usuarios.** Solo si se hace de verdad: no hay datos y no se
      inventan.

## Licencias, antes de publicar el juego

Está explicado en el capítulo 11. No impide entregar el TFG.

- Golpe de espada: CC BY-NC 4.0, sin uso comercial.
- Heraldic Shadows y Circus Age: versiones de demostración, solo uso personal.
- Escenario de la arena: sin referencia de su origen.
- Música: no se ha confirmado la licencia de "Silhouette of War" ni la del vídeo de
  YouTube de las partidas.
- Resto de efectos de Freesound: sin referencia de cada autor.
- Tres iconos del HUD son del paquete de Blockade Labs, sin fichero de licencia.

## En el código del juego (otro repositorio)

- Los datos de `ApplyAttack` se leen con `float.Parse` y el idioma del dispositivo. En
  español "0.2" vale 2; en inglés valdría 0,2 y "2,8" valdría 28. La memoria lo recoge
  como limitación (10.2). Si se corrige, hay que cambiar también los textos de los
  eventos, y actualizar 7.1 y 10.2.

## Cuando haya cambios en el juego

El dossier de datos está en `fuentes/dossier.md` (copia) y en `shadowSteelClash`, rama
`memoria`, fichero `memoria.md` (original). Si el juego cambia, se actualizan el
dossier y la sección afectada de esta memoria.
