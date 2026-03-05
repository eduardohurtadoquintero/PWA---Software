# Sistema de Revisión por Pares - Versión con Sincronización Offline-First

## 🎯 Nuevas Funcionalidades

### ✅ Sincronización Real Implementada

Esta versión incluye un sistema completo de sincronización que permite:

1. **Guardar revisiones offline**: Todos los cambios se guardan localmente primero
2. **Detectar reconexión**: Automáticamente detecta cuando vuelve la conexión
3. **Sincronizar con servidor**: Envía los cambios pendientes al reconectar
4. **Resolver conflictos**: Maneja conflictos con estrategia Last-Write-Wins

---

## 🚀 Instalación y Ejecución

### **Paso 1: Instalar Backend**

```bash
cd backend
npm install
npm start
```

El servidor se iniciará en `http://localhost:3001`

### **Paso 2: Ejecutar Frontend**

En otra terminal:

```bash
# Opción A: Visual Studio Code + Live Server
# 1. Abre la carpeta en VS Code
# 2. Instala extensión "Live Server"
# 3. Click derecho en index.html > "Open with Live Server"

# Opción B: Python
python3 -m http.server 8000

# Opción C: Node.js
npx live-server
```

---

## 🧪 Cómo Probar la Sincronización

### **Test 1: Operación Online Normal**

1. Asegúrate de que el backend esté corriendo
2. Abre la app en el navegador
3. Como **Autor**, sube un artículo
4. Observa en la consola del backend: verás el log de sincronización
5. El badge del artículo cambiará de "⏳ Pendiente" a "✅ Sync"

**Consola Backend esperada:**
```
✅ Artículo creado: abc-123 - "Mi Artículo"
```

---

### **Test 2: Guardar Offline y Sincronizar**

1. **Abre DevTools** (F12) > Network tab
2. **Marca** el checkbox "Offline"
3. **Sube un artículo** como Autor
4. Verás:
   - ✅ Toast: "Artículo guardado. Se sincronizará automáticamente."
   - ⚠️ Banner amarillo: "Sin conexión - Los cambios se sincronizarán al reconectar"
   - Badge del artículo: "⏳ Pendiente"
   - Contador "Pendientes": aumenta a 1

5. **Verifica en Consola** (F12):
   ```javascript
   db.syncQueue.toArray().then(console.log)
   ```
   Verás 1 operación con `synced: false`

6. **Desmarca "Offline"**
7. En 2-3 segundos verás:
   - ✅ Toast: "Conexión restaurada. Sincronizando datos..."
   - ✅ Toast: "1 operación(es) sincronizada(s)"
   - Badge cambia a "✅ Sync"
   - Contador "Pendientes": vuelve a 0

---

### **Test 3: Sincronización Manual**

1. Sube varios artículos offline
2. Click en botón **"🔄 Sincronizar Ahora"**
3. La sincronización se fuerza inmediatamente

---

### **Test 4: Ver Cola de Sincronización**

1. Click en **"📋 Ver Cola"**
2. Abre la consola (F12)
3. Verás todas las operaciones pendientes con su estado

---

### **Test 5: Resolución de Conflictos**

Este test es más avanzado:

1. Sube un artículo y deja que se sincronice
2. **Simula conflicto**: Modifica el artículo en el servidor (backend) manualmente
3. Modifica el mismo artículo localmente (cambia estado, etc.)
4. Al sincronizar, el sistema detecta el conflicto
5. Aplica estrategia **Last-Write-Wins** (servidor prevalece)
6. Verás warning: "⚠️ Conflicto resuelto: servidor prevalece"

---

## 📊 Indicadores de Sincronización en la UI

### **Header**
```
✅ Sincronizado  - Todo OK
🔄 Sincronizando... - En proceso (con animación)
❌ Error - Falló la sincronización
⏸️ Pendiente - Hay operaciones sin sincronizar
```

### **Por Artículo**
```
✅ Sync - Artículo sincronizado con servidor
⏳ Pendiente - Esperando sincronización
```

### **Banner de Conexión**
```
📡 Sin conexión - Los cambios se sincronizarán al reconectar
```

### **Stats en "Estado del Sistema"**
- **Última sync**: Hora de última sincronización exitosa
- **Pendientes**: Número de operaciones sin sincronizar

---

## 🔧 Arquitectura del Sistema

### **Flujo de Sincronización:**

```
1. Usuario hace acción (ej: subir artículo)
   ↓
2. Se guarda LOCALMENTE en IndexedDB
   ↓
3. Se agrega a SYNC QUEUE
   ↓
4. SyncManager detecta operación pendiente
   ↓
5. Si está ONLINE → Sincroniza inmediatamente
   Si está OFFLINE → Espera reconexión
   ↓
6. Al sincronizar:
   - Envía al servidor via API REST
   - Si OK: marca como synced
   - Si ERROR: reintenta (máx 3 veces)
   ↓
7. Actualiza indicadores visuales
```

### **Componentes Clave:**

#### **SyncManager** (`js/sync-manager.js`)
- Maneja cola de sincronización
- Detecta online/offline
- Sincroniza automáticamente cada 30 segundos
- Resuelve conflictos

