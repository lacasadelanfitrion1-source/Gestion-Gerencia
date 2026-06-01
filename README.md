# 📋 Sistema de Gestión Gerencial

Aplicación web móvil para gestión de reportes semanales y mensuales. Diseñada para usarse desde el celular.

## ✨ Funciones

| Módulo | Descripción |
|--------|-------------|
| 📅 **Semana** | Cargá actividades por semana (1–4), con estado, prioridad y observaciones |
| ✅ **Tareas** | Gestioná tareas pendientes y completadas con barra de progreso |
| 🖼️ **Imagen** | Generá una imagen resumen visual para enviar a superiores |
| ⭐ **Reseñas** | Registrá reseñas positivas por unidad (Deptos + Cabañas) |
| 📄 **Reporte** | Generá el reporte mensual completo en Word (.docx) |

### Unidades cubiertas
- Departamentos: **504**, **1101**, **302**, **6D**
- Cabañas: **Antonella**, **Victoria**

## 🚀 Cómo usar

### Opción A — GitHub Pages (recomendado)

1. Subí este repositorio a GitHub
2. Andá a **Settings → Pages**
3. En *Source* seleccioná **Deploy from a branch → main → / (root)**
4. Guardá y esperá 1–2 minutos
5. Entrá a `https://TU-USUARIO.github.io/NOMBRE-REPO/`
6. En tu celular, abrí ese link y **agregalo a la pantalla de inicio**

### Opción B — Local

Solo abrí `index.html` en el navegador. No necesita servidor ni instalación.

## 📱 Instalar en el celular

### iPhone (Safari)
1. Abrí el link en Safari
2. Tocá el botón de compartir ↑
3. Seleccioná **"Agregar a pantalla de inicio"**
4. ¡Listo! Funciona como una app nativa

### Android (Chrome)
1. Abrí el link en Chrome
2. Tocá el menú ⋮
3. Seleccioná **"Agregar a pantalla de inicio"** o **"Instalar app"**

## 💾 Datos

- Todo se guarda automáticamente en el dispositivo (localStorage)
- Los datos **no se sincronizan** entre dispositivos
- Para hacer backup: exportá el Word mensual

## 🛠️ Tecnologías

- HTML5 + CSS3 + JavaScript puro (sin frameworks)
- [docx.js](https://docxjs.io/) para generar Word (cargado via CDN)
- Canvas API para generar la imagen resumen
- localStorage para persistencia de datos

## 📁 Estructura

```
gerencial-app/
└── index.html   ← Todo en un solo archivo (funciona en GitHub Pages)
```

## ⚠️ Notas

- El Word se genera en el dispositivo, no se envía a ningún servidor
- Funciona sin internet (excepto la primera vez que cargás la librería Word)
- Compatible con Chrome, Safari, Firefox en móvil y escritorio
