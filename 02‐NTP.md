# Runbook Técnico: Sincronización Horaria Corporativa (NTP / Chrony)

**Responsable Técnico:** Jordy Rolando Calle Calderón  
**Servidor:** `srv-infra-ucuenca.local` (`192.168.100.42/24`)  

---

## 01 Arquitectura y Requisitos

* **Función Operativa:** Centralizar la referencia cronológica de la infraestructura mediante el protocolo NTP (*Network Time Protocol*), operando el servidor CentOS Stream 9 como fuente autoritativa local (`Stratum 10`) para sincronizar el reloj del sistema anfitrión Windows 11 y garantizar la integridad temporal en los registros de auditoría (`/var/log/secure` y `/var/log/messages`).
* **Protocolo y Puerto:** UDP / 123.
* **Demonio del Sistema:** `chronyd`.
* **Segmento Autorizado:** Subred corporativa `192.168.100.0/24`.

---

## 02 Despliegue y Configuración

Previamente a la puesta en marcha, se introdujo un desfase deliberado en el sistema anfitrión Windows adelantando el reloj 47 minutos y modificando la zona horaria a `(UTC-03:00) Buenos Aires`. A continuación, se instaló y configuró `chronyd` en CentOS Stream:

```bash
# Instalación del paquete Chrony
sudo dnf install -y chrony

# Configuración aplicada en /etc/chrony.conf
server 0.ec.pool.ntp.org iburst
allow 192.168.100.0/24
local stratum 10

# Habilitación y reinicio del demonio
sudo systemctl enable --now chronyd
sudo systemctl restart chronyd
```

Desde la consola administrativa (`CMD`) del equipo anfitrión Windows (`192.168.100.15`), se apuntó el servicio `W32Time` hacia la dirección IP del servidor CentOS (`192.168.100.42`):

```cmd
w32tm /config /manualpeerlist:"192.168.100.42" /syncfromflags:manual /reliable:YES /update
net stop w32time && net start w32time
w32tm /resync /force
```

---

## 03 Aseguramiento Seguridad SELinux/Firewall

Se habilitó la recepción de consultas NTP en el puerto 123/UDP mediante Firewalld y se verificó el contexto de seguridad del demonio en ejecución:

```bash
# Apertura de puerto UDP/123 en Firewalld
sudo firewall-cmd --zone=public --permanent --add-service=ntp
sudo firewall-cmd --reload

# Auditoría de contexto SELinux del proceso
ps -eZ | grep chronyd
# Salida: system_u:system_r:chronyd_t:s0   1412 ?        00:00:01 chronyd
```

---

## 04 Pruebas de Aceptación y Troubleshooting

### Casos de Prueba y Validación (QA)
1. **Auditoría de Clientes Conectados:** Ejecución de `chronyc clients` en CentOS Stream, registrando la dirección IP `192.168.100.15` con paquetes NTP atendidos y `0` descartes.
2. **Verificación de Deriva y Estrato:** Ejecución de `chronyc tracking`, confirmando el estado sincronizado (`Leap status : Normal`) y alineación exacta con la hora oficial de Ecuador (`ECT -05:00`).
3. **Corrección en Host Windows:** El reloj del sistema operativo anfitrión corrigió automáticamente los 47 minutos de adelanto tras recibir la respuesta del servidor CentOS.

### Plan de Contingencia / Troubleshooting
* **Incidente:** El cliente Windows arrojó el error `El equipo no se sincronizó porque no había datos de hora disponibles` al ejecutar `w32tm /resync`.
* **Diagnóstico:** Sin la directiva `local stratum 10`, `chronyd` rechaza servir tiempo a clientes locales cuando no dispone de conexión directa hacia un servidor externo de estrato superior, lo que en entornos productivos provoca desfase de relojes y fallos en la validación de certificados SSL/TLS y tokens Kerberos.
* **Resolución Ejecutada:** Se incorporó `local stratum 10` junto con `allow 192.168.100.0/24` en `/etc/chrony.conf` y se reinició `chronyd`, completando la sincronización satisfactoriamente.
