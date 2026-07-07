# Auditoria, Monitoramento e Backup

## Auditoria

A auditoria do Core esta implementada no app `custom_audit`.

### Componentes principais

| Arquivo | Responsabilidade |
|---|---|
| `custom_audit/models.py` | Model `AuditLog`, tabela `audit_log`, campos de usuario, operacao, tabela, objeto, dados antes/depois, IP e endpoint. |
| `custom_audit/signals.py` | Registra `INSERT`, `UPDATE` e `DELETE` em models principais via `pre_save`, `post_save` e `post_delete`. |
| `custom_audit/middleware.py` | Mantem contexto da request e registra leituras `SELECT` em endpoints principais. |
| `custom_audit/views.py` | Lista logs paginados e exporta CSV. |
| `custom_audit/serializers.py` | Serializer read-only de `AuditLog`. |
| `custom_audit/urls.py` | Rotas `/logs` e `/logs/export`. |

### Operacoes registradas

- `INSERT`
- `UPDATE`
- `DELETE`
- `SELECT`

### Models auditados por signals

- `Usuario`, `Role`
- `Imovel`, `Programa`, `RegraPrograma`, `SaldoPontos`, `Consolidacao`, `ConstantePontuacao`
- `RegistroColeta`, `Evidencia`, `Contestacao`

### Endpoints de auditoria

Base: `http://localhost:8001/api/audit`

| Metodo | Endpoint | Descricao |
|---|---|---|
| `GET` | `/logs` | Lista logs paginados. Restrito ao perfil `gestor`. |
| `GET` | `/logs/export?formato=csv` | Exporta CSV com os mesmos filtros. Restrito ao perfil `gestor`. |

Filtros suportados:

- `usuario_id`
- `tabela`
- `operacao`
- `data_inicio`
- `data_fim`
- `objeto_id`

Exemplo:

```bash
curl -H "Authorization: Bearer <token>" "http://localhost:8001/api/audit/logs?operacao=UPDATE&tabela=program_imovel"
```

Exportacao CSV:

```bash
curl -H "Authorization: Bearer <token>" -L "http://localhost:8001/api/audit/logs/export?formato=csv" -o audit_logs.csv
```

### Admin

O model `AuditLog` esta registrado em `custom_audit/admin.py`. Para acessar o Admin Django, crie um superusuario e use `/admin/`.

```bash
make createsuperuser
```

Ponto em aberto: nao foi encontrada credencial padrao versionada para administrador Django; o acesso deve ser criado localmente.

## Monitoramento

Ha duas configuracoes de monitoramento nos repositorios:

1. `coleta-observability`: stack dedicada com Prometheus, Grafana, node-exporter e cAdvisor.
2. `Coleta-Premiada/docker-compose.monitoring.yml`: compose opcional do Core com Prometheus, Grafana, postgres_exporter e node_exporter.

### Stack dedicada (`coleta-observability`)

Subir primeiro:

```bash
cd C:\Users\fdant\workspace\coleta-observability
docker compose up -d
```

Depois subir os demais projetos, conforme comentario do compose:

```bash
cd C:\Users\fdant\workspace\Coleta-Premiada
docker compose up -d

cd C:\Users\fdant\workspace\cp-collection-ms
docker compose up -d

cd C:\Users\fdant\workspace\coleta-premiada-frontend
docker compose up -d
```

### URLs e portas

| Servico | URL |
|---|---|
| Prometheus | `http://localhost:9090` |
| Grafana na stack `coleta-observability` | `http://localhost:3001` |
| Grafana no compose opcional do Core | `http://localhost:3000` |

Ponto em aberto: `coleta-observability` usa Grafana em `3001`, que conflita com o frontend local. Ajustar porta antes de subir tudo junto.

### Credenciais padrao do Grafana

Em `.env.example`:

```env
GF_ADMIN_USER=admin
GF_ADMIN_PASSWORD=troque_esta_senha
```

No compose, `GF_USERS_ALLOW_SIGN_UP=false`.

### Datasource e dashboards

- Datasource Prometheus provisionado em `monitoring/grafana/provisioning/datasources/prometheus.yml`.
- URL interna do datasource: `http://prometheus:9090`.
- Dashboards provisionados por arquivo em `monitoring/grafana/provisioning/dashboards/`.
- Dashboards encontrados: `coleta-premiada.json`, `cp-collection-ms.json`, `coleta-premiada-frontend.json`.

### Targets do Prometheus

Configurados em `coleta-observability/monitoring/prometheus.yml`:

- `prometheus`: `localhost:9090`
- `postgres`: `postgres-exporter:9187`
- `mongodb`: `mongodb-exporter:9216`
- `node`: `node-exporter:9100`
- `cadvisor`: `cadvisor:8080`
- `rabbitmq`: `rabbitmq:15692`
- `django-core`: `core:8000/metrics`
- `django-ms-dev`: `ms-dev:8001/metrics`

### Alertas

Alertas definidos em `monitoring/alerts.yml`:

- `PGConnectionsHigh`
- `PGSlowQuery`
- `DiskSpaceHigh`
- `RabbitMQQueueHigh`

Ponto em aberto: Alertmanager nao esta configurado; os alertas aparecem na UI do Prometheus, mas nao enviam notificacoes.

## Backup e restore

O backup do PostgreSQL do Core e feito pelo servico `db-backup`, no repositorio `Coleta-Premiada`.

### Implementacao

| Arquivo | Responsabilidade |
|---|---|
| `db-backup/Dockerfile` | Imagem do servico de backup. |
| `db-backup/entrypoint.sh` | Configura cron com `BACKUP_CRON_SCHEDULE` e mantem `crond` em foreground. |
| `db-backup/backup.sh` | Executa `pg_dump` em formato custom (`.dump`) e aplica retencao. |
| `db-backup/restore.sh` | Lista/restaura backups com `pg_restore --clean --if-exists`. |

### Configuracao padrao

Variaveis em `.env.example`:

```env
BACKUP_CRON_SCHEDULE="0 2 * * *"
BACKUP_KEEP_DAILY=7
BACKUP_KEEP_WEEKLY=4
BACKUP_WEEKLY_DAY=7
```

Destino no container:

- `/backups/postgres/daily`
- `/backups/postgres/weekly`

Volume Docker no compose principal:

- `backup-data:/backups/postgres`

### Backup manual

Via Makefile:

```bash
make db-backup
```

Ou diretamente:

```bash
docker compose exec db-backup /scripts/backup.sh
```

### Listar backups disponiveis

```bash
docker compose exec db-backup /scripts/restore.sh
```

### Restaurar backup

```bash
docker compose exec db-backup /scripts/restore.sh /backups/postgres/daily/coleta_premiada_2026-06-18_02-00-00.dump
```

Atencao: o restore pede confirmacao digitando `sim` e usa `pg_restore --clean --if-exists`. Isso remove/substitui objetos existentes no banco de destino e sobrescreve os dados atuais.

### Logs do backup

```bash
docker compose logs -f db-backup
```

## Configuracoes padrao de administradores e credenciais

| Servico | Usuario padrao/versionado | Senha |
|---|---|---|
| Django Admin | Nao ha usuario padrao versionado | Criar com `make createsuperuser` |
| Grafana | `admin` | `troque_esta_senha` no `.env.example` |
| RabbitMQ | `guest` no `.env.example` | `troque_esta_senha` no `.env.example` |
| MinIO | `minio_admin` no `.env.example` | `troque_esta_senha` no `.env.example` |

Nunca publicar `.env` com credenciais reais.
