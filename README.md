# Figuras editoriales — de la reflexión de la doble página

*Las figuras editoriales leídas en la reflexión de la doble página.*

Sitio web de **2003** (archivos fechados entre enero de 2003 y marzo de 2004), hecho en la
[Escuela de Arquitectura y Diseño](https://www.ead.pucv.cl/) de la Pontificia Universidad
Católica de Valparaíso. Es una reflexión formal sobre el oficio gráfico, publicada como una
edición digital que se lee **en doble página**.

En línea: [herbertspencer.net/dp-v1](http://herbertspencer.net/dp-v1/)

Esta es la **primera versión** del proyecto. Una versión posterior está en
[herbertspencer.net/dp-old](http://herbertspencer.net/dp-old/).

## La idea

> El oficio gráfico se propone fijar un contraste legible, cristalizar el relato del mundo
> desde una recreación a partir de secuencias y relaciones poéticas que refieren al lector
> a una determinada temporalidad.

La pantalla se divide en dos páginas, izquierda y derecha, como un libro con un
"hiper-lomo". Las dos se leen a la vez, y cada una tiene que valer por sí sola. El sitio
tiene **dos índices**, es decir, dos maneras de entender el todo:

- **Índice izquierdo:** capítulos y temas, de lo general a lo particular: *textos*,
  *materias*, *ediciones impresas*, *obras en la extensión*, *ediciones digitales* y
  *colofón*.
- **Índice derecho:** una sola frase (la cita de arriba) en la que cada fragmento abre una
  página.

## Estructura

```
index.html          frameset: navegación arriba + doble página (izq / der)
pags/auxi/          navegación (nav.html) y portadas (port01, port02)
pags/izq/           índice izquierdo: capítulos
pags/der/           páginas de contenido que se abren en el marco derecho
imag/               imágenes, animaciones Flash (.swf) y un video QuickTime (.mov)
css/                estilos tipográficos
Templates/          plantillas originales de Dreamweaver (.dwt)
```

## Cómo verlo hoy

El sitio usa marcos (`<frameset>`), Flash 6 y QuickTime 4, y se diseñó para
Internet Explorer 5 en pantallas de 1024×768. Para que funcione en navegadores actuales:

- **Flash:** las páginas que traen `.swf` cargan [Ruffle](https://ruffle.rs), un emulador de
  Flash escrito en Rust/WebAssembly. Se carga desde el CDN de unpkg con reproducción
  automática (`autoplay: "on"`) y sin la pantalla de inicio.
- **Marcos:** los navegadores modernos todavía los muestran.
- **QuickTime:** `imag/obras_ext/2001/cartelas.mov` (incrustado en
  `pags/der/obras_ext/cartelas2001.html`) no se reproduce en navegadores actuales. Habría que
  convertirlo a MP4 y usar `<video>`.

Para abrirlo en local, sírvelo por HTTP (Ruffle no funciona con `file://`):

```sh
python3 -m http.server
# http://localhost:8000
```

## Notas

El HTML y los textos se conservan como estaban, con la codificación original
(`iso-8859-1`). El único cambio es el script de Ruffle, insertado en el `<head>` de las
páginas que usan Flash.
