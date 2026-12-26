# Sabores de Barbarita — Backend

API REST del sistema de gestión para el negocio de comida por encargo **Sabores de Barbarita** (Surquillo, Lima). Proyecto grupal del curso (ISIL, NRC 3708, 2026-2).

- **Frontend desplegado:** https://sbint.netlify.app/
- **API / Swagger desplegado:** https://proyecto-int-backend.onrender.com/docs

## Funcionalidades principales
- **Autenticación y roles (`/api/auth`):** registro, login con JWT + bcrypt (`owner` y `employee`). El primer usuario registrado queda como `owner`; los siguientes, como `employee`.
- **Productos y recetas (`/api/productos`):** catálogo por categoría y receta por insumo (con copia de receta al crear pedidos).
- **Insumos y stock (`/api/insumos`):** control de stock, reservas automáticas y movimientos/mermas.
- **Pedidos (`/api/pedidos`):** flujo completo (`Pendiente de pago` → `Confirmado` → `En preparación` → `Listo para entrega` → `Entregado` / `Cancelado`), validación de pago con comprobante (HU024) y entrega con evidencia o receptor (HU025).
- **Calendario y tope diario (`/api/calendario`, `/api/configuracion`):** ocupación por día, tope configurable (HU019) y alertas (HU020).
- **Lista de compras (`/api/compras`):** cálculo semanal automático con presupuesto estimado e ingreso rápido al almacén.
- **Dashboard de rentabilidad y mermas (`/api/dashboard`):** ingresos comprobados, utilidad estimada, top productos y mermas valorizadas (solo `owner`).

## Tecnologías
- Python 3.12 · FastAPI · SQLAlchemy 2.0
- PostgreSQL 16 (Supabase en producción; Docker en local; SQLite en tests)
- PyJWT · bcrypt · Pydantic Settings · pytest

## Cómo correr el proyecto en local
1. Crea y activa el entorno virtual:
   - Windows: `python -m venv .venv` y luego `.venv\Scripts\activate`
   - Mac/Linux: `python3.12 -m venv .venv` y luego `source .venv/bin/activate`
2. Instala dependencias: `pip install -r requirements.txt`
3. Copia `.env.example` a `.env` y ajusta `DATABASE_URL` y `SECRET_KEY`.
4. Levanta PostgreSQL con Docker: `docker compose up -d`
   - *Tip:* si el puerto `5432` ya está ocupado, cambia `POSTGRES_PORT` y el puerto en `DATABASE_URL` al mismo valor (ej. `5434`) y vuelve a ejecutar `docker compose up -d`.
5. Inicia la API: `uvicorn app.main:app --reload`
6. Abre la documentación interactiva en http://localhost:8000/docs

## Variables de entorno

| Variable | Descripción |
|---|---|
| `DATABASE_URL` | `postgresql+psycopg://usuario:clave@host:puerto/bd` |
| `SECRET_KEY` | Clave para firmar los JWT. Usa una larga y aleatoria. |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Duración del token (por defecto 60). |
| `CORS_ORIGINS` | Lista JSON de orígenes permitidos (por defecto `http://localhost:5173` y `http://localhost:3000`). |
| `POSTGRES_PORT` | Puerto del host para el contenedor de Postgres (solo lo usa Docker Compose). |

## Tests
Los tests usan SQLite en memoria (no necesitan Postgres ni Docker). Resultado actual: **60/60 pruebas pasando**.
- Ejecutar: `pytest` o `pytest -v`

## Estructura principal
- `app/main.py` — instancia FastAPI, CORS, routers, `/health` y migraciones idempotentes (`migrations.py`)
- `app/database.py`, `app/models.py`, `app/schemas.py`, `app/deps.py`, `app/stock.py`
- `app/core/` — configuración (`.env`) y seguridad (bcrypt + JWT)
- `app/routers/` — `auth`, `productos`, `insumos`, `pedidos`, `compras`, `configuracion`, `calendario_entregas`, `dashboard`
- `app/services/` — lógica de calendario y dashboard de rentabilidad/mermas
- `tests/` — pruebas automatizadas con pytest

## Equipo (ISIL — NRC 3708)
- Gabriel Alejandro Martínez Labrador (Product Owner)
- Carlos André Hinostroza Altamirano (Scrum Master)
- David Adrian Aguirre Ortiz (Developer / Integrador)
- Olenka Yahaira Gibbons Estrada (Developer)
- José Yone Ramírez Campos (Developer — Sprint 4: HU019, HU025, HU027)

Repositorios originales del equipo: https://github.com/gabomartinez21/proyecto-int-backend y https://github.com/gabomartinez21/proyecto-integral-front