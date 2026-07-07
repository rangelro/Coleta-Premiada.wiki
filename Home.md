# Coleta Premiada - Wiki

O **Coleta Premiada** e um ecossistema para incentivo a reciclagem: moradores vinculam imoveis ao programa, coletas geram pontos e os pontos sao convertidos em desconto de IPTU conforme regras do programa.

Esta Wiki consolida a documentacao operacional e arquitetural dos quatro repositorios locais usados no desenvolvimento:

- `Coleta-Premiada`: Core Django/DRF, PostgreSQL, RabbitMQ, Celery, MinIO, auditoria customizada, relatorios LLM, Nominatim e backup PostgreSQL.
- `cp-collection-ms`: MS de Coleta Django/DRF, MongoDB, MinIO e integracao RabbitMQ.
- `coleta-premiada-frontend`: frontend Next.js/React.
- `coleta-observability`: Prometheus, Grafana, node-exporter, cAdvisor, dashboards e alertas.

## Sumario

- [[Escopo do Sistema|Escopo-do-Sistema]]
- [[Funcionalidades e Requisitos|Funcionalidades-e-Requisitos]]
- [[Diagramas Auxiliares|Diagramas-Auxiliares]]
- [[Modelo C4|Modelo-C4]]
- [[Auditoria, Monitoramento e Backup|Auditoria-Monitoramento-e-Backup]]

## Portas principais

| Servico | URL local | Fonte |
|---|---|---|
| Core API | `http://localhost:8001` | `Coleta-Premiada/docker-compose.yml` |
| MS de Coleta | `http://localhost:8002` | `cp-collection-ms/docker-compose.yml` |
| Frontend | `http://localhost:3001` | `coleta-premiada-frontend/package.json` e compose |
| Prometheus | `http://localhost:9090` | `coleta-observability/docker-compose.yml` |
| Grafana | `http://localhost:3001` no repo `coleta-observability`; `http://localhost:3000` no compose opcional do Core | Ver ponto em aberto abaixo |
| RabbitMQ UI | porta de management depende do compose em uso; no Core o plugin de metricas expoe `15692` para Prometheus | `docker-compose.yml` e `monitoring/prometheus.yml` |
| MinIO Console | `http://localhost:9001` | `Coleta-Premiada/docker-compose.yml` |

## Pontos em aberto

- O repo `coleta-observability` mapeia Grafana em `3001:3000`, mesma porta local usada pelo frontend. O compose opcional `docker-compose.monitoring.yml` do Core documenta Grafana em `3000`. Ajustar a porta final escolhida para execucao integrada.
- O requisito menciona App React Native, mas o repositorio local disponivel para frontend e Next.js/React.
- As paginas antigas de historico da Wiki foram preservadas: [[Historico 1|Histórico-do-projeto-1]], [[Historico 2|Histórico-do-projeto-2]], [[Historico 3|Histórico-do-projeto-3]], [[Historico 4|Histórico-do-projeto-4]].
