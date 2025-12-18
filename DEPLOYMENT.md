# Guía de Deployment - CondoSmart Backend

## 📦 Preparación para GitHub

### 1. Inicializar Git (si no está inicializado)
```bash
git init
git add .
git commit -m "Initial commit - CondoSmart Backend con PostgreSQL"
```

### 2. Conectar con GitHub
```bash
# Crear repositorio en GitHub primero, luego:
git remote add origin https://github.com/TU-USUARIO/CondoSmart-Backend.git
git branch -M main
git push -u origin main
```

## 🚀 Deployment en Render

### Paso 1: Preparar el Repositorio
✅ Ya completado:
- `.gitignore` configurado
- `requirements.txt` actualizado con psycopg2-binary
- `render.yaml` configurado
- `build.sh` listo
- Archivos SQLite eliminados

### Paso 2: Crear Cuenta en Render
1. Ve a [render.com](https://render.com)
2. Regístrate con tu cuenta de GitHub
3. Autoriza a Render para acceder a tus repositorios

### Paso 3: Crear Web Service

#### Opción A: Usando render.yaml (Automático) ⭐ RECOMENDADO
1. En Render Dashboard, click en "New +"
2. Selecciona "Blueprint"
3. Conecta tu repositorio `CondoSmart-Backend`
4. Render detectará automáticamente el `render.yaml`
5. Solo necesitas agregar la variable de entorno:
   - `DB_PASSWORD`: `CondoSmart2025!Secure`
6. Click en "Apply"

#### Opción B: Manual
1. En Render Dashboard, click en "New +" → "Web Service"
2. Conecta tu repositorio de GitHub
3. Configura:
   - **Name:** `condosmart-backend`
   - **Runtime:** Python 3
   - **Build Command:** `chmod +x build.sh && ./build.sh`
   - **Start Command:** `gunicorn config.wsgi:application`
   - **Instance Type:** Free (o el que prefieras)

4. **Variables de Entorno:**
```
SECRET_KEY=<auto-generado por Render>
DEBUG=False
DB_ENGINE=django.db.backends.postgresql
DB_NAME=postgres
DB_USER=postgres
DB_PASSWORD=CondoSmart2025!Secure
DB_HOST=db.dzoyxmdoeztjputvqkij.supabase.co
DB_PORT=5432
ALLOWED_HOSTS=.onrender.com
CORS_ALLOWED_ORIGINS=https://tu-frontend.com
```

### Paso 4: Deploy
1. Click en "Create Web Service"
2. Render automáticamente:
   - Clonará tu repositorio
   - Instalará dependencias
   - Ejecutará migraciones
   - Creará un superusuario (admin/admin123)
   - Iniciará el servidor

### Paso 5: Verificar
1. Una vez completado el deploy, Render te dará una URL como:
   `https://condosmart-backend.onrender.com`
2. Prueba la API:
   - `https://condosmart-backend.onrender.com/api/`
   - `https://condosmart-backend.onrender.com/admin/`

## 🔧 Configuración de Supabase

Tu base de datos ya está configurada en Supabase:
- **Host:** db.dzoyxmdoeztjputvqkij.supabase.co
- **Port:** 5432
- **Database:** postgres
- **User:** postgres
- **Password:** CondoSmart2025!Secure

### Permitir Conexiones desde Render
1. Ve a tu proyecto en Supabase
2. Settings → Database → Connection Pooling
3. Asegúrate de que "Connection pooling" esté habilitado
4. Render se conectará automáticamente

## 📝 Checklist Pre-Deploy

- [x] Archivo `.env` no está en Git (verificado por `.gitignore`)
- [x] `requirements.txt` tiene todas las dependencias
- [x] `psycopg2-binary` está en requirements
- [x] `render.yaml` está configurado
- [x] `build.sh` tiene permisos de ejecución
- [x] Variables de entorno de Supabase configuradas
- [x] Archivos SQLite eliminados
- [ ] Código subido a GitHub
- [ ] Web Service creado en Render
- [ ] Variables de entorno configuradas en Render
- [ ] Deploy exitoso verificado

## 🐛 Troubleshooting

### Error: "No module named 'psycopg2'"
**Solución:** Ya está resuelto, `psycopg2-binary` está en requirements.txt

### Error: "FATAL: password authentication failed"
**Solución:** Verifica que `DB_PASSWORD` en Render sea exactamente: `CondoSmart2025!Secure`

### Error: "server closed the connection unexpectedly"
**Solución:** 
- Verifica que Supabase esté activo
- Revisa los límites de conexión en Supabase
- Considera usar Connection Pooling

### Error: "ALLOWED_HOSTS"
**Solución:** Agrega tu dominio de Render a `ALLOWED_HOSTS` en las variables de entorno:
```
ALLOWED_HOSTS=.onrender.com,condosmart-backend.onrender.com
```

## 🔄 Actualizar el Deploy

Cada vez que hagas cambios:
```bash
git add .
git commit -m "Descripción de cambios"
git push origin main
```

Render automáticamente detectará los cambios y re-desplegará.

## 📊 Monitoreo

En Render Dashboard puedes ver:
- Logs en tiempo real
- Métricas de uso
- Estado del servicio
- Historial de deploys

## 🔐 Seguridad Post-Deploy

1. **Cambiar contraseña del superusuario:**
```bash
# Conectarse al shell de Render
python manage.py changepassword admin
```

2. **Rotar SECRET_KEY si es necesario**

3. **Configurar CORS para tu frontend específico**

## 📞 Soporte

Si tienes problemas:
1. Revisa los logs en Render Dashboard
2. Verifica las variables de entorno
3. Confirma que Supabase esté activo
4. Revisa la documentación de Render

## ✅ Próximos Pasos

Después del deploy exitoso:
1. Actualiza la URL del backend en tu frontend
2. Prueba todos los endpoints
3. Configura tu dominio personalizado (opcional)
4. Configura backups automáticos en Supabase
5. Monitorea el uso y performance
