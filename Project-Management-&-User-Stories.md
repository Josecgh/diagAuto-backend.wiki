# Gestión de Proyectos e Historias de Usuario (DiagAuto Backend)
Este proyecto se gestionó utilizando una **metodología Ágil** adaptada para un único desarrollador, siguiendo un marco de trabajo **Scrum/Kanban Personal**. Se utilizó **Jira** como herramienta central de gestión de proyectos para planificar, realizar el seguimiento y priorizar todas las tareas del backend a lo largo de **2 ciclos de ejecución (Sprints)**.

***

## 👤 Rol de Desarrollador Único y Flujo de Trabajo

Al operar de forma individual, asumí la totalidad del ciclo de vida del backend: desde el modelado de la base de datos relacional y el diseño de la arquitectura de la API REST, hasta la implementación de la capa de seguridad, validación de reglas de negocio y desarrollo de suites de pruebas automatizadas.

## ⚙️ Mi Proceso en Spring Boot
Dividí el desarrollo en **2 Sprints** de ejecución limpia. Para organizar mis sesiones de código y asegurar una entrega de software continua y libre de regresiones, segmenté las historias de usuario de Jira en tareas técnicas enfocadas exclusivamente en el servidor:
* `SCRUM-xx B` — Ticket de implementación backend (Controladores REST, Entidades JPA, Servicios, Repositorios y Tests de integración con MockMvc).

## 🎯 Objetivos del Sprint (Perspectiva del Servidor)
| Sprint | Objetivo del backend | Componentes de código cerrados |
|---|---|---|
| **Sprint 1** | **Infraestructura Base y Persistencia Privada**: Configuración inicial del proyecto en Spring Boot, modelo de base de datos relacional en MySQL para usuarios y vehículos, y endpoints CRUD básicos aislados estrictamente por sesión. | Spring Security (Básico), Entidades JPA, Configuración MySQL, Controladores CRUD. |
| **Sprint 2** | **Lógica de Control Freemium y Seguridad Avanzada**: Implementación de la validación del límite de 4 vehículos en el servidor, endpoints transaccionales de alternancia de averías (PATCH) y simulación del checkout de facturación. | Validación de Reglas de Negocio, Endpoint Interceptors, Pasarela de Pago Mock. |

<img width="635" height="673" alt="image" src="https://github.com/user-attachments/assets/2e8f10f1-4031-4854-9663-77fa59b9c724" />
