# Contexto del Sistema
**DiagAuto** utiliza una **arquitectura desacoplada**. Este repositorio contiene exclusivamente la API REST del backend, la cual es consumida por el frontend a través de HTTP/JSON.
• **[Repositorio del Frontend]**(https://github.com/Josecgh/diagAuto-frontend).
• **Backend (Este Repositorio)**: API REST desarrollada con Spring Boot que expone sus endpoints bajo el prefijo `api/v1`.
• **Capa de Base de Datos**: MySQL (Entorno de producción ejecutándose mediante Docker) / H2 (Base de datos en memoria para desarrollo local).

## Tecnologías Utilizadas (Tech Stack)
**Lenguaje**: Java 21 | Lenguaje de programación principal que aprovecha las características modernas de la última versión LTS.
**Framework**: Spring Boot 3.x / 4.x | Uso de Spring Web MVC, Data JPA, Validation y Security.
**Base de Datos**: MySQL / H2 | MySQL para producción y H2 para desarrollo local y pruebas en memoria.
**Herramienta de Construcción**: Maven | Gestión de dependencias y automatización del ciclo de vida del proyecto.
**Librerías de Soporte**: Lombok | Utilizado para eliminar el código repetitivo (boilerplate) como Getters, Setters y Constructores.
**Contenedores**: Docker Compose | Orquesta el servicio de la base de datos MySQL en el entorno local.

## Arquitectura en Capas
La aplicación sigue el patrón arquitectónico clásico **Controlador** → **Servicio** → **Repositorio**. Se utilizan de forma explícita Objetos de Transferencia de Datos (DTOs) y mapeadores para aislar el modelo de persistencia de datos del contrato externo de la API.
```mermaid
graph TD
    Client[Frontend / Cliente API] -->|HTTP JSON| Controller[Controlador]
    Controller -->|DTO Entrada / Salida| Service[Servicio]
    Service -->|Entidad| Repository[Repositorio]
    Repository -->|JPA / Hibernate| DB[(Base de Datos MySQL / H2)]
    
    Service -.->|utiliza| Mapper[Mapeadores DTO ↔ Entidad]
    Controller -.->|validado por| DTOValidation[Validación de Beans]
    Controller -.->|errores manejados por| GEH[Manejador Global de Excepciones]

    style Client fill:#f9f,stroke:#333,stroke-width:2px
    style DB fill:#bbf,stroke:#333,stroke-width:2px
```

## Componentes Arquitectónicos:
* **Controladores (Controllers)**: Exponen los endpoints REST bajo `api/v1`. Aceptan y devuelven DTOs, delegan las operaciones a los servicios y contienen **cero lógica de negocio**.
* **Servicios (Services)**: Albergan la lógica de negocio central del sistema. Implementan contratos genéricos (`IGenericGetService<T>`, `IGenericEditService<T>`) definidos en `dev.diagauto.contracts` para promover la reutilización de código en los flujos CRUD estándar.
* **Repositorios (Repositories)**: Interfaces de Spring Data JPA que gestionan las operaciones de la base de datos sobre las entidades.
* **Mapeadores (Mappers)**: Se encargan de las transformaciones entre entidades del dominio y DTOs, manteniendo los detalles de la persistencia de datos fuera de la capa de presentación de la API.
* **DTOs (Data Transfer Objects)**: Separan los contratos de petición (_request_) y respuesta (_response_) por operación (por ejemplo, `VehicleDTORequest`, `VehicleDTOPatchRequest`, `VehicleDTOResponse`). Esto permite actualizaciones parciales y aplicar reglas de validación específicas según la acción.

## Estructura de Paquetes (Simplificada)
Los paquetes se organizan de forma limpia por **dominio/funcionalidad**, enfocados exclusivamente en la flota y su estado:
```text
dev.diagauto
├── App.java                 # Punto de entrada de la aplicación Spring Boot
├── auth/                    # Servicios de inicio de sesión, autenticación y detalles de usuario
├── config/                  # Configuración compartida (ej. serialización JSON de paginación)
├── contracts/               # Interfaces de servicios compartidas entre dominios (Contratos)
├── enums/                   # Tipos enumerados (ej. EstadoVehiculo: OPERATIVO, REPARACION, BAJA)
├── globals/                 # Manejo global de excepciones REST
├── vehicles/                # Dominio de vehículos: API, Servicios, Repositorios y Entidades
├── history/                 # Historial de reparaciones, averías y cambios de estado de cada coche
├── alerts/                  # Alertas del sistema (ej. ITV caducada, kilómetros para revisión)
├── io/                      # Utilidades de exportación (ej. informes en PDF o Excel para el dueño)
├── mappers/                 # Mapeadores de Entidad-a-DTO y DTO-a-Entidad
├── roles/                   # Entidades de rol de usuario (Dueño, Conductor, etc.) y permisos
├── security/                # Configuración de Spring Security, filtros JWT y protección CSRF
├── metrics/                 # Endpoints de métricas e informes de cuántos coches están operativos
└── users/                   # Cuentas de usuario, perfiles, servicios y APIs de usuarios
```