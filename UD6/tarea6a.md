# Tarea 6A: Crear, probar y compartir un dashboard en Grafana

En esta práctica se crea un dashboard personalizado (`Mi Dashboard – Álvaro`) con 4 paneles de métricas en **Grafana**, se somete el servidor a estrés para comprobar los paneles en tiempo real y finalmente se exporta, elimina e importa el dashboard en formato JSON.

## 1. Crea un Dashboard personalizado

- **CPU** (porcentaje de uso en los últimos 5 minutos):
  ```promql
  100 * (1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])))
  ```
- **Memoria RAM** (porcentaje de memoria libre):
  ```promql
  100 * (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
  ```
- **Disco** (actividad de escritura por segundo):
  ```promql
  rate(node_disk_written_bytes_total[1m])
  ```
- **Red** (tasa de bytes recibidos en la interfaz principal en el último minuto):
  ```promql
  rate(node_network_receive_bytes_total{device!="lo"}[1m])
  ```

## 2. Estresa el sistema

*(Pendiente de capturas)*

## 3. Exporta y comparte tu dashboard

1. Exportar el dashboard a un archivo `.json`.
2. Borrar el dashboard creado.
3. Importar el archivo `.json` en Grafana y comprobar que los 4 paneles y sus consultas funcionan correctamente.

*(Pendiente de capturas)*
