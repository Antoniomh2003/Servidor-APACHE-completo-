# ⚖️ Fase 7: Balanceo de Carga con Varnish 7.7 entre Apache y Nginx en AWS EC2

> ⬅️ [Volver al índice principal (README.md)](./README.md) · ⬅️ Anterior: [Fase 6 — Monitorización con GoAccess](./monitorizacion_goaccess_apache.md) · ➡️ Siguiente: [Fase 8 — CA Propia y HTTPS Endurecido con HAProxy](./guia_ca_propia_haproxy_https.md)

Guía paso a paso para convertir **Varnish Cache 7.7** en un **balanceador de carga (Load Balancer) con alta disponibilidad**, repartiendo el tráfico automáticamente mediante **Round Robin** entre **Apache 2.4** y **Nginx 1.26** en **Amazon Web Services (AWS)**.

> [!NOTE]
> En esta fase Varnish escucha en el puerto `80`. En la siguiente ([Fase 8 — CA Propia y HAProxy](./guia_ca_propia_haproxy_https.md)), añadimos **HAProxy** en `:80` y `:443` para terminación HTTPS endurecida y movemos Varnish al puerto interno `127.0.0.1:6081`.

---

## 🗺️ Arquitectura del Balanceo de Carga

```mermaid
flowchart LR
    User["👤 Cliente / Navegador"] -->|"HTTP / Puerto 80"| Varnish["⚡ Varnish 7.7 (Balanceador Round Robin)"]
    Varnish -->|"Petición 1, 3, 5... + Sonda Salud"| Apache["🟠 Apache 2.4 (127.0.0.1:8080)"]
    Varnish -->|"Petición 2, 4, 6... + Sonda Salud"| Nginx["🟢 Nginx 1.26 (127.0.0.1:8081)"]
    Apache --> DirA["📁 /var/www/html/index.html"]
    Nginx --> DirN["📁 /var/www/nginx/index.html"]
```

### 🔄 Flujo Round Robin en Vivo

```mermaid
sequenceDiagram
    autonumber
    actor Cliente as 👤 Navegador (F5)
    participant Varnish as ⚡ Varnish (:80)
    participant Apache as 🟠 Apache (:8080)
    participant Nginx as 🟢 Nginx (:8081)

    Cliente->>Varnish: Petición #1 (GET /)
    Varnish->>Apache: Redirige al Nodo 1
    Apache-->>Varnish: 200 OK (HTML Naranja/Índigo)
    Varnish-->>Cliente: Respuesta + Header "X-Backend: apache"

    Cliente->>Varnish: Petición #2 (GET /)
    Varnish->>Nginx: Redirige al Nodo 2
    Nginx-->>Varnish: 200 OK (HTML Verde Esmeralda)
    Varnish-->>Cliente: Respuesta + Header "X-Backend: nginx"
```

---

## 🏗️ 1. Mapa de Puertos y Directorios

Para evitar conflictos de puertos y poder diferenciar visualmente qué servidor responde en cada recarga (`F5`), cada servicio ocupa su propio puerto interno y su propia carpeta web:

| Servicio | Rol | Dirección y Puerto | Directorio Raíz | Identificador Visual |
| :--- | :--- | :---: | :--- | :--- |
| **⚡ Varnish 7.7** | Frontend / Balanceador | `0.0.0.0:80` *(Público)* | — *(Proxy Inverso)* | Cabecera `X-Load-Balancer` |
| **🟠 Apache 2.4** | Backend Nodo 1 | `127.0.0.1:8080` *(Interno)* | `/var/www/html` | Tema Índigo / Naranja |
| **🟢 Nginx 1.26** | Backend Nodo 2 | `127.0.0.1:8081` *(Interno)* | `/var/www/nginx` | Tema Verde Esmeralda |

---

## 📁 2. Separar las Webs de Apache y Nginx

Para comprobar a simple vista cuándo responde **Apache** y cuándo responde **Nginx**, creamos un directorio independiente para Nginx y le asignamos su propia página visual:

