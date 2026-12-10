# Day 19: Host Two Static Websites on Apache (Port 8086)

## Task
Prepare App Server 3 (`stapp03`) to host two static websites:

1. Install `httpd` and its dependencies.
2. Make Apache serve on port `8086`.
3. Two website backups, `/home/thor/media` and `/home/thor/games`, are on the jump host. Set them up so that `media` is reachable at `http://localhost:8086/media/` and `games` at `http://localhost:8086/games/`.
4. Test with `curl` on the app server.

## Solution

### 1. Install Apache on App Server 3
```bash
ssh banner@stapp03
sudo dnf install httpd -y
```

### 2. Change the port to 8086
```bash
sudo vi /etc/httpd/conf/httpd.conf
```
Change the line:
```
Listen 80
```
to:
```
Listen 8086
```

### 3. Copy the websites from the jump host
On the jump host, copy both folders to the app server. `-r` is needed because they are directories:
```bash
scp -r /home/thor/media /home/thor/games banner@stapp03:/tmp/
```

### 4. Move them into Apache's document root
On `stapp03`:
```bash
sudo mv /tmp/media /var/www/html/
sudo mv /tmp/games /var/www/html/
ls /var/www/html/
```
Apache serves `/var/www/html/` at the root, so a folder `media` there becomes `/media/` in the URL.

### 5. Test the config and start Apache
```bash
sudo httpd -t
sudo systemctl enable --now httpd
```

### 6. Verify
```bash
curl http://localhost:8086/media/
curl http://localhost:8086/games/
```
Each should return the website's page.

## How it works
- The document root is `/var/www/html`. A subfolder in it is served as a URL path, so no extra virtual host is needed.
- `Listen` in `httpd.conf` sets the port Apache accepts connections on.
- When a URL ends in `/`, Apache serves that folder's `index.html`.

## Key Takeaway
- `scp -r` copies directories, plain `scp` copies single files.
- Normal users can't write to `/var/www/html`, so copy to `/tmp` first and `sudo mv` into place.
- The port is set by `Listen` in `/etc/httpd/conf/httpd.conf`. Restart httpd after changing it.
- `httpd -t` checks the config syntax before restarting, like `nginx -t`.