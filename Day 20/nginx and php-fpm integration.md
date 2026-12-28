# Day 20: Configure Nginx and PHP-FPM 8.1 with a Unix Socket

## Task
On App Server 3 (`stapp03`):

1. Install `nginx` on port `8093` with document root `/var/www/html`.
2. Install `php-fpm` 8.1 using the socket `/var/run/php-fpm/default.sock`.
3. Make them work together, without modifying `index.php` or `info.php`.

## Solution

### 1. Install nginx and php-fpm 8.1
```bash
ssh banner@stapp03
sudo yum install nginx -y
sudo yum module enable php:8.1 -y
sudo yum install php-fpm -y
php-fpm -v
```

### 2. Configure nginx
In the `server` block of `/etc/nginx/nginx.conf`:
```nginx
listen 8093;
listen [::]:8093;
root   /var/www/html;
```

### 3. Set the socket php-fpm listens on
In `/etc/php-fpm.d/www.conf`:
```ini
listen = /var/run/php-fpm/default.sock
```

### 4. Point nginx to the same socket
In `/etc/nginx/conf.d/php-fpm.conf`:
```nginx
upstream php-fpm {
    server unix:/var/run/php-fpm/default.sock;
}
```

### 5. Test the config and start both services
```bash
sudo mkdir -p /var/run/php-fpm
sudo nginx -t
sudo php-fpm -t
sudo systemctl enable php-fpm nginx
sudo systemctl restart php-fpm nginx
```

### 6. Verify from the jump host
```bash
curl http://stapp03:8093/index.php
curl -s http://stapp03:8093/info.php | grep "PHP Version"
```
Expected: `Welcome to xFusionCorp Industries!` and PHP version 8.1.

## What went wrong at first
- I couldn't install PHP 8.1 until I enabled the `php:8.1` module.
- I changed the socket only in the php-fpm config. Nginx was still using the old `www.sock`, so the site failed until I updated its config too.

## Key Takeaway
- Nginx can't run PHP. It passes `.php` requests to php-fpm.
- A Unix socket is a file that programs on the same machine use to communicate.
- The socket path must match in both the php-fpm and nginx configs.