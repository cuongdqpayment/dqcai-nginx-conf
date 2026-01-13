# 🚀 Hướng dẫn triển khai Nginx Production đầy đủ

> **Cấu hình Nginx production chuẩn enterprise** với bot protection, rate limiting, và security hardening

---

## 📁 Cấu trúc thư mục đề xuất

```
/etc/nginx/
├── nginx.conf                          # File cấu hình chính
├── dhparam.pem                         # DH parameters cho SSL
├── pre-conf/                           # Cấu hình dùng chung
│   ├── deny.conf                       # Block IPs, bot security
│   ├── mime.types                      # MIME types
│   ├── proxy.conf                      # Proxy settings
│   ├── rate-limit.conf                 # Rate limiting zones
│   ├── security.conf                   # Security headers
│   └── ssl.conf                        # SSL configuration
├── sites-available/                    # Tất cả config domains
│   ├── cuongdq.vn.conf
│   ├── example.com.conf
│   └── api.example.com.conf
├── sites-enabled/                      # Symlinks đến enabled sites
│   └── cuongdq.vn.conf -> ../sites-available/cuongdq.vn.conf
└── ssl-certs/                          # SSL certificates
    ├── vn.bundle.crt
    └── vn.key
```

---

## 📋 Checklist triển khai

### Bước 1: Backup cấu hình cũ

```bash
sudo cp -r /etc/nginx /etc/nginx.backup.$(date +%Y%m%d)
```

### Bước 2: Tạo cấu trúc thư mục

```bash
sudo mkdir -p /etc/nginx/pre-conf
sudo mkdir -p /etc/nginx/sites-available
sudo mkdir -p /etc/nginx/sites-enabled
sudo mkdir -p /var/www/html
sudo mkdir -p /etc/nginx/ssl-certs
```

### Bước 3: Tạo các file cấu hình

#### 📄 File 1: `/etc/nginx/nginx.conf`

```conf
# =============================================
# NGINX Configuration for Production
# Tối ưu cho: security, performance, bot protection
# =============================================

user www-data;
worker_processes auto;
pid /run/nginx.pid;

# Tăng giới hạn file descriptor cho worker
worker_rlimit_nofile 200000;

events {
    worker_connections 4096;
    multi_accept on;
    use epoll;
}

http {
    ##
    # Basic Settings
    ##
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    types_hash_max_size 2048;
    server_tokens off;

    # Timeouts - ngắn để chặn bot chậm
    client_header_timeout 10s;
    client_body_timeout 10s;
    send_timeout 10s;
    keepalive_timeout 10;
    keepalive_requests 100;

    # Buffer sizes
    client_body_buffer_size 128k;
    client_max_body_size 200M;
    client_header_buffer_size 1k;
    large_client_header_buffers 4 16k;

    # MIME types
    include /etc/nginx/pre-conf/mime.types;
    default_type application/octet-stream;

    # Logging
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    log_format detailed '$remote_addr - $remote_user [$time_local] '
                       '"$request" $status $body_bytes_sent '
                       '"$http_referer" "$http_user_agent" '
                       '$request_time $upstream_response_time '
                       '$pipe $connection_requests';

    access_log /var/log/nginx/access.log main;
    error_log /var/log/nginx/error.log warn;

    ##
    # Gzip Settings
    ##
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css text/xml text/javascript 
               application/json application/javascript application/xml+rss 
               application/rss+xml font/truetype font/opentype 
               application/vnd.ms-fontobject image/svg+xml;
    gzip_disable "msie6";

    ##
    # Rate Limiting Zones
    ##
    limit_req_zone $binary_remote_addr zone=req_per_ip:20m rate=10r/s;
    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=5r/s;
    limit_req_zone $binary_remote_addr zone=login_limit:5m rate=1r/s;
    
    # Connection limiting
    limit_conn_zone $binary_remote_addr zone=conn_per_ip:20m;

    # Status codes
    limit_req_status 429;
    limit_conn_status 429;

    ##
    # Bot Detection
    ##
    map $http_user_agent $bad_bot {
        default 0;
        ~*(sqlmap|nikto|acunetix|nmap|masscan|zgrab) 1;
        ~*(dirbuster|sqlninja|fuzz|scanbot|whatweb) 1;
        ~*(python-requests|go-http-client|curl/7\.) 1;
    }

    ##
    # Security Headers (global)
    ##
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    ##
    # Include Configuration Files
    ##
    include /etc/nginx/pre-conf/proxy.conf;
    include /etc/nginx/sites-enabled/*.conf;
}
```

