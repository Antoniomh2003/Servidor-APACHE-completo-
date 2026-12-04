# 🚀 Infraestructura Web de Alta Disponibilidad en AWS EC2: HAProxy, Varnish, Apache y Nginx

<p align="center">
  <img src="https://img.shields.io/badge/HAProxy-HTTPS_Endurecido-blue?style=for-the-badge&logo=haproxy&logoColor=white" alt="HAProxy" />
  <img src="https://img.shields.io/badge/Varnish-7.7_Cache_%26_LB-0096D6?style=for-the-badge&logo=fastly&logoColor=white" alt="Varnish 7.7" />
  <img src="https://img.shields.io/badge/Apache-2.4-D22128?style=for-the-badge&logo=apache&logoColor=white" alt="Apache 2.4" />
  <img src="https://img.shields.io/badge/Nginx-1.26-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx 1.26" />
  <img src="https://img.shields.io/badge/Debian-13_Trixie-A81D33?style=for-the-badge&logo=debian&logoColor=white" alt="Debian 13" />
  <img src="https://img.shields.io/badge/Cloud-AWS_EC2-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS EC2" />
</p>

Repositorio de documentación técnica y guías paso a paso para el despliegue de una **arquitectura web multicapa en producción** sobre **AWS EC2 (Debian 13 Trixie)**. El proyecto evoluciona desde un servidor **Apache** básico con dominio DDNS hasta una pila completa con **terminación TLS endurecida en HAProxy (CA propia)**, **aceleración RAM, Grace Mode y balanceo Round-Robin en Varnish 7.7**, backends duales (**Apache 2.4 + Nginx 1.26**), **auditoría de IPs reales (`mod_remoteip`)**, **monitorización en vivo con GoAccess** y **pruebas de carga con ApacheBench (`ab`)**.

---

## 🗺️ Arquitectura Final del Sistema

```mermaid
flowchart LR
    User["👤 Cliente / Navegador<br/>(con ASIR Root CA)"] -->|"HTTP :80 → 301<br/>HTTPS :443 (TLS 1.2/1.3 + HSTS)"| SG["🛡️ AWS Security Group<br/>(22, 80, 443)"]
    SG --> HAProxy["🔐 HAProxy<br/>Terminación TLS + Cabeceras Seguridad"]
    HAProxy -->|"HTTP interno + X-Forwarded-For"| Varnish["⚡ Varnish 7.7 (127.0.0.1:6081)<br/>Caché RAM · Grace Mode · Round-Robin"]
    Varnish -->|"Nodo 1 + Sonda Salud"| Apache["🟠 Apache 2.4 (127.0.0.1:8080)<br/>/var/www/html · mod_remoteip"]
    Varnish -->|"Nodo 2 + Sonda Salud"| Nginx["🟢 Nginx 1.26 (127.0.0.1:8081)<br/>/var/www/nginx"]
    Apache -->|"access.log (IP Real)"| GoAccess["📊 GoAccess<br/>Dashboard WebSocket :7890"]
```

### 📌 Mapa de Puertos de la Arquitectura Final

| Servicio | Rol | Dirección y Puerto | Exposición |
| :--- | :--- | :---: | :--- |
| **🔐 HAProxy** | Terminación HTTPS (TLS 1.2/1.3) y redirección 301 | `0.0.0.0:80` y `0.0.0.0:443` | 🌐 Público (AWS Security Group) |
| **⚡ Varnish 7.7** | Proxy inverso, caché RAM, Grace Mode y balanceador | `127.0.0.1:6081` | 🔒 Solo local (interno) |
| **🟠 Apache 2.4** | Backend Nodo 1 (`/var/www/html`) | `127.0.0.1:8080` | 🔒 Solo local (interno) |
| **🟢 Nginx 1.26** | Backend Nodo 2 (`/var/www/nginx`) | `127.0.0.1:8081` | 🔒 Solo local (interno) |
| **📊 GoAccess** | Analizador de logs en tiempo real (WebSockets) | `0.0.0.0:7890` *(opcional)* | ⚠️ Restringido / bajo demanda |

---

## 📚 Índice de Guías del Proyecto (Orden Evolutivo)

El repositorio está organizado por fases progresivas. Cada guía documenta su arquitectura, configuración completa, pruebas de verificación y resolución de problemas reales:

