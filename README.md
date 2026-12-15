# Solicitud de EPP

Aplicación web móvil para solicitar Equipos de Protección Personal.

## Publicación en GitHub Pages

1. Abra **Settings** → **Pages**.
2. En **Source**, seleccione **Deploy from a branch**.
3. Seleccione la rama `main` y la carpeta `/ (root)`.
4. Guarde los cambios.

## Modo de demostración

Si `APPS_SCRIPT_URL` está vacío, la aplicación usa datos locales de ejemplo.

- DNI de prueba: `12345678`
- El Google Sheet configurado usa las hojas `Personal` y `EPP`.

## Configuración

En `index.html`, edite el objeto `CONFIG`:

- `SHEET_ID`: ID del Google Sheet.
- `APPS_SCRIPT_URL`: URL de despliegue de Apps Script para guardar pedidos.
- `HOJA_PERSONAL`: nombre de la hoja de trabajadores.
- `HOJA_EPP`: nombre de la hoja de equipos.
