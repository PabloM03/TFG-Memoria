# Traspaso: continuar la memoria del TFG en otro dispositivo

> Para el asistente que retome este trabajo. Escrito el **18/10/2026**. Léelo entero
> antes de tocar nada. Todo en **español**.

## 1. Contexto

- **Autor:** Pablo Montero, Grado en Ingeniería Informática y Tecnologías Virtuales.
  Este proyecto es su **TFG**: el videojuego **ShadowSteel Clash** (nombre interno
  Teken Combat 2), hecho en Unity 6 con Mirror (red) y Firebase (cuentas, marcas,
  correo). Es el único desarrollador.
- **Repositorio:** `github.com/PabloM03/shadowSteelClash` (privado).
  - `main`: el juego.
  - **`memoria`**: solo documentación de la memoria, sin código.
- **Qué hay en la rama `memoria`:**
  - `memoria.md` (raíz): **dossier** con toda la información verificada del proyecto,
    ordenado **por temas** (no por capítulos). Secciones 0–20, índice, índice de
    figuras y 22 figuras numeradas (todas incluidas; 4 son diagramas Mermaid).
    Actualizado a 18/10/2026. **Empieza leyendo su sección 0.**
  - `memoria/img/`: figuras (`figNN_nombre.png/jpg`).
  - `memoria/TRASPASO.md`: este documento.
- **Código:** todo el juego está en `main` (último commit `b5a5ea6`, 18/10/2026), así
  que puedes consultar el código si necesitas comprobar un detalle. El dossier ya lo
  describe; si falta algo, pregúntaselo al autor antes de suponerlo.

## 2. Método acordado con el autor

1. La **estructura** de la memoria la da el autor (plantilla y capítulos de su
   universidad). **No inventes índice ni capítulos.**
2. La memoria se **redacta en Markdown en GitHub**, en un **fichero nuevo** (no en
   `memoria.md`): `memoria/tfg.md` o uno por capítulo en `memoria/capitulos/`.
   `memoria.md` queda como **dossier de datos**. No se reordena: se consulta y, si el
   proyecto cambia, se actualiza.
3. Se escribe **pensando en convertirlo al final a LaTeX con Pandoc** y la plantilla de
   la universidad. El acabado estético se hace en LaTeX al final. Convenciones:
   - **Figuras:** `![Pie de la figura.](img/fig16_engranaje.png){#fig:engranaje width=80%}`
     y se citan con `@fig:engranaje` (filtro *pandoc-crossref*). **Sin numerar a mano
     y sin HTML** (las etiquetas `<img>`/`<p align>` del dossier no sirven en la memoria).
   - **Tablas:** pie con `Table: Pie. {#tbl:nombre}`; se citan con `@tbl:nombre`.
   - **Secciones:** `# Título {#sec:nombre}`; se citan con `@sec:nombre`.
   - **Bibliografía:** `memoria/referencias.bib` (BibTeX) y citas `[@clave]`.
   - **Diagramas:** los Mermaid del dossier se dibujan en GitHub, pero Pandoc no los
     entiende. Para la memoria hay que exportarlos a SVG/PNG (por ejemplo con
     `@mermaid-js/mermaid-cli`) e incluirlos como figuras.
   - En la vista previa de GitHub esas marcas (`{#fig:...}`, `@fig:...`) se ven tal
     cual. Es normal: en el PDF salen numeradas.

## 3. Lo que falta, en orden

1. **Pedir al autor la estructura oficial del TFG**: normativa de su universidad
   (formato, extensión máxima, apartados obligatorios) y si hay plantilla LaTeX o solo
   Word.
2. **Esqueleto en Markdown** con esos capítulos (ver 2.2). En cada apartado, una nota
   con qué secciones del dossier le corresponden (por ejemplo: «Arquitectura de red ←
   dossier 8, 11.4, 13.1 retos 5–18»). Que el autor lo revise antes de redactar.
3. **Bibliografía** (`memoria/referencias.bib`), con las fuentes que se citen:
   - documentación de Unity 6 (root motion, Animation Events, uGUI/TextMesh Pro) y de
     Mirror (Commands, ClientRpc, SyncVar/SyncList, NetworkAnimator,
     NetworkTransform);
   - Firebase (Auth REST API, Firestore, Cloud Functions 2.ª gen.), Oracle Cloud Free
     Tier y GitHub Actions;
   - Mixamo, la fuente Almendra (Google Fonts, SIL OFL 1.1) y los sonidos de freesound.

   **Comprueba cada URL** y anota la fecha de acceso. **No inventes referencias.**