| Fase | Módulo | Guía | Resumen |
| :---: | :--- | :--- | :--- |
| **T1** | 🔬 **Anatomía de HTTP (Criterio `a`)** | **[t1_anatomia_http.md](./t1_anatomia_http.md)** | 6 pruebas `curl` reales, captura `tcpdump` (handshake TCP + keep-alive), respuestas razonadas (Host, 304, SNI, HTTP/3) y comparativa Apache vs. Nginx. |
| **T2** | ⚙️ **Apache y Nginx: VHosts, `location` y URLs (Criterios `b, c, d`)** | **[t2_apache_nginx_vhosts_urls.md](./t2_apache_nginx_vhosts_urls.md)** | Endurecimiento `ServerTokens`/`server_tokens`, VirtualHosts por nombre y puerto, `return 444`, ejercicio `location` y mapeo de URLs. |
| **1** | 🟠 **Base AWS + Apache + DDNS** | *(En este mismo `README.md`)* | Despliegue inicial en AWS EC2, SSH con `.pem`, Apache 2.4, dominio No-IP y HTTPS inicial con Certbot. |
| **2** | ⚡ **Aceleración con Varnish** | **[varnish.md](./varnish.md)** | Integración de Varnish 7.7 delante de Apache (`:80` → `:8080`), cabeceras `X-Varnish`/`Age` y `varnishstat`. |
| **3** | 🛡️ **Alta Disponibilidad** | **[grace_mode_varnish_alta_disponibilidad.md](./grace_mode_varnish_alta_disponibilidad.md)** | Sondas médicas (*probes*) y **Grace Mode** para servir la web desde RAM (`200 OK`) aunque caiga el backend. |
| **4** | 🧪 **Pruebas de Carga (`ab`)** | **[benchmark_varnish_vs_apache.md](./benchmark_varnish_vs_apache.md)** | Benchmark comparativo Apache directo vs. Varnish (hasta 30.000 peticiones y 2.500 conexiones concurrentes). |
| **5** | 🕵️‍♂️ **Auditoría de Logs (IP Real)** | **[logs_ip_real_mod_remoteip.md](./logs_ip_real_mod_remoteip.md)** | Configuración de `X-Forwarded-For` y `mod_remoteip` (`%a`) para registrar la IP real del cliente tras el proxy. |
| **6** | 📊 **Monitorización en Vivo** | **[monitorizacion_goaccess_apache.md](./monitorizacion_goaccess_apache.md)** | Dashboard interactivo **GoAccess** con WebSockets y bypass de caché en Varnish para `/stats.html`. |
| **7** | ⚖️ **Balanceo Apache + Nginx** | **[guia_balanceo_varnish_apache_nginx.md](./guia_balanceo_varnish_apache_nginx.md)** | Varnish `directors.round_robin()` repartiendo tráfico y failover automático entre Apache (`:8080`) y Nginx (`:8081`). |
| **8** | 🔐 **CA Propia y HTTPS en HAProxy** | **[guia_ca_propia_haproxy_https.md](./guia_ca_propia_haproxy_https.md)** | PKI con `ASIR Root CA` (RSA 4096, SAN, 397 días) y HAProxy endurecido (TLS 1.2/1.3, HSTS, `no-tls-tickets`) delante de Varnish (`:6081`). |

---

## 🚀 Fase 1: Despliegue Base en AWS EC2 (SSH, Apache, DDNS y Certbot)

> [!NOTE]
> Esta primera fase establece el servidor base con **Apache** escuchando en `:80`/`:443` y certificado público de **Let's Encrypt**. En fases posteriores ([Fase 2](./varnish.md), [Fase 7](./guia_balanceo_varnish_apache_nginx.md) y [Fase 8](./guia_ca_propia_haproxy_https.md)), Apache pasa al puerto interno `127.0.0.1:8080` detrás de **Varnish** y **HAProxy**.

### 🔑 1. Conexión Segura por SSH mediante Clave Asimétrica (`.pem`)

AWS utiliza autenticación por clave pública/privada en lugar de contraseñas tradicionales para blindar el acceso a las instancias.

```bash
# Otorgar permisos exclusivos de lectura al propietario
chmod 400 ~/.ssh/ClaveMontano.pem

# Conectar a la instancia EC2 (usuario 'admin' en Debian oficial de AWS)
ssh -i ~/.ssh/ClaveMontano.pem admin@<IP_PUBLICA_O_DNS_AWS>
```

---

### ⚙️ 2. Instalación de Apache y Despliegue de la Landing Page

```bash
sudo apt update
sudo apt install -y apache2
sudo systemctl enable --now apache2
sudo systemctl status apache2
```

La raíz de documentos por defecto es `/var/www/html`:

1. **Copia de seguridad del archivo por defecto:**
   ```bash
   sudo cp /var/www/html/index.html /var/www/html/index.html.debian.bak
   ```
2. **Landing page desplegada:**
   * Diseño *Dark & Glassmorphism* con panel de telemetría (IP, servidor web, kernel y cifrado), simulador de consola y medidor de latencia (RTT) en tiempo real.
3. **Ajuste de propietario y permisos:**
   ```bash
   sudo chown www-data:www-data /var/www/html/index.html
   sudo chmod 644 /var/www/html/index.html
   ```

---

### 🌐 3. Dominio Dinámico (No-IP DDNS) y VirtualHost en Apache

Se vinculó el dominio dinámico gratuito **`chippermeadow882.ddns.net`** y se creó su VirtualHost en `/etc/apache2/sites-available/chippermeadow882.ddns.net.conf`:

```apache
<VirtualHost *:80>
    ServerName chippermeadow882.ddns.net
    ServerAdmin admin@chippermeadow882.ddns.net
    DocumentRoot /var/www/html

    ErrorLog ${APACHE_LOG_DIR}/chippermeadow882_error.log
    CustomLog ${APACHE_LOG_DIR}/chippermeadow882_access.log combined
</VirtualHost>
```

