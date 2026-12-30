---
name: tiza
description: Crea y edita clases interactivas con Tiza, la plantilla HTML de un solo archivo con Mermaid, Swiper, Alpine.js y KaTeX. Úsala cuando un docente pida crear, preparar o armar una clase interactiva o el material de una unidad, cuando entregue carrera, asignatura, aprendizajes esperados, contenido y cantidad de actividades, o cuando quiera agregar o cambiar algo en una clase hecha con Tiza (un nodo de un diagrama, una pregunta, una actividad, tarjetas, una fórmula), aunque no nombre «Tiza» si el proyecto contiene su `template.html`.
---

# Tiza

Tiza sirve para que los estudiantes participen, prueben y discutan sin que el docente salga de la presentación. Una clase es **un solo archivo HTML** que se recorre hacia abajo: inicio, desarrollo y cierre. Se proyecta en la sala, se sube a un LMS y se revisa desde el celular.

La plantilla es `template.html`, junto a este archivo. Si no la encuentras, pide su ubicación: no la reconstruyas de memoria.

## Datos de entrada

El docente suele enviar **la unidad completa** para dejar su material listo, y después agrega o edita encima. Por eso, genera un solo archivo con toda la unidad, salvo que pida separarla.

```text
Carrera: Técnico en Enfermería
Asignatura: Farmacología
Aprendizajes esperados: <uno o varios>
Contenido: <todos los temas de la unidad>
Cantidad de actividades: 1 | 3 | 1
```

| Dato | Cómo se usa |
| --- | --- |
| **Carrera** | Define vocabulario, profundidad y ejemplos: que se parezcan a lo que hará ese estudiante en su trabajo. Va en el cuarto `p` de `.info` |
| **Asignatura** | Va en el segundo `p` de `.info` y da el enfoque del contenido |
| **Aprendizajes esperados** | Se copian textuales en `.learning-outcomes`. No los inventes ni los reescribas: suelen venir del programa |
| **Contenido** | Desarróllalo entero y en el orden entregado. Puedes complementarlo, pero no omitir temas |
| **Cantidad de actividades** | `inicio \| intermedias \| final`: `.warm-up`, `.hands-on` y `.wrap-up`. Respeta el número exacto; con `0`, omite ese bloque |

Si falta alguno de los cinco, pregúntalo en un solo mensaje. La excepción es la cantidad intermedia: si llega como `X` o sin número, haz una por tema principal y avísalo.

No preguntes por lo demás; resuélvelo así y cuéntalo al entregar:

- **Título**: propón uno a partir del contenido, si no viene.
- **Objetivos** (`.aims`): derívalos de los aprendizajes esperados y el contenido, con verbos en infinitivo.
- **Formato, tiempo e instrucciones** de cada actividad: propónlos.
- **Docente, institución y fecha**: si no los tienes, escribe `Por completar` en su `p`.

## Crear el material

1. Copia `template.html` con un nombre derivado del título, en minúsculas, sin tildes y con guiones (`ciclo-del-agua.html`). No edites la plantilla original ni sobrescribas una clase existente.
2. En la copia, cambia el `<title>` y reemplaza el comentario `<!-- Insert your content here -->` por el contenido.
3. Conserva `<style>` y todos los `<script>`. Contienen el diseño y el dibujo de diagramas y fórmulas, y ya están ajustados para proyector, celular y modo oscuro.
4. Arma la clase en este orden:

```text
h1                        título, el único h1
section.info
section.outcomes
section.warm-up           actividades de inicio
section…                  desarrollo: texto y texto + objeto
section.hands-on          actividades intermedias, cada una después de lo que pone en práctica
section…                  sigue con los demás temas
section.wrap-up           actividades finales
section.text-object-* key-takeaways
```

5. Reparte las actividades intermedias a lo largo de la unidad, para que no queden juntas ni dejen temas largos sin práctica. Si son menos que los temas, que cada una integre varios.
6. Revisa el resultado (ver «Antes de entregar»).

