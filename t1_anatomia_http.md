# 🔬 T1. Anatomía de HTTP (Criterio `a`)

> ⬅️ [Volver al índice principal (README.md)](./README.md)

> **Entorno de pruebas:** Instancia AWS EC2 (`admin@ip-172-31-19-251`, Debian 13 Trixie) · Apache 2.4.71 escuchando en `127.0.0.1:8080` · `curl 8.14.1` · `tcpdump`  
> **Objetivo:** Observar y explicar el protocolo HTTP/1.1 con tráfico real, analizar conexiones persistentes (*keep-alive*) y comparar las arquitecturas de Apache y Nginx.

---

## 🧪 1. Pruebas HTTP Reales con `curl`

![Evidencia de pruebas curl en AWS con prompt](./img/t1_curl.png)

### 1️⃣ Petición `GET /` completa (`curl -v`)

```bash
admin@ip-172-31-19-251:~$ curl -v http://127.0.0.1:8080/ -o /dev/null
*   Trying 127.0.0.1:8080...
* Connected to 127.0.0.1 (127.0.0.1) port 8080
* using HTTP/1.x
> GET / HTTP/1.1
> Host: 127.0.0.1:8080
> User-Agent: curl/8.14.1
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Fri, 04 Dec 2026 09:40:49 GMT
< Server: Apache/2.4.71 (Debian)
< Last-Modified: Wed, 02 Dec 2026 08:51:38 GMT
< ETag: "735b-661a2c041d319"
< Accept-Ranges: bytes
< Content-Length: 29531
< Vary: Accept-Encoding
< Content-Type: text/html
<
{ [29531 bytes data]
* Connection #0 to host 127.0.0.1 left intact
```
**Interpretación:** El cliente envía una petición `GET / HTTP/1.1` y Apache responde con `200 OK`, cabeceras de validación de caché (`Last-Modified`, `ETag`) y el cuerpo completo de `29.531 bytes` (`text/html`), manteniendo abierta la conexión TCP (`left intact`).

---

### 2️⃣ Petición solo de cabeceras (`curl -I` / método `HEAD`)

```bash
admin@ip-172-31-19-251:~$ curl -I http://127.0.0.1:8080/
HTTP/1.1 200 OK
Date: Fri, 04 Dec 2026 09:40:49 GMT
Server: Apache/2.4.71 (Debian)
Last-Modified: Wed, 02 Dec 2026 08:51:38 GMT
ETag: "735b-661a2c041d319"
Accept-Ranges: bytes
Content-Length: 29531
Vary: Accept-Encoding
Content-Type: text/html
```
**Interpretación:** El método `HEAD` solicita exclusivamente los metadatos de la respuesta (`Content-Length: 29531`, `ETag`, `Server`) sin transferir el cuerpo del documento, ideal para comprobaciones de disponibilidad o caché.

---

### 3️⃣ Recurso inexistente (`curl -v .../noexiste`)

```bash
admin@ip-172-31-19-251:~$ curl -v http://127.0.0.1:8080/noexiste -o /dev/null
> GET /noexiste HTTP/1.1
> Host: 127.0.0.1:8080
> User-Agent: curl/8.14.1
> Accept: */*
>
< HTTP/1.1 404 Not Found
< Date: Fri, 04 Dec 2026 09:40:49 GMT
< Server: Apache/2.4.71 (Debian)
< Content-Length: 313
< Content-Type: text/html; charset=iso-8859-1
<
{ [313 bytes data]
```
**Interpretación:** Al no existir el fichero en el `DocumentRoot`, Apache devuelve el código de error de cliente `404 Not Found` junto con una página HTML de error de 313 bytes.

---

### 4️⃣ Cabecera `Host` desconocida (`-H "Host: otro.asir.lan"`)

