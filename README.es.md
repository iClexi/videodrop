<p align="right"><a href="README.md">English</a></p>

<div align="center">

# VideoDrop Studio

### Descargas de YouTube, selección de fragmentos, subtítulos y seguimiento de conversiones.

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python_3.10+-1e3a8a?style=for-the-badge&logo=python&logoColor=white)
![yt-dlp](https://img.shields.io/badge/yt--dlp-c1121f?style=for-the-badge&logo=youtube&logoColor=white)
![ffmpeg](https://img.shields.io/badge/ffmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white)
![Vanilla JS](https://img.shields.io/badge/Vanilla_JS-f7df1e?style=for-the-badge&logo=javascript&logoColor=111827)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-30557c?style=for-the-badge&logo=postgresql&logoColor=white)
![SSE](https://img.shields.io/badge/Server--Sent_Events-111827?style=for-the-badge&logo=icloud&logoColor=white)

**Etiquetas** · `fastapi` · `yt-dlp` · `ffmpeg` · `youtube-downloader` · `captions` · `sse` · `admin-dashboard` · `self-hosted`

</div>

---

## Qué hace

VideoDrop Studio permite consultar la información de un vídeo, elegir la calidad de salida, descargar un archivo y extraer los subtítulos que aporta la fuente. Incluye selección de fragmentos, un panel de administración y opciones de historial y auditoría con PostgreSQL.

## Seguir una muestra de cuatro segundos

Usé un patrón de color local, un tono de prueba de 997 Hz y dos frases de subtítulos. Un adaptador de prueba proporcionó los metadatos y dirigió la descarga a un archivo del propio equipo. La dirección de ejemplo solo identificaba la prueba. No hubo conexión con YouTube. La aplicación realizó la conversión, comunicó el progreso y entregó el archivo.

### 1. Comprobar una dirección incompatible

Introduje `https://example.invalid/prueba`. La página mostró `Esa URL no parece de YouTube.` y no ofreció la conversión. La API también respondió con HTTP 400 al enviar a `/api/convert` una dirección inválida o un formato incompatible.

![Aviso debajo de la dirección incompatible](docs/invalid-url.png)

### 2. Revisar el origen y elegir un formato

Con la muestra cargada, comprobé la duración y alterné entre `Video` y `Audio`. La pestaña de vídeo ofreció 360p. Al volver al audio quedó seleccionada la opción MP3 de 320 kbps.

![Duración de la muestra y calidades de MP3](docs/format-selection.png)

### 3. Guardar y comprobar el resultado

Cuando apareció `Guardar archivo`, descargué el MP3 en el navegador y lo decodifiqué con FFmpeg. Conservó los cuatro segundos y el tono de prueba. Por separado, probé la API con MP3 a 192 kbps y MP4 a 360p. El MP4 coincidió byte por byte con el original. Después de la descarga, los trabajos salieron de la cola.

![Descarga disponible tras la conversión](docs/save-mp3.png)

### 4. Comparar los subtítulos

Las dos frases de la pista WebVTT aparecieron en `Texto extraído del video`. Esto comprueba la extracción de subtítulos. Un vídeo sin pista de texto requiere otra prueba.

![Texto recuperado de la pista WebVTT local](docs/captions.png)

## Uso habitual

- Pega una dirección de YouTube cuyo contenido tengas derecho a utilizar.
- Revisa el título, la miniatura, el canal, la duración y las calidades disponibles.
- Elige audio o vídeo y una calidad.
- Inicia la conversión con `yt-dlp` y `ffmpeg`.
- Sigue el progreso mediante eventos enviados por el servidor (SSE).
- Descarga el archivo generado.
- Consulta los subtítulos si la fuente los ofrece.
- Si el vídeo es largo, selecciona el fragmento que necesitas.

## Funciones

La aplicación ofrece MP3 con varias tasas de bits y MP4 según las calidades de origen. Permite trabajar por partes y consultar pistas de subtítulos. Almacena temporalmente los metadatos, comunica el progreso mediante SSE y limpia los archivos después de la descarga y durante las revisiones periódicas.

Incluye páginas de términos y privacidad, aceptación de condiciones, cuentas e historial opcionales, y un panel para revisar sesiones y actividad. El panel permite bloquear y desbloquear direcciones IP. La integración con reCAPTCHA v3 y Sentry requiere configuración.

## Tratamiento de datos

La telemetría del navegador y la actividad visible en administración deben explicarse en la interfaz y en los avisos legales. Usa los puntos de acceso documentados para la auditoría. Mantén fuera del repositorio las credenciales, secretos de sesión y administración, direcciones de bases de datos y datos de conexión a Sentry.

## Tecnologías

| Componente | Herramientas |
| --- | --- |
| Servidor | Python 3.10+, FastAPI, Uvicorn |
| Descargas | `yt-dlp` |
| Conversión | `ffmpeg` |
| Progreso | `StreamingResponse` de Starlette con SSE |
| Interfaz | Plantillas HTML, JavaScript y CSS |
| Persistencia | PostgreSQL opcional para auditoría |
| Prevención de abusos | reCAPTCHA v3 opcional, lista de IP administrativas y bloqueos |
| Despliegue | Servicio systemd detrás de un proxy inverso |

## Estructura del proyecto

```text
videodrop/
├── app/
│   ├── main.py              # Rutas y configuración de FastAPI
│   ├── audio_service.py     # yt-dlp, ffmpeg, tareas, fragmentos y limpieza
│   ├── audit_store.py       # Auditoría y administración opcionales con PostgreSQL
│   ├── templates/
│   │   ├── index.html
│   │   ├── admin.html
│   │   ├── account.html
│   │   ├── sentry.html
│   │   ├── terms.html
│   │   └── privacy.html
│   └── static/
│       ├── app.js
│       ├── admin.js
│       ├── account.js
│       └── style.css
├── deploy/
│   ├── audiodrop.service
│   ├── 006-audiodrop.conf
│   └── install.sh
├── requirements.txt
├── run.sh
├── docs/
├── README.es.md
└── README.md
```

## Rutas principales

| Método | Ruta | Función |
| --- | --- | --- |
| `GET` | `/` | Interfaz principal |
| `GET` | `/admin` | Panel de administración |
| `GET` | `/cuenta` | Panel de la cuenta |
| `GET` | `/terminos` | Términos |
| `GET` | `/privacidad` | Privacidad |
| `GET` | `/api/health` | Estado del servicio |
| `POST` | `/api/metadata` | Metadatos y formatos disponibles |
| `POST` | `/api/transcript` | Subtítulos disponibles |
| `POST` | `/api/convert` | Iniciar la conversión |
| `GET` | `/api/progress/{job_id}` | Progreso mediante SSE |
| `GET` | `/api/download/{job_id}` | Descargar y liberar el archivo |
| `GET` | `/api/admin/overview` | Resumen de actividad |
| `POST` | `/api/admin/block-ip` | Bloquear una IP |
| `POST` | `/api/admin/unblock-ip` | Desbloquear una IP |
| `POST` | `/api/admin/forget-client` | Retirar eventos asociados a la sesión |

## Desarrollo local

Usa Python 3.10 o posterior y comprueba que `ffmpeg` esté disponible en `PATH`. Desde la raíz del repositorio, en una consola POSIX, ejecuta estas instrucciones.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --app-dir app --host 127.0.0.1 --port 3400
```

Abre `http://127.0.0.1:3400` y comprueba `/api/health`. El comando anterior con `app.main:app` produjo `ModuleNotFoundError: No module named 'audio_service'`. Al añadir `--app-dir app`, Uvicorn encontró los módulos de la misma carpeta. Tanto el inicio como la ruta de estado respondieron con HTTP 200. El puerto de la guía es un ejemplo. La prueba utilizó un puerto local libre.

## Entorno

Esta copia no contiene `.env.example`. El inicio local básico funciona sin credenciales. Configura las opciones adicionales en el entorno del proceso o en un archivo de servicio protegido fuera de Git.

| Variable | Función |
| --- | --- |
| `AUDIODROP_PORT` | Puerto HTTP del script de arranque. |
| `AUDIODROP_WORK_DIR` | Carpeta temporal de los trabajos. |
| `AUDIODROP_MAX_DURATION` | Duración de cada fragmento en segundos. |
| `AUDIODROP_ADMIN_IP` | IP de administración o dirección interna de confianza. |
| `AUDIODROP_ADMIN_ENTRY_SECRET` | Secreto opcional de acceso administrativo. Debe quedar fuera de Git. |
| `AUDIODROP_DATABASE_URL` | Conexión opcional a PostgreSQL para auditoría, historial y bloqueos. |
| `AUDIODROP_RECAPTCHA_*` | Configuración opcional de reCAPTCHA v3. |
| `AUDIODROP_SENTRY_*` | Configuración opcional de Sentry. |

No incluyas en Git archivos `.env` con valores, claves, direcciones de conexión ni tokens de túneles.

## Despliegue

La carpeta `deploy` contiene una unidad de systemd, una plantilla de proxy inverso y un instalador para trabajar sin Docker.

1. Instala Python, `ffmpeg` y las dependencias de la aplicación.
2. Copia la aplicación al directorio de ejecución.
3. Guarda los secretos en un archivo protegido fuera de Git.
4. Inicia o reinicia `audiodrop.service`.
5. Verifica `/api/health`.
6. Revisa en los registros los errores de descarga, de permisos o de acceso a `ffmpeg`.

Para SSE, configura el proxy para transmitir el progreso sin acumular los eventos y permite tiempos de lectura suficientes para las conversiones.

## Rendimiento

Los metadatos permanecen brevemente en memoria. `yt-dlp` descarga varios fragmentos DASH en paralelo. Cuando es posible, el vídeo se empaqueta sin volver a codificarlo y el modo de audio procesa solo el sonido. Se reducen actualizaciones repetidas de SSE. Los resultados se limpian tras la descarga y durante las revisiones periódicas.

## Seguridad

Ejecuta el servicio sin privilegios de administrador. Se filtran los nombres de archivo y se validan las direcciones. Los vídeos privados o no disponibles generan avisos. Los archivos son temporales y conviene guardarlos mientras estén disponibles. Limita el panel de administración mediante la red y la configuración del servicio. reCAPTCHA es opcional y solo se activa al configurarlo.

## Licencia

Haz un uso responsable. Respeta los derechos de los propietarios del contenido y las condiciones de los servicios que utilices.
