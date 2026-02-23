# Document Signing Web App - System Design

## Overview
A modern, secure document signing platform with real-time collaboration, multi-signature workflows, and full audit trails.

## Mermaid Workflows

### 1. High-Level System Architecture

```mermaid
graph TB
    subgraph "Client Side"
        A[User Browser]
        B[Mobile App]
    end

    subgraph "API Gateway"
        C[API Gateway<br/>Load Balancer]
    end

    subgraph "Backend Services"
        D[Auth Service]
        E[Document Service]
        F[Signature Service]
        G[Notification Service]
        H[Audit Service]
    end

    subgraph "Core Infrastructure"
        I[Document Storage<br/>S3/Cloud Storage]
        J[Database<br/>PostgreSQL]
        K[Cache<br/>Redis]
        L[Message Queue<br/>RabbitMQ]
    end

    subgraph "External Services"
        M[Email Service<br/>SendGrid/SES]
        N[SMS Service<br/>Twilio]
        O[PDF Generation<br/>PDFKit]
        P[Identity Verification<br/>Okta/Auth0]
    end

    A --> C
    B --> C
    C --> D
    C --> E
    C --> F
    C --> G
    C --> H

    D --> J
    D --> K
    D --> P

    E --> I
    E --> J
    E --> K

    F --> I
    F --> J
    F --> O

    G --> M
    G --> N
    G --> L

    H --> J
    H --> L

    D -.->|Auth Token| E
    D -.->|Auth Token| F
    D -.->|Auth Token| G
    D -.->|Auth Token| H

    L -.->|Events| G
```

### 2. Document Upload & Preparation Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant A as Auth Service
    participant D as Document Service
    participant S as Storage
    participant P as PDF Service
    participant N as Notification Service

    U->>A: 1. Login/Register
    A-->>U: 2. Auth Token

    U->>D: 3. Upload Document
    D->>S: 4. Store Original File
    S-->>D: 5. File URL

    D->>P: 6. Generate Preview
    P-->>D: 7. Preview URL

    D->>D: 8. Extract Metadata
    Note over D: Pages, Size, Type

    D->>D: 9. Create Signable Zones
    Note over D: User-defined<br/>auto-detection

    D-->>U: 10. Document Ready
    D->>N: 11. Notify Upload Complete
    N-->>U: 12. Email Confirmation
```

### 3. Multi-Signature Workflow

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> PendingApproval: Submit for Signature

    PendingApproval --> Signing: First Signer Opens
    Signing --> Signing: Add Signature
    Signing --> PendingNextSigner: Signer Completes

    PendingNextSigner --> Signing: Next Signer Opens
    Signing --> Signing: Add Signature
    Signing --> PendingNextSigner: Signer Completes

    PendingNextSigner --> Completed: All Signers Complete
    Completed --> [*]: Archive Document

    note right of Draft
        Initial state
        Document uploaded
        Signers assigned
    end note

    note right of Signing
        User can:
        - Draw signature
        - Type signature
        - Upload image
        - Add date/time
    end note

    note right of Completed
        Final PDF generated
        All signatures embedded
        Certificate of Authority
        Audit trail attached
    end note
```

### 4. Real-Time Collaboration Flow

```mermaid
flowchart LR
    subgraph "User Actions"
        A[Open Document]
        B[Add Comment]
        C[Draw Signature]
        D[Approve Signature]
    end

    subgraph "WebSocket Server"
        E[Socket.io Hub]
    end

    subgraph "Broadcast To"
        F[Other Signers]
        G[Document Owner]
        H[Admin Dashboard]
    end

    subgraph "Notification Queue"
        I[Push Notifications]
        J[Email Alerts]
        K[In-App Notifications]
    end

    A --> E
    B --> E
    C --> E
    D --> E

    E --> F
    E --> G
    E --> H

    E --> I
    E --> J
    E --> K

    style E fill:#667eea
    style F fill:#28a745
    style G fill:#28a745
    style H fill:#ffc107
```

### 5. Signature Process Flow

