# Docker Compatibility Database

Base de datos de incompatibilidades para contenedores Docker.
Utilizado por el script `docker-manual-update.sh` de meeglos.

Formato:

```json
{
  "imagen": {
    "version": "motivo de incompatibilidad"
  }
}
