# Endpoints de la API

## VEHÍCULOS `/api/v1/vehicles`
| Método | Endpoint | Descripción | Acceso | Respuesta |
|---|---|---|---|---|
| **GET** | `/vehicles` | Obtener la lista completa de vehículos del usuario | Autenticado | `List<VehicleDTOResponse>` |
| **GET** | `/vehicles/{id}` | Obtener los detalles de un vehículo específico por `id` | Autenticado | `VehicleDTOResponse` |
| **GET** | `/vehicles?status=OPERATIVO` | Filtrar vehículos que se encuentran **operativos** | Autenticado | `List<VehicleDTOResponse>` |
| **GET** | `/vehicles?status=REPARACION` | Filtrar vehículos en **reparación / no operativos** | Autenticado | `Page<ProductDTOResponse>` |
| **POST** | `/vehicles + VehicleDTORequest` | Registrar un nuevo vehículo en la flota (Máx. 4) | Autenticado | `VehicleDTOResponse` |
| **DELETE** | `/vehicles/{id}` | Eliminar un vehículo del sistema | Autenticado | `ProductDTOResponse` | Respuesta vacía (`204 No Content`) |

## AUTENTICACIÓN Y USUARIOS `/api/v1/auth` y `/api/v1/users`
| Método | Endpoint | Descripción | Acceso | Respuesta |
|---|---|---|---|---|
| **POST** | `/auth/register` + `UserDTORequest` | Registrar una nueva cuenta de usuario | Público | `UserDTOResponse` |
| **POST** | `/auth/login` + `LoginRequest` | Iniciar sesión (Genera las cookies seguras JWT y XSRF) | Público | `UserDTOResponse` |
| **POST** | `/auth/logout` | Cerrar sesión (Elimina y limpia las cookies del navegador) | Autenticado | Respuesta vacía |
| **GET** | `/users/me` | Obtener los datos del perfil del usuario actual conectado | Autenticado | `UserDTOResponse` |
| **PATCH** | `/users/me` + `UserDTORequest` | Actualizar los datos del perfil del propio usuario | Autenticado | `UserDTOResponse` |
| **DELETE** | `/users/me` | Eliminar la cuenta del usuario actual | Autenticado | Respuesta vacía |

## PAGOS `/api/v1/payments`
| Método | Endpoint | Descripción | Acceso | Respuesta |
|---|---|---|---|---|
| **POST** | `/payments/checkout` + `PaymentDTORequest` | Procesar el pago del plan o servicio | Autenticado | `PaymentDTOResponse` |
| **GET** | `/payments/receipt/{id}` | Descargar el comprobante o pasarela de pago en formato PDF | Autenticado | Archivo PDF |

## Ejemplo de Respuesta JSON para la lista de vehículos (`GET /api/v1/vehicles`)
Así es como el frontend recibirá la información para pintar la tabla, permitiendo ver de un vistazo qué coches necesitan reparación:
```json
[
  {
    "id": 1,
    "brand": "Seat",
    "model": "Ibiza",
    "licensePlate": "1234ABC",
    "year": 2020,
    "status": "OPERATIVO",
    "lastCheck": "2026-09-15"
  },
  {
    "id": 2,
    "brand": "Renault",
    "model": "Clio",
    "licensePlate": "5678DEF",
    "year": 2018,
    "status": "REPARACION",
    "lastCheck": "2026-10-01"
  }
]
```