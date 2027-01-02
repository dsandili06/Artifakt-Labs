# 🔍 Meta Lab WriteUp – Forensics (Blue Team Labs Online)

## 🧩 Escenario del Laboratorio

**Contexto**: Un prófugo publicó las imágenes adjuntas con la frase "I'm roaming free. You will never catch me".

**Objetivo**: Analizar las imágenes para demostrarle que se equivoca y averiguar dónde podría estar.

**Herramientas**: ExifTool, Google Reverse Image Search.

## 📋 Preguntas del Laboratorio & Respuestas

### 1. Modelo de la cámara

**Q1.** What is the camera model?

En este apartado vamos a hacer un uso común de la herramienta **ExifTool** para hacer una lectura de los metadatos de las fotos.  
Comando utilizado:  
`exiftool uploaded_1.JPG`

En uno de los metadatos, nos dan la data del modelo de la cámara usada para sacar la foto.

<img width="945" height="676" alt="Salida de ExifTool para uploaded_1.JPG con Canon EOS 550D como modelo de cámara" src="https://dsandili06.github.io/investigations/meta/meta-camara.webp" />

> **R:** `Canon EOS 550D`

### 2. Fecha de la foto

**Q2.** When was the picture taken?

En la misma foto, podemos visualizar el **Create Date**, el cual nos indica la fecha y hora exacta en la que se tomó dicha foto.

<img width="943" height="676" alt="Salida de ExifTool con el campo Create Date en 2021:11:02 13:20:23" src="https://dsandili06.github.io/investigations/meta/meta-fecha.webp" />

> **R:** `2021:11:02 13:20:23`

### 3. Comentario en los metadatos

**Q3.** What does the comment on the first image says?

Acá, si bajamos en el listado de metadatos de la foto, encontramos que hay un comentario: *"relying on altered metadata to catch me?"*

Hace referencia a que estamos revisando metadatos "alterados" para intentar atraparlo xd.

<img width="944" height="791" alt="Salida de ExifTool con el campo Comment: relying on altered metadata to catch me?" src="https://dsandili06.github.io/investigations/meta/meta-comentario.webp" />

> **R:** `relying on altered metadata to catch me?`

### 4. Ciudad donde podría estar

**Q4.** Where could the criminal be?

Para conseguir dar con el paradero de este criminal vamos a hacer un **reverse image search** con el motor de Google.

Subimos la foto al motor de Google y en **Visual matches** vemos que coincide con **Kathmandu Durbar Square**, dándonos así la respuesta sobre la ciudad.

<img width="799" height="770" alt="Resultados de Google para la foto con Kathmandu Durbar Square de Wikipedia entre las coincidencias" src="https://dsandili06.github.io/investigations/meta/meta-coincidencias.webp" />

<img width="892" height="355" alt="Ficha de Google de Kathmandu Durbar Square, una plaza en Kathmandu, Nepal" src="https://dsandili06.github.io/investigations/meta/meta-ciudad.webp" />

> **R:** `Kathmandu`

## 🔬 Herramientas Utilizadas

**Análisis de Metadatos**

- **ExifTool**: Camera Model Name, Create Date, Comment

**OSINT**

- **Google Reverse Image Search**: Visual matches
