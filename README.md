# lab-cloudVM
Este repositorio es para el laboratorio VM de GCP de HPC-Bio

> **Nota sobre el cambio de puerto (Apartado 3.3):** La cuenta temporal de Qwiklabs no dispone del permiso `compute.firewalls.create` para abrir puertos nuevos hacia el exterior (solo permite el puerto 80 mediante la regla por defecto). Por este motivo, se arrancó el servidor FastAPI en el puerto `8080` y se verificó su funcionamiento desde la propia máquina virtual con `curl http://127.0.0.1:8080`, adjuntando la captura de la restricción de permisos.
