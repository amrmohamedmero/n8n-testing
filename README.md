# N8N Docker Setup

This project contains a complete Docker setup for running n8n with nginx reverse proxy and PostgreSQL database.

## Services

- **n8n**: Workflow automation platform
- **nginx**: Reverse proxy server for internet access
- **postgresql**: Database for persistent data storage

## Quick Start

1. Navigate to the project directory:
   ```bash
   cd /Users/amr/CascadeProjects/n8n-testing
   ```

2. Start all services:
   ```bash
   docker-compose up -d
   ```

3. Access n8n through your browser:
   - **URL**: http://localhost:8080
   - **Port**: 8080
   - **Username**: admin
   - **Password**: admin_password_2024

## Configuration

All configuration is managed through the `.env` file:

### Database Settings
- Database: `n8n_db`
- User: `n8n_user`
- Password: `n8n_secure_password_2024`

### N8N Settings
- Basic Auth: Enabled
- Username: `admin`
- Password: `admin_password_2024`
- Internal Port: 5678
- External Access: Through nginx on port 8080

### Nginx Settings
- External Port: 8080
- Proxy to n8n container on port 5678

## Commands

### Start services
```bash
docker-compose up -d
```

### Stop services
```bash
docker-compose down
```

### View logs
```bash
docker-compose logs -f
```

### Restart services
```bash
docker-compose restart
```

### Update services
```bash
docker-compose pull
docker-compose up -d
```

## Data Persistence

- **PostgreSQL data**: Stored in Docker volume `postgres_data`
- **N8N data**: Stored in Docker volume `n8n_data`

Data will persist across container restarts and updates.

## Security Notes

- Change default passwords in `.env` file before production use
- Consider using HTTPS in production environments
- Restrict network access as needed for your security requirements

## Troubleshooting

1. **Port conflicts**: If port 8080 is in use, change `NGINX_PORT` in `.env`
2. **Database connection issues**: Check PostgreSQL container logs
3. **N8N not accessible**: Verify nginx configuration and container status

## Access Information

- **N8N Web Interface**: http://localhost:8080
- **Default Login**: admin / admin_password_2024
- **Database**: PostgreSQL running internally (not exposed externally)
- **Nginx**: Provides internet access to n8n on port 8080
# n8n-testing