```bash
admin@ip-172-31-19-251:~$ curl -v -H "Host: otro.asir.lan" http://127.0.0.1:8080/ -o /dev/null
> GET / HTTP/1.1
> Host: otro.asir.lan
> User-Agent: curl/8.14.1
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Fri, 04 Dec 2026 09:40:49 GMT
< Server: Apache/2.4.71 (Debian)
< Last-Modified: Wed, 02 Dec 2026 08:51:38 GMT
< ETag: "735b-661a2c041d319"
< Accept-Ranges: bytes
< Content-Length: 29531
< Vary: Accept-Encoding
< Content-Type: text/html
```
**Interpretación:** Aunque `otro.asir.lan` no coincide con ningún `ServerName` configurado, Apache no rechaza la conexión sino que sirve automáticamente el primer `VirtualHost` cargado para ese puerto (sitio por defecto).

---

### 5️⃣ Petición condicional (`If-Modified-Since`)

```bash
admin@ip-172-31-19-251:~$ curl -v http://127.0.0.1:8080/ -H 'If-Modified-Since: Thu, 03 Dec 2026 10:00:00 GMT' -o /dev/null
> GET / HTTP/1.1
> Host: 127.0.0.1:8080
> User-Agent: curl/8.14.1
> Accept: */*
> If-Modified-Since: Thu, 03 Dec 2026 10:00:00 GMT
>
< HTTP/1.1 304 Not Modified
< Date: Fri, 04 Dec 2026 09:41:05 GMT
< Server: Apache/2.4.71 (Debian)
< Last-Modified: Wed, 02 Dec 2026 08:51:38 GMT
< ETag: "735b-661a2c041d319"
< Accept-Ranges: bytes
<
* Connection #0 to host 127.0.0.1 left intact
```
**Interpretación:** Como el archivo no se ha modificado desde el `02 Dec 2026 08:51:38 GMT` (anterior a la fecha enviada), Apache responde `304 Not Modified` sin cuerpo, ahorrando los `29.531 bytes` de transferencia. *(Nota: si se envía una fecha futura posterior a `Date`, según RFC 9110 el servidor puede ignorar la condición y devolver `200 OK`).*

---

### 6️⃣ Métodos soportados (`curl -X OPTIONS -i`)

```bash
admin@ip-172-31-19-251:~$ curl -X OPTIONS -i http://127.0.0.1:8080/
HTTP/1.1 200 OK
Date: Fri, 04 Dec 2026 09:40:49 GMT
Server: Apache/2.4.71 (Debian)
Allow: POST,OPTIONS,HEAD,GET
Content-Length: 0
Content-Type: text/html
```
**Interpretación:** El método `OPTIONS` consulta qué verbos HTTP admite el recurso, devolviendo la cabecera `Allow: POST,OPTIONS,HEAD,GET` con cuerpo vacío (`Content-Length: 0`).

---

## 📡 2. Captura de Tráfico (`tcpdump` / Wireshark): Handshake TCP y Keep-Alive

![Captura Wireshark mostrando handshake TCP, HTTP GET/200 OK y keep-alive](./img/t1_wireshark.png)

Se capturaron dos peticiones HTTP/1.1 consecutivas sobre la misma conexión TCP (`curl --http1.1 http://127.0.0.1:8080/ http://127.0.0.1:8080/`) guardando la traza en `/tmp/t1_http.pcap`:

```bash
admin@ip-172-31-19-251:~$ sudo tcpdump -i lo port 8080 -nn -w /tmp/t1_http.pcap &
admin@ip-172-31-19-251:~$ curl -s --http1.1 -o /dev/null http://127.0.0.1:8080/ http://127.0.0.1:8080/
admin@ip-172-31-19-251:~$ sudo tcpdump -nn -r /tmp/t1_http.pcap
```

