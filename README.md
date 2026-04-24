# Assignment: Docker Compose — PostGIS + GeoServer
## Worth: 30 Points

## Overview

So far you have started Docker containers one at a time with long `docker run` commands. **Docker Compose** lets you define an entire multi-container application in a single YAML configuration file and launch everything with one command: `docker compose up`.

This is how real-world GIS stacks are deployed. A `docker-compose.yml` file describes which containers to run, how they connect to each other, which ports to expose, and where to mount data volumes — all in a readable, version-controlled file you can share with teammates.

In this assignment you will configure and run a two-container stack: PostGIS (spatial database) and GeoServer (OGC web map server), using the `docker-compose.yml` file provided in this repository.

## Prerequisites

- Docker Desktop is installed and running
- You have completed Assignments 5-0 and 5-1 (PostGIS setup and data import)
- You know the path to your PostGIS data directory from those assignments (`$DATA_DIR/postgres_data/data`)

## Deliverables

Submit a Pull Request from a branch named `compose` → `master`. Your branch must contain:

| File | Points | Description |
|------|--------|-------------|
| `compose_screenshot.png` | 20 pts | Screenshot of your terminal showing `docker compose up` output with both containers running |
| `docker-compose.yml` | 10 pts | Your edited `docker-compose.yml` with the correct volume paths |

---

## Instructions

### 1. Read the Docker Compose Overview

Read the Docker Compose documentation at:
[docs.docker.com/compose/](https://docs.docker.com/compose/)

Pay attention to the structure of `docker-compose.yml` files, especially the `services`, `volumes`, and `networks` sections.

### 2. Create the gist415 Network

If you haven't already created the Docker network, do so now:

```
docker network create gist415
```

If the network already exists, you will see an error message — that is fine.

### 3. Stop and Remove Existing Containers

You may have PostGIS and GeoServer containers already running from previous assignments. List all containers (including stopped ones):

```
docker container ls -a
```

Stop and remove any containers using the PostGIS or GeoServer images before proceeding:

```
docker stop CONTAINER_ID
docker rm CONTAINER_ID
```

You can also do this from Docker Desktop's GUI if you prefer.

### 4. Edit Your `docker-compose.yml`

Open [docker-compose.yml](docker-compose.yml) in a text editor. You need to **uncomment and update the volume paths** to match your computer.

Find the `postgis` service section. Uncomment the volume line that matches your operating system and update the path:

**Windows example:**
```yaml
volumes:
  - c:/gist415_data/postgres_data/data:/var/lib/postgresql/data
```

**Mac/Linux example:**
```yaml
volumes:
  - /Users/yourname/gist415_data/postgres_data/data:/var/lib/postgresql/data
```

> **Important:** Only change the part before `/postgres_data/data`. The path after that (`/postgres_data/data:/var/lib/postgresql/data`) must remain exactly as written — this is where PostgreSQL expects to find its data files inside the container.

Do the same for the `geoserver` service:

**Windows example:**
```yaml
volumes:
  - c:/gist415_data/geoserver_data/data_dir:/opt/geoserver/data_dir
```

Save your changes.

### 5. Run Docker Compose

From your terminal, navigate to the directory containing `docker-compose.yml` (the same directory as this README):

```
cd path/to/6-0-docker-compose-postgis-geoserver
```

Start the containers:

```
docker compose up
```

> **Note:** Docker Compose v2 uses `docker compose` (with a space), not `docker-compose` (with a hyphen). If you have an older installation that only recognizes `docker-compose`, update Docker Desktop to the latest version.

You will see output from both the PostGIS and GeoServer containers streaming to your terminal. GeoServer takes longer to start — wait until you see a message indicating it is ready before proceeding.

Once running, you can access:
- **GeoServer:** [http://localhost:8280/geoserver/web](http://localhost:8280/geoserver/web) (login: `admin` / `geoserver`)
- **PostGIS:** Connect via PgAdmin to `localhost:25432` (user: `postgres`, password: `postgres`)

**Take a screenshot** of your terminal showing the `docker compose up` output with both containers running. Name it `compose_screenshot.png`.

To shut everything down, press `Ctrl+C` or run `docker compose down` in a separate terminal.

To run the containers in the background (detached mode):

```
docker compose up -d
```

To shut down detached containers:

```
docker compose down
```

---

## Submission

1. Add your edited `docker-compose.yml` and `compose_screenshot.png` to a branch named `compose`
2. Commit: `Add Docker Compose configuration and screenshot`
3. Push and open a Pull Request from `compose` → `master`
4. Do NOT merge — leave the PR open for instructor review

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `docker compose: command not found` | Update Docker Desktop to the latest version. Alternatively, try `docker-compose up` (older syntax) |
| GeoServer never becomes ready | Give it 60–120 seconds. GeoServer is a Java application and takes time to initialize |
| PostGIS data is gone after switching to compose | You must point the volume path to the **same directory** you used in Assignment 5-0. If the path changes, Docker creates a new empty database |
| Volume path not found | Double-check your path syntax. On Windows, use forward slashes (`c:/path/not/c:\path`). Make sure the directory exists |
| Port 8280 already in use | A previous GeoServer container is still running. Use `docker ps` and `docker rm -f CONTAINER_ID` to remove it |
