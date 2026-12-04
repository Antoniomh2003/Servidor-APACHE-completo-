# 🔐 Fase 8: CA Propia (PKI), Certificados y HTTPS Endurecido con HAProxy + Varnish

> ⬅️ [Volver al índice principal (README.md)](./README.md) · ⬅️ Anterior: [Fase 7 — Balanceo con Varnish entre Apache y Nginx](./guia_balanceo_varnish_apache_nginx.md)

Guía completa sobre **Autoridades Certificadoras (CA)**, emisión de certificados propios según estándares modernos y despliegue de **HTTPS endurecido en HAProxy** delante de **Varnish**, **Apache** y **Nginx** en **AWS EC2**.

---

## 🧠 1. Conceptos Clave: CA Propia vs. Autofirmado vs. Let's Encrypt

Antes de tocar comandos, conviene tener cristalina la diferencia entre estos tres tipos de certificados:

| Tipo de Certificado | ¿Quién lo firma? | ¿Confía el navegador por defecto? | ¿Cuándo se usa? |
| :--- | :--- | :---: | :--- |
| **📄 Autofirmado simple** | El propio servidor a sí mismo | ❌ No *(aviso de peligro)* | Pruebas rápidas temporales |
| **🏛️ Firmado por tu CA Propia (`ASIR Root CA`)** | Tu propia Autoridad Certificadora privada | ⚠️ Solo si instalas tu `asir-root-ca.crt` en el equipo/navegador | Intranets, aulas, empresas y laboratorios (práctica **T4**) |
| **🌍 CA Pública (`Let's Encrypt`, DigiCert...)** | Una entidad reconocida mundialmente | ✅ Sí, en cualquier móvil o PC del mundo | Webs públicas en Internet con dominio real |

> [!NOTE]
> **¿Por qué me sale "No es seguro" con mi certificado si está bien hecho?**  
> Los navegadores traen preinstalada una lista cerrada de CAs públicas. Como **`ASIR Root CA`** la has creado tú, ningún navegador la conoce hasta que importes manualmente el archivo público `asir-root-ca.crt` en su almacén de **Autoridades**.

---

## 🗺️ 2. Arquitectura Final Completa en AWS EC2

```mermaid
flowchart LR
    User["👤 Navegador (con ASIR Root CA)"] -->|"HTTP :80 ──▶ 301 HTTPS :443"| HAProxy["🛡️ HAProxy (HTTPS Endurecido TLS 1.2/1.3 + HSTS)"]
    HAProxy -->|"HTTP interno"| Varnish["⚡ Varnish 7.7 (127.0.0.1:6081 · Round Robin)"]
    Varnish -->|"Peticiones impares"| Apache["🟠 Apache 2.4 (127.0.0.1:8080)"]
    Varnish -->|"Peticiones pares"| Nginx["🟢 Nginx 1.26 (127.0.0.1:8081)"]
```

---

## 🏛️ 3. Parte A: Crear tu Propia CA y Firmar el Certificado (PKI)

### 📁 Paso 1: Crear la CA Raíz (`ASIR Root CA` — RSA 4096, 10 años)

```bash
mkdir -p ~/pki/ca ~/pki/server
cd ~/pki/ca

# 1. Generar clave privada RSA 4096 y protegerla (solo lectura/escritura para ti)
openssl genrsa -out asir-root-ca.key 4096
chmod 600 asir-root-ca.key

# 2. Generar certificado raíz autofirmado (validez 10 años = 3650 días)
openssl req -x509 -new -nodes \
  -key asir-root-ca.key \
  -sha256 -days 3650 \
  -subj "/C=ES/O=ASIR/CN=ASIR Root CA" \
  -out asir-root-ca.crt
```

---

### ✍️ Paso 2: Generar Clave + CSR del Servidor y Firmarlo (SAN + `serverAuth` + 397 días)

> [!TIP]
> **Buena práctica de seguridad:** La clave privada del servidor (`server.key`) **nunca viaja a la CA**; solo se envía la petición de firma (**CSR**). Además, los navegadores modernos exigen el campo **SAN (`Subject Alternative Name`)** y una validez máxima de **397 días**.

```bash
cd ~/pki/server

# 1. Clave privada del servidor
openssl genrsa -out server.key 2048
chmod 600 server.key

# 2. Crear CSR (Certificate Signing Request)
openssl req -new \
  -key server.key \
  -subj "/C=ES/O=ASIR/CN=chippermeadow882.ddns.net" \
  -out server.csr

# 3. Definir extensiones X.509 (SAN con DNS e IP + serverAuth)
cat << 'EOF' > server.ext
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[alt_names]
DNS.1 = chippermeadow882.ddns.net
IP.1 = 54.145.221.174
EOF

# 4. Firmar el CSR con tu ASIR Root CA (397 días, SHA-256)
openssl x509 -req \
  -in server.csr \
  -CA ~/pki/ca/asir-root-ca.crt \
  -CAkey ~/pki/ca/asir-root-ca.key \
  -CAcreateserial \
  -out server.crt \
  -days 397 -sha256 \
  -extfile server.ext
```

