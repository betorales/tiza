# Tiza

Starter kit educativo para crear clases interactivas en un solo archivo HTML, usando Mermaid, Swiper, Alpine.js y KaTeX. Su objetivo es favorecer la gamificación: que tus estudiantes participen, prueben y discutan, en vez de solo mirar la pantalla.

**[Mira Tiza en acción](https://tiza-afgo.onrender.com)**: es la guía interactiva, sin descargar nada.

## De dónde nace la idea

Cuando comencé a hacer clases, e incluso antes, me preguntaba cómo lograr mayor interactividad en ellas. Mientras exploraba servicios para «avivar» la clase, me vi usando herramientas muy distintas entre sí y entrando y saliendo de la presentación (por ejemplo, para abrir Figma o Excalidraw). Ese ir y venir me distraía a mí y también a mis estudiantes.

Ahí me pregunté cómo evitarlo.

Los recursos que usaba, y que sigo usando, son los mismos que muchos docentes ocupamos a diario:

- Diagramas de flujo
- Ilustraciones
- Mapas mentales
- Preguntas de alternativas
- ¡Y muchos más!

El problema aparece cuando queremos **incentivar la participación en clase**: estos recursos son estáticos. Muchas veces solo sirven para proyectarlos y explicarlos.

Piensen en un diagrama de flujo al que un estudiante propone agregarle un nodo. Hay que editarlo, responder las dudas de quien no entiende por qué cambió y seguir una discusión enriquecedora entre varias ideas hasta que el curso acuerde si el nodo se agrega o no. Para el docente, esto se traduce en:

- Volver a cargar el material **corregido**.
- Explicar de nuevo una **idea que surgió en clase**.
- Perder la oportunidad de **aprovechar la discusión** de sus estudiantes.

Tiza nació para que todo eso ocurra dentro de la misma clase.

## Qué es Tiza

Tiza es una plantilla HTML de un solo archivo para crear clases interactivas sin salir de la presentación. Reúne cuatro librerías y las deja listas para usar:

- **Swiper**: crea tarjetas deslizables dentro de la clase, por ejemplo, para revelar de a poco los datos de un caso.
- **Mermaid**: genera diagramas de flujo, mapas mentales y otros esquemas a partir de texto, para modificarlos en plena clase.
- **Alpine.js**: agrega interactividad, como preguntas de alternativas con retroalimentación inmediata.
- **KaTeX**: muestra fórmulas matemáticas, por ejemplo, para explicar paso a paso el cálculo de una dosis.

La clase es una sola página que se recorre hacia abajo, organizada en inicio, desarrollo y cierre.

Cuando hablamos de **gamificación**, nos referimos a sumar dinámicas de juego (desafíos, preguntas, pistas que se revelan) para motivar la participación. La interactividad es el medio: Tiza te da las piezas y tú pones el juego.

Como todo se carga desde CDN, no necesita instalación. Basta con abrir el archivo en el navegador o subirlo a tu LMS.

## Qué tecnologías utiliza Tiza

Las tecnologías que se han implementado hasta ahora son las que, personalmente, creo que han dado mejores resultados para enriquecer la participación y la discusión en clases.

En el futuro, se implementarán más y las verás aquí.

| Herramienta | Uso |
| :---: | :---: |
| Mermaid | Diagramas de flujo, mapas mentales y más |
| Alpine.js | Da interactividad a la clase, como pequeños dropdowns o revelar respuestas correctas |
| Swiper | Permite crear tarjetas de forma rápida, por ejemplo, para presentar datos nuevos de un caso |
| KaTeX | Fórmulas y expresiones matemáticas, dentro del texto o en su propia línea |
| SVG | Permite la creación de ilustraciones vectoriales |

> [!TIP]
> Al crear ilustraciones `.svg` no incluyas `width` ni `height`. Si se incluyen, elimínalos y deja solo el `viewBox`. El CSS ya las ajusta automáticamente al tamaño correspondiente. Insértalas dentro de `figure`, con un `figcaption` para la leyenda.

## Lo bueno, lo malo y lo feo

Para ser transparentes, hablemos de lo bueno, lo malo y lo feo.

### Lo bueno

- Todo ocurre en un solo archivo HTML: sin instalación, sin cuentas y sin costo.
- Funciona en LMS que no permiten cargar carpetas ni archivos externos (**probado en Moodle**).
- Evita el ir y venir entre herramientas durante la clase.
- Es de código abierto, así que puedes adaptarlo a tu asignatura.
- Se adapta a cualquier pantalla, así que los estudiantes pueden revisar la clase desde sus celulares, donde sea que estén.

### Lo malo

- Al ser un archivo monolítico, se vuelve largo y más difícil de mantener a medida que crece.
- Depende de CDN, por lo que necesita conexión a internet. Si el CDN falla, las librerías no cargan.
- Está en desarrollo constante, así que algunas partes pueden cambiar entre versiones.

### Lo feo

- Requiere conocer varias tecnologías a la vez: la sintaxis de Mermaid, Alpine.js, Swiper y LaTeX (para las fórmulas de KaTeX), además de HTML, CSS y JavaScript básico.

## Implementación

Simple:

1. Clona o descarga este repositorio.
2. Abre `index.html` en el navegador: es una guía que se explica a sí misma y trae códigos listos para copiar.
3. Haz una copia de `SKILL/template.html`, la plantilla en blanco, ábrela en tu IDE favorito y agrega el contenido de tu clase.
4. Compártela: súbela a tu LMS o ábrela directo en el navegador.

### Layout

Todo es editable, pero te sugerimos que **solo** modifiques colores, el tipo de fuente, bordes y tablas, porque mantenemos diseños listos para trabajar (y así ahorras algo de tiempo para planificar la clase).

Incorporamos todo dentro de `section` porque permite mantener más legible el código que usar múltiples `div` para organizar.

| Qué cubrimos | Descripción | Estilo |
| :------ | :-----: | :-----: |
| Información básica | Datos del docente, asignatura, institución, curso y fecha (en ese orden) | `.info` |
| Aprendizajes esperados y objetivos | Descriptores para orientar el aprendizaje de los estudiantes | `.outcomes` |
| Texto | Uso libre de información | `section` sin clase |
| Texto + objeto | Uso de texto en conjunto con una representación de algo. Utilizamos los tamaños más usados (1:1, 16:9, 9:16) | `.text-object-16x9`, `.text-object-9x16`, `.text-object-1x1` |
| Actividades | Actividad de inicio, intermedia y de cierre, con su formato, tiempo e instrucciones | `.warm-up`, `.hands-on`, `.wrap-up` |
| Ideas de cierre | Principales ideas que los estudiantes deben llevarse de la clase | `.key-takeaways`, combinado con un estilo de texto + objeto |

> [!NOTE]
> Denominamos «objeto» a cualquier cosa que se utilice como representación de algo. Tiza usa Mermaid, Swiper, SVG (y lo que venga en el futuro), por lo que nombrarlo «imagen» hubiese sido un error conceptual.

> [!IMPORTANT]
> En `.text-object-1x1`, el `h2` y el `.object` van antes de `.text`. Así, en pantallas grandes el título ocupa todo el ancho y el texto rodea al objeto. En los otros dos formatos, el `h2` va dentro de `.text` y el `.object` va al final.

Recuerda que también están los contenedores de las herramientas externas, que ya se adaptan a nuestros estilos: `pre.mermaid` y `div.swiper`. Ambos van dentro de `.object`.

### Fórmulas

KaTeX no necesita contenedor: escribe la fórmula en LaTeX entre sus delimitadores, dentro de un párrafo, una tabla, una nota o una tarjeta.

| Cómo se ve | Qué escribes |
| :------ | :-----: |
| En línea con el texto | `\(\dfrac{1}{2}\)` |
| Centrada, en su propia línea | `$$\dfrac{1}{2}$$` |

> [!NOTE]
> Un solo `$` no crea una fórmula, así que puedes escribir precios con tranquilidad. Dentro de `code` y `pre` tampoco se dibujan.

### Componentes

Piezas pequeñas para usar dentro de cualquier `section`:

| Componente | Descripción | Estilo |
| :------ | :-----: | :-----: |
| Cuadros de notas | `blockquote` para destacar algo importante, una precaución, una nota o un consejo | `.bq` más `.bq--important`, `.bq--warning`, `.bq--note` o `.bq--tip` |
| Botón | Ideal para combinar con Alpine.js | `.btn` |
| Tabla | Ya viene con estilo propio | `table` sin clase |

### Crea tu material con un agente

El trabajo repetitivo se hace más rápido con un agente. Para eso está la carpeta [`SKILL`](SKILL), que trae las instrucciones (`SKILL.md`) y la plantilla en blanco (`template.html`). Le enseña a tu agente a usar Tiza y a preparar el material de una unidad completa en un solo archivo.

> [!NOTE]
> Es un primer boceto, así que puede cambiar.

1. Descarga [`tiza.zip`](https://github.com/betorales/tiza/releases/latest/download/tiza.zip).
2. Cárgalo en tu aplicación de IA, en la sección de skills. No necesitas descomprimirlo.
3. Envíale los datos de la unidad:

```text
Carrera: Técnico en Enfermería
Asignatura: Farmacología
Aprendizajes esperados: <uno o varios>
Contenido: <todos los temas de la unidad>
Cantidad de actividades: 1 | 3 | 1
```

4. Revisa el resultado: el contenido, las actividades propuestas y los datos que hayan quedado como `Por completar`.
5. Agrega o edita encima, por tu cuenta o con el agente.

La cantidad de actividades corresponde a inicio, intermedias y final, en ese orden.

> [!TIP]
> Si modificas la skill, crea tu propio `.zip`: copia la carpeta `SKILL`, cámbiale el nombre a `tiza` y comprímela. Algunas aplicaciones piden que la carpeta se llame igual que la skill.

## Versiones

Revisa qué trae cada versión en el [CHANGELOG](CHANGELOG.md).

## Licencia

Tiza se distribuye bajo la licencia [MIT](LICENSE): puedes usarla, modificarla y compartirla libremente, siempre que conserves el aviso de licencia. Mermaid, Swiper, Alpine.js y KaTeX mantienen sus propias licencias.

**Hecho con ❤️ para docentes y estudiantes**