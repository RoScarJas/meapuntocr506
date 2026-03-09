# 🚀 GUÍA: Publicar MeApunto como PWA
## Gratis · Sin App Store · Funciona en iPhone y Android

---

## 📁 ESTRUCTURA DE ARCHIVOS
Así debe quedar tu proyecto:

```
meapunto/
├── public/
│   ├── index.html        ✅ incluido
│   ├── manifest.json     ✅ incluido
│   ├── service-worker.js ✅ incluido
│   ├── icon-192.png      ⚠️ crear (ver Paso 1)
│   └── icon-512.png      ⚠️ crear (ver Paso 1)
├── src/
│   ├── App.js            ✅ incluido
│   └── index.js          ✅ incluido
└── package.json          ✅ incluido
```

---

## PASO 1 — Crear el ícono de la app (5 min)
1. Entrá a **canva.com** (gratis)
2. Creá un diseño de 512x512 px
3. Poné "MeApunto" con fondo verde #00FF87
4. Descargá como PNG → guardalo como `icon-512.png`
5. Redimensionalo a 192x192 → guardalo como `icon-192.png`
6. Poné ambos archivos en la carpeta `public/`

> Alternativa rápida: usá cualquier emoji de balón ⚽ 
> en https://favicon.io/emoji-favicons/

---

## PASO 2 — Subir el código a GitHub (10 min)
1. Creá cuenta gratis en **github.com**
2. Clic en "New Repository"
3. Nombre: `meapunto`
4. Clic "Create repository"
5. Subí todos tus archivos arrastrándolos al navegador
   (o usá GitHub Desktop si preferís)

---

## PASO 3 — Publicar GRATIS con Vercel (5 min)
1. Entrá a **vercel.com** y creá cuenta gratis
2. Clic "Add New Project"
3. Conectá tu cuenta de GitHub
4. Seleccioná el repositorio `meapunto`
5. Vercel detecta React automáticamente
6. Clic "Deploy" → espera 2 minutos
7. ¡Tu app está en vivo! Vercel te da una URL como:
   **https://meapunto.vercel.app**

> 🎯 Esta URL es tu app. Cualquier persona puede abrirla
> desde su celular y funciona como app nativa.

---

## PASO 4 — Dominio propio (opcional, ~$10/año)
Si querés una URL más profesional como **meapunto.cr** o **meapunto.app**:
1. Comprá el dominio en **namecheap.com** (~$10/año)
2. En Vercel → Settings → Domains → agregá tu dominio
3. Listo, tu app queda en meapunto.cr

---

## PASO 5 — Cómo los usuarios "instalan" la app

### En Android (Chrome):
1. Abrís la URL en Chrome
2. Aparece un banner automático "Agregar a pantalla de inicio"
3. Tocás "Instalar" → ¡queda como app en el celular!

### En iPhone (Safari):
1. Abrís la URL en Safari (NO Chrome en iPhone)
2. Tocás el botón de compartir ⬆️
3. "Agregar a pantalla de inicio"
4. ¡Queda el ícono de MeApunto en el iPhone!

---

## ✅ CHECKLIST FINAL

- [ ] Ícono creado (192px y 512px)
- [ ] Archivos subidos a GitHub
- [ ] Proyecto publicado en Vercel
- [ ] Probé la URL en mi celular Android
- [ ] Probé la URL en iPhone con Safari
- [ ] Compartí el link con amigos para testear

---

## 💡 PRÓXIMOS PASOS (cuando tengas usuarios)

| Cuándo | Qué hacer |
|--------|-----------|
| 100 usuarios | Conectar base de datos real (Supabase - gratis) |
| 500 usuarios | Publicar en Google Play ($25 único pago) |
| 1000 usuarios | Publicar en App Store ($99/año) |
| Ingresos estables | Agregar pagos con Stripe o SINPE Móvil |

---

## 🆘 PROBLEMAS COMUNES

**"No aparece el botón de instalar en iPhone"**
→ Debés usar Safari, no Chrome ni otro browser

**"La app no se ve bien en mi celular"**
→ Asegurate de abrir la URL en modo pantalla completa

**"Quiero actualizar la app después de publicar"**
→ Solo subís los cambios a GitHub, Vercel se actualiza solo en 2 minutos

---

*Creado con MeApunto · Costa Rica 🇨🇷*
