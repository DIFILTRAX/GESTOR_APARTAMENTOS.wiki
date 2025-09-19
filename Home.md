# 📘 Guía Básica de Django 

Esta wiki explica la estructura inicial de un proyecto en Django y los comandos principales para trabajar en el desarrollo. 

---

## ⚙️ Instalación y Configuración 

### Crear entorno virtual (recomendado):  
```bash
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

Instalar Django
pip install django

### Verificar instalación
django-admin --version

## Comandos Principales de Django
django-admin --version

### Crear un nuevo proyecto
django-admin startproject nombre_proyecto

Esto genera la estructura inicial del proyecto con:

* manage.py → Script principal para administrar el proyecto.

* Carpeta nombre_proyecto/ con:

* __init__.py → Marca el paquete de Python.

* settings.py → Configuración del proyecto (BD, apps, etc.).### ### ## # ## ### 

* urls.py → Definición de rutas.

* asgi.py → Configuración para servidores ASGI.

* wsgi.py → Configuración para servidores WSGI.

### Migraciones (Base de datos)
python manage.py makemigrations

### Crear un superusuario
python manage.py createsuperuser
Permite acceder al panel de administración de Django en /admin.

### Ejecutar servidor de desarrollo
python manage.py runserver

