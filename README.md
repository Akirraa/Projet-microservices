# Open Academy - Microservices Architecture

A comprehensive microservices-based system for managing academic entities (Students, Professors, Surveillants, and Classes) with full CRUD operations, service discovery, monitoring, and a modern React frontend.

## 🏗️ Architecture

This project implements a microservices architecture with the following components:

- **Service Discovery**: Eureka Server
- **API Gateway**: Spring Cloud Gateway
- **Microservices**:
  - `GestionEtudiants` - Student management (Spring Data REST)
  - `GestionProf` - Professor management (Spring Data REST)
  - `gestionsurveillants` - Surveillant management (Spring Data REST)
  - `GestionClasses` - Class management with Feign client integration
- **Frontend**: React.js (Vite)
- **Monitoring**: Prometheus + Grafana
- **Message Broker**: RabbitMQ

## 🛠️ Tech Stack

### Backend
- **Framework**: Spring Boot 3.2.1
- **Service Discovery**: Eureka
- **API Gateway**: Spring Cloud Gateway
- **Database**: H2 (in-memory)
- **Circuit Breaker**: Resilience4j
- **Inter-service Communication**: Spring Cloud OpenFeign
- **Monitoring**: Micrometer + Prometheus

### Frontend
- **Framework**: React 18+ (Vite)
- **HTTP Client**: Axios
- **Icons**: Lucide React
- **Styling**: Custom CSS with modern animations

## 📋 Prerequisites

- **Java**: JDK 17 or higher
- **Node.js**: v20 or higher
- **Docker**: Latest version
- **Docker Compose**: Latest version
- **Git**: For version control

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd "Projet microservices"
```

### 2. Build and Run with Docker Compose
```bash
docker-compose up --build -d
```

This command will:
- Build all microservices
- Start Eureka Server (port 8761)
- Start API Gateway (port 9090)
- Start all microservices
- Start Prometheus (port 9091)
- Start Grafana (port 3000)
- Start RabbitMQ (ports 5672, 15672)
- Start React frontend (port 5173)

### 3. Access the Application

- **Frontend UI**: http://localhost:5173
- **API Gateway**: http://localhost:9090
- **Eureka Dashboard**: http://localhost:8761
- **Grafana**: http://localhost:3000 (admin/admin)
- **Prometheus**: http://localhost:9091
- **RabbitMQ Management**: http://localhost:15672 (guest/guest)

## 📡 API Endpoints

All API calls go through the Gateway at `http://localhost:9090`:

### Students
- `GET /gestionetudiants/etudiants` - List all students
- `POST /gestionetudiants/etudiants` - Create a student
- `PATCH /gestionetudiants/etudiants/{id}` - Update a student
- `DELETE /gestionetudiants/etudiants/{id}` - Delete a student

### Professors
- `GET /gestionprof/professeurs` - List all professors
- `POST /gestionprof/professeurs` - Create a professor
- `PATCH /gestionprof/professeurs/{id}` - Update a professor
- `DELETE /gestionprof/professeurs/{id}` - Delete a professor

### Surveillants
- `GET /gestionsurveillants/surveillants` - List all surveillants
- `POST /gestionsurveillants/surveillants` - Create a surveillant
- `PATCH /gestionsurveillants/surveillants/{id}` - Update a surveillant
- `DELETE /gestionsurveillants/surveillants/{id}` - Delete a surveillant

### Classes
- `GET /gestionclasses/classes` - List all classes
- `POST /gestionclasses/classes` - Create a class
- `PUT /gestionclasses/classes/{id}` - Update a class
- `DELETE /gestionclasses/classes/{id}` - Delete a class
- `GET /gestionclasses/classes/{id}/details` - Get enriched class details

### H2 Database Consoles
- Students: http://localhost:9090/h2/etudiants
- Professors: http://localhost:9090/h2/profs
- Classes: http://localhost:9090/h2/classes
- Surveillants: http://localhost:9090/h2/surveillants