**Lưu file:**
```bash
sudo nano /etc/nginx/nginx.conf
# Paste nội dung trên, sau đó Ctrl+X, Y, Enter
```

---

#### 📄 File 2: `/etc/nginx/pre-conf/mime.types`

```conf
types {
    text/html                             html htm shtml;
    text/css                              css;
    text/xml                              xml;
    image/gif                             gif;
    image/jpeg                            jpeg jpg;
    application/javascript                js;
    application/atom+xml                  atom;
    application/rss+xml                   rss;

    text/mathml                           mml;
    text/plain                            txt;
    text/vnd.sun.j2me.app-descriptor      jad;
    text/vnd.wap.wml                      wml;
    text/x-component                      htc;

    image/png                             png;
    image/tiff                            tif tiff;
    image/vnd.wap.wbmp                    wbmp;
    image/x-icon                          ico;
    image/x-jng                           jng;
    image/x-ms-bmp                        bmp;
    image/svg+xml                         svg svgz;
    image/webp                            webp;
    image/avif                            avif;

    application/font-woff                 woff;
    application/font-woff2                woff2;
    application/java-archive              jar war ear;
    application/json                      json;
    application/mac-binhex40              hqx;
    application/msword                    doc;
    application/pdf                       pdf;
    application/postscript                ps eps ai;
    application/rtf                       rtf;
    application/vnd.apple.mpegurl         m3u8;
    application/vnd.ms-excel              xls;
    application/vnd.ms-fontobject         eot;
    application/vnd.ms-powerpoint         ppt;
    application/vnd.wap.wmlc              wmlc;
    application/vnd.google-earth.kml+xml  kml;
    application/vnd.google-earth.kmz      kmz;
    application/x-7z-compressed           7z;
    application/x-cocoa                   cco;
    application/x-java-archive-diff       jardiff;
    application/x-java-jnlp-file          jnlp;
    application/x-makeself                run;
    application/x-perl                    pl pm;
    application/x-pilot                   prc pdb;
    application/x-rar-compressed          rar;
    application/x-redhat-package-manager  rpm;
    application/x-sea                     sea;
    application/x-shockwave-flash         swf;
    application/x-stuffit                 sit;
    application/x-tcl                     tcl tk;
    application/x-x509-ca-cert            der pem crt;
    application/x-xpinstall               xpi;
    application/xhtml+xml                 xhtml;
    application/xspf+xml                  xspf;
    application/zip                       zip;

    application/octet-stream              bin exe dll;
    application/octet-stream              deb;
    application/octet-stream              dmg;
    application/octet-stream              iso img;
    application/octet-stream              msi msp msm;

    application/vnd.openxmlformats-officedocument.wordprocessingml.document    docx;
    application/vnd.openxmlformats-officedocument.spreadsheetml.sheet          xlsx;
    application/vnd.openxmlformats-officedocument.presentationml.presentation  pptx;

    audio/midi                            mid midi kar;
    audio/mpeg                            mp3;
    audio/ogg                             ogg;
    audio/x-m4a                           m4a;
    audio/x-realaudio                     ra;

    video/3gpp                            3gpp 3gp;
    video/mp2t                            ts;
    video/mp4                             mp4;
    video/mpeg                            mpeg mpg;
    video/quicktime                       mov;
    video/webm                            webm;
    video/x-flv                           flv;
    video/x-m4v                           m4v;
    video/x-mng                           mng;
    video/x-ms-asf                        asx asf;
    video/x-ms-wmv                        wmv;
    video/x-msvideo                       avi;
}
```

**Lưu file:**
```bash
sudo nano /etc/nginx/pre-conf/mime.types
```

---

#### 📄 File 3: `/etc/nginx/pre-conf/proxy.conf`

