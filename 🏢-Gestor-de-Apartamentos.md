
📂 Estructura del Proyecto
```plaintext
gestor_apartamentos/
│
├── gestor_apartamentos/          # Configuración principal del proyecto
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
│
├── apps/
│   ├── usuarios/                 # App de usuarios (login, registro, perfil)
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   └── templates/usuarios/
│   │       ├── login.html
│   │       ├── register.html
│   │       └── perfil.html
│   │
│   ├── documentos/               # App para gestión de documentos
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   └── templates/documentos/
│   │       └── lista_documentos.html
│   │
│   ├── multas/                   # App para gestión de multas y sanciones
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── urls.py
│   │   └── templates/multas/
│   │       ├── lista_multas.html
│   │       └── detalle_multa.html
│   │
│   └── dashboard/                # App de tablero general
│       ├── views.py
│       ├── urls.py
│       └── templates/dashboard/
│           └── index.html
│
├── static/                       # Archivos estáticos (css, js, imágenes)
│   └── css/estilos.css
│
├── templates/                    # Plantillas generales
│   └── base.html
│
├── manage.py
