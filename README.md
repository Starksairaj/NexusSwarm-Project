# ⬡ NexusSwarm — Autonomous Warehouse OS

[![Java](https://img.shields.io/badge/Java-17-orange.svg)](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Hibernate](https://img.shields.io/badge/ORM-Hibernate%20%2F%20JPA-blue.svg)](https://hibernate.org/)
[![Database](https://img.shields.io/badge/Database-MySQL%208.x-lightgrey.svg)](https://www.mysql.com/)

> **NexusSwarm** is an autonomous warehouse management platform that brings real-time inventory, orders, floor tasks, and warehouse rack operations into one live view — with role-based access for Admins, Managers, and Staff.

---

## ✦ System Architecture & Design

NexusSwarm is built as a complete Java Full-Stack application:

- **Frontend**: Dark futuristic Warehouse OS UI with glowing blueprint grid texture, orange/amber accent palette (`#F0A23C`), responsive Kanban board, interactive 5x8 Warehouse Floor Map, dynamic live charts, and English / Hindi language support.
- **Backend**: Spring Boot 3 with Java 17, standard Controller → Service → Repository → Entity layering, and RESTful APIs.
- **Persistence**: Hibernate/JPA connected to MySQL (with auto-seeding via `DataSeeder.java`).
- **Role-Based Workflows**:
  - **Admin**: Full access across all modules, including user invite and RBAC management.
  - **Manager**: Inventory management, order fulfillment pipeline, floor task assignment, and analytics reporting.
  - **Staff**: Floor-level dashboard, task execution Kanban, SKU lookups, and warehouse rack inspection.

---

## ✦ How to Import & Run in Eclipse IDE

### Step 1: Extract the ZIP
Extract `nexusswarm-complete.zip` to your preferred folder (e.g. `C:\Projects\nexusswarm-app`).

### Step 2: Open Eclipse IDE
1. Open Eclipse IDE (make sure JDK 17 is configured in *Window -> Preferences -> Java -> Installed JREs*).
2. Click **File -> Import...**
3. Expand **Maven** and select **Existing Maven Projects**, then click **Next**.
4. Browse to the extracted `nexusswarm-app` directory (where `pom.xml` is located).
5. Ensure `pom.xml` is checked and click **Finish**.
6. Eclipse will automatically configure the project and download all Maven dependencies.

### Step 3: Run the Application
1. In the **Package Explorer**, navigate to `src/main/java/com/nexusswarm/NexusSwarmApplication.java`.
2. Right-click `NexusSwarmApplication.java` -> **Run As -> Java Application** (or **Spring Boot App** if using Spring Tools Suite).
3. Open your browser and navigate to:
   ```
   http://localhost:8080
   ```

---

## ✦ Database Configuration (MySQL)

By default, the application connects to MySQL on localhost:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/nexusswarm_db?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=root
spring.jpa.hibernate.ddl-auto=update
```

### Initial Database Setup:
1. Ensure MySQL Server is running.
2. In MySQL Workbench or command line, run:
   ```sql
   CREATE DATABASE IF NOT EXISTS nexusswarm_db;
   ```
3. When you start `NexusSwarmApplication`, Hibernate will create all required tables, and `DataSeeder.java` will automatically populate sample SKUs, orders, tasks, users, and rack locations!

> **Optional H2 In-Memory Fallback:** If MySQL is not running on your machine, you can run the project in zero-setup in-memory mode by adding `--spring.profiles.active=h2` to your JVM arguments.

---

## ✦ Command-Line Execution (Maven Wrapper)

You can also run or build the project from any terminal:

### Run Locally:
```bash
# Windows
.\mvnw spring-boot:run

# Linux / macOS
./mvnw spring-boot:run
```

### Build Standalone JAR:
```bash
.\mvnw clean package
java -jar target/nexusswarm-app.jar
```

---

## ✦ REST API Documentation

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/dashboard/summary` | Live summary stats (Total SKUs, open orders, low stock count, staff on floor) |
| `GET` | `/api/dashboard/throughput` | 7-day order throughput data for chart rendering |
| `GET` | `/api/inventory` | List all SKUs with optional `?filter=OK/LOW/CRIT` and `?search=query` |
| `POST` | `/api/inventory` | Create a new SKU item |
| `PUT` | `/api/inventory/{id}` | Update existing SKU item |
| `DELETE` | `/api/inventory/{id}` | Delete SKU item |
| `GET` | `/api/orders` | List all orders with stage pipeline info |
| `POST` | `/api/orders` | Create a new customer order |
| `PUT` | `/api/orders/{id}/advance` | Advance order stage (`Placed -> Picking -> Packed -> Ready -> Dispatched`) |
| `DELETE` | `/api/orders/{id}` | Remove order |
| `GET` | `/api/tasks` | List all Kanban floor tasks |
| `POST` | `/api/tasks` | Create / assign a floor task |
| `PUT` | `/api/tasks/{id}/advance` | Move task to next column (`TODO -> DOING -> DONE`) |
| `DELETE` | `/api/tasks/{id}` | Remove task |
| `GET` | `/api/warehouse/floor` | 5x8 Warehouse rack cells with health statuses |
| `GET` | `/api/warehouse/racks/{code}` | Detailed inspection of a specific rack and stored SKUs |
| `GET` | `/api/reports/analytics` | Aggregate stock distribution, movers, and staff completion rates |
| `GET` | `/api/users` | List registered accounts and roles |
| `POST` | `/api/users` | Invite / create user |
| `PUT` | `/api/users/{id}` | Update user role / status |
| `DELETE` | `/api/users/{id}` | Remove user |
| `GET` | `/api/activities` | Live audit activity feed |

---

## ✦ Project Structure

```
nexusswarm-app/
├── pom.xml                                  # Maven dependencies & build configuration
├── .project                                 # Eclipse project definition
├── .classpath                               # Eclipse classpath definition
├── .settings/                               # Eclipse JDT & M2E compiler preferences
├── mvnw & mvnw.cmd                          # Maven wrapper scripts
├── README.md                                # Project documentation & guide
└── src/
    ├── main/
    │   ├── java/com/nexusswarm/
    │   │   ├── NexusSwarmApplication.java   # Spring Boot entrypoint
    │   │   ├── config/                      # DataSeeder, WebConfig, CORS
    │   │   ├── controller/                  # REST API Controllers
    │   │   ├── dto/                         # Request / Response DTOs
    │   │   ├── entity/                      # JPA Entities & Enums
    │   │   ├── repository/                  # Spring Data JPA Repositories
    │   │   └── service/                     # Business Logic Services
    │   └── resources/
    │       ├── application.properties       # MySQL & JPA config
    │       ├── application-h2.properties    # In-memory H2 profile
    │       ├── schema.sql                   # MySQL DDL script
    │       ├── data.sql                     # Initial seed SQL data
    │       └── static/
    │           └── index.html               # NexusSwarm Futuristic Web UI
    └── test/
        └── java/com/nexusswarm/
            └── NexusSwarmApplicationTests.java
```
