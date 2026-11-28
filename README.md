# Análisis de precios de portátiles (Ktronix)

Proyecto académico del curso Programación para Análisis de Datos (Institución Universitaria Digital de Antioquia). Extrae con Selenium los productos de la categoría de portátiles de Ktronix, los limpia y los analiza en un notebook. GitHub Actions automatiza las pruebas, la publicación del informe y una consulta programada que guarda un CSV fechado y genera un tablero HTML (`dashboard.html`). Los precios y la disponibilidad pueden cambiar: cada resultado describe solo la fecha de su consulta.

- Informe publicado: https://samu975.github.io/PPanalisisDatos/
- Dashboard (vista renderizada): https://htmlpreview.github.io/?https://github.com/samu975/PPanalisisDatos/blob/main/dashboard.html
- Ejecuciones de GitHub Actions: https://github.com/samu975/PPanalisisDatos/actions

## Estructura

```text
.github/workflows/ci.yml           Integración continua (push, pull request, manual)
.github/workflows/pages.yml        Publicación del informe en GitHub Pages (push a main, manual)
.github/workflows/seguimiento.yml  Consulta y dashboard (manual, cambio del flujo, 2 de diciembre de 2026)
seguimiento/actualizar.py          Extracción con Selenium, validaciones, CSV y dashboard
transformaciones.py                Funciones de limpieza: precios, porcentajes y marcas
tests/                             Cinco pruebas con unittest (limpieza y dashboard)
datos/                             CSV de cada consulta automatizada (ktronix_AAAA-MM-DD.csv)
dashboard.html                     Tablero de la última consulta
Rosero_Samuel_Rico_Braian_Analizando_EA1.ipynb   Notebook de análisis
requirements.txt                   Dependencias
```

## Instalación

Se requiere Python 3.12, Chrome o Chromium y acceso a internet.

```bash
git clone https://github.com/samu975/PPanalisisDatos
cd PPanalisisDatos
python -m venv .venv
source .venv/bin/activate  # En Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Selenium requiere un navegador compatible; Selenium Manager intenta obtener el controlador adecuado. En Google Colab, clona el repositorio, instala `requirements.txt` y ejecuta desde la carpeta clonada para que Python encuentre `transformaciones.py`.

## Uso

Pruebas (no realizan solicitudes a Ktronix):

```bash
python -m unittest discover -s tests -v
```

Notebook de análisis:

```bash
jupyter notebook Rosero_Samuel_Rico_Braian_Analizando_EA1.ipynb
```

Si no se dispone del comando `jupyter notebook`, abre el archivo en JupyterLab o Google Colab. El CSV que genera el notebook (`ktronix_portatiles_*.csv`) es local y `.gitignore` lo excluye del repositorio.

Consulta y dashboard desde la terminal:

```bash
PYTHONPATH=. python seguimiento/actualizar.py
# PowerShell: $env:PYTHONPATH="."; python seguimiento/actualizar.py
```

Escribe `datos/ktronix_AAAA-MM-DD.csv` y `dashboard.html`; una nueva consulta el mismo día reemplaza el CSV de ese día. Para ver el tablero, abre `dashboard.html` en un navegador o usa el enlace de vista renderizada. Consulta las reglas de acceso del sitio antes de ejecutar la extracción.

## Automatización (GitHub Actions)

| Flujo | Eventos | Qué hace | Permisos |
|---|---|---|---|
| `ci.yml` | push, pull request, manual | Instala dependencias, valida la estructura del notebook, ejecuta las pruebas y comprueba la conversión a HTML | `contents: read` |
| `pages.yml` | push a `main`, manual | Repite las verificaciones, genera `_site/index.html` y, solo si todo pasa, lo publica en Pages | `contents: read`, `pages: write`, `id-token: write` |
| `seguimiento.yml` | manual, push a `main` que modifique el propio flujo, cron `0 14 2 12 *` | Consulta Ktronix, valida y guarda el CSV y `dashboard.html` con un commit automático | `contents: write` |

Detalles de `seguimiento.yml`:

- El cron corresponde al 2 de diciembre a las 14:00 UTC (09:00 en Colombia). Como se repite cada año, el primer paso compara la fecha de Colombia con `2026-12-02` y detiene las ejecuciones programadas de otros años. Las ejecuciones manuales no tienen esa restricción.
- La extracción comprueba campos, duplicados y una cobertura mínima del 95 % frente al contador de la tienda. Si falla, el flujo se detiene y no guarda datos.
- El commit automático usa la identidad `github-actions[bot]` y el `GITHUB_TOKEN` del flujo; no se usan secretos ni variables de entorno propias. Un commit hecho con ese token no inicia otros flujos, por eso la consulta no dispara la CI ni Pages.
- Las ejecuciones programadas pueden retrasarse o fallar si cambia el sitio. Los términos de Ktronix restringen el acceso automatizado; el uso se limita a consultas académicas.

Pruebas automatizadas: `tests/test_transformaciones.py` (precios, porcentajes, marcas y alias) y `tests/test_dashboard.py` (fecha, escape del contenido y ausencia del artículo destacado).

## Despliegue

1. En **Settings → Pages → Build and deployment**, seleccionar **GitHub Actions** como fuente.
2. En **Settings → Actions → General → Workflow permissions**, permitir **Read and write permissions**, necesario para que `seguimiento.yml` haga push del resultado.
3. Cada push a `main` ejecuta `pages.yml`: el trabajo `desplegar` depende de `verificar-y-generar`, por lo que un fallo en las verificaciones impide publicar. El informe queda en https://samu975.github.io/PPanalisisDatos/.
4. Pages publica el notebook convertido a HTML con sus salidas guardadas; no ejecuta la extracción. El dashboard se guarda en `main` y se consulta con el enlace de vista renderizada o descargando `dashboard.html`.

## Flujo de trabajo del equipo

1. Crear una rama para cada cambio y abrir un pull request hacia `main`.
2. Revisar el pull request y sus comprobaciones antes de integrarlo. Para exigirlas, configurar la protección de `main`; el archivo de flujo por sí solo no impide integrar cambios con fallos.
3. Para actualizar el informe, ejecutar el notebook en un entorno preparado, revisar los resultados y guardar el notebook antes de enviar el cambio.

## Autores

Samuel Fernando Rosero Carrera y Braian David Rico Loaiza.
