# BuildingHub - Product Specification

## 1. Vision & Overview

### 1.1 Product Vision
BuildingHub is a modular smart building management platform that combines the simplicity of "Notion + Home Assistant + Syndic + Smart Building" into a single application. It enables intelligent management of charges, energy, assets, cameras, documents, maintenance, and IoT devices.

### 1.2 Target Markets
- **B2C Primary**: Property owners, tenants, small condominiums
- **B2B Extension**: Property managers (syndics), facility management, multi-site SMEs

### 1.3 Business Model
- **Self-hosted**: Free tier with core features
- **SaaS Free Tier**: Basic cloud-hosted version
- **SaaS Premium**: Advanced features subscription
- **B2B Pro**: Enterprise features for property managers

---

## 2. Modules & Features

### 2.1 Core Module (Free / Self-Hosted / SaaS Free Tier)

#### Building Management
- Rooms, zones, and areas definition
- Asset inventory with location tracking
- Building timeline (events, documents, tickets)

#### Energy Dashboard
- Water/gas/electricity consumption tracking
- Manual meter readings entry
- Simple visualization charts
- Historical data comparison

#### Charges Module (Basic)
- Charge distribution calculation
- Simple graphs and reports
- CSV export functionality
- Multi-tenant allocation

#### DocumentHub
- Document storage (images, invoices, PDFs, manuals)
- Tags and metadata management
- Full-text search
- Version history

#### Camera Snapshots
- Snapshot capture (no live streaming)
- Image history
- Basic motion detection alerts

#### User Management
- Multi-user support (family/roommates)
- Role-based permissions
- Invitation system
- Activity logging

#### Notifications
- Email notifications
- In-app notifications
- Customizable alert thresholds

---

### 2.2 Premium SaaS Module (Subscription)

#### AI Energy & Charges
- Consumption forecasting
- Heating/heat pump optimization
- Intelligent anomaly detection
- Cost prediction

#### Advanced Cameras
- AI motion/intrusion detection
- Optimized timeline with search
- Temporal zoom
- Event classification

#### Document Intelligence
- OCR extraction
- Automatic document classification
- Smart tagging suggestions
- Contract expiration tracking

#### Automations
- JavaScript/Python scripts
- Trigger-based actions
- Scheduling system
- Webhook integrations

#### IoT Integration
- MQTT protocol support
- Modbus integration
- Sensor API connectivity
- Real-time data streaming

#### Asset Health Monitoring
- Predictive maintenance alerts
- Service history tracking
- Warranty management
- Replacement recommendations

#### Cloud Features
- Automatic cloud backup
- Cross-device sync
- Advanced sharing (syndic/technician)

---

### 2.3 B2B Pro Module (Enterprise)

#### Multi-Building Management
- Portfolio view
- Cross-building analytics
- Centralized administration
- Building comparison

#### GMAO Light (CMMS)
- Ticket management
- Intervention tracking
- Maintenance calendar
- PDF report generation
- Contractor management

#### Access Control
- Connected door locks
- Nuki integration
- Badge systems
- IP intercom support
- Access logs

#### Professional IoT
- Modbus TCP support
- OPC UA integration
- Industrial sensor protocols
- Data aggregation

#### Compliance Reporting
- Gas inspection reports
- Electrical compliance
- Fire safety documentation
- Elevator maintenance logs

#### Multi-Site Surveillance
- Centralized camera monitoring
- Cross-site alerts
- Recording management

---

## 3. Technical Architecture

### 3.1 Deployment Options

#### Self-Hosted
- Docker Compose for simple deployment
- K3s for Kubernetes environments
- Single-node or cluster support

#### SaaS
- Multi-tenant architecture
- Regional data centers
- Automatic scaling

### 3.2 Core Services

```
┌─────────────────────────────────────────────────────────────┐
│                      Frontend (Angular)                      │
│         Carbon Web Components + Material Symbols             │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     API Gateway (Kong/Traefik)               │
│                    Authentication + Rate Limiting            │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│   Core API    │     │   IoT Bridge  │     │   AI Service  │
│   (FastAPI)   │     │  (MQTT/WS)    │     │   (Python)    │
└───────────────┘     └───────────────┘     └───────────────┘
        │                     │                     │
        ▼                     ▼                     ▼
┌─────────────────────────────────────────────────────────────┐
│                      Data Layer                              │
│  PostgreSQL │ InfluxDB │ Redis │ MinIO │ Elasticsearch      │
└─────────────────────────────────────────────────────────────┘
```

### 3.3 Technology Stack

#### Frontend
- **Framework**: Angular 20+ (standalone components)
- **UI Library**: IBM Carbon Web Components
- **Icons**: Material Symbols
- **Charts**: Carbon Charts / Apache ECharts
- **State**: Angular Signals
- **Styling**: SCSS with CSS Custom Properties

