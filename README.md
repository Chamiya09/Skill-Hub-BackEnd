# Skill Hub — Enterprise ATS & Core Backend Web API

[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4.svg)](https://dotnet.microsoft.com/)
[![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-8.0-512BD4.svg)](https://learn.microsoft.com/aspnet/core)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon%20Serverless-4169E1.svg)](https://neon.tech/)
[![Entity Framework Core](https://img.shields.io/badge/EF%20Core-8.0-512BD4.svg)](https://learn.microsoft.com/ef/core)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED.svg)](https://www.docker.com/)
[![Azure Container Apps](https://img.shields.io/badge/Azure-Container%20Apps-0078D4.svg)](https://azure.microsoft.com/services/container-apps/)
[![Swagger](https://img.shields.io/badge/OpenAPI-Swagger-85EA2D.svg)](https://swagger.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The central REST API and business logic engine for **Skill Hub** — an enterprise AI-driven Applicant Tracking System (ATS), talent marketplace, and technical assessment platform. Engineered with **ASP.NET Core 8**, **Entity Framework Core**, and **PostgreSQL (Neon Serverless)**, it bridges frontend clients, mobile apps, sandboxed code execution environments, and autonomous AI microservices.

---

## 📑 Table of Contents

- [🌟 System Highlights & Responsibilities](#-system-highlights--responsibilities)
- [🏛️ Architectural Design & Integrations](#️-architectural-design--integrations)
- [🛠️ Technology Stack](#️-technology-stack)
- [📂 Repository Structure](#-repository-structure)
- [📋 Prerequisites](#-prerequisites)
- [🚀 Quickstart & Local Setup](#-quickstart--local-setup)
- [⚙️ Configuration & Environment Variables](#️-configuration--environment-variables)
- [📡 API Modules & Endpoints Summary](#-api-modules--endpoints-summary)
- [🧪 Testing & Quality Assurance](#-testing--quality-assurance)
- [🐳 Docker & Containerization](#-docker--containerization)
- [☁️ Cloud Deployment (Azure Container Apps)](#️-cloud-deployment-azure-container-apps)
- [🔒 Security & Database Resilience](#-security--database-resilience)
- [📄 License](#-license)

---

## 🌟 System Highlights & Responsibilities

- **Role-Based Identity & Security:** Full authentication lifecycle for Candidates, Recruiters/Companies, and Super Administrators with BCrypt password hashing and stateless JWT Bearer authorization.
- **Candidate Digital CV Vault:** Granular portfolio management covering work experience, education, verified skills, personal projects, and professional certifications.
- **Enterprise Vacancy & Screening Pipeline:** Job requisition lifecycle management with rich text descriptions, applicant shortlisting, and candidate status tracking (`Applied`, `Screened`, `Shortlisted`, `Selected`, `Rejected`).
- **Autonomous AI Evaluation Orchestration:** Inter-service HTTP coordination with the Python AI microservice to calculate match scores ($0\text{--}100\%$), identify applicant strengths, and detect skill gaps.
- **HITL Coding Assessment Engine:** Human-in-the-loop review of AI-generated programming challenges, multi-language sandbox code execution via **Judge0 / Piston**, automated test-suite verification, and weighted composite scoring ($Final = 0.5 \times ExamScore + 0.5 \times CvScore$).
- **Intelligent Interview Planner:** Multi-track meeting scheduling with conflict resolution, AI slot optimization, and automated national holiday exclusion via the Google Calendar API.
- **Database Self-Healing & Warmup:** Built-in DDL migration synchronization on startup and automated background warmup workers for serverless Postgres cold-start mitigation.

---

## 🏛️ Architectural Design & Integrations

```
+-----------------------------------------------------------------------------------+
|                            Skill Hub Backend Architecture                         |
+-----------------------------------------------------------------------------------+
                                        |
                   [ Inbound Requests: HTTP / HTTPS / JWT ]
                                        |
        +-------------------------------+-------------------------------+
        |                               |                               |
  [ React Web SPA ]             [ Flutter Mobile ]              [ Swagger / CLI ]
        |                               |                               |
        +-------------------------------+-------------------------------+
                                        |
                                        v
                    +---------------------------------------+
                    |        ASP.NET Core 8 Web API         |
                    |   (Authentication, Routing, CORS)     |
                    +---------------------------------------+
                                        |
       +--------------------------------+--------------------------------+
       |                                |                                |
       v                                v                                v
+--------------------+        +--------------------+        +--------------------+
|  Domain Controllers|        | Application Service|        |  Hosted Services   |
|  - Candidates      | <----> |  - Agentic CV      |        |  - Neon Warmup     |
|  - Jobs / Pipeline |        |  - Assessments     |        |  - Health Probes   |
|  - Assessments     |        |  - Interview Prep  |        +--------------------+
|  - Interviews      |        |  - Event Scheduler |
|  - Admin / Metrics |        |  - Google Calendar |
+--------------------+        +--------------------+
          |                              |
          v                              |
+--------------------+                   v
| EF Core 8 (Npgsql) |        +--------------------------------------------------+
+--------------------+        |               External Integrations              |
          |                   |                                                  |
          v                   |  1. Python AI Agent Service (FastAPI / LangGraph)|
+--------------------+        |     - Resume Extraction & Match Scoring          |
| Neon Serverless    |        |     - Dynamic Coding Assessment Generation       |
| PostgreSQL DB      |        |     - AI Interview Prep & Slot Optimization      |
| (PgBouncer Pooling)|        |  2. Judge0 / Piston Execution Sandbox            |
+--------------------+        |     - Multi-language isolated code execution     |
                              |  3. Google Calendar API                          |
                              |     - National/Regional public holiday check     |
                              +--------------------------------------------------+
```

---

## 🛠️ Technology Stack

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Runtime & Framework** | .NET 8.0 / ASP.NET Core | High-performance, cross-platform Web API platform |
| **ORM & Data Access** | Entity Framework Core 8 | Object-Relational Mapping, relational queries, schema management |
| **Database Engine** | PostgreSQL 16 (Neon Serverless) | Cloud database with connection pooling and scale-to-zero capabilities |
| **DB Provider** | `Npgsql.EntityFrameworkCore.PostgreSQL` | Low-latency PostgreSQL database driver |
| **Authentication** | `Microsoft.AspNetCore.Authentication.JwtBearer` | Stateless JWT token issuance and claim validation |
| **Password Security** | `BCrypt.Net-Next` (v4.2.0) | Cryptographic password hashing and salt verification |
| **API Documentation** | Swashbuckle OpenAPI (Swagger v6.6.2) | Interactive REST API exploration and JWT testing console |
| **Code Execution Engine**| Judge0 API / Piston HTTP Client | Sandboxed multi-language remote test execution and verification |
| **Calendar Integration** | Google Calendar Public Holiday API | Conflict-free interview scheduling with regional holiday filtering |
| **Testing Framework** | xUnit, Microsoft.AspNetCore.Mvc.Testing, Moq | Unit, mock, and full integration test harness |
| **Containerization** | Docker (Alpine / Debian multi-stage) | Production containerization targeting Azure Container Apps |

---

## 📂 Repository Structure

```
Skill-Hub-BackEnd/
├── Controllers/
│   ├── Admin/                      # Super Administrator endpoints & platform analytics
│   │   └── AdminController.cs
│   ├── Assessments/                # Technical exams, sandbox execution & candidate submissions
│   │   └── AssessmentsController.cs
│   ├── Candidates/                 # Candidate auth, digital profile, CV & AI evaluation
│   │   ├── CandidateAuthController.cs
│   │   ├── CandidateCvController.cs
│   │   ├── CVEvaluationController.cs
│   │   └── UsersController.cs
│   ├── Interviews/                 # Interview events, AI preparation guides & scheduling
│   │   ├── EventsController.cs
│   │   └── InterviewPrepController.cs
│   └── Jobs/                       # Recruiter auth, job postings, screening & bookmarks
│       ├── ApplicantScreeningController.cs
│       ├── CompaniesController.cs
│       ├── CompanyAuthController.cs
│       ├── DashboardController.cs
│       ├── JobVacanciesController.cs
│       ├── PublicJobsController.cs
│       └── SavedJobsController.cs
├── Data/
│   └── ApplicationDbContext.cs     # EF Core DbContext, entity configurations & relationships
├── Models/
│   ├── Admin/                      # Inquiry & analytics domain entities
│   ├── Assessments/                # Assessment, Challenge, Submission & Grading models
│   ├── Candidates/                 # User, CV, Skill, Experience, Education entities
│   ├── Interviews/                 # Event, Schedule, PrepGuide models
│   └── Jobs/                       # Company, JobVacancy, JobApplication entities
├── Services/
│   ├── Admin/                      # Neon serverless warmup background service
│   │   └── NeonDbWarmupService.cs
│   ├── Assessments/                # Assessment logic, Judge0/Piston clients & code sanitizer
│   │   ├── AssessmentService.cs
│   │   ├── CodeSecurityValidator.cs
│   │   ├── Judge0ExecutionService.cs
│   │   └── PythonAssessmentAgentClient.cs
│   ├── Candidates/                 # CV parsing, auth logic, token service & AI CV client
│   │   ├── AgenticCvService.cs
│   │   ├── AuthService.cs
│   │   ├── PythonCvEvalClient.cs
│   │   ├── TokenService.cs
│   │   └── UserService.cs
│   ├── Interviews/                 # Meeting scheduler, holiday provider & prep generator
│   │   ├── EventService.cs
│   │   ├── GoogleCalendarHolidayService.cs
│   │   ├── InterviewPrepService.cs
│   │   ├── InterviewSchedulerService.cs
│   │   └── PythonInterviewPrepClient.cs
│   └── Jobs/                       # Applicant screening and ranking services
│       └── ApplicantScreeningService.cs
├── Skill-Hub-BackEnd.Tests/        # Comprehensive unit and integration test suite
│   ├── Fixtures/                   # Custom WebApplicationFactory & in-memory DB setups
│   ├── Integration/                # End-to-end API integration tests
│   └── Unit/                       # Controller and service unit tests
├── scripts/
│   └── deploy-backend.sh           # Azure Container Apps deployment script
├── appsettings.json                # Production & base configuration template
├── appsettings.Development.json    # Local development settings
├── deploy.ps1                      # PowerShell Azure deployment utility
├── Dockerfile                      # Multi-stage production container manifest
├── Program.cs                      # Entry point, DI container, middleware & schema sync
├── Skill-Hub-BackEnd.csproj        # .NET 8 project dependencies and build flags
└── SkillHub.sln                    # Solution file
```

---

## 📋 Prerequisites

Ensure the following runtimes and tools are installed locally:

- **.NET SDK:** `8.0.x` or higher ([Download .NET 8](https://dotnet.microsoft.com/download/dotnet/8.0))
- **PostgreSQL Database:** PostgreSQL 15+ locally or a cloud instance on [Neon](https://neon.tech/)
- **Docker Desktop / Engine:** Optional, for local container testing
- **Azure CLI (`az`):** Optional, for cloud container deployments

Verify your local installation:
```bash
dotnet --version
```

---

## 🚀 Quickstart & Local Setup

### 1. Clone the Repository
```bash
git clone https://github.com/Chamiya09/Skill-Hub-BackEnd.git
cd Skill-Hub-BackEnd
```

### 2. Configure Environment Settings
Create or update `appsettings.Development.json` in the project root:
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore.Database.Command": "Information"
    }
  },
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=SkillHubDb;Username=postgres;Password=your_password"
  },
  "JwtSettings": {
    "SecretKey": "YourSuperSecretLocalDevelopmentSecurityKeyMustBeAtLeast32CharsLong!",
    "Issuer": "SkillHubApi",
    "Audience": "SkillHubClients",
    "ExpirationInHours": 24
  },
  "AiAgent": {
    "BaseUrl": "http://localhost:8000"
  },
  "ExecutionEngine": {
    "Provider": "Judge0",
    "Judge0Url": "http://localhost:2358",
    "ApiKey": ""
  },
  "GoogleCalendar": {
    "ApiKey": "YOUR_GOOGLE_CALENDAR_API_KEY",
    "DefaultCalendarId": "en.lk#holiday@group.v.calendar.google.com",
    "DefaultCountryCode": "LK"
  }
}
```

### 3. Restore Dependencies & Build
```bash
dotnet restore
dotnet build
```

### 4. Run the API Application
```bash
dotnet run --launch-profile "http"
```
The application will start, synchronize relational tables automatically, and serve:
- **API Base URL:** `http://localhost:5155`
- **Interactive Swagger UI:** `http://localhost:5155/swagger`
- **Health Check Endpoint:** `http://localhost:5155/health`

---

## ⚙️ Configuration & Environment Variables

The application reads configuration through `appsettings.json`, environment variables, or Azure Key Vault / Container App Secret References.

| Variable Path | Type | Description |
| :--- | :--- | :--- |
| `ConnectionStrings:DefaultConnection` | String | PostgreSQL connection string (supports Neon connection pooling and SSL mode). |
| `JwtSettings:SecretKey` | String | HMAC-SHA256 secret key (minimum 32 characters) used to sign JWT tokens. |
| `JwtSettings:Issuer` | String | Valid JWT issuer identity (e.g. `SkillHubApi`). |
| `JwtSettings:Audience` | String | Valid JWT audience client identity (e.g. `SkillHubClients`). |
| `JwtSettings:ExpirationInHours`| Integer| Lifetime of generated access tokens (default: `24`). |
| `AiAgent:BaseUrl` | URL | Target address of the FastAPI Python AI Microservice (e.g. `http://localhost:8000`). |
| `ExecutionEngine:Judge0Url` | URL | Endpoint of the Judge0 code execution engine (e.g. `http://localhost:2358`). |
| `ExecutionEngine:ApiKey` | String | API authentication key for Judge0 CE/RapidAPI (optional for self-hosted). |
| `GoogleCalendar:ApiKey` | String | Google Cloud API key with access to Google Calendar public holiday data. |
| `GoogleCalendar:DefaultCalendarId` | String | Google Calendar ID for holidays (default: Sri Lankan holidays). |

---

## 📡 API Modules & Endpoints Summary

Below is an overview of key REST routes grouped by domain controller:

### 👤 Authentication & Accounts
| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/candidate/auth/register` | Register new Job Seeker profile | Anonymous |
| `POST` | `/api/candidate/auth/login` | Candidate login & JWT issuance | Anonymous |
| `POST` | `/api/company/auth/register` | Register new Company / Employer account | Anonymous |
| `POST` | `/api/company/auth/login` | Company login & JWT issuance | Anonymous |
| `GET` | `/api/candidate/profile` | Retrieve candidate profile & CV details | Candidate JWT |
| `PUT` | `/api/candidate/profile` | Update candidate details, experience, skills | Candidate JWT |

### 💼 Jobs & Screening Pipeline
| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/public/jobs` | Search & filter active public job postings | Anonymous |
| `GET` | `/api/public/jobs/{id}` | Detailed vacancy info and company bio | Anonymous |
| `POST` | `/api/jobs` | Create a new job vacancy | Company JWT |
| `GET` | `/api/jobs/company` | List all job vacancies authored by company | Company JWT |
| `PUT` | `/api/jobs/{id}` | Edit vacancy requirements, status, deadline | Company JWT |
| `GET` | `/api/applicant-screening/{jobId}` | Get applicants with AI match breakdown | Company JWT |
| `PATCH`| `/api/applicant-screening/{appId}/status` | Update applicant status (Shortlist/Reject) | Company JWT |

### 🤖 AI Evaluation & Interview Prep
| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/cvevaluation/evaluate` | Trigger AI multi-agent evaluation for CV | Candidate / Recruiter |
| `GET` | `/api/cvevaluation/job/{jobId}` | List evaluated candidates with match score | Company JWT |
| `POST` | `/api/interviewprep/generate` | Generate targeted interview study guidelines | Candidate JWT |
| `GET` | `/api/interviewprep/{id}` | Retrieve cached interview preparation guide | Candidate JWT |

### 💻 Assessments & Sandbox Execution
| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/assessments/generate` | AI-synthesize calibrated coding questions | Company JWT |
| `POST` | `/api/assessments/publish` | Publish verified exam template for applicants | Company JWT |
| `GET` | `/api/assessments/assigned` | View pending technical exams for candidate | Candidate JWT |
| `POST` | `/api/assessments/execute` | Test run candidate code against sample tests | Candidate JWT |
| `POST` | `/api/assessments/submit` | Final submission, full test suite evaluation | Candidate JWT |

### 📅 Calendar & Interview Events
| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/events` | Retrieve company monthly planner events | Company JWT |
| `POST` | `/api/events` | Schedule single interview meeting | Company JWT |
| `POST` | `/api/events/generate-slots` | Generate AI clash-free interview schedule | Company JWT |
| `GET` | `/api/events/holidays` | Get regional public holidays from Google Cal | Company / Candidate |

### 🛡️ Administration & Diagnostics
| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | Liveness and readiness health probe | Anonymous |
| `GET` | `/api/admin/metrics` | System statistics and user counts | Admin JWT |
| `PATCH`| `/api/admin/users/{id}/suspend` | Suspend or reactivate user account | Admin JWT |

---

## 🧪 Testing & Quality Assurance

The solution contains a dedicated test suite under `Skill-Hub-BackEnd.Tests` covering unit and integration testing.

```bash
# Run all unit and integration tests
dotnet test --logger "console;verbosity=normal"

# Run tests with code coverage output
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=cobertura
```

### Test Scope
- **Unit Tests:** Business logic tests for `AuthService`, `TokenService`, `CodeSecurityValidator`, `GoogleCalendarHolidayService`, and all API Controllers with mocked repositories.
- **Integration Tests:** In-memory integration testing using `CustomWebApplicationFactory<Program>` validating end-to-end HTTP responses, authentication challenge failures, and model binding.

---

## 🐳 Docker & Containerization

A production-hardened multi-stage `Dockerfile` is included. It builds on the official Microsoft .NET 8 SDK and runs under a non-root `app` user account.

### Build and Run with Docker
```bash
# Build the production image
docker build -t skill-hub-backend:latest .

# Run container locally on port 8080
docker run -d \
  -p 8080:8080 \
  -e ASPNETCORE_ENVIRONMENT=Development \
  -e ConnectionStrings__DefaultConnection="Host=host.docker.internal;Port=5432;Database=SkillHubDb;Username=postgres;Password=your_password" \
  -e JwtSettings__SecretKey="SkillHub_Super_Secret_Production_Security_Key_2026_ATS_AI_Matching_Engine_Secure!" \
  -e AiAgent__BaseUrl="http://host.docker.internal:8000" \
  --name skillhub-api \
  skill-hub-backend:latest
```

---

## ☁️ Cloud Deployment (Azure Container Apps)

The backend is continuously deployed to **Azure Container Apps** using the Consumption serverless tier with scale-to-zero capabilities to minimize cloud operating costs.

### Automated Deployment via PowerShell
```powershell
# Deploy the latest build from GHCR
.\deploy.ps1 -Tag latest
```

### Automated Deployment via Bash
```bash
chmod +x scripts/deploy-backend.sh
./scripts/deploy-backend.sh latest
```

The script manages:
1. Azure CLI authentication and provider registration (`Microsoft.App`, `Microsoft.OperationalInsights`).
2. Ensuring Resource Group (`TalentMatch-RG`) and Container Apps Environment exist.
3. Updating the container image (`ghcr.io/chamiya09/skill-hub-backend:latest`) with port 8080 ingress.
4. Injecting secret references for database connections and JWT credentials.

---

## 🔒 Security & Database Resilience

- **NeonDB Serverless Connection Pooling:** Implements `Pooling=true` and `No Reset On Close=true` to maintain compatible transaction pooling through Neon's PgBouncer, reducing TLS renegotiation latency from 4s to <100ms.
- **Cold-Start Resilience:** `NeonDbWarmupService` issues periodic heartbeat queries (`SELECT 1`) to ensure compute nodes stay warm during active business hours.
- **Transient Fault Tolerance:** Configured with EF Core `EnableRetryOnFailure(maxRetryCount: 8, maxRetryDelay: 30s)` to effortlessly ride through serverless database compute wakeup phases.
- **Code Execution Sandbox Isolation:** `CodeSecurityValidator` filters destructive system calls, command injection vectors, and process spawning before user code is delivered to the Judge0 sandbox.
- **Stateless Non-Root Execution:** The Docker container enforces `USER app` to prevent privilege escalation vulnerabilities.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
