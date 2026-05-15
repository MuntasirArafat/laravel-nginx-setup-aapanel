# 🌐 Laravel Nginx Production Setup

This repository contains a simple production-ready Nginx configuration guide for running a Laravel application.

---

## 🚀 Production Nginx Setup (IMPORTANT)

### 1. Set Nginx Root

Make sure your Nginx root points to Laravel's `public` folder:

```
/www/wwwroot/example.com/public
```

### 2. Laravel Routing Configuration

Add this inside your Nginx `server` block:

```nginx
location / {
    try_files $uri $uri/ /index.php?$query_string;
}
```

🧑‍💻 Example Nginx Block

```
server {
    listen 80;
    server_name api.smsgateway.com.bd;

    root /www/wwwroot/api.smsgateway.com.bd/public;

    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include enable-php-82.conf;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```
