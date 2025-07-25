# Ubuntu Installation Guide - Minecraft Server Manager

> **Complete guide to install and deploy the Minecraft Server Manager with Web Console on Ubuntu**

## 📋 **Prerequisites**

### **System Requirements**
- Ubuntu 20.04 LTS or newer (22.04 LTS recommended)
- Minimum 4GB RAM (8GB+ recommended for Minecraft server)
- 20GB+ free disk space
- Internet connection
- Sudo/root access

### **Hardware Recommendations**
- **Small Server (1-5 players)**: 4GB RAM, 2 CPU cores
- **Medium Server (5-10 players)**: 8GB RAM, 4 CPU cores  
- **Large Server (10+ players)**: 16GB+ RAM, 6+ CPU cores

---

## 🔧 **Step 1: System Preparation**

### **1.1 Update System**
```bash
# Update package lists
sudo apt update

# Upgrade all packages
sudo apt upgrade -y

# Install essential tools
sudo apt install -y curl wget git unzip software-properties-common
```

### **1.2 Create Dedicated User (Recommended)**
```bash
# Create minecraft user
sudo adduser minecraft

# Add to sudo group
sudo usermod -aG sudo minecraft

# Switch to minecraft user
sudo su - minecraft
```

---

## 🐳 **Step 2: Install Docker**

### **2.1 Install Docker Engine**
```bash
# Remove old Docker versions (if any)
sudo apt-get remove docker docker-engine docker.io containerd runc

# Add Docker's official GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Add Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Update package lists
sudo apt-get update

# Install Docker
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### **2.2 Configure Docker**
```bash
# Add current user to docker group
sudo usermod -aG docker $USER

# Start Docker service
sudo systemctl start docker

# Enable Docker to start on boot
sudo systemctl enable docker

# Log out and back in for group changes to take effect
# Or run: newgrp docker

# Test Docker installation
docker --version
docker compose version
```

### **2.3 Verify Docker Installation**
```bash
# Test Docker with hello-world
docker run hello-world

# If successful, you should see "Hello from Docker!" message
```

---

## 📦 **Step 3: Download Minecraft Server Manager**

### **3.1 Choose Installation Method**

#### **Option A: Download Release Package** (Recommended)
```bash
# Create installation directory
mkdir -p ~/minecraft-deployments
cd ~/minecraft-deployments

# Download latest release (replace VERSION with latest)
wget https://github.com/YOUR_USERNAME/minecraft-server-manager/releases/download/v2.0.0/minecraft-server-manager-20241201-120000.tar.gz

# Extract package
tar -xzf minecraft-server-manager-*.tar.gz
cd minecraft-server-manager-*/deployment
```

#### **Option B: Clone from Git Repository**
```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/minecraft-server-manager.git
cd minecraft-server-manager

# Make scripts executable
chmod +x deployment/mc-deploy-wizard.sh
chmod +x scripts/build-and-deploy.sh

# Go to deployment directory
cd deployment
```

#### **Option C: Manual File Setup**
```bash
# Create project structure
mkdir -p ~/minecraft-server-manager/deployment/templates/web-console/{src,views,docker,public/css}
cd ~/minecraft-server-manager/deployment

# Download the deployment script
wget https://raw.githubusercontent.com/YOUR_USERNAME/minecraft-server-manager/main/deployment/mc-deploy-wizard.sh

# Make it executable
chmod +x mc-deploy-wizard.sh

# Create web console template files (copy your developed files here)
# You'll need to copy:
# - templates/web-console/src/app.js
# - templates/web-console/views/login.ejs
# - templates/web-console/views/console.ejs
# - templates/web-console/docker/Dockerfile
# - templates/web-console/package.json
```

---

## 🚀 **Step 4: Deploy Your First Server**

### **4.1 Run the Deployment Wizard**
```bash
# Navigate to deployment directory
cd ~/minecraft-server-manager/deployment
# OR
cd ~/minecraft-deployments/minecraft-server-manager-*/deployment

# Run the deployment wizard
./mc-deploy-wizard.sh
```

### **4.2 Follow Interactive Setup**
The wizard will prompt you for:

```
Enter a name for your server [mc_server]: my_awesome_server
Enter the Minecraft version [1.21.1]: 
Select the server type: fabric
How much memory in GB to allocate (4-32) [4]: 8
Enter the Java Edition port [25565]: 
Enable Geyser for Bedrock cross-play? (y/n) [no]: n
Enter desired seed (leave blank for random): 
Enable automatic backups? (y/n) [no]: y
Enable remote access with Tailscale? (y/n) [no]: n
Enable Web Management Console? (y/n) [yes]: y
Enter the Web Console port [3000]: 3000
Admin username: admin
Admin password: ********
```

### **4.3 Verify Installation**
After deployment completes, you should see:
```
=== Connection Information ===
Your services are available at:
  Java Edition: your-server-ip:25565
  Web Console: http://your-server-ip:3000
    Username: admin
    Password: [your-configured-password]
