# ⚙️ T2. Apache y Nginx: Instalación, Endurecimiento, Sitios Virtuales y URLs (Criterios `b`, `c`, `d`)

> ⬅️ [Volver al índice principal (README.md)](./README.md) · ⬅️ Anterior: [T1 — Anatomía de HTTP](./t1_anatomia_http.md)

> **Entorno de pruebas:** Instancia AWS EC2 (`admin@ip-172-31-19-251`, Debian 13 Trixie) · Apache 2.4.71 (`:8080`, `:8085`) · Nginx 1.26 (`127.0.0.1:8081`)

---

## 🛠️ Parte A — Instalación y Endurecimiento (Criterio `b`)

### 1. Versiones, MPM activo y puertos en escucha
* **Apache:** `Apache/2.4.71 (Debian)` con MPM activo **`event`** (modelo híbrido multiproceso/multihilo optimizado para conexiones keep-alive) escuchando en `:8080` y `:8085`.
* **Nginx:** `Nginx 1.26` (modelo dirigido por eventos) escuchando en `127.0.0.1:8081`.

### 2. Endurecimiento de cabeceras (`ServerTokens` / `ServerSignature` / `server_tokens`)

Por defecto, Apache exponía su versión exacta y el sistema operativo (`Server: Apache/2.4.71 (Debian)`), facilitando el reconocimiento (*fingerprinting*) de versiones vulnerables.

Se editó `/etc/apache2/conf-available/security.conf` configurando `ServerTokens Prod` y `ServerSignature Off`:

![Configuración de security.conf en Apache](./img/t2_a_security_conf.png)

**Antes del cambio y validación con `apache2ctl -t` antes de `reload`:**

![Cabecera Server antes del endurecimiento y validación Syntax OK](./img/t2_a_antes.png)

**Después del cambio (Apache y Nginx con `server_tokens off;`):**

![Cabeceras Server endurecidas en Apache y Nginx](./img/t2_a_despues.png)

**Interpretación:** Tanto Apache como Nginx devuelven únicamente el nombre genérico del software (`Server: Apache` y `Server: nginx`) sin revelar número de versión ni distribución Linux.

> [!NOTE]
> **¿Por qué validar con `apache2ctl -t` / `nginx -t` antes de `reload` y cuál es la diferencia entre `reload` y `restart`?**
> * Validar previamente garantiza que no haya errores de sintaxis que impidan levantar el servicio.
> * **`reload`** recarga la configuración de forma ordenada (*graceful*) sin cortar las conexiones activas de los usuarios; **`restart`** detiene por completo el proceso y lo vuelve a iniciar, provocando un microcorte de servicio.

---

## 🌐 Parte B — Sitios Virtuales y Selección de `location` (Criterio `d`)

### 3. Sitios virtuales en Apache (por nombre y por puerto)

Se habilitaron los puertos `8080` (principal tras Varnish) y `8085` (panel interno) en `/etc/apache2/ports.conf`:

![Configuración de /etc/apache2/ports.conf](./img/t2_b_ports_conf.png)

Se añadieron los `ServerAlias` (`127.0.0.1` y la IP pública) al VirtualHost principal (`chippermeadow882.ddns.net.conf`) para mantener intacto el balanceo con Varnish:

![VirtualHost principal chippermeadow882.ddns.net.conf](./img/t2_b_chippermeadow_vhost.png)

Se crearon los sitios virtuales solicitados con `DocumentRoot` independiente, logs propios y `Options -Indexes` (impidiendo el listado de directorios):

* **Página neutra por defecto (`000-neutro.conf`):** captura cualquier petición con un `Host` desconocido al cargarse en primer lugar por orden alfabético.

![VirtualHost neutro 000-neutro.conf](./img/t2_b_000_neutro.png)

* **Sitios por nombre (`web1.asir.lan.conf` y `web2.asir.lan.conf`):**

![VirtualHost web1.asir.lan.conf](./img/t2_b_web1.png)

![VirtualHost web2.asir.lan.conf](./img/t2_b_web2.png)

* **Sitio por puerto (`panel-8085.conf`) restringido a la red local/VPC (`Require ip 127.0.0.1 172.31.0.0/16`):**

![VirtualHost por puerto panel-8085.conf](./img/t2_b_panel_8085.png)

* **Habilitación, recarga y verificación (`a2ensite`, `apache2ctl -S` y pruebas `curl`):**

![Activación de VirtualHosts en Apache](./img/t2_b_apache_activar.png)

