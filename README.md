# Captura de sesión · IA en Farmacia Hospitalaria

Herramienta web ligera para capturar en vivo el contenido de una sesión estratégica
de diseño de roadmap de IA en un servicio de farmacia hospitalaria.

Sesión inaugural: **Hospital General Universitario Gregorio Marañón · 19 mayo 2026**.

## Qué hace

Una sola página HTML con 11 secciones para ir rellenando durante la sesión:
asistentes, encuadre, mapa de procesos, iniciativas existentes, bloqueos,
oportunidades IA, matriz Impacto × Viabilidad (auto-generada), top 5 canvas de
proyecto, roadmap a 3 horizontes, compromisos y notas libres.

- **Autoguardado** en el navegador (`localStorage`) cada pocos segundos.
- **Matriz visual** que se dibuja sola al introducir impacto / viabilidad / coste.
- **Exportar Markdown** → borrador del informe final, listo para pulir.
- **Exportar / Importar JSON** → respaldo y portabilidad entre equipos.
- **Reset** controlado (con confirmación).
- Sin backend. Sin dependencias. Sin red (salvo Google Fonts; offline también
  funciona con tipografía de sistema).

## Cómo desplegarlo en GitHub Pages

Tres formas. Elige la que prefieras.

### Opción A · web UI de GitHub (sin terminal)

1. Crea un repositorio nuevo en GitHub. Sugerencia: `ncompany-captura-sesion` (público o privado, indistinto).
2. Subir archivos: en la página del repo, **Add file → Upload files**. Arrastra `index.html` y `README.md`. Commit.
3. **Settings → Pages**. En *Source* elige `Deploy from a branch`. Branch: `main`, folder: `/ (root)`. Save.
4. Espera 30-60 s. GitHub te muestra arriba la URL: `https://<usuario>.github.io/ncompany-captura-sesion/`.
5. Abre esa URL y compruébala. Listo.

### Opción B · línea de comandos

```bash
# Inicializar repo local
git init
git add index.html README.md
git commit -m "Initial: captura de sesión"

# Conectar con remoto y subir (sustituye <usuario>)
git branch -M main
git remote add origin https://github.com/<usuario>/ncompany-captura-sesion.git
git push -u origin main
```

Después en GitHub → Settings → Pages, igual que en la opción A.

### Opción C · GitHub CLI

```bash
gh repo create ncompany-captura-sesion --public --source=. --remote=origin --push
gh api -X POST /repos/<usuario>/ncompany-captura-sesion/pages \
  -f source[branch]=main -f source[path]=/
```

## Uso en sesión

1. Abrir la URL en el portátil que vayas a usar.
2. Rellenar metadatos (sección 00) y asistentes (sección 01) al arrancar.
3. Ir saltando entre secciones con las pestañas de navegación según avanza la
   facilitación.
4. Al cerrar la sesión: **Exportar Markdown** y volcar al editor de texto para
   construir el informe final. **Exportar JSON** como respaldo.

## Privacidad

- Todos los datos viven en `localStorage` del navegador del usuario. No se
  envían a ningún servidor.
- Si vas a usar la herramienta con datos sensibles del hospital, considera
  hacer **Reset** al terminar y borrar el navegador, o trabajar en modo
  incógnito y exportar el JSON antes de cerrar.
- El único recurso externo son las fuentes de Google Fonts (Fraunces, IBM Plex
  Sans, JetBrains Mono). Si necesitas funcionamiento 100 % offline, puedes
  descargar las fuentes y servirlas localmente, o eliminar el bloque
  `<link href="https://fonts.googleapis.com/..."/>` del `<head>` — la página
  seguirá funcionando con tipografía de sistema.

## Personalizar para otro cliente

Edita en `index.html`:

- `<title>`, el bloque `<header>` (cliente, fecha, ubicación) y el `<footer>`.
- Los `options` de los `<select>` del schema (en el `<script>`, constante
  `SCHEMAS`) si quieres cambiar las áreas del servicio.
- El bloque `<style>` si necesitas otra paleta (variables CSS al inicio).

## Licencia

Uso interno NCompany. No redistribuir sin autorización.

---

NCompany · 2026
