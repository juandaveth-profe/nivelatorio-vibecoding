---
ciclo: videos
titulo: "Estudio de caso: Kimchi en casa"
serie: Editar videos con IA
title: "Editar videos con IA · Estudio de caso · Kimchi en casa"
---

[Inicio](../../) · **Editar videos con IA · Estudio de caso**

# Estudio de caso: Kimchi en casa

Dos Reels hechos con las mismas tomas de cocina y editados con Claude, sin tocar un editor de video.
El **Reel 1** es la versión básica y el **Reel 2**, la personalizada. Aquí están los números reales:
cuánto material había, qué herramientas se usaron, cuánto tiempo tomó y cuántos tokens se gastaron.

Si quieres hacer el tuyo, sigue la guía [Edita videos con Claude](../01/).

## Contenido

1. [El punto de partida](#partida)
2. [Los dos videos](#videos)
3. [Herramientas](#herramientas)
4. [Tiempo](#tiempo)
5. [Tokens](#tokens)
6. [Aprendizajes](#aprendizajes)
7. [El taller frente a este caso](#comparacion)
8. [Lo que viene en la Parte 2](#parte-2)

<a id="partida"></a>

## El punto de partida

![Las 70 tomas crudas en una sola hoja: la col, las verduras, la pasta de ají, los frascos](img/01-tomas-crudas.jpg)

| Dato | Valor |
|---|---|
| Tomas grabadas con el iPhone | **70** |
| Duración total del material crudo | **14 min 22 s** |
| Peso | 1 GB |
| Formato | Horizontal, 1920 × 1080, HDR |
| Grabación | Una mañana, mientras se cocinaba |

Nada de guion ni de plan de tomas: se grabó todo el proceso y la edición se hizo después,
conversando con Claude.

<a id="videos"></a>

## Los dos videos

![El mismo paso en los dos Reels: a la izquierda el Reel 1, a la derecha el Reel 2 con subtítulos y marca](img/03-reel1-vs-reel2.jpg)

| | Reel 1 · Configuración básica | Reel 2 · Edición personalizada |
|---|---|---|
| Duración | 20 s | 28 s |
| Tomas usadas (de 70) | 19 | 16 |
| Audio | Sin audio: la canción se pone en Instagram | Voz con IA de ElevenLabs |
| Texto en pantalla | Títulos de cada paso e ingredientes | Títulos, etiquetas y subtítulos palabra por palabra |
| Marca | Propia: blanco y rojo achiote | [Manual de marca de La Sociedad del Fermento](https://lasociedaddelfermento.co/brandbook/) |
| Tiempo activo con Claude | **1 h 27 min** | **58 min** |
| Prompts | 23 | 16 |

### Reel 1 · Configuración básica

![Cuatro momentos del Reel 1: portada, verduras en juliana, la pasta y el cierre](img/04-reel1.jpg)

### Reel 2 · Edición personalizada

![Cuatro momentos del Reel 2: portada Kimchi en casa, sala la col, achiote y pimienta roja, 7 días en frasco](img/05-reel2.jpg)

### Las historias de Instagram

Con el mismo material salieron también 3 historias para promocionar el taller.

![Las tres historias: Victoria 1, Victoria 2 y la invitación al taller](img/06-historias.jpg)

<a id="herramientas"></a>

## Herramientas

| Herramienta | Para qué |
|---|---|
| **Claude Code** | Dirigir todo conversando: revisar las tomas, cortar, programar los videos y renderizar |
| **FFmpeg** | Cortar las tomas, corregir el color, normalizar el audio |
| **Remotion** | Armar los dos Reels con código |
| **HyperFrames** | Las 3 historias de Instagram |
| **ElevenLabs** | La voz del Reel 2 y la revisión de que voz y subtítulos coincidan |
| **[Brandbook de La Sociedad del Fermento](https://lasociedaddelfermento.co/brandbook/)** | La guía de la marca del Reel 2: colores, tipografías y sello |
| **Instagram** | Poner la canción del Reel 1 (por derechos de autor, no va dentro del video) |

Se probó una herramienta para sacar referentes de Instagram (Apify) y se quitó: no hizo falta.

<a id="tiempo"></a>

## Tiempo

| Etapa | Tiempo activo |
|---|---|
| Reel 1 | 1 h 27 min |
| Historias | 1 h 06 min |
| Reel 2 | 58 min |
| **Total de edición** | **3 h 31 min, en un solo día** |

"Tiempo activo" cuenta solo los minutos de trabajo con Claude: no suma las pausas largas. La
grabación no está incluida.

<a id="tokens"></a>

## Tokens

Un **token** es un pedazo de palabra. Para darse una idea, la medida aquí es un libro conocido:
***Cien años de soledad*** tiene unas 120.000 palabras, que son más o menos **170.000 tokens**.

| Qué hizo Claude | Tokens | En *Cien años de soledad* |
|---|---|---|
| **Escribió** código, comandos y respuestas | 198.000 | **1 libro** |
| **Leyó por primera vez** tus mensajes, los archivos y los resultados | 434.000 | **2 libros y medio** |
| **Releyó** la conversación antes de cada paso | 83,7 millones | **Casi 500 libros** |

**¿Por qué relee tanto?** Claude no recuerda nada entre una respuesta y la siguiente. Es como un
asistente que, antes de contestarte, se lee el cuaderno de la conversación desde la primera página.
En este caso dio 281 respuestas, y en cada una el cuaderno era, en promedio, casi dos veces *Cien
años de soledad*. Una persona tarda unas 10 horas en leer ese libro una vez.

Releer es la parte más grande, pero también la más barata: se cobra mucho más bajo que lo nuevo.

**¿Alcanza con Claude Pro?** Sí. Todo se hizo con Claude Pro, sin llegar al límite. El Reel 2, las 3
historias y los ajustes del Reel 1 cupieron en una sola ventana de 5 horas.

**El truco:** abre una conversación nueva para cada video. El cuaderno empieza delgado y rinde más.

La voz del Reel 2 (61 palabras) cupo en el plan gratuito de ElevenLabs.

<details markdown="1"><summary>Los números por pieza</summary>

| Pieza | Escritos | Leídos por primera vez | Releídos |
|---|---|---|---|
| Reel 1 | 81.000 | 227.000 | 25,6 millones |
| Reel 2 | 52.000 | 65.000 | 28,8 millones |
| Historias | 66.000 | 142.000 | 29,3 millones |
| **Total** | **198.000** | **434.000** | **83,7 millones** |

</details>

<a id="aprendizajes"></a>

## Aprendizajes

1. **La segunda versión sale más rápido.** El Reel 2 tomó un 33 % menos de tiempo que el Reel 1
   porque reusó las tomas cortadas, el código y las decisiones.
2. **Los videos del iPhone vienen en HDR.** Si no se convierten, se ven lavados. Claude lo resolvió
   al cortar las tomas.

   ![La misma toma: a la izquierda sin convertir, con el color lavado; a la derecha corregida](img/02-hdr.jpg)

3. **Verifica el render.** Una vez el render falló en silencio y el comando dijo que todo estaba
   bien. Antes de darlo por hecho, abre el video y míralo.
4. **Una sola ronda de notas por video.** Así la edición no se come los días.
5. **Da las notas con lo que ves y oyes.** "El título en negro con sombra amarilla" o "regenera la voz
   para que diga engrudo" funcionan mejor que hablar de segundos.
6. **Revisa que la voz y los subtítulos coincidan.** Claude transcribió el video terminado y lo
   comparó con el texto: coincidieron las 61 palabras.
7. **Las decisiones son tuyas.** La marca, la canción, la voz, el texto y qué publicar los decide la
   persona. Claude ejecuta.
8. **No todo vale la pena automatizarlo.** La canción se puso a mano en Instagram, y una herramienta
   que no hacía falta se quitó.

<a id="comparacion"></a>

## El taller frente a este caso

| | El taller ([la guía](../01/)) | Kimchi en casa |
|---|---|---|
| Dónde se trabaja | App de escritorio de Claude | Claude Code, en la terminal |
| Material | Una toma de tu cara, con guion | 70 tomas del proceso, sin guion |
| Guion | Lo escribes con Claude | No hubo: el relato salió de las tomas |
| Motor del video | HyperFrames | Remotion para los Reels, HyperFrames para las historias |
| Audio | Tu voz | Voz con IA, sincronizada palabra por palabra |
| Marca | Una imagen de referencia | Un manual de marca completo: el [brandbook de La Sociedad del Fermento](https://lasociedaddelfermento.co/brandbook/) |
| Calidad técnica | La que viene por defecto | Color HDR corregido, volumen estándar de redes y subtítulos verificados |
| Memoria entre sesiones | La conversación | Archivos de notas en la carpeta del proyecto |

**La diferencia de fondo:** en el taller grabas y Claude edita un video. En este caso, Claude ayudó a
dirigir una producción: escogió 19 tomas de 70, sacó dos versiones del mismo material y dejó notas
para retomar al día siguiente.

<a id="parte-2"></a>

## Lo que viene en la Parte 2

Las herramientas más avanzadas de este caso, para quienes ya hicieron su primer video:

1. **Claude Code en la terminal.** Más control: trabaja sobre carpetas enteras y corre procesos
   largos.
2. **Remotion.** Videos hechos con código, para cuando el video necesita lógica: por ejemplo, pasos
   que se acomodan solos a los tiempos de la voz.
3. **Voz con IA.** Narración con ElevenLabs y tiempos por palabra para los subtítulos.
4. **Verificar el resultado.** Transcribir el video terminado y compararlo con el guion: pasar de
   "creo que está bien" a "coinciden las 61 palabras".
5. **Tu manual de marca en un archivo.** Claude lo aplica igual en todos tus videos.
6. **De muchas tomas a una historia.** Revisar material crudo sin guion, escoger y armar el relato.
7. **Calidad técnica.** El color HDR del iPhone y el volumen que piden las redes.
8. **Memoria del proyecto.** Un archivo de notas para retomar al otro día sin volver a explicar todo.
9. **Animaciones sobre la pantalla.** Ilustrar lo que dices mientras sigues hablando.

---

[Inicio](../../) · [Guía: Edita videos con Claude](../01/)