```text
VirtualHost configuration:
*:8085                 panel.asir.lan (/etc/apache2/sites-enabled/panel-8085.conf:1)
*:8080                 is a NameVirtualHost
         default server neutro.local (/etc/apache2/sites-enabled/000-neutro.conf:1)
         port 8080 namevhost neutro.local (/etc/apache2/sites-enabled/000-neutro.conf:1)
         port 8080 namevhost chippermeadow882.ddns.net (/etc/apache2/sites-enabled/chippermeadow882.ddns.net.conf:1)
                 alias 127.0.0.1
                 alias 54.164.38.227
         port 8080 namevhost web1.asir.lan (/etc/apache2/sites-enabled/web1.asir.lan.conf:1)
         port 8080 namevhost web2.asir.lan (/etc/apache2/sites-enabled/web2.asir.lan.conf:1)
```
**Interpretación:** Si se envía una petición con un `Host` desconocido (ej. `desconocido.asir.lan`), Apache sirve el `default server` (`000-neutro.conf`, página neutra), mientras que `web1.asir.lan`, `web2.asir.lan` y `chippermeadow882.ddns.net` se enrutan a sus respectivos `DocumentRoot`.

---

### 4. Nginx: `default_server` con `return 444` y ejercicio de selección de `location`

Se configuró un bloque `default_server` en Nginx con `return 444;` (código especial de Nginx que cierra la conexión TCP inmediatamente sin enviar cabeceras ni respuesta HTTP) y el sitio `intranet.asir.lan` con los 6 bloques `location`:

![Configuración de intranet.asir.lan en Nginx](./img/t2_b_nginx_intranet.png)

Validación y recarga de Nginx:

![Validación nginx -t y reload](./img/t2_b_nginx_reload.png)

**Prueba de `default_server` con `Host: x.asir.lan` (`return 444`):**

![Prueba curl con Host desconocido devolviendo Empty reply from server (444)](./img/t2_b_nginx_444.png)

**Interpretación:** Al no coincidir `x.asir.lan` con ningún `server_name`, entra el `default_server` con `return 444;` y `curl` muestra `curl: (52) Empty reply from server` porque Nginx corta el socket TCP sin responder nada.

---

### 5. Ejercicio de prioridad de bloques `location` en `intranet.asir.lan`

Orden de evaluación de Nginx:
1. Coincidencia exacta (`=`) → gana inmediatamente.
2. Prefijo más largo; si tiene `^~` → gana y **no** evalúa expresiones regulares.
3. Expresiones regulares (`~` sensible a mayúsculas, `~*` insensible) en el **orden en que aparecen en el fichero** → gana la primera que coincida.
4. Si ninguna regex coincide → se usa el prefijo más largo guardado en el paso 2.

| Petición | Bloque ganador | Explicación |
| :--- | :---: | :--- |
| `/` | **`A`** | Solo coincide con el prefijo `location /`. |
| `/docs/` | **`F`** | `location = /docs/` es coincidencia **exacta**, que tiene máxima prioridad sobre prefijos y regex. |
| `/docs/guia.html` | **`B`** | Prefijo más largo `/docs/` (más largo que `/`); no coincide con ninguna regex (`.png`/`.css`/`.pdf`). |
| `/docs/guia.pdf` | **`E`** | Aunque `/docs/` es prefijo sin `^~`, Nginx evalúa las regex y coincide `~ ^/docs/.*\.pdf$`. |
| `/docs/logo.PNG` | **`D`** | Coincide con `~* \.(png|css)$` porque `~*` es **insensible a mayúsculas/minúsculas** (`.PNG`). |
| `/static/logo.png` | **`C`** | `^~ /static/` detiene la evaluación de regex, evitando que entre en `D` aunque acabe en `.png`. |
| `/img/logo.png` | **`D`** | Prefijo más largo `/`, pero luego coincide con la regex `~* \.(png|css)$`. |

**Verificación real en AWS:**

![Resultados reales del ejercicio de selección de location en Nginx](./img/t2_b_nginx_locations.png)

**Interpretación:** Las 7 respuestas coinciden exactamente con el algoritmo de prioridad de Nginx (`A, F, B, E, D, C, D`).

---

## 🧩 Parte C — Módulos y Mapeo de URLs (Criterio `c`)

### 6. Gestión de módulos en Apache (`apache2ctl -M`)

Se activaron `rewrite`, `headers`, `userdir` y `status`, y se desactivó `autoindex` (`sudo a2dismod -f autoindex`) para evitar listados accidentales de directorios:

![Gestión de módulos en Apache con a2enmod y a2dismod](./img/t2_c_modulos.png)

**Estado final verificado (`sudo apache2ctl -M`):**
```text
 headers_module (shared)
 rewrite_module (shared)
 status_module (shared)
 userdir_module (shared)
```
**Interpretación:** `headers`, `rewrite`, `status` y `userdir` están activos y `autoindex_module` ha desaparecido de la lista de módulos cargados.

---

### 7. Mapeos, redirecciones, URLs amigables y cabeceras en Apache (`web1.asir.lan`)

Se creó el directorio `/srv/documentacion` y los ficheros de prueba:

![Creación de /srv/documentacion y ficheros de prueba](./img/t2_c_archivos.png)

Configuración aplicada en `/etc/apache2/sites-available/web1.asir.lan.conf`:

![Configuración de Alias, Redirect 301, RewriteRule y mod_headers en Apache](./img/t2_c_apache_web1.png)

