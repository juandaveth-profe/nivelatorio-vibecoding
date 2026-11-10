---
ciclo: videos
sesion: 1
titulo: Reels profesionales editados con IA
serie: Editar videos con IA
title: "Editar videos con IA · Guía 1 · Reels profesionales editados con IA"
---

[Inicio](../../) · **Editar videos con IA · Guía 1**

# Reels profesionales editados con IA

En tres horas sales con un Reel propio editado por Claude, cinco versiones con ganchos distintos y
una forma de medir cuál funciona. No editas a mano: Claude Code, con **Remotion** y **HyperFrames**,
corta, subtitula y pone gráficos y efectos. Tú diriges con instrucciones y revisas.
Cinco fases: **desarmar → guion → grabar → editar → medir**.

## Contenido

1. [Las tecnologías](#tecnologias)
2. [Antes del taller](#antes)
3. [Los seis resultados de hoy](#resultados)
4. [Agenda](#agenda)
5. [Paso 1. Desarma un Reel efectivo](#paso-1)
6. [Paso 2. Guion y cinco ganchos](#paso-2)
7. [Paso 3. Graba con criterio de edición](#paso-3)
8. [Paso 4. Tu marca](#paso-4)
9. [Paso 5. Claude edita, tú diriges](#paso-5)
10. [Paso 6. Un efecto y cinco versiones](#paso-6)
11. [Paso 7. Publica y mide](#paso-7)
12. [Taller](#taller)
13. [Glosario](#glosario)

<a id="tecnologias"></a>

## Las tecnologías

Tú solo hablas con Claude. El resto de herramientas trabajan por debajo y quedan instaladas en tu
computador con la plantilla del taller.

| Tecnología | Para qué la usamos | Costo |
|---|---|---|
| Claude (app de escritorio) | Desarmar Reels efectivos, escribir guion y ganchos, crear tu marca y leer métricas | Plan Pro o Max |
| Claude Code | Hacer toda la edición: cortar, subtitular, componer y renderizar | Incluido en Pro o Max |
| Remotion | El editor: la edición se escribe como código, así cada subtítulo queda en su fotograma exacto | Gratis para personas y equipos de hasta 3 personas ([licencia](https://www.remotion.dev/docs/license/pricing)) |
| HyperFrames (HeyGen) | Efectos avanzados: 3D, vidrio líquido, transiciones y anotaciones a mano | Gratis |
| Skill `remotion-reel` | El manual de edición que Claude sigue | Viene en la plantilla |
| `brand/BRAND.md` | Tus colores, tipografías, subtítulos y sonidos | Lo creas en el taller |
| whisper.cpp | Transcribe tu voz palabra por palabra, en tu computador | Gratis |
| ffmpeg y Node.js | Procesan el video y hacen funcionar Remotion | Gratis |
| Google Chrome | HyperFrames lo usa para renderizar los efectos | Gratis |
| Instagram (trial reels) | Probar tus versiones con personas que no te siguen | Gratis, cuenta profesional |

<a id="antes"></a>

## Antes del taller

La instalación se hace antes del sábado, así en el taller solo editas.

- [ ] **Plan Pro o Max de Claude** activo y la **app de escritorio de Claude** instalada (Mac o Windows).
- [ ] **Google Chrome** y **Node.js** (versión LTS) instalados.
- [ ] **La plantilla del taller** instalada en la sesión virtual de instalación asistida, o llega 45 minutos antes del taller.
- [ ] **Un render de prueba** que funcione: es la señal de que todo quedó listo.
- [ ] **El link de tu sitio web o Instagram**, para crear tu marca.
- [ ] **El link de un Reel efectivo** de tu tema: uno que la gente ve de inicio a fin.
- [ ] **El celular cargado** y una forma de pasar videos al computador.
- [ ] Un computador con **8 GB de RAM** o más y **10 GB libres**.

<a id="resultados"></a>

## Los seis resultados de hoy

1. **Resultado 1:** la plantilla de tu tema, sacada de un Reel efectivo.
2. **Resultado 2:** tu guion y cinco ganchos.
3. **Resultado 3:** tus clips están en el proyecto.
4. **Resultado 4:** tu Reel en .mp4.
5. **Resultado 5:** cinco versiones listas para publicar.
6. **Resultado 6:** tu Reel está publicado.

<a id="agenda"></a>

## Agenda

| Hora | Bloque |
|---|---|
| 9:00 a. m. | Demo: del clip crudo al Reel |
| 9:15 a. m. | Paso 1 · Desarmar un Reel efectivo |
| 9:35 a. m. | Paso 2 · Guion y cinco ganchos |
| 9:50 a. m. | Paso 3 · Grabar en parejas |
| 10:05 a. m. | Pausa · clips al proyecto |
| 10:15 a. m. | Paso 4 · Tu marca |
| 10:30 a. m. | Paso 5 · Primera edición con Claude |
| 11:15 a. m. | Paso 6 · Efectos y cinco versiones |
| 11:30 a. m. | Paso 7 · Publicar y medir |
| 11:55 a. m. | Cierre |
| 12:00 m. | Networking (opcional) |

**Regla de todo el taller:** si aparece un error, cópialo completo y pégaselo a Claude con
"arregla este error". No tocas el código.

<a id="paso-1"></a>

## Paso 1. Desarma un Reel efectivo

Antes de grabar, entiende por qué un video engancha. Un Reel efectivo es el que la gente ve de inicio a fin: pesa más la retención que el alcance. Claude no siempre puede abrir links de
Instagram, así que copia el caption y escribe lo que se dice y lo que se ve.

```
Te voy a describir un Reel muy efectivo: la gente lo ve de inicio a fin. Desármalo en: (1) el gancho de los primeros 3 segundos, lo que se dice y lo que se ve; (2) la estructura, segundo a segundo; (3) qué creencia del público rompe; (4) por qué la gente se queda hasta el final. Después conviértelo en una plantilla para hablar de [MI TEMA]. Este es el Reel: [DESCRIPCIÓN O TRANSCRIPCIÓN]
```

✅ **Resultado 1:** la plantilla de tu tema.

<a id="paso-2"></a>

## Paso 2. Guion y cinco ganchos

Las palabras clave quedan marcadas, porque los gráficos se sincronizan con ellas.

```
Con esa plantilla, escríbeme un guion de 45 segundos sobre [MI TEMA], en frases cortas y fáciles de decir. Marca en mayúsculas 4 o 5 palabras clave donde convenga un gráfico. Luego dame cinco ganchos distintos para abrir el mismo video (pregunta, dato, error común, promesa, historia), máximo 12 palabras cada uno.
```

✅ **Resultado 2:** guion y cinco ganchos.

<a id="paso-3"></a>

## Paso 3. Graba con criterio de edición

En parejas: uno graba, el otro habla, y cambian.

- Celular vertical, a la altura de los ojos, con luz de frente.
- Deja espacio encima de la cabeza: ahí va el título detrás de ti.
- Las pausas y repeticiones no importan: Claude las corta.
- Di con claridad las palabras clave.
- Graba el guion una vez y los cinco ganchos como clips separados.

En la pausa, copia los clips a la carpeta `public/recordings/` del proyecto.

✅ **Resultado 3:** tus clips están en el proyecto.

<a id="paso-4"></a>

## Paso 4. Tu marca

Con tu hoja de marca, el video se ve como tu canal y no como una plantilla.

```
Configura mi brand sheet con los colores y tipografías de [URL DE MI WEB O INSTAGRAM]. Muéstrame muestras antes de guardarlo en brand/BRAND.md.
```

<a id="paso-5"></a>

## Paso 5. Claude edita, tú diriges

```
Une estos clips en un reel. Elimina los silencios, añade mis subtítulos y planifica gráficos para cada palabra clave en mi marca. Usa solo el clip del guion, sin los ganchos. Preséntame un storyboard para revisar.
```

Claude renderiza cada plano como un clip corto. Califica cada uno:

- **Keep:** el plano se queda.
- **Maybe:** hay que ajustarlo.
- **Drop:** el plano se va.

Luego mándale notas precisas. Revisa en el storyboard y usa las palabras que dijiste, no los segundos:

- Momento exacto: "Cuando digo DATO, muestra la cifra en pantalla completa."
- Tiempo: "El título aparece tarde y se va muy pronto."
- Audio y transiciones: "La música está baja" o "la transición es brusca."

Cuando todo esté en Keep, pide el render final y míralo en el celular.

✅ **Resultado 4:** tu Reel en .mp4.

<a id="paso-6"></a>

## Paso 6. Un efecto y cinco versiones

```
Agrega un efecto de HyperFrames en el momento en que digo [PALABRA]. Después renderiza cinco versiones del reel, cada una abriendo con uno de mis cinco ganchos grabados.
```

Mientras renderiza, escribe con Claude el caption de cada versión.

✅ **Resultado 5:** cinco versiones listas para publicar.

<a id="paso-7"></a>

## Paso 7. Publica y mide

1. Pasa las cinco versiones al celular y publica la primera como **trial reel**: lo ven sobre todo personas que no te siguen. Si la opción no aparece, publícalo como Reel normal.
2. Mira las métricas: vistas, retención y cuántos se van en los primeros 3 segundos.
3. Publica una versión distinta cada día, cinco días, y compáralas entre sí.

✅ **Resultado 6:** tu Reel está publicado.

<a id="taller"></a>

## Taller

1. Publica una versión distinta cada día durante cinco días. Espera 24 horas para que lleguen los datos.
2. El día 5, pásale las métricas a Claude:
   ```
   Publiqué el mismo video con cinco ganchos distintos. Estas son las métricas de cada uno: [PEGAR]. ¿Cuál ganó, qué principio explica por qué, y cómo lo aplico en mi próximo guion?
   ```
3. Usa el gancho ganador en tu próximo video.

Aquí no hay preguntas bobas.

<a id="glosario"></a>

## Glosario

- **Remotion:** editor de video donde la edición se escribe como código; Claude lo lee y lo cambia.
- **HyperFrames:** servicio gratuito de HeyGen que renderiza efectos avanzados para integrarlos en Remotion.
- **Render:** convertir el proyecto de edición en un archivo de video (.mp4).
- **Storyboard:** la edición dividida en planos cortos para revisar uno por uno.
- **Brand sheet:** el archivo `brand/BRAND.md` con tu identidad visual y sonora.
- **Skill:** un manual que Claude abre cuando lo necesita; aquí, el de edición de Reels.
- **Gancho:** los primeros 3 segundos del video, los que deciden si la gente se queda.
- **Trial reel:** un Reel de prueba que Instagram le muestra sobre todo a quienes no te siguen.
- **Skip rate:** la parte de la gente que se va en los primeros 3 segundos.

## Fuentes

- [Guía Claude × Remotion (millee.md)](https://milleemd.com/guides/claude-x-remotion/)
- [Guía de trial reels con la API de Instagram (Gonzalo López García)](https://gist.github.com/gonzalolopezgarcia/3b59a8b80f97763dab7296bfa5d7b28e)

---

[Inicio](../../)
