# Gastwall - Full Stack Personal Finance App

Gastwall es una aplicación web completa para la gestión de finanzas personales. Permite a los usuarios administrar sus cuentas, registrar ingresos y gastos, crear categorías personalizadas y visualizar su estado financiero a través de un dashboard interactivo.

## Arquitectura y Tecnologías

El proyecto está dividido en tres repositorios (backend, frontend e infraestructura) y utiliza las siguientes tecnologías:

* **Backend:** Python 3.12, FastAPI, SQLAlchemy, JWT (autenticación).
* **Frontend:** HTML5, Tailwind CSS, JavaScript (Vanilla).
* **Base de Datos:** PostgreSQL 16.
* **Infraestructura:** Docker, Docker Compose, Nginx.

## Cómo ejecutar el proyecto completo

Para levantar todo el stack (backend, frontend y base de datos) en tu máquina local, sigue estos pasos:

1. Clona este repositorio principal (el que contiene el archivo `docker-compose.yml`).
2. Asegúrate de tener el backend y el frontend clonados en la misma carpeta, o ajusta las rutas en el `docker-compose.yml`:
   ```bash
   git clone https://github.com/PedroRetamal/gastwall-api.git gastwall_api
   git clone https://github.com/PedroRetamal/gastwall-frontend.git gastwall_frontend
   ```
3. Crea un archivo `.env` basándote en el archivo `.env.example`:
   ```bash
   cp .env.example .env
   ```
4. Levanta los contenedores:
   ```bash
   docker compose up -d --build
   ```
5. Crea las tablas iniciales en la base de datos:
   ```bash
   docker compose exec api python init_db.py
   ```

Ahora abre tu navegador en `http://127.0.0.1:8080` para usar la aplicación con su frontend.
Esta es la lista completa de las URL del proyecto:
* **Aplicación Web (Frontend):** `http://127.0.0.1:8080`
* **Documentación de la API (Backend):** `http://127.0.0.1:8001/docs`
* **API en crudo (JSON):** `http://127.0.0.1:8001`

## Endpoints Principales (API)

* `POST /usuarios/registro` - Registrar usuario.
* `POST /usuarios/login` - Iniciar sesión (devuelve token JWT).
* `GET /transacciones` - Listar transacciones.
* `POST /transacciones` - Crear transacción.
* `GET /cuentas` - Listar cuentas.
* `POST /cuentas` - Crear cuenta.
* `DELETE /cuentas/{id}` - Borrar una cuenta.
* `GET /categorias` - Listar categorías.
* `POST /categorias` - Crear categoría.
* `DELETE /categorias/{id}` - Borrar una categoría.

## Autor

Pedro Retamal