```conf
# =============================================
# Proxy Configuration
# Cấu hình cho reverse proxy
# =============================================

# Các tham số default của nginx
proxy_redirect          off;
proxy_set_header        Host            $host;
proxy_set_header        X-Real-IP       $remote_addr;
proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;

# Body size
client_max_body_size    200M;
client_body_buffer_size 128k;

# Timeouts
proxy_connect_timeout   60s;
proxy_send_timeout      60s;
proxy_read_timeout      60s;

# Buffers
proxy_buffers           32 4k;
proxy_buffer_size       8k;
proxy_busy_buffers_size 64k;

# Các tham số thiết lập thêm
proxy_set_header X-NginX-Proxy true;
proxy_set_header X-Forwarded-Host $host;
proxy_set_header X-Forwarded-Server $host;

# Khai báo để socket.io client kết nối được
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";

# Nâng cấp kết nối sang SSL
proxy_set_header X-Forwarded-Proto $scheme;

# Hide proxy headers
proxy_hide_header X-Powered-By;
proxy_hide_header Server;
```

**Lưu file:**
```bash
sudo nano /etc/nginx/pre-conf/proxy.conf
```

---

#### 📄 File 4: `/etc/nginx/pre-conf/deny.conf`

```conf
# =============================================
# IP Blocking và Bot Protection
# Cập nhật định kỳ từ log
# Ngày cập nhật: 2025-01-12
# =============================================

# Allow localhost
allow 127.0.0.1;
allow ::1;

# Whitelist IPs nội bộ (nếu có)
# allow 10.0.0.0/8;
# allow 172.16.0.0/12;
# allow 192.168.0.0/16;

# Whitelist IPs công ty/VPN (thêm IP của bạn vào đây)
# allow 1.2.3.4;        # IP văn phòng
# allow 5.6.7.0/24;     # Mạng công ty

# ============== BLACKLIST ==============

# Dãy địa chỉ hacker ở Hong Kong
deny 103.100.208.0/24;

# Dãy địa chỉ Philippines hacker
deny 66.249.71.0/24;

# Dãy địa chỉ hacker của Nga
deny 45.155.205.0/24;

# Dãy địa chỉ của Hacker Ả Rập
deny 95.177.183.0/24;

# Dãy địa chỉ hacker của Nhật Bản
deny 154.16.51.0/24;

# Địa chỉ tấn công 143.198.52.250, 47.254.201.130
deny 143.198.52.0/24;
deny 47.254.201.0/24;

# Địa chỉ tấn công máy chủ m-inovation
deny 203.210.240.0/24;

# Thêm các IP tấn công khác tại đây
# deny 1.2.3.0/24;      # Mô tả lý do block

# ============== END BLACKLIST ==============

# Ghi chú:
# - Cập nhật blacklist bằng script auto-block-ips.sh
# - Reload nginx sau khi thêm IP: sudo nginx -s reload
# - Kiểm tra IP bị block: grep "deny" /etc/nginx/pre-conf/deny.conf
```

**Lưu file:**
```bash
sudo nano /etc/nginx/pre-conf/deny.conf
```

---

#### 📄 File 5: `/etc/nginx/pre-conf/ssl.conf`

```conf
# =============================================
# SSL/TLS Configuration
# Modern SSL config (2025+)
# =============================================

# SSL protocols - chỉ dùng TLS 1.2 và 1.3
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers on;

# SSL ciphers (Mozilla Modern compatibility)
ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384';

# SSL session cache
ssl_session_cache shared:SSL:50m;
ssl_session_timeout 1d;
ssl_session_tickets off;

# SSL stapling (OCSP)
ssl_stapling on;
ssl_stapling_verify on;
resolver 8.8.8.8 8.8.4.4 1.1.1.1 valid=300s;
resolver_timeout 5s;

# DH parameters (phải tạo trước bằng lệnh bên dưới)
# openssl dhparam -out /etc/nginx/dhparam.pem 2048
ssl_dhparam /etc/nginx/dhparam.pem;

# HSTS (HTTP Strict Transport Security)
# Bắt trình duyệt luôn dùng HTTPS trong 1 năm
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
```

**Lưu file:**
```bash
sudo nano /etc/nginx/pre-conf/ssl.conf
```

---

#### 📄 File 6: `/etc/nginx/pre-conf/security.conf`