```bash
# 1. Crear el directorio independiente para Nginx
sudo mkdir -p /var/www/nginx

# 2. Enlazar la guía varnish.md para que el banner funcione en ambos nodos
sudo ln -sf /var/www/html/varnish.md /var/www/nginx/varnish.md

# 3. Ajustar propietario y permisos
sudo chown -R www-data:www-data /var/www/html/index.html /var/www/nginx
sudo chmod 644 /var/www/html/index.html /var/www/nginx/index.html
```

### ⚙️ Configurar Nginx en el puerto `8081` apuntando a `/var/www/nginx`

Editamos el sitio por defecto de Nginx (`/etc/nginx/sites-available/default`):

```nginx
server {
    listen 127.0.0.1:8081 default_server;
    root /var/www/nginx;
    index index.html index.htm;
    server_name _;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Validamos la sintaxis y recargamos Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

## ⚡ 3. Configurar el Balanceador en Varnish (`default.vcl`)

Varnish incluye el módulo nativo **`directors`**, que permite agrupar varios backends y repartir el tráfico mediante algoritmos como `round_robin()`, `random()`, `hash()` o `fallback()`.

### 🛡️ Copia de seguridad antes de editar
```bash
sudo cp /etc/varnish/default.vcl /etc/varnish/default.vcl.bak
```

### 📝 Archivo completo `/etc/varnish/default.vcl`

```vcl
vcl 4.1;

import std;
import directors;

# 🩺 Sonda de salud compartida para vigilar ambos servidores
probe check_backend {
    .url = "/";
    .timeout = 2s;
    .interval = 5s;
    .window = 5;
    .threshold = 3;
}

# 🟠 Backend 1: Apache en puerto 8080
backend apache {
    .host = "127.0.0.1";
    .port = "8080";
    .probe = check_backend;
}

# 🟢 Backend 2: Nginx en puerto 8081
backend nginx {
    .host = "127.0.0.1";
    .port = "8081";
    .probe = check_backend;
}

# ⚖️ Inicializar balanceador Round Robin
sub vcl_init {
    new balanceador = directors.round_robin();
    balanceador.add_backend(apache);
    balanceador.add_backend(nginx);
}

sub vcl_recv {
    # Seleccionar el siguiente backend saludable (Apache <-> Nginx)
    set req.backend_hint = balanceador.backend();

    # Modo Grace: si fallan los backends, servir contenido en caché hasta 1h
    if (!std.healthy(req.backend_hint)) {
        set req.grace = 1h;
    }

    # Desactivar caché temporalmente para ver el balanceo en cada recarga (F5).
    # Para volver a activar la caché en RAM de Varnish, comenta la siguiente línea:
    return (pass);
}

sub vcl_backend_response {
    # Inyectar cabecera HTTP indicando exactamente qué backend respondió
    set beresp.http.X-Backend = beresp.backend.name;
    set beresp.ttl = 2m;
    set beresp.grace = 1h;
}

sub vcl_deliver {
    # Cabecera informativa del balanceador (útil en laboratorio)
    set resp.http.X-Load-Balancer = "Varnish 7.7 Round-Robin";

    # En producción conviene ocultar cabeceras internas para evitar fuga de información:
    # unset resp.http.X-Backend;
    # unset resp.http.X-Varnish;
    # unset resp.http.Via;
}
```

### ✅ Validar y reiniciar Varnish

```bash
# Comprobar que no hay errores de sintaxis en el VCL
sudo varnishd -C -f /etc/varnish/default.vcl > /dev/null

# Reiniciar el servicio para aplicar el balanceador
sudo systemctl restart varnish
```

---

> [!IMPORTANT]
> ### 🧠 ¿Por qué hemos puesto `return (pass);` en `vcl_recv`?
> Por defecto, Varnish guarda la primera respuesta en RAM durante 2 minutos (`beresp.ttl = 2m`). Si la caché estuviera activa, al pulsar `F5` verías siempre la misma página desde la memoria de Varnish y **no verías alternar entre Apache y Nginx**.
> * **Para demostraciones / pruebas de balanceo:** mantén `return (pass);` activo.
> * **Para producción con caché + balanceo:** comenta esa línea (`# return (pass);`) y reinicia Varnish. Así cacheará las páginas estáticas en RAM y balanceará las peticiones nuevas o dinámicas.

