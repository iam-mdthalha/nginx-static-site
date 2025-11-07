```markdown
# 🚀 Static Website Deployment – NGINX Project

This project follows the same clean, modern, production-style format as your **Reddit Clone – DevOps Project**, but adapted for a fully static website hosted using **NGINX on Ubuntu/EC2**.

It demonstrates how a real static website is deployed, structured, configured, and maintained in a DevOps workflow.

---

## 📌 Project Overview

- Static HTML/CSS/JS website
- Hosted using NGINX on Ubuntu/EC2
- Clean and scalable directory structure
- Production-ready NGINX configuration
- Easy deployment & update workflow
- Optional HTTPS using Certbot (Free SSL)
- Documented end-to-end setup

---

```

```

## 📂 Repository Structure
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

* NGINX static hosting
* Clean separation of static files & config
* Production-grade server block
* HTTPS support
* Git-based update workflow
* Follows Linux filesystem best practices

---

## 🧱 Architecture (High Level)

1. Developer updates static files locally
2. Code is pushed to GitHub
3. Repository is cloned/pulled on EC2
4. Static files copied into `/var/www/static-site/`
5. NGINX server block deployed to `sites-available`
6. Enabled using `sites-enabled`
7. NGINX reloads and serves the website
8. Optional HTTPS added via Certbot

---

## 🗂 Documentation Included

* Folder structure
* NGINX server block
* Deployment workflow
* Update & maintenance process
* SSL setup

---

## 📦 How to Use This Repository

### ✅ 1. Clone the Repository

```
git clone https://github.com/<your-username>/static-site-nginx.git
cd static-site-nginx
```

### ✅ Change Ownership (Important)

```
sudo chown -R www-data:www-data static-site/
```

---

### ✅ 2. Install NGINX

```bash
sudo apt update
sudo apt install nginx -y
```

---

### ✅ 3. Copy Static Files to Web Root

```bash
sudo mkdir -p /var/www/static-site
sudo cp -r static-site/* /var/www/static-site/
```

---

### ✅ 4. Deploy the NGINX Configuration

```bash
sudo cp nginx/static-site.conf /etc/nginx/sites-available/static-site
sudo ln -s /etc/nginx/sites-available/static-site /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
```

---

### ✅ 5. Test & Reload NGINX

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

### ✅ 6. Access the Website

```bash
http://<YOUR-EC2-IP>
```

---

### ✅ 7. Example NGINX Server Block (`static-site.conf`)

```nginx
server {
    listen 80;
    server_name <YOUR-EC2-IP>;

    root /var/www/static-site;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

---

### ✅ 8. Update Website (After Future Changes)

```bash
git pull
sudo cp -r static-site/* /var/www/static-site/
sudo systemctl reload nginx
```

---

### ✅ 9. Optional: Enable HTTPS (Certbot Free SSL)

```bash
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx
```

---

## 🎯 Project Goal

To demonstrate a production-ready workflow using:

* NGINX
* Ubuntu / EC2
* Git & GitHub
* Linux permissions & filesystem best practices

Perfect for DevOps portfolios and real-world deployments.

---

## 👤 Author

**MOHAMMED THALHA**
DevOps | AWS | Linux | NGINX | GitHub

---

## ⭐ Support

If you found this project helpful, please ⭐ the repository!

```
```
