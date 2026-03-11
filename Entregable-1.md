# Wiki Técnica — Arquitectura_Software (Barbería / Citas)

Repositorio: `aftoro/Arquitectura_Software`  
Fecha: 2026-03-11

---

## 1) Justificación de la estructura de carpetas elegida

Este proyecto sigue la estructura típica de **Django** separando claramente:

- **Configuración del proyecto (composición/plataforma)**: `barberia/`
- **Dominio y lógica de negocio (citas)**: `citas/`
- **Presentación (HTML templates)**: `templates/`
- **Entrada/operación del proyecto**: `manage.py`, `requirements.txt`
- **Persistencia local (dev)**: `db.sqlite3`

### 1.1 `barberia/` — Proyecto Django (configuración global)
Contiene los archivos que “arman” el sistema:

- `settings.py`
- `urls.py`
- `wsgi.py` / `asgi.py`

**Justificación**: mantener la configuración en un módulo dedicado evita mezclar decisiones de infraestructura (framework, middlewares, settings) con la lógica del negocio (citas). Esto permite escalar el proyecto agregando más apps (ej. pagos, inventario) sin degradar la mantenibilidad.

### 1.2 `citas/` — App de negocio (gestión de citas)
Esta carpeta agrupa el caso de uso principal del sistema. Internamente se observa una separación por responsabilidades (estilo “capas”):

**a) Presentación / API**
- `citas/urls.py`: expone rutas HTTP.
- `citas/views.py`: controladores (DRF `APIView`) delgados; validan y delegan a servicios.
- `citas/serializers.py`: validación/serialización de entradas/salidas.

**b) Lógica de aplicación**
- `citas/services.py`: orquestación del caso de uso (crear cita, login, registro), manejo de errores de negocio.

**c) Dominio**
- `citas/domain/builders.py`: patrón Builder para construir/validar/persistir `Cita`.

**d) Infraestructura**
- `citas/infra/factories.py`: factory de notificaciones (Email/SMS/Mock) configurable por variable de entorno.

**e) Persistencia**
- `citas/models.py`: modelos ORM (Cliente, Barbero, Servicio, Horario, Cita).
- `citas/migrations/`: migraciones.

**Justificación**:
- Permite que las views no contengan reglas de negocio (mejor testabilidad y claridad).
- Centraliza el flujo principal en services, facilitando reutilización (misma lógica para API, jobs, etc.).
- Encapsula construcción/validación de una cita en el Builder (dominio).
- Aísla detalles cambiantes (notificaciones) en infr (permite swap de implementación sin romper el core).

### 1.3 `templates/` — UI server-side (SSR)
Se utiliza para páginas HTML (por ejemplo páginas de registro/login/crear).  
**Justificación**: separar templates del código Python y mantener la posibilidad de convivir con endpoints API.

---

## 2) Diagrama de secuencia de la funcionalidad más compleja implementada (Crear Cita)

<img width="4700" height="1000" alt="image" src="https://github.com/user-attachments/assets/c551c2a5-1396-4928-b0c2-0a060bb2052a" />


La funcionalidad con mayor orquestación es Crear Cita (`POST /api/citas/crear/`) porque integra:

1. Validación de payload (serializer).
2. Búsquedas en BD de cliente/barbero/servicio.
3. Validación de disponibilidad de horario.
4. Construcción y persistencia de la cita (Builder).
5. Notificación al cliente (Factory selecciona canal por `NOTIFIER_TYPE`).


---

## 3) Preparación del sistema para un API Gateway (visión de escalabilidad)

Aunque actualmente es un monolito Django, el proyecto ya tiene decisiones que facilitan su evolución y exposición detrás de un API Gateway (Kong / NGINX / Apigee / API Gateway Cloud):

### 3.1 Separación explícita de endpoints API por prefijo `/api/`
En `citas/urls.py` se distinguen rutas de UI (páginas) y rutas API (JSON) mediante el prefijo:

- `/registro/`, `/login/`, `/crear/` (páginas)
- `/api/registro/`, `/api/login/`, `/api/citas/crear/`, etc. (API)

**Beneficio para Gateway**:
- Enrutamiento simple por path: el gateway puede rutear todo `/api/*` hacia el backend.
- Permite evolucionar el front-end por separado sin cambiar la API.

### 3.2 Lógica de negocio centralizada en servicios (extraíble a microservicio)
El caso de uso principal está en `CitaService` y no “pegado” a la capa HTTP.  
**Beneficio para escalabilidad**:
- Si se decide separar `citas` como microservicio (appointments-service), el cambio principal sería mover la capa HTTP (views/urls) y mantener el service como núcleo.

### 3.3 Infraestructura desacoplada por factorías (notificaciones configurables)
`NotificationFactory` elige canal según `NOTIFIER_TYPE` (env var).  
**Beneficio para escalabilidad**:
- Configurable por ambiente.
- Facilita reemplazar “Email/SMS directo” por un patrón asíncrono (publicar a cola/event bus) sin romper el flujo principal.

### 3.4 Recomendaciones para completar la preparación “API Gateway Ready”
Para una integración completa con API Gateway y despliegues multi-instancia, se recomienda:

- **Versionado de API**: `/api/v1/...`
- **Health checks**: `/health` y `/ready` para balanceadores y despliegue.
- **Auth centralizable**: JWT/OAuth2, de forma que el gateway valide tokens y el backend confíe en claims.
- **Rate limiting / throttling**: (gateway) + límites por endpoint/usuario.
- **CORS y headers**: controlados por gateway.
- **DB de producción**: migrar de SQLite a Postgres/MySQL para concurrencia real y escalado horizontal.
- **Observabilidad**: logging estructurado, trazas (correlation-id) para que el gateway propague `X-Request-Id`.