---

### ✅ Paso 3: Verificar el Certificado y la Cadena de Confianza

```bash
# Ver sujeto, emisor, fechas y SAN
openssl x509 -in ~/pki/server/server.crt -noout -subject -issuer -dates -ext subjectAltName

# Verificar que la firma de nuestra CA es válida
openssl verify -CAfile ~/pki/ca/asir-root-ca.crt ~/pki/server/server.crt
```
Salida esperada:
```text
subject=C=ES, O=ASIR, CN=chippermeadow882.ddns.net
issuer=C=ES, O=ASIR, CN=ASIR Root CA
X509v3 Subject Alternative Name:
    DNS:chippermeadow882.ddns.net, IP Address:54.145.221.174
/home/admin/pki/server/server.crt: OK
```

---

## 🛡️ 4. Parte B: Desplegar HAProxy con HTTPS Endurecido delante de Varnish

### 📦 Paso 1: Instalar HAProxy y mover Varnish al puerto interno `6081`

```bash
sudo apt update && sudo apt install -y haproxy
```

Editamos `/usr/lib/systemd/system/varnish.service` para cambiar `-a :80 \` por `-a 127.0.0.1:6081 \`, recargamos y reiniciamos Varnish:

```bash
sudo systemctl daemon-reload
sudo systemctl restart varnish
sudo ss -tulpn | grep varnish   # Debe mostrar 127.0.0.1:6081
```

### 🔓 Paso 2: Liberar el puerto `443` de Apache y crear el `.pem` de HAProxy

HAProxy necesita la cadena completa (`server.crt` + `asir-root-ca.crt`) y la clave privada (`server.key`) en un **único archivo `.pem`**:

```bash
# Liberar puerto 443 de Apache
sudo a2dissite chippermeadow882.ddns.net-le-ssl.conf
sudo a2dismod ssl
sudo systemctl restart apache2

# Crear el .pem combinado para HAProxy
sudo mkdir -p /etc/haproxy/certs
cat /home/admin/pki/server/server.crt /home/admin/pki/ca/asir-root-ca.crt /home/admin/pki/server/server.key | sudo tee /etc/haproxy/certs/asir-server.pem > /dev/null
sudo chmod 600 /etc/haproxy/certs/asir-server.pem
```

### ⚙️ Paso 3: Configuración Endurecida de `/etc/haproxy/haproxy.cfg`

Añadimos al final de `/etc/haproxy/haproxy.cfg`:

```haproxy
frontend http_front
    bind *:80
    bind *:443 ssl crt /etc/haproxy/certs/asir-server.pem ssl-min-ver TLSv1.2 no-tls-tickets
    http-request redirect scheme https code 301 unless { ssl_fc }
    default_backend varnish_back

backend varnish_back
    option forwardfor
    http-response set-header X-Proxy "HAProxy-SSL"
    http-response set-header Strict-Transport-Security "max-age=31536000; includeSubDomains"
    http-response set-header X-Content-Type-Options "nosniff"
    http-response set-header X-Frame-Options "SAMEORIGIN"
    http-response set-header Referrer-Policy "strict-origin-when-cross-origin"
    server varnish1 127.0.0.1:6081 check
```

Validamos y reiniciamos:
```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
sudo systemctl restart haproxy
```

---

### 📋 Justificación de las Medidas de Endurecimiento (CCN-CERT BP/07 & Mozilla Intermediate)

| Medida Aplicada | Configuración en HAProxy | ¿Por qué es necesaria? |
| :--- | :--- | :--- |
| **Solo TLS 1.2 / 1.3** | `ssl-min-ver TLSv1.2` | Bloquea protocolos obsoletos y vulnerables (SSLv3, TLS 1.0 y 1.1) |
| **Sin Tickets de Sesión** | `no-tls-tickets` | Garantiza **Perfect Forward Secrecy (PFS)** evitando que una clave de ticket robada descifre sesiones pasadas |
| **Redirección 301** | `redirect scheme https code 301` | Impide que los usuarios naveguen en texto plano por el puerto `80` |
| **HSTS** | `Strict-Transport-Security` | Obliga al navegador a recordar usar siempre HTTPS durante 1 año (mitiga ataques *SSL Stripping*) |
| **Cabeceras de Seguridad** | `nosniff`, `SAMEORIGIN`, `Referrer-Policy` | Previenen ataques de *MIME sniffing*, *Clickjacking* y fuga de URLs internas |

---

## 💻 5. Instalar `ASIR Root CA` en el Cliente (Quitar el Aviso del Navegador)

En una terminal de **tu equipo local** (no en AWS):

```bash
# 1. Descargar SOLO el certificado público de la CA (nunca la .key)
scp -i ~/.ssh/ClaveMontano.pem admin@54.145.221.174:~/pki/ca/asir-root-ca.crt ~/Descargas/asir-root-ca.crt

