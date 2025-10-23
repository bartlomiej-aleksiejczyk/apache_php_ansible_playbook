# Apache + PHP-FPM (self-signed) — Quick Start

## Layout
apache-php-prod/
├─ inventory.local
├─ inventory.prod
├─ apache_php.yml
├─ group_vars/all.yml
└─ roles/webstack/...

## Prereqs
- Ubuntu host(s) with sudo
- On your control machine: `sudo apt install ansible` (or use existing)

## Run (LOCAL)
ansible-playbook -i inventory.local apache_php.yml -K

## Run (PROD)
ansible-playbook -i inventory.prod apache_php.yml -K

## What it does
- Installs Apache 2.4 + PHP-FPM
- Enables HTTP/2, proxy_fcgi, headers, (brotli|deflate)
- Creates per-site FPM pool + OPcache
- Configures HTTPS with **self-signed** cert (no domain required)

## Access
Open: https://<server-ip>/  (browser will warn about self-signed cert)

## Customize
Edit `group_vars/all.yml`:
- `doc_root`, `site_name`
- FPM sizing, OPcache
- TLS paths (optional)

## Logs
- Apache: `/var/log/apache2/<site>_ssl_{access,error}.log`
- PHP-FPM: `/var/log/php<ver>-fpm-<site>.{error,slow}.log`