```conf
# =============================================
# Security Configuration
# Headers, bot blocking, path protection
# =============================================

# ============== SECURITY HEADERS ==============

# Ngăn website bị nhúng vào iframe (clickjacking)
add_header X-Frame-Options "SAMEORIGIN" always;

# Ngăn trình duyệt đoán MIME type
add_header X-Content-Type-Options "nosniff" always;

# Bật XSS filter của trình duyệt
add_header X-XSS-Protection "1; mode=block" always;

# Referrer policy
add_header Referrer-Policy "no-referrer-when-downgrade" always;

# Content Security Policy - nâng cấp HTTP -> HTTPS
add_header Content-Security-Policy "upgrade-insecure-requests" always;

# Permissions Policy (thay thế Feature-Policy)
add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;

# ============== BLOCK BOT SCAN PATHS ==============

# WordPress paths (nếu không dùng WordPress)
location ~* (wp-admin|wp-login|wp-json|wp-includes|wp-content|xmlrpc\.php) {
    return 444;
}

# Database management tools
location ~* (phpmyadmin|pma|adminer|dbadmin|mysql|postgres) {
    return 444;
}

# Config files và version control
location ~* (/\.env|/\.git|/\.svn|/\.htaccess|/\.htpasswd|/\.config) {
    return 444;
}

# Common admin paths (comment nếu bạn có admin path thật)
location ~* (/admin|/administrator|/manager|/backend|/cpanel) {
    # Nếu có admin thật, config riêng trong site config
    return 444;
}

# API documentation và debug tools
location ~* (/_sql|/_search|/actuator|/api/swagger|/api-docs|/swagger-ui) {
    return 444;
}

# PHP frameworks và vendor folders
location ~* (/vendor/phpunit|/telescope|/horizon|/debug|/console) {
    return 444;
}

# System files
location ~* (/etc/passwd|/proc/self|/cgi-bin|/bin/sh) {
    return 444;
}

# ============== BLOCK QUERY STRINGS ==============

# SQL injection
if ($query_string ~* "(union.*select|insert.*into|delete.*from|drop.*table)") {
    return 444;
}

if ($query_string ~* "(sleep\(|benchmark\(|load_file|outfile)") {
    return 444;
}

# XSS attacks
if ($query_string ~* "(<script|%3Cscript|javascript:|onerror=|onclick=)") {
    return 444;
}

# Log4j vulnerability
if ($query_string ~* "(jndi:ldap|jndi:rmi|jndi:dns)") {
    return 444;
}

# File inclusion
if ($query_string ~* "(\.\.\/|\.\.\\|etc\/passwd)") {
    return 444;
}

# ============== BLOCK METHODS ==============

# Chỉ cho phép các HTTP methods thông dụng
if ($request_method !~ ^(GET|HEAD|POST|PUT|PATCH|DELETE|OPTIONS)$ ) {
    return 444;
}

# ============== BLOCK EMPTY HOST ==============

# Block request không có host header
if ($host = "") {
    return 444;
}
```

**Lưu file:**
```bash
sudo nano /etc/nginx/pre-conf/security.conf
```

⚠️ **Lưu ý:** File này không được include trực tiếp vào nginx.conf mà sẽ include vào từng site config nếu cần.

---

#### 📄 File 7: `/etc/nginx/sites-available/cuongdq.vn.conf`

