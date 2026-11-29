# Instalación en producción (AWS)

Así está desplegado ideacom IDS en producción: un servidor **AWS Lightsail** con Ubuntu 24.04, MySQL y GlassFish solo en la interfaz local, y **Nginx con HTTPS** como única puerta de entrada. El procedimiento sirve igual para cualquier VPS con Ubuntu (EC2, DigitalOcean, un servidor propio).

![Arquitectura en producción](imagenes/arquitectura-produccion.png)

> En los comandos, cambia `ids.ideacom.mx` por tu dominio. Todos se ejecutan en el servidor, con el usuario `ubuntu`.

## 1. Servidor, IP fija y firewall

1. **Lightsail → Create instance**: Linux, *OS only*, **Ubuntu 24.04 LTS**, plan de 2 GB o más (producción usa 4 GB), una llave SSH nueva.
2. **Networking → Create static IP** y asígnala a la instancia.
3. **Firewall** de la instancia (IPv4 e IPv6): deja solo **22** (SSH, de preferencia restringido a tu IP), **80** y **443**. No abras 8080, 4848 ni 3306.
4. En tu DNS crea un registro **A**: `ids` → la IP estática. En Cloudflare, déjalo en **DNS only** (nube gris) para que Let's Encrypt emita el certificado en el servidor.

```bash
dig +short ids.ideacom.mx      # debe responder la IP estática
ssh -i ids-lightsail.pem ubuntu@ids.ideacom.mx
```

## 2. Preparar el sistema

```bash
sudo hostnamectl set-hostname ids-produccion
sudo apt update && sudo apt -y full-upgrade
sudo apt -y install fail2ban unattended-upgrades curl unzip ufw

# 2 GB de swap
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# Firewall interno (abre SSH antes de activarlo)
sudo ufw default deny incoming && sudo ufw default allow outgoing
sudo ufw allow OpenSSH && sudo ufw allow 80/tcp && sudo ufw allow 443/tcp
sudo ufw --force enable
sudo systemctl enable --now fail2ban unattended-upgrades
```

Deja la zona horaria en **UTC**: la aplicación guarda todo en UTC y el panel muestra la hora del navegador de cada usuario.

## 3. Java, Maven y git

```bash
sudo apt -y install openjdk-21-jdk-headless maven git
echo 'JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64' | sudo tee -a /etc/environment
```

![Java 21, Maven y git instalados en el servidor](imagenes/aws-01-java-maven.png)

## 4. MySQL y la base de datos

```bash
sudo apt -y install mysql-server
sudo tee /etc/mysql/mysql.conf.d/99-ids.cnf > /dev/null <<'EOF'
[mysqld]
bind-address            = 127.0.0.1
mysqlx                  = OFF
default-time-zone       = '+00:00'
character-set-server    = utf8mb4
collation-server        = utf8mb4_unicode_ci
innodb_buffer_pool_size = 512M
EOF
sudo systemctl restart mysql

# Código de la versión a desplegar
sudo mkdir -p /opt/ids && sudo chown ubuntu: /opt/ids
git clone --branch v1.1.0 --depth 1 https://github.com/AL07075185/ideacom-ids.git /opt/ids/src
cd /opt/ids/src/db
sudo mysql < schema.sql
sudo mysql < datos-iniciales.sql

# Usuario de la base con contraseña aleatoria
sudo install -d -m 700 /etc/ids
BD_PASS=$(openssl rand -base64 24 | tr -d '/+=')
echo "$BD_PASS" | sudo tee /etc/ids/bd.clave > /dev/null && sudo chmod 600 /etc/ids/bd.clave
sed "s/CambiaEstaClave_2026/$BD_PASS/" crear-usuario-bd.sql | sudo mysql
unset BD_PASS
```

![MySQL 8.0 activo en el servidor](imagenes/aws-02-mysql.png)

## 5. GlassFish 8 como servicio

```bash
# Versiones más recientes de GlassFish 8.0.x y del driver MySQL, tomadas de Maven Central
GF_VER=$(curl -s https://repo1.maven.org/maven2/org/glassfish/main/distributions/glassfish/maven-metadata.xml | grep -oP '<version>\K8\.0\.[0-9]+(?=</version>)' | sort -V | tail -1)
CJ_VER=$(curl -s https://repo1.maven.org/maven2/com/mysql/mysql-connector-j/maven-metadata.xml | grep -oP '<version>\K9\.[0-9.]+(?=</version>)' | sort -V | tail -1)
curl -fLo /tmp/glassfish.zip https://repo1.maven.org/maven2/org/glassfish/main/distributions/glassfish/$GF_VER/glassfish-$GF_VER.zip
sudo unzip -q /tmp/glassfish.zip -d /opt
sudo useradd --system --home /opt/glassfish8 --shell /usr/sbin/nologin glassfish
sudo chown -R glassfish: /opt/glassfish8
sudo -u glassfish curl -fsLo /opt/glassfish8/glassfish/domains/domain1/lib/mysql-connector-j-$CJ_VER.jar \
  https://repo1.maven.org/maven2/com/mysql/mysql-connector-j/$CJ_VER/mysql-connector-j-$CJ_VER.jar

alias gf='sudo -u glassfish -H /opt/glassfish8/bin/asadmin'
gf start-domain domain1
gf change-admin-password        # contraseña actual vacía; elige una fuerte
gf login

# Solo en localhost
for l in http-listener-1 http-listener-2 admin-listener; do
  gf set configs.config.server-config.network-config.network-listeners.network-listener.$l.address=127.0.0.1
done

# Contraseña de la base como password alias (no queda en texto plano)
sudo cat /etc/ids/bd.clave
gf create-password-alias ids-bd        # pega la contraseña
sed 's/value="CambiaEstaClave_2026"/value="${ALIAS=ids-bd}"/' /opt/ids/src/deploy/glassfish/glassfish-resources.xml \
  | sudo -u glassfish tee /tmp/ids-resources.xml > /dev/null
gf restart-domain domain1
gf add-resources /tmp/ids-resources.xml && sudo rm /tmp/ids-resources.xml
gf ping-connection-pool idsPool
gf stop-domain domain1
```

