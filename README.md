# LENA — Micro-inversión inmobiliaria (Next.js + Tailwind)

MVP modular listo para desplegar en Vercel.

## Módulos
- **Propiedades**: CRUD con fotos (guardadas localmente en IndexedDB como dataURL).
- **Cálculo**: calculadora de rentabilidad con sliders suaves y montos con miles.
- **Inversionistas**: alta de inversionistas y registro de compras.

## Stack
- Next.js (App Router)
- Tailwind CSS
- framer-motion
- IndexedDB (local-first)

## Desarrollo
```bash
npm install
npm run dev
```
Abre http://localhost:3000

## Deploy (Vercel)
1. Sube este repo a GitHub.
2. En Vercel, crea un proyecto y selecciona el repo.
3. Deploy automático.

> Nota: Los datos se guardan **en el navegador** del usuario. Para multiusuario, conecta Supabase/Firebase y reemplaza IndexedDB.