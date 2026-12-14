<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://prettygit.com/api/repo-card?type=hero&amp;skin=th-prism&amp;owner=azzyroboyz&amp;repo=fe-kebudayaan&amp;title=Fe+Kebudayaan&amp;tagline=Frontend+berbasis+Next.js+dan+TypeScript%0Auntuk+penyajian+informasi+serta+agenda%0Akebudayaan+Kementerian+Kebudayaan.&amp;scheme=dark" />
    <img src="https://prettygit.com/api/repo-card?type=hero&amp;skin=th-prism&amp;owner=azzyroboyz&amp;repo=fe-kebudayaan&amp;title=Fe+Kebudayaan&amp;tagline=Frontend+berbasis+Next.js+dan+TypeScript%0Auntuk+penyajian+informasi+serta+agenda%0Akebudayaan+Kementerian+Kebudayaan.&amp;scheme=light" alt="Fe Kebudayaan" width="100%" />
  </picture>
</p>

## 🛠️ Tech Stack

<p align="left">
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
</p>

---

## 🏗️ Architecture

The following diagram illustrates the integration between
the frontend application and backend services.

```mermaid
flowchart TD
    User["👤 User / Browser"]

    FE["🖥️ Fe Kebudayaan<br/>Next.js + TypeScript<br/>Port 3000"]

    BC["⚙️ Be Content<br/>Django REST API<br/>Host Port 8001"]

    BE["⚙️ Be Events<br/>Django REST API<br/>Host Port 8002"]

    DBC[("Content Database<br/>be_content")]

    DBE[("Events Database<br/>be_events")]

    User --> FE

    FE -->|"Content API"| BC
    FE -->|"Events API"| BE

    BC --> DBC
    BE --> DBE

    style FE fill:#2563eb,color:#ffffff,stroke:#1d4ed8
    style BC fill:#059669,color:#ffffff,stroke:#047857
    style BE fill:#059669,color:#ffffff,stroke:#047857
    style DBC fill:#336791,color:#ffffff
    style DBE fill:#336791,color:#ffffff
```

### Service Repositories

