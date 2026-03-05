# 🌱 Semillitas del Saber

**Sala de tarea y reforzamiento escolar**  
Prof. Severina De Oleo Martínez — El Pedregal, Santo Domingo, Rep. Dom.

---

## 🚀 Cómo publicar en GitHub Pages (paso a paso)

### Paso 1 — Crear cuenta en GitHub
Ve a [github.com](https://github.com) y crea una cuenta gratuita.

### Paso 2 — Crear repositorio
1. Clic en **"New repository"** (botón verde)
2. Nombre del repositorio: `semillitasdelsaber` *(o el que prefieras)*
3. Marcarlo como **Public**
4. Clic en **"Create repository"**

### Paso 3 — Subir los archivos
1. En la página del repositorio clic en **"uploading an existing file"**
2. Arrastra estos archivos:
   - `index.html` ← **el más importante**
   - `.nojekyll` ← evita errores de Jekyll
3. Clic en **"Commit changes"**

### Paso 4 — Activar GitHub Pages
1. Ve a **Settings** → **Pages** (menú izquierdo)
2. En *Source* selecciona **"Deploy from a branch"**
3. En *Branch* selecciona **"main"** y carpeta **"/ (root)"**
4. Clic en **Save**

### Paso 5 — ¡Tu página está viva! 🎉
En 2-3 minutos tu URL será:  
`https://TU-USUARIO.github.io/semillitasdelsaber/`

---

## 📧 Activar el formulario de contacto (EmailJS)

1. Ve a [emailjs.com](https://emailjs.com) — cuenta gratis
2. Conecta `severinadeoleo@gmail.com` como Email Service
3. Crea un Email Template con estas variables:
   ```
   De: {{padre}} | Niño: {{nino}} | Grado: {{grado}}
   WhatsApp: {{telefono}} | Apoyo: {{apoyo}} | Fecha: {{fecha}}
   ```
4. Abre `index.html` y reemplaza en las líneas indicadas:
   ```javascript
   const EMAILJS_PUBLIC_KEY  = 'PEGAR_AQUI';
   const EMAILJS_SERVICE_ID  = 'PEGAR_AQUI';
   const EMAILJS_TEMPLATE_ID = 'PEGAR_AQUI';
   ```

---

## 📁 Archivos en este repositorio

| Archivo | Descripción |
|---|---|
| `index.html` | Página web completa |
| `.nojekyll` | Evita que GitHub procese el sitio con Jekyll |
| `README.md` | Este archivo de instrucciones |

---

## 📞 Contacto

- 📱 WhatsApp: [wa.link/8xf1tg](https://wa.link/8xf1tg)
- 📞 (829) 442-1187
- 📍 Calle El Diamante #18, El Pedregal, Santo Domingo
