<div align="center">

<img src="img/banner.svg" alt="Prometheus y Grafana - Monitorización" width="100%">

# Monitorización de Sistemas con Prometheus y Grafana

[![Prometheus](https://img.shields.io/badge/Prometheus-v2.x-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-v10.x-F46800?style=for-the-badge&logo=grafana&logoColor=white)](https://grafana.com/)
[![Linux](https://img.shields.io/badge/Linux-Debian%20%2F%20Ubuntu-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://www.debian.org/)
[![ASIR](https://img.shields.io/badge/Curso-ASIR%202%C2%BA-blue?style=for-the-badge)](https://github.com/eljoviz/prometheus-y-grafana)
[![GitHub](https://img.shields.io/badge/GitHub-eljoviz%2Fprometheus--y--grafana-181717?style=for-the-badge&logo=github)](https://github.com/eljoviz/prometheus-y-grafana)

<p align="center">
  <b>Guía Técnica y Práctica de Despliegue de Observabilidad, Métricas TSDB, Visualización, Pruebas de Carga y Alertas</b>
</p>

</div>

---

## 📑 Índice de Contenidos

0. [**0. Introducción a Prometheus y Grafana**](0.md)
   - Conceptos clave de observabilidad, modelo de métricas multidimensionales (*TSDB*), arquitectura *Pull vs Push*, ecosistema de exportadores y rol de Grafana como motor de visualización unificado.

1. [**1. Instalación y Configuración de Prometheus**](1.md)
   - Creación de usuario y grupos de sistema sin shell, descarga de binarios, estructura en `/etc/prometheus` y `/var/lib/prometheus`, archivo `prometheus.yml`, demonio systemd y comprobación en el puerto `:9090`.

2. [**2. Instalación y Configuración de Grafana**](2.md)
   - Repositorio oficial APT / paquetes deb, configuración de claves GPG, arranque y habilitación del servicio `grafana-server`, acceso inicial en el puerto `:3000` y cambio seguro de credenciales.

3. [**3. Añadir Prometheus como Data Source en Grafana**](3.md)
   - Vinculación del origen de datos, test de conectividad HTTP a `http://localhost:9090`, configuración de tiempos de muestreo (*scrape interval*) e importación del primer dashboard base.

4. [**4. Monitorización de Varios Servidores (Node Exporter)**](4.md)
   - Despliegue de `node_exporter` en nodos remotos (puerto `:9100`), recolección de métricas de CPU, RAM, red y disco, y agregación de nuevos *targets* estáticos o dinámicos en el servidor Prometheus.

5. [**5. Estresando al Servidor (Pruebas de Carga)**](5.md)
   - Inyección controlada de carga con herramientas como `stress` o `stress-ng` (CPU y memoria), análisis del comportamiento en tiempo real desde Grafana y observación del incremento en la tasa de scrapeo.

6. [**6. Consultas Personalizadas (PromQL) y Nuevos Paneles**](6.md)
   - Sintaxis esencial de **PromQL** (vectores instantáneos y de rango, funciones `rate()`, `irate()`, operadores de agregación), diseño de paneles de visualización a medida (Gauge, Time Series, Stat y Bar Gauge).

7. [**7. Sistema de Alertas con Gmail (Alerting)**](7.md)
   - Configuración de canales de contacto (*Contact Points*) en Grafana con SMTP / App Password de Gmail, definición de reglas de alerta sobre umbrales de uso de recursos y verificación de entrega de avisos.

8. [**8. Tarea Práctica: Monitorización de Bases de Datos MariaDB**](8.md)
   - Despliegue y configuración de `mysqld_exporter`, creación del usuario de monitorización en MariaDB con privilegios mínimos (`PROCESS`, `REPLICATION CLIENT`, `SELECT`), integración en Prometheus y cuadro de mando de MySQL/MariaDB en Grafana.

9. [**9. Monitorización de un Servidor Web (Apache2)**](9.md)
   - Activación de `mod_status` (`/server-status?auto`) en Apache2, despliegue de `prometheus-apache-exporter` (puerto `:9117`), integración en Prometheus, dashboard en Grafana y prueba de carga con `ab`.

---

## 🏛️ Mapa de Puertos y Servicios del Entorno

| Servicio | Puerto por Defecto | Protocolo | Función Principal |
| :--- | :---: | :---: | :--- |
| **Prometheus** | `9090` | HTTP | Servidor central TSDB, evaluación de métricas y scrapeo |
| **Grafana** | `3000` | HTTP | Interfaz web de visualización y cuadros de mando |
| **Node Exporter** | `9100` | HTTP | Exportador de telemetría del sistema operativo del host |
| **MariaDB Exporter** | `9104` | HTTP | Exportador de métricas de rendimiento y estado del SGBD |
| **Apache2 Exporter** | `9117` | HTTP | Exportador de métricas de peticiones y workers de Apache2 |
| **MariaDB Server** | `3306` | TCP | Motor de bases de datos relacional |
| **Apache2 HTTP Server** | `80` / `443` | HTTP/S | Servidor web monitorizado mediante `mod_status` |

---

<div align="center">
  <sub>Módulo de Administración de Sistemas y Redes • <b>Jose Vizuete</b> • ASIR 2º</sub>
</div>
