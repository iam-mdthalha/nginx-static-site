# 🚀 Static Website Deployment – NGINX Project

This project is a complete end-to-end DevOps implementation of a static website deployment.  
It demonstrates how a real static website is deployed, configured, and maintained using NGINX on Ubuntu/EC2 with production-ready practices.

---

## 📌 Project Overview

- Static HTML/CSS/JS website hosted using NGINX  
- Deployed on Ubuntu/EC2 instance  
- Clean and scalable directory structure  
- Production-ready NGINX configuration  
- Optional HTTPS using Certbot (Free SSL)  
- Git-based update workflow  
- Follows Linux filesystem best practices  
- Fully documented deployment process  

---

## 📂 Repository Structure

```
static-site-nginx/
│
├── static-site/               
│     ├── index.html
│     ├── css/
│     ├── js/
│     └── images/
│
├── nginx/
│     └── static-site.conf     # NGINX server block
│
└── README.md
```

---

## ✅ Features Implemented

- NGINX static file hosting  
- Clean separation of static files & configuration  
- Production-grade server block  
- HTTPS support via Certbot  
- Git-based deployment workflow  
- Proper Linux permissions and ownership  
- Easy update and maintenance process  

---

## 🧱 Architecture (High Level)

1. Developer updates static files locally  
2. Code is pushed to GitHub  
3. Repository is cloned/pulled on EC2  
4. Static files copied to `/var/www/static-site/`  
5. NGINX server block deployed to `sites-available`  
6. Configuration enabled via `sites-enabled` symlink  
7. NGINX reloads and serves the website  
8. Optional HTTPS added via Certbot  
9. User accesses the website via browser  

---

## 🗂 Documentation Included

- Repository structure  
- NGINX server block configuration  
- Complete deployment workflow  
- Update and maintenance procedures  
- SSL/HTTPS setup instructions  

---

## 📦 How to Use This Repository

Below are the commands to clone, deploy, configure, update, and secure the project:

### ✅ 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/static-site-nginx.git
cd static-site-nginx
```

### ✅ 2. Install NGINX

```bash
sudo apt update
sudo apt install nginx -y
```

### ✅ 3. Copy Static Files to Web Root

```bash
sudo mkdir -p /var/www/static-site
sudo cp -r static-site/* /var/www/static-site/
```

### ✅ 4. Set Proper Permissions

```bash
sudo chown -R www-data:www-data /var/www/static-site
sudo chmod -R 755 /var/www/static-site
```

### ✅ 5. Deploy the NGINX Configuration

```bash
sudo cp nginx/static-site.conf /etc/nginx/sites-available/static-site
sudo ln -s /etc/nginx/sites-available/static-site /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
```

### ✅ 6. Test & Reload NGINX

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### ✅ Check NGINX Status

```bash
sudo systemctl status nginx
```

### ✅ 7. Access the Website

```bash
# Example: http://<EC2-PUBLIC-IP>
```

Open your browser and navigate to your EC2 instance's public IP address.

### ✅ 8. Example NGINX Server Block (`static-site.conf`)

```nginx
server {
    listen 80;
    server_name <YOUR-EC2-IP>;
    
    root /var/www/static-site;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
    
    # Optional: Enable gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;
}
```

### ✅ 9. Update Website (After Future Changes)

```bash
git pull
sudo cp -r static-site/* /var/www/static-site/
sudo systemctl reload nginx
```

### ✅ 10. Optional: Enable HTTPS (Certbot Free SSL)

```bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d your-domain.com
```

### ✅ Verify SSL Renewal

```bash
sudo certbot renew --dry-run
```

### ✅ 11. Useful NGINX Commands

```bash
# View NGINX error logs
sudo tail -f /var/log/nginx/error.log

# View NGINX access logs
sudo tail -f /var/log/nginx/access.log

# Test configuration without reloading
sudo nginx -t

# Restart NGINX
sudo systemctl restart nginx

# Stop NGINX
sudo systemctl stop nginx

# Start NGINX
sudo systemctl start nginx
```

---

## 🎯 Project Goal

To demonstrate a clean, production-style DevOps workflow using:

- NGINX  
- Ubuntu / EC2  
- Git & GitHub  
- Linux permissions & filesystem best practices  
- SSL/TLS certificates  

Perfect for DevOps portfolios, resumes, and interviews.

---

## 👤 Author

**MOHAMMED THALHA**  
DevOps | AWS | Linux | NGINX | CI/CD

---

## ⭐ Support

If you found this project helpful, please ⭐ the repository!
