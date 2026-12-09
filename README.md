# EVCharging — Sistema distribuido de gestión de puntos de recarga

Sistema distribuido para gestionar una red de **puntos de recarga de vehículos eléctricos**: alta y autenticación de los puntos, seguimiento de su estado en tiempo real, solicitudes de recarga de los conductores, alertas meteorológicas y un panel web de monitorización.

Proyecto de la asignatura **Sistemas Distribuidos** (Grado en Ingeniería Informática, Universidad de Alicante, curso 2025-26).

**Tecnologías:** NestJS · GraphQL (Apollo) · TypeORM · PostgreSQL · Apache Kafka · Python (Flask, sockets) · React + TypeScript (Vite) · Docker Compose · HTTPS/TLS

---

## Arquitectura

```mermaid
flowchart LR
    subgraph Clientes
        FE[Frontend<br/>React + Vite]
        DR[Driver<br/>Python + Flask]
    end

    subgraph Servicios
        CEN[EV_Central<br/>NestJS + GraphQL]
        REG[EV_Registry<br/>NestJS + GraphQL]
        W[EV_Weather<br/>Python + Flask]
    end

    subgraph "Punto de recarga (x N)"
        MON[CP Monitor]
        ENG[CP Engine]
    end

    K[(Apache Kafka)]
    DB[(PostgreSQL)]
    OW([API OpenWeather])

    FE -- GraphQL / HTTPS --> CEN
    DR -- comandos --> K
    K -- comandos --> CEN
    CEN -- comandos --> K
    K -- comandos --> ENG
    MON -- sockets TCP --> ENG
    MON -- registro / GraphQL HTTPS --> REG
    MON -- estado / GraphQL HTTPS --> CEN
    W -- alertas / GraphQL HTTPS --> CEN
    W --> OW
    CEN --> DB
    REG --> DB
```

### Componentes

| Servicio | Carpeta | Tecnología | Función |
|---|---|---|---|
| **EV_Central** | `sv-central/` | NestJS, GraphQL, TypeORM, KafkaJS | Núcleo del sistema: puntos de recarga, estados, alertas, registro de eventos y comandos. Recibe las peticiones de los conductores por Kafka y envía órdenes a los puntos de recarga. |
| **EV_Registry** | `ev_registry/` | NestJS, GraphQL, TypeORM | Alta, modificación y baja de puntos de recarga en la base de datos. |
| **Punto de recarga** | `charging_point/cp/` | Python | Pareja **Monitor + Engine** comunicados por sockets TCP. El Monitor vigila el Engine, se registra y autentica ante el sistema e informa de su estado a la central. El Engine simula la recarga y recibe comandos por Kafka. |
| **Driver** | `driver/` | Python, Flask, Kafka | Conductor que solicita recargas, desconexiones y consulta el estado de los puntos. Cada réplica expone una pequeña interfaz web. |
| **EV_Weather** | `weather/` | Python, Flask | Consulta la temperatura de las ciudades de los puntos de recarga en OpenWeather y avisa a la central cuando hace demasiado frío para cargar. |
| **Frontend** | `front/frontend-app/` | React 19, TypeScript, Vite | Panel de monitorización de los puntos de recarga. |
| **Infraestructura** | `docker-compose.yml` | Docker Compose | PostgreSQL 15, Kafka + Zookeeper (Confluent 7.5) y todos los servicios en una red común. |

### Topics de Kafka

Se crean al arrancar con `init-kafka.sh`:

| Topic | Productor → Consumidor |
|---|---|
| `Driver.Commands` | Driver → Central |
| `Central.Driver.Commands` | Central → Driver |
| `Central.CP.Commands` | Central → Puntos de recarga |

### API GraphQL de la central

| Tipo | Operaciones |
|---|---|
| Consultas | `findAllCps`, `findOneCp`, `findAllCitiesCp`, `readAllStatusCP`, `findAllCiudades`, `log` |
| Mutaciones | `authenticateCp`, `updateCp`, `unlinkCp`, `updateStatusCP`, `postCommand`, `createAlert`, `removeAlert`, `createLog` |

El registro (`ev_registry`) expone `findAllCps`, `findOneCp`, `createCp`, `registerCp`, `updateCp` y `deleteCp`.

### Seguridad

- La central y el registro solo aceptan **HTTPS**, con certificados TLS propios montados en los contenedores.
- Los puntos de recarga deben **registrarse y autenticarse** antes de operar, y pueden desvincularse desde la central.

---

## Puesta en marcha

### Requisitos

- Docker y Docker Compose
- OpenSSL (para generar los certificados)
- Una API key gratuita de [OpenWeather](https://openweathermap.org/api) para el servicio meteorológico

### 1. Generar los certificados TLS

```bash
cd certs
./generate-certs.sh        # en Windows: ./generate-certs.ps1
cd ..
```

### 2. Configurar la API key de OpenWeather

Define la variable `OPENWEATHER_API` del servicio `ev_weather` en `docker-compose.yml` con tu propia clave.

### 3. Arrancar el sistema

```bash
# ./deploy.sh <número de puntos de recarga> <número de conductores>
./deploy.sh 3 2
```

`deploy.sh` construye las imágenes y levanta todos los servicios. Para cambiar el número de réplicas sin reconstruir:

```bash
./scale.sh 5 3
```

### Puertos

| Servicio | URL |
|---|---|
| Frontend | http://localhost:8862 |
| Central (GraphQL) | https://localhost:4000/graphql |
| Registro (GraphQL) | https://localhost:4001/graphql |
| Interfaz de los conductores | http://localhost:9200 – 9299 (una por réplica) |
| Monitor de los puntos de recarga | http://localhost:9100 – 9199 (uno por réplica) |
| PostgreSQL | localhost:5432 |
| Kafka | localhost:9092 |

Al usar certificados autofirmados, el navegador pedirá aceptarlos la primera vez que se abra la central o el registro.

---

## Autores

- **Artur Ramazanov Anichkin** — [ara139-ua](https://github.com/ara139-ua)
- **Yevhenii Edelshteyn** — [ye13-ua](https://github.com/ye13-ua)
