# Birrómetro

Aplicación web estática (PWA) sin dependencias externas para llevar el control de cervezas por sesión, litros, gasto, hidratación, estimación orientativa de alcoholemia (Widmark) e historial semanal.

## Archivos principales

- `index.html` — Aplicación **100% autocontenida** (HTML, CSS, JS, ícono SVG y manifiesto PWA en un solo archivo).
- `sw.js` — Opcional: caché offline para Vercel (network-first para HTML).
- `vercel.json` — Opcional: configuración de URLs limpias, cabeceras de seguridad y control de caché.

## Probar en local

```bash
python3 -m http.server 8080
```

Luego abre `http://localhost:8080`.

## Despliegue en Vercel

### Opción 1 (recomendada): GitHub + Vercel
1. Sube esta carpeta a un repositorio en GitHub.
2. En Vercel, pulsa **Add New → Project** e importa el repositorio.
3. Configura:
   - **Framework Preset**: `Other`
   - **Build Command**: *(vacío)*
   - **Output Directory**: `.`
4. Pulsa **Deploy**. Cada `git push` a `main` desplegará automáticamente una nueva versión.

### Opción 2: Vercel CLI (rápido desde terminal)
```bash
npx vercel login
npx vercel --prod
```

## Mantenimiento de caché PWA

Cuando modifiques `index.html`, incrementa `CACHE_NAME` en `sw.js` (por ejemplo de `birrometro-v3` a `birrometro-v4`) para que los celulares actualicen la versión guardada offline.
