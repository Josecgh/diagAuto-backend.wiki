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
| **Vida Útil de los Tokens** | Token de acceso: **10 minutos** |

## 🔑 Autenticación

La aplicación utiliza **autenticación JWT sin estado** (stateless) enviada a través de cookies, con dos tipos de tokens:
| Token | Propósito | Vida útil | Almacenamiento |
|---|---|---|---|
| **Token de acceso** | Autoriza las peticiones a la API | 10 minutos | Cookie `HttpOnly` |
| **Token de refresco** | Obten un nuevo token de acceso | **30 dias** | Cookie `HttpOnly` |

## ¿Por qué un token de acceso de 5 minutos?
Una vida útil corta limita la ventana de daño: incluso si un token de acceso fuera interceptado de alguna manera, se vuelve obsoleto e inservible en cuestión de minutos.
```mermaid
sequenceDiagram
    participant U as Usuario / Frontend
    participant B as Backend (Spring Security)

    U->>B: POST /login (credenciales) sobre HTTPS
    B-->>U: Set-Cookie: token acceso + token refresco (HttpOnly, Secure)
    U->>B: Petición API (cookies + cabecera XSRF)
    B->>B: Validar JWT y token CSRF
    B-->>U: 200 OK / 401 Unauthenticated

    Note over U,B: El token de acceso expira tras 5 minutos
    U->>B: Petición API con token de acceso expirado
    B-->>U: 401 Unauthorized
    U->>B: Solicitar nuevo token de acceso (cookie token refresco)
    B->>B: Validar token de refresco
    B-->>U: Set-Cookie: nuevo token de acceso
    U->>B: Reintentar petición original
    B-->>U: 200 OK
```

## Renovación automática de tokens
El frontend contiene un mecanismo que detecta un token de acceso expirado, solicita automáticamente uno nuevo utilizando el token de refresco, verifica al usuario y **reintenta la petición original**. De esta forma, los usuarios permanecen conectados sin interrupciones mientras el token de acceso se mantiene seguro y de corta duración.

## 🌐 Seguridad en el Transporte (HTTPS)
* Se utilizan **certificados SSL** tanto en el **backend** como en el **frontend**.
* Solo se permiten **conexiones seguras (HTTPS)** — todo el tráfico entre el cliente y el servidor viaja cifrado.
* Esto protege las credenciales, las cookies y los tokens de ser interceptados o modificados en tránsito.

## 🛡️ Protección CSRF
Dado que la autenticación depende de cookies (las cuales los navegadores adjuntan automáticamente a las peticiones), la aplicación añade **protección CSRF**:
1. El servidor emite un **token XSRF** dentro de una cookie.
1. El frontend lee este token y lo envía en una **cabecera de petición** (_request header_) en cada solicitud que modifique el estado (POST, PUT, DELETE, PATCH).
1. El backend compara el valor de la cabecera con el de la cookie y **rechaza las peticiones donde no coincidan**.
> Un sitio malicioso de terceros puede hacer que el navegador envíe las cookies de forma automática, pero no puede leer la cookie XSRF ni establecer la cabecera correspondiente, por lo que la petición fraudulenta fallará.

## 🔀 CORS
El Intercambio de Recursos de Origen Cruzado (CORS) está configurado en el backend para que **solo el origen del frontend autorizado** pueda realizar peticiones con credenciales a la API. Las solicitudes de cualquier otro origen son bloqueadas inmediatamente por el navegador.

## 👥 Autorización Básica
El sistema no utiliza un control de acceso basado en roles (RBAC) debido a que todos los usuarios de la plataforma interactúan bajo el mismo nivel de permisos tras adquirir el producto.
• Las rutas públicas (como `/login` o `/register`) son accesibles para cualquiera.
• Las rutas protegidas bajo `/api/v1/**` requieren obligatoriamente que el usuario esté **autenticado**. Si no lo está, el sistema responde con un **`401 Unauthorized`**.