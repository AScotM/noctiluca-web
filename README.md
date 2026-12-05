# Noctiluca Web — The Quiet Sea

A slow, atmospheric bioluminescent ocean for PHP and HTML5 Canvas. PHP 8+ delivers the application and validates initial settings; the browser runs the simulation without further server requests. No dependencies or database.

## Run locally

```sh
php -S 127.0.0.1:8080
```

Open http://127.0.0.1:8080/main.php. Optional query parameters: `?palette=violet&agents=60`.

## Fedora / Rocky Linux Apache deployment

```sh
sudo dnf install httpd php-fpm
sudo install -d -m 755 /var/www/html/noctiluca
sudo install -m 644 main.php /var/www/html/noctiluca/index.php
sudo restorecon -RFv /var/www/html/noctiluca
sudo systemctl enable --now httpd php-fpm
```

Open `http://VM-IP/noctiluca/`. If remote access is intended, allow HTTP in the appropriate firewalld zone. Keep SELinux enforcing.

## Controls

Palette, drift speed, population, frame-rate limit, pause, fullscreen, PNG capture. H hides or restores the interface; Space pauses or resumes. Hidden tabs suspend animation. Reduced-motion preferences start the application paused. PNG captures the canvas without interface overlays.

This is an artistic browser adaptation, not a numerical port of the Go ecology or its snapshot format. The default 85 organisms drift through procedural currents with independent slow light cycles. Cached glow sprites and capped pixel density reduce drawing overhead. Use 10 FPS and fewer lights for lower rendering load.

License: GPL-3.0-only.
