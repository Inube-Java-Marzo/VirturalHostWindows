mkdir -p ~/scripts
cd ~/scripts
nano vhost.sh
chmod +x vhost.sh

/*****************************   scrip que se debe de agregar al vhost.sh ************************/

#!/bin/bash

# Uso crear:
# sudo ./vhost.sh inube.local 4200 172.24.96.1
#
# Uso borrar:
# sudo ./vhost.sh inube.local --remove

DOMAIN=$1
ACTION=$2
HOST_IP=$3

if [ -z "$DOMAIN" ] || [ -z "$ACTION" ]; then
    echo "Uso crear:  sudo $0 <dominio> <puerto> <ip_host_windows>"
    echo "Ejemplo:    sudo $0 inube.local 4200 172.24.96.1"
    echo "Uso borrar: sudo $0 <dominio> --remove"
    exit 1
fi

# --- ELIMINAR ---
if [ "$ACTION" == "--remove" ] || [ "$ACTION" == "-r" ]; then
    echo "Eliminando configuración para: $DOMAIN..."

    sudo rm -f /etc/nginx/sites-available/$DOMAIN
    sudo rm -f /etc/nginx/sites-enabled/$DOMAIN

    sudo systemctl restart nginx
    echo "Dominio $DOMAIN eliminado correctamente"
    exit 0
fi

PORT=$ACTION

if [ -z "$HOST_IP" ]; then
    echo "Falta la IP del host Windows"
    echo "Ejemplo: sudo $0 $DOMAIN $PORT 172.24.96.1"
    exit 1
fi

CONFIG_PATH="/etc/nginx/sites-available/$DOMAIN"

# Crear configuración Nginx
sudo tee "$CONFIG_PATH" > /dev/null <<EOF
server {
    listen 80;
    server_name $DOMAIN;

    location / {
        proxy_pass http://$HOST_IP:$PORT;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
        proxy_set_header X-Forwarded-For \$proxy_add_x_forwarded_for;
        proxy_http_version 1.1;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
EOF



# Habilitar sitio
sudo ln -sf "$CONFIG_PATH" /etc/nginx/sites-enabled/

# Validar y reiniciar
sudo nginx -t && sudo systemctl restart nginx

echo "¡Configurado!"
echo "http://$DOMAIN -> http://$HOST_IP:$PORT"

/*****************************  Termina  scrip al vhost.sh ************************/

sudo apt update
sudo apt install nginx -y
nginx -v
sudo service nginx status
sudo ./vhost.sh app.inube.local 4200 172.24.96.1
sudo ./vhost.sh ap1.inube.local 8082 172.24.96.1

sudo systemctl restart nginx

OJO para borrar

sudo ./vhost.sh app.inube.local --remove
sudo ./vhost.sh api.inube.local --remove


C:\Windows\System32\drivers\etc\
127.0.0.1 app.inube.local
127.0.0.1 api.inube.local


en angular.json

"serve": {
          "builder": "@angular/build:dev-server",
          "configurations": {
            "production": {
              "buildTarget": "Inube-front:build:production"
            },
            "development": {
              "buildTarget": "Inube-front:build:development"
            }
          },
          "defaultConfiguration": "development",
          "options": {
            "host": "localhost",
            "allowedHosts": ["app.inube.local", "localhost"]
          }
        }, 

para arrancar angular
ng serve --host 0.0.0.0
