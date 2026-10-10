## 🔐 Seguridad
Esta página describe cómo se ha diseñado e implementado la seguridad en el proyecto: cómo se autentican los usuarios, cómo se almacenan y renuevan los tokens, cómo se protege el tráfico de datos y contra qué clases de ataques defiende la aplicación.

## 📋 Descripción General
| Área | Solución |
|---|---|
| **Autenticación** | JWT basado en cookies con token de acceso de corta duración + token de refresco|
| **Framework** | Spring Security |
| **Librería JWT** | `io.jsonwebtoken` (JJWT) |
| **Transporte** | HTTPS / SSL tanto en el backend como en el frontend (solo conexiones seguras) |
| **Protección de Cookies** | `HttpOnly` + `Secure` + `SameSite=None` — no legibles desde JavaScript, enviadas solo por HTTPS |
| **Protección CSRF** | Token XSRF leído desde la cookie y enviado en la cabecera de la petición (_request header_) |
| **Política de Origen Cruzado** | CORS configurado estrictamente en el backend |
| **Autorización** | Control de acceso basado exclusivamente en **usuario autenticado** (sin roles) |
| **Almacenamiento de Contraseñas** | Encriptadas con **BCrypt** — sin contraseñas en texto plano en la base de datos |
| **Acceso a la Base de Datos** | Consultas parametrizadas mediante Spring Data JPA — sin concatenación de cadenas SQL |
| **Vida Útil de los Tokens** | Token de acceso: **5 minutos** |

## 🔑 Autenticación

La aplicación utiliza **autenticación JWT sin estado** (stateless) enviada a través de cookies, con dos tipos de tokens:
| Token | Propósito | Vida útil | Almacenamiento |
|---|---|---|---|
| **Token de acceso** | Autoriza las peticiones a la API | 5 minutos | Cookie `HttpOnly` |