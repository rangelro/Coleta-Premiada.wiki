# Coleta Premiada - Wiki

O **Coleta Premiada** é um ecossistema para incentivo à reciclagem: moradores vinculam imóveis ao programa, coletas geram pontos e os pontos são convertidos em desconto de IPTU conforme regras do programa.

Esta Wiki consolida a documentação operacional e arquitetural dos quatro repositórios:

- `Coleta-Premiada`: Core Django/DRF, PostgreSQL, RabbitMQ, Celery, MinIO, auditoria customizada, relatórios LLM, Nominatim e backup PostgreSQL.
- `cp-collection-ms`: MS de Coleta Django/DRF, MongoDB, MinIO e integração RabbitMQ.
- `coleta-premiada-frontend`: frontend Next.js/React.
- `coleta-observability`: Prometheus, Grafana, node-exporter, cAdvisor, dashboards e alertas.

## Sumário

- [Escopo do Sistema](#escopo-do-sistema)
- [Funcionalidades e Requisitos](#funcionalidades-e-requisitos)
- [Diagramas Auxiliares](#diagramas-auxiliares)
- [Modelo C4](#modelo-c4)
- [Auditoria, Monitoramento e Backup](#auditoria-monitoramento-e-backup)

## Portas principais

| Serviço | URL local |
|---|---|
| Core API | `http://localhost:8001` |
| MS de Coleta | `http://localhost:8002` |
| Frontend | `http://localhost:3001` |
| Prometheus | `http://localhost:9090` |
| Grafana | `http://localhost:3001` no repo `coleta-observability`; `http://localhost:3000` no compose opcional do Core |
| MinIO Console | `http://localhost:9001` |

## Pontos em aberto

- O repo `coleta-observability` mapeia Grafana em `3001:3000`, mesma porta local usada pelo frontend. O compose opcional do Core documenta Grafana em `3000`.
- O requisito menciona App React Native, mas o repositório local disponível para frontend é Next.js/React.

---

# Escopo do Sistema

## Objetivo

O Coleta Premiada gerencia um programa de incentivo à reciclagem em que coletas realizadas em imóveis participantes geram pontos. Esses pontos são consolidados por ciclo e convertidos em desconto de IPTU, respeitando regras de programa e teto de desconto.

## Fluxo principal

1. **Adesão de imóvel**: um imóvel é cadastrado no Core (`program.Imovel`) por API em `/api/program/properties`.
2. **Geocodificação**: quando o imóvel não possui latitude/longitude, o Core agenda `program.tasks.geocodificar_imovel` via Celery. A task consulta Nominatim e atualiza as coordenadas.
3. **Sincronização de imóveis via RabbitMQ**: `program.signals.publicar_imovel` publica eventos na fila `imoveis`. O MS de Coleta consome com `python manage.py consumir_imoveis` e faz upsert no MongoDB.
4. **Registro de coleta no MS**: o coletor autentica no MS com matrícula/senha e registra coletas em `/api/coletas`. O MS persiste `coleta.Coleta` no MongoDB e pode enviar foto ao MinIO.
5. **Publicação de coleta**: o MS publica a coleta confirmada na fila RabbitMQ `coletas`.
6. **Consumo pelo Core**: `python manage.py consume_queue` consome a fila `coletas`, busca o imóvel pela inscrição e evita duplicidade por `id_microservico`.
7. **Cálculo de pontos**: o Core calcula `pontuacao = peso_kg * ConstantePontuacao.pontos_por_kg`.
8. **Consolidação**: gestores executam `/api/program/consolidations/run` para agregar pontos por imóvel e ciclo.
9. **Desconto no IPTU**: `program.business_rules.aplicar_teto` aplica o teto de desconto e atualiza `SaldoPontos`.

## Delimitação por repositório

| Repositório | Responsabilidade |
|---|---|
| `Coleta-Premiada` | Core Django/DRF. Usuários, roles, cidades, programas, regras, imóveis, coletas processadas, evidências, contestações, saldos, consolidações, auditoria, relatórios LLM, mensageria, Celery, PostgreSQL, MinIO, RabbitMQ e backup do banco do Core. |
| `cp-collection-ms` | API operacional de coleta. Autenticação de coletores, cache operacional de imóveis, busca por imóvel/proximidade, registro de coletas, sincronização offline, upload de foto para MinIO, publicação/consumo RabbitMQ e MongoDB. |
| `coleta-premiada-frontend` | Aplicação web Next.js/React. Login, registro, dashboards por perfil, páginas de programas, perfil, imóvel e coletas. Consome principalmente o Core API e possui helper para o MS. |
| `coleta-observability` | Stack dedicada de observabilidade com Prometheus, Grafana, node-exporter, cAdvisor, dashboards e alertas. |

## Integrações

- **RabbitMQ**: infraestrutura interna da solução. Transporta eventos `imoveis` e `coletas` e também atua como broker Celery do Core.
- **Nominatim**: serviço externo consultado pelo Core para geocodificação de endereços.
- **LLM**: usado pelo Core para relatórios narrativos. O código atual usa DeepSeek via API OpenAI-compatible e também possui serviço local via LM Studio.
- **MinIO**: storage S3-compatível para fotos/evidências de coleta.
- **Prometheus/Grafana**: observabilidade por métricas, dashboards e alertas.

## Pontos em aberto

- O compose principal do Core não sobe o MS de Coleta nem o frontend; eles existem em repositórios/compose separados.
- Há divergência entre documentações antigas e implementação atual sobre a porta do Grafana e a topologia completa de compose.

---

# Funcionalidades e Requisitos

## Requisitos funcionais (RF)

| ID | Requisito | Implementação encontrada |
|---|---|---|
| RF01 | Autenticação e perfis | Core usa JWT SimpleJWT para `Usuario`; MS usa JWT próprio para `Coletor`. Perfis no Core: `morador`, `gestor`, `supervisor`, `gerente_geral`. |
| RF02 | Gestão de usuários, roles e cidades | App `accounts`: `Usuario`, `Role`, `Cidade`, endpoints `/api/accounts/users`, `/roles`, `/cidades`. |
| RF03 | Gestão de programas e regras | App `program`: `Programa`, `RegraPrograma`, endpoints `/api/program/programs` e `/rules`. |
| RF04 | Cadastro de imóveis | `program.Imovel`, endpoints `/api/program/properties`; cadastro dispara signal para RabbitMQ e geocodificação. |
| RF05 | Geocodificação | Task Celery `program.tasks.geocodificar_imovel` usando Nominatim/geopy. |
| RF06 | Sincronização Core -> MS | Core publica eventos na fila `imoveis`; MS consome com `consumir_imoveis`. |
| RF07 | Registro de coletas | MS expõe `POST /api/coletas`, persiste em MongoDB e publica na fila `coletas`. |
| RF08 | Sincronização MS -> Core | Core consome fila `coletas` com `collection.management.commands.consume_queue`. |
| RF09 | Evidências | Core possui `collection.Evidencia`; MS faz upload de foto de coleta para MinIO. |
| RF10 | Contestações | Core possui `collection.Contestacao` com fluxo `aberta`, `em_analise`, `aceita`, `negada`. |
| RF11 | Cálculo de pontuação | Core calcula pontuação por `peso_kg * ConstantePontuacao.pontos_por_kg`. |
| RF12 | Consolidação de benefícios | Endpoint `/api/program/consolidations/run` consolida pontos em `SaldoPontos`. |
| RF13 | Relatórios agregados | Core expõe relatórios de participação, ranking e impacto em `/api/program/reports/*`. |
| RF14 | Relatórios narrativos via LLM | App `reports` gera relatórios em `/api/reports/generate`. |
| RF15 | Auditoria | App `custom_audit` registra `INSERT`, `UPDATE`, `DELETE` por signals e `SELECT` por middleware. |
| RF16 | Monitoramento | `django_prometheus`, exporters, Prometheus, Grafana, dashboards e alertas. |
| RF17 | Backup/restore | Serviço `db-backup` executa `pg_dump` e restaura com `pg_restore`. |

## Requisitos não funcionais / de qualidade (RNF)

| ID | Requisito | Implementação encontrada |
|---|---|---|
| RNF01 | Rastreabilidade/auditoria | Tabela `audit_log`, endpoints de consulta/exportação e captura de usuário, IP, endpoint, dados antes/depois. |
| RNF02 | Observabilidade | Prometheus coleta `/metrics`, RabbitMQ, PostgreSQL, MongoDB, node-exporter e cAdvisor; Grafana provisiona dashboards. |
| RNF03 | Tolerância a falhas por filas | Eventos entre Core e MS passam por RabbitMQ; consumers usam ACK/NACK e tentativas de reconexão. |
| RNF04 | Segurança por JWT e perfis | SimpleJWT no Core e MS; permissões DRF por perfil e escopo por cidade. |
| RNF05 | Isolamento por containers | Docker Compose separa Core, banco, RabbitMQ, MinIO, Celery, consumers, backup e observabilidade. |
| RNF06 | Persistência especializada | PostgreSQL no Core para dados relacionais e MongoDB no MS para operação de campo. |
| RNF07 | Armazenamento de evidências | MinIO/S3 para fotos e evidências. |
| RNF08 | Manutenibilidade | Separação entre Core, MS, Frontend e Observability; apps Django separados por domínio. |
| RNF09 | Recuperação operacional | Backups diários/semanais do PostgreSQL do Core com retenção configurável. |

## Pontos em aberto e lacunas reais

- O frontend possui `proxy.ts` com lógica de refresh, mas o mapeamento existente aponta que Next.js espera `middleware.ts`; a renovação automática pode não estar ativa.
- O logout do frontend apaga cookies, mas o mapeamento indica que não envia `refresh` para invalidação no servidor.
- Algumas páginas de dashboard aparecem como stubs ou parcialmente implementadas no mapeamento de API.
- O requisito menciona App React Native; o repositório analisado é Next.js/React.
- `coleta.management.commands.reenviar_coletas` no MS chama `publicar_coleta` com parâmetro `pontuacao`, mas a assinatura atual do publisher não recebe esse argumento.

---

# Diagramas Auxiliares

Esta página lista os diagramas auxiliares encontrados nos repositórios locais e registra lacunas quando o artefato não foi encontrado de forma versionada.

## Diagramas encontrados

| Artefato | Caminho | Observação |
|---|---|---|
| Diagrama de arquitetura | `Coleta-Premiada/docs/diagrams/diagrama-arquiterura.png` | Imagem versionada existente. O nome do arquivo está como `diagrama-arquiterura.png`. |
| Diagramas C4 | `Coleta-Premiada/docs/architecture/c4/` | Fontes PlantUML e PNGs documentados em [Modelo C4](#modelo-c4). |
| Documentos ADR/processo | `Coleta-Premiada/docs/adr/` | PDFs de proposta/processo de software. |
| Logs de auditoria em PDF | `Coleta-Premiada/docs/auditoria_logs/logs.pdf` | Evidência documental de auditoria. |

## Diagrama de classes

TODO: não foi encontrado, nos repositórios analisados, um diagrama de classes PlantUML versionado para o domínio atual.

Sugestão de escopo para criação futura:

- `accounts.Usuario`, `accounts.Role`, `accounts.Cidade`
- `program.Programa`, `RegraPrograma`, `Imovel`, `SaldoPontos`, `Consolidacao`, `ConstantePontuacao`
- `collection.RegistroColeta`, `Evidencia`, `Contestacao`
- `coletores.Coletor`, `coleta.Imovel`, `coleta.Coleta`

## Diagrama de casos de uso

TODO: não foi encontrado, nos repositórios analisados, um diagrama de casos de uso PlantUML versionado.

Casos de uso candidatos:

- Morador consulta pontos, benefícios, histórico e abre contestação.
- Gestor administra usuários, programas, imóveis, consolidações, auditoria e relatórios.
- Supervisor consulta dados operacionais e ajusta constante de pontuação.
- Coletor autentica, busca imóvel, registra coleta e sincroniza pendências.

---

# Modelo C4

O Modelo C4 organiza a arquitetura em níveis progressivos:

- **Contexto**: atores, sistema principal e dependências externas/internas relevantes.
- **Containers**: aplicações, bancos, filas e infraestrutura que compõem a solução.
- **Componentes**: módulos internos relevantes de cada container.
- **Code**: nível de classes/código, não detalhado nesta entrega.

Os diagramas foram produzidos em PlantUML usando C4-PlantUML no repositório `Coleta-Premiada`, em `docs/architecture/c4/`.

## Nível 1 - Contexto

Mostra Gestor, Supervisor e Coletor interagindo com o Coleta Premiada, além de Nominatim, LLM e RabbitMQ. RabbitMQ foi modelado como infraestrutura interna operada pela solução.

![Contexto](docs/architecture/c4/png/context.png)

Fonte no repositório principal: `docs/architecture/c4/context.puml`.

## Nível 2 - Containers

Mostra Core API, PostgreSQL, MS de Coleta, MongoDB, App/Frontend, RabbitMQ, MinIO, Prometheus e Grafana.

![Containers](docs/architecture/c4/png/containers.png)

Fonte no repositório principal: `docs/architecture/c4/containers.puml`.

## Nível 3 - Componentes do Core

Detalha os apps e módulos do Core: `accounts`, `program`, `collection`, `reports`, `messaging`, `custom_audit`, além das relações com PostgreSQL, RabbitMQ, Nominatim e LLM.

![Componentes do Core](docs/architecture/c4/png/components-core.png)

Fonte no repositório principal: `docs/architecture/c4/components-core.puml`.

## Nível 3 - Componentes do MS de Coleta

Detalha os apps `coletores` e `coleta`, os services de fila/storage, o comando `reenviar_coletas` e a relação com o `MS Consumer`.

![Componentes do MS](docs/architecture/c4/png/components-ms.png)

Fonte no repositório principal: `docs/architecture/c4/components-ms.puml`.

## Como regenerar os PNGs

No repositório `Coleta-Premiada`:

```bash
docker run --rm -v "$PWD:/workspace" -w /workspace plantuml/plantuml:latest -tpng -o png docs/architecture/c4/*.puml
```

Saída esperada:

- `docs/architecture/c4/png/context.png`
- `docs/architecture/c4/png/containers.png`
- `docs/architecture/c4/png/components-core.png`
- `docs/architecture/c4/png/components-ms.png`

## Pontos em aberto

- O requisito original mencionava App React Native, mas o repositório analisado é Next.js/React.
- Os diagramas de classe e casos de uso ainda não foram encontrados como PlantUML versionado.

---

# Auditoria, Monitoramento e Backup

## Auditoria

A auditoria do Core está implementada no app `custom_audit`.

### Componentes principais

| Arquivo | Responsabilidade |
|---|---|
| `custom_audit/models.py` | Model `AuditLog`, tabela `audit_log`, campos de usuário, operação, tabela, objeto, dados antes/depois, IP e endpoint. |
| `custom_audit/signals.py` | Registra `INSERT`, `UPDATE` e `DELETE` em models principais via `pre_save`, `post_save` e `post_delete`. |
| `custom_audit/middleware.py` | Mantém contexto da request e registra leituras `SELECT` em endpoints principais. |
| `custom_audit/views.py` | Lista logs paginados e exporta CSV. |
| `custom_audit/serializers.py` | Serializer read-only de `AuditLog`. |
| `custom_audit/urls.py` | Rotas `/logs` e `/logs/export`. |

### Operações registradas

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

| Método | Endpoint | Descrição |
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

Exportação CSV:

```bash
curl -H "Authorization: Bearer <token>" -L "http://localhost:8001/api/audit/logs/export?formato=csv" -o audit_logs.csv
```

### Admin

O model `AuditLog` está registrado em `custom_audit/admin.py`. Para acessar o Admin Django, crie um superusuário e use `/admin/`.

```bash
make createsuperuser
```

Ponto em aberto: não foi encontrada credencial padrão versionada para administrador Django; o acesso deve ser criado localmente.

## Monitoramento

Há duas configurações de monitoramento nos repositórios:

1. `coleta-observability`: stack dedicada com Prometheus, Grafana, node-exporter e cAdvisor.
2. `Coleta-Premiada/docker-compose.monitoring.yml`: compose opcional do Core com Prometheus, Grafana, postgres_exporter e node_exporter.

### Stack dedicada (`coleta-observability`)

Subir primeiro:

```bash
cd C:\Users\fdant\workspace\coleta-observability
docker compose up -d
```

Depois subir os demais projetos:

```bash
cd C:\Users\fdant\workspace\Coleta-Premiada
docker compose up -d

cd C:\Users\fdant\workspace\cp-collection-ms
docker compose up -d

cd C:\Users\fdant\workspace\coleta-premiada-frontend
docker compose up -d
```

### URLs e portas

| Serviço | URL |
|---|---|
| Prometheus | `http://localhost:9090` |
| Grafana na stack `coleta-observability` | `http://localhost:3001` |
| Grafana no compose opcional do Core | `http://localhost:3000` |

Ponto em aberto: `coleta-observability` usa Grafana em `3001`, que conflita com o frontend local. Ajustar porta antes de subir tudo junto.

### Credenciais padrão do Grafana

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

Ponto em aberto: Alertmanager não está configurado; os alertas aparecem na UI do Prometheus, mas não enviam notificações.

## Backup e restore

O backup do PostgreSQL do Core é feito pelo serviço `db-backup`, no repositório `Coleta-Premiada`.

### Implementação

| Arquivo | Responsabilidade |
|---|---|
| `db-backup/Dockerfile` | Imagem do serviço de backup. |
| `db-backup/entrypoint.sh` | Configura cron com `BACKUP_CRON_SCHEDULE` e mantém `crond` em foreground. |
| `db-backup/backup.sh` | Executa `pg_dump` em formato custom (`.dump`) e aplica retenção. |
| `db-backup/restore.sh` | Lista/restaura backups com `pg_restore --clean --if-exists`. |

### Configuração padrão

Variáveis em `.env.example`:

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

### Listar backups disponíveis

```bash
docker compose exec db-backup /scripts/restore.sh
```

### Restaurar backup

```bash
docker compose exec db-backup /scripts/restore.sh /backups/postgres/daily/coleta_premiada_2026-06-18_02-00-00.dump
```

Atenção: o restore pede confirmação digitando `sim` e usa `pg_restore --clean --if-exists`. Isso remove/substitui objetos existentes no banco de destino e sobrescreve os dados atuais.

### Logs do backup

```bash
docker compose logs -f db-backup
```

## Configurações padrão de administradores e credenciais

| Serviço | Usuário padrão/versionado | Senha |
|---|---|---|
| Django Admin | Não há usuário padrão versionado | Criar com `make createsuperuser` |
| Grafana | `admin` | `troque_esta_senha` no `.env.example` |
| RabbitMQ | `guest` no `.env.example` | `troque_esta_senha` no `.env.example` |
| MinIO | `minio_admin` no `.env.example` | `troque_esta_senha` no `.env.example` |

Nunca publicar `.env` com credenciais reais.
