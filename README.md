# CRUD Django REST Framework - Proyecto

## 📋 Descripción
CRUD completo para gestión de Proyectos usando Django REST Framework.
Desarrollado como actividad formativa.

## 🚀 Tecnologías
- Backend: Django 4.2, Django REST Framework
- Frontend: HTML, CSS, JavaScript Vanilla
- Documentación: Swagger/OpenAPI

## ⚙️ Instalación

### Backend
\\\ash
# Clonar repositorio
git clone https://github.com/jthmontenegro/mi-crud-drf.git
cd mi-crud-drf

# Crear entorno virtual
python -m venv venv
# Windows:
.\venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Instalar dependencias
pip install -r requirements.txt

# Migrar base de datos
python manage.py makemigrations
python manage.py migrate

# Crear superusuario
python manage.py createsuperuser

# Ejecutar servidor
python manage.py runserver
\\\

### Frontend
\\\ash
cd frontend
python -m http.server 3000
\\\

## 📌 Endpoints
- GET /api/proyectos/ - Listar todos
- POST /api/proyectos/ - Crear nuevo
- GET /api/proyectos/{id}/ - Obtener por ID
- PUT /api/proyectos/{id}/ - Actualizar
- DELETE /api/proyectos/{id}/ - Eliminar

## 📚 Documentación
- Swagger UI: http://localhost:8000/swagger/
- Admin: http://localhost:8000/admin/

## 🎥 Video Demostrativo
[Enlace al video de YouTube]

## 👨‍💻 Autor
Jhonathan Montenegro - jthmontenegro