#### **ArticleManager** (`js/article-manager.js`)
- CRUD de artículos
- Encola operaciones para sync
- Marca entidades como synced/unsynced

#### **Backend** (`backend/server.js`)
- API REST simple con Express
- Base de datos en memoria (Map)
- Endpoints: GET, POST, PUT, DELETE

---

## 🛠️ Tecnologías Usadas

### **Frontend:**
- Vanilla JavaScript ES6+
- IndexedDB + Dexie.js
- Fetch API
- Service Workers (PWA)

### **Backend:**
- Node.js + Express
- CORS habilitado
- Body parser (JSON)
- Base de datos en memoria

---

## 📁 Estructura del Proyecto

```
peerreview-sync-mvp/
├── backend/
│   ├── server.js          # Servidor Express
│   └── package.json       # Dependencias backend
├── js/
│   ├── sync-manager.js    # ⭐ Sistema de sincronización
│   ├── article-manager.js # CRUD con sync
│   ├── app.js             # Lógica principal
│   ├── error-handler.js   # Toasts
│   └── loading-indicator.js
├── css/
│   ├── main.css
│   └── components.css
├── index.html             # UI con indicadores de sync
├── db.js                  # IndexedDB con syncQueue
├── manifest.json          # PWA config
└── sw.js                  # Service Worker
```

---

## 🔍 Debugging

### **Ver cola de sincronización:**
```javascript
// En consola del navegador (F12):
db.syncQueue.toArray().then(console.log)
```

### **Ver artículos no sincronizados:**
```javascript
db.articles.where('synced').equals(false).toArray().then(console.log)
```

### **Forzar sincronización:**
```javascript
SyncManager.forceSyncNow()
```

### **Ver estadísticas:**
```javascript
SyncManager.getSyncStats().then(console.log)
```

---

## ⚙️ Configuración

### **Cambiar frecuencia de sincronización:**

Edita `js/sync-manager.js`, línea ~30:
```javascript
// De cada 30 segundos a cada 60 segundos:
this.syncInterval = setInterval(() => {
  if (this.isOnline && !this.isSyncing) {
    this.syncAll();
  }
}, 60000); // 60000ms = 1 minuto
```

### **Cambiar URL del servidor:**

Edita `js/sync-manager.js`, línea ~5:
```javascript
const API_BASE_URL = 'https://tu-servidor.com/api';
```

### **Cambiar estrategia de resolución de conflictos:**

Edita `js/sync-manager.js`, método `resolveConflict()`:
```javascript
// Actualmente: Last-Write-Wins (servidor prevalece)
// Puedes implementar:
// - Local-Wins (local prevalece)
// - Merge (fusión inteligente)
// - Ask-User (preguntar al usuario)
```

---

## 🚧 Limitaciones Actuales

### **Backend Mock:**
- ⚠️ Base de datos **en memoria** (se pierde al reiniciar)
- ⚠️ Sin autenticación real
- ⚠️ Sin validación exhaustiva
- ⚠️ No maneja archivos (PDFs)

### **Frontend:**
- ⚠️ Estrategia de conflictos simple (Last-Write-Wins)
- ⚠️ No sincroniza PDFs (solo metadata)
- ⚠️ Máximo 3 reintentos por operación
- ⚠️ Sin optimistic UI updates

---

## 🎯 Próximos Pasos (Post-MVP)

### **Mejoras de Sincronización:**
- [ ] Sincronización de archivos grandes (PDFs)
- [ ] Optimistic updates en UI
- [ ] Resolución de conflictos más sofisticada
- [ ] Sincronización incremental (delta sync)
- [ ] Compresión de datos en tránsito

### **Backend Real:**
- [ ] PostgreSQL o MongoDB
- [ ] Autenticación JWT
- [ ] File storage (S3, Cloudflare R2)
- [ ] WebSockets para real-time
- [ ] API Rate limiting

### **Funcionalidades:**
- [ ] Sistema de comentarios con sync
- [ ] Notificaciones push
- [ ] Historial de versiones
- [ ] Multi-dispositivo

---

## 📖 Documentación del Código

Cada archivo incluye comentarios JSDoc explicando:
- Propósito de cada función
- Parámetros y tipos
- Valores de retorno
- Efectos secundarios

Ejemplo en `sync-manager.js`:
```javascript
/**
 * Agrega operación a la cola de sincronización
 * @param {string} type - 'create', 'update', 'delete'
 * @param {string} entityType - 'article', 'review', etc.
 * @param {string} entityId - ID de la entidad
 * @param {Object} data - Datos a sincronizar
 * @returns {Promise<number>} ID de la operación en cola
 */
static async queueOperation(type, entityType, entityId, data)
```

---

## 🤝 Contribuir

Este es un proyecto educativo. Para mejorarlo:

1. Fork el proyecto
2. Crea una branch (`git checkout -b feature/mejora`)
3. Commit tus cambios
4. Push a la branch
5. Abre un Pull Request

---

## 📄 Licencia

MIT License - Proyecto educativo ISA/IA

---

## ✨ ¡A Probar!

El sistema está listo. Inicia el backend, abre el frontend, y prueba subir artículos online y offline.

**¡Disfruta explorando la sincronización offline-first!** 🚀
