---
ciclo: videos
sesion: 1
titulo: Edita videos con Claude
serie: Editar videos con IA
title: "Editar videos con IA · Guía 1 · Edita videos con Claude"
---

[Inicio](../../) · **Editar videos con IA · Guía 1**

# Edita videos con Claude

Grabas tu video y Claude lo edita: corta los silencios y las tomas falsas, pone zooms y subtítulos y
le da tu línea gráfica. No editas a mano. Tú diriges con instrucciones y revisas.

Cada prompt de esta guía está en un bloque gris: cópialo, cambia lo que está entre `[corchetes]` y
pégalo en Claude.

## Contenido

1. [Lo que necesitas](#necesitas)
2. [Paso 1. Instala las herramientas](#paso-1)
3. [Paso 2. Graba mientras instala](#paso-2)
4. [Paso 3. Tu primer video](#paso-3)
5. [Paso 4. Notas de director](#paso-4)
6. [Paso 5. Tu línea gráfica](#paso-5)
7. [Paso 6. Exporta tu video](#paso-6)
8. [Para ir más lejos](#mas-lejos)
9. [Lo que la IA no hace por ti](#limites)
10. [Glosario](#glosario)

<a id="necesitas"></a>

## Lo que necesitas

- [ ] Un computador (Mac o Windows) con espacio libre.
- [ ] La **app de escritorio de Claude** con el plan **Pro** o superior.
- [ ] Tu celular cargado y una forma de pasar el video al computador.
- [ ] Un guion corto: lo que vas a decir, en frases fáciles de decir.

No necesitas instalar nada más antes: Claude lo instala en el Paso 1.

**Regla de oro:** si aparece un error, cópialo completo, pégaselo a Claude y escribe "arregla este
error". No tocas el código.

<a id="paso-1"></a>

## Paso 1. Instala las herramientas

Abre la app de escritorio de Claude, crea una carpeta nueva para tu video y dale acceso a Claude.
Luego pega:

```
Instala en mi computador Node.js, FFmpeg y HyperFrames, que voy a usar para editar videos. Explícame en una línea para qué sirve cada uno. Si algo falla, arréglalo tú y avísame cuando todo esté listo.
```

La instalación tarda unos minutos. No la esperes: pasa al Paso 2.

<a id="paso-2"></a>

## Paso 2. Graba mientras instala

- Celular **vertical**, a la altura de los ojos y con luz de frente.
- Di tu guion completo. Si te equivocas, haz una pausa y repite la frase: Claude se queda con la
  mejor toma.
- Deja un silencio corto entre tomas: así Claude sabe dónde cortar.
- Pasa el video a la carpeta de tu proyecto.

<a id="paso-3"></a>

## Paso 3. Tu primer video

Con todo instalado, pega esto con tu guion:

```
Crea un proyecto de HyperFrames llamado [nombre-de-mi-video] en esta carpeta. Usa el video que grabé, [nombre-del-archivo], y este guion:

[pega aquí tu guion]

Ten en cuenta que hay tomas falsas y errores: quédate con la mejor toma de cada frase. Corta los silencios entre tomas y usa cambios de zoom para darle ritmo. Ponle subtítulos. Abre la vista previa de HyperFrames para ir viendo el video.
```

Mientras Claude trabaja puedes ir viendo el video en la vista previa. En este punto ya tienes un
video decente: lo que sigue es darle tu estilo.

<a id="paso-4"></a>

## Paso 4. Notas de director

Mira el video y dale notas a Claude como se las darías a un editor. Usa las palabras que dices en el
video, no los segundos.

```
No me gusta el corte en la parte donde digo "[frase]". Quiero que esa parte sea continua.
```

```
Agrega subtítulos palabra por palabra, grandes y en la parte de abajo, sin taparme la cara.
```

```
Cuando digo "[palabra]", haz un zoom más cerrado.
```

Con dos o tres rondas de notas es suficiente.

**Truco:** si quieres probar una idea sin perder lo que ya tienes, abre otro hilo de la conversación
(en el menú de los tres puntos, "fork"). Si no te gusta, vuelves al hilo original.

<a id="paso-5"></a>

## Paso 5. Tu línea gráfica

Busca una imagen que tenga el estilo que te gusta, por ejemplo en Pinterest o en tu Instagram.
Pégala en el chat y escribe:

```
Ahora usa esta línea gráfica en el video: los colores, la tipografía y el estilo de los subtítulos y los títulos.
```

<a id="paso-6"></a>

## Paso 6. Exporta tu video

```
Renderiza el video en vertical, 1080 × 1920, y dime en qué carpeta quedó el archivo.
```

Pásalo al celular y míralo completo. Pregúntate: ¿lo verías de inicio a fin?

✅ **Tu video está listo.**

<a id="mas-lejos"></a>

## Para ir más lejos

### Ganchos con Claude

Los primeros 3 segundos deciden si la gente se queda. Pídele ideas a Claude:

```
Este es mi guion: [pega tu guion]. Escríbeme cinco ganchos distintos para los primeros 3 segundos: una pregunta, un dato, un error común, una promesa y una historia. Máximo 12 palabras cada uno.
```

Graba los que más te gusten y prueba cuál funciona mejor con los **trial reels** de Instagram: un
Reel de prueba que Instagram le muestra primero a quienes no te siguen.

### Tu marca en un archivo

Un video genérico se vuelve tuyo cuando tiene tus colores y tu tipografía. Guárdalos una vez y Claude
los usa en todos tus videos:

```
Revisa [link de mi web o Instagram] y escribe un brandbook corto: colores, tipografías, estilo de subtítulos y de títulos. Muéstrame muestras y guárdalo como BRAND.md en la carpeta de mis videos.
```

### Una animación con ilustraciones

Esto puede salir muy bien o gastar muchos tokens y tiempo. Inténtalo cuando ya tengas tu video listo:

```
Crea una animación con ilustraciones, basada en la imagen que te compartí, para la parte donde digo "[frase]". Debe mostrar [describe la escena, por ejemplo: un personaje que respira tranquilo y medita]. La animación reemplaza mi cara en la pantalla mientras siguen los subtítulos.
```

<a id="limites"></a>

## Lo que la IA no hace por ti

- **El guion es tuyo.** Claude ayuda, pero escribir un buen guion no es tan simple como pedírselo a la IA.
- **Tú conoces a tu público** mejor que nadie: no dejes de tener ideas propias.
- **Producción y calidad se equilibran.** Más efectos piden más tiempo y más tokens.
- **No es perfecto.** A veces se equivoca: revisa siempre el video completo antes de publicarlo.

<a id="glosario"></a>

## Glosario

- **HyperFrames:** herramienta gratuita de HeyGen para editar y animar video escribiendo código. Claude lo escribe por ti.
- **Node.js y FFmpeg:** programas que procesan el video y hacen funcionar HyperFrames.
- **Vista previa:** la ventana donde ves el video mientras Claude lo edita.
- **Render:** convertir el proyecto en un archivo de video (.mp4).
- **Fork:** abrir otro hilo de la conversación para probar una idea sin perder lo que llevas.
- **Gancho:** los primeros 3 segundos del video, los que deciden si la gente se queda.
- **Trial reel:** un Reel de prueba que Instagram le muestra primero a quienes no te siguen.
- **Brandbook:** el archivo con tu identidad visual: colores, tipografías y estilos.

---

[Inicio](../../)
