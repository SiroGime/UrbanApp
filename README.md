
# UrbanApp 

Plataforma urbana basada en microservicios

## Descripción

UrbanApp es una plataforma backend moderna basada en una arquitectura de **microservicios**, diseñada para la ingesta, procesamiento y análisis de eventos urbanos en tiempo real.

El proyecto está construido con **Python, Django REST Framework y Docker**, siguiendo buenas prácticas de ingeniería de software, principios de diseño desacoplado y pensando en escalabilidad.

---

## Arquitectura (actual)

UrbanApp/

├── docker-compose.yml

├── ingest_service/

│   ├── Dockerfile

│   └── app/

│       ├── manage.py

│       ├── app/

│       └── events/

└── README.md


### Microservicios

- **ingest_service**
  - API REST para la recepción de eventos
  - Django + Django REST Framework
  - Totalmente aislado y dockerizado

---

## Tecnologías utilizadas

### Backend

- Python 3.11
- Django
- Django REST Framework

### Infraestructura

- Docker
- Docker Compose

### Arquitectura

- Microservicios
- API REST

---

## Requisitos

- Docker
- Docker Compose

> No es necesario instalar Python localmente para ejecutar el proyecto con Docker.

---

## Cómo levantar el proyecto

Desde la raíz del proyecto:

```bash
docker compose up --build
```

El servicio quedará disponible en:

<pre class="overflow-visible! px-0!" data-start="3221" data-end="3250"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>http:</span><span>//localhost:8001</span><span>
</span></span></code></div></div></pre>

Ejemplo de endpoint:

<pre class="overflow-visible! px-0!" data-start="3274" data-end="3315"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>http://localhost:8001/api/events/</span></span></code></div></div></pre>
