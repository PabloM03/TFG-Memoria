# Memoria del TFG "ShadowSteel Clash": contexto para Claude

Léelo entero antes de tocar nada. Todo en **español**.

## Quién y qué

- **Autor:** Pablo Montero García. Estudia el Grado en Ingeniería Informática y
  Tecnologías Virtuales en la Universidad Loyola Andalucía (ETS de Ingeniería
  Informática). Es el único desarrollador del proyecto.
- **El TFG** es el videojuego **ShadowSteel Clash** (nombre interno "Teken Combat 2"):
  - lucha 3D en tercera persona hecha en Unity 6 (6000.0.29f1);
  - multijugador con Mirror sobre un servidor dedicado en Oracle Cloud, desplegado
    con GitHub Actions;
  - servicios de Firebase por REST: cuentas, marcas, contacto y recuperación de
    contraseña;
  - modos Clásico, Personalizada (con la variante Asaltos) y Multijugador;
  - estética medieval, con arte generado en Python.
- **Este repositorio** (`PabloM03/TFG-Memoria`, privado) es la memoria en LaTeX. Está
  sincronizado con el proyecto de Overleaf "TFG-Memoria" mediante GitHub Sync. El
  autor tiene Overleaf de estudiante.
- **El código del juego** está en otro repositorio privado (`PabloM03/shadowSteelClash`,
  rama `main`). Desde aquí **no se toca**.

## Fuente de los datos

- `fuentes/dossier.md` es una copia del dossier del proyecto: toda la información
  verificada contra el código y el historial (secciones 0–20, 57 retos, 24
  decisiones, métricas). El original está en `shadowSteelClash`, rama `memoria`,
  fichero `memoria.md`. La copia está fechada el 18/10/2026; si el juego cambia,
  manda el original.
- `fuentes/TRASPASO.md` recoge el método y las reglas acordadas con el autor.
- Lo marcado como **[pendiente de confirmar]** en el dossier se le pregunta al autor.

## Estructura

| Ruta | Contenido |
|---|---|
| `main.tex` | Clase `report`. Preámbulo, macros, portada (macros `\tfg...`), índices y orden de los capítulos |
| `secciones/00-resumen` … `04-analisis` | Resumen y abstract; 1 introducción y objetivos (O1–O8, los del contrato del TFG); 2 estado del arte (con la historia); 3 metodología, planificación, costes y uso de IA; 4 análisis (RF, RNF y casos de uso) |
| `secciones/05-diseno-juego` | Capítulo 5, en la línea de un GDD: pilares, bucles, personajes y tabla de ataques, mecánicas, controles, IA, modos, puntuación, pantallas y narrativa. **Sin nombres de clases** |
| `secciones/06-diseno-sistema` | Capítulo 6: arquitectura, patrones, reparto de la autoridad en red, latencia y región, servicios en la nube e infraestructura. El porqué, no el cómo |
| `secciones/07-implementacion` + `07a` … `07h` | Capítulo 7: combate e IA, modos, animación y sonido, interfaz y arte, código, red, Firebase e infraestructura. Empiezan en `\section` |
| `secciones/08-pruebas` … `11-creditos` | 8 pruebas, matriz de trazabilidad y verificación de los RNF; 9 retos y decisiones; 10 conclusiones, limitaciones, trabajo futuro y valoración personal; 11 créditos |
| `apendices/A`–`D` | Catálogo de scripts (una fila por script), retos (76), historial y glosario |
| `referencias.bib` | biblatex + biber; URL comprobadas entre el 18/10 y el 27/12/2026 |
| `img/` | Figuras: capturas del juego y arte propio |
| `PENDIENTES.md` | Lo que falta y lo que debe aportar el autor |

Estado a 27/12/2026: unas 145 páginas, adaptadas a la revisión del tutor. Compila
**sin errores** con pdfLaTeX y Biber. La versión anterior (clase `article`) está en el
commit `302c3ec`.

## Convenciones LaTeX

- **Nombres de código:** `\code{Nombre_conGuiones}`. Es un comando tipo `\url`: parte
  la línea tras `.` `_` `/`. **No admite espacios ni tildes**; para esos casos, usa
  `\texttt{...}`, escapando `\_`.
