# Tarea 5: Estresando al servidor

Pruebas de carga sobre **memoria RAM**, **CPU**, **disco** y **red** en `172.26.2.64` monitorizadas en tiempo real desde **Grafana**.

## 1. Estrés de memoria RAM

Lanzamos `stress-ng` reservando `1200M` durante `120s` con `--vm-hang 0`:

![Estrés de memoria RAM con stress-ng](/img/5.1.png)

En Grafana vemos cómo el uso de RAM sube hasta el `94.4%`:

![RAM al 94.4% en Grafana](/img/5.2.png)

## 2. Estrés de CPU

Saturamos todos los núcleos disponibles con `stress-ng --cpu $(nproc) --timeout 120s`:

![Estrés de CPU con stress-ng](/img/5.3.png)

En Grafana observamos **CPU Busy** al `100.0%` (`Sys Load` al `115.0%`) y el pico en la gráfica de CPU:

![CPU Busy al 100% en Grafana](/img/5.4.png)

![Gráfica de uso de CPU al 100%](/img/5.5.png)

## 3. Estrés de disco

Generamos operaciones de lectura y escritura en disco con `stress-ng --hdd 1 --hdd-bytes 100M --timeout 120s`:

![Estrés de disco con stress-ng](/img/5.6.png)

En Grafana sube la presión de **I/O** (`25.4%`), la carga del sistema (**Sys Load** al `167.0%`) y **Disk IOps** de escritura (`sda - Write` hasta `855 io/s`):

![Carga e I/O en Grafana](/img/5.7.png)

![Gráfica Disk IOps en Grafana](/img/5.8.png)

## 4. Estrés de red

Enviamos tráfico de red hacia la VM con `iperf3 -c 172.26.2.64 -t 60` (con `iperf3 -s` escuchando en el servidor):

![Estrés de red con iperf3](/img/5.9.png)

En Grafana observamos el tráfico entrante en **Network Traffic Basic** (`Rx enp0s3`):

![Gráfica Network Traffic Basic en Grafana](/img/5.10.png)