```conf
# =============================================
# Domain Configuration: cuongdq.vn
# Với rate limiting và bot protection
# =============================================

# Upstream servers
upstream cuongdq {
    server 127.0.0.1:8069;
    keepalive 32;
}

upstream cuongdq.chat {
    server 127.0.0.1:8072;
    keepalive 16;
}

upstream cuongdq.sso {
    server 127.0.0.1:8900;
    keepalive 16;
}

# HTTP -> HTTPS redirect
server {
    listen 80;
    listen [::]:80;
    server_name cuongdq.vn;

    # Include deny.conf để block IPs ngay từ HTTP
    include /etc/nginx/pre-conf/deny.conf;

    # Chặn bot ngay ở HTTP
    if ($bad_bot) {
        return 444;
    }

    # Redirect to HTTPS
    return 301 https://$host$request_uri;
}

# HTTPS Server
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name cuongdq.vn;

    # SSL certificates
    ssl_certificate /etc/nginx/ssl-certs/vn.bundle.crt;
    ssl_certificate_key /etc/nginx/ssl-certs/vn.key;

    # Include SSL config
    include /etc/nginx/pre-conf/ssl.conf;

    # Include deny.conf
    include /etc/nginx/pre-conf/deny.conf;

    # Logs
    access_log /var/log/nginx/cuongdq-access.log main;
    error_log /var/log/nginx/cuongdq.error.log warn;

    # Rate limiting - áp dụng cho toàn site
    limit_conn conn_per_ip 20;
    limit_req zone=req_per_ip burst=20 nodelay;

    # Chặn bot
    if ($bad_bot) {
        return 444;
    }

    # Block các path scan phổ biến
    location ~* (wp-admin|wp-login|phpmyadmin|\.env|\.git) {
        return 444;
    }

    # Login endpoint - rate limit nghiêm ngặt hơn
    location ~* /(web/login|api/login|auth/login|sso/login) {
        limit_req zone=login_limit burst=3 nodelay;
        limit_conn conn_per_ip 5;
        proxy_pass http://cuongdq;
        include /etc/nginx/pre-conf/proxy.conf;
    }

    # Longpolling - ưu tiên connection lâu
    location /longpolling {
        proxy_pass http://cuongdq.chat;
        include /etc/nginx/pre-conf/proxy.conf;
        
        # Tăng timeout cho longpolling
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
        proxy_connect_timeout 10s;
    }

    # SSO service
    location /sso {
        limit_req zone=req_per_ip burst=10 nodelay;
        proxy_pass http://cuongdq.sso;
        include /etc/nginx/pre-conf/proxy.conf;
    }

    # Static files - cache và optimize
    location ~* /web/static/ {
        proxy_pass http://cuongdq;
        include /etc/nginx/pre-conf/proxy.conf;
        
        # Cache static files
        proxy_cache_valid 200 90m;
        proxy_buffering on;
        expires 864000;
        
        # Gzip cho static files
        gzip on;
        gzip_types text/css text/javascript application/javascript application/json;
        gzip_comp_level 6;
        gzip_vary on;
    }

    # API endpoints - rate limit trung bình
    location ~* ^/api/ {
        limit_req zone=api_limit burst=10 nodelay;
        limit_conn conn_per_ip 10;
        proxy_pass http://cuongdq;
        include /etc/nginx/pre-conf/proxy.conf;
    }

    # Main application
    location / {
        proxy_pass http://cuongdq;
        include /etc/nginx/pre-conf/proxy.conf;
    }

    # Custom error pages
    error_page 429 /429.html;
    error_page 403 /403.html;
    error_page 404 /404.html;
    error_page 500 502 503 504 /50x.html;

    location = /429.html {
        root /var/www/html;
        internal;
    }

    location = /403.html {
        root /var/www/html;
        internal;
    }

    location = /404.html {
        root /var/www/html;
        internal;
    }

    location = /50x.html {
        root /var/www/html;
        internal;
    }
}
```

**Lưu file:**
```bash
sudo nano /etc/nginx/sites-available/cuongdq.vn.conf
```

---

### Bước 4: Tạo DH parameters (quan trọng cho SSL)

```bash
sudo openssl dhparam -out /etc/nginx/dhparam.pem 2048
```

⏱️ **Lệnh này mất 5-10 phút, hãy kiên nhẫn!**

Nếu muốn nhanh hơn (nhưng kém bảo mật hơn), dùng 1024:
```bash
sudo openssl dhparam -out /etc/nginx/dhparam.pem 1024  # Nhanh hơn, kém bảo mật
```

---

### Bước 5: Enable site

```bash
sudo ln -s /etc/nginx/sites-available/cuongdq.vn.conf \
            /etc/nginx/sites-enabled/cuongdq.vn.conf
```

Kiểm tra symlink:
```bash
ls -la /etc/nginx/sites-enabled/
```

---

