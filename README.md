# Joan Orobio — Sitio personal

Portafolio bilingüe (ES/EN) de **Ingeniero de Aprendizaje Automático** y **Científico de Datos**, con servicio secundario de páginas web. Publicado en https://joanorobio.com.

## Estructura

- `site/index.html`: página única (hero, roles, proyectos ML, experiencia, stack, trabajo web, planes, contacto).
- `site/script.js`: textos ES/EN (`translations`), cambio de idioma, menú móvil y revelado al hacer scroll.
- `site/styles.css`: estilos.
- `site/cv/`: carpeta del CV. El PDF debe llamarse `Joan-Orobio-CV.pdf` (ver `site/cv/README.txt`).
- `site/assets/`: imágenes en WebP/AVIF/JPG y favicon.

Para regenerar las imágenes optimizadas, usa un script con `sharp` fuera de `site/` (la carpeta `_imgtools/` está ignorada en git).

## Ver en local

Abre `site/index.html` en el navegador, o sirve la carpeta `site`:

```bash
npx serve site
```

## Deploy en Netlify

El archivo `netlify.toml` publica la carpeta `site`. Conecta este repo a Netlify y haz deploy.