# 2. Instalar en el almacén del sistema Linux (para curl y apps del sistema)
sudo cp ~/Descargas/asir-root-ca.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates
```

* **En Firefox:** *Ajustes → Privacidad y seguridad → Certificados → Ver certificados → Autoridades → Importar* → selecciona `asir-root-ca.crt` → marca **«Confiar en esta CA para identificar sitios web»**.
* **En Chrome/Chromium:** *Configuración → Privacidad y seguridad → Seguridad → Gestionar certificados → Autoridades → Importar* → selecciona `asir-root-ca.crt` → marca confiar para sitios web.
* **Importante:** Cierra **todas** las ventanas del navegador y vuélvelo a abrir para limpiar la caché TLS.

---

## 🧪 6. Batería de Pruebas de Verificación

```bash
# 1. TLS 1.1 DEBE FALLAR ❌
echo | openssl s_client -connect 54.145.221.174:443 -tls1_1 2>&1 | grep -iE "Protocol|error|alert"

# 2. TLS 1.3 DEBE FUNCIONAR ✅
echo | openssl s_client -connect 54.145.221.174:443 -tls1_3 2>&1 | grep -iE "Protocol|Cipher"

# 3. HTTP debe devolver 301 hacia HTTPS ✅
curl -s -I http://54.145.221.174 | head -n 5

# 4. HTTPS debe devolver HSTS + HAProxy-SSL + Varnish + Apache/Nginx ✅
# (Sin '-k' una vez instalada asir-root-ca.crt en tu sistema; añade '-k' si pruebas antes de instalarla)
curl -s -I https://54.145.221.174 | grep -iE "HTTP/|Server:|X-Proxy:|X-Backend:|Strict-Transport-Security:|Via:"
```

---

## 🛠️ 7. Problemas Reales Encontrados y Cómo los Resolvimos

### ⚠️ 1. Varnish seguía en el puerto `80` tras editar `varnish.service`
* **Causa:** Un `:` de más delante de la IP (`-a :127.0.0.1:6081` en lugar de `-a 127.0.0.1:6081`).
* **Solución:** Quitar el `:` inicial, ejecutar `sudo systemctl daemon-reload` y `sudo systemctl restart varnish`.

### ⚠️ 2. `systemctl restart apache2` pedía contraseña (`AUTHENTICATING FOR org.freedesktop.systemd1`)
* **Causa:** Ejecutar `systemctl` sin `sudo`. En AWS el usuario `admin` no tiene contraseña interactiva, sino `sudo` sin contraseña.
* **Solución:** Cancelar con `Ctrl + C` y ejecutar siempre con `sudo systemctl ...`.

### ⚠️ 3. `No such file or directory: /root/pki/...` al usar `sudo bash -c 'cat ~/pki/...'`
* **Causa:** Al usar `~` dentro de comillas simples bajo `sudo`, Bash lo expandió como `/root` en vez de `/home/admin`.
* **Solución:** Usar la ruta absoluta `/home/admin/pki/...` o hacer `cat ~/pki/... | sudo tee /etc/haproxy/certs/asir-server.pem > /dev/null`.

### ⚠️ 4. El navegador seguía mostrando "No es seguro"
* **Causa:** El certificado está firmado por nuestra CA privada (`ASIR Root CA`), no por una CA pública reconocida.
* **Solución:** Instalar `asir-root-ca.crt` en la pestaña **Autoridades** del navegador y reiniciarlo, o bien usar el certificado de **Let's Encrypt** si queremos acceso público sin avisos desde cualquier dispositivo del mundo.

---

## 🧰 8. Chuleta Rápida de Comandos

```bash
# Ver puertos de toda la cadena (HAProxy :80/:443, Varnish :6081, Apache :8080, Nginx :8081)
sudo ss -tulpn | grep -E "haproxy|varnish|apache2|nginx"

# Validar configuración de HAProxy antes de reiniciar
sudo haproxy -c -f /etc/haproxy/haproxy.cfg

# Ver qué certificado está entregando el puerto 443
echo | openssl s_client -connect 54.145.221.174:443 2>/dev/null | openssl x509 -noout -issuer -subject -dates

# Ver estado de salud de los backends en Varnish
sudo varnishadm backend.list
```
