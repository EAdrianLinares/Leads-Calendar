# Demo pública: Leads desde Calendar

Esta carpeta es un sitio web estático listo para publicar. Es la misma app, con datos ficticios.
No se conecta a Google, no pide iniciar sesión y no contiene datos reales. Lo que cambie
quien la pruebe queda solo en su navegador, y el botón **Restablecer datos** vuelve al ejemplo.

Archivos:
- `index.html`: la demo completa, en un solo archivo.
- `render.yaml`: la configuración para Render (opcional).

## 1. Subir la carpeta a GitHub

Render publica sitios estáticos desde un repositorio de Git; no permite subir los archivos a mano.

1. En GitHub, crea un repositorio nuevo, por ejemplo `leads-demo`. Puede ser privado.
2. Pulsa **uploading an existing file** y arrastra `index.html`, `render.yaml` y este `README.md`.
3. Pulsa **Commit changes**.

## 2. Crear el sitio en Render

1. Entra a dashboard.render.com, pulsa **New** y elige **Static Site**.
2. Conecta tu cuenta de GitHub si te lo pide y elige el repositorio `leads-demo`.
3. Completa así:
   - **Name:** leads-demo
   - **Branch:** main
   - **Build Command:** déjalo vacío o escribe `echo ok`
   - **Publish Directory:** `.` (un punto)
4. Pulsa **Create Static Site**. En uno o dos minutos queda en una dirección como
   `https://leads-demo.onrender.com`. Ábrela para comprobar que funciona.

Los sitios estáticos de Render son gratis. Cada vez que cambies algo en el repositorio, Render lo vuelve a publicar solo.

## 3. Ponerlo en un subdominio (demo.TU-DOMINIO.com)

1. En Render, dentro del sitio, ve a **Settings → Custom Domains → Add Custom Domain**
   y escribe `demo.TU-DOMINIO.com`.
2. En el panel donde administras el DNS de tu dominio (GoDaddy, Cloudflare, Hostinger, etc.)
   crea este registro:

   | Tipo  | Nombre / Host | Valor / Apunta a              |
   |-------|---------------|-------------------------------|
   | CNAME | `demo`        | `leads-demo.onrender.com`     |

   Usa la dirección exacta que te muestra Render. Si existe un registro **AAAA** para `demo`, bórralo.
   En Cloudflare, deja la nube en gris (**DNS only**) hasta que Render verifique el dominio.
3. Vuelve a Render y pulsa **Verify**. El cambio de DNS puede tardar desde minutos hasta unas horas.
   Render activa el candado HTTPS automáticamente.

## 4. Enlazarla desde tu página web

Botón o enlace:

```html
<a href="https://demo.TU-DOMINIO.com" target="_blank" rel="noopener">Ver demo</a>
```

O incrustada dentro de una página (bloque "HTML personalizado" en WordPress, Wix, etc.):

```html
<iframe src="https://demo.TU-DOMINIO.com" title="Demo Leads desde Calendar"
  style="width:100%;height:820px;border:0;border-radius:12px" loading="lazy"></iframe>
```

## Actualizar la demo

Si la app cambia, se regenera `index.html` desde la app real y se sube de nuevo al repositorio
(GitHub → el archivo → editar o volver a subir). Render publica la versión nueva sola.
