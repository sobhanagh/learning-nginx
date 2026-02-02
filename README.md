# 🚀 NGINX Learning Project

<div align="center">

![NGINX](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Node.js](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)

[![Learning](https://img.shields.io/badge/Status-Learning-yellow?style=flat-square)](https://github.com/yourusername/yourrepo)
[![MIT License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](https://choosealicense.com/licenses/mit/)

**🎓 A hands-on project for learning NGINX fundamentals**

[Features](#-features) • [Getting Started](#-getting-started) • [What I Learned](#-what-i-learned) • [Usage](#-usage)

</div>

---

## 📖 About This Project

This repository documents my journey learning **NGINX** - one of the most powerful web servers and reverse proxies. Through this project, I've explored NGINX's capabilities in load balancing, reverse proxying, and serving static content.

> **Note:** This is a learning project created to understand NGINX concepts and best practices.

## ✨ Features

- 🔄 **Load Balancing** - Distributing traffic using least connections algorithm
- 🌐 **Reverse Proxy** - NGINX acting as a reverse proxy for backend services
- 🔒 **SSL/HTTPS** - Secure connections with self-signed certificates
- 🔁 **HTTP to HTTPS Redirect** - Automatic redirection from HTTP to HTTPS
- 🐳 **Docker Integration** - Fully containerized application stack
- ⚡ **Express Backend** - Multiple Node.js/Express app instances
- 📊 **Request Distribution** - See how NGINX distributes requests in real-time

## 🏗️ Architecture

```
┌──────────────┐
│   NGINX      │  (Port 443 HTTPS / 8080 → Redirect)
│ Load Balancer│
│ (Least Conn) │
└──────┬───────┘
       │
   ┌───┴────┬─────────┬─────────┐
   │        │         │         │
┌──▼──┐ ┌──▼──┐ ┌────▼───┐ ┌───▼────┐
│App1 │ │App2 │ │  App3  │ │Static  │
│:3001│ │:3002│ │ :3003  │ │Content │
└─────┘ └─────┘ └────────┘ └────────┘
```

## 🛠️ Tech Stack

- **NGINX** - Web server & reverse proxy
- **Node.js** - JavaScript runtime
- **Express** - Web framework
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration

## 🚀 Getting Started

### Prerequisites

- Docker & Docker Compose installed
- Basic understanding of containers

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/nginx-learning.git
   cd nginx-learning
   ```

2. **Start the containers**
   ```bash
   docker-compose up -d
   ```

3. **Access the application**
   - Open your browser and navigate to `https://localhost` (or `http://localhost:8080` which redirects to HTTPS)
   - Accept the self-signed certificate warning
   - Refresh the page multiple times to see load balancing in action!

4. **View logs**
   ```bash
   docker-compose logs -f
   ```

## 📚 What I Learned

Through this project, I gained hands-on experience with:

- ✅ Configuring NGINX as a reverse proxy
- ✅ Setting up **least connections** load balancing algorithm
- ✅ Implementing SSL/HTTPS with self-signed certificates
- ✅ Configuring HTTP to HTTPS redirects
- ✅ Managing upstream servers
- ✅ Serving static files with NGINX
- ✅ Docker networking and service communication
- ✅ Multi-container application orchestration
- ✅ Environment variables in Docker Compose

## 📁 Project Structure

```
.
├── docker-compose.yaml    # Multi-container configuration
├── Dockerfile            # Node.js app container definition
├── nginx.conf           # NGINX configuration file
├── server.js            # Express application
├── index.html           # Frontend HTML
├── package.json         # Node.js dependencies
└── images/              # Static assets
```

## 🎯 Usage

Once the containers are running:

1. **Test Load Balancing:**
   - Visit `http://localhost` and refresh multiple times
   - Check the logs to see which app instance handled each request

2. **Stop the services:**
   ```bash
   docker-compose down
   ```

3. **Rebuild after changes:**
   ```bash
   docker-compose up --build
   ```

## 🔧 Configuration Highlights

The NGINX configuration includes:
- **Least connections** load balancing algorithm
- SSL/HTTPS on port 443 with self-signed certificates
- HTTP to HTTPS redirect (port 8080 → 443)
- Upstream server definitions for Node.js cluster
- Reverse proxy with proper headers (`Host`, `X-Real-IP`)
- Static file serving

## 📝 Notes

This is a **learning project** created to understand NGINX fundamentals. Feel free to fork, experiment, and learn from it!

