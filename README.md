# Pi-hole Security & Monitoring Stack

A containerized home network security and monitoring stack. This setup deploys Pi-hole for network-wide ad blocking and local DNS management, alongside Prometheus and Grafana for detailed metrics, data visualization, and traffic monitoring.

## Repository Structure

*   `docker-compose.yml`: The main configuration file defining the services, networks, and volumes required to run Pi-hole, Prometheus, and Grafana via Docker.
*   `prometheus.yml`: The configuration file directing Prometheus on how to scrape and collect metrics from your Pi-hole instance.
*   `grafana/dashboard.json`: A pre-configured Grafana dashboard template designed specifically to ingest Prometheus data and visualize your network queries and ad-blocking statistics.
*   `.gitignore`: Specifies local or sensitive files (like database mounts, OS artifacts, or `.env` files) that should not be tracked by version control.

## Prerequisites

Before starting, ensure your host machine has the following installed:
*   [Docker](https://docs.docker.com/get-docker/)
*   [Docker Compose](https://docs.docker.com/compose/install/)

## Setup & Deployment

1.  **Navigate to the project directory:**
    ```bash
    cd pihole_setup-84db09a7591c40d677ad7359351c7741b93d311e
    ```

2.  **Verify Configuration:**
    Open `docker-compose.yml` in your preferred text editor. Ensure that:
    *   Port mappings do not conflict with existing services on your network (especially port `53` for DNS and port `80` for the web interface).
    *   Environment variables, such as `WEBPASSWORD` (your Pi-hole admin password) and `TZ` (your timezone), are set correctly.

3.  **Start the Container Stack:**
    Deploy the services in detached mode so they run in the background:
    ```bash
    docker-compose up -d
    ```

4.  **Access the Web Interfaces:**
    Open your web browser and navigate to the following local addresses (replace `localhost` with your host machine's IP address if accessing remotely):
    *   **Pi-hole Admin Console:** `http://localhost/admin`
    *   **Prometheus:** `http://localhost:9090`
    *   **Grafana:** `http://localhost:3000`

5.  **Configure Grafana Dashboard:**
    *   Log into Grafana (the default credentials are typically `admin` / `admin`).
    *   Add Prometheus as a Data Source (URL: `http://prometheus:9090`).
    *   Navigate to **Dashboards > Import**.
    *   Upload the `grafana/dashboard.json` file provided in this repository to instantly load your visual metrics.

## Operations & Maintenance

**Stop all services:**
```bash
docker-compose down