## Agregar o editar

Después de la primera versión, el docente trabaja encima del mismo archivo y puede haberlo cambiado a mano. Léelo antes de tocarlo, no lo generes de nuevo y conserva lo que no te pidieron cambiar. Ubica lo nuevo junto al tema que corresponde.

Haz el cambio mínimo, solo donde se pidió. Si es un diagrama, edita el texto dentro de `pre.mermaid`. No aproveches para reordenar ni reescribir otras partes.

## Diseñar para la participación

El riesgo habitual es terminar con un apunte largo con diagramas de adorno. Para evitarlo:

- Da a cada tema al menos un momento en que los estudiantes predigan, elijan, ordenen, comparen o discutan **antes** de ver la respuesta. Si el tema no tiene una actividad propia, basta una pregunta breve o unas tarjetas dentro de su `section`; no agregues bloques de actividad por sobre la cantidad pedida.
- Elige la herramienta por lo que hará el curso con ella:

| Quieres que el curso… | Usa |
| --- | --- |
| Discuta y modifique un proceso, una clasificación o relaciones | Mermaid |
| Reciba un caso o pistas de a poco | Swiper |
| Se comprometa con una respuesta y vea la retroalimentación | Alpine.js |
| Observe la forma o las partes de algo | SVG |
| Calcule o interprete una fórmula | KaTeX |
| Compare características | `table` |

- El inicio activa ideas previas: no exijas saber lo que aún no se enseña.
- El cierre permite comprobar los objetivos declarados.
- Escribe textos breves, legibles desde el fondo de la sala.
- No inventes datos, cifras ni citas. Si dudas de algo, dilo al entregar.

## Bloques

Todo bloque es una `section` hija directa de `body`. El CSS agrega etiquetas y emojis con `::before`; si los escribes, salen duplicados.

### Información y aprendizajes

Los cinco `p` van en este orden, porque el emoji depende de la posición. No quites ninguno.

```html
<section class="info">
   <p>Docente</p>
   <p>Asignatura</p>
   <p>Institución</p>
   <p>Curso</p>
   <p>Fecha</p>
</section>

<section class="outcomes">
   <div class="learning-outcomes">
      <ul><li>Aprendizaje esperado</li></ul>
   </div>
   <div class="aims">
      <ul><li>Objetivo</li></ul>
   </div>
</section>
```

No escribas «Aprendizajes esperados» ni «Objetivos»: ya aparecen.

### Actividades

`.warm-up`, `.hands-on` y `.wrap-up` comparten estructura. Los tres `p` de `.instructions` son formato, tiempo e instrucciones, en ese orden y sin escribir la etiqueta.

```html
<section class="warm-up">
   <div class="title">
      <h2>¿A dónde se va el charco?</h2>
   </div>
   <div class="instructions">
      <p>Grupal (tríos)</p>
      <p>5 minutos</p>
      <p>Propongan una explicación y prepárense para defenderla.</p>
   </div>
   <div class="activity">
      <!-- Pregunta, tabla, caso, elemento interactivo… -->
   </div>
</section>
```

El título debe despertar curiosidad; «Actividad de inicio» ya lo pone el CSS.

### Texto y texto + objeto

Si solo hay texto, usa `section` sin clase con `h2`, `h3`, `p`, listas, tablas y notas. Si hay algo que mostrar, usa este orden para `.text-object-16x9` y `.text-object-9x16`:

```html
<section class="text-object-16x9">
   <div class="text">
      <h2>Título</h2>
      <p>Texto</p>
   </div>
   <div class="object">
      <!-- Un solo objeto: pre.mermaid, div.swiper o figure -->
   </div>
</section>
```

