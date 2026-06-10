# 📱 App de Mantenimiento de Equipos
**Módulos IR · Jigs Power Cord**

---

## 📁 Archivos incluidos
```
maintenance-app/
├── index.html       ← App completa
├── manifest.json    ← Config PWA
├── sw.js            ← Service Worker (modo offline)
├── icons/
│   ├── icon-192.png
│   └── icon-512.png
└── README.md        ← Este archivo
```

---

## 🚀 Paso 1 — Subir a GitHub Pages (GRATIS)

1. Ve a **https://github.com** e inicia sesión (o crea cuenta)
2. Clic en **"New repository"** (botón verde)
3. Nombre del repo: `mantenimiento` (o el que quieras)
4. Selecciona **"Public"** ← importante
5. Clic en **"Create repository"**
6. En la página del repo nuevo, clic en **"uploading an existing file"**
7. **Arrastra todos estos archivos** (index.html, manifest.json, sw.js) y la carpeta icons
8. Clic en **"Commit changes"**

### Activar GitHub Pages:
1. Ve a **Settings** (pestaña del repo)
2. En el menú izquierdo: **Pages**
3. En "Branch" selecciona **main** → carpeta **/ (root)**
4. Clic **Save**
5. Espera ~2 minutos y te aparecerá tu URL:
   `https://TU_USUARIO.github.io/mantenimiento`

---

## 📦 Paso 2 — Generar el APK con PWABuilder

1. Ve a **https://www.pwabuilder.com**
2. Pega tu URL de GitHub Pages y clic en **"Start"**
3. Cuando cargue, clic en **"Package for stores"**
4. Selecciona **"Android"**
5. Clic en **"Generate"**
6. Descarga el archivo `.apk`

---

## 📲 Paso 3 — Instalar en Android

1. Pasa el `.apk` a tu celular (WhatsApp, USB, Drive, etc.)
2. Abre el archivo desde el celular
3. Si aparece "Fuentes desconocidas":
   - **Ajustes → Seguridad → Instalar apps desconocidas**
   - Activa el permiso para tu gestor de archivos
4. Clic en **"Instalar"**
5. ¡La app aparece en tu pantalla de inicio!

---

## 🔑 PIN de acceso
El PIN para agregar mantenimientos es: **131613**

---

## 📌 Cómo usar los QR
- En la app, ve a la pestaña **"Códigos QR"**
- Cada equipo tiene su propio QR
- Imprime o toma screenshot del QR y pégalo en el equipo físico
- Al escanearlo con el celular, abre directamente el historial de ese equipo

---

## ⚙️ Funciones de la app
- ✅ 22 Módulos IR + 20 Jigs Power Cord
- ✅ Historial por equipo con fecha y hora automática
- ✅ Registro de: tipo (Preventivo/Correctivo), descripción, foto, próxima fecha
- ✅ PIN de seguridad para agregar registros
- ✅ Códigos QR individuales por equipo
- ✅ Funciona sin internet después de la primera carga
- ✅ Datos guardados localmente en el celular