**Connection String**: `jdbc:h2:mem:testdb`  
**Username**: `sa`  
**Password**: (empty)

## 📊 Monitoring

### Grafana Setup
1. Navigate to http://localhost:3000
2. Login with `admin/admin`
3. Prometheus datasource is automatically provisioned
4. Create dashboards to monitor:
   - JVM metrics
   - HTTP request rates
   - Circuit breaker states
   - Custom business metrics

### Prometheus Targets
All microservices expose metrics at `/actuator/prometheus`:
- Eureka Server
- API Gateway
- GestionEtudiants
- GestionProf
- gestionsurveillants
- GestionClasses

## 🗂️ Project Structure

```
Projet microservices/
├── EurekaServer/           # Service discovery
├── GatewayServer/          # API Gateway
├── GestionEtudiants/       # Student microservice
├── Microservice-de-Asma---Gestion-des-profs/  # Professor microservice
├── gestion_des_surveillants/  # Surveillant microservice
├── GestionClasses/         # Class microservice
├── client-ui/              # React frontend
├── grafana/                # Grafana provisioning configs
├── docker-compose.yml      # Docker orchestration
├── prometheus.yml          # Prometheus configuration
└── README.md
```

## 🔧 Configuration

### Gateway CORS
The Gateway is configured to accept requests from `http://localhost:5173` with full CORS support for all methods and headers.

### Circuit Breaker
- **Sliding Window Size**: 10 requests
- **Failure Rate Threshold**: 50%
- **Wait Duration in Open State**: 10 seconds
- **Max Retry Attempts**: 3

### Feign Timeouts
- **Connect Timeout**: 5000ms
- **Read Timeout**: 5000ms

## 🎨 Frontend Features

- **CRUD Operations**: Full Create, Read, Update, Delete for all entities
- **Data Validation**: Client-side validation for forms
- **Real-time Updates**: Immediate reflection of changes
- **Responsive Design**: Modern, mobile-friendly UI
- **Monitoring Tab**: Direct link to Grafana dashboards
- **Error Handling**: User-friendly error messages

## 🛡️ Data Models

### Student (Etudiant)
- `idEtudiant` (Long)
- `nom` (String)
- `prenom` (String)
- `dateNaissance` (Date)
- `email` (String)
- `password` (String)

### Professor (Professeur)
- `id` (Long)
- `nom` (String)
- `prenom` (String)
- `dateNaissance` (Date)
- `email` (String)
- `matiere` (String)

### Surveillant
- `id` (Long)
- `nom` (String)
- `prenom` (String)
- `dateNaissance` (Date)
- `email` (String)
- `telephone` (String)
- `specialite` (String)
- `departement` (String)
- `disponible` (Boolean)

### Class (Classe)
- `id` (Long)
- `nom` (String)
- `etudiantIds` (List<Long>)
- `matieres` (List<MatiereProf>)

## 📝 Development Notes

### Database
The system uses H2 in-memory databases with `create-drop` strategy. Data will reset on service restart. For production, configure persistent databases (MySQL, PostgreSQL).

### Spring Data REST
Most microservices use Spring Data REST, which:
- Automatically exposes CRUD endpoints
- Returns HATEOAS-compliant responses
- Uses `PATCH` for partial updates
- Exposes entity IDs in `_links.self.href`

### Inter-service Communication
`GestionClasses` uses Feign clients to aggregate data from Students and Professors services, providing enriched class details.

## 🐛 Troubleshooting

### Services Not Starting
```bash
docker-compose logs <service-name>
```

### Eureka Registration Issues
Check that services are properly configured with:
```properties
eureka.client.service-url.defaultZone=http://eurekaserver:8761/eureka/
```

### CORS Errors
Ensure the Gateway's `application.properties` includes your frontend origin.

## 📄 License

This project is open-source and available for educational purposes.

## 👥 Contributors

Developed as part of a microservices architecture learning project.