| Clase | Conviene para |
| --- | --- |
| `.text-object-1x1` | Mapas mentales y objetos cuadrados. En pantallas grandes, el texto rodea al objeto: primero al lado y luego por debajo |
| `.text-object-16x9` | Procesos horizontales y tarjetas. Queda debajo del texto, a todo el ancho |
| `.text-object-9x16` | Objetos verticales. Queda debajo del texto |

`.text-object-1x1` tiene **otro orden**: el `h2` queda fuera de `.text` y el objeto va antes del texto. Si no, el texto no puede rodearlo.

```html
<section class="text-object-1x1">
   <h2>Título</h2>
   <div class="object">
      <!-- Un solo objeto -->
   </div>
   <div class="text">
      <p>Texto</p>
   </div>
</section>
```

Una clase creada con una versión anterior puede tener el `h2` dentro de `.text` y el objeto al final. Su CSS corresponde a ese orden, así que sigue el que ya usa el archivo.

Para las ideas de cierre, agrega `key-takeaways` a una de ellas: `class="text-object-16x9 key-takeaways"`. Resume pocas ideas, las que deben recordar.

### Notas, botón y tabla

- Nota: `<blockquote class="bq bq--note"><p>…</p></blockquote>`. Variantes: `bq--important`, `bq--warning` (errores comunes), `bq--note` (dato extra) y `bq--tip`. Úsalas con moderación.
- Botón: `<button class="btn">Ver pista</button>`. Tiene alto fijo, así que el texto debe ser de pocas palabras.
- Tabla: `table` sin clase, con `thead` y `tbody`.

## Herramientas

### Mermaid

```html
<pre class="mermaid">
   flowchart LR
      a["Evaporación"] --> b["Condensación"]
      b --> c["Precipitación"]
      c --> a
</pre>
```

- Va dentro de `.object` para que se ajuste a la proporción.
- Pon entre comillas las etiquetas con paréntesis, comas u otros signos: `a["Agua (líquida)"]`.
- El contenido se lee como HTML: escribe `&lt;` y `&amp;` en las etiquetas.
- Prefiere unos 10 nodos o menos, con etiquetas cortas. Un diagrama grande se encoge hasta no leerse; divídelo.
- No fijes colores: el tema cambia entre claro y oscuro.
- Si la sintaxis falla, el espacio queda vacío y el error solo aparece en la consola.

### Swiper

```html
<div class="swiper">
   <div class="swiper-wrapper">
      <div class="swiper-slide"><p>Primera pista</p></div>
      <div class="swiper-slide"><p>Segunda pista</p></div>
   </div>
   <div class="swiper-pagination"></div>
</div>
```

Va dentro de `.object`, porque de ahí toma su tamaño. Ya está inicializado: no agregues otro script. Una idea breve por tarjeta, de 25 palabras o menos: en el celular, lo que no cabe se corta.

### Alpine.js

Pregunta de alternativas:

```html
<div x-data="{ choice: '', checked: false }">
   <p><strong>¿Qué cambio de estado forma las nubes?</strong></p>
   <p><label><input type="radio" name="clouds" value="a" x-model="choice" @change="checked = false"> Evaporación</label></p>
   <p><label><input type="radio" name="clouds" value="b" x-model="choice" @change="checked = false"> Condensación</label></p>
   <button class="btn" @click="checked = true" :disabled="!choice">Revisar</button>
   <div x-show="checked" style="display: none" aria-live="polite">
      <p x-show="choice === 'a'">Todavía no: la evaporación lleva el vapor al aire. ¿Qué le pasa al enfriarse?</p>
      <p x-show="choice === 'b'">Correcto: el vapor se enfría y forma gotitas.</p>
   </div>
</div>
```

- Usa un `name` distinto por pregunta; si se repite, las preguntas se desmarcan entre sí.
- Retroalimenta cada alternativa explicando el porqué, no solo «correcto» o «incorrecto».
- El `style="display: none"` evita que la respuesta se vea un instante al cargar.
- Para revelar algo simple: `x-data="{ open: false }"`, un `.btn` con `@click="open = !open"` y un `div` con `x-show="open"`.

