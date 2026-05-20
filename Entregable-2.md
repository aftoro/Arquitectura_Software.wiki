# Estructura de Carpetas

La estructura del proyecto fue diseñada siguiendo principios de arquitectura limpia, separación de responsabilidades y desacoplamiento, permitiendo que el sistema sea más mantenible, escalable y preparado para migraciones hacia microservicios.

---

# Estructura General

```plaintext
/
├── aliados/
├── barberia/
├── citas/
├── flask_service/
├── nginx/
├── static/
├── templates/
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
└── MIGRACION_MICROSERVICIOS.md
```

---

# barberia/

Contiene la configuración principal del proyecto Django.

Aquí se centralizan:
- settings globales
- urls principales
- configuración WSGI/ASGI
- configuración general del framework

## Objetivo

Separar la configuración global del proyecto de la lógica del negocio. Esto logra:

- Mejor organización
- Configuración centralizada
- Escalabilidad del sistema

---

# citas/

Contiene la lógica principal del dominio del sistema.

Aquí se maneja:
- reservas
- citas
- servicios
- lógica del negocio principal

También se implementó separación por capas mediante:

```plaintext
domain/
infra/
```

## Objetivo

Separar la lógica del negocio de los detalles técnicos e infraestructura. Esto logra:

- Bajo acoplamiento
- Mayor mantenibilidad
- Facilita pruebas y evolución del sistema

---

# aliados/

Módulo encargado de las integraciones externas y consumo de APIs.

Aquí se implementó:
- Adapter Pattern
- DTOs
- servicios de integración
- consumo de APIs externas

## Objetivo

Aislar toda la lógica de integración externa del resto del sistema. Esto logra:

- Desacoplamiento
- Facilidad para cambiar proveedores externos
- Arquitectura modular
- Mayor mantenibilidad

## Ejemplo

Si una API externa cambia:
- solo se modifica el adapter
- no se modifica la lógica principal del sistema

---

# flask_service/

Corresponde al microservicio desarrollado en Flask.

Representa la migración parcial del monolito hacia una arquitectura de microservicios.

## Objetivo

Aplicar el patrón Strangler Pattern para desacoplar funcionalidades específicas del sistema principal. Esto logra:

- Escalabilidad independiente
- Despliegue independiente
- Evolución progresiva del monolito
- Reducción del acoplamiento

---

# nginx/

Contiene la configuración de Nginx como API Gateway y reverse proxy.

## Responsabilidades

- Distribuir peticiones
- Centralizar el acceso al sistema
- Redireccionar tráfico entre servicios

## Flujo

```plaintext
Cliente → Nginx → Django / Flask
```

## Beneficios

- Punto único de entrada
- Mejor organización de servicios
- Arquitectura distribuida más limpia

---

# templates/ y static/

Contienen los recursos visuales del sistema.

## templates/

Almacena:
- vistas HTML
- plantillas frontend

## static/

Almacena:
- CSS
- JavaScript
- imágenes
- archivos estáticos

## Objetivo

Separar la capa visual de la lógica backend. Esto logra:

- Mejor mantenibilidad
- Organización frontend/backend
- Reutilización de componentes

---

# docker-compose.yml

Archivo encargado de orquestar todos los servicios del sistema.

Incluye:
- Django
- Flask
- Nginx
- Redis
- Base de datos

## Objetivo

Permitir despliegues reproducibles mediante contenedores. Esto logra:

- Portabilidad
- Facilidad de despliegue
- Entornos consistentes
- Escalabilidad

---

# MIGRACION_MICROSERVICIOS.md

Documento utilizado para planificar y documentar la transición del monolito hacia microservicios.

## Objetivo

Documentar la estrategia de evolución del sistema utilizando Strangler Pattern. Esto logra:

- Mejor documentación técnica
- Trazabilidad arquitectónica
- Planeación de evolución del sistema

---

# Principios Aplicados

La estructura fue diseñada aplicando:

- Separation of Concerns
- Clean Architecture
- Bajo acoplamiento
- Alta cohesión
- Modularidad
- Escalabilidad
- Arquitectura híbrida monolito + microservicios

---

# Resumen Arquitectónico

La arquitectura del sistema fue diseñada para permitir:
- crecimiento progresivo
- integración con servicios externos
- migración gradual hacia microservicios
- despliegue distribuido usando Docker y Nginx
- desacoplamiento entre capas y componentes

Esto permite que el sistema sea:
- mantenible
- extensible
- resiliente
- preparado para entornos reales de producción

# Diagramas actualizados

### Diagrama de clases
<img width="1568" height="1584" alt="Clases Final" src="https://github.com/user-attachments/assets/f10190a2-e9c3-450c-bf9b-fc984691ae4e" />

### Diagrama de Secuencia
<img width="1904" height="1760" alt="Secuencia Final" src="https://github.com/user-attachments/assets/42bc63db-43d9-4d8d-97c4-9b764a318371" />

### Diagrama de dominio
<img width="1296" height="1184" alt="Dominio Final" src="https://github.com/user-attachments/assets/5eeedfa6-c63a-4359-b3f5-099472d540de" />


# Preparación para API Gateway (Visión de Escalabilidad)

El sistema fue diseñado pensando en una futura arquitectura distribuida basada en microservicios.

Actualmente, Nginx funciona como API Gateway y actúa como punto único de entrada para las peticiones del cliente.

```plaintext
Cliente
   ↓
Nginx
   ↓
├── Django
└── Flask
```

## ¿Qué permite esta arquitectura?

- Separar responsabilidades entre servicios
- Escalar Django y Flask de manera independiente
- Centralizar rutas y tráfico mediante Nginx
- Facilitar futuras migraciones a microservicios
- Reducir acoplamiento entre componentes

## Componentes que preparan esta escalabilidad

- `nginx/` -> API Gateway y reverse proxy
- `flask_service/` -> microservicio desacoplado
- `docker-compose.yml` -> orquestación de servicios
- `aliados/` -> integraciones externas desacopladas

## Beneficios

- Escalabilidad horizontal
- Arquitectura modular
- Mayor mantenibilidad
- Evolución progresiva usando Strangler Pattern
- Preparación para entornos distribuidos