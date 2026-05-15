# Sistema de Gestión de Licitaciones

> Plataforma centralizada para la visualización, seguimiento y gestión de procesos de licitación pública.

Este proyecto es una aplicación web moderna diseñada para facilitar a los usuarios el acceso a información crítica sobre procesos de adjudicación y licitaciones. Permite filtrar resultados, visualizar estados de procesos en tiempo real y acceder a noticias relevantes del sector, beneficiando tanto a entidades gubernamentales como a proveedores privados.

---

![build](https://img.shields.io/badge/build-passing-brightgreen)
![coverage](https://img.shields.io/badge/coverage-85%25-yellowgreen)
![license](https://img.shields.io/badge/license-MIT-blue)
![version](https://img.shields.io/badge/version-1.0.0-blueviolet)

## Tabla de contenidos

1. [Instalación y configuración](#instalación-y-configuración)
2. [Uso](#uso)
3. [API y Endpoints](#api-y-endpoints)
4. [Desarrollo y pruebas](#desarrollo-y-pruebas)
5. [Docker](#docker)
6. [Despliegue y CI](#despliegue-y-ci)
7. [Contribuir](#contribuir)
8. [Seguridad y buenas prácticas](#seguridad-y-buenas-prácticas)
9. [Licencia y contacto](#licencia-y-contacto)
10. [Extras](#extras)

---

## Instalación y configuración

### Requisitos previos

Para ejecutar este proyecto localmente, asegúrate de tener instalado:

- **Node.js**: v18.x o superior
- **npm**: v9.x o superior (o Yarn/pnpm)
- **PostgreSQL**: v14.x (para el backend)
- **Git**: Para clonar el repositorio

### Clonar repositorio

```bash
git clone https://github.com/frede/proyecto-final-front.git
cd proyecto-final-front
```

### Variables de entorno

Crea un archivo `.env` en la raíz del proyecto (tanto para frontend como para backend si aplica) basándote en el siguiente ejemplo:

```env
# Configuración del Backend
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_USER=admin
DB_PASSWORD=secret
DB_NAME=licitaciones_db
JWT_SECRET=tu_clave_secreta_super_segura

# Configuración del Frontend
VITE_API_URL=http://localhost:3000/api
VITE_APP_TITLE=Sistema de Licitaciones
```

### Instalación de dependencias

Ejecuta el siguiente comando en la raíz del proyecto para instalar todas las librerías necesarias:

```bash
npm install
```

### Migraciones y seeders

Si estás configurando el entorno con el backend, ejecuta los comandos para preparar la base de datos:

```bash
# Ejecutar migraciones
npm run migrate

# Poblar la base de datos con datos de prueba
npm run seed
```

### Iniciar en desarrollo

Para levantar el entorno de desarrollo local:

```bash
# Iniciar frontend (Puerto por defecto: 5173)
npm run dev

# Iniciar backend (en una terminal separada, Puerto por defecto: 3000)
npm run start:backend
```

---

## Uso

### Cómo ejecutar

Una vez iniciados los servicios, abre tu navegador en:
`http://localhost:5173`

### Ejemplos de uso

**1. Obtener lista de licitaciones (cURL):**

```bash
curl -X GET http://localhost:3000/api/licitaciones \
  -H "Authorization: Bearer <TU_TOKEN_JWT>"
```

**2. Filtrar por estado de adjudicación:**
Accede a la interfaz, dirígete a la sección de "Filtros" y selecciona "Adjudicada". La tabla se actualizará automáticamente.

**3. Suscribirse a noticias:**
Ingresa tu email en el componente `News` al final de la página principal para recibir actualizaciones.

### Credenciales de prueba

Para acceder a las funciones administrativas en el entorno local:

- **Usuario**: `admin@licitaciones.com`
- **Contraseña**: `admin1234`

---

## API y Endpoints

El backend expone los siguientes endpoints principales:

| Método | Ruta                    | Parámetros          | Descripción                             |
| :----- | :---------------------- | :------------------ | :-------------------------------------- |
| `GET`  | `/api/licitaciones`     | `page`, `limit`     | Lista todas las licitaciones paginadas. |
| `GET`  | `/api/licitaciones/:id` | `id`                | Detalle de una licitación específica.   |
| `POST` | `/api/licitaciones`     | `body` (JSON)       | Crea una nueva licitación (Admin).      |
| `PUT`  | `/api/licitaciones/:id` | `id`, `body`        | Actualiza una licitación existente.     |
| `POST` | `/api/auth/login`       | `email`, `password` | Autentica al usuario y devuelve un JWT. |

**Ejemplo de respuesta JSON (`GET /api/licitaciones/1`):**

```json
{
  "id": 1,
  "titulo": "Construcción Puente Central",
  "estado": "En Proceso",
  "presupuesto": 5000000,
  "fecha_limite": "2026-12-31"
}
```

---

## Desarrollo y pruebas

### Scripts útiles

- `npm run dev`: Inicia el servidor de desarrollo de Vite.
- `npm run build`: Genera el bundle de producción en la carpeta `dist`.
- `npm run lint`: Ejecuta ESLint para verificar errores de estilo.
- `npm run preview`: Previsualiza la build de producción localmente.

### Tests

Para asegurar la calidad del código, contamos con tests unitarios y de integración:

```bash
# Ejecutar todos los tests
npm run test

# Ejecutar tests con reporte de cobertura
npm run test:coverage
```

### Linters y formateadores

Se recomienda usar las extensiones de **ESLint** y **Prettier** en VS Code. El proyecto ya incluye una configuración predefinida en `eslint.config.js`.

---

## Docker

Puedes levantar todo el stack tecnológico (App + DB) usando Docker Compose:

```yaml
# docker-compose.yml
version: "3.8"

services:
  db:
    image: postgres:14
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: licitaciones_db
    ports:
      - "5432:5432"

  app:
    build: .
    ports:
      - "5173:5173"
    environment:
      VITE_API_URL: http://localhost:3000/api
    depends_on:
      - db
```

Para iniciar: `docker-compose up -d`

---

## Despliegue y CI

### Pasos para producción

1. Realizar el build: `npm run build`.
2. Subir el contenido de `dist/` a un hosting estático (Vercel, Netlify, GitHub Pages).
3. Configurar las variables de entorno en el panel del proveedor.

### CI Pipeline (GitHub Actions)

Ejemplo de flujo básico `.github/workflows/ci.yml`:

```yaml
name: CI Workflow

on: [push, pull_request]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Install dependencies
        run: npm install
      - name: Run Linter
        run: npm run lint
      - name: Run Tests
        run: npm run test
      - name: Build
        run: npm run build
```

---

## Contribuir

1. Haz un **Fork** del proyecto.
2. Crea una nueva rama (`git checkout -b feature/NuevaFuncionalidad`).
3. Realiza tus cambios y haz **Commit** (`git commit -m 'Añade nueva funcionalidad'`).
4. Sube los cambios a tu rama (`git push origin feature/NuevaFuncionalidad`).
5. Abre un **Pull Request**.

---

## Seguridad y buenas prácticas

- **NO SUBAS EL ARCHIVO .env**: Asegúrate de que esté en el `.gitignore`.
- **Secretos**: Usa servicios como AWS Secrets Manager o GitHub Secrets para producción.
- **SSL**: Fuerza siempre el uso de HTTPS en producción.
- **Backups**: Realiza copias de seguridad periódicas de la base de datos PostgreSQL.

---

## Licencia y contacto

Este proyecto está bajo la Licencia **MIT**.

**Autor**: Federick Iribarren  
**Email**: [frederickiribarren@gmail.com]  
**LinkedIn**: [https://www.linkedin.com/in/federickiribarren/](https://www.linkedin.com/in/federickiribarren/)

---

## Extras

### Estructura de carpetas sugerida

```text
src/
├── assets/         # Imágenes, fuentes, estilos globales
├── components/     # Componentes reutilizables (Header, Footer, Form)
├── hooks/          # Custom hooks de React
├── services/       # Llamadas a la API (Axios/Fetch)
├── utils/          # Funciones de ayuda y constantes
└── App.jsx         # Componente raíz
```
