# Installation
Installation of DitDashDot is pretty simple and is done through Docker Compose.  

## Prerequisites

- [Docker](https://www.docker.com/) installed on your host machine
- [Docker Compose](https://docs.docker.com/compose/) v2 or higher

## Installation Procedue

1. Create a new directory for your dashboard:
   ```bash
   mkdir ditdashdot
   cd ditdashdot
   ```

2. Create a `docker-compose.yml` file:
   ```bash
   curl -O https://raw.githubusercontent.com/SluberskiHomeLab/ditdashdot/main/docker-compose.yml
   ```

3. Start the services:
   ```bash
   docker compose up -d
   ```

This will start three services:
- Frontend Dashboard (accessible at http://localhost:80)
- Backend API Server
- PostgreSQL Database

### Development Installation
Submit an issue here on the repository to request a branch with the up to date dockerfiles.  I do not keep them in this Gitlab unless in Staging.