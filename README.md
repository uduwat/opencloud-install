# Install on AlmaLinux 9

- install docker: 
``` bash
 sudo dnf remove docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin docker-ce-rootless-extras
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/alma/docker-ce.repo
 sudo groupadd docker
useradd opencloud
passwd opencloud
sudo usermod -aG docker opencloud
newgrp docker
sudo systemctl enable --now docker
 firewall-cmd --permanent --add-service=http
 firewall-cmd --permanent --add-service=https
git clone https://github.com/opencloud-eu/opencloud-compose.git
cd opencloud-compose
cp .env.example .env
vi .env
```
# INSECURE=true

Set your domain names
TRAEFIK_DOMAIN=traefik.YOUR.DOMAIN
OC_DOMAIN=cloud.YOUR.DOMAIN
COLLABORA_DOMAIN=collabora.YOUR.DOMAIN

Set your admin password
INITIAL_ADMIN_PASSWORD=YourSecurePassword

Set your email for SSL certification
TRAEFIK_ACME_MAIL=your@email.com
docker compose up -d


