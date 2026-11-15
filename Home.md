# Runbook Técnico de Infraestructura y Servicios de Red — CentOS Stream 9

**Institución:** Universidad de Cuenca — Facultad de Ingeniería  
**Asignatura:** Sistemas Operativos I (Linux) — NRC: 4292 - TICS-00087  
**Docente:** Ing. Jonnathan F. Nivicela A.  
**Estudiante:** Jordy Rolando Calle Calderón  
**Laboratorio:** C-007, Campus Balzay  
**Periodo Académico:** Septiembre 2026 - Febrero 2027  
**Fecha de Implementación:** 14 de noviembre de 2026  

---

## 1. Resumen Ejecutivo

El presente Runbook Técnico documenta la arquitectura, despliegue, endurecimiento (*hardening*) y validación operativa de los servicios críticos de infraestructura de red implementados sobre **CentOS Stream 9** (`srv-infra-ucuenca.local`). La solución integra administración remota segura (**OpenSSH**), sincronización horaria corporativa (**Chrony/NTP**), transferencia restringida de archivos (**vsftpd**) y publicación web (**Apache HTTP Server**), operando bajo un entorno virtualizado en modo Puente (*Bridge*) con políticas activas de filtrado perimetral en **Firewalld** y control de acceso obligatorio a nivel de kernel mediante **SELinux** en modo `Enforcing`.

---

## 2. Diagrama de Arquitectura y Topología Implementada

```text
+-------------------------------------------------------+
|          HOST ANFITRIÓN (WINDOWS 11 PRO)              |
|               IPv4: 192.168.100.15/24                 |
|                                                       |
|  [MobaXterm]        [Servicio W32Time]  [Navegador]   |
|  (SSH / FTP)          (Cliente NTP)     (Cliente Web) |
+-------+---------------------+----------------+--------+
        |                     |                |
        | TCP/22, 20-21       | UDP/123        | TCP/80
        | TCP/40000-40100     |                |
        v                     v                v
+-------------------------------------------------------+
|       SWITCH VIRTUAL EN MODO PUENTE (BRIDGE)          |
|              Subred: 192.168.100.0/24                 |
+---------------------------+---------------------------+
                            |
                            v
+-------------------------------------------------------+
|         SERVIDOR INVITADO (CENTOS STREAM 9)           |
|         Hostname: srv-infra-ucuenca.local             |
|               IPv4: 192.168.100.42/24                 |
|                                                       |
|  +-------------------------------------------------+  |
|  |         CAPA DE SEGURIDAD PERIMETRAL Y MAC      |  |
|  |   Firewalld (Zone: public) | SELinux: Enforcing |  |
|  +-------------------------------------------------+  |
|                                                       |
|  [sshd]         [chronyd]        [vsftpd]     [httpd] |
|  Port 22        Stratum 10       chroot     /var/www/ |
+-------------------------------------------------------+
```

---

## 3. Matriz Consolidada de Puertos, Firewalld y SELinux

| Servicio | Demonio | Protocolo / Puerto | Perfil Firewalld | Contexto / Booleano SELinux | Estado Operativo |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SSH** | `sshd` | TCP / 22 | `ssh` | `ssh_port_t` | `active (running)` |
| **NTP** | `chronyd` | UDP / 123 | `ntp` | `chronyd_t` | `active (running)` |
| **FTP** | `vsftpd` | TCP / 20, 21 y 40000–40100 | `ftp` + rango pasivo | `ftpd_full_access=on` | `active (running)` |
| **HTTP/S** | `httpd` | TCP / 80, 443 | `http`, `https` | `httpd_sys_content_t` | `active (running)` |

---

## 4. Índice de Navegación del Runbook

* [01-SSH — Administración Remota Segura](01-SSH)
* [02-NTP — Sincronización Horaria Corporativa](02-NTP)
* [03-FTP — Transferencia de Archivos Restringida](03-FTP)
* [04-HTTP — Servidor Web Corporativo](04-HTTP)