| Service | Description | Repository |
| :--- | :--- | :--- |
| Fe Kebudayaan | Frontend application | [fe-kebudayaan](https://github.com/azzyroboyz/fe-kebudayaan) |
| Be Content | Content management REST API | [be-content](https://github.com/azzyroboyz/be-content) |
| Be Events | Events management REST API | [be-events](https://github.com/azzyroboyz/be-events) |

---

## ⚡ Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/azzyroboyz/fe-kebudayaan.git
cd fe-kebudayaan
```

### 2. Verify Node.js and npm

Make sure Node.js and npm are installed.

```bash
node -v
npm -v
```

### 3. Install Dependencies

```bash
npm install
```

If a valid `package-lock.json` is available, use:

```bash
npm ci
```

### 4. Configure Environment

```bash
cp .env.example .env
```

Update the `.env` file according to your backend
service configuration.

### 5. Verify Backend Services

Make sure the following backend services are running:

```text
Be Content : http://localhost:8001
Be Events  : http://localhost:8002
```

### 6. Run Type Checking

```bash
npm run typecheck
```

### 7. Start Development Server

```bash
npm run dev
```

To explicitly configure the development port:

```bash
npm run dev -- --hostname 0.0.0.0 --port 3000
```

### 8. Access the Application

The application will be available at:

```text
http://localhost:3000/
```

> [!NOTE]
> Fe Kebudayaan uses port `3000` to avoid conflicts with
> Be Content on port `8001` and Be Events on port `8002`.

---

## 🔑 Environment Variables

Configure the following environment variables in your `.env` file.

| Variable | Description |
| :--- | :--- |
| `CONTENT_API_URL` | Base URL of the Be Content backend service |
| `EVENTS_API_URL` | Base URL of the Be Events backend service |

### Local Development Configuration

```env
CONTENT_API_URL=http://localhost:8001
EVENTS_API_URL=http://localhost:8002
```

Use this configuration when the frontend runs directly
on the host machine.

### Docker Configuration — Backend on Host

```env
CONTENT_API_URL=http://host.docker.internal:8001
EVENTS_API_URL=http://host.docker.internal:8002
```

Use this configuration when the frontend runs inside Docker
and accesses backend services through the host machine.

For Docker Engine on Linux, the host gateway may need
to be configured explicitly.

### Docker Configuration — Shared Network

```env
CONTENT_API_URL=http://be-content:8000
EVENTS_API_URL=http://be-events:8000
```

Use this configuration when all services are connected
to the same Docker network and the backend containers
listen internally on port `8000`.

> [!IMPORTANT]
> Do not use `localhost` to access another container
> from inside the frontend container.
> Inside a container, `localhost` refers to that container itself.
>
> Confirm the required API path prefixes in `lib/api.ts`
> and `.env.example` before configuring the API URLs.
>
> Never commit sensitive environment variables
> to a public repository.

---

## 📦 Key Dependencies

| Package | Version |
| :--- | :--- |
| Next.js | `15.5.9` |
| React | `19.1.0` |
| React DOM | `19.1.0` |

All dependencies are available in the `package.json` file.

To inspect installed dependencies:

```bash
npm list --depth=0
```

---

## 🚀 Available Scripts

The following scripts are available for development,
building, testing types, and running the application.

| Script | Command | Description |
| :--- | :--- | :--- |
| Development | `npm run dev` | Start the development server |
| Build | `npm run build` | Build the application for production |
| Start | `npm run start` | Run the production build |
| Type Check | `npm run typecheck` | Validate TypeScript types |

### Development

```bash
npm run dev
```

### Type Checking

```bash
npm run typecheck
```

### Production Build

```bash
npm run build
```

### Start Production Server

```bash
npm run start
```

To explicitly configure the production port:

```bash
npm run start -- --hostname 0.0.0.0 --port 3000
```

---

## 🌐 API Endpoints

The following API route is available in the frontend application.

| Endpoint | Description |
| :--- | :--- |
| `/api/backend-status` | Backend service status endpoint |

### Backend Status Endpoint

```text
http://localhost:3000/api/backend-status
```

Check the endpoint using curl:

```bash
curl -i http://localhost:3000/api/backend-status
```

### Backend Service URLs

| Backend Service | Base URL |
| :--- | :--- |
| Be Content | `http://localhost:8001` |
| Be Events | `http://localhost:8002` |

Backend API requests are configured through environment variables
and the API integration module in `lib/api.ts`.

> [!NOTE]
> Refer to `app/api/backend-status/route.ts` for the supported
> HTTP methods and actual response format.

---

## 📁 Project Structure

```text
fe-kebudayaan/
├── .env.example
├── Dockerfile
├── app/
│   ├── api/
│   │   └── backend-status/
│   │       └── route.ts
│   ├── apple-icon.png
│   ├── favicon.ico
│   ├── globals.css
│   ├── icon.svg
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   └── theme-toggle.tsx
├── compose.yaml
├── lib/
│   └── api.ts
├── next-env.d.ts
├── next.config.mjs
├── package.json
├── public/
│   └── icons/
│       ├── icon-192.png
│       ├── logo-mark.svg
│       ├── program-digital.svg
│       ├── program-ecosystem.svg
│       ├── program-protection.svg
│       └── program-talent.svg
├── sonar-project.properties
└── tsconfig.json
```

### Directory Overview

| Directory / File | Description |
| :--- | :--- |
| `app/` | Next.js App Router pages and application routes |
| `app/api/` | Server-side API routes |
| `app/globals.css` | Global application styles |
| `app/layout.tsx` | Root application layout |
| `app/page.tsx` | Main landing page |
| `components/` | Reusable frontend components |
| `components/theme-toggle.tsx` | Dark and light theme toggle component |
| `lib/api.ts` | Backend API integration module |
| `public/` | Static assets and icons |
| `next.config.mjs` | Next.js configuration |
| `tsconfig.json` | TypeScript configuration |
| `Dockerfile` | Docker image configuration |
| `compose.yaml` | Docker Compose service configuration |
| `sonar-project.properties` | SonarQube project configuration |

---

## 🛠️ Development Setup

### Prerequisites

Before running the application, make sure the following
tools and services are available:

- Node.js compatible with Next.js 15
- npm
- Git
- Docker (for container-based development)
- Docker Compose
- Be Content API
- Be Events API

Use a supported Node.js LTS release for new deployments.

### Install Dependencies

```bash
npm install
```

### Configure Environment

```bash
cp .env.example .env
```

Configure the backend API URLs:

```env
CONTENT_API_URL=http://localhost:8001
EVENTS_API_URL=http://localhost:8002
```

### TypeScript Validation

```bash
npm run typecheck
```

### Run Development Server

```bash
npm run dev -- --hostname 0.0.0.0 --port 3000
```

### Build Application

```bash
npm run build
```

### Run Production Server

```bash
npm run start -- --hostname 0.0.0.0 --port 3000
```

---

## 🔌 Service Port Configuration

The services use different host ports to prevent conflicts
when running simultaneously.

| Service | Host Port | Local Address |
| :--- | :---: | :--- |
| Fe Kebudayaan | `3000` | `http://localhost:3000` |
| Be Content | `8001` | `http://localhost:8001` |
| Be Events | `8002` | `http://localhost:8002` |
| PostgreSQL | `5432` | `localhost:5432` |

### Docker Port Mapping

| Service | Host Port | Container Port | Mapping |
| :--- | :---: | :---: | :---: |
| Fe Kebudayaan | `3000` | `3000` | `3000:3000` |
| Be Content | `8001` | `8000` | `8001:8000` |
| Be Events | `8002` | `8000` | `8002:8000` |

> [!NOTE]
> The frontend communicates with PostgreSQL indirectly
> through the backend API services.
>
> Fe Kebudayaan does not require a direct PostgreSQL connection.
> The backend container ports shown above assume that
> both Django applications listen on port `8000`.

---

## 🐳 Docker Setup

<p align="left">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
</p>

### Using Docker Compose (Recommended)

Clone the repository:

```bash
git clone https://github.com/azzyroboyz/fe-kebudayaan.git
cd fe-kebudayaan
```

Configure environment variables:

```bash
cp .env.example .env
```

If the backend services are accessed through the host,
configure the `.env` file as follows:

```env
CONTENT_API_URL=http://host.docker.internal:8001
EVENTS_API_URL=http://host.docker.internal:8002
```

Make sure the frontend service in `compose.yaml`
uses the following port mapping:

```yaml
ports:
  - "3000:3000"
```

For Docker Engine on Linux, add the following configuration
to the frontend service if needed:

```yaml
extra_hosts:
  - "host.docker.internal:host-gateway"
```

Validate the Docker Compose configuration:

```bash
docker compose config --quiet
```

Build and start the containers:

```bash
docker compose up -d --build
```

Check container status:

```bash
docker compose ps
```

Monitor application logs:

```bash
docker compose logs -f
```

Restart the containers:

```bash
docker compose restart
```

Stop the containers:

```bash
docker compose down
```

### Using Docker CLI

Build the Docker image:

```bash
docker build -t fe-kebudayaan .
```

Run the Docker container:

```bash
docker run -d \
  --name fe-kebudayaan \
  --env-file .env \
  --add-host=host.docker.internal:host-gateway \
  --restart unless-stopped \
  -p 3000:3000 \
  fe-kebudayaan
```

Check the running container:

```bash
docker ps
```

View application logs:

```bash
docker logs -f fe-kebudayaan
```

Restart the container:

```bash
docker restart fe-kebudayaan
```

Stop and remove the container:

```bash
docker stop fe-kebudayaan
docker rm fe-kebudayaan
```

The application will be accessible at:

```text
http://localhost:3000/
```

> [!IMPORTANT]
> Make sure Be Content and Be Events are running
> before accessing frontend features that depend on their APIs.
>
> If the Next.js build fetches backend data during prerendering,
> the backend services must also be reachable during the image build.
> Runtime environment variables alone may not be sufficient.

---

## 🔗 Docker Network Integration

A shared Docker network can be used to enable direct communication
between frontend and backend containers.

### Create a Shared Network

```bash
docker network create kebudayaan-network
```

Run this command only once, if the network does not already exist.

### Connect Running Containers

```bash
docker network connect kebudayaan-network fe-kebudayaan
docker network connect kebudayaan-network be-content
docker network connect kebudayaan-network be-events
```

Make sure the container names match your actual running containers.

### Configure Environment Variables

```env
CONTENT_API_URL=http://be-content:8000
EVENTS_API_URL=http://be-events:8000
```

Recreate the frontend container after updating its environment
variables.

### Persistent Docker Compose Network

For a persistent configuration, add the shared network
to the appropriate service in each `compose.yaml`:

```yaml
services:
  fe-kebudayaan:
    networks:
      - kebudayaan-network

networks:
  kebudayaan-network:
    external: true
```

For the backend repositories, use their actual Compose service
names and preserve any existing database networks.

### Inspect Docker Network

```bash
docker network inspect kebudayaan-network
```

The expected communication flow is:

```mermaid
flowchart LR
    User["Browser"]

    subgraph Docker["kebudayaan-network"]
        FE["fe-kebudayaan:3000"]
        BC["be-content:8000"]
        BE["be-events:8000"]

        FE --> BC
        FE --> BE
    end

    User -->|"localhost:3000"| FE

    style FE fill:#2563eb,color:#ffffff
    style BC fill:#059669,color:#ffffff
    style BE fill:#059669,color:#ffffff
```

> [!NOTE]
> Docker service names can be resolved only by containers
> connected to the same network.
>
> Internal Docker hostnames must be used for server-side requests,
> not directly by the user's browser.

---

## 🔍 Troubleshooting

### Check Frontend Container Status

```bash
docker compose ps
```

### Check Frontend Logs

```bash
docker logs --tail 100 fe-kebudayaan
```

### Check Frontend HTTP Response

```bash
curl -I http://localhost:3000
```

### Check Backend Status Endpoint

```bash
curl -i http://localhost:3000/api/backend-status
```

### Check Environment Variables Inside Container

```bash
docker exec fe-kebudayaan printenv CONTENT_API_URL
docker exec fe-kebudayaan printenv EVENTS_API_URL
```

### Test Backend Connectivity from Frontend Container

```bash
docker exec fe-kebudayaan node -e \
'fetch(process.env.CONTENT_API_URL).then(r => console.log("Content API:", r.status)).catch(console.error)'
```

```bash
docker exec fe-kebudayaan node -e \
'fetch(process.env.EVENTS_API_URL).then(r => console.log("Events API:", r.status)).catch(console.error)'
```

An HTTP response confirms network reachability, but a successful
response from the correct API endpoint is required to verify
application health.

### Common Issues

| Issue | Possible Solution |
| :--- | :--- |
| Port 3000 is already in use | Check running processes and containers |
| Backend connection refused | Verify backend container status and listening port |
| Backend hostname not resolved | Verify Docker network or host gateway |
| API returns 404 | Verify API URL and required endpoint prefix |
| API returns 500 | Inspect backend application logs |
| Environment variables not updated | Recreate the frontend container |
| Build failure | Check dependencies, TypeScript, and build-time API access |
| CORS error | Verify backend CORS configuration for browser-side requests |

Check whether port `3000` is already in use on Linux:

```bash
ss -ltnp | grep ':3000'
```

Recreate containers after configuration changes:

```bash
docker compose up -d --build --force-recreate
```

---

## 🚢 Deployment

### Deploy with Node.js

Install project dependencies:

```bash
npm install
```

Validate TypeScript:

```bash
npm run typecheck
```

Build the production application:

```bash
npm run build
```

Start the production server:

```bash
npm run start -- --hostname 0.0.0.0 --port 3000
```

### Deploy with Docker Compose

Update the repository and rebuild the services:

```bash
git pull origin main
docker compose up -d --build
docker compose ps
```

### Deploy with Docker Image

Build the production image:

```bash
docker build -t fe-kebudayaan:latest .
```

Remove the previous container if it exists:

```bash
docker rm -f fe-kebudayaan
```

Run the updated container using host-based backend connectivity:

```bash
docker run -d \
  --name fe-kebudayaan \
  --env-file .env \
  --add-host=host.docker.internal:host-gateway \
  --restart unless-stopped \
  -p 3000:3000 \
  fe-kebudayaan:latest
```

### Production Checklist

- [ ] Use a supported Node.js LTS release
- [ ] Install project dependencies
- [ ] Configure `CONTENT_API_URL`
- [ ] Configure `EVENTS_API_URL`
- [ ] Verify Be Content service connectivity
- [ ] Verify Be Events service connectivity
- [ ] Verify backend CORS configuration if required
- [ ] Run TypeScript validation
- [ ] Build the production application
- [ ] Ensure port `3000` is available
- [ ] Configure Docker networking
- [ ] Verify backend status endpoint
- [ ] Configure container restart policy
- [ ] Configure reverse proxy and HTTPS
- [ ] Review dependency security updates
- [ ] Configure application logging
- [ ] Configure application monitoring

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://prettygit.com/api/repo-card?type=languages&amp;skin=th-prism&amp;owner=azzyroboyz&amp;repo=fe-kebudayaan&amp;scheme=dark" />
    <img src="https://prettygit.com/api/repo-card?type=languages&amp;skin=th-prism&amp;owner=azzyroboyz&amp;repo=fe-kebudayaan&amp;scheme=light" alt="Repository Languages" width="100%" />
  </picture>
</p>

<p align="center">
  <sub>Frontend Application — Kementerian Kebudayaan</sub>
</p>

<p align="right">
  <sub>Made with <a href="https://prettygit.com">PrettyGit</a></sub>
</p>
