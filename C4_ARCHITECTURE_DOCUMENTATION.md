# Documentación de Arquitectura C4 Model - Sistema GEB API

## Tabla de Contenidos
1. [Resumen Ejecutivo](#resumen-ejecutivo)
2. [Nivel 1 - Contexto del Sistema](#nivel-1---contexto-del-sistema)
3. [Nivel 2 - Contenedores](#nivel-2---contenedores)
4. [Nivel 3 - Componentes](#nivel-3---componentes)
5. [Diagramas de Módulos Individuales](#diagramas-de-módulos-individuales)
6. [Tecnologías y Stack](#tecnologías-y-stack)

---

## Resumen Ejecutivo

El sistema **GEB API** es una plataforma empresarial de gestión de riesgos legales construida con arquitectura serverless en Azure. Utiliza NestJS como framework principal y sigue patrones de diseño empresariales con una clara separación de responsabilidades.

### Características Principales:
- **Gestión integral de riesgos legales** con flujos de trabajo complejos
- **Sistema de votaciones y aprobaciones** para comités de gestión
- **Generación automatizada de documentos legales** (memorandos, estrategias, planes de acción)
- **Integración profunda con Azure** (AD B2C, Blob Storage, Key Vault)
- **Arquitectura modular y escalable** con separación clara de responsabilidades

---

## Nivel 1 - Contexto del Sistema

### Diagrama C4 - Nivel 1: Contexto del Sistema

```mermaid
graph TB
    %% Estilos
    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef system fill:#1168bd,stroke:#0e4c92,color:#ffffff
    classDef external fill:#999999,stroke:#666666,color:#ffffff
    
    %% Personas/Usuarios
    User[fa:fa-user Usuario Legal<br/>Gestiona riesgos y procedimientos]:::person
    Admin[fa:fa-user-shield Administrador<br/>Configura sistema y usuarios]:::person
    Committee[fa:fa-users Miembro de Comité<br/>Participa en votaciones]:::person
    
    %% Sistema Principal
    GEB[fa:fa-server Sistema GEB<br/>Plataforma de Gestión<br/>de Riesgos Legales]:::system
    
    %% Sistemas Externos
    AzureAD[fa:fa-shield Azure AD B2C<br/>Autenticación y Autorización]:::external
    AzureBlob[fa:fa-database Azure Blob Storage<br/>Almacenamiento de Documentos]:::external
    AzureKV[fa:fa-key Azure Key Vault<br/>Gestión de Secretos]:::external
    AzureEmail[fa:fa-envelope Azure Communication<br/>Servicio de Email]:::external
    SQLServer[fa:fa-database SQL Server<br/>Base de Datos Principal]:::external
    MSGraph[fa:fa-sitemap Microsoft Graph<br/>Gestión de Usuarios AD]:::external
    AppInsights[fa:fa-chart-line Application Insights<br/>Telemetría y Monitoreo]:::external
    
    %% Relaciones
    User -->|Gestiona riesgos,<br/>eventos y documentos| GEB
    Admin -->|Configura usuarios,<br/>catálogos y permisos| GEB
    Committee -->|Vota en eventos,<br/>aprueba documentos| GEB
    
    GEB -->|Autentica usuarios| AzureAD
    GEB -->|Almacena archivos| AzureBlob
    GEB -->|Obtiene configuración| AzureKV
    GEB -->|Envía notificaciones| AzureEmail
    GEB -->|Persiste datos| SQLServer
    GEB -->|Gestiona usuarios AD| MSGraph
    GEB -->|Envía telemetría| AppInsights
```

### Descripción del Contexto

El sistema GEB actúa como el núcleo central para la gestión de riesgos legales empresariales, integrándose con múltiples servicios de Azure para proporcionar una solución completa y segura.

**Actores Principales:**
- **Usuarios Legales**: Gestionan el ciclo completo de riesgos legales
- **Administradores**: Configuran el sistema y gestionan permisos
- **Miembros de Comité**: Participan en procesos de votación y aprobación

---

## Nivel 2 - Contenedores

### Diagrama C4 - Nivel 2: Contenedores del Sistema

```mermaid
graph TB
    %% Estilos
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef database fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef external fill:#999999,stroke:#666666,color:#ffffff
    
    subgraph "Sistema GEB"
        API[fa:fa-code API Backend<br/>NestJS + TypeScript<br/>Azure Functions]:::container
        
        subgraph "Capa de Datos"
            Prisma[fa:fa-layer-group Prisma ORM<br/>Capa de Abstracción<br/>de Base de Datos]:::container
        end
        
        subgraph "Servicios Core"
            AuthService[fa:fa-lock Servicio de Auth<br/>JWT + Azure AD B2C]:::container
            RiskService[fa:fa-exclamation-triangle Servicio de Riesgos<br/>Gestión de Riesgos Legales]:::container
            EventService[fa:fa-calendar Servicio de Eventos<br/>Reuniones y Votaciones]:::container
            FileService[fa:fa-file Servicio de Archivos<br/>Gestión Documental]:::container
            EmailService[fa:fa-envelope Servicio de Email<br/>Notificaciones]:::container
        end
        
        subgraph "Generadores"
            PDFGen[fa:fa-file-pdf Generador PDF<br/>Documentos Legales]:::container
            ExcelGen[fa:fa-file-excel Generador Excel<br/>Reportes]:::container
        end
    end
    
    %% Bases de Datos y Servicios Externos
    DB[(fa:fa-database SQL Server<br/>Base de Datos)]:::database
    Blob[fa:fa-cloud Azure Blob<br/>Storage]:::external
    
    %% Relaciones internas
    API --> AuthService
    API --> RiskService
    API --> EventService
    API --> FileService
    API --> EmailService
    
    RiskService --> PDFGen
    RiskService --> ExcelGen
    EventService --> EmailService
    FileService --> Blob
    
    AuthService --> Prisma
    RiskService --> Prisma
    EventService --> Prisma
    FileService --> Prisma
    
    Prisma --> DB
```

### Descripción de Contenedores

**API Backend (Azure Functions)**
- Framework: NestJS v10 con TypeScript
- Desplegado como Azure Functions (Serverless)
- Maneja todas las peticiones HTTP y lógica de negocio

**Servicios Core:**
- **Auth Service**: Gestión de autenticación con doble algoritmo (HS256/RS256)
- **Risk Service**: Ciclo completo de gestión de riesgos legales
- **Event Service**: Gestión de eventos, reuniones y votaciones
- **File Service**: Manejo de documentos con Azure Blob Storage
- **Email Service**: Sistema de notificaciones automatizadas

**Generadores de Documentos:**
- **PDF Generator**: Genera memorandos, estrategias y planes de acción
- **Excel Generator**: Exporta reportes de riesgos en formato Excel

---

## Nivel 3 - Componentes

### Diagrama C4 - Nivel 3: Componentes Principales

```mermaid
graph TB
    %% Estilos
    classDef module fill:#85bbea,stroke:#5a9fd4,color:#000000
    classDef guard fill:#ffa500,stroke:#ff8c00,color:#000000
    classDef middleware fill:#90ee90,stroke:#7dd87d,color:#000000
    
    subgraph "API Backend Container"
        %% Guards y Middleware
        AuthGuard[fa:fa-shield AuthGuard<br/>Validación JWT]:::guard
        PermGuard[fa:fa-lock PermissionsGuard<br/>Control Granular]:::guard
        AdminGuard[fa:fa-user-shield AdminGuard<br/>Roles]:::guard
        AuditMW[fa:fa-history AuditMiddleware<br/>Registro de Auditoría]:::middleware
        
        %% Módulos Core
        AuthMod[fa:fa-key AuthModule<br/>Autenticación]:::module
        UserMod[fa:fa-users UsersModule<br/>Gestión Usuarios]:::module
        RiskMod[fa:fa-exclamation RisksModule<br/>Gestión Riesgos]:::module
        EventMod[fa:fa-calendar EventsModule<br/>Eventos y Votaciones]:::module
        FileMod[fa:fa-folder FilesModule<br/>Gestión Archivos]:::module
        
        %% Módulos de Soporte
        CommentMod[fa:fa-comment CommentsModule<br/>Sistema Comentarios]:::module
        CompanyMod[fa:fa-building CompaniesModule<br/>Gestión Empresas]:::module
        CatalogMod[fa:fa-list CatalogsModule<br/>Catálogos Riesgos]:::module
        ProcedureMod[fa:fa-gavel ProceduresModule<br/>Procedimientos]:::module
        
        %% Módulos de Integración
        MSGraphMod[fa:fa-microsoft MicrosoftGraphModule<br/>Integración AD]:::module
        EmailMod[fa:fa-envelope EmailModule<br/>Notificaciones]:::module
        PrismaMod[fa:fa-database PrismaModule<br/>ORM]:::module
    end
    
    %% Flujo de Request
    Request[fa:fa-globe HTTP Request]
    
    Request --> AuthGuard
    AuthGuard --> PermGuard
    PermGuard --> AdminGuard
    AdminGuard --> AuditMW
    
    AuditMW --> AuthMod
    AuditMW --> UserMod
    AuditMW --> RiskMod
    AuditMW --> EventMod
    AuditMW --> FileMod
    
    RiskMod --> CommentMod
    RiskMod --> FileMod
    EventMod --> EmailMod
    UserMod --> MSGraphMod
    
    AuthMod --> PrismaMod
    UserMod --> PrismaMod
    RiskMod --> PrismaMod
    EventMod --> PrismaMod
```

### Descripción de Componentes

**Capa de Seguridad (Guards):**
- **AuthGuard**: Valida tokens JWT con soporte dual (HS256/RS256)
- **PermissionsGuard**: Control granular basado en rutas y métodos HTTP
- **AdminGuard**: Verificación de roles (Admin, Super Admin, Usuario, etc.)

**Módulos Core:**
- **AuthModule**: Gestión completa de autenticación con Azure AD B2C
- **UsersModule**: CRUD de usuarios y gestión de roles/grupos
- **RisksModule**: Ciclo de vida completo de riesgos legales
- **EventsModule**: Gestión de eventos con sistema de votación
- **FilesModule**: Upload/download de archivos con Azure Blob

**Módulos de Soporte:**
- **CommentsModule**: Sistema de comentarios con respuestas anidadas
- **CompaniesModule**: Gestión multi-tenant por empresas
- **CatalogsModule**: Catálogos y criterios de clasificación
- **ProceduresModule**: Gestión de procedimientos legales

---

## Diagramas de Módulos Individuales

### Módulo de Gestión de Riesgos

```mermaid
graph LR
    %% Estilos
    classDef controller fill:#ffd700,stroke:#ffb800,color:#000000
    classDef service fill:#87ceeb,stroke:#6bb6d7,color:#000000
    classDef entity fill:#98fb98,stroke:#7dd87d,color:#000000
    
    subgraph "RisksModule"
        RC[fa:fa-cog RisksController<br/>REST API]:::controller
        RS[fa:fa-gear RisksService<br/>Lógica de Negocio]:::service
        
        subgraph "Entidades"
            Risk[fa:fa-database Risk<br/>Entidad Principal]:::entity
            RiskState[fa:fa-exchange RiskState<br/>Estados]:::entity
            RiskCatalog[fa:fa-list RiskCatalog<br/>Clasificación]:::entity
            RiskUser[fa:fa-user RiskUser<br/>Asignaciones]:::entity
        end
        
        subgraph "Generadores"
            MemoGen[fa:fa-file-pdf Memorando<br/>Generator]:::service
            StrategyGen[fa:fa-file-pdf Estrategia<br/>Generator]:::service
            ActionPlanGen[fa:fa-file-pdf Plan Acción<br/>Generator]:::service
        end
    end
    
    %% Relaciones
    RC --> RS
    RS --> Risk
    RS --> RiskState
    RS --> RiskCatalog
    RS --> RiskUser
    
    RS --> MemoGen
    RS --> StrategyGen
    RS --> ActionPlanGen
```

### Módulo de Eventos y Votaciones

```mermaid
graph LR
    %% Estilos
    classDef controller fill:#ffd700,stroke:#ffb800,color:#000000
    classDef service fill:#87ceeb,stroke:#6bb6d7,color:#000000
    classDef entity fill:#98fb98,stroke:#7dd87d,color:#000000
    
    subgraph "EventsModule"
        EC[fa:fa-cog EventsController]:::controller
        ES[fa:fa-gear EventsService]:::service
        
        subgraph "Entidades"
            Event[fa:fa-database Event]:::entity
            EventUser[fa:fa-users EventUser]:::entity
            VotingOption[fa:fa-check-square VotingOption]:::entity
            VotingVote[fa:fa-vote-yea VotingVote]:::entity
        end
        
        subgraph "Integraciones"
            EmailInt[fa:fa-envelope Email<br/>Integration]:::service
            CalendarInt[fa:fa-calendar Calendar<br/>Integration]:::service
        end
    end
    
    EC --> ES
    ES --> Event
    ES --> EventUser
    ES --> VotingOption
    ES --> VotingVote
    ES --> EmailInt
    ES --> CalendarInt
```

### Módulo de Autenticación y Autorización

```mermaid
graph LR
    %% Estilos
    classDef controller fill:#ffd700,stroke:#ffb800,color:#000000
    classDef service fill:#87ceeb,stroke:#6bb6d7,color:#000000
    classDef strategy fill:#dda0dd,stroke:#ba8dba,color:#000000
    
    subgraph "AuthModule"
        AC[fa:fa-cog AuthController]:::controller
        AS[fa:fa-gear AuthService]:::service
        
        subgraph "Strategies"
            JWT[fa:fa-key JWTStrategy<br/>Token Validation]:::strategy
            Azure[fa:fa-microsoft AzureADStrategy<br/>B2C Integration]:::strategy
        end
        
        subgraph "Guards"
            JWTGuard[fa:fa-shield JWTAuthGuard]:::strategy
            LocalGuard[fa:fa-lock LocalAuthGuard]:::strategy
        end
        
        subgraph "Validators"
            TokenVal[fa:fa-check Token<br/>Validator]:::service
            PermVal[fa:fa-check Permission<br/>Validator]:::service
        end
    end
    
    AC --> AS
    AS --> JWT
    AS --> Azure
    AS --> JWTGuard
    AS --> LocalGuard
    AS --> TokenVal
    AS --> PermVal
```

### Módulo de Gestión de Archivos

```mermaid
graph LR
    %% Estilos
    classDef controller fill:#ffd700,stroke:#ffb800,color:#000000
    classDef service fill:#87ceeb,stroke:#6bb6d7,color:#000000
    classDef storage fill:#ffa07a,stroke:#ff8965,color:#000000
    
    subgraph "FilesModule"
        FC[fa:fa-cog FilesController]:::controller
        FS[fa:fa-gear FilesService]:::service
        
        subgraph "Storage"
            BlobSvc[fa:fa-cloud Azure Blob<br/>Service]:::storage
            FileOrg[fa:fa-folder File<br/>Organizer]:::service
        end
        
        subgraph "Procesadores"
            PDFProc[fa:fa-file-pdf PDF<br/>Processor]:::service
            DocProc[fa:fa-file-word Document<br/>Processor]:::service
            ImgProc[fa:fa-image Image<br/>Processor]:::service
        end
        
        subgraph "Seguridad"
            FileScan[fa:fa-shield-virus File<br/>Scanner]:::service
            AccessCtrl[fa:fa-lock Access<br/>Control]:::service
        end
    end
    
    FC --> FS
    FS --> BlobSvc
    FS --> FileOrg
    FS --> PDFProc
    FS --> DocProc
    FS --> ImgProc
    FS --> FileScan
    FS --> AccessCtrl
```

### Módulo de Notificaciones por Email

```mermaid
graph LR
    %% Estilos
    classDef service fill:#87ceeb,stroke:#6bb6d7,color:#000000
    classDef template fill:#ffb6c1,stroke:#ff94a8,color:#000000
    classDef cron fill:#dda0dd,stroke:#ba8dba,color:#000000
    
    subgraph "EmailModule"
        EmailSvc[fa:fa-envelope EmailService]:::service
        
        subgraph "Templates"
            WelcomeT[fa:fa-file Welcome<br/>Template]:::template
            RiskT[fa:fa-file Risk Assigned<br/>Template]:::template
            EventT[fa:fa-file Event<br/>Template]:::template
            FileReqT[fa:fa-file File Request<br/>Template]:::template
        end
        
        subgraph "Cron Jobs"
            EmailCron[fa:fa-clock EmailsCron<br/>Service]:::cron
            RetryQueue[fa:fa-refresh Retry<br/>Queue]:::service
        end
        
        subgraph "Providers"
            AzureComm[fa:fa-microsoft Azure<br/>Communication]:::service
        end
    end
    
    EmailSvc --> WelcomeT
    EmailSvc --> RiskT
    EmailSvc --> EventT
    EmailSvc --> FileReqT
    EmailSvc --> AzureComm
    EmailCron --> EmailSvc
    EmailCron --> RetryQueue
```

---

## Tecnologías y Stack

### Backend Technologies
| Categoría | Tecnología | Versión | Propósito |
|-----------|------------|---------|-----------|
| **Framework** | NestJS | 10.0.0 | Framework principal |
| **Runtime** | Azure Functions | 4.0.0 | Serverless runtime |
| **Language** | TypeScript | 5.1.3 | Lenguaje de programación |
| **ORM** | Prisma | 5.14.0 | Acceso a base de datos |
| **Database** | SQL Server | - | Base de datos principal |

### Azure Services
| Servicio | Propósito |
|----------|-----------|
| **Azure AD B2C** | Autenticación y autorización |
| **Azure Blob Storage** | Almacenamiento de archivos |
| **Azure Key Vault** | Gestión de secretos |
| **Azure Communication Services** | Envío de emails |
| **Application Insights** | Telemetría y monitoreo |
| **Microsoft Graph** | Gestión de usuarios en AD |

### Librerías Principales
| Librería | Propósito |
|----------|-----------|
| **@nestjs/jwt** | Manejo de tokens JWT |
| **@nestjs/passport** | Estrategias de autenticación |
| **@azure/storage-blob** | Integración con Blob Storage |
| **pdf-lib / pdfkit** | Generación de PDFs |
| **docxtemplater** | Plantillas de documentos |
| **xlsx** | Generación de Excel |
| **winston** | Sistema de logging |

### Patrones de Diseño Implementados

1. **Repository Pattern** (Prisma ORM)
2. **Service Layer Pattern** (Lógica de negocio)
3. **Guard Pattern** (Autenticación/Autorización)
4. **Decorator Pattern** (Metadatos y validación)
5. **Dependency Injection** (IoC Container de NestJS)
6. **Factory Pattern** (Generación de documentos)
7. **Observer Pattern** (Interceptores y eventos)
8. **Strategy Pattern** (Autenticación multi-estrategia)

### Flujos de Trabajo Principales

#### 1. Flujo de Gestión de Riesgos
```
IDENTIFICADO → ACTION_PLAN → LITIGATION → CLOSED
```

#### 2. Flujo de Votación y Aprobación
```
Crear Evento → Invitar Participantes → Votación → Aprobación → Generar Documento
```

#### 3. Flujo de Autenticación
```
Login (Azure B2C) → JWT Token → Validación → Permisos → Acceso
```

#### 4. Flujo de Generación de Documentos
```
Verificar Votación → Recopilar Datos → Aplicar Plantilla → Generar PDF → Almacenar
```

---

## Consideraciones de Seguridad

### Capas de Seguridad Implementadas

1. **Autenticación Multi-Factor**
   - Azure AD B2C con MFA opcional
   - Soporte dual de algoritmos (HS256/RS256)

2. **Autorización Granular**
   - Control por roles (RBAC)
   - Permisos específicos por ruta y método HTTP
   - Grupos funcionales para votaciones

3. **Protección de Datos**
   - Encriptación en tránsito (HTTPS)
   - Encriptación en reposo (Azure Storage)
   - Key Vault para secretos

4. **Auditoría y Compliance**
   - Registro completo de auditoría
   - Trazabilidad de cambios
   - Telemetría con Application Insights

5. **Validación y Sanitización**
   - DTOs con class-validator
   - Sanitización de inputs
   - Prevención de inyección SQL (Prisma)

---

## Escalabilidad y Performance

### Características de Escalabilidad

1. **Arquitectura Serverless**
   - Auto-escalado con Azure Functions
   - Pay-per-use model
   - Sin gestión de infraestructura

2. **Caché y Optimización**
   - Lazy loading de relaciones (Prisma)
   - Compresión de respuestas JSON
   - Paginación en listados

3. **Procesamiento Asíncrono**
   - Cron jobs para tareas pesadas
   - Generación de documentos en background
   - Cola de reintentos para emails

4. **Separación de Responsabilidades**
   - Microservicios lógicos (módulos)
   - Servicios independientes
   - Bajo acoplamiento

---

## Mantenibilidad

### Prácticas de Desarrollo

1. **Clean Code**
   - TypeScript con tipado estricto
   - Separación clara de responsabilidades
   - Nomenclatura consistente

2. **Testing**
   - Unit tests con Jest
   - E2E tests
   - Coverage reports

3. **Documentación**
   - Swagger/OpenAPI integrado
   - Comentarios en código crítico
   - Postman collection incluida

4. **CI/CD Ready**
   - Scripts de build automatizados
   - Migraciones de BD con Prisma
   - Configuración por ambiente

---

## Conclusiones

El sistema GEB API representa una arquitectura empresarial robusta y moderna que combina:

- ✅ **Escalabilidad** mediante arquitectura serverless
- ✅ **Seguridad** con múltiples capas de protección
- ✅ **Mantenibilidad** con código limpio y modular
- ✅ **Integración** profunda con el ecosistema Azure
- ✅ **Funcionalidad** completa para gestión de riesgos legales

La arquitectura está diseñada para soportar el crecimiento del negocio, manteniendo la flexibilidad para adaptarse a nuevos requerimientos mientras garantiza la seguridad y compliance necesarios para un sistema de gestión legal empresarial.