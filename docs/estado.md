# Estado del proyecto

Actualizado: 2026-12-23. Próxima historia: **HU-03 (crear producto)**.

## 1. Qué está hecho

- **HU-01** (inicio de sesión) y **HU-02** (control de roles) están mergeadas en `main` (PR #3 y #4), solo la parte de API. Solo queda por mergear el PR de este documento (`docs/estado`).
- La CI de `main` (`e2a6ad2`) está en verde: lint, check, migraciones y 34 tests.
- Endpoints: `GET /health`, `GET /auth/csrf`, `POST /auth/login`, `POST /usuarios` (solo admin).
- Según la definición de terminado (`docs/requisitos.md`, sección 12), ninguna historia está cerrada: falta interfaz y despliegue.

## 2. Primer paso para retomar

1. Abrir Docker Desktop y, desde la raíz, `docker compose up -d db`.
2. Mergear el PR de `docs/estado`, si sigue abierto.
3. Crear la rama de HU-03 desde `main` al día: `git switch main`, `git pull`, `git switch -c feature/HU-03-crear-producto`.
4. En `api/`, activar `.venv`, y correr `python manage.py migrate` y `pytest` antes de tocar código. No hace falta exportar variables: `settings.py` lee el `.env` de la raíz.

## 3. HU-03: qué tener en cuenta

- App nueva `api/productos/`, con el mismo estilo que `usuarios/`. Campos: `docs/requisitos.md`, sección 9.
- Al crear, el stock queda en 0 y no se acepta `stock_actual` desde la petición (ADR-001, HU-04).
- SKU repetido responde **409**. DRF responde 400 por defecto; cubrir también la carrera entre dos peticiones (`IntegrityError`), como en `POST /usuarios`.
- `UNIQUE(sku)` y `CHECK (stock_actual >= 0)` en `Meta.constraints`; dinero en enteros (ADR-006).
- Por decidir antes de empezar:
  - Quién crea productos. La tabla de roles (sección 5) se los da a `admin` y no los menciona para `operador`, así que lo natural es `EsAdmin`.
  - Si el SKU distingue mayúsculas (`ABC-1` y `abc-1`).

## 4. Pendientes

- Esqueleto de `web/` (sin `package.json`; el job web de la CI pasa porque omite sus pasos) y despliegue con URL pública. Propuesta: hacerlos justo después de la API de HU-03.
- Falta `POST /auth/logout`; la sesión dura 2 semanas.
- Despliegue detrás de proxy HTTPS: faltan `SECURE_PROXY_SSL_HEADER` y `CSRF_TRUSTED_ORIGINS`, o el login podría dar 403. Aún no hay configuración de despliegue.
- Limpieza de restos de Node: `api/src/` (solo `.gitkeep`). Propuesto, sin confirmar.
- `CORS_ORIGIN` en `.env.example` aún no se usa: decidir al montar el frontend.
- La purga de `registrar_fallo` no usa el índice de `intentos_login_fallidos` (haría falta uno sobre `creado_en`).
- La normalización de email está duplicada en `bloqueo._clave`, `LoginView`, `UsuarioSerializer` y `UsuarioManager`.
- Fuera de HU-01/HU-02: editar, desactivar y listar usuarios.
- Los endpoints de movimientos, compras, ventas y anulaciones deben probar el 403 con los permisos de HU-02.

## 5. Sin verificar

- La migración `usuarios/0002` con emails que ya difieran solo en mayúsculas: el `UPDATE` fallaría y habría que resolverlo a mano.
- Concurrencia real al crear usuarios (la carrera se simuló en el test).
- El 2026-12-23 no se corrieron los tests en local (Docker apagado); el resultado es el de la CI del 2026-10-13.

## 6. Decisiones que no están en un ADR

- `POST /usuarios` es solo para el rol `admin`. "Panel del admin" se interpretó como el rol, no como el `/admin` de Django (no está instalado).
- Los emails se guardan en minúscula y son únicos sin distinguir mayúsculas (`UNIQUE(Lower(email))`, además de `unique=True`, que `check` exige). Se podría registrar como ampliación del ADR-008.
- La migración `0002` incluye un paso de datos que pasa a minúscula los emails existentes.
- Los validadores de contraseña se aplican solo al crear usuarios (`POST /usuarios` y `createsuperuser`), no al hacer login. La similitud compara `email` y `nombre`.
- El email del login tiene tope de 254 caracteres (largo de la columna); si pasa, responde 400.
- Una creación simultánea del mismo email responde 400 (se captura `IntegrityError`).
- `ruff` excluye las migraciones generadas por Django.
- Sin sesión, los endpoints protegidos responden 403 y no 401 (ya está en el ADR-008).
- Se mantiene un solo repositorio con `api/` y `web/`; una app de Django por área (`usuarios`, `productos`, ...), creada con su primera historia. Es una recomendación, sin objeciones hasta ahora.
- `EsOperadorOAdmin` se mantiene aunque el `CHECK` de la base ya garantiza el rol (decisión del usuario).