```

---

## 🔍 **Step 5: Verify Everything is Working**

### **5.1 Check Docker Containers**
```bash
# List running containers
docker ps

# You should see containers like:
# - my_awesome_server (Minecraft server)
# - my_awesome_server-web-console (Web console)
```

### **5.2 Check Server Logs**
```bash
# Check Minecraft server logs
docker logs my_awesome_server

# Check web console logs
docker logs my_awesome_server-web-console
```

### **5.3 Test Web Console**
1. Open browser and go to `http://your-server-ip:3000`
2. Login with your configured credentials
3. Verify you can see server logs in real-time
4. Test start/stop/restart buttons

### **5.4 Test Minecraft Connection**
1. Open Minecraft client
2. Add server: `your-server-ip:25565`
3. Connect and verify you can join

---

## 🛠️ **Step 6: Post-Installation Setup**

### **6.1 Configure Firewall (if enabled)**
```bash
# Allow Minecraft port
sudo ufw allow 25565/tcp

# Allow web console port
sudo ufw allow 3000/tcp

# If using Geyser for Bedrock
sudo ufw allow 19132/udp

# Check firewall status
sudo ufw status
```

### **6.2 Set Up Automatic Startup**
```bash
# Docker should auto-start containers, but verify:
cd ~/minecraft_servers/my_awesome_server

# Check docker-compose configuration
cat docker-compose.yml | grep restart
# Should show: restart: unless-stopped
```

### **6.3 Configure Backups (if enabled)**
```bash
# Check backup script location
ls -la ~/scripts/my_awesome_server/backup.sh

# Test backup manually
~/scripts/my_awesome_server/backup.sh

# Add to crontab for automation
crontab -e

# Add this line for daily backups at 3 AM:
0 3 * * * /home/minecraft/scripts/my_awesome_server/backup.sh >> /home/minecraft/scripts/my_awesome_server/backup.log 2>&1
```

---

## 📂 **File Structure After Installation**

```
/home/minecraft/
├── minecraft_servers/
│   └── my_awesome_server/
│       ├── docker-compose.yml
│       ├── .env
│       ├── web-console/
│       │   ├── src/app.js
│       │   ├── views/
│       │   ├── docker/
│       │   └── package.json
│       ├── world/                    # Minecraft world data
│       ├── config/                   # Server configuration
│       └── minecraft_setup.log
├── scripts/
│   └── my_awesome_server/
│       ├── backup.sh
│       └── backup.log
└── minecraft_backups/
    └── my_awesome_server/
```

---

## 🔧 **Troubleshooting**

### **Common Issues**

#### **Docker Permission Denied**
```bash
# If you get permission errors with Docker:
sudo usermod -aG docker $USER
newgrp docker
# Or logout and login again
```

#### **Port Already in Use**
```bash
# Check what's using the port
sudo netstat -tulpn | grep :25565

# Kill process if needed
sudo kill <PID>
```

#### **Web Console Won't Start**
```bash
# Check if template files exist
ls -la ~/minecraft-server-manager/deployment/templates/web-console/

# Check container logs
docker logs my_awesome_server-web-console

# Common issue: Missing template files
```

#### **Server Won't Start**
```bash
# Check server logs
docker logs my_awesome_server

# Check available memory
free -h

# Check disk space
df -h
```

### **Getting Help**

#### **Check Container Status**
```bash
# See all containers
docker ps -a

# Check specific container logs
docker logs <container_name>

# Enter container for debugging
docker exec -it <container_name> /bin/bash
```

#### **System Resources**
```bash
# Check memory usage
free -h

# Check CPU usage
top

# Check disk usage
df -h

# Check Docker system info
docker system df
```

---

## 🎮 **Step 7: Your First Server is Ready!**

### **What You Can Do Now:**
- ✅ **Connect to your Minecraft server** at `your-ip:25565`
- ✅ **Manage your server** via web console at `http://your-ip:3000`
- ✅ **View real-time logs** in the web interface
- ✅ **Start/stop/restart** your server with buttons
- ✅ **Execute commands** through the web interface
- ✅ **Monitor server status** and player activity

### **Next Steps:**
1. **Invite friends** to your server
2. **Configure server settings** via server.properties
3. **Set up regular backups** (if not already enabled)
4. **Explore the roadmap** for additional features
5. **Start developing** new features for the web console!

---

## 📚 **Additional Resources**

- **Server Management**: `/minecraft_servers/[server-name]/`
- **Logs**: `docker logs [container-name]`
- **Backups**: `~/minecraft_backups/[server-name]/`
- **Configuration**: Edit `docker-compose.yml` and restart
- **Updates**: Pull new images with `docker compose pull`

---

**🎉 Congratulations! Your Minecraft Server Manager is now running!**

*For feature development and contributing to the project, check out the [[Development Roadmap](https://github.com/ulen7/mc_servermanager/wiki/Roadmap)](./ROADMAP.md).*