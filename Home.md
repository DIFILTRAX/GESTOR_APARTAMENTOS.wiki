# 📘 Guía Básica de Django

Esta wiki explica la estructura inicial de un proyecto en Django y los comandos principales para trabajar en el desarrollo.

---

## ⚙️ Instalación y Configuración

1. Crear entorno virtual (recomendado):
   ```bash
   python -m venv venv
   source venv/bin/activate   # Linux/Mac
   venv\Scripts\activate      # Windows

  ```bash
  pip install django

2 Instalar Django:
django-admin --version

Crear un nuevo proyecto
django-admin startproject nombre_proyecto


Esto genera la estructura inicial del proyecto con:

manage.py → Script principal para administrar el proyecto.

Carpeta nombre_proyecto/ con:

__init__.py → Marca el paquete de Python.

settings.py → Configuración del proyecto (BD, apps, etc.).

urls.py → Definición de rutas.

asgi.py → Configuración para servidores ASGI.

wsgi.py → Configuración para servidores WSGI.

Crear una nueva aplicación
python manage.py startapp nombre_app


Esto crea una carpeta con:

admin.py → Configuración del panel de administración.

apps.py → Configuración de la app.

models.py → Definición de modelos (tablas BD).

views.py → Lógica de negocio.

urls.py (crear manualmente) → Rutas de la app.

tests.py → Pruebas unitarias.


Migraciones (Base de datos)

Detectar cambios en modelos:

python manage.py makemigrations


Aplicar migraciones a la BD:

python manage.py migrate


Ver el historial de migraciones:

python manage.py showmigrations
