# Elastic — Observabilidad de un proxy Squid

Stack ELK (Elasticsearch, Logstash, Kibana) que recoge, parsea y visualiza los logs de acceso de un servidor proxy Squid.

## Flujo de datos

```
Squid Server → UDP :5000 → Logstash (grok SQUID3 + geoip) → Elasticsearch → Kibana
```

## Archivos del proyecto

| Archivo | Función |
|---|---|
| `docker-compose.yml` | Stack ELK (Elasticsearch, Kibana, Logstash) con entrada UDP 5000 |
| `elasticsearch.yml` | Configuración de Elasticsearch, incluidos watermarks de disco para desarrollo |
| `kibana.yml` | Configuración de Kibana |
| `logstash-squid.conf` | Pipeline: entrada UDP 5000 → filtro SQUID3 + geoip → salida a Elasticsearch |
| `patterns/squid` | Patrón SQUID3 para parsear los logs nativos de Squid |
| `send_squid_to_elk.sh` | Script en el servidor Squid que lee `access.log` y lo envía por UDP |
| `squid` | Configuración del proxy |

## Arranque

```bash
docker-compose up -d
```

Configura las credenciales con variables de entorno (`.env`): **no publiques contraseñas reales en el repositorio**.

## Experiencia detrás

Observabilidad con Grafana y Zabbix en producción, además de Elastic Stack, para métricas y alertas en todos los entornos.

## Autor

Jovanni Segura Isla — Senior DevOps Engineer | Senior Oracle DBA, 25+ años de experiencia.