4. **Redactar capítulo a capítulo**, en prosa, a partir del dossier. Todo lo que dice
   el dossier está verificado contra el código o el historial. Lo marcado
   **[pendiente de confirmar]** se pregunta al autor.
5. **Figuras:** las 22 del dossier ya están incluidas. Ilustrar todas las
   funcionalidades no hace falta. Si alguna sección de la memoria necesita otra
   imagen, pídesela al autor y guárdala en `memoria/img/`. No uses capturas de la
   consola de Firebase: se ve el correo del autor.
6. **Preguntas abiertas para el autor** (no las respondas tú):
   - cómo quiere declarar el uso de asistentes de IA (Claude) en la memoria;
   - si habrá evaluación con usuarios (no hay datos: **no inventar** pruebas ni
     encuestas);
   - qué pasó antes de mayo de 2025 (desarrollo inicial, dossier 18.2);
   - región de Firestore;
   - lo que el dossier marca como pendiente de confirmar en el juego (sección 15).
7. **Al final:** exportar los diagramas, convertir con Pandoc a LaTeX con la plantilla
   y dar el acabado (portada, índices, estilo).

## 4. Reglas del autor (importantes)

- **No hacer `git push` sin que lo pida.** Un push a `main` que toque `builds/**`
  **redespliega el servidor de producción**. En la rama `memoria` no pasa, pero
  pregunta igualmente.
- **Si pregunta algo, se responde; no se implementa** sin que lo pida.
- Desde esta tarea **no se toca el código** del juego. La rama `memoria` no lleva código.
- **Nunca** escribir secretos (contraseñas de Gmail, claves) en ningún fichero.
- **No inventar** cifras, resultados, pruebas, referencias ni estructura.
- **Imágenes:** solo capturas del juego y arte propio. Las imágenes de referencia de
  internet que el autor haya enseñado no van a la memoria.
- Respuestas claras y al grano. El autor revisa con capturas y prefiere una
  recomendación concreta a una lista de opciones.

## 5. Mapa rápido del dossier (`memoria.md`)

| Sección | Contenido |
|---|---|
| 0 | Instrucciones para quien redacte (leer primero) |
| 1–4 | Datos generales, resumen, objetivos (16; 15 cumplidos), ficha técnica |
| 5 | El juego: modos (con Asaltos), personajes, combate, equipos, controles |
| 6 | Interfaz: inicio, menú 3D por salas, carteles de madera, HUD medieval y pergaminos, audio, herramientas de editor (6.6) y arte generado con Python (6.7) |
| 7 | Arquitectura del software: carpetas, escenas, prefabs, catálogo de scripts (76 ficheros, 11.785 líneas), animación, IA, cámara |
| 8 | Red con Mirror: modelo, rol, aparición, canales, autoridad del daño, animaciones, equipos, sesión |
| 9 | Firebase por REST: auth, cuenta, Firestore, Cloud Functions, contacto, secretos, despliegue |
| 10 | Puntuación, marcas y **modo Asaltos (10.6)** |
| 11 | Servidor en Oracle, cortafuegos, CI/CD, builds, control de versiones |
| 12 | Metodología |
| 13 | **57 retos técnicos** con causa y solución (13.1 online, 13.2 servicios, 13.3 octubre) |
| 14 | **24 decisiones de diseño** |
| 15–17 | Estado y métricas, limitaciones, trabajo futuro |
| 18–20 | Historial (183 commits), glosario, ficheros clave |

## 6. Cómo obtener la rama en otro equipo

```bash
git clone https://github.com/PabloM03/shadowSteelClash.git
cd shadowSteelClash
git checkout memoria
```

En **Windows**, el checkout completo puede fallar por rutas demasiado largas (ejemplos
de Mirror). Hay dos salidas:
- **Rutas largas:** activar `git config --global core.longpaths true` antes de clonar.
- **Checkout parcial:** traer solo la documentación:
  `git clone --no-checkout ...`, `git sparse-checkout set --no-cone "/memoria.md" "/memoria/"`
  y `git checkout memoria`. En Git Bash, anteponer `MSYS_NO_PATHCONV=1` al
  `sparse-checkout` para que no convierta las rutas.