#### Backend
- **API**: FastAPI (Python 3.12+)
- **Authentication**: Keycloak SSO
- **Message Queue**: Redis / RabbitMQ
- **Task Queue**: Celery

#### Data Storage
- **Relational**: PostgreSQL 16+
- **Time Series**: InfluxDB 3.0
- **Cache**: Redis
- **Object Storage**: MinIO (S3-compatible)
- **Search**: Elasticsearch / Meilisearch

#### IoT & Real-time
- **MQTT Broker**: Mosquitto / EMQX
- **WebSocket**: Socket.io
- **Protocols**: MQTT, Modbus TCP, OPC UA

#### AI/ML
- **Framework**: PyTorch / scikit-learn
- **Vision**: YOLO for camera detection
- **NLP**: Transformers for document processing
- **Inference**: ONNX Runtime

#### Infrastructure
- **Containers**: Docker
- **Orchestration**: K3s / Docker Compose
- **CI/CD**: GitHub Actions
- **Monitoring**: Prometheus + Grafana

---

## 4. UI/UX Design System

### 4.1 Design Philosophy
Inspired by datacatalog-v2:
- Modern, minimalist interface
- Apple Home + Notion + Tesla aesthetic
- Modular navigation
- Customizable dashboards
- Light/Dark theme support
- Density modes (compact/default/comfortable)

### 4.2 Color System

#### Primary Colors
```scss
--bh-primary: #0f62fe;          // IBM Blue - primary actions
--bh-primary-hover: #0353e9;
--bh-success: #24a148;          // Green - success states
--bh-warning: #f1c21b;          // Yellow - warnings
--bh-error: #da1e28;            // Red - errors
--bh-info: #0043ce;             // Info messages
```

#### Module Colors (Semantic)
```scss
--bh-energy: #24a148;           // Energy module
--bh-charges: #0f62fe;          // Charges module
--bh-documents: #a56eff;        // Documents module
--bh-cameras: #d02670;          // Cameras module
--bh-assets: #ff832b;           // Assets module
--bh-iot: #00bab6;              // IoT module
--bh-maintenance: #8a3ffc;      // Maintenance module
--bh-access: #f1c21b;           // Access control
```

#### Dark Theme (Default)
```scss
--bh-bg-primary: #161616;
--bh-bg-secondary: #262626;
--bh-bg-tertiary: #393939;
--bh-text-primary: #f4f4f4;
--bh-text-secondary: #c6c6c6;
--bh-border-subtle: #393939;
```

#### Light Theme
```scss
--bh-bg-primary: #ffffff;
--bh-bg-secondary: #f4f4f4;
--bh-bg-tertiary: #e0e0e0;
--bh-text-primary: #161616;
--bh-text-secondary: #525252;
```

### 4.3 Layout Structure

```
┌─────────────────────────────────────────────────────────────┐
│  Header (48px) - Logo │ Building Selector │ Theme │ User   │
├──────┬──────────────────────────────────────────────────────┤
│      │                                                       │
│  S   │                    Main Content                       │
│  i   │                                                       │
│  d   │  ┌─────────────────────────────────────────────────┐ │
│  e   │  │  Module Header + Actions                        │ │
│  b   │  ├─────────────────────────────────────────────────┤ │
│  a   │  │                                                 │ │
│  r   │  │  Content Area (Grid/List/Cards)                │ │
│      │  │                                                 │ │
│ 64px │  │                                                 │ │
│      │  └─────────────────────────────────────────────────┘ │
│      │                                                       │
└──────┴──────────────────────────────────────────────────────┘
```

### 4.4 Component Patterns

#### Cards
- Background: var(--bh-bg-secondary)
- Border: 1px solid var(--bh-border-subtle)
- Border-radius: 8px
- Hover: elevation shadow

#### Navigation
- Icon-based sidebar
- Active state with accent bar
- Tooltip labels
- Module-colored icons

#### Data Display
- Tables with sorting/filtering
- Card grids for visual browsing
- Timeline for events
- Charts for metrics

### 4.5 Responsive Design
- Mobile-first approach
- Breakpoints: 768px, 1024px, 1440px
- PWA support for mobile devices

---

## 5. Data Models

### 5.1 Core Entities

#### Building
```typescript
interface Building {
  id: string;
  name: string;
  address: Address;
  type: 'residential' | 'commercial' | 'mixed';
  zones: Zone[];
  createdAt: Date;
  updatedAt: Date;
}
```

#### Zone/Room
```typescript
interface Zone {
  id: string;
  buildingId: string;
  name: string;
  type: 'apartment' | 'common' | 'technical' | 'parking';
  floor: number;
  area: number; // m²
  assets: Asset[];
}
```