- **Nombre del juego:** `\juego{}`.
- **Animation Events con descripción emergente:** `\evento{Nombre}{descripción}`
  (paquete `pdfcomment`). La descripción va en texto plano, sin comandos.
- **Requisitos:** 35 RF (tabla 4.2) y 19 RNF, con la numeración del 19/10/2026; las
  pruebas (8.3), la matriz de trazabilidad (8.4) y el estado del arte los citan por
  número. Si cambia un requisito o una prueba, hay que actualizar la matriz.
- **Referencias:** a un capítulo, `capítulo~\ref{...}`; al resto, `sección~\ref{...}`.
- **Figuras:** `\includegraphics{nombre}` (busca en `img/`), con `\label{fig:...}` y
  `\ref`. Nunca numeres a mano.
- **Tablas largas:** `xltabular`. Columnas `L` (X alineada a la izquierda) y `P{ancho}`.
- **Diagramas:** TikZ, con los estilos `caja`, `grupo`, `flecha`, `decision` y
  `etiqueta` de `main.tex`. Deja espacio entre cajas: en el PDF ya hubo solapes.
- **Citas:** `\cite{clave}`. Antes de añadir una entrada a `referencias.bib`,
  comprueba que la URL existe y pon `urldate`.
- **Notas para el autor:** en `PENDIENTES.md`. En el PDF no debe aparecer nada
  "pendiente" (lo pidió el tutor).
- **Babel** se carga en español con `es-noshorthands`. **Nunca** pongas `\%` dentro de
  modo matemático: fue el único error de compilación.

## Flujo de trabajo

1. Antes de editar: `git pull`. El autor puede haber cambiado algo en Overleaf y
   haberlo subido con "Push Overleaf changes to GitHub".
2. Edita y revisa referencias, llaves y entornos. Aquí no hay LaTeX instalado:
   compila Overleaf.
3. `git commit` y `git push`. El autor autorizó (18/10/2026) subir a GitHub
   automáticamente cada cambio terminado; avísale de que lo has subido.
4. Después del push, el autor entra en Overleaf → Integrations → GitHub → "Pull
   GitHub changes into Overleaf" → Recompile, y revisa el PDF.

## Reglas del autor (importantes)

- **Si pregunta algo, se responde; no se implementa** sin que lo pida.
- **Lo que cuente el autor se mete en la sección que ya trata ese tema.** No crees
  secciones nuevas si ya existe una adecuada: actualízala.
- **Primera persona**, con tono personal pero sobrio («decidí», «elegí»). Nunca «el
  autor» para referirse a Pablo. Lo pidió el tutor. No inventes anécdotas ni motivos.
- **La valoración personal (10.4) la escribe Pablo.** No la redactes salvo que lo pida.
- **No inventes** cifras, resultados de pruebas, encuestas, referencias ni
  estructura. El estado de cada caso de prueba (8.3) solo cambia a "Superada"
  cuando el autor confirma que lo ha probado.
- **No escribas secretos** (contraseñas, claves, tokens) en ningún fichero.
- **Imágenes:** solo capturas del juego y arte propio. Nada de capturas de la consola
  de Firebase (se ve su correo) ni de imágenes de referencia de internet.
- En la memoria no pongas la IP del servidor ni el correo personal del autor. El
  correo del proyecto (shadowsteelclash@gmail.com) sí puede aparecer.
- Respuestas claras y al grano. El autor revisa con capturas y prefiere una
  recomendación concreta a una lista de opciones. Quiere una memoria **muy
  profesional**: le van a exigir requisitos, casos de uso, pruebas y explicación del
  código.

## Datos confirmados por el autor (27/12/2026)

- Las 41 pruebas están superadas. PR-41 (20 conexiones) y la latencia (mediana de
  127 ms desde España) se midieron con scripts ese día.
- Unas 2 000 horas de trabajo en total, sin registro por fases.
- Montreal: allí había máquinas gratuitas disponibles.
- Efectos visuales propios, con sistemas de partículas; efectos de sonido de Freesound
  editados por él; ilustración de castillos y vídeo del escudo hechos con IA.
- No recuerda de dónde descargó el escenario de la arena.

## Qué falta

Ver `PENDIENTES.md`. Lo principal es la valoración personal (10.4).
