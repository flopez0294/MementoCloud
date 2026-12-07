# MementoCloud

**Your moments. Forever.**

MementoCloud is a private event photo and video sharing platform that makes it easy to collect memories in one place. Hosts can create event albums and share them with guests through a link or QR code, allowing everyone to contribute photos and videos without needing to create an account.

**Live Link:** [https://mementocloud.app](https://mementocloud.app)

## Features

- **Private event albums** — Create and manage event-specific galleries.
- **Easy guest access** — Share an event through a link or QR code.
- **Password-protected access** — Require guests to verify an event password before accessing their gallery.
- **Image and video uploads** — Allow guests to contribute media to shared events.
- **Cloud object storage** — Store media using Cloudflare R2 and S3-compatible storage.
- **Presigned uploads** — Upload media directly to object storage using time-limited URLs.
- **Event management** — Manage event details, uploaded media, and storage usage.
- **Bulk downloads** — Download event media for convenient access to collected memories.
- **Automated reminders and cleanup** — Schedule event reminders and manage event expiration and associated media.

## Tech Stack

| Component | Technologies |
|---|---|
| Frontend | Next.js, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI |
| Database | SQLite (local development), PostgreSQL 17 (production) |
| ORM | SQLAlchemy |
| Authentication | FastAPI Users, JWT |
| Object Storage | Cloudflare R2, S3-compatible APIs |
| Deployment | Docker, Docker Compose |
| Reverse Proxy | Nginx |
| CI/CD | GitHub Actions, Python Semantic Release, GitHub Container Registry |
| Infrastructure | Self-hosted homelab, Tailscale, Cloudflare Tunnel |

## Architecture

MementoCloud separates the frontend, API, database, scheduled tasks, and media storage into distinct components.

```text
                    Users
                      |
              Cloudflare Tunnel
                      |
                    Nginx
                   /     \
                  /       \
           Next.js       FastAPI
          Frontend        Backend
                             |
                   +---------+---------+
                   |         |         |
               Database  Object    Scheduler
                         Storage
```

- **Frontend:** Provides the event creation, management, and gallery interfaces.
- **Backend:** Handles authentication, event access, media metadata, uploads, and application logic.
- **Database:** Stores user accounts, events, and media metadata. SQLite is used locally, while PostgreSQL 17 is used in production.
- **Object storage:** Stores uploaded image and video files separately from the relational database.
- **Scheduler:** Runs scheduled tasks independently of the API service.
- **Nginx:** Routes incoming requests to the appropriate application service.
- **Cloudflare Tunnel:** Provides public access to the application without directly exposing the application host to the internet.

## Authentication and Media Access

MementoCloud supports separate access flows for event hosts and guests.

- **Host authentication:** Hosts authenticate and manage their events.
- **Guest access:** Guests use a shared event link or QR code and verify the event password.
- **JWT sessions:** Guest sessions use JWT-based authentication.
- **Presigned uploads:** Time-limited upload URLs allow media to be uploaded directly to object storage instead of routing file contents through the API.
- **Access control:** Event access and media operations are subject to the application's authorization rules.

## Deployment and CI/CD

MementoCloud is deployed on a self-hosted homelab using Docker Compose.

The GitHub Actions release workflow automates versioning, image publishing, and deployment.

1. **Trigger:** A push to `main` or a manual workflow dispatch starts the release workflow.
2. **Versioning:** Python Semantic Release determines the next version using the commit history and release configuration.
3. **Release:** When a new release is created, the workflow publishes a GitHub Release.
4. **Image publishing:** Docker images for the backend and frontend are built and published to GitHub Container Registry (GHCR).
5. **Deployment:** The workflow connects to the production host over SSH.
6. **Service updates:** Docker Compose pulls the released images and recreates services as needed.

The production deployment includes separate backend, frontend, scheduler, PostgreSQL, and Nginx services.

Nginx routes incoming requests to the frontend and backend, while internal services communicate over the Docker network. Cloudflare Tunnel provides public access to the application.

## Local Development

### Prerequisites

- Python
- Node.js and npm
- Git
- An S3-compatible object-storage service, such as Cloudflare R2 or a local development instance

Docker is optional for running the application itself locally, but may be useful for running supporting services.

### Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/flopez0294/MementoCloud.git
   cd MementoCloud
   ```

2. Configure the backend environment variables, including the database URL, authentication settings, and object-storage configuration. Keep credentials in local environment files and never commit secrets.

3. Configure SQLite as the local development database using the database URL expected by the backend.

4. Install the backend dependencies and start the FastAPI application using the instructions and configuration in the `backend/` directory.

5. Install the frontend dependencies and start the Next.js development server using the instructions in the `frontend/` directory.

6. Open the frontend's local development URL and verify that it can communicate with the backend.

### Database Configuration

MementoCloud uses different databases for local development and production.

| Environment | Database |
|---|---|
| Local development | SQLite |
| Production | PostgreSQL 17 |

SQLite simplifies local development by eliminating the need to run a separate database server. Production uses PostgreSQL for persistent application data.

Configure the database connection URL according to the environment and the backend's existing configuration.

### Object Storage

Media files are stored separately from database records using S3-compatible object storage.

Configure the required storage endpoint, bucket, credentials, and other settings expected by the backend. For local development, use a compatible storage service or a development bucket in Cloudflare R2.

Keep storage credentials private and avoid committing them to version control.

## Project Goals

MementoCloud aims to simplify collecting and preserving event memories by combining a straightforward guest experience with access controls, dedicated media storage, and automated deployment.

The project demonstrates practical experience with:

- Full-stack application development
- REST API design with FastAPI
- Authentication and authorization
- Relational database design and ORM integration
- S3-compatible object storage and presigned uploads
- Docker containerization and service orchestration
- Automated releases and CI/CD pipelines
- Self-hosted infrastructure and reverse proxy configuration
