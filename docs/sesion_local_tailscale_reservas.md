# Encargo para una sesión local de Claude Code: acceso remoto con Tailscale y API de reservas

> Este documento es el punto de partida de una sesión de Claude Code que se ejecuta **en el propio
> servidor Ubuntu**, con la carpeta `~/Projects/PMS_management_app` como directorio de trabajo.
> Léelo entero antes de ejecutar nada.

## 0. Contexto

- El proyecto es **`cuentas`** (repositorio `jatien/hotel_cuentas`): una aplicación Django +
  PostgreSQL que centraliza los datos de gestión del hotel (facturas, nóminas, contabilidad, cajas,
  análisis). Lee `README.md` y `docs/security.md` antes de empezar: la seguridad del proyecto ya está
  pensada y hay que respetarla.
- **Dos equipos:**
  - **Ubuntu (este equipo) = servidor.** Aquí viven Django, PostgreSQL y todo el resumen de datos.
  - **Mac = cliente.** Envía las reservas y consulta la disponibilidad. Ahora es un Mac con Big Sur
    (macOS 11), que **no** puede usar Tailscale (pide macOS 12.4 o posterior). Pronto se cambiará por
    uno moderno. Hasta entonces, el Mac trabaja por la red local.
- **Están en redes distintas.** Se conectan con **Tailscale** (red privada sobre WireGuard). WireGuard
  a mano se descartó: el Mac nuevo usará Tailscale directamente.
- **Regla que no se rompe nunca:** no se abre ningún puerto del router a Internet.

### Comprobación inicial de la carpeta

1. Si `~/Projects/PMS_management_app` ya contiene el proyecto (`manage.py`, `mysite/`,
   `cuadro_cuentas/`…), trabaja ahí.
2. Si está vacía o no existe, **pregunta al usuario** antes de clonar:
   ```bash
   git clone https://github.com/jatien/hotel_cuentas.git ~/Projects/PMS_management_app
   ```
3. Si contiene otra cosa, para y pregunta.

## 1. Forma de trabajar

- Este documento mezcla **administración del sistema** (con `sudo`) y **desarrollo**. Para cada
  bloque de sistema: explica qué vas a hacer, ejecuta y **verifica** con el comando de comprobación
  indicado antes de pasar al siguiente.
- Pide confirmación al usuario antes de: cualquier `sudo` que cambie la red o SSH, `ufw enable`,
  reiniciar servicios, clonar o borrar algo.
- Hay pasos que **solo puede hacer el usuario**: iniciar sesión en Tailscale (abre un enlace en el
  navegador), los ajustes de la consola web de Tailscale y lo que haya que hacer en el Mac. Dale las
  instrucciones exactas y espera a que confirme.
- **Secretos** (`SECRET_KEY`, `DB_PASSWORD`, el secreto HMAC de la API) solo en el `.env`, nunca en
  git ni en el chat. Genéralos con:
  ```bash
  python3 -c "import secrets; print(secrets.token_urlsafe(64))"
  ```
- Antes de endurecer SSH o activar el cortafuegos, asegúrate de que el usuario tiene **acceso físico o
  una sesión abierta** al equipo, por si algo lo deja fuera.

## 2. Arquitectura objetivo

```
 Mac (cliente)                                        Ubuntu (servidor)
┌──────────────────────┐                             ┌─────────────────────────────────┐
│ enviar_reservas.py   │   HTTPS + firma HMAC        │ Caddy :443 (TLS, tls internal)  │
│  - lee reservas      │ ──────────────────────────► │   └► Gunicorn/Django            │
│  - firma cada envío  │   dentro del túnel          │        /api/reservas/ (POST)    │
│  - reintenta si falla│   Tailscale (WireGuard)     │        /api/disponibilidad (GET)│
│                      │ ◄────────────────────────── │        └► PostgreSQL            │
│ ssh usuario@servidor │   respuesta JSON            │ sshd :22 (solo clave)           │
└──────────────────────┘                             └─────────────────────────────────┘
        100.a.b.c  ◄──── red privada Tailscale, sin puertos abiertos en el router ────►  100.x.y.z
```

