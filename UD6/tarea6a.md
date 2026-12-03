# Tarea 6A: Crear, probar y compartir un dashboard en Grafana

En esta práctica se crea un dashboard personalizado (`Mi Dashboard - AlvaroTarea6a`) con 4 paneles en **Grafana**, se somete el servidor a pruebas de estrés para comprobar los paneles en tiempo real y se exporta el dashboard a JSON.

## 1. Crea un Dashboard personalizado

- **CPU** (`100 * (1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])))`):

![Panel CPU](/img/6a.1.png)

- **Memoria (RAM)** (`100 * (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)`):

![Panel RAM](/img/6a.2.png)

- **Disco** (`rate(node_disk_written_bytes_total[1m])`):

![Panel Disco](/img/6a.3.png)

- **Red** (`rate(node_network_receive_bytes_total{device!="lo"}[1m])`):

![Panel Red](/img/6a.4.png)

Guardamos el dashboard como **Mi Dashboard - AlvaroTarea6a** y comprobamos los 4 paneles juntos:

![Guardar Mi Dashboard - AlvaroTarea6a](/img/6a.5.png)

![Dashboard completo con 4 paneles](/img/6a.6.png)

## 2. Estresa el sistema

- **Estrés de RAM** (`stress-ng --vm 1 --vm-bytes 1G --vm-hang 0 --timeout 120s`):

![Estrés de RAM](/img/6a.7.png)

![Panel RAM durante estrés](/img/6a.8.png)

- **Estrés de Disco** (`stress-ng --hdd 1 --hdd-bytes 2G --timeout 120s`):

![Estrés de disco](/img/6a.9.png)

![Panel Disco durante estrés](/img/6a.10.png)

- **Estrés de Red** (`iperf3 -c 172.26.2.64 -t 60`):

![Estrés de red con iperf3](/img/6a.11.png)

![Panel Red durante estrés](/img/6a.12.png)

## 3. Exporta y comparte tu dashboard

Exportamos el dashboard desde **Export dashboard > Download file** en formato JSON:

![Exportar dashboard a JSON](/img/6a.13.png)
