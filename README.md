# BuildingHub

**Smart Building Management Platform**

BuildingHub is a modular platform for intelligent building management, combining the simplicity of Notion with the power of Home Assistant and professional property management tools.

## Vision

BuildingHub aims to be the unified solution for:
- Property owners managing their homes
- Tenants tracking expenses and consumption
- Small condominiums organizing shared resources
- Property managers (syndics) handling multiple buildings
- Facility managers overseeing commercial properties

## Features

### Core (Free)
- Building & asset management
- Energy consumption tracking
- Charge distribution
- Document storage (DocumentHub)
- Camera snapshots
- Multi-user support

### Premium (Subscription)
- AI-powered energy optimization
- OCR & document classification
- Advanced camera AI (motion/intrusion detection)
- IoT integration (MQTT, Modbus)
- Automations (JS/Python scripts)
- Cloud backup

### B2B Pro (Enterprise)
- Multi-building portfolio management
- CMMS Light (tickets, interventions, calendar)
- Access control integration
- OPC UA protocol support
- Compliance reporting
- Predictive maintenance

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Angular 20+, Carbon Web Components, Material Symbols |
| Backend | FastAPI (Python 3.12+) |
| Auth | Keycloak SSO |
| Database | PostgreSQL, InfluxDB, Redis |
| Storage | MinIO (S3-compatible) |
| IoT | MQTT (Mosquitto), Modbus, OPC UA |
| AI/ML | PyTorch, YOLO, Transformers |
| Deploy | Docker, K3s |

## Project Structure

```
BuildingHub/
├── .specify/           # Spec-Kit specifications
│   ├── memory/         # Product specs & constitution
│   ├── scripts/        # Automation scripts
│   └── templates/      # Document templates
├── frontend/           # Angular application
├── backend/            # FastAPI services
├── iot-bridge/         # IoT protocol handlers
├── ai-service/         # ML models & inference
├── docker/             # Docker configurations
└── docs/               # Documentation
```

## Getting Started

### Prerequisites
- Docker & Docker Compose
- Node.js 20+ (for frontend development)
- Python 3.12+ (for backend development)

### Development Setup

```bash
# Clone the repository
git clone https://github.com/cdeom/BuildingHub.git
cd BuildingHub

# Start development environment
docker-compose -f docker/docker-compose.dev.yml up -d

# Frontend development
cd frontend
npm install
npm start

# Backend development
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

### Self-Hosted Deployment

```bash
# Production deployment
docker-compose -f docker/docker-compose.prod.yml up -d
```

## Spec-Driven Development

This project uses [GitHub Spec-Kit](https://github.com/github/spec-kit) for specification-driven development.

Available commands:
- `/speckit.constitution` - Establish project principles
- `/speckit.specify` - Create baseline specification
- `/speckit.plan` - Create implementation plan
- `/speckit.tasks` - Generate actionable tasks
- `/speckit.implement` - Execute implementation

## Documentation

- [Product Specification](.specify/memory/product-specification.md)
- [Architecture Guide](docs/architecture.md) *(coming soon)*
- [API Reference](docs/api.md) *(coming soon)*
- [Deployment Guide](docs/deployment.md) *(coming soon)*

## Roadmap

### Phase 1: Core B2C (Q1-Q2)
Building management, energy dashboard, charges, documents, cameras

### Phase 2: Premium B2C (Q2-Q3)
AI features, IoT integration, automations, PWA

### Phase 3: B2B Pro (Q3-Q4)
CMMS, multi-building, access control, compliance

## Contributing

Contributions are welcome! Please read our contributing guidelines before submitting PRs.

## License

This project is dual-licensed:
- **Self-hosted**: AGPLv3
- **SaaS**: Proprietary

---

Built with spec-kit