### Capas de seguridad

| Capa | Qué hace | Protege de |
|---|---|---|
| 1. Tailscale | Solo los equipos de la cuenta ven el servidor; todo va cifrado (WireGuard) | Internet: el servidor no está expuesto |
| 2. Cortafuegos (`ufw` + puertos de Docker bien publicados) | Entra solo por `tailscale0` y desde la LAN a 22/443 | Otros equipos de la red; PostgreSQL y Gunicorn nunca accesibles |
| 3. SSH solo con clave, sin root | Sin contraseñas | Fuerza bruta, contraseñas robadas |
| 4. HTTPS (Caddy) | Cifrado y certificado verificado también dentro de la red | Escuchas en la LAN |
| 5. Firma HMAC por petición (`seguridad.webhooks.firma_webhook`, ya existe) | Firma del cuerpo con secreto compartido, marca de tiempo de menos de 5 min e identificador único | Peticiones falsas, manipuladas o reenviadas |

Opcional: ACL de Tailscale para que el Mac solo llegue a los puertos 22 y 443 del servidor.

## 3. Fase A: Tailscale en el Ubuntu

1. Instalar y arrancar:
   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   ```
   ```bash
   sudo tailscale up
   ```
   El usuario abre el enlace que aparece e inicia sesión.
2. Comprobar:
   ```bash
   tailscale ip -4
   ```
   ```bash
   tailscale status
   ```
   Anota la IP `100.x.y.z` y el nombre MagicDNS (`<equipo>.<red>.ts.net`).
3. **El usuario**, en la consola web de Tailscale (Machines → este equipo):
   - activar **Disable key expiry**;
   - confirmar que **MagicDNS** está activo.
4. Comprobar que `tailscaled` arranca solo:
   ```bash
   systemctl is-enabled tailscaled
   ```

## 4. Fase B: servidor SSH

1. Instalar y activar:
   ```bash
   sudo apt install -y openssh-server
   ```
   ```bash
   sudo systemctl enable --now ssh
   ```
2. **Antes de endurecer**, el usuario copia la clave del Mac. Esto se hace **en el Mac**, por la LAN:
   ```bash
   ssh-keygen -t ed25519
   ```
   ```bash
   ssh-copy-id <usuario>@<ip-lan-del-ubuntu>
   ```
   Verifica que el Mac entra **sin contraseña**. Si no, no sigas.
3. Endurecer: crear `/etc/ssh/sshd_config.d/10-hotel.conf` con este contenido:
   ```
   PasswordAuthentication no
   KbdInteractiveAuthentication no
   PermitRootLogin no
   ```
   ```bash
   sudo sshd -t
   ```
   ```bash
   sudo systemctl restart ssh
   ```
   Con una sesión SSH abierta, verifica desde otra que se sigue entrando con la clave.

## 5. Fase C: cortafuegos

Pregunta al usuario el rango de su red local (p. ej. `192.168.1.0/24`).

```bash
sudo ufw default deny incoming
```
```bash
sudo ufw default allow outgoing
```
```bash
sudo ufw allow in on tailscale0
```
```bash
sudo ufw allow from <rango-lan> to any port 22,443 proto tcp
```
```bash
sudo ufw allow from <rango-lan> to any port 80 proto tcp
```
```bash
sudo ufw enable
```
```bash
sudo ufw status verbose
```

### ⚠️ Docker se salta `ufw`

Los puertos que publica Docker no pasan por las reglas de `ufw`. `deploy/docker/compose.yaml`
publica Caddy en `${CUENTAS_BIND_IP:-0.0.0.0}:80/443`:

- con `0.0.0.0`, Caddy queda abierto a **cualquier** red a la que esté conectado el servidor, diga lo
  que diga `ufw`;
- con `CUENTAS_BIND_IP=<ip-lan>`, no escucha en Tailscale.

**Cambio a hacer en el repo** (rama de trabajo + PR, ver §8): admitir una segunda IP de publicación
para la VPN, p. ej. `CUENTAS_BIND_IP_VPN`, y publicar 80/443 en las dos IPs. Como Docker no puede
publicar en una IP que aún no existe, el arranque de Docker tiene que esperar a Tailscale:

```bash
sudo systemctl edit docker
```
con este contenido:
```
[Unit]
After=tailscaled.service
Wants=tailscaled.service
```

Documenta el cambio en `docs/security.md` §4 y §6, y en `.env.example`.

## 6. Fase D: la app en el Ubuntu

1. Docker:
   ```bash
   sudo apt install -y docker.io docker-compose-v2
   ```
   ```bash
   sudo usermod -aG docker $USER
   ```
   (volver a iniciar sesión).
2. `.env` a partir de `.env.example` (secretos nuevos, `DJANGO_ENV=prod`), con:
   ```
   ALLOWED_HOSTS=<nombre>.ts.net,100.x.y.z,<ip-lan>,localhost
   CUENTAS_HOSTS=<nombre>.ts.net, 100.x.y.z, <ip-lan>
   CUENTAS_BIND_IP=<ip-lan>
   CUENTAS_BIND_IP_VPN=100.x.y.z
   ```
3. Datos en `/srv/cuentas` (idealmente una partición cifrada, `docs/security.md` §5).
4. Arrancar:
   ```bash
   docker compose -f deploy/docker/compose.yaml --env-file .env up -d --build
   ```
5. Verificar:
   ```bash
   docker compose -f deploy/docker/compose.yaml ps
   ```
   ```bash
   docker compose -f deploy/docker/compose.yaml exec web python manage.py check --deploy
   ```
   Comprueba también que `https://<ip-lan>/seguridad/health/` responde.
