# Tiza Changelog

## v1.1.0

**29 de diciembre de 2026**

### Novedades

- **Fórmulas matemáticas con KaTeX**: escríbelas en línea con el texto, con `\( … \)`, o centradas en su propia línea, con `$$ … $$`. Ya viene incluido en la plantilla en blanco. En pantallas pequeñas, las fórmulas largas se deslizan hacia el lado, como las tablas.
- **Guía interactiva**: nueva sección que muestra cómo usar KaTeX.
- **Skill para agentes de IA**: ahora sabe cuándo y cómo incluir fórmulas en una clase.

## v1.0.1

**26 de diciembre de 2026**

### Correcciones

- **Diagramas en celulares en horizontal**: los diagramas de Mermaid en `.text-object-1x1` y `.text-object-16x9` se cortaban al girar el teléfono. Ahora usan todo el ancho disponible, se ven completos y quedan centrados.

## v1.0.0

**26 de diciembre de 2026**

¡Estamos vivos! Luego de mucho tira y afloja con el diseño, las tecnologías y otros, podemos decir que es una plantilla operativa y lista para que cualquier docente la utilice en la creación de clases.

### Incluye

- **Guía interactiva** (`index.html`): muestra cada bloque y trae códigos listos para copiar.
- **Plantilla en blanco** (`SKILL/template.html`): para comenzar una clase desde cero.
- **Estructura de clase**: información básica, aprendizajes esperados y objetivos, actividades de inicio, intermedias y de cierre, e ideas de cierre.
- **Texto + objeto** en tres formatos: 1:1, 16:9 y 9:16. En el 1:1, el texto rodea al objeto en pantallas grandes.
- **Componentes**: cuadros de notas, botón y tabla.
- **Herramientas integradas**: Mermaid, Swiper y Alpine.js.
- **Diseño adaptable** a celulares y proyectores, con modo claro y oscuro según el sistema.
- **Skill para agentes de IA** (primer boceto): prepara el material de una unidad completa.

### Limitaciones conocidas

- Necesita conexión a internet, porque las librerías se cargan desde CDN.
- La skill es un primer boceto: revisa siempre el contenido que genere tu agente.