```mermaid
flowchart TD
    Start([Start]) --> Auth{User Authenticated?}
    Auth -->|No| Login[Login/Register]
    Login --> CheckDoc
    Auth -->|Yes| CheckDoc{Document<br/>Accessible?}

    CheckDoc -->|No| Error[Access Denied]
    Error --> End([End])

    CheckDoc -->|Yes| LoadDoc[Load Document<br/>with Zones]
    LoadDoc --> SelectMethod{Signature<br/>Method?}

    SelectMethod -->|Draw| Draw[Draw on Canvas]
    SelectMethod -->|Type| Type[Type Text<br/>Font Selection]
    SelectMethod -->|Upload| Upload[Upload<br/>Image File]

    Draw --> Preview
    Type --> Preview
    Upload --> Preview

    Preview[Preview Signature] --> Confirm{Confirm<br/>Signature?}

    Confirm -->|No| SelectMethod
    Confirm -->|Yes| Validate[Validate<br/>Format/Size]

    Validate --> Success{Valid?}
    Success -->|No| Error[Invalid Signature]
    Error --> SelectMethod

    Success -->|Yes| Save[Save to<br/>Temporary Storage]
    Save --> Embed[Embed in<br/>Signature Zone]
    Embed --> UpdateStatus[Update<br/>Document Status]
    UpdateStatus --> Notify[Notify<br/>Next Signer]
    Notify --> End

    style Start fill:#28a745
    style End fill:#dc3545
    style Preview fill:#667eea
    style Validate fill:#ffc107
```

### 6. Audit & Compliance Workflow

```mermaid
sequenceDiagram
    participant U as User
    participant D as Document Service
    participant A as Audit Service
    participant S as Storage
    participant L as Log Database
    participant C as Compliance Engine

    U->>D: 1. Access Document
    D->>A: 2. Log Access Event
    A->>L: 3. Store Access Log

    U->>D: 4. Add Signature
    D->>A: 5. Log Signature Event
    A->>L: 6. Store Signature Log
    A->>C: 7. Verify Compliance

    C-->>A: 8. Compliance Check
    A->>L: 9. Update Compliance Status

    U->>D: 10. Download Document
    D->>A: 11. Log Download Event
    A->>L: 12. Store Download Log
    A->>S: 13. Attach Audit Trail

    D-->>U: 14. Document with<br/>Audit Trail
```

### 7. Database Schema

```mermaid
erDiagram
    USERS ||--o{ DOCUMENTS : uploads
    USERS ||--o{ SIGNATURES : creates
    USERS ||--o{ AUDIT_LOGS : generates

    DOCUMENTS {
        uuid id PK
        uuid user_id FK
        string title
        string original_url
        string final_url
        json metadata
        enum status
        timestamp created_at
        timestamp expires_at
    }

    SIGNATURES {
        uuid id PK
        uuid document_id FK
        uuid user_id FK
        string signature_data
        json zone_data
        timestamp signed_at
        string ip_address
        string user_agent
    }

    SIGNERS {
        uuid id PK
        uuid document_id FK
        uuid user_id FK
        enum status
        int order
        string email
        timestamp signed_at
    }

    SIGNATURE_ZONES {
        uuid id PK
        uuid document_id FK
        int page_number
        json coordinates
        string type
        json constraints
    }

    AUDIT_LOGS {
        uuid id PK
        uuid document_id FK
        uuid user_id FK
        enum action
        json metadata
        timestamp created_at
        string ip_address
    }

    NOTIFICATIONS {
        uuid id PK
        uuid user_id FK
        uuid document_id FK
        enum type
        enum status
        timestamp created_at
        timestamp read_at
    }

    DOCUMENTS ||--o{ SIGNERS : requires
    DOCUMENTS ||--o{ SIGNATURE_ZONES : defines
    DOCUMENTS ||--o{ AUDIT_LOGS : tracks
    DOCUMENTS ||--o{ NOTIFICATIONS : triggers
```

### 8. Deployment Architecture

