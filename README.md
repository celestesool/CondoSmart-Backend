# CondoSmart Backend

Backend API para el sistema de gestión de condominios CondoSmart.

## 🚀 Tecnologías

- **Django 4.2.7** - Framework web
- **Django REST Framework** - API REST
- **PostgreSQL** - Base de datos (Supabase)
- **JWT** - Autenticación
- **Gunicorn** - Servidor WSGI para producción

## 📋 Requisitos Previos

- Python 3.11+
- PostgreSQL (o cuenta en Supabase)
- Git

## 🔧 Instalación Local

1. **Clonar el repositorio**
```bash
git clone <tu-repositorio>
cd CondoSmart-Backend
```

2. **Crear y activar entorno virtual**
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/Mac
source venv/bin/activate
```

3. **Instalar dependencias**
```bash
pip install -r requirements.txt
```

4. **Configurar variables de entorno**

Copia `.env.example` a `.env` y configura tus credenciales:

```bash
cp .env.example .env
```

Edita `.env` con tus credenciales de Supabase:
```
SECRET_KEY=tu-secret-key
DEBUG=True
DB_ENGINE=django.db.backends.postgresql
DB_NAME=postgres
DB_USER=postgres
DB_PASSWORD=tu-password-de-supabase
DB_HOST=db.xxxxx.supabase.co
DB_PORT=5432
```

5. **Ejecutar migraciones**
```bash
python manage.py migrate
```

6. **Crear superusuario**
```bash
python manage.py createsuperuser
```

7. **Ejecutar servidor de desarrollo**
```bash
python manage.py runserver
```

La API estará disponible en `http://localhost:8000`

## 🌐 Deployment en Render

### Opción 1: Usando render.yaml (Recomendado)

1. **Conecta tu repositorio de GitHub a Render**
2. **Render detectará automáticamente el `render.yaml`**
3. **Configura las variables de entorno en Render:**
   - `DB_PASSWORD`: Tu contraseña de Supabase
   - `SECRET_KEY`: Se generará automáticamente
   - Las demás variables ya están en `render.yaml`

### Opción 2: Manual

1. **Crea un nuevo Web Service en Render**
2. **Conecta tu repositorio de GitHub**
3. **Configura:**
   - **Build Command:** `chmod +x build.sh && ./build.sh`
   - **Start Command:** `gunicorn config.wsgi:application`
   - **Environment:** Python 3

4. **Agrega las variables de entorno:**
```
SECRET_KEY=<generado-automáticamente>
DEBUG=False
DB_ENGINE=django.db.backends.postgresql
DB_NAME=postgres
DB_USER=postgres
DB_PASSWORD=CondoSmart2025!Secure
DB_HOST=db.dzoyxmdoeztjputvqkij.supabase.co
DB_PORT=5432
ALLOWED_HOSTS=.onrender.com
```

## 📁 Estructura del Proyecto

```
CondoSmart-Backend/
├── apps/                  # Aplicaciones Django
│   ├── accounts/         # Gestión de usuarios
│   ├── housing/          # Viviendas y residentes
│   ├── finance/          # Finanzas y pagos
│   ├── maintenance/      # Mantenimiento
│   ├── security/         # Seguridad y accesos
│   ├── reservations/     # Reservas de áreas comunes
│   └── communications/   # Comunicaciones
├── config/               # Configuración del proyecto
├── media/                # Archivos subidos
├── .env                  # Variables de entorno (no en git)
├── .env.example          # Ejemplo de variables
├── requirements.txt      # Dependencias Python
├── build.sh             # Script de build para Render
├── render.yaml          # Configuración de Render
└── manage.py            # CLI de Django
```

## 🔐 Seguridad

- **Nunca subas el archivo `.env` a GitHub**
- El `.gitignore` ya está configurado para excluir archivos sensibles
- Cambia `SECRET_KEY` en producción
- Usa `DEBUG=False` en producción

## 📝 Endpoints Principales

- `/api/auth/` - Autenticación (login, registro)
- `/api/users/` - Gestión de usuarios
- `/api/housing/` - Viviendas y residentes
- `/api/finance/` - Finanzas
- `/api/maintenance/` - Mantenimiento
- `/api/security/` - Seguridad
- `/api/reservations/` - Reservas
- `/api/communications/` - Comunicaciones

## 🗄️ Base de Datos

Este proyecto usa **PostgreSQL** en Supabase. Las migraciones se ejecutan automáticamente durante el deployment.

### Conexión a Supabase

```
Host: db.dzoyxmdoeztjputvqkij.supabase.co
Port: 5432
Database: postgres
User: postgres
Password: CondoSmart2025!Secure
```

## 🛠️ Comandos Útiles

```bash
# Crear migraciones
python manage.py makemigrations

# Aplicar migraciones
python manage.py migrate

# Crear superusuario
python manage.py createsuperuser

# Recolectar archivos estáticos
python manage.py collectstatic

# Ejecutar tests
python manage.py test

# Shell de Django
python manage.py shell
```

## 📦 Dependencias Principales

- Django 4.2.7
- djangorestframework 3.14.0
- psycopg2-binary 2.9.9
- djangorestframework-simplejwt 5.3.0
- gunicorn 21.2.0
- whitenoise 6.6.0
- boto3 1.29.7 (para S3)

## 🤝 Contribuir

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto es privado y confidencial.

## 👥 Autores

- Celeste - Desarrollo inicial

## 🐛 Reportar Bugs

Si encuentras algún bug, por favor abre un issue en GitHub.
