# React app - Sitio en construcción

Proyecto mínimo en React + Vite para publicar en Cloudflare Pages.

## Desarrollo local

```bash
npm install
npm run dev
```

## Build de producción

```bash
npm run build
```

La carpeta generada para publicar es `dist`.

## Publicar en Cloudflare Pages

### Opción 1: desde GitHub
1. Sube este proyecto a un repositorio.
2. En Cloudflare Pages, importa el repositorio.
3. Usa esta configuración:
   - Build command: `npm run build`
   - Build output directory: `dist`

### Opción 2: subida directa
1. Ejecuta `npm install`
2. Ejecuta `npm run build`
3. Sube la carpeta `dist` a Cloudflare Pages.
