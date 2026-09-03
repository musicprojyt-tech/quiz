# El sitio del QR — `musicprojyt-tech.github.io/quiz`

El marcador que abre el QR de cada vídeo de quiz. **Vive en este repo pero se publica en
otro**: GitHub Pages sirve `github.com/musicprojyt-tech/quiz`, y esta carpeta es su fuente.

```
index.html   todo el sitio: HTML + CSS + JS en un archivo, sin dependencias ni build
q/<qid>.json lo que el marcador necesita de cada quiz (lo escribe publicar_quiz_web.py)
q/index.json la lista de lo publicado, para la portada
.nojekyll    que Pages sirva los archivos tal cual, sin pasarlos por Jekyll
```

## Publicar un quiz nuevo

```bash
python3 estudio/tareas/publicar_quiz_web.py <qid>
```

Lee `~/pipeline/quiz/03_banco_aprobado/<qid>.json` y escribe `q/<qid>.json` aquí. Es
idempotente: correrlo dos veces no cambia nada. `--todos` hace todos los bancos aprobados.

Después hay que **subirlo**, que es un paso aparte porque el sitio es otro repo:

```bash
git subtree push --prefix=web/quiz sitio main
```

(`sitio` es el remoto; cómo se crea está en `docs/operations/USER_ACTION_REQUIRED.md`.)

⚠️ **El QR del vídeo se genera con la URL, no con el JSON.** Si publicas el vídeo antes de
subir el sitio, el QR de ese vídeo lleva a un «ese quiz no está aquí» hasta que subas. El
orden es: aprobar banco → `publicar_quiz_web.py` → `git subtree push` → renderizar → publicar.

## Lo que este sitio NO hace, a propósito

- **No muestra las preguntas.** Están en el vídeo. Aquí solo se toca A/B/C/D.
- **No dice si acertaste** hasta el final: el reveal es del vídeo.
- **No guarda nada fuera de tu navegador.** Sin servidor, sin cuentas, sin analítica; el
  progreso vive en `localStorage`. Por eso el marcador no puede ser «en vivo» ni comparar
  puntajes entre personas: no hay dónde.
- **Las claves están en base64 y eso no es seguridad.** Con la consola se leen en diez
  segundos, y con cuatro opciones ni un hash lo evitaría (se prueban las cuatro). No hay
  premio ni ranking: el marcador es de honor.

## Probarlo en local

```bash
python3 -m http.server 8791 --directory web/quiz
```

Y abrir `http://localhost:8791/?q=<qid>`. Hace falta un servidor: con `file://` el `fetch`
del JSON lo bloquea el navegador.

Los tests están en `estudio/panel/tests/test_publicar_quiz_web.py` (el contrato del JSON, que
no se filtre ningún campo interno del banco, y que el HTML y el JSON hablen de lo mismo).