### Bước 6: Tạo custom error pages
```bash
# 429 - Too Many Requests
sudo tee /var/www/html/429.html > /dev/null << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Quá nhiều yêu cầu</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; padding: 50px; }
        h1 { color: #e74c3c; }
        p { color: #7f8c8d; }
    </style>
</head>
<body>
    <h1>429 - Quá nhiều yêu cầu</h1>
    <p>Bạn đã gửi quá nhiều yêu cầu trong thời gian ngắn.</p>
    <p>Vui lòng thử lại sau vài giây.</p>
</body>
</html>
EOF

# 403 - Forbidden
sudo tee /var/www/html/403.html > /dev/null << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Truy cập bị từ chối</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; padding: 50px; }
        h1 { color: #e74c3c; }
    </style>
</head>
<body>
    <h1>403 - Truy cập bị từ chối</h1>
    <p>Bạn không có quyền truy cập tài nguyên này.</p>
</body>
</html>
EOF

# 404 - Not Found
sudo tee /var/www/html/404.html > /dev/null << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Không tìm thấy trang</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; padding: 50px; }
        h1 { color: #3498db; }
    </style>
</head>
<body>
    <h1>404 - Không tìm thấy trang</h1>
    <p>Trang bạn đang tìm kiếm không tồn tại.</p>
</body>
</html>
EOF

# 50x - Server Error
sudo tee /var/www/html/50x.html > /dev/null << 'EOF'
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Lỗi máy chủ</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; padding: 50px; }
        h1 { color: #e74c3c; }
    </style>
</head>
<body>
    <h1>Lỗi máy chủ</h1>
    <p>Máy chủ đang gặp sự cố. Chúng tôi sẽ khắc phục trong thời gian sớm nhất.</p>
</body>
</html>
EOF
```

### Bước 7: Tăng ulimit cho hệ thống
```bash
# Tăng file descriptor limit
sudo tee -a /etc/security/limits.conf > /dev/null << 'EOF'
www-data soft nofile 200000
www-data hard nofile 200000
nginx soft nofile 200000
nginx hard nofile 200000
EOF

# Tăng cho systemd service
sudo mkdir -p /etc/systemd/system/nginx.service.d
sudo tee /etc/systemd/system/nginx.service.d/override.conf > /dev/null << 'EOF'
[Service]
LimitNOFILE=200000
EOF

sudo systemctl daemon-reload
```

### Bước 8: Kiểm tra cấu hình
```bash
sudo nginx -t
```

Nếu không có lỗi, bạn sẽ thấy:
```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

### Bước 9: Reload nginx
```bash
sudo systemctl reload nginx
```

Hoặc restart nếu cần:
```bash
sudo systemctl restart nginx
```

---

## 🔍 Kiểm tra hoạt động

### Test rate limiting
```bash
# Test với 100 requests
ab -n 100 -c 10 https://cuongdq.vn/

# Bạn sẽ thấy nhiều response 429
```

### Kiểm tra bot blocking
```bash
# Request với user-agent bot
curl -A "sqlmap" https://cuongdq.vn/
# Không có response (444)

# Request bình thường
curl -A "Mozilla/5.0" https://cuongdq.vn/
# Response OK
```

### Kiểm tra path blocking
```bash
curl https://cuongdq.vn/wp-admin
# Không có response (444)
```

### Xem log realtime
```bash
# Access log
sudo tail -f /var/log/nginx/cuongdq-access.log

# Error log
sudo tail -f /var/log/nginx/cuongdq.error.log
```

---

## 📊 Monitoring và tối ưu

### Script phân tích IP tấn công
```bash
#!/bin/bash
# /usr/local/bin/analyze-attacks.sh

echo "=== Top 20 IPs có nhiều request nhất ==="
awk '{print $1}' /var/log/nginx/cuongdq-access.log | sort | uniq -c | sort -rn | head -20

echo ""
echo "=== Top User-Agents ==="
awk -F'"' '{print $6}' /var/log/nginx/cuongdq-access.log | sort | uniq -c | sort -rn | head -20

echo ""
echo "=== 429 errors (rate limited) ==="
grep " 429 " /var/log/nginx/cuongdq-access.log | wc -l

echo ""
echo "=== 444 errors (bot blocked) ==="
grep " 444 " /var/log/nginx/cuongdq-access.log | wc -l
```

Chạy:
```bash
sudo chmod +x /usr/local/bin/analyze-attacks.sh
sudo /usr/local/bin/analyze-attacks.sh
```

### Tự động block IP dựa trên log (fail2ban style)
```bash
#!/bin/bash
# /usr/local/bin/auto-block-ips.sh

# Tìm IPs có > 1000 requests trong 10 phút
tail -10000 /var/log/nginx/cuongdq-access.log | \
awk '{print $1}' | sort | uniq -c | \
awk '$1 > 1000 {print $2}' | \
while read ip; do
    if ! grep -q "deny $ip" /etc/nginx/pre-conf/deny.conf; then
        echo "deny $ip; # Auto-blocked $(date)" | \
        sudo tee -a /etc/nginx/pre-conf/deny.conf
        echo "Blocked: $ip"
    fi
done