**Salida real de la captura:**
```text
# 1) HANDSHAKE TCP (3-way handshake) — Puerto efímero cliente: 40930 -> Servidor: 8080
09:40:50.762745 IP 127.0.0.1.40930 > 127.0.0.1.8080: Flags [S],  seq 2180705497, length 0
09:40:50.762755 IP 127.0.0.1.8080  > 127.0.0.1.40930: Flags [S.], seq 1653427341, ack 2180705498, length 0
09:40:50.762763 IP 127.0.0.1.40930 > 127.0.0.1.8080: Flags [.],  ack 1, length 0

# 2) PRIMERA PETICIÓN Y RESPUESTA HTTP
09:40:50.762797 IP 127.0.0.1.40930 > 127.0.0.1.8080: Flags [P.], seq 1:79, ack 1, length 78: HTTP: GET / HTTP/1.1
09:40:50.762825 IP 127.0.0.1.8080  > 127.0.0.1.40930: Flags [.],  ack 79, length 0
09:40:50.763047 IP 127.0.0.1.8080  > 127.0.0.1.40930: Flags [P.], seq 1:29787, ack 79, length 29786: HTTP: HTTP/1.1 200 OK
09:40:50.763059 IP 127.0.0.1.40930 > 127.0.0.1.8080: Flags [.],  ack 29787, length 0

# 3) CONEXIÓN REUTILIZADA (KEEP-ALIVE) — Mismo puerto origen 40930, SIN nuevo SYN
09:40:50.763246 IP 127.0.0.1.40930 > 127.0.0.1.8080: Flags [P.], seq 79:157, ack 29787, length 78: HTTP: GET / HTTP/1.1
09:40:50.763425 IP 127.0.0.1.8080  > 127.0.0.1.40930: Flags [P.], seq 29787:59573, ack 157, length 29786: HTTP: HTTP/1.1 200 OK

# 4) CIERRE DE CONEXIÓN TCP (FIN / ACK)
09:40:50.763593 IP 127.0.0.1.40930 > 127.0.0.1.8080: Flags [F.], seq 157, ack 59573, length 0
09:40:50.764675 IP 127.0.0.1.8080  > 127.0.0.1.40930: Flags [F.], seq 59573, ack 158, length 0
09:40:50.764689 IP 127.0.0.1.40930 > 127.0.0.1.8080: Flags [.],  ack 59574, length 0
```
**Interpretación:** Se observa el *3-way handshake* (`[S]` → `[S.]` → `[.]`), la primera petición/respuesta (`seq 1:79` / `29.786 bytes`) y, a continuación, una **segunda petición `GET /` sobre el mismo puerto efímero `40930`** (`seq 79:157`) sin abrir otro socket TCP, demostrando el ahorro de latencia del *HTTP Keep-Alive*.

---

## 🧠 3. Respuestas Razonadas

### 1. ¿Qué cabecera permite que el cuarto `curl` llegue al sitio por defecto y por qué es la base del hosting virtual?
La cabecera **`Host`** (obligatoria desde HTTP/1.1). Cuando múltiples dominios apuntan a la **misma dirección IP y puerto** (`IP:80` o `IP:443`), el protocolo TCP/IP por sí solo no sabe a qué web quiere acceder el usuario; el servidor web lee la cabecera `Host` para seleccionar el `VirtualHost` (`ServerName`/`ServerAlias`) correspondiente. Si el valor de `Host` no coincide con ningún sitio configurado (`otro.asir.lan`), Apache entrega el primer VirtualHost definido por defecto.

### 2. ¿Qué código obtienes con `If-Modified-Since` y qué ahorra?
Se obtiene **`304 Not Modified`**. El servidor confirma que la copia que ya tiene el cliente en su caché sigue vigente y **no envía el cuerpo de la respuesta**, ahorrando **ancho de banda**, **tiempo de transmisión** y **lecturas de disco / CPU** en el servidor.

### 3. Diferencia entre códigos de estado clave

