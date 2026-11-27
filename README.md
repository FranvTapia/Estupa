# Reporte de flujo · Estupa de la Iluminación

Reporte descriptivo del flujo de visitantes, generado a partir de las respuestas
del formulario de inscripción (Google Forms → Google Sheets). Se regenera solo
todos los días y se publica en GitHub Pages.

- `index.qmd` — el análisis (Quarto + R).
- `.github/workflows/reporte-diario.yml` — ejecución diaria automática.

---

## Configuración inicial (una sola vez)

### 1. Cuenta de servicio de Google (para leer la Sheet sin que sea pública)

1. Entra a <https://console.cloud.google.com/> y crea un proyecto (p. ej. `estupa-reporte`).
2. **APIs y servicios → Biblioteca** → busca **Google Sheets API** → **Habilitar**.
3. **IAM y administración → Cuentas de servicio → Crear cuenta de servicio**.
   Nombre: `lector-estupa`. No necesita roles; termina el asistente.
4. Abre la cuenta creada → pestaña **Claves → Agregar clave → Crear clave nueva → JSON**.
   Se descarga un archivo `.json`. **Guárdalo en un lugar seguro y no lo subas al repositorio.**
5. Copia el correo de la cuenta de servicio (algo como
   `lector-estupa@estupa-reporte.iam.gserviceaccount.com`).

### 2. Compartir la Google Sheet con la cuenta de servicio

Abre la Sheet de respuestas → **Compartir** → pega el correo de la cuenta de
servicio → permiso **Lector** → desmarca "Notificar" → **Compartir**.

Copia también el **ID de la hoja**: es la parte de la URL entre `/d/` y `/edit`:

```
https://docs.google.com/spreadsheets/d/ESTE_ES_EL_ID/edit#gid=0
```

### 3. Crear el repositorio en GitHub

1. Crea un repositorio nuevo, p. ej. `estupa-reporte`.
   - En el plan gratuito, GitHub Pages requiere que el repositorio sea **público**.
     El repositorio solo contiene código; los datos y credenciales no se suben.
2. Sube estos archivos (`index.qmd`, `README.md`, `.gitignore` y la carpeta `.github/`).

### 4. Cargar los secretos

En el repositorio: **Settings → Secrets and variables → Actions → New repository secret**.

| Nombre | Valor |
|---|---|
| `GSHEET_ID` | el ID de la hoja (paso 2) |
| `GOOGLE_SA_KEY` | **todo** el contenido del archivo `.json` (ábrelo con el Bloc de notas, copia y pega) |

### 5. Activar GitHub Pages

**Settings → Pages → Build and deployment → Source: GitHub Actions**.

### 6. Primera ejecución

**Actions → Reporte diario Estupa → Run workflow**. Al terminar (unos minutos la
primera vez, por la instalación de paquetes), el reporte queda en:

```
https://<tu-usuario>.github.io/estupa-reporte/
```

Ese es el link para compartir. Desde ahí se actualiza solo todos los días a las
20:00 (hora de Chile, verano) / 19:00 (invierno).

---

## Uso diario

No hay que hacer nada. Algunas cosas útiles:

- **Actualizar antes de la hora programada:** Actions → Reporte diario Estupa → Run workflow.
- **Cambiar la hora:** edita la línea `cron` en `.github/workflows/reporte-diario.yml`
  (está en UTC; Chile es UTC−3 en verano y UTC−4 en invierno).
- **Cambiar parámetros del análisis** (umbral de ±10 %, semanas a comparar, meses
  del gráfico semanal): sección "CONFIGURACIÓN" al inicio de `index.qmd`.
  Al hacer push, el reporte se regenera.
- **Si falla una ejecución,** GitHub te avisa por correo. Revisa el log en la pestaña Actions.

> ⚠️ En repositorios públicos, GitHub **desactiva los workflows programados si el
> repositorio no tiene actividad en 60 días**. Avisa por correo antes. Para
> reactivarlo basta con entrar a Actions y presionar "Enable workflow", o hacer
> cualquier commit.

## Correrlo en tu PC (opcional)

El `index.qmd` elige la fuente de datos así:

1. Si existe la variable de entorno `GSHEET_ID` → lee la Google Sheet.
2. Si existe `GSHEET_CSV_URL` → lee la Sheet publicada como CSV.
3. Si no hay ninguna → busca el Excel en `Desktop\Formulario Otzer Ling`.

Para leer la Sheet desde tu PC con la misma cuenta de servicio, agrega a tu
`.Renviron` (`usethis::edit_r_environ()`) y reinicia R:

```
GSHEET_ID=ESTE_ES_EL_ID
GOOGLE_APPLICATION_CREDENTIALS=C:/ruta/segura/lector-estupa.json
```

(Alternativa: sin el `.json`, corre una vez `googlesheets4::gs4_auth()` en la
consola de RStudio para autorizar con tu cuenta; luego el render reutiliza ese token.)

## Plan B: si no se puede compartir la Sheet con la cuenta de servicio

Si la cuenta de Google donde vive la Sheet bloquea compartir con correos
externos, se puede usar la Sheet publicada como CSV:

1. En la Sheet: **Archivo → Compartir → Publicar en la web** → pestaña de
   respuestas → formato **CSV** → Publicar. Copia la URL.
2. En GitHub crea el secreto `GSHEET_CSV_URL` con esa URL.
3. En el workflow, reemplaza la línea `GSHEET_ID: ${{ secrets.GSHEET_ID }}` por
   `GSHEET_CSV_URL: ${{ secrets.GSHEET_CSV_URL }}`.

Ojo: con esta opción, cualquier persona que tenga esa URL puede ver los datos crudos.
