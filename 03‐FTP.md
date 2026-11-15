# Runbook Técnico: Transferencia de Archivos Restringida (FTP / vsftpd)

**Responsable Técnico:** Jordy Rolando Calle Calderón  
**Servidor:** `srv-infra-ucuenca.local` (`192.168.100.42/24`)  

---

## 01 Arquitectura y Requisitos

* **Función Operativa:** Proveer un servicio de transferencia de archivos basado en `vsftpd` (*Very Secure FTP Daemon*) bajo el principio de mínimo privilegio, operando con usuarios locales confinados a su directorio raíz (`chroot`) y sin acceso a intérprete de comandos interactivo (`/sbin/nologin`).
* **Protocolos y Puertos:** TCP / 20 (datos activos), TCP / 21 (canal de control) y rango TCP / 40000–40100 para canales de datos en modo pasivo (`PASV`).
* **Demonio del Sistema:** `vsftpd`.

---

## 02 Despliegue y Configuración

Se creó la cuenta de servicio `ftp_estudiante` con shell nulo (`/sbin/nologin`) y se configuró `/etc/vsftpd/vsftpd.conf` deshabilitando accesos anónimos y activando el enjaulamiento de usuarios locales:

```bash
# Instalación de vsftpd y creación de usuario sin acceso a consola
sudo dnf install -y vsftpd
sudo useradd -m -s /sbin/nologin ftp_estudiante
echo "Ucuenca2026*Ftp" | sudo passwd --stdin ftp_estudiante

# Configuración aplicada en /etc/vsftpd/vsftpd.conf
anonymous_enable=NO
local_enable=YES
write_enable=YES
local_umask=022
dirmessage_enable=YES
xferlog_enable=YES
connect_from_port_20=YES
chroot_local_user=YES
allow_writeable_chroot=YES
listen=YES
listen_ipv6=NO
pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100
userlist_enable=YES

sudo systemctl enable --now vsftpd
```

---

## 03 Aseguramiento Seguridad SELinux/Firewall

Se habilitaron los puertos de control y el rango pasivo en Firewalld, y se activó de forma persistente el booleano de SELinux que autoriza a `vsftpd` operar sobre directorios personales de usuarios locales:

```bash
# Reglas en Firewalld
sudo firewall-cmd --zone=public --permanent --add-service=ftp
sudo firewall-cmd --zone=public --permanent --add-port=40000-40100/tcp
sudo firewall-cmd --reload

# Política booleana en SELinux
sudo setsebool -P ftpd_full_access on
sudo getsebool ftpd_full_access
# Salida: ftpd_full_access --> on
```

---

## 04 Pruebas de Aceptación y Troubleshooting

### Casos de Prueba y Validación (QA)
1. **Transferencia de Archivos en Modo Pasivo:** Conexión mediante cliente FTP en MobaXterm hacia `192.168.100.42` con el usuario `ftp_estudiante`, logrando subir el archivo `evidencia_laboratorio.jpg` (482 KB) y descargar archivos de verificación dentro de `/home/ftp_estudiante`.
2. **Denegación de Consola Interactiva:** Intento de conexión SSH con la cuenta `ftp_estudiante`, confirmando el bloqueo del sistema con el mensaje `This account is currently not available.`

### Plan de Contingencia / Troubleshooting
* **Incidente:** Error `553 Could not create file` al intentar cargar archivos en el directorio personal del usuario FTP, y bloqueo del comando `LIST` en modo pasivo.
* **Diagnóstico:** El contexto de seguridad por defecto `user_home_t` impide la escritura por parte del dominio `ftpd_t` bajo SELinux Enforcing, mientras que el cortafuegos bloquea las conexiones de datos pasivas fuera del puerto 21.
* **Resolución Ejecutada:** Se activó de forma permanente el booleano `ftpd_full_access` mediante `setsebool -P` y se aperturó el rango `40000-40100/tcp` en Firewalld coincidiendo con las directivas `pasv_min_port` y `pasv_max_port`.
