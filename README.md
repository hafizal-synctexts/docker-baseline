# Docker-Baseline: Production-Ready Containers

This repository contains standardized, production-ready Docker configurations designed for high-performance and secure deployments. It follows industry best practices for container orchestration and security.

## Best Practices Implemented
- **Multi-Stage Builds**: Reduces image size significantly by separating the build environment from the runtime.
- **Security-First**: Containers are configured to run as non-root users to minimize the attack surface.
- **Persistence**: Structured volume management for database reliability.
- **Environment Management**: Separation of concerns using environment variables and Docker Compose.

## Usage
To spin up the entire stack:
```bash
docker-compose up -d
```

To build only the production image:
```bash
docker build -t my-app:prod -f Dockerfile.prod .
```

## Structure
- `Dockerfile.prod`: Multi-stage build for Node.js/Next.js.
- `docker-compose.yml`: Orchestration for App and PostgreSQL.

## License
MIT