---

## 🧪 4. Verificación y Pruebas en Vivo

### 1️⃣ Comprobar la salud de los backends en Varnish
```bash
sudo varnishadm backend.list
```
Salida esperada (ambos nodos y el balanceador en estado **`healthy`**):
```text
Backend name       Admin   Probe   Health    Last change
boot.apache        probe   3/5     healthy   Wed, 02 Dec 2026 07:33:28 GMT
boot.nginx         probe   3/5     healthy   Wed, 02 Dec 2026 07:33:28 GMT
boot.balanceador   probe   2/2     healthy   Wed, 02 Dec 2026 07:33:28 GMT
```

### 2️⃣ Probar la alternancia Round Robin desde terminal
```bash
for i in 1 2 3 4; do
  echo "=== Petición #$i ==="
  curl -s -I http://<IP_PUBLICA_AWS> | grep -iE "^(Server:|X-Backend:|X-Load-Balancer:)"
done
```
Salida real verificada:
```text
=== Petición #1 ===
Server: Apache/2.4.71 (Debian)
X-Backend: apache
X-Load-Balancer: Varnish 7.7 Round-Robin
=== Petición #2 ===
Server: nginx
X-Backend: nginx
X-Load-Balancer: Varnish 7.7 Round-Robin
=== Petición #3 ===
Server: Apache/2.4.71 (Debian)
X-Backend: apache
X-Load-Balancer: Varnish 7.7 Round-Robin
=== Petición #4 ===
Server: nginx
X-Backend: nginx
X-Load-Balancer: Varnish 7.7 Round-Robin
```

### 3️⃣ Prueba de Alta Disponibilidad (Failover automático) 🛡️
¿Qué ocurre si uno de los dos servidores web se cae? ¡Pruébalo!

1. **Detén Nginx a propósito:**
   ```bash
   sudo systemctl stop nginx
   ```
2. **Espera ~10 segundos** a que la sonda `check_backend` detecte la caída y ejecuta:
   ```bash
   sudo varnishadm backend.list
   ```
   Verás que `boot.nginx` pasa a **`sick`**, mientras `boot.apache` sigue **`healthy`**.
3. **Recarga la página en el navegador:** ¡La web **no se cae**! Varnish redirige automáticamente el 100% del tráfico hacia **Apache** hasta que vuelvas a arrancar Nginx (`sudo systemctl start nginx`).

---

## 🛠️ Problemas Comunes y Cómo Resolverlos

### ⚠️ 1. Al recargar la web siempre sale el mismo servidor
* **Causa:** Caché del navegador o de Varnish activa.
* **Solución:** Pulsa **`Ctrl + F5`** (recarga forzada) en el navegador, prueba en modo incógnito o verifica que `return (pass);` esté activo en `/etc/varnish/default.vcl`.

### ⚠️ 2. Error `503 Backend fetch failed`
* **Causa:** Ambos backends (Apache y Nginx) están caídos o sus sondas fallan.
* **Solución:** Comprueba ambos servicios y los puertos en escucha:
  ```bash
  sudo systemctl status apache2 nginx varnish
  sudo ss -tulpn | grep -E "80|8080|8081"
  ```

### ⚠️ 3. No conecta al puerto `8080` ni `8081` desde fuera
* **Causa:** Es el comportamiento **correcto y seguro**. El *Security Group* de AWS bloquea `8080` y `8081` desde Internet para obligar a que todo el tráfico pase por Varnish en el puerto `80`.

---

## 🧰 Chuleta Rápida de Comandos

```bash
# Ver estado de salud de los backends de Varnish
sudo varnishadm backend.list

# Ver peticiones en tiempo real pasando por Varnish
sudo varnishlog -g request -i ReqURL,BereqHeader,RespHeader

# Comprobar sintaxis VCL antes de reiniciar
sudo varnishd -C -f /etc/varnish/default.vcl > /dev/null

# Reiniciar los 3 servicios
sudo systemctl restart apache2 nginx varnish

# Ver todos los puertos activos de la arquitectura
sudo ss -tulpn | grep -E "varnish|apache2|nginx"
```
