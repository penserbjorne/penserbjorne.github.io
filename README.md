# penserbjorne.com

Sitio web personal de Paul Aguilar (Æsahættr Penserbjorne), publicado en
<https://penserbjorne.com>.

Está hecho con [Jekyll](https://jekyllrb.com/) y el tema
[Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy). El tema se instala
como gem (`jekyll-theme-chirpy` en el `Gemfile`), así que en este repo solo
están el contenido y la configuración. GitHub Actions compila y publica el
sitio en GitHub Pages cada vez que se hace push a `master`.

## Contenido

- [Estructura del repo](#estructura-del-repo)
- [Preparar un equipo nuevo](#preparar-un-equipo-nuevo)
- [Ver el sitio en local](#ver-el-sitio-en-local)
- [Hacer cambios](#hacer-cambios)
- [Publicar](#publicar)
- [Mantenimiento](#mantenimiento)
- [Problemas comunes](#problemas-comunes)

## Estructura del repo

| Ruta | Qué contiene |
| --- | --- |
| `_config.yml` | Configuración del sitio: título, idioma, autor, avatar, redes, comentarios, analítica. |
| `_posts/` | Entradas del blog, un archivo Markdown por entrada. |
| `_tabs/` | Páginas fijas del menú lateral (About, Contact, Archives, Categories, Tags). |
| `_data/contact.yml` | Íconos de contacto que salen al pie del menú lateral. |
| `_data/share.yml` | Botones para compartir entradas. |
| `assets/img/` | Imágenes del sitio (avatar, imágenes de entradas, favicons). |
| `_plugins/` | Plugin que calcula la fecha de última modificación de cada entrada a partir de git. |
| `tools/` | Scripts para levantar el sitio (`run.sh`) y probarlo (`test.sh`). |
| `.github/workflows/pages-deploy.yml` | Workflow que compila, prueba y publica el sitio. |
| `CNAME` | Dominio propio (`penserbjorne.com`). No borrar. |
| `Gemfile` | Dependencias de Ruby (tema Chirpy y html-proofer). |

## Preparar un equipo nuevo

Estos pasos se hacen una sola vez por equipo.

### 1. Instalar Ruby y Bundler

En Ubuntu, Pop!_OS o Debian:

```bash
sudo apt update
sudo apt install ruby-full ruby-bundler build-essential zlib1g-dev git
```

Comprueba que quedaron instalados:

```bash
ruby -v     # 3.1 o mayor
bundle -v
```

En otros sistemas, sigue la
[guía de instalación de Jekyll](https://jekyllrb.com/docs/installation/) y
después instala Bundler con `gem install bundler`.

### 2. Clonar el repo

Con SSH (necesitas una llave SSH registrada en tu cuenta de GitHub):

```bash
git clone git@github.com:penserbjorne/penserbjorne.github.io.git
cd penserbjorne.github.io
```

### 3. Instalar las dependencias del sitio

```bash
bundle config set --local path vendor/bundle
bundle install
```

`path vendor/bundle` instala las gems dentro del proyecto, así que no hace
falta `sudo` y no se mezclan con las del sistema. La carpeta `vendor/` está en
el `.gitignore`.

Vuelve a correr `bundle install` cada vez que cambie el `Gemfile`.

## Ver el sitio en local

```bash
bash tools/run.sh
```

Abre <http://127.0.0.1:4000>. Jekyll recompila el sitio cada vez que guardas
un archivo; recarga el navegador para ver el cambio. Para detenerlo, usa
`Ctrl+C`.

Los cambios en `_config.yml` **no** se recargan solos: detén el servidor y
vuelve a levantarlo.

Otras formas de correrlo:

```bash
bash tools/run.sh -p           # modo producción, igual que en GitHub
bash tools/run.sh -H 0.0.0.0   # accesible desde otros equipos de tu red
bash tools/test.sh             # compila y revisa enlaces rotos (lo mismo que corre el workflow)
```

Corre `bash tools/test.sh` antes de publicar. Si falla en local, también va a
fallar en GitHub y el sitio no se va a actualizar.

## Hacer cambios

### Escribir una entrada nueva

Crea un archivo en `_posts/` con el nombre `AAAA-MM-DD-titulo-en-minusculas.md`,
por ejemplo `_posts/2026-12-01-mi-entrada.md`:

```markdown
---
title: "Título de la entrada"
date: 2026-12-01 10:00:00 -0600
description: "Resumen corto que sale en la portada y en buscadores."
categories: [Seguridad, Herramientas]
tags: [linux, forense]
---

Texto de la entrada en Markdown.
```

- **`date`** debe incluir la zona horaria (`-0600` para la Ciudad de México).
  Si la fecha está en el futuro, Jekyll no publica la entrada.
- **`categories`** acepta hasta dos niveles: categoría y subcategoría.
- **`tags`** van en minúsculas.
- La URL de la entrada queda como `/posts/<titulo-del-archivo>/`.

Front matter opcional que suele servir:

```yaml
pin: true          # fija la entrada al inicio de la portada
toc: false         # oculta la tabla de contenido
comments: false    # desactiva los comentarios en esta entrada
math: true         # activa fórmulas con MathJax
mermaid: true      # activa diagramas Mermaid
image:
  path: /assets/img/posts/mi-entrada/portada.png
  alt: Descripción de la imagen
```

Para borradores, crea la carpeta `_drafts/` y pon ahí el archivo sin fecha en
el nombre (`_drafts/mi-borrador.md`). No se publica. Para verlo en local:

```bash
bundle exec jekyll s --drafts
```

Toda la sintaxis disponible (avisos, bloques de código con nombre de archivo,
imágenes con tamaño, etc.) está en la
[guía de escritura de Chirpy](https://chirpy.cotes.page/posts/write-a-new-post/).

### Imágenes

Guarda las imágenes en `assets/img/`. Para las de entradas, usa una carpeta
por entrada:

```text
assets/img/posts/2026-12-01-mi-entrada/captura.png
```

Y enlázalas con ruta absoluta:

```markdown
![Descripción de la imagen](/assets/img/posts/2026-12-01-mi-entrada/captura.png)
```

Antes de subir capturas de pantalla, revisa que no muestren datos personales
o sensibles y quítales los metadatos (por ejemplo con `exiftool -all= archivo.png`).

### Editar páginas fijas

- About: `_tabs/about.md`
- Contacto: `_tabs/contact.md`

Para agregar una página nueva al menú lateral, crea un archivo en `_tabs/`:

```markdown
---
icon: fas fa-flask      # ícono de https://fontawesome.com/icons
order: 6                # posición en el menú
---

Contenido de la página.
```

La URL queda como `/<nombre-del-archivo>/`.

### Configuración general

Todo está en `_config.yml`: título, subtítulo (`tagline`), descripción,
nombre y correo del autor, avatar, enlaces sociales, tema claro u oscuro
(`theme_mode`), comentarios y analítica. Los íconos de contacto del menú
lateral se editan en `_data/contact.yml`.

## Publicar

El sitio se publica solo al hacer push a `master`.

```bash
git pull                      # trae primero los cambios hechos en otros equipos
bash tools/test.sh            # revisa que compile y no haya enlaces rotos
git add -A
git commit -m "Nueva entrada: título"
git push
```

Después del push:

1. Ve a la pestaña **Actions** del repo en GitHub y espera a que el workflow
   *Build and Deploy* termine en verde (1 o 2 minutos).
2. Abre <https://penserbjorne.com>. Si no ves el cambio, recarga sin caché
   (`Ctrl+Shift+R`).

Si el workflow falla, abre la ejecución en Actions para ver el error; casi
siempre es un enlace roto que detecta html-proofer.

Para cambios grandes conviene trabajar en una rama, revisar y luego hacer
merge a `master`:

```bash
git switch -c mi-cambio
# ...cambios y commits...
git push -u origin mi-cambio
# abre un pull request en GitHub y haz merge a master
```

### Configuración de GitHub Pages

Esto ya está hecho; solo hay que revisarlo si el sitio deja de publicarse.

En GitHub, *Settings → Pages*:

- **Build and deployment → Source:** `GitHub Actions`
- **Custom domain:** `penserbjorne.com`
- **Enforce HTTPS:** activado

## Mantenimiento

### Actualizar el tema y las dependencias

```bash
bundle update
bash tools/run.sh   # revisa que todo se vea bien
```

El `Gemfile` fija Chirpy a la versión `~> 7.6` (cualquier 7.x a partir de 7.6).
Para pasar a una versión mayor (por ejemplo 8.0), cambia esa línea, corre
`bundle update` y revisa las
[notas de la versión](https://github.com/cotes2020/jekyll-theme-chirpy/releases):
a veces piden cambios en `_config.yml` o en los archivos del starter.

`Gemfile.lock` no se sube al repo; GitHub Actions resuelve las versiones en
cada compilación.

### Personalizar el diseño del tema

Como el tema viene en una gem, sus archivos no están en el repo. Para cambiar
un layout o un estilo, copia el archivo desde la gem a la misma ruta en este
repo y edítalo ahí; Jekyll usa la copia local en lugar de la del tema. Para
ver dónde está la gem:

```bash
bundle info --path jekyll-theme-chirpy
```

Cada archivo copiado hay que revisarlo a mano al actualizar el tema.

## Problemas comunes

**`bundle: command not found`**
Falta Bundler: `sudo apt install ruby-bundler`.

**Error al compilar extensiones nativas durante `bundle install`**
Faltan herramientas de compilación:
`sudo apt install build-essential zlib1g-dev ruby-dev`.

**`Address already in use` al levantar el servidor**
Ya hay otro Jekyll corriendo en el puerto 4000. Detenlo, o usa otro puerto:
`bundle exec jekyll s -P 4001`.

**Una entrada nueva no aparece**
Revisa que el nombre del archivo empiece con la fecha (`AAAA-MM-DD-`), que el
front matter esté bien cerrado con `---` y que `date` no esté en el futuro.

**El sitio se ve sin estilos en local**
Borra la caché y vuelve a levantarlo:
`rm -rf _site .jekyll-cache && bash tools/run.sh`.
