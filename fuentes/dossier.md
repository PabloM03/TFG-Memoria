# ShadowSteel Clash — Información completa del proyecto para redactar la memoria del TFG

> Documento de referencia generado el **4 de octubre de 2026** y **actualizado el
> 18 de octubre de 2026**, a partir del código, del historial de git, de la
> documentación técnica previa (`docs/ShadowSteelClash_Documentacion_Tecnica.pdf`,
> 27 páginas, estado a 19/09/2026) y de todo el trabajo realizado después (20–24 de
> septiembre y 5–18 de octubre de 2026).
> Contiene **toda** la información disponible del proyecto. No es la memoria: es la
> materia prima para escribirla.
>
> **Novedades de la actualización del 18/10/2026** (detalladas en cada sección):
> modo **Asaltos** (5.2, 10.6), **estética medieval** de menús y HUD con arte
> generado por código (6.3, 6.4, 6.7), fin de partida con pergamino de
> Victoria/Derrota (6.4), **carga** para invocar varios Warroks y curación al
> celebrar (5.4), **nombres de usuario** (8.3, 9.2), joystick flotante y otros
> controles (5.6), alcance según el tamaño (5.4, 7.6), nuevos retos (13.3) y
> decisiones (14).

---

## Índice

- [0. Instrucciones para quien redacte la memoria (leer primero)](#0-instrucciones-para-quien-redacte-la-memoria-leer-primero)
- [1. Datos generales](#1-datos-generales)
- [2. Resumen ejecutivo](#2-resumen-ejecutivo)
- [3. Objetivos](#3-objetivos)
- [4. Ficha técnica](#4-ficha-técnica)
- [5. Descripción del juego](#5-descripción-del-juego)
- [6. Interfaz y menús](#6-interfaz-y-menús)
- [7. Arquitectura del software](#7-arquitectura-del-software)
- [8. Arquitectura de red (modo multijugador)](#8-arquitectura-de-red-modo-multijugador)
- [9. Backend de servicios en la nube (Firebase)](#9-backend-de-servicios-en-la-nube-firebase)
- [10. Sistema de puntuación y marcas (modo Personalizada)](#10-sistema-de-puntuación-y-marcas-modo-personalizada)
- [11. Infraestructura y despliegue del servidor de juego](#11-infraestructura-y-despliegue-del-servidor-de-juego)
- [12. Proceso y metodología de desarrollo](#12-proceso-y-metodología-de-desarrollo)
- [13. Retos técnicos resueltos](#13-retos-técnicos-resueltos)
- [14. Decisiones de diseño](#14-decisiones-de-diseño)
- [15. Estado actual y métricas (18/10/2026)](#15-estado-actual-y-métricas-18102026)
- [16. Limitaciones conocidas y deuda técnica](#16-limitaciones-conocidas-y-deuda-técnica)
- [17. Trabajo futuro](#17-trabajo-futuro)
- [18. Historial de desarrollo](#18-historial-de-desarrollo)
- [19. Glosario](#19-glosario)
- [20. Anexo: ficheros clave para consultar](#20-anexo-ficheros-clave-para-consultar)

### Índice de figuras

| Figura | Contenido | Sección | Estado |
|---|---|---|---|
| 1 | Emblema del juego | 1 | incluida |
| 2 | Arquitectura general del sistema (diagrama) | 2 | incluida |
| 3 | Combate en la arena | 5.4 | incluida |
| 4 | Controles táctiles numerados | 5.6 | incluida |
| 5 | Joystick flotante en el móvil | 5.6 | incluida |
| 6 | Imágenes de la pantalla de inicio | 6.1 | incluida |
| 7 | Evolución del menú | 6.3 | incluida |
| 8 | Menú de Personalizada con Modo Asalto y récords | 6.3 | incluida |
| 9 | HUD de una partida personalizada | 6.4 | incluida |
| 10 | Maqueta del menú de pausa medieval | 6.4 | incluida |
| 11 | Menú de pausa con el pergamino de información | 6.4 | incluida |
| 12 | Decisión del final de una partida offline (diagrama) | 6.4 | incluida |
| 13 | Secuencia de apertura del pergamino | 6.4 | incluida |
| 14 | HUD de un asalto ganado en ordenador y en móvil (maqueta) | 6.4 | incluida |
| 15 | Fin de partida en el juego | 6.4 | incluida |
| 16 | Evolución del engranaje | 6.4 | incluida |
| 17 | Arte de la interfaz generado por código | 6.7 | incluida |
| 18 | Comparación de fuentes para los pergaminos | 6.7 | incluida |
| 19 | Partida multijugador con nombres de usuario | 8.3 | incluida |
| 20 | Autoridad sobre el daño en online (diagrama) | 8.5 | incluida |
| 21 | Ciclo de un asalto (diagrama) | 10.6 | incluida |
| 22 | Cadáver del caballero en el aire (reto 46) | 13.3 | incluida |

---

## 0. Instrucciones para quien redacte la memoria (leer primero)

1. **La estructura de la memoria la decide el autor (Pablo).** No inventes índice ni
   capítulos: espera a que te la pase y reparte esta información en ella. Este
   documento está ordenado por temas, no por capítulos de memoria.
2. **Idioma:** español. El autor mezcla español e inglés en el código; en la memoria,
   español con los términos técnicos habituales (Command, SyncVar, root motion…),
   explicados la primera vez o en el glosario (sección 19).
3. **Precisión:** todo lo que aparece aquí está verificado contra el código o el
   historial, salvo lo marcado como **[pendiente de confirmar]**. No inventes cifras,
   pruebas de usuarios, encuestas ni resultados que no aparezcan aquí; si la memoria
   los necesita (p. ej. una evaluación con usuarios), pregúntale al autor.
4. **Fechas:** el desarrollo va de mayo de 2025 a octubre de 2026. El proyecto se
   trabajó por bloques (ver sección 18).
5. **Estado del código:** todo está commiteado en `main`. El último commit es
   `b5a5ea6` (18/10/2026), que recoge lo hecho del 12 al 18 de octubre (guardado de
   los asaltos, carteles de madera, HUD medieval y pergaminos, fin de partida,
   arreglos de combate…). Lo de septiembre está en `65cba19` (08/10/2026) y el modo
   Asaltos básico, la carga y los nombres de usuario en los commits del 8–11/10. La
   rama `memoria` solo contiene este documento y sus figuras: el código está en
   `main`. Falta regenerar los clientes (Android y PC) con ese último commit.
6. **Figuras:** el documento incluye 22 figuras numeradas (índice al principio):
   capturas del juego hechas por el autor, láminas y maquetas generadas a partir de
   los recursos reales del proyecto (indicado en su pie) y diagramas en Mermaid (se
   dibujan en GitHub). No es necesario ilustrar todas las funcionalidades. Para la
   memoria final, conviene exportar los diagramas como imagen.
7. **Uso de asistentes de IA:** los commits de septiembre y octubre de 2026 incluyen
   `Co-Authored-By: Claude` (asistente de programación usado como herramienta de
   desarrollo). Pregunta al autor cómo quiere reflejarlo en la memoria (muchas
   universidades piden declararlo).

---

## 1. Datos generales

<p align="center"><img src="memoria/img/fig01_logo.png" width="240" alt="Emblema de ShadowSteel Clash"></p>
<p align="center"><em>Figura 1. Emblema del juego: escudo con espadas cruzadas.</em></p>


| Campo | Valor |
|---|---|
| Título del juego | **ShadowSteel Clash** |
| Nombre interno del proyecto | Teken Combat 2 (carpetas, ejecutable `TekenCombat2.x86_64`) |
| Autor | **Pablo Montero** (desarrollador único) |
| Titulación | Grado en Ingeniería Informática y Tecnologías Virtuales |
| Tipo de trabajo | Trabajo Fin de Grado (TFG) |
| Empresa del autor / desarrolladora que figura en el juego | **Montero SL** (logo en la pantalla de inicio) |
| `companyName` en Player Settings | `MonteroGames` (no se ha cambiado: en PC mueve la ruta de PlayerPrefs) |
| `productName` en Player Settings | `ShadowSteel clash` |
| Versión del juego | **0.3.0** (`bundleVersion`), `AndroidBundleVersionCode` 1 |
| Repositorio | `github.com/PabloM03/shadowSteelClash` (privado), rama `main` |
| Primer commit | 18/05/2025 ("Subida limpia real") |
| Último commit | 18/10/2026 (`b5a5ea6`) |
| Commits totales | **183** |
| Correo del proyecto | `shadowsteelclash@gmail.com` (remitente y buzón de contacto) |

---

## 2. Resumen ejecutivo

ShadowSteel Clash es un videojuego de **lucha en tercera persona** de ambientación
**medieval-fantástica**, desarrollado en **Unity 6** para **Android y PC**. El jugador
controla a un **caballero** (Knight) que combate en una **arena circular** contra
criaturas mutantes gobernadas por **inteligencia artificial** (los **Warroks**), o
contra otros jugadores a través de internet.

El proyecto recorre el ciclo completo de un videojuego multijugador moderno:

- Diseño de jugabilidad y sistema de combate cuerpo a cuerpo basado en animaciones.
- Integración de modelos y animaciones 3D (Mixamo) con root motion y Animation Events.
- Inteligencia artificial de los enemigos/aliados.
- Interfaces para móvil (controles táctiles propios) y PC (teclado y mando).
- **Programación en red en tiempo real** con Mirror sobre un **servidor dedicado
  propio** en la nube (Oracle Cloud, Linux, sin interfaz gráfica).
- **Integración y despliegue continuos** (CI/CD) del servidor con GitHub Actions.
- **Backend de servicios en la nube** con Firebase: cuentas de usuario (correo y
  contraseña), ranking global, formulario de contacto y recuperación de contraseña
  mediante código de verificación (Cloud Functions + Firestore).
- **Sistema de puntuación** propio del modo personalizado, con marca personal
  sincronizada con la cuenta y marca global entre todos los jugadores.
- **Modo Asaltos** (octubre 2026): batallas encadenadas de dificultad creciente,
  generadas automáticamente, con guardado de la partida y **récord** en el
  dispositivo, en la cuenta y global.
- **Identidad visual medieval** coherente en menús y HUD (carteles de madera
  colgados que se mecen con el viento, pergaminos que caen y se desenrollan,
  engranaje de hierro forjado), con **arte generado por código** (Python) en vez de
  imágenes de terceros.

Tres modos de juego plenamente jugables: **Clásico**, **Personalizada** (con su
variante **Asaltos**) y **Multijugador** (online, hasta 20 conexiones simultáneas).

```mermaid
flowchart LR
  subgraph Cliente["Cliente Unity · Android / PC"]
    Juego["Juego en C#<br/>combate, IA, interfaz"]
  end
  subgraph Oracle["Oracle Cloud · VM Linux"]
    Servidor["Servidor de juego headless<br/>Mirror · TCP 7777"]
  end
  subgraph Firebase["Firebase · Google Cloud"]
    Auth["Authentication"]
    Store["Cloud Firestore<br/>marcas y récords"]
    Func["Cloud Functions<br/>contacto y recuperación"]
  end
  Gmail["Gmail SMTP"]
  GitHub["GitHub<br/>repositorio y Actions"]
  Juego <-->|"posiciones, animaciones y vida"| Servidor
  Juego -->|"REST"| Auth
  Juego -->|"REST"| Store
  Juego -->|"HTTPS + idToken"| Func
  Func --> Gmail
  Func --> Store
  GitHub -->|"push a builds/: SCP + systemd"| Servidor
```
<p align="center"><em>Figura 2. Arquitectura general: el cliente habla con el servidor de juego (Mirror) y, por separado, con Firebase; GitHub Actions despliega el servidor.</em></p>

---

## 3. Objetivos

### 3.1 Objetivos originales (de la documentación técnica)
1. Desarrollar un juego de lucha 3D jugable en **Android y PC**, con controles
   **táctiles, de teclado y de mando**. → **Cumplido.**
2. Ofrecer modos para un jugador contra IA, con **dificultad configurable** por el
   propio jugador. → **Cumplido** (modo Personalizada).
3. Implementar un **modo multijugador online en tiempo real** sobre un **servidor
   dedicado propio**. → **Cumplido** y en producción.
4. **Automatizar el despliegue** del servidor a partir del repositorio. → **Cumplido.**
5. **Publicar en Google Play.** → **Pendiente** (ver 17.1).

### 3.2 Objetivos añadidos durante el desarrollo (septiembre–octubre 2026)
6. Pulido estético: pantalla de inicio, menús rediseñados, instrucciones por
   pestañas, opciones de audio, menú de pausa. → **Cumplido.**
7. **Inicio de sesión** con correo y contraseña. → **Cumplido** (Firebase Auth).
8. **Sistema de puntos** en el modo personalizado con marca personal y global.
   → **Cumplido.**
9. Sección **"Contacto"** en el menú. → **Cumplido** (Cloud Function + correo).
10. **Recuperación de contraseña** con código enviado al correo. → **Cumplido.**
11. Contador de aliados y enemigos en la partida personalizada. → **Cumplido.**
12. **Modo Asaltos** con progresión, guardado de partida y récords (dispositivo,
    cuenta y global). → **Cumplido** (octubre 2026).
13. **Nombres de usuario** elegidos al registrarse y visibles en rankings y sobre el
    caballero en online. → **Cumplido.**
14. Invocar **varios Warroks** por partida mediante una **carga** que se rellena
    con el daño hecho. → **Cumplido.**
15. **Estética medieval** unificada en menús, menú de pausa y HUD, legible también
    en móvil. → **Cumplido.**
16. **Pantalla de fin de partida** offline (Victoria / Derrota). → **Cumplido.**

Descartados explícitamente por el autor: sección de **donativos** (aparcada), **inicio
de sesión con Google** (demasiada complejidad, ver 14), **build para iPhone** (requiere
Mac, ver 14).

---

## 4. Ficha técnica

| Aspecto | Detalle |
|---|---|
| Género | Lucha 3D en tercera persona, combate en arena |
| Motor | **Unity 6** (versión **6000.0.29f1**) |
| Render | **Universal Render Pipeline (URP) 17.0.3**, espacio de color lineal |
| Lenguaje | **C#** (cliente y servidor de juego); **JavaScript / Node.js 22** (Cloud Functions) |
| Red | **Mirror Networking**, transporte **Telepathy (TCP)**, puerto **7777** |
| Entrada | **Input System 1.11.2** + entrada clásica (`activeInputHandler: 2` = ambos); joystick virtual y botones táctiles propios |
| Interfaz | uGUI + **TextMesh Pro** |
| Plataformas cliente | **Android** (ARM64, API mínima 23 = Android 6.0, orientación horizontal) · **Windows** · editor de Unity |
| Servidor de juego | Linux x86-64 sin interfaz (headless), mismo proyecto Unity |
| Infraestructura del servidor | **Oracle Cloud Infrastructure**, capa gratuita, región Canada Southeast (Montreal) |
| Backend de servicios | **Firebase**: Authentication, Cloud Firestore, Cloud Functions (2.ª gen., Node 22, `us-central1`), Secret Manager; plan **Blaze** |
| Correo transaccional | Gmail SMTP con **nodemailer** desde `shadowsteelclash@gmail.com` |
| CI/CD | **GitHub Actions** (workflow "Deploy Linux Server Build") |
| Control de versiones | Git + GitHub |
| Paquetes Unity relevantes | URP 17.0.3, Input System 1.11.2, uGUI 2.0.0, Timeline 1.8.7, FBX Exporter 5.1.1, Toolchain Win→Linux x86_64 2.0.10, Multiplayer Center 1.0.0, Visual Scripting 1.9.5 |
| Recursos de terceros | Modelos/animaciones de **Mixamo** (paladín y mutante), escenario de la arena, **Mirror**, **Blockade Labs SDK**, tipografías **Heraldic Shadows** (gótica, títulos) y **Circus Age**; **LiberationSans** (textos con tildes); **Almendra Bold** (Ana Sanfelippo, licencia **SIL OFL 1.1**, de Google Fonts; pergaminos; licencia en `Assets/Menu/Fuentes/Almendra-OFL.txt`); efectos de sonido (freesound: mickfire, christopherderp, johandeecke…) y música épica orquestal |
| Arte propio generado por código | Carteles de madera, pergaminos, engranaje y flechas del HUD: scripts de **Python** (Pillow, NumPy, SciPy) en `herramientas/` (6.7) |
| Tamaño del APK actual | ≈ **136 MB** (`teken_combat2.apk`, 24/09/2026) |
| Autoría | Pablo Montero |

---

## 5. Descripción del juego

### 5.1 Concepto y ambientación
- Los combates transcurren en una **sala circular de estilo gótico**, con columnas y
  suelo de mosaico. **Radio jugable: 7,4 unidades**; todos los personajes están
  limitados a ese círculo (`RestrictToCircleMovement`).
- Identidad visual: **emblema de escudo con espadas cruzadas**, ilustraciones de
  **castillos en tonos pergamino** para los menús, **marcos de madera** y
  tipografías góticas.
- Núcleo jugable: **combate cuerpo a cuerpo**. El caballero ataca, bloquea con el
  escudo, esquiva y salta; los Warroks persiguen y atacan al enemigo más cercano. El
  jugador puede **invocar a su propio Warrok** para que luche a su lado.

### 5.2 Modos de juego

| Modo | Escena | Descripción |
|---|---|---|
| **Clásico** | `scene1` | Duelo del caballero contra un Warrok. |
| **Personalizada** | `scene1 1` | El jugador elige cuántos Warroks **aliados** (0–20 en el deslizador) y **enemigos** (1–20), su **nivel de fuerza** (0,3–4) y si participa con su caballero. Sin caballero, la partida se sigue como **espectador**. El código admite hasta 100 por bando. Tiene **sistema de puntuación** (sección 10) y **contador de ejércitos** en pantalla. |
| **Asaltos** (variante de Personalizada, octubre 2026) | `scene1 1` | Botón **"Modo Asalto"** en el menú de Personalizada. Batallas encadenadas: el asalto *n* tiene una marca de alrededor de *n*, con una combinación **aleatoria** de aliados, enemigos y fuerza. Siempre con caballero. Al ganar se pasa al siguiente con una flecha; **Reiniciar** vuelve al asalto 1; **Guardar y salir** guarda la batalla tal cual. Récord de asaltos superados (ver 10.6). |
| **Multijugador** | `scene1 2` | Conexión al servidor dedicado. Cada jugador controla un caballero, puede invocar **varios** Warroks aliados (con la carga, 5.4) y combate contra el equipo rival. Sobre el caballero de cada jugador se ve su **nombre de usuario**. Hasta **20 conexiones** simultáneas. Una única arena compartida. |

**Nivel de fuerza** (Personalizada): multiplica a los Warroks su **tamaño**, su
**vida máxima (100 × nivel)**, el **daño** que infligen y su **alcance**. Si el nivel
es > 1, la arena y el radio de movimiento crecen en la misma proporción para
acomodar criaturas más grandes. Desde el 11/10/2026 la **cámara se abre con la
fuerza**: posición, inclinación y plano cercano se interpolan entre la vista normal
(fuerza 1) y una **vista amplia** ajustada a mano para fuerza 4 (3,25 m de altura,
9,2 m por detrás, 7,7° hacia abajo), para que el Warrok y su barra quepan en pantalla
(`CameraFollow.AplicarVistaAmplia`).

**Modo espectador**: la cámara sigue a un aliado; si cae, pasa automáticamente al
siguiente aliado vivo tras **2 segundos** (`CamaraEspectador`). Desde el 20/09/2026
funciona **en los tres modos** (antes solo en Personalizada sin caballero): si tu
caballero muere y te quedan aliados (tus Warroks, aliados de la partida o compañeros
de equipo online), la cámara los va siguiendo; si el caballero resucita, vuelve a él.
Mientras tanto aparece arriba **"Visionando a {nombre}"** (nombre de usuario del
compañero, o "Warrok"). Con el caballero muerto **solo se puede invocar un Warrok
mientras se está viendo a un aliado vivo** (17/10/2026): sin nadie del bando en pie
la partida ya está perdida.

### 5.3 Personajes

**Caballero (Knight)** — modelo de **paladín con espada y escudo** de Mixamo. Personaje
del jugador. Vida base **100**. Acciones: dos ataques con espada, patada, salto, dos
esquivas, defensa con escudo, agacharse, desplazamiento libre y giro alrededor del
centro de la arena. Puede **invocar Warroks** que combaten de forma autónoma a su
lado (offline y online): desde el 10/10/2026, **varios por partida**, uno cada vez
que se llena su **carga** (5.4). Saltar hacia atrás produce una **esquiva**. Al
**celebrar** una baja se **cura** (5.4).

**Warrok** — criatura mutante de Mixamo controlada por IA. Entra en escena con un
**salto y un rugido**, persigue al **enemigo vivo más cercano** y alterna **seis
ataques** distintos (zarpazos, puñetazos y ataques en salto), algunos con **efectos de
fuego y explosiones**. Cuando no quedan enemigos celebra la victoria. Vida base 100 ×
nivel de fuerza. Tiene un **reinicio aleatorio** de su comportamiento.

### 5.4 Sistema de combate
- **Impacto sincronizado con la animación**: cada animación de ataque tiene un
  **Animation Event** en el fotograma del impacto que llama a `ApplyAttack` con cuatro
  parámetros codificados como texto: `"ángulo/alcance/daño/tipo"` (ángulo del cono,
  alcance, daño y tipo de sonido).
- **Detección de objetivos**: se alcanzan los enemigos dentro del **cono** (respecto a
  la dirección del atacante) y a menos distancia que el alcance. Desde el
  16/10/2026 la distancia se mide **"como si los dos fueran del mismo tamaño"**
  (`HealthController.DistanciaComoIguales`): distancia entre centros menos
  0,5 × (fuerza del otro − fuerza propia), donde 0,5 es el radio de la cápsula del
  Warrok a tamaño 1. Se aplica igual al **daño**, a la **IA** (cuándo atacar, 7.6) y a
  la **carga**. Entre iguales (el caballero y un Warrok normal) da lo mismo que antes,
  así que el modo Clásico no cambia; antes solo se compensaba en el daño y solo si el
  rival era más grande, y un Warrok pequeño se quedaba andando contra uno grande sin
  llegar nunca a atacarle (reto 45). La **cantidad** de daño no cambia (daño × fuerza).
- **Defensa**: con el escudo activo y mirando al atacante (**±30°**), el golpe no hace
  daño y se reproduce un bloqueo. Algunas animaciones activan un escudo temporal por
  eventos.
- **Reacción direccional**: cada golpe recibido se clasifica en **cuatro cuadrantes**
  (delante, izquierda, detrás, derecha) para la reacción adecuada.
- **Muerte**: a 0 de vida, animación de muerte; **3 s** después se desactivan
  colisionadores, física y barra de vida, y el cuerpo **queda apoyado en el suelo**.
  Desde el 20/09/2026 el suelo se busca con un **rayo hacia abajo** (antes se fijaba a
  una altura absoluta y los cadáveres en zonas altas quedaban flotando; ver reto 21).
  Desde el 16/10/2026 se apagan **todos** los colisionadores del cuerpo (los del
  caballero están en sus huesos, no en la raíz, y antes se quedaban encendidos) y el
  rayo **ignora a cualquier personaje**: un caballero que moría encima de un montón de
  Warroks se quedaba tumbado en el aire (reto 46). Al resucitar se vuelven a encender.
- **Victoria**: cada enemigo derrotado provoca una celebración; cuando todos están
  derrotados (y había al menos uno) el personaje pasa a estado de victoria. El final
  de la partida offline lo decide `FinDePartida` (6.4): **se gana en cuanto no queda
  ningún enemigo vivo, aunque el propio bando haya caído también** (desde el
  13/10/2026; antes hacía falta un aliado vivo y un Warrok que moría matando al último
  enemigo no daba la victoria); se pierde cuando no queda nadie vivo del bando del
  jugador, con 1,5 s de margen por si un golpe en vuelo remata al último enemigo.
- **Carga para invocar Warroks** (`CargaWarrok`, 10/10/2026): empieza llena y se gasta
  entera en cada invocación; se recarga con el **daño que hace el propio caballero**
  hasta **500 puntos** (1.000 al principio, rebajado el 12/10). Mientras no está llena el
  botón queda deshabilitado; una **barra amarilla** del HUD muestra cuánto lleva. Cuenta
  el daño con el mismo Animation Event `ApplyAttack` que lo aplica (offline, lo que de
  verdad ha quitado; online, una estimación con lo que ve el atacante). Con el
  caballero muerto se puede invocar solo viendo a un aliado vivo (5.2).
- **Curación al celebrar** (`CuracionVictoria`, 10/10/2026): durante la celebración del
  caballero (clip *Sword And Shield Casting*) cuatro Animation Events producen un
  **destello en la espada**, una **curación de 15 × P** (P = fuerza de los Warroks),
  un **latido** sonoro y un parpadeo de la barra de vida. Al volver a una partida de
  asaltos guardada no se repite la celebración de los ya muertos (no se puede usar
  para curarse saliendo y entrando).

- **Resurrección**: si la vida vuelve a ser positiva, se reincorpora con animación,
  física, colisiones y barra reactivadas.
- **Sonido**: `Sounds` centraliza los efectos: ataques por tipo, golpes recibidos,
  bloqueos, rugidos, fuego, explosiones, patadas y muertes.

<p align="center"><img src="memoria/img/fig03_combate.jpg" alt="Dos capturas de combate en la arena"></p>
<p align="center"><em>Figura 3. Combate en la arena (capturas del autor en un móvil): (a) el caballero ataca junto a un Warrok aliado; (b) un Warrok cae derrotado.</em></p>

### 5.5 Equipos
- **Offline**: dos bandos, **aliados** (junto al caballero) y **enemigos**.
- **Online**: el servidor asigna a cada jugador uno de **dos equipos** al entrar (el
  menos poblado) y lo mantiene mientras dure la conexión; el Warrok de cada jugador
  pertenece a su equipo.
- **Barras de vida coloreadas desde el punto de vista de cada jugador**: verde su
  equipo, rojo el rival. Solo se muestran si el personaje tiene al menos un enemigo
  presente y sin derrotar. Siempre miran a la cámara del jugador (billboard).
  Tamaño reajustado el 20/09/2026 (más finas y algo más cortas).

### 5.6 Controles del caballero

| Acción | Teclado | Pantalla táctil |
|---|---|---|
| Moverse | Flechas | Joystick virtual **flotante** |
| Ataque 1 / Ataque 2 | 1 / 2 | Botones de espada |
| Patada | E | Botón en pantalla |
| Salto | Espacio | Botón en pantalla |
| Esquiva / Esquiva 2 | Q / R | Botones en pantalla |
| Defender con escudo | W (mantener) | Botón de escudo |
| Agacharse | S (mantener) | Botón en pantalla |
| Girar alrededor del centro | A / D | Flechas de giro del joystick |
| Invocar Warrok | — | Botón con la silueta del Warrok |
| Pausa / menú | Escape (botón "atrás" en Android) | Engranaje del HUD |

<p align="center"><img src="memoria/img/fig04_controles.jpg" alt="Captura del HUD con los controles numerados"></p>
<p align="center"><em>Figura 4. Controles táctiles numerados, tal como aparecen en la pestaña Controles de las instrucciones (`instrucciones_controles.png`).</em></p>

**Mando**: el stick derecho orienta la cámara; el botón 8 bloquea/libera la
orientación y el 11 la mantiene mientras se pulsa. Al soltar el stick, la cámara
vuelve suavemente a la espalda del personaje. Teclado, mando y pantalla se combinan
en **una única entrada** y pueden usarse a la vez. Los botones táctiles admiten
pulsaciones mantenidas.

Cambios de octubre de 2026:
- **Joystick flotante** (estilo Brawl Stars, `VirtualJoystick`): tocando en cualquier
  hueco de la mitad izquierda de la pantalla el joystick aparece bajo el dedo y al
  soltar vuelve a su sitio. Se mide siempre contra la base (antes contra el pomo, que
  se mueve con el dedo). Cerca de un eje el stick se ajusta a él (15°).
- **Marcha atrás**: hacia atrás sigue mirando hacia delante y el lateral lo hace girar
  hacia ese mismo lado (antes se daba la vuelta hacia la diagonal de atrás).
- **Agachado anclado** (`AnclajeAgachado`): agachado no se desplaza ni gira (ni lo
  empujan Warroks más grandes ni lo levantan), congelando el Rigidbody; se basa en
  el parámetro `Crouch` del Animator para funcionar también en el servidor online.
- **Giro alrededor del centro bloqueado** con el **escudo** (10/10) y durante los
  **espadazos** (16/10): el botón giraba al caballero de golpe y el golpe salía hacia
  otro lado. Los espadazos se detectan por los clips con el evento `ApplyAttack`, salvo
  la patada; no por nombre de estado, porque muchos se llaman igual (`mixamo_com`).
- **Con escudo en diagonal**, el lateral gira en el sitio con su animación.
- **Muerto no se controla** (09/10): se apagan movimiento y giro una sola vez, para que
  en online el servidor no siga moviendo el cadáver.

<p align="center"><img src="memoria/img/fig05_joystick_flotante.jpg" alt="Joystick flotante en el móvil"></p>
<p align="center"><em>Figura 5. Joystick flotante: al tocar en la mitad izquierda de la pantalla, el joystick aparece bajo el dedo (a la izquierda del caballero), fuera de su base fija de abajo.</em></p>

---

## 6. Interfaz y menús

### 6.1 Pantalla de inicio (`Scene_Begining`, 19–20/09/2026)
Primera escena del build. Secuencia de fases (`PantallaInicio.cs`):
1. **Logo de Montero SL** que se ilumina desde negro y se apaga.
2. **Vídeo del escudo** (`Assets/Videos/intro_escudo.mp4`), entrando con un **destello
   de luz** (resplandor a pantalla completa que se expande mientras se desvanece).
3. **Imagen del escudo** iluminada.
4. Salto automático al menú principal (`OutdoorsScene`).

Detalles técnicos: fundido mediante una imagen negra cuya transparencia se anima con
una curva; los vídeos se **preparan por adelantado** (RenderTexture) mientras corren
las fases anteriores para que arranquen sin fotogramas negros; el servidor dedicado
también arranca en esta escena pero el script se desactiva en `batchmode`
(`ServerBootstrap` lo lleva a la arena).

<p align="center"><img src="memoria/img/fig06_pantalla_inicio.png" width="520" alt="Logo de Montero SL y escudo del juego"></p>
<p align="center"><em>Figura 6. Imágenes de la pantalla de inicio: (a) logo de Montero SL y (b) escudo del juego; entre ambas se reproduce el vídeo del escudo.</em></p>

### 6.2 Menú principal 3D por "salas" (`OutdoorsScene`)
- El menú está construido **en 3D**: cada pantalla es un **Canvas world-space** de
  1920×1080 situado en el espacio de la escena, con **su propia cámara**. La navegación
  alterna entre cámaras, lo que produce **transiciones entre paneles**.
- Un componente `CameraRaycasterManager` (GameObject "CameraManager") es la **fuente
  de verdad** de qué cámara/canvas corresponde a cada sala; los botones llaman a
  `SwitchToCamera(índice)`. Índices: **0 = MainMenu, 1 = PlayMenu (selección de modo),
  2 = Configuracion (Opciones), 3 = Instrucciones, 4 = MultijugadorMenu,
  5 = PersonalizadaMenu, 6 = ContactoMenu**.
- Un panel superpuesto dibuja un **marco de madera** alrededor de la vista y se adapta a
  la resolución de cada dispositivo. Suena **música de fondo** con volumen ajustable.
- Fondo de cada sala: ilustración de castillos en tono pergamino
  (`Assets/Menu/297944-final.jpg`).

### 6.3 Pantallas del menú (rediseño de 21–23/09/2026 y carteles de madera de octubre)
Primer estilo unificado (septiembre): **títulos góticos negros** (fuente Heraldic
Shadows) y **tarjetas oscuras semitransparentes con texto dorado** y borde fino
dorado; botones de acción principal con relleno dorado.

**Carteles de madera (12–13/10/2026).** Las tarjetas se sustituyeron por elementos
medievales dibujados por código (6.7), sin tocar la lógica de los botones:
- Las **opciones** son **tablas de madera en forma de flecha** con remaches de cabeza
  piramidal y letras doradas; dentro de cada columna **alternan hacia qué lado
  apuntan**.
- Cada columna de carteles **cuelga del tablón del título y unos de otros con
  cadenas**, y **se mece con el viento** (`CartelesAlViento`): cada cartel es un
  **péndulo** cuyo punto de suspensión es el cartel de encima (cadena de péndulos con
  acoplamiento parcial), empujado por ráfagas y remolinos de ruido de Perlin; el
  vaivén baja por la columna con retraso, en lugar de moverse como una barra rígida.
  Funciona con tiempo real (también en pausa).
- Los **títulos** van sobre un **tablón rectangular** de la misma madera (estirado en
  nueve partes para no deformar los remaches) con letras doradas; sustituye a la
  textura de madera anterior.
- El botón de **volver** es un **cartel colgado de una barra de hierro** con una flecha
  pintada: la barra se prolonga hasta el borde izquierdo de la pantalla (en
  Personalizada se apoya en un **poste** que baja hasta el suelo). Su largo se calcula
  con las cámaras para que no asome en las salas vecinas, que están una al lado de la
  otra en el mundo 3D.

<p align="center"><img src="memoria/img/fig07_evolucion_menu.jpg" alt="Evolución del menú en tres capturas"></p>
<p align="center"><em>Figura 7. Evolución del menú: (a) menú inicial de texto; (b) tarjetas oscuras con letras doradas; (c) carteles de madera colgados con cadenas (selección de modo).</em></p>

- **Menú principal**: título "ShadowSteel Clash" y cinco tarjetas: **Jugar,
  Opciones, Instrucciones, Contacto, Salir** (Salir cierra la aplicación).
- **Selección de modo ("Jugar")**: tres tarjetas grandes con una línea de detalle:
  *Clásico* (duelo cara a cara contra un Warrok · 1 jugador), *Personalizada* (diseña
  tu propia batalla · 1 jugador), *Multijugador* (combate online con otros caballeros).
- **Personalizada**: tarjeta **"Ajustes de la batalla"** (interruptor *Jugar con
  caballero*, botón **"Modo Asalto"** a su derecha y deslizadores *Aliados*,
  *Enemigos*, *Fuerza IA* con su cifra), tarjeta **"Puntuación"** a la derecha (*Si
  ganas ahora*, *Tu mejor marca*, *Marca global*, **récord de asaltos propio y
  global** con el nombre de quien lo tiene) y el cartel **¡Pelear!**. Al pulsarlo,
  `SaveData` guarda la configuración en `SceneData` (o la del asalto, ver 10.6) y
  carga `scene1 1`. Con el modo Asalto elegido (`BotonModoAsaltos`) los deslizadores
  se ven apagados y la casilla del caballero queda marcada y bloqueada. El enlace
  *Sincronizar marca* se quitó (octubre): la marca y el récord se sincronizan solos
  al entrar en la sala y al cambiar la sesión.
- **Multijugador**: tres tarjetas (*Unirse a partida aleatoria*, *Crear partida
  privada*, *Buscar partida*) y campo *Id de partida*. Con un único servidor no hay
  salas: las tres opciones entran a la misma arena (`EstablecerModo`); son restos de
  la interfaz del gestor de partidas descartado (ver 14).
- **Instrucciones**: panel **por pestañas** (`PanelInstrucciones`): *Modos de juego*,
  *Controles* (con una **captura numerada** del HUD real,
  `Assets/images/instrucciones_controles.png`) y *Combos*. Sustituyó a un texto largo
  con barra de desplazamiento.
- **Opciones**: tarjetas **MÚSICA** ("Menús y partidas") y **EFECTOS** ("Botones,
  golpes y sonidos del combate") con deslizador y porcentaje, y tarjeta **CUENTA**
  (login, ver 9.3; al crear la cuenta se pide además el **nombre de usuario**). Al
  soltar el deslizador de efectos suena una muestra.
- **Contacto**: tarjeta "Escríbenos" con campo *Título*, campo grande *Escribe aquí tu
  mensaje…* y botón *Enviar*. Requiere sesión iniciada (ver 9.6).

<p align="center"><img src="memoria/img/fig08_personalizada.jpg" alt="Menú de Personalizada con el modo Asalto y los récords"></p>
<p align="center"><em>Figura 8. Menú de Personalizada (12/10/2026): cartel colgante de volver sobre su poste, botón «Modo Asalto» y tarjeta de puntuación con la marca y el récord de asaltos propios y globales, con el nombre de usuario de quien los tiene.</em></p>

### 6.4 HUD durante la partida (prefab `Buttons`)

<p align="center"><img src="memoria/img/fig09_hud_partida.jpg" alt="HUD de una partida personalizada"></p>
<p align="center"><em>Figura 9. HUD de una partida personalizada (antes del engranaje de hierro): joystick, botones de acción, escudo, invocar Warrok y contador de ejércitos arriba a la izquierda.</em></p>

- Controles táctiles (joystick virtual, botones de acción con iconos; el fondo blanco
  de los iconos se vuelve transparente en ejecución con `WhiteToAlphaIcon`).
- **Engranaje** que abre el **menú de pausa** (`MenuPausa`). Desde el 13/10/2026 es un
  **engranaje de hierro forjado** dibujado por código (misma silueta de ocho dientes
  que el icono original, con halo oscuro, contorno grueso y filo pulido para que se
  distinga sobre cualquier fondo; textura a 176 px, el doble de los 88 px del botón,
  para que se vea nítido):
  - **Offline**: título "PAUSA", congela el juego (`Time.timeScale = 0`, audio de
    combate en pausa; la música y los clics siguen), botones *Continuar*,
    *Reiniciar* y *Salir al menú* (en los asaltos, *Guardar y salir*). Se pausa solo
    si la app pasa a segundo plano.
  - **Online**: título "MENU" (la fuente gótica no tiene tildes), **no congela nada**
    (la partida sigue para los demás), sin *Reiniciar*; *Salir* **desconecta del
    servidor** antes de volver al menú (`SceneChanger.LeaveOnlineMatchAndChangeScene`).
    Es la única salida de la arena online.
  - **Aspecto medieval** (13/10/2026), igual que los menús: el título va sobre un
    **tablón** y las opciones son **flechas de madera** que cuelgan del tablón y unas
    de otras con cadenas y se mecen (también con el juego en pausa). En el online,
    sin *Reiniciar*, el cartel de debajo sube a ocupar su sitio.
  - **Pergamino con la información de la partida** (16/10/2026, `InfoDePartida`): al
    abrir el menú cae un pergamino arriba a la izquierda, encima del oscurecido, con
    los datos del modo — *Clásico*: duelo y fuerza IA; *Personalizada*: aliados,
    enemigos, fuerza IA y marca; *Asaltos*: número de asalto, fuerza IA y marca;
    *Multijugador*: nombre, equipo y jugadores conectados. En un asalto ya acabado no
    sale (su marcador ya está en pantalla).
- **Fin de partida offline** (`FinDePartida`, 13/10/2026): al acabar suena una
  explosión, el engranaje empieza a **latir** y junto a él cae un **pergamino
  enrollado** que se abre de arriba abajo con **"Victoria"** (verde) o **"Derrota"**
  (rojo oscuro), en la fuente medieval **Almendra** (6.7). Avisa con un evento
  (`Terminada`) al que se suscriben la puntuación y los asaltos.
- **HUD de los asaltos** (`ControlAsaltos`): un pergamino-marcador con *ASALTO n*,
  *Fuerza IA* y *Si ganas* cae y se abre al empezar, se queda 3 s y se enrolla y se va
  por donde vino; al acabar vuelve, ya fijo, **debajo** del de Victoria/Derrota (con la
  marca conseguida si se ha ganado). Al ganar aparece a la derecha una **flecha de
  madera con una flecha dorada pintada**, latiendo, que lleva al siguiente asalto.
- **Escalado en móvil**: el lienzo del HUD va en píxeles fijos y en un móvil
  (≈400 ppp) las letras pequeñas medían menos de 1 mm. Los pergaminos y la flecha se
  agrandan según la densidad de la pantalla: desde 300 ppp, proporcional, hasta un
  60 % más (`Pergamino.Escala`, con `Screen.dpi`). En el ordenador no cambian.
- **Barra amarilla de la carga** del Warrok (abajo a la derecha) y botón de invocar
  deshabilitado mientras no está llena (5.4).
- **Nombres de usuario** sobre el caballero de los demás jugadores en online, encima
  de su barra de vida (`NombreJugador`), y **"Visionando a"** en espectador.
- **Barras de vida flotantes** sobre cada personaje (billboard hacia la cámara local).
  Desde el 13/10/2026 se orienta el **Canvas** de la barra, no la barra: el Canvas
  lleva una escala negativa y distinta en cada eje, y en el modo Clásico una rotación
  propia que torcía la barra.
- **Contador de ejércitos** (solo Personalizada, `ContadorEjercitos`, 21/09/2026):
  arriba a la derecha, dos filas: **aliados en verde** y **enemigos en rojo**. Cada fila
  tiene un **círculo con el símbolo del Warrok** (el mismo icono del botón de
  invocarlo) con el **número de vivos** encima, y a su derecha una **barra que se
  vacía** según caen (vivos / total inicial, de forma lineal desde el 09/10). Se
  autodesactiva fuera del modo personalizado.

<p align="center"><img src="memoria/img/fig10_menu_pausa_maqueta.png" width="560" alt="Maqueta del menú de pausa medieval"></p>
<p align="center"><em>Figura 10. Maqueta del menú de pausa medieval, montada con los dibujos reales y las medidas del código: tablón con el título y opciones en flechas colgadas.</em></p>

<p align="center"><img src="memoria/img/fig11_menu_pausa.jpg" alt="Menú de pausa medieval con el pergamino de información"></p>
<p align="center"><em>Figura 11. Menú de pausa medieval en una partida personalizada, con el pergamino de información de la partida arriba a la izquierda.</em></p>

```mermaid
flowchart TD
  A["Cada fotograma"] --> B{"¿Queda algún enemigo vivo?"}
  B -->|"No"| V["VICTORIA<br/>explosión, engranaje que late,<br/>pergamino verde, puntuación y récord"]
  B -->|"Sí"| C{"¿Queda alguien vivo del bando del jugador?<br/>caballero, aliados y Warroks invocados"}
  C -->|"Sí"| A
  C -->|"No"| D{"¿Lleva así 1,5 s?"}
  D -->|"No"| A
  D -->|"Sí"| P["DERROTA<br/>explosión, engranaje que late,<br/>pergamino rojo"]
```
<p align="center"><em>Figura 12. Decisión del final de una partida offline (`FinDePartida`). El margen de 1,5 s deja que un golpe ya lanzado remate al último enemigo.</em></p>

<p align="center"><img src="memoria/img/fig13_pergamino_secuencia.png" alt="Secuencia de apertura del pergamino"></p>
<p align="center"><em>Figura 13. Entrada de un pergamino: cae enrollado desde encima de la pantalla, rebota al llegar y se desenrolla deslizando el rodillo de abajo; el texto se descubre con el papel.</em></p>

<p align="center"><img src="memoria/img/fig14_hud_pc_movil.png" alt="HUD de un asalto ganado en ordenador y en móvil"></p>
<p align="center"><em>Figura 14. Maqueta del final de un asalto ganado: pergamino de Victoria, marcador del asalto debajo y flecha de siguiente asalto, (a) en ordenador y (b) en un móvil, agrandado según la densidad de la pantalla.</em></p>

<p align="center"><img src="memoria/img/fig15_fin_de_partida.jpg" alt="Pergaminos de Victoria en una partida personalizada y en un asalto"></p>
<p align="center"><em>Figura 15. Fin de partida en el juego: (a) pergamino de Victoria en una partida personalizada; (b) asalto ganado, con el marcador del asalto debajo, la flecha de siguiente asalto y el caballero celebrando.</em></p>

<p align="center"><img src="memoria/img/fig16_engranaje.png" alt="Tres versiones del engranaje sobre el escenario"></p>
<p align="center"><em>Figura 16. Engranaje del menú sobre un fondo recargado del escenario, a tamaño real ampliado: (a) icono original, (b) primera versión de hierro, que se perdía en el fondo, y (c) versión final con halo, contorno grueso y filo pulido.</em></p>

### 6.5 Audio
- Dos canales independientes, **Música** y **Efectos** (`AjustesAudio`), guardados en
  `PlayerPrefs` (`volumenMusica`, `volumenEfectos`), con guardado explícito porque en
  Android el sistema puede matar la app sin avisar.
- Cada `AudioSource` de escenas y prefabs lleva `VolumenAjustable`, que escala su
  volumen base por el de su canal (música = fuentes en bucle con reproducción
  automática; el resto, efectos). Los clics de botones suenan aunque el juego esté en
  pausa (`sonarEnPausa`).

### 6.6 Construcción de interfaces por código (herramienta de editor)
Toda la interfaz rediseñada se genera con un **script de editor propio**,
`Assets/Editor/RetoquesEsteticos.cs` (**3.148 líneas** a 18/10/2026; ≈ 2.080 a
04/10), que añade el menú **ShadowSteel** a Unity. Cada opción es **idempotente** (se
puede repetir sin duplicar nada) y conserva las referencias y llamadas ya cableadas
en la escena:

- *Aplicar retoques de menús* (todo junto)
- *Rediseñar todos los menús* (Multijugador, Personalizada y títulos)
- *Rediseñar Opciones y volumen de efectos*
- *Añadir puntuación al modo personalizado* · *Ordenar la tarjeta de puntuación* ·
  *Quitar el botón Sincronizar marca*
- *Añadir modo Asaltos al menú personalizado*
- *Añadir contador de aliados y enemigos*
- *Añadir sección de Contacto* · *Añadir nombre de usuario al registro*
- *Afinar las barras de vida*
- *Cámara espectador en las partidas*
- *Carteles de madera en los menús* (6.3)
- *HUD medieval (menú de pausa, engranaje y fuente)* (6.4; crea además el recurso de
  fuente de TextMesh Pro a partir del `.ttf`, con todas las letras del castellano ya
  en su textura)
- *Actualizar solo el menú de pausa* · *Actualizar solo la captura de Controles*
- *Poner vídeo del escudo en la pantalla de inicio*

Otra herramienta de editor, `ExtraerAnimaciones.cs` (117 líneas), saca una copia
editable (`.anim`) de las animaciones que vienen dentro de un `.fbx` de Mixamo (de
solo lectura en Unity), conservando eventos, bucle y root motion, y hace que los
controladores de animación pasen a usar la copia.

Motivación: maquetar decenas de elementos uGUI a mano es lento y propenso a errores;
generarlos por código hace el resultado reproducible y fácil de ajustar. Lección
aprendida (reto 49): un comando que **rehace** un objeto debe conservar los campos
que no crea; *Aplicar retoques de menús* rehacía el menú de pausa y borraba enlaces
añadidos después (sonido, pergamino, texto de "Guardar y salir").

### 6.7 Arte generado por código (octubre de 2026)
Los carteles de madera, los pergaminos, el engranaje y la flecha del HUD **no son
imágenes de terceros**: se dibujan desde cero con tres scripts de **Python** en
`herramientas/` (888 líneas), con **Pillow**, **NumPy** y **SciPy**:

| Script | Genera |
|---|---|
| `carteles.py` (562) | Flechas de madera (`CartelFlecha_*`, hacia la derecha y hacia la izquierda), tablón de títulos (`CartelTitulo`, nueve partes), cartel colgante de volver con barra o poste y su prolongación, remate en punta y cadena repetible |
| `pergamino.py` (184) | Hoja de papel envejecido con los lados rasgados (`PergaminoHoja`) y rodillo de madera con el papel enrollado y pomos torneados (`PergaminoRodillo`), ambos en nueve partes |
| `hud_medieval.py` (142) | Engranaje de hierro forjado (`EngranajeHierro`) y flecha corta de siguiente asalto con una flecha dorada pintada (`CartelSiguiente`) |

Técnicas: **supersampling** (se dibuja a 3 veces el tamaño final y se reduce, para
bordes suaves), vetas de madera con **ruido** a varias escalas y senos deformados,
**bisel** y relieve a partir del gradiente de la máscara, bordes quemados con la
**transformada de distancia**, sombras proyectadas con desenfoque gaussiano, remaches
de cabeza piramidal sombreados por caras. Las imágenes se generan **al doble** del
tamaño en pantalla para que se vean nítidas, y las que se estiran se cortan en
**nueve partes** (los bordes y remaches no se deforman). Antes de llevarlas a Unity
se validaron con **maquetas** montadas en Python con las medidas del código (para PC
y móvil).

<p align="center"><img src="memoria/img/fig17_arte_generado.png" alt="Lámina con el arte generado por código"></p>
<p align="center"><em>Figura 17. Arte de la interfaz generado con Python: flechas de madera, tablón de títulos, cartel colgante, cadena, pergamino montado, engranaje de hierro, flecha de siguiente asalto y texturas del pergamino.</em></p>

**Tipografía de los pergaminos**: se compararon siete fuentes medievales libres sobre
el propio pergamino (Cinzel Decorative, Uncial Antiqua, MedievalSharp, Almendra, IM
Fell English SC, Pirata One y la gótica Heraldic Shadows del proyecto). La gótica se
descartó porque **no se leía** ("Derrota" parecía "Deccota"). Se eligió **Almendra
Bold** (licencia SIL OFL): aire medieval y legibilidad de fuente normal.

<p align="center"><img src="memoria/img/fig18_fuentes.png" width="620" alt="Comparación de siete fuentes medievales sobre el pergamino"></p>
<p align="center"><em>Figura 18. Comparación de fuentes medievales libres sobre el propio pergamino; se eligió Almendra Bold.</em></p>


---

## 7. Arquitectura del software

### 7.1 Estructura de la carpeta `Assets`

| Carpeta | Tamaño | Contenido |
|---|---|---|
| Characters | 330 MB | Modelos y animaciones (paladín y mutante) |
| Objects | 274 MB | Escenario de la arena y decoración |
| Textures | 69 MB | Texturas |
| Mirror | 35 MB | Librería de red Mirror |
| music | 21 MB | Música y efectos de sonido |
| Blockade Labs SDK | 20 MB | SDK de Blockade Labs incluido en el proyecto |
| Menu | 19 MB | Escena del menú, scripts de menú, tipografías, ilustraciones; `Carteles/` (arte generado: carteles, pergaminos, engranaje) y `Fuentes/` (Almendra + licencia) |
| images | 12 MB | Logos, iconos, captura de controles, resplandor |
| Scenes | 1,2 MB | Escenas de juego |
| Prefabs | 0,8 MB | Knight, Warrok, Buttons (HUD) |
| Videos | 0,3 MB | Vídeo del escudo de la intro |
| Scripts | 0,3 MB | Código de juego, red y servicios |
| Animatiors | 0,15 MB | Controladores de animación |
| Editor | 0,1 MB | Herramientas de build y de interfaz |

Fuera de `Assets`: `functions/` (Cloud Functions, Node.js), `firebase.json` y
`.firebaserc` (proyecto `tekencombat-fb`), `builds/` (build del servidor,
versionado), `docs/` (documentación técnica en PDF), `.github/workflows/main.yml`
(CI/CD) y, en la raíz del repositorio, `herramientas/` (generadores de arte en
Python, 6.7).

### 7.2 Escenas

| Escena | En build | Uso |
|---|---|---|
| `Scene_Begining` | 1.ª | Pantalla de inicio (logo Montero SL → vídeo del escudo → escudo) |
| `OutdoorsScene` | 2.ª | Menú principal 3D por salas |
| `scene1` | 3.ª | Modo Clásico |
| `scene1 1` | 4.ª | Modo Personalizado (genera los Warroks según la configuración; detector de victoria y contador) |
| `scene1 2` | 5.ª | Multijugador **y** servidor (NetworkManager, selección de rol; personajes por red) |
| `Scene_Loading` | no | Resto del gestor de salas descartado |
| `SampleScene`, `Pablo` | no | Pruebas |

### 7.3 Prefabs de los personajes

| Componente | Knight | Warrok |
|---|---|---|
| Animator (root motion) | ✓ | ✓ |
| Rigidbody | ✓ | ✓ (cinemático en copias remotas) |
| NetworkIdentity | ✓ | ✓ |
| NetworkTransformHybrid | ✓ servidor → clientes | ✓ cliente → servidor |
| NetworkAnimator (autoridad de cliente) | ✓ | ✓ |
| HealthController + HealthSync | ✓ | ✓ |
| Sounds + RestrictToCircleMovement | ✓ | ✓ |
| Barra de vida flotante (canvas + billboard) | ✓ | ✓ |
| KnightController, online, TeamManager | ✓ | — |
| NombreJugador (nombre de usuario por red) | ✓ | — |
| CargaWarrok, CuracionVictoria, AnclajeAgachado (los añade KnightController) | ✓ | — |
| WarrokController | — | ✓ |
| SinSubirseEncima (lo añade WarrokController) | — | ✓ |
| Partículas de fuego y explosión | — | ✓ |

### 7.4 Catálogo de scripts propios (estado a 18/10/2026)
**76 ficheros C# y 11.785 líneas**: el código que se ejecuta en el juego suma **72
ficheros y 8.454 líneas**, y las herramientas de editor **4 ficheros y 3.331 líneas**.
Más **199 líneas de JavaScript** en las Cloud Functions y **888 de Python** en los
generadores de arte (6.7). Evolución: 38 ficheros y 3.589 líneas a 19/09/2026; 57 y
7.257 a 04/10/2026. Las cifras de líneas de cada tabla son las del 18/10/2026.

**Combate y juego**

| Script | Líneas | Responsabilidad |
|---|---|---|
| KnightController | 772 | Control del caballero: entrada unificada (teclado, mando, táctil), movimiento, acciones, invocación de Warroks (con la carga) y reparto de enemigos a los lanzados; bloqueo del giro con escudo y en espadazos |
| HealthController | 745 | Vida, daño (con distancia según el tamaño), bloqueo, reacciones, muerte (cadáver al suelo ignorando personajes; último fotograma de la muerte para quien entra tarde), victoria, resurrección y barra de vida; decide quién dispara las animaciones |
| WarrokController | 264 | IA del Warrok (distancias según el tamaño) y envío explícito de su estado de animación |
| Sounds | 225 | Efectos de sonido del combate |
| BattlefieldController | 152 | Montaje de la batalla offline (bandos, generación y escalado de Warroks); expone `Aliados` y `Enemigos` |
| RestrictToCircleMovement | 23 | Limita el movimiento al círculo de la arena |
| DetectorVictoriaPersonalizada | 49 | Puntúa la victoria de Personalizada cuando `FinDePartida` la da por ganada; en los asaltos avisa a `ControlAsaltos` |
| PuntuacionCalculator | 13 | Fórmula de puntuación (sin el término del tiempo desde el 11/10) |
| ContadorEjercitos | 60 | HUD de aliados/enemigos vivos con barras |

**Red (Mirror)**

| Script | Líneas | Responsabilidad |
|---|---|---|
| online | 207 | Configura el caballero según sea local o remoto (control, cámara, root motion) |
| TeamManager | 144 | Asignación de equipos y reconstrucción local de listas de enemigos y colores; `AliadosLocales()` |
| HealthSync | 101 | Autoridad y replicación de la vida (caballeros y Warroks) |
| SelectBuildType | 94 | Arranca como servidor o cliente según el entorno de ejecución |
| ServerBootstrap | 26 | Arranque del servidor headless: escena de juego y límite de 30 fps |
| MirrorIdentityErrorCatcher | 37 | Filtra un error concreto de Mirror en consola |

**Servicios en la nube (Firebase, por REST)**

| Script | Líneas | Responsabilidad |
|---|---|---|
| AuthService | 289 | Login, registro (con nombre de usuario), sesión persistente, renovación automática del token, recuperación de contraseña; al cerrar sesión borra marca, récord y asalto guardado |
| MarcaGlobalService | 186 | Marca propia y ranking global en Firestore (con el nombre de usuario) |
| ContactoManager | 57 | Envío del formulario de contacto a la Cloud Function |
| FirebaseConfig | 42 | Claves del proyecto y URLs de las funciones |
| CoroutineRunner | 27 | Ejecuta corrutinas desde clases estáticas (singleton persistente) |
| MarcaPersonalizada | 32 | Mejor marca local en PlayerPrefs |

**Cámara, interfaz y audio**

| Script | Líneas | Responsabilidad |
|---|---|---|
| CameraFollow | 164 | Cámara en tercera persona con retorno automático, cambio de objetivo y vista amplia según la fuerza |
| CamaraEspectador | 178 | Relevo de la cámara al siguiente aliado vivo (3 modos), "Visionando a" y si se está viendo a un aliado vivo |
| MenuPausa | 167 | Menú del engranaje: pausa offline / salida online; pergamino de información; lleva los dibujos y la fuente del HUD medieval |
| UIRuntimeFixer | 89 | Corrige en ejecución configuraciones de UI que bloquean la entrada |
| WhiteToAlphaIcon | 206 | Vuelve transparente el fondo blanco de los iconos |
| VirtualJoystick | 203 | Joystick táctil flotante |
| ButtonBindings | 45 | Referencias centralizadas a los botones táctiles |
| BindLookAtToMainCamera | 62 | Orienta el Canvas de las barras de vida (y los nombres) hacia la cámara local |
| AjustesAudio | 30 | Volúmenes por canal en PlayerPrefs |
| VolumenAjustable | 32 | Aplica el volumen del canal a cada AudioSource |
| UIButtonHold | 19 | Botones mantenidos |
| light | 13 | Rotación de luces decorativas |

**Menú** (`Assets/Menu/Scripts`)

| Script | Líneas | Responsabilidad |
|---|---|---|
| PanelLogin | 226 | Tarjeta Cuenta: login/registro (con nombre de usuario), recuperación con código, estado conectado |
| PantallaInicio | 166 | Secuencia de la pantalla de inicio |
| VistaPreviaPuntuacion | 178 | Tarjeta de puntuación: estimada, marca personal y global, récord de asaltos propio y global, sincronización automática |
| VolumeControl | 62 | Deslizadores de volumen con porcentaje y muestra |
| PanelContacto | 50 | Formulario de contacto |
| CambioDeCamaras / cambioCamara | 44 / 36 | Navegación entre cámaras (el segundo, componente heredado sin uso real) |
| SceneChanger | 39 | Cambios de escena y salida online con desconexión |
| PanelInstrucciones | 38 | Pestañas de instrucciones |
| SliderValueToText | 35 | Cifra de los deslizadores (enteros sin decimales, la fuerza con dos) |
| SaveData / SaveData1 | 34 / 21 | Guardan la configuración antes de cargar la partida |
| EstablecerModo | 15 | Botones del menú multijugador → arena online |
| SceneData | 7 | Datos compartidos entre escenas (aliados, enemigos, nivel, caballero) |
| ClickToChangeScene / DisconnectClient / Exit | 12 / 11 / 7 | Utilidades |

**Añadidos en octubre de 2026**

| Script | Líneas | Responsabilidad |
|---|---|---|
| ModoAsaltos | 196 | Modo Asaltos: generación de la combinación de cada asalto, progreso guardado, empezar / continuar / siguiente |
| ControlAsaltos | 287 | Lo que solo pasa en un asalto: marcador-pergamino, récord, flecha de siguiente, guardado al salir, gasto del guardado al cargar y guardado automático |
| PartidaAsaltoGuardada | 168 | Guarda y restaura la batalla de un asalto a medias (posición, rotación y vida de cada personaje, carga, Warroks lanzados) |
| RecordAsaltos / RecordAsaltosService | 30 / 125 | Récord de asaltos en el dispositivo / en la cuenta y global (Firestore) |
| FinDePartida | 179 | Decide el final de las partidas offline (victoria / derrota), sonido, latido del engranaje y pergamino |
| Pergamino | 307 | Pergamino del HUD: hoja entre dos rodillos, caída con rebote, apertura y cierre, escalado por densidad de pantalla, pergaminos de datos |
| InfoDePartida | 82 | Texto del pergamino del menú de pausa según el modo |
| CargaWarrok | 128 | Carga para invocar Warroks y barra del HUD |
| CuracionVictoria | 246 | Brillo, curación, sonido y parpadeo durante la celebración del caballero |
| NombreJugador | 100 | Nombre de usuario sincronizado y mostrado sobre el caballero en online |
| AnclajeAgachado | 98 | Inmoviliza al caballero agachado |
| SinSubirseEncima | 63 | Aparta a un Warrok que se queda de pie encima de otro personaje |
| IconosAsaltos | 105 | Iconos dibujados por código del modo Asaltos |
| CartelesAlViento (menú) | 171 | Columnas de carteles colgados que se mecen con el viento |
| BotonModoAsaltos (menú) | 87 | Botón "Modo Asalto" del menú de Personalizada |
| GraficoInvisible / ZonaToqueJoystick | 11 / 15 | Zona táctil invisible del joystick flotante |

**Editor**: RetoquesEsteticos (3.148, ver 6.6), ExtraerAnimaciones (117, ver 6.6),
BuildAndroidClient (44, build APK; desactualizado), BuildScript (22, menú *Build →
Server Build*).

**Heredado sin uso activo**: KnightController2 (222), KnightManager (34),
ActivateClient (28), UIPointerLogger (31, depuración).

### 7.5 Sistema de animación
- Controladores: `knight.controller` y `Warrok.controller` (`mutant.controller` sin uso).
- Ambos personajes se mueven por **root motion** (el desplazamiento sale de la propia
  animación). El código activa ataques, reacciones y muertes con parámetros y triggers;
  la lógica se sincroniza con las animaciones mediante **Animation Events**:

| Animation Event | Clips | Efecto |
|---|---|---|
| ControllerLayer | 23 | Desactiva capas de animación al morir |
| ApplyAttack | 14 | Aplica el golpe en el fotograma del impacto |
| finish | 4 | Congela el animator al terminar la muerte |
| deathAnimationUpdate | 4 | Marca el avance de la animación de muerte |
| ActivateShield / shieldActivate | 3 / 2 | Escudo temporal / activación del escudo |
| RoarSound | 2 | Rugido |
| StartRotationLogic | 1 | Activa la IA del Warrok al acabar su entrada |
| particleSystem / FireAttack | 1 / 1 | Explosión y fuego |
| FireSound / ExplosionSound | 1 / 1 | Sonidos de esos efectos |
| ResetWin | 1 | Limpia la celebración |
| BrilloEspada / CurarVictoria / SonidoCuracion / ParpadeoVida | 1 (en las dos capas) | Celebración del caballero: destello, curación 15 × P, latido y parpadeo de la barra (5.4) |

- Las acciones del caballero usan **booleanos activos 0,1 s** (`TriggerBool`) en lugar
  de triggers: los booleanos los replica NetworkAnimator automáticamente; los triggers
  necesitan tratamiento específico (ver 8.6).

### 7.6 Inteligencia artificial de los Warroks
- Se ejecuta **solo en la máquina con autoridad** sobre el Warrok (su dueño online o la
  propia máquina offline) y se activa al terminar la animación de entrada.
- En cada fotograma elige al **enemigo vivo más cercano** y decide por distancia:
  - **> 8,5 × escala** → espera en reposo (Idle).
  - **entre 1,7 y 8,5 × escala** → corre hacia él.
  - **< 1,7 × escala** → ataca (`attackType` 1–6).
- Desde el 16/10/2026 esa distancia (y la elección del más cercano) es la
  **distancia "como iguales"** (5.4): descuenta la diferencia de tamaño con el
  objetivo. Antes, un Warrok de fuerza 0,5 solo atacaba a menos de 0,85 entre centros,
  pero las cápsulas de uno de fuerza 4 chocaban con los centros a unos 2,25: se quedaba
  andando contra él sin atacar nunca.
- El tipo de ataque se **sortea al empezar a atacar y cada vez que vuelve a Idle**, de
  modo que cada ataque dura exactamente su animación.
- Siempre **gira suavemente** hacia el objetivo (interpolación esférica, Slerp).

### 7.7 Cámara
- Tercera persona detrás del personaje con desplazamiento fijo; stick derecho para
  orientarla; vuelve sola a la espalda al soltar.
- Ajusta el **plano de recorte cercano** según esté dentro o fuera del círculo para que
  las columnas no tapen la vista.
- `SetTarget` reposiciona con un corte limpio (lo usa el espectador). En online cada
  cliente asigna la cámara a su propio caballero.
- **Vista amplia según la fuerza** (11/10/2026): interpolación de posición,
  inclinación y plano cercano entre la vista normal y una ajustada a mano para fuerza 4
  (5.2).

---

## 8. Arquitectura de red (modo multijugador)

### 8.1 Modelo general
- **Mirror** sobre un **servidor dedicado headless**. El servidor es la **autoridad de
  la sesión**: acepta conexiones, crea los objetos de red, asigna equipos y
  retransmite el estado.
- La **autoridad sobre cada personaje** es de su **dueño**: cada cliente decide el
  movimiento, las animaciones y la vida de su caballero y su Warrok; las demás
  máquinas reproducen el resultado.
- **¿Por qué autoridad de cliente?** El combate depende de Animation Events y root
  motion: un servidor autoritativo tendría que reproducir todas las animaciones de
  todos los personajes. En una VM de 1 GB y una fracción de CPU, la autoridad de
  cliente es mucho más barata y da respuesta inmediata. Contrapartida: un cliente
  modificado podría falsear su estado (limitación asumida).
- Dirección y puerto cableados en el NetworkManager: **170.9.41.25:7777**,
  `maxConnections` **20**, transporte Telepathy (TCP).

### 8.2 Arranque y detección del rol
- Cliente y servidor **comparten proyecto y escena** (`scene1 2`).
- `SelectBuildType` decide el rol: en el **editor**, según una casilla del inspector;
  en un **build**, detectando si se ejecuta **sin interfaz** (modo batch, dispositivo
  gráfico nulo o argumentos `-batchmode`, `-nographics`, `-server`). Así es imposible
  desplegar un servidor que arranque como cliente por olvidar una casilla.
- `ServerBootstrap` (`[RuntimeInitializeOnLoadMethod]`, solo en batchmode): carga
  `scene1 2` aunque el build empiece en otra escena y **limita el bucle a 30 fps**. Sin
  ese límite el proceso consumía un núcleo entero con la arena vacía: **CPU del 103 %
  al 1,5 %**.
- Mejora planteada y no aplicada: un interruptor de menú en el editor para elegir
  servidor/cliente sin tocar la escena (el autor preguntó si era posible; quedó como
  idea).

### 8.3 Aparición de objetos en red
- Al conectarse un cliente, el servidor crea su **caballero**.
- Al invocar el Warrok, el cliente lo pide con un **Command** (`CmdSpawnWarrok`) y el
  servidor lo crea **con autoridad del cliente** que lo pidió. Su identificador se
  publica en el caballero para que todos sepan de quién es cada criatura: al principio
  un **SyncVar** (`warrokNetId`, un solo Warrok por partida) y, desde el 10/10/2026, una
  **SyncList** (`warrokNetIds`), porque con la carga cada jugador puede invocar
  **varios**. `TeamManager` les da el equipo de su dueño en cada cliente.
- **Nombre de usuario** (11/10/2026, `NombreJugador`): el dueño lo envía al servidor al
  aparecer (Command) y llega a todos los clientes en un **SyncVar**, también a los que
  entran después. Se muestra encima de la barra de vida de los demás jugadores.

<p align="center"><img src="memoria/img/fig19_multijugador.jpg" alt="Partida multijugador con los nombres de los jugadores"></p>
<p align="center"><em>Figura 19. Partida multijugador: el nombre de usuario de cada jugador aparece sobre su caballero, con su barra de vida verde (equipo propio) o roja (rival).</em></p>

### 8.4 Canales de sincronización

| Dato | Mecanismo | Sentido | Frecuencia |
|---|---|---|---|
| Posición/rotación del Warrok | NetworkTransformHybrid | dueño → servidor → clientes | 30 Hz, interpolado |
| Posición/rotación del caballero | NetworkTransformHybrid | servidor → clientes | 30 Hz, interpolado |
| Parámetros del animator | NetworkAnimator | dueño → todos | al cambiar |
| Triggers del animator | NetworkAnimator.SetTrigger | dueño → todos | por evento |
| Estado de animación del Warrok | CmdEstadoAnimacion → RpcEstadoAnimacion | dueño → remotos | al cambiar de estado |
| Vida | HealthSync (Command `CmdReportHealth` + SyncVar `syncedHealth`) | dueño → servidor → todos | por evento, sin sondeo |
| Equipo | TeamManager (SyncVar `team`) | servidor → todos | al entrar |
| Warroks de cada jugador | SyncList `warrokNetIds` (antes SyncVar `warrokNetId`) | servidor → todos | al invocar cada uno |
| Nombre de usuario | NombreJugador (Command + SyncVar) | dueño → servidor → todos | al aparecer |

### 8.5 Autoridad sobre el daño y la vida
- La animación de ataque se replica, así que su Animation Event se dispara en **todas
  las copias** del atacante. Si todas aplicaran el daño, cada una calcularía un
  resultado distinto (latencia) y la vida divergiría.
- Solución: **solo la máquina con autoridad sobre el receptor** hace que el golpe
  cuente: `vida = max(0, vida − daño)`, reacción o muerte, y `HealthSync.ReportHealth`.
  El servidor lo publica en el SyncVar y los demás clientes aplican
  `SetHealthFromNetwork` (barra y `Die()` si llega a 0).
- La vida se **satura en 0** y se envía en el instante en que cambia. Un cliente que
  entra con la partida empezada recibe el último valor, y el estado se inicializa antes
  de que pueda aplicarse, de modo que un personaje ya muerto aparece muerto.
- **Cadáveres para quien entra tarde** (13/10/2026): el trigger de muerte se disparó
  antes de que ese cliente llegara, así que no le llega por red, y el servidor (que ya
  tiene ese animator apagado) le transmite la pose por defecto: el personaje aparecía
  **de pie e inmóvil**. Ahora se le pone directamente el **último fotograma de su
  animación de muerte** (estado buscado **por nombre**, con la capa superior del
  caballero a peso 0 y sin eventos) y se repite en el fotograma siguiente.

```mermaid
sequenceDiagram
  participant A as Cliente del atacante
  participant B as Cliente dueño del receptor
  participant S as Servidor
  participant C as Resto de clientes
  Note over A,C: La animación de ataque se reproduce en todas las copias del atacante
  A->>A: ApplyAttack en el fotograma del golpe (no aplica: sin autoridad)
  B->>B: ApplyAttack en su copia del atacante y HealthUpdate del receptor
  B->>B: vida = max(0, vida − daño), reacción o muerte
  B->>S: Command CmdReportHealth(vida)
  S-->>A: SyncVar syncedHealth
  S-->>C: SyncVar syncedHealth
  A->>A: SetHealthFromNetwork (barra, muerte si llega a 0)
  C->>C: SetHealthFromNetwork
```
<p align="center"><em>Figura 20. Autoridad sobre el daño en online: solo la máquina dueña del receptor aplica el golpe; el resto recibe el valor por el servidor.</em></p>

### 8.6 Sincronización de animaciones
- **Triggers**: NetworkAnimator replica bool/int/float pero **no los triggers**; se
  envían con `NetworkAnimator.SetTrigger` y solo desde la máquina con autoridad.
- **Estado explícito del Warrok**: NetworkAnimator no envía el estado cuando el dueño
  cambia de animación por una transición normal (confía en que cada cliente recalcule
  la misma transición); con valores que cambian deprisa, un cliente retrasado podía
  saltarse un ataque o hacer otro. El dueño **anuncia explícitamente** el estado al que
  va, y los remotos solo se corrigen (fundido de 0,1 s) si no iban ya hacia él.
- **Copias remotas del Warrok**: root motion y física dinámica **desactivados**; su
  posición la dicta solo la red (si no, competían con NetworkTransformHybrid: tirones).

### 8.7 Equipos y listas de enemigos
- El servidor asigna equipo **0 o 1** (el menos poblado) y lo publica en un SyncVar que
  no cambia durante la conexión.
- Las **listas de enemigos no viajan por red**: cada cliente las reconstruye a partir de
  una única fuente (equipo de cada caballero; para cada Warrok, el de su dueño), cada
  0,25 s y cada vez que cambia un equipo. Todos llegan a las mismas listas y colores.
- Si un jugador se va, sus objetos se destruyen en todas las máquinas y desaparecen de
  las listas en el siguiente fotograma.

### 8.8 Ciclo de vida de una sesión
- **Entrar**: elegir Multijugador carga la arena; el cliente conecta, el servidor crea
  el caballero y le asigna equipo.
- **Jugar**: cada cliente controla su caballero y su Warrok; el resto se reproduce desde
  la red.
- **Salir**: el botón detiene el cliente antes de volver al menú; el servidor destruye
  sus objetos.
- **Volver a entrar**: el NetworkManager persiste entre escenas y la decisión de
  conectar se basa en el **estado real de la red**, no en una marca de un solo uso: se
  puede reentrar indefinidamente.

---

## 9. Backend de servicios en la nube (Firebase)

### 9.1 Visión general y decisión de arquitectura
- Proyecto Firebase **`tekencombat-fb`** (app web registrada "TekenCombat").
- Servicios: **Authentication** (correo/contraseña), **Cloud Firestore** (marcas y
  códigos de recuperación), **Cloud Functions de 2.ª generación** (Node.js 22, región
  `us-central1`, corren sobre Cloud Run), **Secret Manager** (credenciales del correo).
- **Decisión clave: hablar con Firebase por REST con `UnityWebRequest`, sin el SDK
  nativo de Firebase para Unity.** Motivos: el SDK nativo obliga a tocar Gradle y
  Google Play Services en el build de Android (frágil y difícil de depurar), añade
  dependencias nativas, aumenta el tamaño del APK y exige `google-services.json` ligado
  al identificador de la app. Con REST basta con la clave web y el ID del proyecto.
  Ventaja añadida: el código es portable (no hay nada específico de Android).
- Por eso la app se registró en Firebase como **app web** (`</>`), no como Android ni
  Unity: solo se necesitan `apiKey` y `projectId` (la `apiKey` web **no es secreta**;
  la seguridad la dan las reglas de Firestore y la verificación de tokens).
- Alternativas valoradas: servidor propio en Oracle (descartado: la VM solo aloja el
  juego y tiene 1 GB) y Unity Gaming Services.
- **Separación de sistemas**: el servidor de juego (Oracle/Mirror) **no interviene** en
  nada de esto; el cliente habla directamente con Firebase. El servidor de juego no se
  redespliega para estos cambios: solo hay que regenerar el cliente.
- **Plan Blaze** (pago por uso): obligatorio para desplegar Cloud Functions de 2.ª gen.
  (necesitan cuenta de facturación aunque no se pase de la capa gratuita). Al volumen
  de un TFG el coste esperado es 0 € (2 M invocaciones/mes gratis; Firestore 50.000
  lecturas y 20.000 escrituras/día gratis). Se recomienda una alerta de presupuesto.

Esquema de componentes:

```
Cliente Unity (Android/PC)
  ├─ AuthService ──REST──> Identity Toolkit (signUp, signInWithPassword)
  │                └─────> securetoken.googleapis.com (refresco del token)
  ├─ MarcaGlobalService ─REST─> Firestore (marcas/{uid}, runQuery del máximo)
  ├─ ContactoManager ─HTTPS + Bearer idToken─> Cloud Function enviarContacto ─SMTP─> Gmail
  └─ AuthService ─HTTPS─> solicitarCodigoRecuperacion ─> Firestore + Gmail
                 └─────> restablecerContrasenaConCodigo ─> Firestore + Admin SDK (Auth)
```

### 9.2 Autenticación (`AuthService.cs`)
- **Registro**: `POST identitytoolkit.googleapis.com/v1/accounts:signUp?key=…`.
  Desde el 11/10/2026 se pide además un **nombre de usuario** (3–12 caracteres), que se
  guarda como `displayName` del perfil de Firebase y llega con la respuesta del login.
  Es el que ven los demás (rankings y caballero en online); las cuentas anteriores sin
  nombre aparecen como "Jugador".
- **Login**: `accounts:signInWithPassword`. Respuesta: `idToken`, `refreshToken`,
  `localId` (uid), `email`, `expiresIn`.
- **Errores** de Identity Toolkit (en inglés, mayúsculas) traducidos al castellano:
  `EMAIL_EXISTS` → "Ese correo ya tiene una cuenta"; `EMAIL_NOT_FOUND` /
  `INVALID_LOGIN_CREDENTIALS` / `INVALID_PASSWORD` → "Correo o contraseña incorrectos";
  `INVALID_EMAIL`; `WEAK_PASSWORD` (mín. 6 caracteres); `TOO_MANY_ATTEMPTS`;
  `PASSWORD_LOGIN_DISABLED`. Los no reconocidos se registran en consola para
  diagnosticarlos (así se encontró el `PASSWORD_LOGIN_DISABLED`, ver reto 27).
- **Sesión persistente**: el `refreshToken` y el correo se guardan en `PlayerPrefs`
  (`firebaseRefreshToken`, `firebaseEmail`). Al arrancar la app, `RecuperarSesion`
  cambia el refresh token por un idToken nuevo
  (`securetoken.googleapis.com/v1/token`, `grant_type=refresh_token`) sin pedir la
  contraseña.
- **Renovación automática del token**: el idToken de Firebase **caduca a la hora**.
  `AsegurarSesionFresca` / `EsperarSesionFresca` (corrutina) lo renuevan con el refresh
  token si le quedan menos de 5 minutos, **antes de cada llamada autenticada**
  (contacto, subir/leer marca). Ver reto 29.
- **Cerrar sesión**: borra token, uid, correo, nombre, la **marca personal local**, el
  **récord de asaltos local** (ver 10.5) y la **partida de asaltos guardada** (para no
  poder seguirla con otra cuenta en el mismo dispositivo).
- Evento `SesionCambiada` al que se suscriben la UI y la tarjeta de puntuación.
- Las contraseñas **nunca** se guardan en la app ni en Firestore: Firebase Auth las
  almacena con hash (scrypt); ni el autor puede verlas (en la consola solo aparecen
  correo, UID, fecha de creación y último acceso).

### 9.3 Tarjeta "Cuenta" en Opciones (`PanelLogin.cs`)
Tres vistas en la misma tarjeta, con alto constante para no mover el resto de
Opciones:
1. **Formulario**: correo + contraseña + botón (*Iniciar sesión* / *Crear cuenta*) en
   una fila; debajo, enlaces *¿No tienes cuenta? Regístrate* y *¿Olvidaste tu
   contraseña?*.
2. **Recuperar contraseña**: paso 1, correo + *Enviar código*; paso 2, *Código*
   (6 cifras) + *Nueva contraseña* + *Cambiar contraseña*; enlace *‹ Volver a iniciar
   sesión*.
3. **Conectado**: *Cerrar sesión* y "Conectado como {correo}".
Estado inicial seguro en la escena (solo el formulario visible) por si el script no
llega a arrancar.

### 9.4 Firestore y reglas de seguridad
Colección **`marcas`**: un documento por jugador, con ID = su **uid**, campos
`puntuacion` (double), **`asaltos`** (récord de asaltos, desde el 11/10/2026) y
`nombre` (su **nombre de usuario**; antes, su correo). Las escrituras de la marca y del
récord solo tocan su campo y el nombre, para no pisarse. Reglas publicadas (no
cambian):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /marcas/{uid} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```
- Solo se puede **leer** el ranking con **sesión iniciada** (decisión explícita del
  autor: ver la marca global es una ventaja de registrarse).
- Cada jugador solo puede **escribir su propio documento**.
- Colección **`codigosRecuperacion`** (doc por correo): **sin regla** → denegada a
  cualquier cliente por defecto; solo la usan las Cloud Functions con el SDK de
  administrador (que salta las reglas).
- Base de datos creada en modo producción. Región: [pendiente de confirmar].

### 9.5 Cloud Functions (`functions/index.js`, 199 líneas)
Desplegadas con `firebase deploy --only functions`. Dependencias:
`firebase-functions` 7.4.0, `firebase-admin` 14.5.0 (API modular `getAuth()` /
`getFirestore()`), `nodemailer` 6.9. Runtime Node.js 22. URLs:
`https://us-central1-tekencombat-fb.cloudfunctions.net/{nombre}`.

1. **`enviarContacto`** — recibe `{titulo, cuerpo}` con el idToken en la cabecera
   `Authorization: Bearer`. **Verifica el token en el servidor** (`verifyIdToken`;
   nunca se fía del correo que diga el cliente) y manda un correo a
   `shadowsteelclash@gmail.com` con asunto `[ShadowSteel Clash] {título}`,
   `replyTo` = correo del jugador, y en el cuerpo su correo y uid.
2. **`solicitarCodigoRecuperacion`** — recibe `{email}` (normalizado a minúsculas).
   Si existe cuenta (`getUserByEmail`), genera un **código de 6 cifras**, lo guarda en
   `codigosRecuperacion/{email}` con `uid`, `expira` (**15 minutos**) e `intentos: 0`, y
   lo envía por correo. **Si no existe la cuenta responde éxito igualmente sin enviar
   nada** (evita la enumeración de usuarios: el formulario no sirve para averiguar
   qué correos están registrados).
3. **`restablecerContrasenaConCodigo`** — recibe `{email, codigo, nuevaContrasena}`
   (mín. 6 caracteres). Comprueba existencia, caducidad (borra si caducó) y código;
   **máximo 5 intentos** (al quinto fallo borra el código). Si es correcto, cambia la
   contraseña con el **SDK de administrador** (`updateUser`; un cliente no puede cambiar
   contraseñas) y **borra el código** (un solo uso).

Errores devueltos en castellano como JSON `{error: "..."}`; el cliente los muestra tal
cual. Errores inesperados se registran en los logs (Cloud Logging).

### 9.6 Formulario de contacto (`PanelContacto` + `ContactoManager`)
- Requiere **sesión iniciada** (decisión del autor: así cada mensaje llega identificado
  con el correo de quien lo escribe, sin campo "de parte de").
- Antes de enviar renueva el token si hace falta; muestra el error real del servidor.
- Remitente y destinatario: `shadowsteelclash@gmail.com` (antes, el correo personal del autor;
  se cambió el 24/09/2026 actualizando los secretos y una constante).

### 9.7 Correo y secretos
- El envío usa **Gmail SMTP con contraseña de aplicación** (no la contraseña normal;
  requiere verificación en dos pasos en esa cuenta).
- Credenciales como **secretos de Secret Manager**: `CORREO_USUARIO` (cuenta
  remitente) y `CORREO_CLAVE` (contraseña de aplicación), fijados con
  `firebase functions:secrets:set` (el valor se teclea, no se escribe en ningún
  fichero). Destinatario del contacto: constante `CORREO_DESTINO` en el código.
- Cambiar el remitente = actualizar los dos secretos (contraseña de aplicación de la
  nueva cuenta) y redesplegar; cambiar el buzón de contacto = editar la constante y
  redesplegar.

### 9.8 Despliegue y operación
- Herramientas instaladas en el PC del autor (no forman parte del proyecto ni del
  juego): **Node.js 24 LTS** (vía `winget`), **npm**, **firebase-tools 15.30.2**.
- Pasos: `firebase login` (cuenta de Google del proyecto), `firebase use --add
  tekencombat-fb` (queda en `.firebaserc`), secretos, `firebase deploy --only
  functions`.
- **Política de limpieza de artefactos**: imágenes de contenedor de más de 1 día se
  borran solas en Artifact Registry (evita coste de almacenamiento).
- `functions/node_modules` y `functions/.env*` excluidos en `.gitignore`.
- Ni el servidor de juego ni los clientes necesitan Node.js: los clientes solo hacen
  peticiones HTTPS.

---

## 10. Sistema de puntuación y marcas (modo Personalizada)

### 10.1 Fórmula (fijada por el autor)

**Puntuación = (E − A × 2 − 0,8) × P³**

- **E** = número de Warroks enemigos; **A** = Warroks aliados (el caballero no cuenta);
  **P** = nivel de fuerza.
- Interpretación: premia enfrentarse a más enemigos con menos ayuda, y la fuerza pesa
  de forma cúbica.
- Hasta el 11/10/2026 restaba además **S / 600** (S = segundos de partida, 1 punto cada
  10 minutos). Se quitó a petición del autor: el tiempo que se tarda en ganar ya no
  resta, y así la marca que se ve antes de jugar es exactamente la que se consigue.
- Puede ser negativa (p. ej. con más aliados que enemigos).
- Ejemplos: E=1, A=1, P=1 → **−1,80**; E=10, A=0, P=1 → **9,20**;
  E=5, A=1, P=2 → (5 − 2 − 0,8) × 8 = **17,60**.
- Implementación: `PuntuacionCalculator.Calcular(enemigos, aliados, poder)`.

### 10.2 Vista previa en el menú
En la tarjeta "Puntuación" de Personalizada, *Si ganas ahora* se recalcula **en vivo**
al mover los deslizadores.

### 10.3 Detección de victoria y cálculo (`DetectorVictoriaPersonalizada`)
- En `scene1 1`, en el objeto `BattleField`.
- Victoria = **todos los enemigos derrotados**. Hasta el 13/10/2026 hacía falta además
  **al menos un aliado vivo**; desde entonces la decide `FinDePartida` (6.4) y basta con
  que no quede ningún enemigo, aunque el bando del jugador haya caído también. El
  detector ya no comprueba nada por su cuenta: puntúa cuando recibe el evento de
  victoria, así marca, récord y cartel de "Victoria" van siempre juntos.
- Usa los valores **con los que se montó la batalla**.
- Guarda la marca local si mejora y sube la marca a la cuenta si hay sesión.

### 10.4 Tres niveles de marca
1. **Marca personal local** (`MarcaPersonalizada`): una cifra en `PlayerPrefs`
   (`mejorPuntuacionPersonalizada`). El autor descartó expresamente base de datos o
   fichero propio: "básicamente es guardar un número". Funciona sin conexión.
2. **Marca de la cuenta**: `marcas/{uid}.puntuacion` en Firestore; solo sube si mejora
   (lectura previa + escritura).
3. **Marca global**: la mayor `puntuacion` de toda la colección (`runQuery` ordenada
   descendente, límite 1). Requiere sesión para verla.

### 10.5 Sincronización de la marca personal con la cuenta
Objetivo del autor: "de eso va el logueo" — la marca personal debe seguir a la cuenta
entre dispositivos.
- **Al iniciar sesión** (y al recuperar la sesión, y al entrar en la sala de
  Personalizada) se compara la marca local con la de la cuenta y **gana la más alta**:
  si la cuenta tiene más, se copia al dispositivo; si el dispositivo tiene más, se sube
  a la cuenta. Nunca se baja ninguna.
- **Botón "Sincronizar marca"** (hasta octubre de 2026): repetía la comparación a mano.
  Se quitó porque la sincronización ya ocurre sola al entrar en la sala y al cambiar
  la sesión. El **récord de asaltos** se sincroniza igual que la marca.
- **Al cerrar sesión se borra la marca local**, para que quien use después el
  dispositivo sin cuenta no herede la marca de otra persona.
- Casos: jugar **sin sesión** y luego iniciarla → la marca conseguida se sube a la
  cuenta. Ganar **sin internet** → se guarda en local y se sube en la siguiente
  sincronización (al entrar en el menú o iniciar sesión); no hay escucha de "vuelve
  la conexión".

### 10.6 Modo Asaltos (octubre de 2026)
**Idea**: una partida tras otra de dificultad creciente. El asalto *n* tiene una marca
de **alrededor de *n*** (según la fórmula de 10.1).

**Generación de cada asalto** (`ModoAsaltos.Generar`): hasta 600 intentos aleatorios.
En cada uno se sortea la **fuerza** (0,5–4, redondeada a una décima) y los **aliados**, y
se calculan los **enemigos** que hacen falta para llegar a la marca objetivo despejando
la fórmula (E = objetivo / P³ + 2A + 0,8). Se queda con la primera combinación dentro
de un margen de max(0,15; 5 % del objetivo), o con la más cercana. Para que una marca
baja no salga con un montón de Warroks pequeños, entre aliados y enemigos no pasan de
**10 / fuerza** (entre 3 y 10). Siempre juega el caballero. La combinación se pasa a la
escena como si se hubiera elegido en el menú, así que `BattlefieldController` no
necesita saber nada de los asaltos.

**Durante el asalto** (`ControlAsaltos`): marcador-pergamino con el asalto, la fuerza
IA y la marca (6.4). Al ganar: récord de asaltos superados en el dispositivo y en la
cuenta, y flecha para pasar al siguiente asalto (se recarga la misma escena).

**Reiniciar y guardar** (12/10/2026):
- **Reiniciar** (del menú de pausa) vuelve **al asalto 1**, se haya perdido o no.
- **Guardar y salir** guarda por dónde iba. Si el asalto estaba **a medias**, guarda
  también la **batalla tal cual** (`PartidaAsaltoGuardada`, en `PlayerPrefs` como
  JSON): posición, rotación y vida del caballero, de cada aliado y enemigo y de los
  Warroks invocados, y la carga. Al volver, todo queda como estaba (sin repetir la
  animación de entrada de los Warroks ni la celebración de los ya muertos). Si estaba
  **ganado**, guarda el **siguiente** asalto. Si estaba **perdido**, no guarda nada y
  borra lo anterior.
- El guardado es **local** (dispositivo) y **se borra al cerrar sesión**.

**Contra el abandono** (13/10/2026): un jugador que veía que iba a perder cerraba el
juego sin pasar por "Guardar y salir" y, al volver, seguía desde lo que había guardado
antes. Ahora **la partida guardada se gasta al cargarla** (se borra en cuanto empieza
el asalto, después de leerla) y solo se vuelve a guardar, siempre con el estado del
momento: al **ganar** (el asalto siguiente), con **"Guardar y salir"**, o al mandar el
juego a **segundo plano** o **cerrarlo** normalmente (en el móvil, cerrar la app pasa
siempre antes por segundo plano). Al volver de segundo plano se gasta otra vez. Al
**perder**, se borra. Consecuencia asumida: si el juego se cierra de golpe a mitad de
asalto (cuelgue o administrador de tareas), se empieza desde el primero.

**Récord**: número de asaltos seguidos superados, con tres niveles como la marca
(10.4): dispositivo (`RecordAsaltos`), cuenta (campo `asaltos` de `marcas/{uid}`) y
global (el mayor de todos, con el nombre de usuario de quien lo tiene).

```mermaid
stateDiagram-v2
  direction LR
  [*] --> Jugando : ¡Pelear! (lo guardado o el asalto 1)
  Jugando --> Ganado : sin enemigos vivos
  Jugando --> Perdido : sin nadie del bando
  Jugando --> Menu : Guardar y salir (la batalla tal cual)
  Ganado --> Jugando : flecha, asalto n+1
  Ganado --> Menu : Guardar y salir (el asalto n+1)
  Perdido --> Menu : salir (se borra lo guardado)
  Perdido --> Jugando : Reiniciar, asalto 1
  Menu --> Jugando : ¡Pelear!
```
<p align="center"><em>Figura 21. Ciclo de un asalto. La partida guardada se gasta al empezar cada asalto y solo se reescribe al ganar, al salir o al ir a segundo plano.</em></p>

---

## 11. Infraestructura y despliegue del servidor de juego

### 11.1 Servidor de producción

| Aspecto | Valor |
|---|---|
| Proveedor | Oracle Cloud Infrastructure, capa gratuita |
| Región | Canada Southeast (Montreal) |
| SO | Ubuntu Linux |
| Memoria | 1 GB (952 MB útiles) + **2 GB de swap** (`/swapfile`, en `/etc/fstab`) |
| Servicio | `tekencombat.service` (systemd), `Restart=always` |
| Ejecución | `TekenCombat2.x86_64 -batchmode -nographics -port 7777` |
| Registro | `~/tekencombat/server.log` (se vacía en cada despliegue) |
| Consumo en reposo | ≈ 1,5 % de CPU |
| Acceso | SSH con clave (script `conectServer.ps1`; en PowerShell requiere política de ejecución `RemoteSigned`) |

- Sin swap, la VM llegó a **bloquearse durante un despliegue** (copiando 35 MB con el
  proceso ocupando 250 MB). Solución: 2 GB de swap y parar el servicio antes de copiar.

### 11.2 Red y cortafuegos
- **Dos cortafuegos**: la **Security List** de la red virtual de Oracle y **iptables**
  dentro de la VM. Ambos abren **7777/TCP**. La regla de iptables se persiste con
  `netfilter-persistent` (`/etc/iptables/rules.v4`). Que la consola permitiera el
  puerto pero iptables no, provocó que nadie conectara (reto 2).

### 11.3 Integración y despliegue continuos (GitHub Actions)
Workflow **"Deploy Linux Server Build"** (`.github/workflows/main.yml`). Se dispara con
**push a `main` que cambie `builds/**`**, o manualmente (`workflow_dispatch`). Pasos:
1. Checkout.
2. **Parar el servicio** por SSH (libera memoria y evita sobrescribir un proceso vivo).
3. **SCP** del contenido de `builds/` a la VM (excluye `.log` y `.pdb`).
4. `chmod +x`, vaciar el log, `systemctl daemon-reload` y `restart`, y mostrar estado.

Credenciales (IP, usuario, clave SSH) como **secretos del repositorio**. Acciones
usadas: `appleboy/ssh-action` y `appleboy/scp-action`.

Evolución: los primeros intentos (mayo–junio 2025) **compilaban Unity dentro de
GitHub Actions** con una licencia activada en el runner (decenas de iteraciones); el
primer servidor era **Windows** con un script de despliegue en PowerShell
(`deploy.ps1`, junio–julio 2025). En **septiembre de 2025** se simplificó: build en
local, servidor **Linux** con systemd y pipeline que solo copia y reinicia. En **abril
de 2026** el despliegue pasó a dispararse solo con cambios en `builds/`.

### 11.4 Generación de builds
- **Servidor**: Linux x86-64 headless; se deja en `builds/` (versionada a propósito:
  es la fuente del despliegue y deja constancia de qué versión corre). Puede llevar
  todas las escenas de Build Settings porque `ServerBootstrap` salta a `scene1 2`.
  Menú de editor *Build → Server Build*. El SCP no borra ficheros viejos de la VM.
- **Cliente Android**: APK ARM64 con todas las escenas, firmado de momento con la
  **clave de depuración**. Google Play exigirá clave propia y formato **AAB**.
- **Regla de compatibilidad**: Mirror identifica cada Command/ClientRpc por un **hash
  de su firma**. Si cambia cualquier Command, ClientRpc, SyncVar o componente de red de
  un prefab, **cliente y servidor se regeneran a la vez** y hay que esperar a que acabe
  el despliegue antes de conectar; si no, aparece `Found no receiver for incoming
  ClientRpc` (pasó el 18/09/2026 con `RpcUpdateEnemyList`, hash 5553).
- Los cambios de Firebase (septiembre 2026) **no requieren** redesplegar el servidor.
- Octubre de 2026: la **SyncList de Warroks** y el **nombre de usuario** cambiaron el
  código de red, así que cliente y servidor se regeneraron a la vez (builds del
  servidor del 08, 09, 10 y 11/10, desplegados por CI/CD). El trabajo del 12–18/10 no
  toca nada de red: **solo hay que regenerar los clientes** (Android y PC).

### 11.5 Control de versiones
- GitHub, rama única `main` (más la rama `memoria` para este documento).
- `.gitignore`: Library, Temp, Obj, Logs, UserSettings, proyectos de IDE, APK/AAB,
  datos de depuración de Burst, `functions/node_modules`, config local de herramientas.
  `builds/` sí se versiona. `.gitattributes` normaliza finales de línea (LF, feb. 2026).
- El historial ocupa ≈ 1,1 GB por los builds versionados.

---

## 12. Proceso y metodología de desarrollo

- **Desarrollador único**, desarrollo **iterativo por bloques** (ver 18), con listas de
  correcciones que el autor prueba en el editor y en móvil y devuelve con capturas.
- **Pruebas**: manuales, en el editor de Unity, en móvil Android (APK) y con **varios
  clientes simultáneos** contra el servidor de producción. Sin tests automatizados.
- **Diagnóstico en producción**: SSH a la VM, `systemctl status`, `server.log`,
  `iptables -L`; para Firebase, logs de Cloud Logging y lectura directa de Firestore.
- **Validación sin abrir Unity**: el código se compila con el compilador `csc` que trae
  Unity 6 contra sus DLL (útil cuando el editor está ocupado).
- **Herramientas de editor propias** para construir la interfaz de forma reproducible
  (6.6) y para generar builds.
- **Maquetas antes de implementar** (octubre 2026): los elementos visuales nuevos
  (pergaminos, HUD en PC y en móvil, menú de pausa, comparación de fuentes y de
  engranajes) se montaron primero como imágenes en Python con las medidas exactas del
  código, para decidir el diseño antes de tocar Unity (figuras de 6.7).
- **Prueba en móvil sin build**: *Device Simulator* de Unity, que reproduce la
  resolución, la densidad de pantalla y la zona segura de cada modelo.
- **Diagnóstico antes de corregir**: ante un fallo, se localiza la causa en el código
  (y se le explica al autor) antes de cambiar nada; los cambios grandes se planifican
  y el autor aprueba el plan antes de implementarlo.
- **Asistente de IA**: en septiembre de 2026 se usó un asistente de programación
  (Claude) como herramienta (co-autoría en los commits). [Preguntar al autor cómo
  declararlo.]
- **Lección recurrente** del flujo "script de editor + escena": si se añade un campo
  serializado a un script, la escena guardada no lo tiene conectado hasta volver a
  ejecutar el comando de editor → `NullReferenceException`. Se mitigó con estados
  iniciales seguros y comprobaciones de nulos donde el riesgo era real (retos 25–26).

---

## 13. Retos técnicos resueltos

### 13.1 Consolidación del modo online (hasta 19/09/2026)

| # | Problema | Causa | Solución |
|---|---|---|---|
| 1 | El servidor arrancaba como cliente y nadie conectaba | El rol dependía de una casilla de la escena | Detección automática del modo sin interfaz |
| 2 | Los clientes no conectaban tras reiniciar la VM | Dos cortafuegos; iptables sin regla para 7777 | Regla añadida y persistida (`netfilter-persistent`) |
| 3 | La VM se bloqueaba en los despliegues | 1 GB sin swap con el servidor en marcha durante la copia | 2 GB de swap y parar el servicio antes de copiar |
| 4 | El servidor consumía un núcleo entero vacío | Bucle headless sin límite de fps | Límite de 30 fps: del 103 % al 1,5 % de CPU |
| 5 | `Found no receiver for incoming ClientRpc` | Cliente y servidor con distinto código de red | Regeneración conjunta de ambos builds |
| 6 | La vida divergía entre pantallas | Todas las máquinas aplicaban el daño; dos sistemas de sincronización paralelos | Autoridad única sobre la vida y un solo sistema por eventos |
| 7 | Muertos con la barra llena en otras pantallas | El valor negativo del golpe final se confundía con "sin dato" | Vida saturada en 0 al restar y al enviar |
| 8 | Personajes que no morían para quien entraba tarde | El valor replicado llegaba antes de la inicialización | Inicialización anticipada y reaplicación del último valor |
| 9 | La muerte se repetía en otros clientes | Reenvío del trigger de muerte al acabar la animación | Eliminado el reenvío |
| 10 | Un Warrok sin rivales celebraba la victoria | Con la lista vacía, "todos derrotados" era cierto | Victoria solo si había al menos un enemigo |
| 11 | Reacciones y muertes invisibles para los demás | Mirror no replica triggers | `NetworkAnimator.SetTrigger` |
| 12 | Warroks con animaciones distintas en cada pantalla | Ataque sorteado cada fotograma; NetworkAnimator no envía cambios de estado | Sorteo al volver a reposo y envío explícito del estado |
| 13 | Tirones y desfase en Warroks remotos | Root motion y física movían el objeto a la vez que la red | Desactivados en copias remotas |
| 14 | Jugadores que cambiaban de equipo a mitad de partida | Equipos recalculados por posición en una lista ordenada por nombre | Equipo fijo asignado por el servidor al entrar |
| 15 | Barras con color equivocado o visibles sin rival | Tres sistemas distintos escribían las listas de enemigos | Una única reconstrucción local a partir del equipo |
| 16 | Barras de vida que no miraban a la cámara | El script buscaba un componente inexistente | Orientación a la cámara local cada fotograma |
| 17 | Al salir, el personaje seguía en la partida | Salir cambiaba de escena sin desconectar | Desconexión antes del cambio de escena |
| 18 | No se podía volver a entrar tras salir | Marca de un solo uso en un objeto persistente | Decisión basada en el estado real de la red |
| 19 | La interfaz no se adaptaba a la resolución del móvil | Paneles con tamaño de píxel constante | Escalado con la pantalla y resolución de referencia |
| 20 | En espectador la cámara se quedaba en un Warrok muerto | No había relevo | Relevo automático al siguiente aliado vivo |

### 13.2 Pulido, servicios en la nube y puntuación (20–24/09/2026)

| # | Problema | Causa | Solución |
|---|---|---|---|
| 21 | Cadáveres "flotando" al morir en zonas altas | La altura del cadáver se fijaba a 0,4 absoluto (solo válido en suelo llano a y=0) | Raycast hacia abajo para encontrar el suelo real bajo el cadáver |
| 22 | La sala de Contacto se dibujaba encima de Opciones | Se clonó la sala de Opciones en la misma posición del mundo; su cámara veía las dos | Colocar la sala nueva a continuación de la última |
| 23 | Campos de texto invisibles y enlace "vertical" letra a letra | Hijos de un layout sin ancho propio quedaban a 0 | Campos flexibles con ancho mínimo; tarjeta más ancha y menos alta |
| 24 | La partida personalizada ignoraba los ajustes elegidos | El botón de jugar llamaba a `SceneChanger.ChangeScene` en vez de `SaveData.SaveAndChangeScene`: se cargaba con valores por defecto | Recablear el clic a `SaveData` |
| 25 | El interruptor "Jugar con caballero" no respondía | La marca de la casilla tenía un componente Button que absorbía el clic | Quitar el Button y el Raycast Target de la marca |
| 26 | `NullReferenceException` al abrir Opciones/Personalizada; paneles amontonados | Campos nuevos del script sin conectar en la escena guardada; el error cortaba `OnEnable` antes de ajustar la visibilidad | Reejecutar la herramienta de editor; estado inicial seguro; comprobación de nulos |
| 27 | Login: "No se pudo conectar" | El proveedor correo/contraseña no estaba realmente activado (`PASSWORD_LOGIN_DISABLED`), oculto por el mensaje genérico | Registrar en consola los errores no reconocidos; activar el proveedor |
| 28 | "Conectado como" sin correo al reabrir la app | La respuesta de refresco del token no trae el correo y el código reutilizaba un valor vacío | Guardar el correo en el dispositivo junto al refresh token |
| 29 | Contacto daba 401 "Sesión no válida" | El idToken caduca a la hora y la app nunca lo renovaba | Renovación automática antes de cada llamada autenticada |
| 30 | El código de recuperación no llegaba y Contacto fallaba tras actualizar dependencias | `firebase-admin` 14 eliminó `admin.auth()`/`admin.firestore()`; un `catch` genérico disfrazaba el `TypeError` de "sesión no válida" o "no existe la cuenta" | Migrar a la API modular (`getAuth`, `getFirestore`) y registrar los errores inesperados; diagnosticado con Cloud Logging |
| 31 | El despliegue de funciones fallaba con "Timeout after 10000" | Versión antigua de `firebase-functions` con la CLI nueva en Windows | Actualizar dependencias (`firebase-functions` 7, Node 22) y desplegar en modo detallado |
| 32 | No se podía pasar a plan Blaze (7 cuentas de facturación "cerradas") | El banco rechazaba el cargo de verificación de la tarjeta | Autorizar el cargo desde la app del banco |
| 33 | La CLI no veía el proyecto | Sesión iniciada con otra cuenta de Google; el listado además estaba en caché | Reiniciar sesión con la cuenta correcta y seleccionar el proyecto por ID |
| 34 | Botón "Sincronizar marca" ausente | La herramienta no tocaba la tarjeta de puntuación si ya existía | Añadir solo lo que falta a la tarjeta existente |

### 13.3 Jugabilidad, modo Asaltos y estética medieval (5–18/10/2026)

| # | Problema | Causa | Solución |
|---|---|---|---|
| 35 | El joystick respondía distinto según dónde se tocara el pomo | Se medía la dirección contra el pomo, que se mueve con el dedo | Medir siempre contra la base; joystick flotante |
| 36 | El caballero agachado era empujado o levantado por Warroks grandes | Su Rigidbody seguía libre al agacharse | `AnclajeAgachado` congela posición y rotación (por el parámetro del Animator, para que valga en el servidor) |
| 37 | Un Warrok se quedaba de pie encima de otro personaje tras su ataque en salto | No puede inclinarse ni empujar: quedaba apoyado en la cápsula del otro | `SinSubirseEncima` lo desliza hacia fuera hasta que pisa el suelo |
| 38 | El cadáver del caballero seguía moviéndose con el stick (y en online, corriendo en el servidor) | Solo se dejaba de leer el mando al apagarse el animator al final de la muerte | Al morir se apagan movimiento y giro una vez |
| 39 | Curación doble en cada celebración | Las dos capas del Animator reproducen el clip y sus eventos llegan dos veces | Se ignora el evento repetido en poco tiempo |
| 40 | Curación ilimitada saliendo y entrando en un asalto guardado | Al cargar, los enemigos muertos se veían vivos un instante y se celebraban otra vez | Los ya muertos cuentan como derrotados sin celebración |
| 41 | Un caballero enemigo muerto aparecía de pie e inmóvil a quien entraba tarde online | El estado de muerte se buscaba disparando el trigger, que en el caballero (dos capas, varias muertes según la orientación) llevaba a un estado de pie | Ir al estado de muerte **por nombre**, con la capa superior a peso 0, y poner su último fotograma |
| 42 | La barra de vida del propio caballero salía torcida en el modo Clásico | El billboard giraba la barra, pero el Canvas tiene escala negativa y una rotación propia en esa escena | Orientar el Canvas con una media vuelta de compensación |
| 43 | Al volver tras perder un asalto con "Guardar y salir", el caballero aparecía inmóvil con la partida acabada | Se guardaba también la partida perdida | Con el asalto perdido no se guarda y se borra lo anterior |
| 44 | Se podía abandonar un asalto a punto de perderlo y seguir desde lo guardado | La partida guardada seguía en el dispositivo mientras se jugaba | El guardado **se gasta al cargarlo**; solo se reescribe con el estado actual (10.6) |
| 45 | Los Warroks pequeños no atacaban nunca a los grandes | Distancia de ataque entre centros proporcional al tamaño del atacante: los cuerpos chocaban antes | Distancia "como iguales" en la IA, el daño y la carga (5.4) |
| 46 | El cadáver del caballero se quedaba en el aire encima de un montón de Warroks (figura 22) | Sus colisionadores están en los huesos y no se apagaban; el rayo que busca el suelo chocaba con ellos o con los Warroks | Apagar todos los colisionadores del cuerpo y buscar el suelo ignorando personajes |
| 47 | Al volver a un asalto con el caballero muerto, los enemigos celebraban en bucle, sin barra, y no atacaban al Warrok aliado | Con el caballero muerto no se ejecutaba el reparto de enemigos: los Warroks restaurados no estaban en sus listas | Repartir enemigos (y poder invocar) aunque el caballero esté muerto |
| 48 | No se ganaba si el último aliado moría a la vez que el último enemigo | La victoria exigía un aliado vivo, y los Warroks invocados ni contaban | Victoria = ningún enemigo vivo; derrota con 1,5 s de margen |
| 49 | "Aplicar retoques de menús" dejaba sin sonido ni pergamino al menú de pausa | El comando borraba y recreaba `MenuPausa`, perdiendo campos añadidos después | Conservar el componente y reenlazar solo lo que crea |
| 50 | El menú de pausa salía roto solo en el multijugador | La escena online guardaba overrides antiguos (tamaño y anclas a 0) del antiguo layout en columna, que pisaban el prefab | Quitar esos overrides de la escena |
| 51 | El título "MENÚ" salía con un cuadrado | La fuente gótica no tiene tildes | "MENU" cuando la fuente no tiene la letra |
| 52 | Las letras pequeñas del HUD eran ilegibles en el móvil | El lienzo del HUD va en píxeles fijos y un móvil tiene unas 4 veces más píxeles por centímetro | Escalar los pergaminos según la densidad de pantalla (6.4) |
| 53 | Los carteles de volver no se veían y volvían a su sitio al moverlos a mano | Un componente los pegaba al borde usando el aspecto de una cámara inactiva | Quitarlo y centrar los carteles en su sitio original |
| 54 | La barra del cartel de volver asomaba en el menú de al lado | Las salas están una junto a otra en el mundo 3D y la barra medía 1.500 unidades | Calcular su largo con las cámaras de cada sala (hasta 20:9) y rematarla en punta |
| 55 | Los carteles salían con un tinte verde | El color normal del botón estaba en verde lima, heredado de la flecha naranja anterior | Color normal blanco |
| 56 | El engranaje de hierro se perdía sobre fondos recargados | Gris medio del mismo tono que el escenario, contorno fino, grano fino que en pequeño parecía suciedad | Halo oscuro, contorno grueso, filo pulido, más contraste y textura al doble (figura 16) |
| 57 | "Victoria" / "Derrota" ilegibles con la fuente gótica | La "r" gótica parece una "c" | Fuente Almendra (figura 18) |

<p align="center"><img src="memoria/img/fig22_cadaver_en_el_aire.jpg" alt="Captura del reto 46 en un móvil"></p>
<p align="center"><em>Figura 22. Reto 46, antes del arreglo (captura del autor en un móvil): el cadáver del caballero queda tumbado sobre un montón de Warroks pequeños. Arriba, el pergamino de Derrota y el contador de ejércitos.</em></p>

---

## 14. Decisiones de diseño

1. **Una única arena online** en vez de un **gestor de partidas** (salas con
   identificador, 4 jugadores, espera de 30 s, bots para rellenar, instancia aditiva de
   escena por sala). Se diseñó e implementó parcialmente y **se revirtió** (sept. 2026):
   multiplicaba la complejidad sin valor proporcional a la escala del proyecto.
2. **Autoridad de cliente** sobre los personajes (8.1).
3. **Replicar lo que ya funciona**: el Warrok reutiliza el patrón del caballero
   (NetworkAnimator + booleanos) y solo se amplía donde es imprescindible.
4. **Replicar lo mínimo y derivar el resto**: solo viaja el equipo de cada jugador;
   listas de enemigos y colores se derivan en cada cliente (una fuente de verdad).
5. **Compilación local y servidor Linux** en vez de compilar en CI y servidor Windows.
6. **Despliegue a partir del repositorio** (build versionado en `builds/`).
7. **Marcas locales en `PlayerPrefs`** (no base de datos ni fichero propio).
8. **Firebase por REST, sin SDK nativo** (9.1).
9. **Recuperación de contraseña con código de 6 cifras propio**, no con el enlace
   estándar de Firebase: el autor quería introducir el código dentro del juego. Se
   implementó primero el enlace (`accounts:sendOobCode`), el autor lo rechazó y se
   rehízo con Cloud Functions + Firestore. Medidas: caducidad 15 min, 5 intentos, un
   solo uso, sin enumeración de usuarios.
10. **Ver la marca global y escribir en Contacto exige cuenta** (decisión de producto).
11. **La marca personal sigue a la cuenta** y se borra del dispositivo al cerrar sesión.
12. **Inicio de sesión con Google: descartado.** En Android exige el SDK nativo de
    Google Sign-In, la huella SHA-1 del keystore, `google-services.json` y fijar antes
    el identificador definitivo de la app (aún es el de la plantilla). La vía sin SDK
    (OAuth por navegador + deep link) es frágil. El autor decidió no hacerlo por la
    complejidad.
13. **Build para iPhone: aparcado.** iOS exige firma de Apple; compilar requiere macOS
    + Xcode (Unity en Windows solo genera el proyecto Xcode). Sin Mac, las opciones son
    alquilar un Mac en la nube (MacinCloud, MacStadium; ejecutar macOS en PC con Windows
    viola la licencia de Apple) y una cuenta de desarrollador (99 $/año) o sideloading
    con Apple ID gratuito (AltStore) con firma que caduca a los 7 días. Lo favorable: al
    no usar SDKs nativos, el código es portable a iOS.
14. **Correo por Gmail SMTP** (simple) en vez de un servicio transaccional (SendGrid,
    Mailgun, SES…) con dominio propio: suficiente para el alcance; ver limitaciones.
15. **Interfaz generada por herramienta de editor** (6.6) para que sea reproducible.
16. **Modo Asaltos dentro de Personalizada** (no como cuarto modo): reutiliza la
    escena, la generación de la batalla y la fórmula de puntuación; la combinación de
    cada asalto se pasa como si se hubiera elegido en el menú.
17. **Dificultad por marca**: el asalto *n* apunta a una marca de alrededor de *n*, con
    combinaciones aleatorias; así la progresión es continua y cada asalto es distinto.
18. **El guardado de los asaltos se gasta al cargarlo** (como en los *roguelike*):
    impide abandonar para no perder, a cambio de perder la partida si el juego se
    cierra de golpe. Se guarda siempre el estado del momento al ganar, al salir y al
    ir a segundo plano.
19. **Arte propio generado por código** (6.7) en vez de imágenes de terceros: sin
    problemas de licencias, coherente en estilo y fácil de rehacer a cualquier tamaño.
20. **Fuente Almendra (OFL)** para los pergaminos: la gótica del proyecto era
    ilegible para palabras sueltas; se eligió comparando siete fuentes sobre el
    propio pergamino.
21. **Escalar solo los elementos nuevos en móvil**, no todo el HUD: el resto del HUD
    ya estaba probado así por el autor y cambiar el escalado del lienzo habría movido
    todos los botones.
22. **Distancia "como iguales"** en vez de medir con los colisionadores reales: una
    sola fórmula, válida también en online, que entre personajes del mismo tamaño no
    cambia nada (el equilibrio del modo Clásico se mantiene).
23. **Victoria sin aliados vivos**: lo que cuenta es que no quede ningún enemigo.
24. **Invocar con el caballero muerto solo viendo a un aliado vivo**: sin nadie del
    bando en pie la partida ya está perdida.

---

## 15. Estado actual y métricas (18/10/2026)

| Métrica | Valor |
|---|---|
| Versión del juego | 0.3.0 |
| Último commit | `b5a5ea6` · 18/10/2026 |
| Historial | 183 commits (mayo 2025 – octubre 2026) |
| Código propio C# | 76 ficheros, 11.785 líneas (8.454 de juego + 3.331 de editor) |
| Código Cloud Functions | 1 fichero JS, 199 líneas, 3 funciones |
| Generadores de arte | 3 scripts de Python, 888 líneas; 20 imágenes generadas |
| Escenas en uso | 5 (inicio, menú y tres modos) |
| Personajes | 2 (caballero y Warrok) |
| Modos de juego | 3 jugables, más la variante Asaltos |
| Conexiones simultáneas | hasta 20 |
| Servidor de juego | en producción, despliegue automático, ≈1,5 % CPU en reposo |
| Backend Firebase | en producción (Auth, Firestore, 3 Cloud Functions) |
| APK | ≈136 MB |

Verificado:
- Tres modos jugables; sincronización online validada con varios clientes.
- Login y registro funcionando (probado por el autor).
- Las tres funciones desplegadas y probadas desde el servidor: el código de
  recuperación se genera, se guarda y se envía; Contacto rechaza tokens inválidos por
  el motivo correcto.
- Rediseño de menús aplicado (capturas del autor).
- Octubre: modo Asaltos, carga del Warrok, curación, nombres de usuario, carteles de
  madera, cadáver del caballero para quien entra tarde, menú de pausa del online y
  pergamino de fin de partida probados por el autor (capturas). El código del 12–18/10
  compila; parte de lo último (alcance según el tamaño, giro en espadazos, pergamino
  del menú, cadáveres en el aire, invocar viendo a un aliado) **[pendiente de
  confirmar en el juego por el autor]**.

[Pendiente de confirmar por el autor]: recepción del correo de recuperación y de
contacto con el remitente nuevo en el juego.

---

## 16. Limitaciones conocidas y deuda técnica

| Aspecto | Descripción | Tipo |
|---|---|---|
| Autoridad de cliente | Un cliente modificado podría falsear vida o daño de sus personajes | Asumida |
| Marca global falseable | Es el cliente quien envía la puntuación a Firestore | Asumida |
| Latencia | Personajes ajenos con unos milisegundos de retraso; la IA apunta a la posición interpolada | Asumida |
| Controlador de batalla en online | `scene1 2` incluye el controlador offline, que lee la última configuración personalizada: pueden aparecer Warroks locales inertes | Mejora |
| Sentido de sincronización | Caballero (servidor → clientes) y Warrok (cliente → servidor) en sentidos opuestos | Mejora |
| Transporte | No asignado explícitamente en el NetworkManager (Mirror toma Telepathy del mismo objeto) | Mejora |
| IP cableada | 170.9.41.25 fija en el NetworkManager (reservarla o usar dominio) | Mejora |
| Sin handshake de versión | Un cliente desactualizado se queda enganchado sin explicación | Pendiente |
| Entrega de correo | Desde un Gmail personal, Outlook/Hotmail puede mandar los correos a spam o descartarlos | Asumida |
| Sincronización offline | La marca conseguida sin red se sube en la siguiente sincronización, no al volver la conexión | Asumida |
| Elementos heredados | `Scene_Loading`, panel del antiguo menú multijugador, KnightController2, KnightManager, ActivateClient, `mutant.controller`, escenas de prueba | Limpieza |
| Script de build Android | BuildAndroidClient desactualizado | Limpieza |
| Tamaño del repositorio | ≈1,1 GB por los builds versionados | Asumida |
| Identidad de la app | Identificador de la plantilla de Unity (`com.UnityTechnologies.com.unity.template.urpblank`) y firma de depuración | Pendiente |
| Sin tests automatizados | Todas las pruebas son manuales | Asumida |
| Asaltos y cierres bruscos | Si el juego se cierra de golpe a mitad de asalto se vuelve al primero (precio del sistema contra el abandono) | Asumida |
| Guardado de asaltos local | La partida a medias no viaja con la cuenta (solo el récord) | Asumida |
| HUD en píxeles fijos | Solo los pergaminos y la flecha se escalan en móvil; el resto del HUD conserva su tamaño en píxeles | Mejora |
| Clientes sin regenerar | Lo hecho del 12–18/10/2026 está en el repositorio (`b5a5ea6`), pero falta generar y distribuir las builds de Android y PC | Pendiente |

---

## 17. Trabajo futuro

### 17.1 Publicación en Google Play (siguiente objetivo)
- Keystore propia; identificador de app definitivo; formato **AAB**; nivel de API de
  destino exigido; probablemente actualizar Unity a la última 6000.0.x (páginas de
  16 KB).
- Ficha: descripción, capturas, icono adaptativo, gráfico promocional y **política de
  privacidad** (ahora hay cuentas y correos: es obligatoria).
- Consola: clasificación de contenido, formulario de seguridad de los datos.
- Cuenta personal (25 $, requisito de 12 testers durante 14 días) o de organización
  (Montero SL, con D-U-N-S, sin ese requisito).
- Al regenerar el identificador, revisar `companyName` (MonteroGames).

### 17.2 Otras mejoras
- **Handshake de versión** cliente/servidor (enviar `Application.version` al conectar;
  rechazar y pedir actualizar con enlace a la tienda).
- Servicio de correo transaccional con dominio propio (SPF/DKIM/DMARC).
- Reintento automático de la subida de marca al recuperar la conexión.
- Inicio de sesión con Google; build para iOS (ver 14).
- Servidor autoritativo o validación de puntuaciones en servidor.
- Limpieza de elementos heredados.
- Regenerar los clientes (Android y PC) con el trabajo del 12–18 de octubre, ya
  commiteado (el servidor no necesita redespliegue).
- Escalar todo el HUD según la densidad de pantalla en móvil.
- Guardar la partida de asaltos en la cuenta (Firestore), no solo en el dispositivo.

---

## 18. Historial de desarrollo

### 18.1 Commits por mes

| Mes | Commits | Mes | Commits |
|---|---|---|---|
| may 2025 | 10 | nov 2025 | 5 |
| jun 2025 | 93 | dic 2025 – ene 2026 | 0 |
| jul 2025 | 2 | feb 2026 | 6 |
| ago 2025 | 0 | mar 2026 | 0 |
| sep 2025 | 20 | abr 2026 | 13 |
| oct 2025 | 5 | may – ago 2026 | 0 |
| | | sep 2026 | 20 |
| | | oct 2026 | 9 (hasta el 18/10) |

Total 183. El pico de junio de 2025 corresponde a la puesta a punto del pipeline de
despliegue (decenas de iteraciones cortas, "Nuevo intento N" / "otro intento").

### 18.2 Hitos

| Periodo | Hitos |
|---|---|
| Antes de mayo 2025 | Desarrollo inicial del juego (escenas, personajes, combate) antes de subirlo a GitHub [el autor puede detallar esta fase] |
| Mayo 2025 | Subida del proyecto al repositorio. Primeros intentos de compilar en GitHub Actions con licencia de Unity |
| Junio – julio 2025 | Pipeline de despliegue; primer servidor dedicado Windows con `deploy.ps1` |
| Septiembre 2025 | Limpieza del proyecto y migración a servidor Linux; build local + CI/CD |
| Octubre 2025 | Primeras versiones del cliente móvil Android |
| Oct. – nov. 2025 | Primeras correcciones de la vida en online; iconos en botones táctiles; pipeline más ligero |
| Febrero 2026 | Normalización de finales de línea; primera versión de los Warroks online |
| Abril 2026 | Build de servidor con `ServerBootstrap`; despliegue solo con cambios en `builds/`; sincronización de enemigos y ataques de Warroks |
| 6–19 sept. 2026 | Gestor de partidas evaluado y revertido; detección automática del rol y límite de CPU; consolidación online (vida, triggers, equipos, muertes, animaciones); reinicio aleatorio del Warrok; esquiva al saltar hacia atrás. Documentación técnica v1.0 (19/09) |
| 19–20 sept. 2026 | Pantalla de inicio (logo, vídeo, escudo); instrucciones por pestañas; opciones de música/efectos; menú de pausa; cámara espectador en los 3 modos; barras de vida afinadas |
| 20–21 sept. 2026 | Arreglo de cadáveres flotantes; sistema de puntuación; login (código); contacto (código); contador de ejércitos |
| 21–23 sept. 2026 | Rediseño de todos los menús; arreglos de la partida personalizada; proyecto Firebase creado; login funcionando; recuperación de contraseña con código; marca personal sincronizada con la cuenta |
| 23–24 sept. 2026 | Plan Blaze; despliegue de las Cloud Functions; renovación de token; migración a `firebase-admin` 14; correo del proyecto `shadowsteelclash@gmail.com` |
| 4 oct. 2026 | Rama `memoria` con este documento |
| 5–8 oct. 2026 | Commit del trabajo de septiembre (Firebase, marcas, contacto); joystick flotante, marcha atrás, agachado anclado, Warroks que no se suben encima |
| 9–10 oct. 2026 | Caballero muerto sin control; giro con escudo; carga para invocar varios Warroks (SyncList en red); curación al celebrar |
| 11 oct. 2026 | Modo Asaltos con récords; nombres de usuario (registro, rankings y online); cámara que se abre con la fuerza; fórmula de puntuación sin tiempo |
| 12 oct. 2026 | Asaltos: reiniciar al primero, "Guardar y salir" con la batalla tal cual, borrado al cerrar sesión; carga a 500; carteles de madera en los menús (flechas, tablones, cartel colgante, cadenas y viento) |
| 13–15 oct. 2026 | Cadáver del caballero para quien entra tarde; barras del Clásico; victoria sin aliados vivos; fin de partida con pergamino; HUD medieval (engranaje de hierro, menú de pausa con carteles, fuente Almendra, marcador y flecha de los asaltos); escalado en móvil; guardado de asaltos contra el abandono; menú de pausa del online arreglado |
| 16–18 oct. 2026 | Invocar con el caballero muerto (solo viendo a un aliado); pergamino de información en el menú; giro bloqueado en los espadazos; alcance según el tamaño; enemigos que ya no se quedan celebrando; cadáveres que no quedan en el aire. Commit del trabajo del 12–18/10 (`b5a5ea6`); memoria actualizada con figuras |

---

## 19. Glosario

| Término | Definición |
|---|---|
| Animation Event | Llamada a una función desde un fotograma concreto de una animación |
| Asalto | Cada batalla del modo Asaltos; el asalto *n* tiene una marca de alrededor de *n* |
| Carga (del Warrok) | Puntos que se rellenan con el daño hecho por el caballero; llena, permite invocar un Warrok |
| Autoridad | Máquina que decide el valor de un dato; las demás lo reproducen |
| Billboard | Elemento gráfico que siempre mira a la cámara |
| CI/CD | Integración y despliegue continuos |
| ClientRpc | Llamada remota de Mirror del servidor a los clientes |
| Cloud Function | Función que se ejecuta en servidores de Google bajo demanda (sin servidor propio) |
| Command | Llamada remota de Mirror de un cliente al servidor |
| Firestore | Base de datos documental NoSQL de Firebase |
| Headless | Ejecución sin interfaz gráfica |
| idToken / refreshToken | Token de sesión de Firebase (caduca en 1 h) / token de larga duración para obtener idTokens nuevos |
| Interpolación | Reproducción suave del movimiento remoto a partir de muestras |
| Nueve partes (9-slice) | Imagen cortada en una cuadrícula de 3 × 3 para estirarla sin deformar bordes ni esquinas |
| OFL | SIL Open Font License, licencia libre de tipografías |
| Ppp (dpi) | Puntos por pulgada: densidad de la pantalla |
| Ruido de Perlin | Ruido continuo y suave, usado para el viento de los carteles y para texturas |
| Mirror | Librería de red de código abierto para Unity |
| NetworkAnimator | Componente de Mirror que replica parámetros y triggers del animator |
| NetworkTransformHybrid | Componente de Mirror que replica posición y rotación |
| PlayerPrefs | Almacén clave–valor persistente de Unity |
| Plan Blaze | Plan de pago por uso de Firebase (incluye la capa gratuita) |
| Prefab | Plantilla reutilizable de objeto de Unity |
| REST | Estilo de API sobre HTTP |
| Root motion | Desplazamiento dictado por la propia animación |
| Secret Manager | Almacén de credenciales de Google Cloud |
| Supersampling | Dibujar a mayor resolución y reducir, para suavizar los bordes |
| SyncList | Lista que el servidor de Mirror replica a los clientes |
| SyncVar | Variable que el servidor de Mirror replica a los clientes |
| Trigger (animator) | Parámetro que se activa una vez y se consume en una transición |
| URP | Universal Render Pipeline |

---

## 20. Anexo: ficheros clave para consultar

- Documentación técnica previa: `docs/ShadowSteelClash_Documentacion_Tecnica.pdf`
- Workflow CI/CD: `.github/workflows/main.yml`
- Cloud Functions: `Teken_combat2/functions/index.js`, `functions/README.md`,
  `firebase.json`, `.firebaserc`
- Escenas: `Teken_combat2/Assets/Scenes/` y `Teken_combat2/Assets/Menu/OutdoorsScene.unity`
- Scripts: `Teken_combat2/Assets/Scripts/`, `Teken_combat2/Assets/Menu/Scripts/`,
  `Teken_combat2/Assets/Editor/`
- Prefabs: `Teken_combat2/Assets/Prefabs/` (Knight, Warrok, Buttons)
- Arte generado y sus generadores: `Teken_combat2/Assets/Menu/Carteles/` y
  `herramientas/` (`carteles.py`, `pergamino.py`, `hud_medieval.py`)
- Fuente de los pergaminos y su licencia: `Teken_combat2/Assets/Menu/Fuentes/`
- Figuras de este documento: `memoria/img/` (rama `memoria`); traspaso para seguir la memoria en otro equipo: `memoria/TRASPASO.md`
- Build del servidor: `builds/` · APK: `apk/teken_combat2.apk` (no versionado)
