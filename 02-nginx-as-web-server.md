# 🌐 NGINX as a Web Server

## 🚀 Goal
Get comfortable using NGINX to deliver static assets—HTML, CSS, JavaScript, images—quickly and reliably. This is a core skill for DevOps and cloud engineers.

---

## 🧠 What is a Web Server?
A web server responds to HTTP requests by returning files (e.g., `.html`, `.css`, `.js`, `.png`). When someone visits your site, the server maps the URL to content on disk and sends it back to the browser.

**NGINX** is a popular choice because it’s fast, efficient, and easy to configure for static content.

---

## 📁 Default Paths on Linux

| Directory | What it’s for |
|-----------|----------------|
| `/var/www/html` | Common location for static site files |
| `/etc/nginx/sites-available/default` | Example server block that points to the web root |

> Tip: Not all distros ship `sites-available`/`sites-enabled`. If you don’t have them, use `http` → `server` blocks inside `/etc/nginx/nginx.conf` or drop-in files under `/etc/nginx/conf.d/`.

---

## 📝 A Minimal `server` Block

```nginx
server {
    listen 80;
    server_name localhost;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Key ideas
- **listen 80** → Accepts HTTP traffic on port 80.
- **server_name** → Hostname(s) this block will answer for.
- **root** → Directory NGINX uses to locate files.
- **index** → Default file served when a directory is requested.
- **location /** → How NGINX matches and returns paths under `/`.

---

## 🧪 Quick Demo: Static Site with NGINX

### 🔧 Option 1 — Native install on Linux

1) Create a simple page:
```bash
echo "<h1>Welcome from NGINX!</h1>" | sudo tee /var/www/html/index.html
```

2) Validate config and reload:
```bash
sudo nginx -t && sudo systemctl reload nginx
```

3) Open your browser:
```
http://localhost
```

> If you’re on a remote server, use its public IP instead of `localhost`.

---

### 🐳 Option 2 — Serve HTML via Docker

1) Make a project folder and an `index.html`:
```bash
mkdir nginx-static && cd nginx-static
printf "<!doctype html>\n<html><body><h1>Hello from NGINX in Docker!</h1></body></html>\n" > index.html
```

2) Run NGINX with a read-only bind mount:
```bash
docker run --name web-nginx -v "$PWD":/usr/share/nginx/html:ro -p 8080:80 -d nginx
```

3) Browse:
```
http://localhost:8080
```

4) Stop & remove when done:
```bash
docker rm -f web-nginx
```

---

## 🔄 `root` vs `alias`

These directives change how URLs map to files on disk—especially inside `location` blocks.

### Using `root`
```nginx
location /static/ {
    root /data/www;
}
# Request: /static/img.png → Filesystem: /data/www/static/img.png
```

### Using `alias`
```nginx
location /static/ {
    alias /data/www/;
}
# Request: /static/img.png → Filesystem: /data/www/img.png
```

**Guideline:** Use `alias` when the URI prefix should be replaced; use `root` when the prefix is part of the filesystem path.

---

## ⚙️ Useful Settings for Static Sites

### Enable gzip compression
```nginx
gzip on;
gzip_types text/plain text/css application/javascript application/json image/svg+xml;
gzip_min_length 1024;
```

### Serve files efficiently
```nginx
sendfile on;

# Optional: directory listing (useful for file shares)
autoindex off;  # set to 'on' only if you intend to list directories
```

### Basic caching hints
```nginx
location ~* \.(css|js|png|jpg|jpeg|gif|svg)$ {
    expires 7d;
    add_header Cache-Control "public, max-age=604800";
}
```

> Adjust cache lifetimes based on how frequently you deploy updates.

---

## 🔐 Permissions & SELinux
- Files under the web root should be **readable** by the NGINX worker (often user `www-data` or `nginx`).
- Fix ownership/permissions carefully:
```bash
sudo chown -R www-data:www-data /var/www/html
sudo find /var/www/html -type f -exec chmod 0644 {} \;
sudo find /var/www/html -type d -exec chmod 0755 {} \;
```
- On SELinux-enabled systems (RHEL/CentOS/Fedora), label content for HTTP:
```bash
sudo chcon -Rt httpd_sys_content_t /var/www/html
```

---

## 📜 Logs & Validation
- Check configuration syntax:
```bash
sudo nginx -t
```
- View logs (paths may vary by distro):
```bash
sudo tail -f /var/log/nginx/access.log /var/log/nginx/error.log
```

---

## 🧯 Common Issues & Fixes

| Problem | How to fix |
|---------|------------|
| **403 Forbidden** | Validate file permissions/ownership; confirm SELinux labels on RHEL/CentOS |
| **404 Not Found** | Double-check `root`/`alias` mapping and filenames |
| **Config changes not applied** | Run `sudo nginx -t` then `sudo systemctl reload nginx` |
| **Port 80 already taken** | Identify the process: `sudo lsof -i :80`; stop/disable conflicting service |
| **Firewall blocking** | Open ports (examples): `sudo ufw allow 80` or `sudo firewall-cmd --permanent --add-service=http && sudo firewall-cmd --reload` |

---

## ✅ Recap
- NGINX serves static files blazingly fast with a small footprint.
- `root` vs `alias` determines how URLs map to disk.
- Docker volumes make it easy to ship content without touching host paths.
- Always validate config and watch logs when troubleshooting.

---