### KaTeX

```html
<p>La concentración es \(C = \dfrac{m}{V}\), donde \(m\) es la masa.</p>
<p>$$C = \dfrac{500\ \text{mg}}{10\ \text{mL}} = 50\ \text{mg/mL}$$</p>
```

- `\( … \)` va en línea con el texto; `$$ … $$` queda centrada en su propia línea. Un solo `$` no crea una fórmula, así que los precios se escriben normal.
- Ya está inicializado: no agregues otro script ni contenedor. Escribe la fórmula dentro de un `p`, para que tome el tamaño del texto; también sirve en `td`, notas y tarjetas.
- El contenido se lee como HTML: escribe `&lt;` y `&amp;`, por ejemplo `\(a &lt; b\)`.
- No pongas etiquetas HTML, como `<br>` o `<strong>`, entre los delimitadores: la fórmula no se dibujaría.
- Prefiere fórmulas cortas, con símbolos en vez de frases, y define cada símbolo en el texto. Las `$$ … $$` no se parten solas: en el celular, una larga se desliza hacia el lado y no se ve completa. Si puedes, divídela en pasos, sobre todo en las tarjetas, donde deslizar también cambia de tarjeta.
- Se dibujan una vez, al cargar. Con Alpine.js, escríbelas en el HTML y muéstralas con `x-show`; las que insertas con `x-text` o `x-html` no se dibujan.
- No se dibujan dentro de `code` ni `pre`, así que no uses estos delimitadores en un diagrama de Mermaid.
- Si la sintaxis falla, se ve el código en vez de la fórmula.
- Una clase creada con una versión anterior puede no tener KaTeX. Si hay que agregarle una fórmula, copia desde `template.html` el `<link>` y los dos `<script>` de KaTeX, en ese orden.

### SVG

```html
<figure>
   <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1600 900" role="img" aria-label="Descripción">…</svg>
   <figcaption>Leyenda</figcaption>
</figure>
```

- Usa solo `viewBox`, sin `width` ni `height` en la etiqueta `svg`, y con la proporción del bloque: `0 0 1000 1000`, `0 0 1600 900` o `0 0 900 1600`.
- Los `id` internos (degradados, filtros) deben ser únicos en toda la página, o una ilustración tomará los colores de otra.
- Dale fondo propio o usa `currentColor`, para que se lea en claro y oscuro.

## Límites

- Un solo archivo: nada de CSS, JS o imágenes locales aparte, porque hay LMS que no los aceptan. No agregues librerías sin que el docente lo pida.
- Si piden cambiar el estilo, cambia colores, fuente, bordes o tablas, de preferencia en las variables de `:root`. La estructura de los layouts está calculada para muchos tamaños de pantalla. Si cambia la fuente, avisa que los tamaños de títulos se calcularon para Verdana.
- Los estudiantes pueden ver el código fuente. No escribas pautas ni respuestas en comentarios HTML: entrégalas al docente en el chat. Por lo mismo, las preguntas con Alpine.js sirven para practicar, no para calificar.

## Antes de entregar

- El `<title>` ya no dice `Template` y no queda `Insert your content here`.
- `<style>` y los `<script>` están intactos, salvo cambios de estilo pedidos.
- Hay un solo `h1`, y los `name` e `id` no se repiten.
- `.info` tiene cinco `p` y cada `.instructions`, tres.
- Están todos los temas del contenido, y la cantidad de actividades de cada tipo es la pedida.
- Los aprendizajes esperados están textuales.
- Si tienes navegador, abre el archivo: comprueba que cada diagrama y cada fórmula se dibujan, que las tarjetas pasan y que las preguntas responden. Si no tienes, dile al docente que no lo probaste y qué debe mirar.

Al entregar, di dónde quedó el archivo, qué propusiste tú (título, objetivos, actividades y tiempos), qué quedó `Por completar` y qué datos conviene que el docente revise.
