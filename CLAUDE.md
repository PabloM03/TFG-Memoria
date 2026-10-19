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
| `main.tex` | Preámbulo, macros, portada, índices y orden de las secciones |
| `secciones/00-resumen` … `17-creditos` | Resumen y abstract, introducción y objetivos, historia, estado del arte (`02b-estado-arte`), narrativa, análisis (RF, RNF y casos de uso), modos y puntuación, mecánicas e IA, animación y sonido (estados y eventos de cada personaje), interfaz y arte, arquitectura y código, red, Firebase, infraestructura, metodología, pruebas, retos y decisiones, conclusiones, créditos y derechos de autor (`17-creditos`) |
| `apendices/A`–`D` | Catálogo de scripts (una fila por script), retos (63), historial y glosario |
| `referencias.bib` | biblatex + biber; URL comprobadas el 18/10/2026 |
| `img/` | Figuras: capturas del juego y arte propio |
| `PENDIENTES.md` | Lo que falta y lo que debe aportar el autor |

Estado a 18/10/2026: unas 99 páginas. Compila **sin errores** en Overleaf (pdfLaTeX).

## Convenciones LaTeX

- **Nombres de código:** `\code{Nombre_conGuiones}`. Es un comando tipo `\url`: parte
  la línea tras `.` `_` `/`. **No admite espacios ni tildes**; para esos casos, usa
  `\texttt{...}`, escapando `\_`.
- **Nombre del juego:** `\juego{}`.
- **Animation Events con descripción emergente:** `\evento{Nombre}{descripción}`
  (paquete `pdfcomment`). La descripción va en texto plano, sin comandos.
- **Requisitos:** 35 RF (tabla 4.2) con la numeración del 19/10/2026; las pruebas
  (15.3) y el estado del arte los citan por número.
- **Figuras:** `\includegraphics{nombre}` (busca en `img/`), con `\label{fig:...}` y
  `\ref`. Nunca numeres a mano.
- **Tablas largas:** `xltabular`. Columnas `L` (X alineada a la izquierda) y `P{ancho}`.
- **Diagramas:** TikZ, con los estilos `caja`, `grupo`, `flecha`, `decision` y
  `etiqueta` de `main.tex`. Deja espacio entre cajas: en el PDF ya hubo solapes.
- **Citas:** `\cite{clave}`. Antes de añadir una entrada a `referencias.bib`,
  comprueba que la URL existe y pon `urldate`.
- **Notas para el autor:** `% PENDIENTE (autor): ...`. No salen en el PDF.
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
- **No inventes** cifras, resultados de pruebas, encuestas, referencias ni
  estructura. El estado de cada caso de prueba (15.3) solo cambia a "Superada"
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

## Qué falta (ver `PENDIENTES.md`)

- Del autor:
  - normativa o plantilla de la universidad;
  - cómo declarar el uso de IA (hay un párrafo provisional en 14.5);
  - valoración personal (17.4);
  - modelo de móvil de las pruebas;
  - licencias de la música y del escenario;
  - región de Firestore;
  - por qué descartó Unity Gaming Services (estado del arte);
  - desarrollo anterior a mayo de 2025.
- **Pruebas pendientes de confirmar en el juego:** PR-05, 07, 08, 09, 16, 21, 23, 26
  y 28.
- **Contenido por desarrollar:**
  - planificación (Gantt por bloques) y costes;
  - UML adicional si lo piden;
  - pruebas automatizadas reales. Esto toca el repo del juego, así que antes hay
    que preguntar al autor.