6. Sacar el certificado raíz de Caddy para el Mac:
   ```bash
   docker compose -f deploy/docker/compose.yaml cp caddy:/data/caddy/pki/authorities/local/root.crt .
   ```
   El usuario lo instala en el llavero del Mac (Acceso a Llaveros → Sistema → "Confiar siempre").
7. Copias de seguridad: `deploy/docker/copia-seguridad.cron`.

## 7. Fase E: el Mac (instrucciones para el usuario)

- **Ahora (Big Sur):** sin Tailscale. Usa la IP de la LAN del Ubuntu, en la misma red, para SSH y
  para probar el script.
- **Mac nuevo:** instalar Tailscale desde tailscale.com o la App Store, iniciar sesión con la misma
  cuenta, comprobar `ssh <usuario>@<nombre>.ts.net` y cambiar en el `.env` del script la URL a
  `https://<nombre>.ts.net`.
- En ambos casos: Python 3, el script cliente, un `.env` con `RESERVAS_URL` y `RESERVAS_SECRETO`, y
  el `root.crt` instalado.

## 8. Fase F: desarrollo de la app `reservas`

Las reservas son la fuente de verdad: a partir de ellas se comprobará todo lo demás (ingresos,
ocupación, cajas…) y se controlarán los **cupos** y la **disponibilidad**.

### Antes de diseñar, pregunta al usuario

1. **De dónde salen las reservas**: export de Neobookings u otro motor (¿CSV, Excel, JSON?), entrada
   manual u otro programa. Pide un fichero de ejemplo **anonimizado**.
2. Tipos de habitación y número de habitaciones de cada tipo.
3. Qué significa "cupo" para el hotel: ¿plazas por tipo y día, cupos por canal o agencia, o ambos?

### Alcance

1. **App Django `reservas`**, siguiendo el estilo de las demás (español, tests, plantillas en
   `templates/`, enlace en el panel de `inicio`).