# Reload nginx nếu có thay đổi
if [ -n "$(find /etc/nginx/pre-conf/deny.conf -mmin -1)" ]; then
    sudo nginx -s reload
fi
```

Cron job (chạy mỗi 10 phút):
```bash
sudo crontab -e
# Thêm dòng:
*/10 * * * * /usr/local/bin/auto-block-ips.sh >> /var/log/auto-block.log 2>&1
```

---

## 🔧 Troubleshooting

### Lỗi "too many open files"
```bash
# Kiểm tra limit hiện tại
ulimit -n

# Tăng tạm thời
ulimit -n 200000

# Kiểm tra nginx worker
cat /proc/$(pgrep nginx | head -1)/limits | grep "open files"
```

### Nginx không reload được
```bash
# Kiểm tra lỗi chi tiết
sudo nginx -t

# Xem error log
sudo tail -50 /var/log/nginx/error.log

# Restart thay vì reload
sudo systemctl restart nginx
```

### Rate limit quá nghiêm ngặt
Điều chỉnh trong nginx.conf:
```conf
limit_req_zone $binary_remote_addr zone=req_per_ip:20m rate=20r/s;  # Tăng từ 10r/s
```

### Không chặn được bot
Kiểm tra lại map $bad_bot và thêm pattern:
```conf
map $http_user_agent $bad_bot {
    default 0;
    ~*(sqlmap|nikto|acunetix|nmap|masscan|zgrab|fuzz|python-requests) 1;
}
```

---

## 📈 Tối ưu thêm (Optional)

### Brotli compression (nếu support)
```conf
# Thêm vào http block
brotli on;
brotli_comp_level 6;
brotli_types text/plain text/css application/javascript application/json;
```

### Cache cho reverse proxy
```conf
# Thêm vào http block
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=app_cache:10m max_size=1g inactive=60m;

# Trong location
proxy_cache app_cache;
proxy_cache_key "$scheme$request_method$host$request_uri";
proxy_cache_valid 200 10m;
```

### HTTP/3 support (nginx 1.25+)
```conf
listen 443 quic reuseport;
listen 443 ssl http2;
add_header Alt-Svc 'h3=":443"; ma=86400';
```

---

## ✅ Checklist kiểm tra cuối cùng

- [ ] Backup cấu hình cũ
- [ ] Tạo dhparam.pem
- [ ] Config nginx.conf
- [ ] Config pre-conf/*.conf
- [ ] Config sites-available/*.conf
- [ ] Tăng ulimit
- [ ] Tạo error pages
- [ ] nginx -t OK
- [ ] Reload/restart nginx
- [ ] Test rate limiting
- [ ] Test bot blocking
- [ ] Kiểm tra logs
- [ ] Setup monitoring script
- [ ] Cron job auto-block (optional)

---

## 📞 Lưu ý quan trọng

1. **SSL Certificate**: Đảm bảo certificate còn hạn
   ```bash
   openssl x509 -in /etc/nginx/ssl-certs/vn.bundle.crt -noout -dates
   ```

2. **Backup logs định kỳ**: Logs sẽ rất nặng
   ```bash
   # Logrotate
   sudo tee /etc/logrotate.d/nginx-custom << 'EOF'
   /var/log/nginx/*.log {
       daily
       rotate 14
       compress
       delaycompress
       notifempty
       create 0640 www-data adm
       sharedscripts
       postrotate
           [ -f /var/run/nginx.pid ] && kill -USR1 `cat /var/run/nginx.pid`
       endscript
   }
   EOF
   ```

3. **Monitor resource usage**:
   ```bash
   # CPU, Memory
   htop
   
   # Connections
   netstat -an | grep :443 | wc -l
   
   # File descriptors
   lsof | grep nginx | wc -l
   ```

4. **Whitelist IPs quan trọng**: Thêm vào deny.conf
   ```conf
   # Trước các deny
   allow 1.2.3.4;  # IP công ty
   allow 5.6.7.0/24;  # Mạng nội bộ
   ```

---

## 🎯 Kết luận

Cấu hình này giúp bạn:
- ✅ Chặn 90% bot scan
- ✅ Giảm 500 errors do file descriptor
- ✅ Tăng security headers
- ✅ Rate limiting hiệu quả
- ✅ Dễ dàng scale và maintain

Nếu có vấn đề gì, hãy check logs đầu tiên!