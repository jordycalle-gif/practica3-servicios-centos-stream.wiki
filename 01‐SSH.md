# Runbook Técnico: Servicio de Administración Remota Segura (SSH)

**Responsable Técnico:** Jordy Rolando Calle Calderón  
**Servidor:** `srv-infra-ucuenca.local` (`192.168.100.42/24`)  

---

## 01 Arquitectura y Requisitos

* **Función Operativa:** Proveer un canal de administración remota cifrado extremo a extremo desde la estación de trabajo del administrador (`192.168.100.15`) hacia el servidor CentOS Stream 9 (`192.168.100.42`) mediante el cliente MobaXterm v24.2.
* **Protocolo y Puerto:** TCP / 22.
* **Demonio del Sistema:** `sshd` (OpenSSH Server).
* **Configuración de Red:** Interfaz física virtualizada `enp0s3` en modo Puente (*Bridge*), dirección IPv4 `192.168.100.42/24`, puerta de enlace `192.168.100.1` y resolución DNS `8.8.8.8`.

---

## 02 Despliegue y Configuración

Se habilitó el demonio `sshd` en el arranque del sistema y se aplicó una política de endurecimiento en `/etc/ssh/sshd_config` para bloquear el inicio de sesión directo de la cuenta `root`, restringir los intentos fallidos de autenticación y exigir escalamiento controlado mediante `sudo`:

```bash
# Habilitación e inicio del servicio SSH
sudo systemctl enable --now sshd

# Directivas aplicadas en /etc/ssh/sshd_config
PermitRootLogin no
MaxAuthTries 3
PubkeyAuthentication yes
PasswordAuthentication yes

# Validación de sintaxis del archivo de configuración y reinicio
sudo sshd -t
sudo systemctl restart sshd
```

---

## 03 Aseguramiento Seguridad SELinux/Firewall

Se autorizó el perfil de servicio `ssh` en la zona activa `public` de Firewalld y se auditó la asignación del puerto TCP 22 bajo la política de control de acceso obligatorio (SELinux) en modo `Enforcing`:

```bash
# Reglas persistentes en Firewalld
sudo firewall-cmd --zone=public --permanent --add-service=ssh
sudo firewall-cmd --reload
sudo firewall-cmd --list-services

# Verificación de modo SELinux y etiquetado de puerto
getenforce
# Salida: Enforcing

sudo semanage port -l | grep ssh_port_t
# Salida: ssh_port_t                     tcp      22
```

---

## 04 Pruebas de Aceptación y Troubleshooting

### Casos de Prueba y Validación (QA)
1. **Verificación de Socket Activo:** Ejecución de `ss -tlpn | grep :22` confirmando que el proceso `sshd` escucha en `0.0.0.0:22`.
2. **Autenticación Estándar y Escalamiento:** Conexión exitosa desde MobaXterm (`192.168.100.15`) utilizando el usuario administrativo `jcalle` y validación de privilegios mediante `sudo -l`.
3. **Bloqueo de Superusuario:** Intento de acceso directo como `root@192.168.100.42` rechazado por el servidor con el mensaje `Permission denied, please try again`.

### Plan de Contingencia / Troubleshooting
* **Incidente:** `Network error: Connection timed out` al iniciar la sesión SSH desde el equipo anfitrión.
* **Diagnóstico:** El adaptador de red de Oracle VM VirtualBox operaba inicialmente en modo NAT, aislando la red interna de la máquina virtual respecto al host Windows.
* **Resolución Ejecutada:** Se cambió el modo de conexión del adaptador de red a **Adaptador Puente (Bridge)** vinculado a la interfaz física del equipo anfitrión, restableciendo la conectividad bidireccional ICMP y TCP.