| Par de códigos | Diferencia técnica |
| :--- | :--- |
| **`401 Unauthorized` vs. `403 Forbidden`** | **`401`** significa *"no estás autenticado"* (faltan credenciales o son incorrectas; suele incluir `WWW-Authenticate` para pedir login). **`403`** significa *"el servidor sabe quién eres (o tu IP), pero no tienes permiso"* y autenticarte de nuevo no cambiará el resultado. |
| **`502 Bad Gateway` vs. `504 Gateway Timeout`** | Ambos ocurren en proxies/balanceadores (HAProxy, Varnish, Nginx). **`502`** indica que el backend devolvió una respuesta inválida o rechazó/cortó la conexión; **`504`** indica que el backend tardó demasiado en responder y se superó el *timeout*. |
| **`301 Moved Permanently` vs. `302 Found`** | **`301`** es una redirección **permanente** (los navegadores la cachean agresivamente y los buscadores transfieren el SEO a la nueva URL). **`302`** es **temporal** (el cliente debe seguir consultando la URL original en el futuro). |

### 4. ¿Por qué en HTTPS hace falta SNI? ¿Qué transporte usa HTTP/3 y qué problema de HTTP/2 resuelve?
* **SNI (*Server Name Indication*):** En HTTPS, el *handshake* TLS ocurre **antes** de que el cliente pueda enviar la petición HTTP (y por tanto antes de que el servidor pueda leer la cabecera `Host`, que viaja cifrada). Sin SNI, un servidor con varios dominios en una misma `IP:443` no sabría qué certificado entregar. **SNI** añade el nombre del dominio en texto plano dentro del mensaje `ClientHello` de TLS para que el servidor elija el certificado correcto.
* **HTTP/3 y QUIC:** HTTP/3 sustituye TCP por **QUIC sobre UDP** (con TLS 1.3 integrado en el propio transporte). Resuelve el problema del ***Head-of-Line (HoL) blocking* a nivel de TCP** que sufría HTTP/2: aunque HTTP/2 multiplexaba varios flujos (*streams*) en una sola conexión TCP, la pérdida de **un único paquete TCP** bloqueaba la entrega de *todos* los flujos hasta su retransmisión; en QUIC cada flujo es independiente, por lo que una pérdida solo afecta al flujo implicado.

### 5. Tabla comparativa: Apache HTTP Server vs. Nginx

| Aspecto | Apache HTTP Server (2.4) | Nginx (1.26) |
| :--- | :--- | :--- |
| **Modelo de procesos / concurrencia** | Modular mediante **MPMs**: tradicionalmente multiproceso (`prefork`) o híbrido procesos + hilos (`worker` / `event`). Consume más RAM por conexión concurrente que Nginx en picos masivos. | **Asíncrono y dirigido por eventos (*event-driven*)** con un número fijo de procesos *worker* (normalmente 1 por núcleo CPU). Maneja miles de conexiones simultáneas con memoria mínima y constante. |
| **Soporte `.htaccess`** | **Sí** (si `AllowOverride` lo permite). Permite configuración por directorio sin reiniciar el servidor, a costa de penalizar el rendimiento (busca `.htaccess` en cada nivel del árbol en cada petición). | **No.** Toda la configuración es centralizada en `/etc/nginx/` y se carga en memoria al arrancar/recargar, lo que mejora el rendimiento y la seguridad. |
| **Contenido dinámico** | Puede ejecutarlo embebido con módulos (`mod_php`, `mod_wsgi`) o delegarlo vía FastCGI (`PHP-FPM`, `mod_proxy_fcgi`). | No embebe intérpretes; siempre delega el contenido dinámico a procesos externos mediante `fastcgi_pass` (PHP-FPM), `uwsgi_pass` o `proxy_pass`. |
| **Uso típico** | Hosting compartido (`.htaccess`), aplicaciones legadas, entornos que requieren la enorme variedad de módulos de Apache. | Proxy inverso, terminación TLS, balanceo de carga, entrega masiva de ficheros estáticos y microservicios de alta concurrencia. |