Habilitación del sitio, desactivación del sitio por defecto y recarga:

```bash
sudo a2ensite chippermeadow882.ddns.net.conf
sudo a2dissite 000-default.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

---

### 🔒 4. Certificado HTTPS Inicial con Certbot (Let's Encrypt)

Para pruebas públicas en Internet con dominio real (antes de migrar la terminación TLS a **HAProxy con CA propia** en la [Fase 8](./guia_ca_propia_haproxy_https.md)):

```bash
sudo apt update
sudo apt install -y certbot python3-certbot-apache
sudo certbot --apache -d chippermeadow882.ddns.net
```

> [!NOTE]
> **¿Qué realiza Certbot automáticamente?**
> 1. Ejecuta el reto **ACME HTTP-01** para validar la propiedad del dominio.
> 2. Guarda los certificados en `/etc/letsencrypt/live/chippermeadow882.ddns.net/`.
> 3. Crea el VirtualHost SSL (`chippermeadow882.ddns.net-le-ssl.conf`) en el puerto `443` y fuerza la redirección `301` de HTTP a HTTPS.
> 4. Activa el temporizador `certbot.timer` para renovar el certificado antes de sus 90 días de validez.

---

## 🛠️ Problemas Encontrados en Fase 1 y Cómo se Resolvieron

### ⚠️ 1. No-IP apuntaba a la IP del router local en vez de a AWS
* **Causa:** Al crear el host en No-IP desde el navegador, el portal asigna por defecto la IP pública de tu conexión doméstica.
* **Solución:** Entrar en `noip.com` → *Dynamic DNS* → editar el campo *IP / Target* con la IP pública de la instancia EC2 y esperar 1–2 minutos a la propagación DNS.

### ⚠️ 2. Conflicto de prioridad con `000-default.conf`
* **Causa:** Apache carga los VirtualHosts en orden alfabético; `000-default.conf` capturaba el puerto `80` antes que `chippermeadow882.ddns.net.conf`.
* **Solución:** Deshabilitar el sitio por defecto (`sudo a2dissite 000-default.conf && sudo systemctl reload apache2`).

### ⚠️ 3. Aviso de certificado o ausencia del icono de candado en Chrome
* **Causa:** Chrome reemplazó el candado por el icono de ajustes (`🎛️`), y acceder por IP (`https://<IP>`) genera aviso si el certificado solo incluye el dominio en el campo SAN.
* **Solución:** Acceder por el dominio (o incluir la IP en el campo `SAN` del certificado, como se hace en la [Fase 8](./guia_ca_propia_haproxy_https.md)) y verificar los detalles en el icono de ajustes del navegador.

### ⚠️ 4. Cambio de IP pública al reiniciar la instancia EC2
* **Causa:** Sin una **Elastic IP**, AWS libera la IP pública cada vez que la instancia se detiene (*Stop*) y asigna una nueva al arrancar (*Start*).
* **Solución:** Actualizar el registro en No-IP o asociar una **Elastic IP** gratuita (mientras permanezca asociada a una instancia en ejecución) desde *EC2 → Network & Security → Elastic IPs*.

---

## 🛡️ Reglas del Security Group de AWS

| Tipo | Protocolo | Puerto | Origen | Descripción |
| :--- | :---: | :---: | :--- | :--- |
| **SSH** | TCP | `22` | Tu IP *(recomendado)* | Acceso de administración remota |
| **HTTP** | TCP | `80` | `0.0.0.0/0` | Entrada web (redirigida `301` a HTTPS por HAProxy) |
| **HTTPS** | TCP | `443` | `0.0.0.0/0` | Acceso web cifrado (HAProxy TLS 1.2/1.3) |
| **WebSocket** *(opcional)* | TCP | `7890` | Tu IP | Streaming en vivo del dashboard GoAccess |

> [!IMPORTANT]
> Los puertos internos **`6081` (Varnish)**, **`8080` (Apache)** y **`8081` (Nginx)** permanecen **cerrados al exterior** en el Security Group y enlazados únicamente a `127.0.0.1` para obligar a que todo el tráfico pase por HAProxy.

---

## 🧰 Chuleta Rápida de Comandos de Toda la Pila

```bash
# Ver todos los puertos activos de la arquitectura completa
sudo ss -tulpn | grep -E "haproxy|varnish|apache2|nginx"

# Validar sintaxis de los 4 servicios antes de recargar
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
sudo varnishd -C -f /etc/varnish/default.vcl > /dev/null && echo "Varnish OK"
sudo apache2ctl configtest
sudo nginx -t

# Estado de los servicios y salud de backends en Varnish
sudo systemctl status haproxy varnish apache2 nginx --no-pager
sudo varnishadm backend.list

# Ver VirtualHosts de Apache y estado de certificados Let's Encrypt
sudo apache2ctl -S
sudo certbot certificates
sudo certbot renew --dry-run

# Ver logs en tiempo real
sudo tail -f /var/log/apache2/chippermeadow882_access.log /var/log/apache2/chippermeadow882_error.log
sudo tail -f /var/log/nginx/access.log /var/log/nginx/error.log
```
