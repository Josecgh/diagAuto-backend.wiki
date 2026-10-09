# Puesta en Marcha (Getting Started)

Una guía paso a paso para clonar, instalar y ejecutar el servidor de la API REST de **DiagAuto** en tu entorno local.

## 🛠️ Requisitos previos
Asegúrate de tener instalado lo siguiente en tu máquina:
* **Java 25 (LTS)**: Comprueba tu versión con `java -version`.
* **Maven**: Comprueba tu versión con `mvn -version` (o puedes usar el Maven Wrapper `./mvnw` incluido en el proyecto).
* **Git**
* **MySQL**: Ejecutándose localmente de forma nativa o a través de un contenedor de Docker.
* **Un IDE de tu elección**: Se recomienda VS Code (con la extensión _Extension Pack for Java_) o IntelliJ IDEA.

***

## 1. Clonar el repositorio
```bash
git clone https://github.com/<org>/<repo>.git
cd <repo>
```

## 1. Configurar la Base de Datos
Crea una base de datos local en tu terminal de MySQL:
```sql
CREATE DATABASE diagauto_db;
```
O si lo prefieres, levanta una instancia rápida utilizando Docker:
```bash
docker run --name diagauto-mysql \
  -e MYSQL_ROOT_PASSWORD=rootpassword \
  -e MYSQL_DATABASE=diagauto_db \
  -p 3306:3306 \
  -d mysql:latest
```

## 1. Configurar la Aplicación
Crea una copia del archivo de configuración de ejemplo y rellena tus propios valores locales:
```bash
cp src/main/resources/application.properties.example src/main/resources/application.properties
```
Parámetros mínimos obligatorios requeridos dentro de application.properties:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/diagauto_db
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña
spring.jpa.hibernate.ddl-auto=update
server.port=8443
```
> ⚠️ **Importante**: Nunca subas el archivo `application.properties` al repositorio con credenciales reales. Asegúrate de añadirlo a tu `.gitignore` o utiliza variables de entorno del sistema (`${DB_PASSWORD}`).

## 1. Instalar Dependencias
```bash
mvn clean install
```
Este comando descarga todas las librerías necesarias, compila el código del servidor y ejecuta de forma automática toda la suite de pruebas unitarias.
Si deseas compilar el proyecto omitiendo las pruebas para agilizar el proceso:
```bash
mvn clean install -DskipTests
```

## 📋 Lista de Dependencias del Servidor
**Framework principal**: Spring Boot 4.1.1 (Spring Framework 7.0.9)
### Núcleo y Persistencia (Core & Data)
* **`spring-boot-starter-webmvc`**: Controladores REST, servidor embebido Tomcat y serialización/deserialización de JSON.
* **`spring-boot-starter-data-jpa`**: Capa de persistencia de datos mediante Hibernate y repositorios JPA para la base de datos de vehículos.
* **`spring-boot-starter-security`**: Autenticación y autorización basada en sesiones seguras para los usuarios.
* **`spring-boot-starter-validation`**: Validación estricta de campos en los datos recibidos (ej: formato de matrículas o kilometrajes).
* **`spring-boot-h2console`**: Habilita la consola web interna de H2 para depuración rápida de datos.

### Herramientas de Desarrollo (Dev Tools)
* **`spring-boot-devtools`**: Recarga rápida y reinicio automático del servidor en caliente al modificar el código.
* **`spring-boot-docker-compose`**: Gestión y arranque automático de los servicios de Docker Compose al iniciar la aplicación.

### Motores de Base de Datos
* **`h2`**: Base de datos relacional en memoria utilizada exclusivamente para tests unitarios y desarrollo ágil.
* **`mysql-connector-j`**: Driver JDBC nativo para establecer la comunicación real con el servidor de MySQL.

Utilidades y Pruebas (Utils & Testing)
* **`lombok`**: Reduce el código repetitivo en tus clases mediante anotaciones automáticas para getters, setters y constructores.
* **`spring-boot-starter-data-jpa-test` / `webmvc-test`**: Entorno aislado de pruebas de repositorios e inyección de `MockMvc` para simular peticiones HTTP a los endpoints de vehículos y la pasarela de pago.

## 1. Ejecutar el Servidor
```bash
mvn spring-boot:run
```
Por defecto, tras la reconfiguración segura para conectarse con las cookies seguras del frontend, el servidor iniciará en **`https://localhost:8443`**.

## 1. Verificar que funciona
Abre tu terminal y realiza una petición de prueba al endpoint del inventario:
```bash
curl https://localhost:8443/api/v1/vehicles
```