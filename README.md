# ROYAL Perfumes — sitio estático

Sitio 100% estático (HTML + CSS + JS en `index.html`, imágenes en `/img`). No necesita build.

## Desplegar en Vercel

**Opción A – CLI**
```bash
npm i -g vercel
cd royal-perfumes
vercel          # primer deploy (preview)
vercel --prod   # producción
```
Cuando pregunte: *Framework Preset* → **Other**, *Build Command* → vacío, *Output Directory* → `.` (raíz).

**Opción B – GitHub**
1. Subí esta carpeta a un repo.
2. En vercel.com → *Add New → Project* → importá el repo.
3. Framework: **Other**, sin build command ni output directory. Deploy.

**Opción C – Arrastrar**: en vercel.com/new podés importar la carpeta desde Git; para arrastrar directo usá la CLI.

## Notas
- `og.jpg` (1200×630) está listo para previsualizar el link al compartir. Cuando tengas dominio, agregá en el `<head>`:
  `<meta property="og:image" content="https://TU-DOMINIO/og.jpg">`
- Para actualizar productos/imágenes: editá `index.html` (array de productos y mapa `IM`) y reemplazá el archivo en `/img/p-<id>.webp`.
