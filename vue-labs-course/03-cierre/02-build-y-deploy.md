# Build y deploy (breve)

## Build local
```bash
# File: Terminal
npm run build
npm run preview
```

## Que genera
- Carpeta `dist/` lista para produccion.

## Deploy rapido (opciones)
1. Netlify:
   - Build command: `npm run build`
   - Publish directory: `dist`
2. Vercel:
   - Framework preset: Vue
   - Output: `dist`
3. GitHub Pages:
   - Usa workflow para construir y publicar `dist`.

## Checklist pre-deploy
- [ ] Variables de entorno configuradas.
- [ ] Router en modo history con fallback correcto en servidor.
- [ ] `npm run build` sin errores.
- [ ] Prueba manual de navegacion y API.

## Cierre del curso
Si terminaste los 8 labs, ya tienes base solida de Vue 3 para apps reales pequenas y medianas.
