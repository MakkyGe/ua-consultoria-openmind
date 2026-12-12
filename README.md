# Proyecto E-commerce — OpenMind

> **Repositorio oficial del equipo OpenMind** | Asignatura de Consultoría de Software — Universidad Autónoma de Chile

Plataforma tecnológica de **comercio electrónico (e-commerce)** diseñada, desarrollada e implementada bajo el marco ágil **SCRUM** para optimizar la gestión, personalización y operación comercial de **3 emprendedores independientes**.

Incluye una **tienda pública** (catálogo, carrito, checkout, envíos y seguimiento de pedidos) y un **panel de administración** (gestión de productos, pedidos, promociones, pagos, logística, informes, marketing y configuración visual).

---

## Tabla de Contenidos

- [Equipo de Trabajo (OpenMind)](#equipo-de-trabajo-openmind)
- [Stack Tecnológico](#stack-tecnológico)
- [Aseguramiento de Calidad (QA) y Pruebas](#aseguramiento-de-calidad-qa-y-pruebas)
- [Arquitectura del Repositorio](#arquitectura-del-repositorio)
- [Inicio Rápido y Documentación](#inicio-rápido-y-documentación)
- [Flujo de Trabajo en Git (Convenciones)](#flujo-de-trabajo-en-git-convenciones)

---

## Equipo de Trabajo (OpenMind)

| Rol | Responsable | Funciones Principales |
| :--- | :--- | :--- |
| **Product Owner (PO)** | Marianela Pareja | Definición y priorización del *Product Backlog*, gestión de requerimientos y comunicación directa con el cliente. |
| **Scrum Master (SM)** | Lorenzo Cotta | Facilitación de ceremonias ágiles (*Sprint Planning*, *Daily*, *Review*, *Retro*), gestión de impedimentos y cumplimiento de SCRUM. |
| **Líder de QA** | Patricio Jaramillo | Diseño de la matriz de pruebas, ejecución de pruebas unitarias y de integración con Postman, aseguramiento de calidad y control de tickets. |
| **Responsable de Git** | Felipe Amaya | Administración de repositorios, definición de flujos de trabajo (*GitFlow*), políticas de ramas y revisión técnica de *Pull Requests*. |
| **Documentación Técnica** | Ismael Herrera | Redacción de actas, arquitectura de software, manuales técnicos y especificaciones funcionales en Confluence. |
| **Frontend Developer** | Francisco Salas | Diseño e implementación de interfaces de usuario (UI/UX), integración de servicios y lógica del cliente web. |
| **Backend Developer & Encargado de Despliegue** | Franco Hidalgo | Diseño e implementación de las bases de datos y lógica de negocio, además del despliegue del proyecto. |

---

## Stack Tecnológico

### Frontend
- **Framework y Enrutamiento:** React 18, Vite 5 y React Router DOM 7
- **Lenguaje:** TypeScript 5
- **Estilos:** Tailwind CSS 4 y `magic.css`
- **Autenticación Cliente:** `@react-oauth/google` (Google Identity Services)

### Backend & Servicios
- **Lenguaje:** Python 3.11
- **Framework:** Django 5 & Django REST Framework (DRF) con `django-cors-headers`
- **Seguridad y Autenticación:** Hashing con `argon2-cffi`, cifrado con `cryptography`, `google-auth` y autenticación por tokens / cookies
- **Procesamiento Multimedia y Documentos:** `Pillow` y `pillow-heif` (imágenes y HEIC/HEIF), `av` / PyAV (compresión de video MP4/WebM), `reportlab` y `pypdf` (PDF), `openpyxl` (exportación a Excel)

### Base de Datos & Persistencia
- **Relacional:** PostgreSQL 15 con Django ORM y `psycopg2-binary` (tiendas, usuarios, pedidos, pagos, envíos y configuraciones)
- **NoSQL:** MongoDB con `pymongo` (catálogo de productos, variantes y atributos)

### Infraestructura & Entorno Local
- **Virtualización:** Docker & Docker Compose (`db`, `mongodb`, `backend`, `expirador_pedidos`, `frontend` y `mailpit`)
- **Correo de Pruebas Local:** Mailpit (captura SMTP y visor web en el puerto `8025`)
- **Control de Versiones:** Git / GitHub

### Integraciones Externas
- **Pasarelas y Medios de Pago:** Transbank Webpay Plus, PayPal (con tipo de cambio del Banco Central de Chile), Mercado Pago, TUU, Linkify y transferencia bancaria
- **Envíos y Logística:** Chilexpress, Starken, tarifas configurables y retiro en tienda (con geocodificación opcional)
- **Comunicaciones y Analítica:** Google OAuth / Gmail API, Google Analytics y Meta Pixel

### Gestión & Herramientas
- **Gestión Ágil:** Atlassian Jira & Confluence
- **Entorno de Desarrollo:** Visual Studio Code

---

## Aseguramiento de Calidad (QA) y Pruebas

El proyecto cuenta con una estrategia de QA orientada a validar tanto la lógica interna de cada módulo como la integración completa de los servicios:

- **Pruebas Unitarias y de Integración en Backend (`Django TestCase`):**
  - Suites de pruebas automatizadas en `backend/apps/` (`authentication`, `catalog`, `core`, `shipping`, `landing` y `visual_config`) y `backend/config/`.
  - Cubren autenticación y seguridad de contraseñas, creación y edición de catálogo, control de inventario, checkout, pasarelas de pago, cálculo de envíos y configuración visual.
- **Pruebas Unitarias y Verificación Estática en Frontend (`node --test` y `tsc`):**
  - Verificación estricta de tipos con TypeScript (`npm run typecheck` en `frontend/`).
  - Batería de pruebas automatizadas en `frontend/tests/` para validar flujos de carrito, checkout, envíos, reportes, dashboard, editor visual, marketing y regresión funcional.
- **Pruebas de API e Integración con Postman:**
  - Validación de endpoints REST, códigos de estado, contratos JSON, autenticación y flujos de negocio mediante colecciones de Postman ejecutadas por el equipo de QA.
  - Colecciones versionadas disponibles en [`backend/scripts/`](backend/scripts/):
    - `marketing-centralizado.postman_collection.json`
    - `scrum521.postman_collection.json`

---

## Arquitectura del Repositorio

```text
ua-consultoria-openmind/
├── backend/
│   ├── apps/                     # Módulos independientes de Django (Backend)
│   │   ├── authentication/       # Gestión de usuarios y configuración de login
│   │   ├── catalog/              # Catálogo, productos y gestión de stock
│   │   ├── core/                 # Tienda, pedidos, checkout, promociones y pagos
│   │   ├── landing/              # Página de inicio de la tienda
│   │   ├── shipping/             # Cotización y seguimiento de envíos
│   │   └── visual_config/        # Configuración visual y plantillas
│   ├── config/                   # Configuración principal de Django y pruebas
│   └── scripts/                  # Scripts de apoyo y colecciones Postman
├── frontend/                     # Aplicación cliente en Vite / React / TypeScript
│   ├── public/                   # Recursos estáticos (imágenes, iconos)
│   ├── src/
│   │   ├── components/           # Componentes UI reutilizables
│   │   ├── features/             # Módulos de negocio (storefront, admin)
│   │   └── services/             # Clientes HTTP y llamadas a la API REST
│   └── tests/                    # Pruebas unitarias, funcionales y de regresión
├── docs/                         # Documentación técnica y guías de instalación
├── deploy/                       # Archivos de despliegue
├── docker-compose.yml            # Orquestación de contenedores (backend, db, frontend)
├── EJECUCION_LOCAL.md            # Guía de instalación, ejecución y actualización local
└── README.md                     # Documentación general del repositorio
```

---

## Inicio Rápido y Documentación

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/Felipeamaya15/ua-consultoria-openmind.git
   cd ua-consultoria-openmind
   ```

2. **Consultar los requisitos e instalación local:**
   - **Requisitos previos:** [`docs/instalacion-y-configuracion/requisitos-instalacion.md`](docs/instalacion-y-configuracion/requisitos-instalacion.md)
   - **Ejecución local con Docker Compose:** [`EJECUCION_LOCAL.md`](EJECUCION_LOCAL.md)
   - **Documentación técnica completa:** [`docs/DOCUMENTACION_TECNICA.md`](docs/DOCUMENTACION_TECNICA.md)

---

## Flujo de Trabajo en Git (Convenciones)

Para mantener el orden y la trazabilidad en el código, todos los integrantes deben seguir estas reglas gestionadas por el Responsable de Git:

1. **La rama `main` está protegida.** Nadie puede hacer *commit* directo sin autorización o revisión.
2. Toda nueva funcionalidad o corrección debe trabajarse en una rama separada (por ejemplo, `feature/nombre-tarea` o `bugfix/descripcion`).
3. Para integrar código a `main`, se debe abrir un **Pull Request (PR)** y contar con al menos una aprobación de QA u otro desarrollador.
4. Los mensajes de los *commits* deben ser claros, descriptivos y, en lo posible, referenciar el identificador de la tarea en Jira.