2. **Modelos** (ajustar con las respuestas):
   - `TipoHabitacion` (código, nombre, número de habitaciones);
   - `Reserva` (localizador único por canal, canal, fecha de entrada y salida, tipo de habitación,
     número de habitaciones, adultos y niños, importe, moneda, estado: confirmada, modificada o
     cancelada, fecha de creación y modificación en origen, datos personales mínimos);
   - `Cupo` (tipo de habitación + fecha → plazas totales, bloqueadas y vendidas; opcionalmente por
     canal).
   - Los datos personales de huéspedes se minimizan, y si se guardan, cifrados con
     `seguridad.cifrado` (ver cómo lo usan las demás apps).
3. **API para máquinas**, separada de las APIs de sesión del navegador:
   - `POST /api/reservas/`: alta o actualización **idempotente** por (canal, localizador). Una
     cancelación es un cambio de estado, no un borrado. Admite un lote (lista) por petición.
   - `GET /api/disponibilidad/?desde=AAAA-MM-DD&hasta=AAAA-MM-DD[&tipo=]`: plazas libres por tipo y
     día.
   - Más adelante: `POST /api/cupos/` para modificar disponibilidad y bloqueos.
   - **Autenticación:** decorador `seguridad.webhooks.firma_webhook` con su propio secreto en el
     `.env` (p. ej. `RESERVAS_API_SECRETO`). Para el `GET`, adapta o generaliza la verificación de
     firma, porque el decorador actual exige `POST`; no dejes el `GET` sin autenticar.
   - Validación estricta del JSON (fechas coherentes, tipos existentes, importes decimales), con
     errores `400` claros.
   - Registro de cada envío en el log de seguridad (`docs/security.md` §3).
4. **Recalcular cupos** al crear, modificar o cancelar una reserva, dentro de una transacción. Si no
   hay plaza, guarda la reserva marcada como **sobreventa** y devuélvelo en la respuesta: no la
   rechaces, porque la reserva ya existe en el motor.
5. **Script cliente** (`reservas/cliente/enviar_reservas.py`, solo con la biblioteca estándar o
   `requests`):
   - lee reservas del formato acordado, las firma (HMAC-SHA256 + `X-Timestamp` + `X-Webhook-Id`) y
     las envía por lotes;
   - reintentos con espera creciente solo ante errores de red y 5xx;
   - verificación TLS siempre activa (`root.crt` de Caddy como CA, nunca `verify=False`);
   - `--simular N`: genera N reservas de prueba realistas para probar sin datos reales;
   - `--disponibilidad desde hasta`: consulta y muestra los cupos.
6. **Tests:** firma válida, inválida, caducada y repetida; idempotencia; cancelación; recálculo de
   cupos; sobreventa; validación. Ejecuta toda la suite antes de terminar.
7. **Documentación:** sección nueva en `README.md` y apartado en `docs/security.md` (API de reservas,
   rotación del secreto).

### Git

- Trabaja en una rama nueva (p. ej. `reservas-api`), con commits pequeños y descriptivos.
- No subas `.env`, ficheros de reservas reales ni `root.crt`.
- Abre un PR solo si el usuario lo pide.

## 9. Lista de comprobación final

- [ ] `tailscale status` muestra el servidor; la clave no caduca; MagicDNS activo.
- [ ] SSH: entra con clave y rechaza contraseña (`ssh -o PubkeyAuthentication=no ...` falla).
- [ ] `ufw status` correcto; desde fuera de la LAN y sin Tailscale no responde nada.
- [ ] PostgreSQL (5432) y Gunicorn (8001) no accesibles desde la LAN.
- [ ] `https://<ip-lan>/seguridad/health/` responde; tras el cambio de §5, también por la IP de
      Tailscale.
- [ ] Tras reiniciar el servidor, todo vuelve solo (Tailscale antes que Docker).
- [ ] `check --deploy` sin errores.
- [ ] Tests de `reservas` en verde; `enviar_reservas.py --simular 20` funciona desde el Mac.
- [ ] Una petición con firma mala da `401`, y una repetida, `409`.

Al terminar, resume al usuario lo hecho, lo pendiente (pasos del Mac nuevo) y dónde están los
secretos (solo el nombre de la variable, nunca el valor).
