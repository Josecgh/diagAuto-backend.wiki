# Bases de datos
```mermaid
erDiagram
    USERS {
        Long id PK "AUTO_INCREMENT"
        String email UK "NOT NULL"
        String password "NOT NULL"
        String name "NOT NULL"
        String last_name "NOT NULL"
        ENUM account_status "NOT NULL"
    }
    VEHICLES {
        Long id PK "AUTO_INCREMENT"
        ENUM vehicle_type "NOT NULL"
        String brand "NOT NULL"
        String model "NOT NULL"
        String plate "NOT NULL"
        Long kilometers "NOT NULL"
        Boolean has_fault "NOT NULL"
        String fault_description "NULLABLE"
        Long user_id FK "NOT NULL"
    }

    USERS ||--o{ VEHICLES : "owns"

```
## Proporcionalidad
* Un **usuario** (USERS) puede poseer cero, uno o varios vehículos (VEHICLES).
* Un **vehículo** (VEHICLES) pertenece a exactamente un usuario (USERS).