#### Asset
```typescript
interface Asset {
  id: string;
  zoneId: string;
  name: string;
  category: AssetCategory;
  manufacturer?: string;
  model?: string;
  serialNumber?: string;
  installDate?: Date;
  warrantyEnd?: Date;
  documents: Document[];
  maintenanceHistory: MaintenanceRecord[];
}
```

#### Meter Reading
```typescript
interface MeterReading {
  id: string;
  buildingId: string;
  zoneId?: string;
  type: 'electricity' | 'gas' | 'water' | 'heating';
  value: number;
  unit: string;
  timestamp: Date;
  source: 'manual' | 'iot' | 'import';
}
```

#### Charge
```typescript
interface Charge {
  id: string;
  buildingId: string;
  period: string; // YYYY-MM
  category: ChargeCategory;
  totalAmount: number;
  allocations: ChargeAllocation[];
}
```

#### Document
```typescript
interface Document {
  id: string;
  buildingId: string;
  title: string;
  type: DocumentType;
  mimeType: string;
  size: number;
  storagePath: string;
  tags: string[];
  metadata: Record<string, any>;
  uploadedAt: Date;
}
```

#### Camera
```typescript
interface Camera {
  id: string;
  buildingId: string;
  zoneId?: string;
  name: string;
  type: 'snapshot' | 'stream';
  connectionUrl: string;
  isOnline: boolean;
  lastSnapshot?: string;
}
```

#### Ticket (GMAO)
```typescript
interface Ticket {
  id: string;
  buildingId: string;
  zoneId?: string;
  assetId?: string;
  title: string;
  description: string;
  priority: 'low' | 'medium' | 'high' | 'urgent';
  status: 'open' | 'in_progress' | 'pending' | 'resolved' | 'closed';
  assignedTo?: string;
  createdBy: string;
  createdAt: Date;
  resolvedAt?: Date;
}
```

---

## 6. API Design

### 6.1 REST API Structure
```
/api/v1/
├── auth/
│   ├── login
│   ├── logout
│   └── refresh
├── buildings/
│   ├── GET / POST
│   └── /{id}/ GET PATCH DELETE
│       ├── zones/
│       ├── assets/
│       ├── meters/
│       ├── charges/
│       ├── documents/
│       └── cameras/
├── readings/
├── tickets/
├── users/
└── settings/
```

### 6.2 WebSocket Events
```
ws://api/events
├── meter.reading
├── camera.snapshot
├── camera.motion
├── ticket.created
├── ticket.updated
├── alert.triggered
└── iot.data
```

---

## 7. Development Roadmap

### Phase 1: Core B2C (3-4 months)
- [ ] Project setup and architecture
- [ ] Authentication system (Keycloak)
- [ ] Building management module
- [ ] Basic energy dashboard
- [ ] Manual meter readings
- [ ] Basic charges module
- [ ] DocumentHub integration
- [ ] Camera snapshots
- [ ] Multi-user support
- [ ] Basic notifications
- [ ] Mobile-responsive UI
- [ ] Docker deployment

### Phase 2: Premium B2C (4-6 months)
- [ ] AI energy prediction
- [ ] IoT MQTT integration
- [ ] Simple Modbus support
- [ ] Document OCR
- [ ] JavaScript automations
- [ ] Advanced camera AI
- [ ] PWA mobile app
- [ ] Multi-property owner mode
- [ ] Cloud backup

### Phase 3: B2B Pro (4-6 months)
- [ ] GMAO Light module
- [ ] Multi-building management
- [ ] OPC UA integration
- [ ] Access control module
- [ ] Compliance reporting
- [ ] Predictive maintenance
- [ ] Professional dashboard
- [ ] Advanced analytics

---

## 8. Security Requirements

### 8.1 Authentication
- SSO via Keycloak
- MFA support
- JWT tokens with refresh
- Session management

### 8.2 Authorization
- Role-based access control (RBAC)
- Building-level permissions
- Zone-level restrictions
- API key management

### 8.3 Data Protection
- Encryption at rest (AES-256)
- TLS 1.3 in transit
- GDPR compliance
- Data retention policies

---

## 9. Integration Points

### 9.1 External Systems
- Energy providers (API imports)
- Property management software
- Accounting systems
- Smart home platforms (Home Assistant)

### 9.2 IoT Protocols
- MQTT 5.0
- Modbus TCP/RTU
- OPC UA
- REST/HTTP sensors

### 9.3 Third-party Services
- Email (SMTP/SendGrid)
- SMS notifications
- Cloud storage (S3)
- AI services (optional)

---

## 10. Success Metrics

### 10.1 User Metrics
- Monthly active users
- Feature adoption rates
- Time to first value
- User retention

### 10.2 Technical Metrics
- API response times < 200ms
- System uptime > 99.9%
- Error rate < 0.1%
- Real-time latency < 100ms

### 10.3 Business Metrics
- Free to paid conversion
- Customer acquisition cost
- Monthly recurring revenue
- Net promoter score