```mermaid
graph TB
    subgraph "CDN"
        CDN[CloudFlare/CloudFront]
    end

    subgraph "VPC - Production"
        subgraph "Public Subnet"
            LB[Load Balancer]
            WS[WebSocket Server]
        end

        subgraph "Private Subnet"
            API1[API Server 1]
            API2[API Server 2]
            API3[API Server 3]

            Redis[(Redis Cluster)]
            PG[(PostgreSQL Primary)]
            PGRep[(PostgreSQL Replica)]

            Worker[Background Workers]
            Cron[Schedule Jobs]
        end
    end

    subgraph "VPC - Staging"
        StagingLB[Staging LB]
        StagingAPI[Staging API]
        StagingRedis[(Staging Redis)]
        StagingDB[(Staging DB)]
    end

    subgraph "External Services"
        S3[S3 Storage]
        SES[SendGrid]
        Monitor[Datadog/New Relic]
    end

    CDN --> LB
    LB --> API1
    LB --> API2
    LB --> API3

    LB --> WS

    API1 --> Redis
    API2 --> Redis
    API3 --> Redis

    API1 --> PG
    API2 --> PG
    API3 --> PG

    PG --> PGRep

    API1 --> S3
    API2 --> S3
    API3 --> S3

    Worker --> Redis
    Worker --> PG
    Worker --> S3
    Worker --> SES

    Cron --> Worker

    StagingLB --> StagingAPI
    StagingAPI --> StagingRedis
    StagingAPI --> StagingDB

    Monitor -.->|Metrics| API1
    Monitor -.->|Metrics| API2
    Monitor -.->|Metrics| API3
    Monitor -.->|Metrics| LB
    Monitor -.->|Metrics| Redis
    Monitor -.->|Metrics| PG

    style CDN fill:#667eea
    style LB fill:#28a745
    style Redis fill:#ffc107
    style PG fill:#17a2b8
    style S3 fill:#dc3545
```

### 9. Security & Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant A as Auth Service
    participant O as OAuth Provider
    participant D as Document Service

    U->>F: 1. Click Login
    F->>A: 2. OAuth Request
    A->>O: 3. Redirect to Provider
    O-->>U: 4. User Authenticates
    O-->>A: 5. Authorization Code
    A->>O: 6. Exchange for Token
    O-->>A: 7. Access Token

    A->>A: 8. Create Session
    A->>A: 9. Generate JWT
    A-->>F: 10. Return JWT

    F->>D: 11. Access Protected Resource
    D->>A: 12. Validate JWT
    A-->>D: 13. User Info
    D-->>F: 14. Response Data
```

### 10. API Endpoints Structure

```mermaid
mindmap
  root((Document Signing API))
    Authentication
      POST /auth/login
      POST /auth/register
      POST /auth/refresh
      POST /auth/logout
    Documents
      GET /documents
      POST /documents
      GET /documents/:id
      PUT /documents/:id
      DELETE /documents/:id
      POST /documents/:id/upload
    Signatures
      GET /documents/:id/signatures
      POST /documents/:id/signatures
      PUT /signatures/:id
      DELETE /signatures/:id
    Signers
      GET /documents/:id/signers
      POST /documents/:id/signers
      PUT /signers/:id
      DELETE /signers/:id
    Workflows
      POST /workflows
      GET /workflows/:id
      PUT /workflows/:id
      POST /workflows/:id/complete
    Audit
      GET /documents/:id/audit-trail
      GET /audit-logs
      POST /audit-logs/export
    Webhooks
      POST /webhooks
      GET /webhooks
      DELETE /webhooks/:id
```

## Tech Stack Recommendations

### Frontend
- **Framework**: React 18+ or Vue 3
- **Styling**: Tailwind CSS
- **PDF Rendering**: PDF.js
- **Signature Canvas**: Signature Pad
- **Real-time**: Socket.io
- **State Management**: Redux Toolkit / Pinia

### Backend
- **Framework**: Node.js (Express) or Python (FastAPI)
- **Authentication**: JWT + OAuth 2.0
- **PDF Generation**: PDFKit / Puppeteer
- **WebSocket**: Socket.io
- **Queue**: Bull / Celery

### Infrastructure
- **Database**: PostgreSQL 14+
- **Cache**: Redis 7+
- **Storage**: AWS S3 / Cloudflare R2
- **CDN**: CloudFlare
- **Hosting**: AWS ECS / Vercel / Railway

### Security
- **Encryption**: AES-256 for storage
- **TLS 1.3**: All communications
- **Rate Limiting**: Redis-based
- **Audit Logging**: All events
- **Compliance**: eIDAS, ESIGN Act

## Key Features

✅ **Multi-Signature Workflows** - Sequential and parallel signing
✅ **Real-Time Collaboration** - Live updates and comments
✅ **Audit Trails** - Complete document lifecycle tracking
✅ **Compliance** - eIDAS, ESIGN Act compliant
✅ **Mobile Support** - Touch signatures on mobile
✅ **Bulk Signing** - Multiple documents at once
✅ **Templates** - Reusable document templates
✅ **Webhooks** - Event-driven integrations
✅ **API Access** - Full REST API
✅ **SSO Integration** - Okta, Auth0, Azure AD

---

*Generated with Mermaid - Visualize your system design!*
