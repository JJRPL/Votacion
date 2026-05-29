# 🗳️ Sistema de Votación Electrónica — Conjunto Residencial

Sistema de votación estático, sin servidor, desplegable en **GitHub Pages** (gratis).

## Archivos
| Archivo | Descripción |
|---------|-------------|
| `index.html` | Página de votación para residentes |
| `admin.html` | Panel de administración |

---

## 🚀 Cómo publicar en GitHub Pages (paso a paso)

### 1. Crea un repositorio en GitHub
1. Ve a [github.com](https://github.com) e inicia sesión (o crea cuenta gratis)
2. Haz clic en **"New repository"**
3. Ponle un nombre, ej: `votacion-conjunto`
4. Deja en **Public** (necesario para GitHub Pages gratis)
5. Haz clic en **"Create repository"**

### 2. Sube los archivos
**Opción A — Desde el navegador (más fácil):**
1. En tu repositorio, haz clic en **"uploading an existing file"**
2. Arrastra `index.html` y `admin.html`
3. Haz clic en **"Commit changes"**

**Opción B — Con Git (si tienes Git instalado):**
```bash
git init
git add index.html admin.html
git commit -m "Sistema de votación inicial"
git remote add origin https://github.com/TU_USUARIO/votacion-conjunto.git
git push -u origin main
```

### 3. Activa GitHub Pages
1. En tu repositorio, ve a **Settings** → **Pages**
2. En "Source", selecciona **"Deploy from a branch"**
3. Selecciona la rama **`main`** y carpeta **`/ (root)`**
4. Haz clic en **Save**
5. En ~2 minutos tu sitio estará en: `https://TU_USUARIO.github.io/votacion-conjunto/`

---

## 📋 Cómo usar el sistema

### Como administrador:
1. Abre `https://TU_USUARIO.github.io/votacion-conjunto/admin.html`
2. En la pestaña **Configuración**:
   - Escribe la pregunta de votación
   - Pon el número de apartamentos (ej: 200)
   - Haz clic en **"Guardar configuración"**
   - Haz clic en **"Generar códigos de acceso"**
3. En la pestaña **Códigos**: verás la lista de apartamentos con su código único
4. Haz clic en **"Exportar códigos (CSV)"** para descargar la lista
5. Distribuye cada código al apartamento correspondiente (WhatsApp, carta, etc.)
6. Monitorea los resultados en tiempo real en la pestaña **Resultados**

### Como residente:
1. Abre el enlace de votación
2. Ingresa el código de 5 dígitos de tu apartamento
3. Lee la pregunta y vota: **Sí / No / Abstención**
4. ¡Listo! El sistema no permite votar dos veces con el mismo código

---

## ⚠️ Consideraciones importantes

### Almacenamiento
- Los datos se guardan en `localStorage` del navegador
- **El administrador y los votantes deben usar el mismo dispositivo/navegador** para que los votos sean visibles en el panel de admin
- Para un conjunto real con muchos votantes remotos, se recomienda usar un backend (Firebase, Supabase, etc.)

### Seguridad
- Los códigos son de 5 dígitos, generados aleatoriamente
- Cada código solo puede usarse una vez
- No requiere registro de usuarios ni correos

### Legal (Colombia — Ley 675 de 2001)
- Guarda el CSV de resultados como acta de la votación
- Complementa con acta firmada en asamblea si es requerido

---

## 🛠️ Para uso en red local (todos conectados al mismo WiFi)

Si todos los apartamentos están en el mismo edificio y conectados al mismo WiFi, puedes:
1. Servir los archivos desde un computador con `python3 -m http.server 8080`
2. Compartir la IP local: `http://192.168.1.X:8080`
3. Los datos sí se sincronizan porque todos usan el mismo servidor

---

## Soporte
Sistema desarrollado para conjuntos residenciales bajo la Ley 675 de 2001.
