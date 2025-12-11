# Mingle SaaS - Deployment Guide

## Google Cloud VM Deployment with Docker

This guide provides step-by-step instructions for deploying the Mingle application to a Google Cloud VM using Docker.

### Prerequisites

1. Google Cloud Platform account
2. Google Cloud VM instance (Ubuntu 22.04 LTS recommended)
3. Docker and Docker Compose installed on the VM
4. GitHub account with repository access

### Step 1: Set Up Google Cloud VM

```bash
# Create a new VM instance (from Google Cloud Console or gcloud CLI)
gcloud compute instances create mingle-vm \
  --image-family=ubuntu-2204-lts \
  --image-project=ubuntu-os-cloud \
  --machine-type=e2-medium \
  --boot-disk-size=20GB \
  --tags=http-server,https-server \
  --zone=us-central1-a
```

### Step 2: Configure Firewall Rules

```bash
# Allow HTTP traffic
gcloud compute firewall-rules create allow-http \
  --allow tcp:80 \
  --target-tags http-server

# Allow HTTPS traffic
gcloud compute firewall-rules create allow-https \
  --allow tcp:443 \
  --target-tags https-server

# Allow custom port 3000 for Mingle API
gcloud compute firewall-rules create allow-mingle \
  --allow tcp:3000 \
  --target-tags http-server
```

### Step 3: SSH into VM and Install Docker

```bash
# SSH into the VM
gcloud compute ssh mingle-vm --zone=us-central1-a

# Update system packages
sudo apt-get update
sudo apt-get upgrade -y

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Install Docker Compose
sudo apt-get install docker-compose-plugin -y

# Add current user to docker group
sudo usermod -aG docker $USER

# Restart session or run
newgrp docker

# Verify installation
docker --version
docker compose version
```

### Step 4: Clone Repository and Configure Environment

```bash
# Clone the Mingle repository
git clone https://github.com/YOUR_USERNAME/mingle-saas.git
cd mingle-saas

# Create environment file
cat > .env << EOF
DATABASE_URL=mysql://user:password@host:port/database
JWT_SECRET=your_jwt_secret_key_here
OAUTH_SERVER_URL=your_oauth_server_url
VITE_APP_ID=your_app_id
VITE_OAUTH_PORTAL_URL=your_oauth_portal_url
OWNER_OPEN_ID=your_owner_openid
OWNER_NAME=Your Name
EOF

# Secure the environment file
chmod 600 .env
```

### Step 5: Build and Deploy with Docker Compose

```bash
# Build the Docker images
docker compose build

# Start the services
docker compose up -d

# Verify services are running
docker compose ps

# Check logs
docker compose logs -f mingle-app
```

### Step 6: Verify Deployment

```bash
# Get the external IP of your VM
gcloud compute instances describe mingle-vm \
  --zone=us-central1-a \
  --format='get(networkInterfaces[0].accessConfigs[0].natIP)'

# Test the API endpoint
curl http://YOUR_VM_IP:3000/api/trpc/auth.me

# Expected response: User authentication information or null if not authenticated
```

### Step 7: Access the Application

Open your browser and navigate to:
```
http://YOUR_VM_IP:3000
```

The Mingle API will be available at:
```
http://YOUR_VM_IP:3000/api/trpc/
```

### Docker Management Commands

```bash
# Stop all services
docker compose down

# Restart services
docker compose restart

# View logs
docker compose logs -f

# Rebuild and restart
docker compose up -d --build

# Remove all containers and volumes
docker compose down -v
```

### Database Management

The application uses a cloud-hosted MySQL/TiDB database configured via the DATABASE_URL environment variable. Database management should be performed through your cloud provider's console or MySQL client:

```bash
# Connect to MySQL database (if using local MySQL)
mysql -h your-host -u your-user -p your-database

# Or use your cloud provider's database management UI
# Access via your hosting platform's dashboard
```

### Monitoring and Maintenance

```bash
# Check container resource usage
docker stats

# View container details
docker inspect mingle-app

# Check application health
curl http://localhost:3000/

# Monitor logs in real-time
docker compose logs -f --tail=100
```

### Troubleshooting

**Issue: Container fails to start**
```bash
# Check logs for errors
docker compose logs mingle-app

# Verify environment variables
docker compose config

# Restart services
docker compose restart
```

**Issue: Cannot connect to database**
```bash
# Verify database connection string
docker exec mingle-app node -e "console.log(process.env.DATABASE_URL)"

# Test database connectivity
docker exec mingle-app node -e "require('mysql2').createConnection(process.env.DATABASE_URL).connect(err => console.log(err || 'Connected'))"
```

**Issue: Port already in use**
```bash
# Find process using port 3000
sudo lsof -i :3000

# Kill the process
sudo kill -9 <PID>

# Or change port in docker-compose.yml
```

### Security Best Practices

1. **Use strong passwords** for database and JWT secrets
2. **Enable SSL/TLS** for production deployments
3. **Configure firewall rules** to restrict access
4. **Regular backups** of database and application data
5. **Keep Docker images updated** with security patches
6. **Use environment variables** for sensitive configuration
7. **Implement rate limiting** and API security measures

### Production Considerations

- Set up a reverse proxy (Nginx) for SSL termination
- Configure domain name and DNS records
- Implement automated backups
- Set up monitoring and alerting (Prometheus, Grafana)
- Configure log aggregation (ELK stack)
- Implement CI/CD pipeline for automated deployments
- Use managed database service (Cloud SQL, MongoDB Atlas)

### Alternative Deployment: DockerHub

```bash
# Build and tag image
docker build -t your-username/mingle-saas:latest .

# Push to DockerHub
docker push your-username/mingle-saas:latest

# Pull and run on VM
docker pull your-username/mingle-saas:latest
docker run -d -p 3000:3000 --env-file .env your-username/mingle-saas:latest
```

## Support

For issues or questions, please refer to the technical report or contact the development team.
