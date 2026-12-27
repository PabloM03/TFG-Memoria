# Memoria del TFG: ShadowSteel Clash

Memoria en LaTeX del Trabajo de Fin de Grado de Pablo Montero García
(Grado en Ingeniería Informática y Tecnologías Virtuales, Universidad Loyola Andalucía).
Este repositorio está sincronizado con el proyecto de Overleaf "TFG-Memoria".

## Estructura

| Ruta | Contenido |
|---|---|
| `main.tex` | Preámbulo, portada, índices y orden de los capítulos |
| `secciones/` | Un fichero por capítulo (`00-resumen` ... `11-creditos`); el 7, Implementación, se reparte en `07a` ... `07h` |
| `apendices/` | Catálogo de scripts, retos, historial y glosario |
| `referencias.bib` | Bibliografía (biblatex + biber); URL comprobadas entre el 18/10/2026 y el 27/12/2026 |
| `img/` | Figuras (capturas del juego y arte propio) |
| `PENDIENTES.md` | Lo que falta y lo que debe aportar el autor |

## Compilar

En Overleaf: compilador **pdfLaTeX** (el predeterminado). Biber se ejecuta solo.
En local: `latexmk -pdf main.tex`.

## Flujo con Overleaf

- Cambios hechos aquí (git push) → en Overleaf: menú **Integraciones → GitHub →
  Pull GitHub changes into Overleaf**.
- Cambios hechos en Overleaf → **Integraciones → GitHub → Push Overleaf changes to
  GitHub**, y aquí `git pull`.
- Antes de editar en un lado, trae los cambios del otro para no tener conflictos.

## Convenciones

- Figuras: `\includegraphics{nombre}` (busca en `img/`), con `\label{fig:...}` y
  referencias con `\ref{fig:...}`. No numerar a mano.
- Nombres de código: `\code{Nombre_con_guiones}`. Nombre del juego: `\juego{}`.
- Citas: `\cite{clave}` con la entrada en `referencias.bib`. Comprobar siempre la
  URL y poner `urldate`.
- La memoria está en primera persona. Las notas para el autor van en `PENDIENTES.md`.
- Los datos salen del dossier del proyecto (`shadowSteelClash`, rama `memoria`,
  `memoria.md`), verificado contra el código. No inventar cifras, pruebas ni
  referencias.
