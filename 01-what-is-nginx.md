# 📘 Introduction to NGINX

## ✅ Overview
**NGINX** is a fast, lightweight, and open-source web server widely used in modern infrastructure. It can act as:
- **Web Server**
- **Reverse Proxy**
- **Load Balancer**
- **HTTP Cache**
- **Mail Proxy**

Its event-driven architecture ensures high performance and low resource usage, making it ideal for cloud-native and DevOps environments.

---

## 🔍 Why Use NGINX?
- Handles thousands of concurrent connections efficiently.
- Minimal memory footprint compared to traditional servers.
- Seamless integration with **Docker**, **Kubernetes**, and CI/CD pipelines.
- Built-in support for **SSL/TLS**, caching, and traffic control.

---

## 📊 NGINX vs Apache
| Feature         | NGINX (Modern)                | Apache (Traditional)         |
|-----------------|--------------------------------|--------------------------------|
| Architecture    | Event-driven, async           | Process/thread-based          |
| Performance     | Excellent under heavy load    | Slower with many connections  |
| Memory Usage    | Low                           | Higher                        |
| Static Content  | Extremely fast                | Good                          |
| Config Style    | Simple, declarative           | Flexible but complex          |

💡 **Tip:** NGINX is preferred for microservices, containerized apps, and high-traffic APIs.

---

## 🧰 Common Use Cases
- **Serve static apps** (React, Angular, Vue)
- **Reverse proxy** for backend services (Node.js, Python, Java)
- **Load balancing** across multiple servers
- **SSL termination** for secure traffic
- **Caching** to reduce backend load
- **Ingress controller** in Kubernetes clusters
- **Rate limiting & security** for APIs

---

## 🛠️ Installation
### Ubuntu/Debian
```bash
sudo apt update && sudo apt install nginx -y
```

### RHEL/CentOS
```bash
sudo yum install epel-release -y
sudo yum install nginx -y
```

### Docker (Recommended)
```bash
docker run --name nginx -p 8080:80 -d nginx
```
Access: `http://localhost:8080`

---

## 📂 Key File Locations
| Path                              | Description                          |
|----------------------------------|--------------------------------------|
| `/etc/nginx/nginx.conf`          | Main configuration file             |
| `/etc/nginx/sites-available/`    | Virtual host configs                |
| `/etc/nginx/sites-enabled/`      | Active site configs                 |
| `/var/www/html`                  | Default web root                    |
| `/var/log/nginx/`                | Access & error logs                 |

---

## 🧪 Quick Demo with Docker
```bash
docker run --name nginx-demo -p 8080:80 -d nginx
docker logs nginx-demo
docker stop nginx-demo && docker rm nginx-demo
```

---

## 🔒 Security Best Practices
- Enable **HTTPS** with SSL certificates.
- Use **rate limiting** to prevent abuse.
- Configure **firewall rules** for allowed IPs.
- Regularly update NGINX to patch vulnerabilities.

---

## 🎯 Summary
- NGINX = High-performance, versatile web server.
- Perfect for **DevOps**, **microservices**, and **cloud-native apps**.
- Easy to deploy via **Linux packages** or **Docker**.
- Supports modular configs for automation and scalability.

---
