<div align="center">

# VitalTrace

### Plataforma web de seguimiento integral de salud

**Proyecto académico desarrollado por QuantumMinds**

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-2563EB)
![Licencia](https://img.shields.io/badge/licencia-acad%C3%A9mica-16A34A)
![Backend](https://img.shields.io/badge/backend-Spring%20Boot-6DB33F)
![BFF](https://img.shields.io/badge/BFF-Laravel-FF2D20)
![Contenedores](https://img.shields.io/badge/contenedores-Podman-892CA0)

</div>

---

## Tabla de contenidos

- [Descripción](#descripción)
- [Objetivos](#objetivos)
- [Funcionalidades](#funcionalidades)
- [Arquitectura](#arquitectura)
- [Tecnologías](#tecnologías)
- [Seguridad](#seguridad)
- [Auditoría y resiliencia](#auditoría-y-resiliencia)
- [Requisitos previos](#requisitos-previos)
- [Instalación](#instalación)
- [Variables de entorno](#variables-de-entorno)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Roles](#roles)
- [API](#api)
- [Flujo de trabajo con Git](#flujo-de-trabajo-con-git)
- [Contribución](#contribución)
- [Licencia](#licencia)

## Descripción

**VitalTrace** es una plataforma web orientada al seguimiento continuo de pacientes con enfermedades crónicas o discapacidad. Su propósito es centralizar la información clínica relevante y facilitar la comunicación entre pacientes, familiares, cuidadores y personal de salud.

La plataforma permitirá administrar el historial clínico, diagnósticos, tratamientos, medicamentos, citas, mediciones, recordatorios y alertas tempranas desde una interfaz accesible según el rol de cada usuario.

> VitalTrace no sustituye la valoración ni la atención de profesionales de salud. Su función es apoyar el seguimiento, la organización y la detección oportuna de situaciones que requieren revisión.

## Objetivos

### Objetivo general

Desarrollar una plataforma web segura que centralice la información clínica de seguimiento y facilite el acompañamiento continuo de pacientes con enfermedades crónicas o discapacidad.

### Objetivos específicos

- Registrar y consultar información clínica de manera organizada.
- Facilitar el seguimiento de mediciones, tratamientos y citas.
- Generar alertas tempranas ante valores fuera de rango o controles incumplidos.
- Aplicar permisos de acceso de acuerdo con el rol del usuario.
- Mantener trazabilidad sobre las acciones realizadas dentro del sistema.
- Proteger la confidencialidad e integridad de los datos clínicos.

## Funcionalidades

- Gestión de usuarios y control de acceso por roles.
- Historial clínico longitudinal.
- Registro de diagnósticos, atenciones y tratamientos.
- Administración de medicamentos y recordatorios.
- Registro de mediciones clínicas.
- Gestión de citas y controles.
- Alertas tempranas generadas mediante reglas clínicas.
- Panel de seguimiento para el personal de salud.
- Notificaciones para pacientes y familiares.
- Registro de auditoría de operaciones relevantes.
- Diseño adaptable a computadoras, tabletas y teléfonos.

## Arquitectura

VitalTrace utiliza una arquitectura desacoplada:

- **Laravel** funciona como *Backend for Frontend* (BFF), administra la interacción con el navegador y protege la sesión del usuario.
- **Spring Boot** funciona como núcleo clínico, donde se ejecutan las reglas de negocio, validaciones, alertas y operaciones sobre los datos clínicos.
- **PostgreSQL** almacena la información persistente.
- **Podman** permite ejecutar los componentes en contenedores aislados y reproducibles.
- Laravel no accede directamente a la base de datos clínica; toda operación clínica debe pasar por la API de Spring Boot.

```mermaid
flowchart LR
    P[Paciente] --> WEB[Navegador]
    F[Familiar o cuidador] --> WEB
    S[Personal de salud] --> WEB
    A[Administrador] --> WEB

    WEB -->|HTTPS| BFF[Laravel BFF]
    BFF -->|API REST / JWT| CORE[Spring Boot<br/>Núcleo clínico]

    CORE --> DB[(PostgreSQL)]
    CORE --> ALERT[Motor de alertas]
    CORE --> AUDIT[Auditoría]
    CORE --> NOTIF[Notificaciones]

    PODMAN[Podman] -. contiene .-> BFF
    PODMAN -. contiene .-> CORE
    PODMAN -. contiene .-> DB
```

## Tecnologías

| Tecnología | Uso principal |
|---|---|
| Laravel | BFF, sesión web y comunicación segura con la API |
| Spring Boot | Reglas de negocio y servicios clínicos |
| PostgreSQL | Persistencia de datos |
| HTML, CSS y JavaScript | Interfaz web |
| REST | Comunicación entre servicios |
| JWT | Autorización entre componentes |
| Swagger / OpenAPI | Documentación y pruebas de la API |
| Podman | Contenedores y entorno reproducible |
| Git y GitHub | Control de versiones y colaboración |

## Seguridad

La solución contempla las siguientes medidas:

- Comunicación mediante HTTPS en ambientes de producción.
- JWT transmitido únicamente por canales cifrados.
- Tokens protegidos del lado del servidor y cookies con atributos `HttpOnly`, `Secure` y `SameSite`.
- Contraseñas almacenadas mediante hash seguro con **Argon2id**.
- Validación de permisos en cada operación clínica.
- Cifrado de información sensible en tránsito y en reposo.
- Separación entre la capa web, el núcleo clínico y la base de datos.
- Exclusión de secretos y archivos `.env` del repositorio.

## Auditoría y resiliencia

La auditoría registrará las operaciones relevantes realizadas dentro de la plataforma, incluyendo:

- Usuario responsable.
- Acción ejecutada.
- Recurso afectado.
- Fecha y hora.
- Resultado de la operación.
- Información técnica necesaria para investigar incidentes, sin almacenar contraseñas ni tokens.

Cuando un servicio no esté disponible, el sistema aplicará una **degradación controlada**. Laravel mostrará una respuesta comprensible, evitará operaciones incompletas y conservará la sesión cuando sea seguro hacerlo. La arquitectura podrá incorporar comprobaciones de salud, reintentos limitados, *circuit breaker* y colas para notificaciones.

> La indisponibilidad de la API clínica impide realizar operaciones clínicas nuevas. El sistema no debe simular que una operación fue guardada cuando Spring Boot no la confirmó.

## Requisitos previos

Antes de ejecutar el proyecto, se requiere:

- Git.
- Podman o Podman Desktop.
- Soporte para `podman compose`.
- Puertos configurados según el archivo de composición.
- Un archivo `.env` creado a partir de `.env.example`.

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/QuantumMinds/VitalTrace.git
cd VitalTrace
```

### 2. Crear las variables de entorno

En Linux o macOS:

```bash
cp .env.example .env
```

En PowerShell:

```powershell
Copy-Item .env.example .env
```

Completar los valores requeridos sin subir credenciales reales al repositorio.

### 3. Construir e iniciar los contenedores

```bash
podman compose up --build
```

Para ejecutar en segundo plano:

```bash
podman compose up -d --build
```

### 4. Verificar el estado

```bash
podman ps
```

### 5. Detener el entorno

```bash
podman compose down
```

## Variables de entorno

Ejemplo de configuración:

```env
APP_ENV=local
APP_URL=http://localhost:8000

SPRING_API_URL=http://clinical-core:8080/api/v1

DB_HOST=postgres
DB_PORT=5432
DB_NAME=vitaltrace
DB_USER=vitaltrace
DB_PASSWORD=change_me

JWT_SECRET=change_me
ENCRYPTION_KEY=change_me
```

Nunca deben almacenarse secretos reales dentro de `README.md`, `.env.example`, commits, incidencias o pull requests.

## Estructura del proyecto

La estructura puede organizarse de la siguiente manera:

```text
VitalTrace/
├── bff-laravel/             # Interfaz web y Backend for Frontend
├── clinical-core/           # API y reglas clínicas en Spring Boot
├── database/                # Migraciones, scripts y datos de desarrollo
├── containers/              # Containerfiles y configuración de Podman
├── docs/                    # Diagramas y documentación
├── tests/                   # Pruebas de integración o sistema
├── .env.example             # Plantilla de variables
├── .gitignore
├── compose.yaml
└── README.md
```

## Roles

| Rol | Responsabilidades principales |
|---|---|
| Paciente | Consultar información autorizada, registrar mediciones y revisar recordatorios |
| Familiar o cuidador | Apoyar el seguimiento según los permisos concedidos |
| Personal de salud | Consultar información clínica, registrar atenciones y gestionar alertas |
| Administrador | Gestionar usuarios, permisos, parámetros y configuración general |

Los perfiles clínicos específicos, como médico y enfermero, pueden especializar el rol de personal de salud sin duplicar las reglas comunes de autenticación y autorización.

## API

La API se versionará bajo una ruta similar a:

```text
/api/v1
```

Ejemplos de recursos previstos:

| Método | Endpoint | Descripción |
|---|---|---|
| `POST` | `/api/v1/auth/login` | Autenticar un usuario |
| `GET` | `/api/v1/patients` | Consultar pacientes autorizados |
| `GET` | `/api/v1/patients/{id}` | Consultar el detalle de un paciente |
| `POST` | `/api/v1/appointments` | Registrar una cita |
| `POST` | `/api/v1/measurements` | Registrar una medición |
| `GET` | `/api/v1/alerts` | Consultar alertas |
| `PATCH` | `/api/v1/alerts/{id}` | Actualizar el estado de una alerta |

La especificación de los endpoints se mantendrá mediante **OpenAPI** y podrá consultarse desde Swagger UI cuando el núcleo clínico esté en ejecución.

## Flujo de trabajo con Git

Para evitar cambios directos sobre `main`, cada contribución debe realizarse en una rama independiente:

```bash
git switch main
git pull origin main
git switch -c docs/mejorar-readme
```

Después de realizar los cambios:

```bash
git status
git add README.md .gitignore .env.example
git diff --cached
git commit -m "docs: improve project README"
git push -u origin docs/mejorar-readme
```

Finalmente, se debe crear un **Pull Request** hacia `main`, describiendo:

- Qué se modificó.
- Por qué fue necesario.
- Cómo se verificó.
- Si existen tareas pendientes.

## Contribución

1. Crear o seleccionar una incidencia relacionada con el cambio.
2. Actualizar la rama principal local.
3. Crear una rama con un nombre descriptivo.
4. Realizar cambios pequeños y enfocados.
5. Ejecutar pruebas antes de confirmar los cambios.
6. Usar mensajes de commit claros.
7. Subir la rama y crear un Pull Request.
8. Solicitar revisión antes de fusionar.

Convenciones sugeridas para ramas:

```text
feat/nombre-funcionalidad
fix/nombre-correccion
docs/nombre-documentacion
refactor/nombre-cambio
test/nombre-prueba
```

Ejemplos de commits:

```text
feat: add patient measurement registration
fix: validate expired authentication token
docs: improve project installation guide
test: add alert service integration tests
```

## Licencia

Este repositorio corresponde a un proyecto académico de **QuantumMinds**. Su uso, distribución o modificación debe respetar las condiciones definidas por el equipo y la institución académica.

---

<div align="center">

**QuantumMinds © 2026**

</div>