**Pruebas reales con `curl -I` en Apache:**
```bash
# Alias /docs -> /srv/documentacion + cabeceras mod_headers
admin@ip-172-31-19-251:~$ curl -sI -H "Host: web1.asir.lan" http://127.0.0.1:8080/docs/ | grep -iE "^(HTTP/|X-Content-Type|X-Frame)"
HTTP/1.1 200 OK
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN

# Redirección permanente 301 /viejo -> /nuevo.html
admin@ip-172-31-19-251:~$ curl -sI -H "Host: web1.asir.lan" http://127.0.0.1:8080/viejo | grep -iE "^(HTTP/|Location:)"
HTTP/1.1 301 Moved Permanently
Location: http://web1.asir.lan/nuevo.html

# Reescritura interna /articulo/42 -> /articulo.html?id=42 (sin 301 ni cambio de URL para el cliente)
admin@ip-172-31-19-251:~$ curl -sI -H "Host: web1.asir.lan" http://127.0.0.1:8080/articulo/42 | grep -iE "^(HTTP/|X-Content-Type|X-Frame)"
HTTP/1.1 200 OK
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
```
**Interpretación:** `/docs/` sirve contenido fuera del `DocumentRoot` mediante `Alias`, `/viejo` devuelve una redirección `301` visible al cliente, `/articulo/42` se resuelve internamente con `200 OK` sin redirección, y `mod_headers` inyecta las dos cabeceras de seguridad.

---

### 8. Mapeos, `rewrite last` vs. `break` y herencia de `add_header` en Nginx (`mapeos.asir.lan`)

Configuración aplicada en `/etc/nginx/sites-available/mapeos.asir.lan`:

![Configuración de alias, return 301, rewrite last/break y add_header en Nginx](./img/t2_c_nginx_mapeos.png)

**Pruebas reales en Nginx:**
```bash
# 1. Alias /docs/ -> /srv/documentacion/ + cabeceras heredadas del bloque server
admin@ip-172-31-19-251:~$ curl -sI -H "Host: mapeos.asir.lan" http://127.0.0.1:8081/docs/ | grep -iE "^(HTTP/|X-Content-Type|X-Frame)"
HTTP/1.1 200 OK
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN

# 2. Redirección 301 /viejo -> /nuevo
admin@ip-172-31-19-251:~$ curl -sI -H "Host: mapeos.asir.lan" http://127.0.0.1:8081/viejo | grep -iE "^(HTTP/|Location:)"
HTTP/1.1 301 Moved Permanently
Location: http://mapeos.asir.lan:8081/nuevo

# 3. URL amigable /articulo/42 -> /articulo.php?id=42 (reescritura interna)
admin@ip-172-31-19-251:~$ curl -s -H "Host: mapeos.asir.lan" http://127.0.0.1:8081/articulo/42
Reescritura interna OK -> URI original: /articulo/42 | id=42

# 4. Diferencia entre rewrite ... last y rewrite ... break
admin@ip-172-31-19-251:~$ curl -s -H "Host: mapeos.asir.lan" http://127.0.0.1:8081/prueba-last/hola
Saltó al bloque /destino/ gracias a LAST (URI: /destino/hola)

admin@ip-172-31-19-251:~$ curl -s -H "Host: mapeos.asir.lan" http://127.0.0.1:8081/prueba-break/hola
404 Not Found

# 5. Herencia de add_header en Nginx (/sin-herencia define un add_header propio)
admin@ip-172-31-19-251:~$ curl -sI -H "Host: mapeos.asir.lan" http://127.0.0.1:8081/sin-herencia | grep -iE "^(HTTP/|X-)"
HTTP/1.1 200 OK
X-Prueba: solo-esta
```

### 🧠 Conclusiones clave de la Parte C
* **Redirección vs. Reescritura interna:** Una **redirección** (`Redirect 301` / `return 301`) responde al cliente con un código `3xx` y una cabecera `Location` para que el navegador haga una segunda petición a la nueva URL. Una **reescritura interna** (`RewriteRule ... [L]` / `rewrite ... last`) transforma la ruta dentro del servidor de forma transparente y devuelve `200 OK` directamente sin que cambie la URL en el navegador.
* **Diferencia entre `rewrite ... last` y `rewrite ... break` en Nginx:**
  * **`last`** detiene las reglas actuales y **reinicia la búsqueda de bloques `location`** con la nueva URI (`/destino/hola`), entrando así en `location /destino/`.
  * **`break`** detiene la fase de reescritura y **se queda en el `location` actual** sin buscar otro bloque, intentando servir el archivo `/destino/hola` directamente desde disco (devolviendo `404 Not Found` al no existir).
* **¿Qué pasa en Nginx si añades otro `add_header` dentro de un `location`?**
  Nginx **no combina** las directivas `add_header` de distintos niveles: si un bloque `location` define cualquier `add_header` propio (como `X-Prueba: solo-esta` en `/sin-herencia`), **anula por completo todos los `add_header` heredados del bloque `server`** (`X-Content-Type-Options` y `X-Frame-Options` desaparecen). Por eso, si necesitas añadir una cabecera en un `location`, debes repetir también las de seguridad (o incluirlas desde un `snippet` común).