Servicio de systemd (`/etc/systemd/system/glassfish.service`):

```ini
[Unit]
Description=Eclipse GlassFish 8 (ideacom IDS)
After=network.target mysql.service
Requires=mysql.service

[Service]
Type=simple
User=glassfish
Group=glassfish
Environment=JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
ExecStart=/opt/glassfish8/bin/asadmin start-domain --verbose domain1
ExecStop=/opt/glassfish8/bin/asadmin stop-domain domain1
Restart=on-failure
TimeoutStartSec=300

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now glassfish
```

## 6. Compilar y desplegar

```bash
cd /opt/ids/src
mvn -B clean package                       # 55 pruebas, BUILD SUCCESS
REL=/opt/ids/releases/v1.1.0 && mkdir -p $REL
cp ids-api/target/ids-api.war ids-web/target/ids-web.war ids-agente/target/ids-agente.jar $REL/
gf deploy --force=true $REL/ids-api.war
gf deploy --force=true $REL/ids-web.war
```

![Compilación con BUILD SUCCESS y despliegue de los WAR en GlassFish (versión Beta)](imagenes/aws-03-compilar-desplegar.png)

También puedes descargar los WAR ya compilados del [release v1.1.0](https://github.com/AL07075185/ideacom-ids/releases/tag/v1.1.0).

## 7. Nginx y HTTPS

```bash
sudo apt -y install nginx certbot python3-certbot-nginx
sudo rm -f /etc/nginx/sites-enabled/default
sudo cp /opt/ids/src/deploy/nginx/ids.conf /opt/ids/src/deploy/nginx/ids-proxy-headers.inc /etc/nginx/conf.d/
sudo tee /etc/nginx/conf.d/00-seguridad.conf > /dev/null <<'EOF'
server_tokens off;
add_header X-Content-Type-Options    "nosniff" always;
add_header X-Frame-Options           "SAMEORIGIN" always;
add_header Referrer-Policy           "strict-origin-when-cross-origin" always;
add_header Strict-Transport-Security "max-age=31536000" always;
EOF
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d ids.ideacom.mx --redirect --agree-tos -m tu-correo@empresa.com
```

La configuración de Nginx se valida con `nginx -t` antes de pedir el certificado:

![Configuración de Nginx validada](imagenes/aws-04-nginx.png)

Después, Certbot emite el certificado y lo instala en Nginx:

![Certificado de Let's Encrypt emitido e instalado en Nginx](imagenes/aws-05-certbot.png)

Certbot agrega el bloque HTTPS, la redirección de HTTP a HTTPS y la renovación automática (`certbot.timer`).

## 8. Antes de abrir el sistema a los usuarios

En el panel (`https://ids.ideacom.mx`), con el administrador de prueba:

1. Crea tu **usuario administrador real** y entra con él.
2. **Desactiva** `admin@domain.local` (y cámbiale la contraseña).
3. En *Administración → Sitios*, renombra el sitio de prueba y **regenera el código de alta**: `IDS-DEMO-2026` es público.

## 9. Respaldos

```bash
sudo tee /usr/local/bin/ids-respaldo.sh > /dev/null <<'EOF'
#!/bin/bash
set -euo pipefail
DIR=/var/backups/ids; mkdir -p "$DIR" && chmod 700 "$DIR"
mysqldump --single-transaction --databases ideacom_ids | gzip > "$DIR/ideacom_ids-$(date -u +%Y%m%d-%H%M).sql.gz"
find "$DIR" -name 'ideacom_ids-*.sql.gz' -mtime +14 -delete
EOF
sudo chmod 700 /usr/local/bin/ids-respaldo.sh
echo '30 9 * * * root /usr/local/bin/ids-respaldo.sh' | sudo tee /etc/cron.d/ids-respaldo
```

Además, activa los **snapshots automáticos** de la instancia en Lightsail.

## 10. Actualizar a una versión nueva

```bash
sudo /usr/local/bin/ids-respaldo.sh
cd /opt/ids/src && git fetch --depth 1 origin tag vX.Y.Z && git checkout vX.Y.Z
mvn -B clean package
REL=/opt/ids/releases/vX.Y.Z && mkdir -p $REL && cp ids-api/target/*.war ids-web/target/*.war ids-agente/target/*.jar $REL/
gf deploy --force=true $REL/ids-api.war && gf deploy --force=true $REL/ids-web.war
```

Los agentes **no se reinstalan**: se reconectan solos en cuanto el servidor vuelve. Para regresar a la versión anterior, despliega los WAR de su carpeta en `/opt/ids/releases/`.

## Verificación

```bash
systemctl is-active mysql glassfish nginx
sudo ss -tlnp | grep -E ':(3306|8080|4848) '      # todos en 127.0.0.1
curl -sI https://ids.ideacom.mx/ids-web/ | head -1  # HTTP/1.1 200
curl -s -o /dev/null -w '%{http_code}\n' https://ids.ideacom.mx/asadmin   # 404
```
