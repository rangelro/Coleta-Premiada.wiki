# Funcionalidades e Requisitos

## Requisitos funcionais (RF)

| ID | Requisito | Implementacao encontrada |
|---|---|---|
| RF01 | Autenticacao e perfis | Core usa JWT SimpleJWT para `Usuario`; MS usa JWT proprio para `Coletor`. Perfis no Core: `morador`, `gestor`, `supervisor`, `gerente_geral`. |
| RF02 | Gestao de usuarios, roles e cidades | App `accounts`: `Usuario`, `Role`, `Cidade`, endpoints `/api/accounts/users`, `/roles`, `/cidades`. |
| RF03 | Gestao de programas e regras | App `program`: `Programa`, `RegraPrograma`, endpoints `/api/program/programs` e `/rules`. |
| RF04 | Cadastro de imoveis | `program.Imovel`, endpoints `/api/program/properties`; cadastro dispara signal para RabbitMQ e geocodificacao. |
| RF05 | Geocodificacao | Task Celery `program.tasks.geocodificar_imovel` usando Nominatim/geopy. |
| RF06 | Sincronizacao Core -> MS | Core publica eventos na fila `imoveis`; MS consome com `consumir_imoveis`. |
| RF07 | Registro de coletas | MS expoe `POST /api/coletas`, persiste em MongoDB e publica na fila `coletas`. |
| RF08 | Sincronizacao MS -> Core | Core consome fila `coletas` com `collection.management.commands.consume_queue`. |
| RF09 | Evidencias | Core possui `collection.Evidencia`; MS faz upload de foto de coleta para MinIO. |
| RF10 | Contestacoes | Core possui `collection.Contestacao` com fluxo `aberta`, `em_analise`, `aceita`, `negada`. |
| RF11 | Calculo de pontuacao | Core calcula pontuacao por `peso_kg * ConstantePontuacao.pontos_por_kg`. |
| RF12 | Consolidacao de beneficios | Endpoint `/api/program/consolidations/run` consolida pontos em `SaldoPontos`. |
| RF13 | Relatorios agregados | Core expoe relatorios de participacao, ranking e impacto em `/api/program/reports/*`. |
| RF14 | Relatorios narrativos via LLM | App `reports` gera relatorios em `/api/reports/generate`. |
| RF15 | Auditoria | App `custom_audit` registra `INSERT`, `UPDATE`, `DELETE` por signals e `SELECT` por middleware. |
| RF16 | Monitoramento | `django_prometheus`, exporters, Prometheus, Grafana, dashboards e alertas. |
| RF17 | Backup/restore | Servico `db-backup` executa `pg_dump` e restaura com `pg_restore`. |

## Requisitos nao funcionais / de qualidade (RNF)

| ID | Requisito | Implementacao encontrada |
|---|---|---|
| RNF01 | Rastreabilidade/auditoria | Tabela `audit_log`, endpoints de consulta/exportacao e captura de usuario, IP, endpoint, dados antes/depois. |
| RNF02 | Observabilidade | Prometheus coleta `/metrics`, RabbitMQ, PostgreSQL, MongoDB, node-exporter e cAdvisor; Grafana provisiona dashboards. |
| RNF03 | Tolerancia a falhas por filas | Eventos entre Core e MS passam por RabbitMQ; consumers usam ACK/NACK e tentativas de reconexao. |
| RNF04 | Seguranca por JWT e perfis | SimpleJWT no Core e MS; permissoes DRF por perfil e escopo por cidade. |
| RNF05 | Isolamento por containers | Docker Compose separa Core, banco, RabbitMQ, MinIO, Celery, consumers, backup e observabilidade. |
| RNF06 | Persistencia especializada | PostgreSQL no Core para dados relacionais e MongoDB no MS para operacao de campo. |
| RNF07 | Armazenamento de evidencias | MinIO/S3 para fotos e evidencias. |
| RNF08 | Manutenibilidade | Separacao entre Core, MS, Frontend e Observability; apps Django separados por dominio. |
| RNF09 | Recuperacao operacional | Backups diarios/semanais do PostgreSQL do Core com retencao configuravel. |

## Pontos em aberto e lacunas reais

- O frontend possui `proxy.ts` com logica de refresh, mas o mapeamento existente aponta que Next.js espera `middleware.ts`; a renovacao automatica pode nao estar ativa.
- O logout do frontend apaga cookies, mas o mapeamento indica que nao envia `refresh` para invalidacao no servidor.
- Algumas paginas de dashboard aparecem como stubs ou parcialmente implementadas no mapeamento de API.
- O requisito menciona App React Native; o repositorio analisado e Next.js/React.
- `coleta.management.commands.reenviar_coletas` no MS chama `publicar_coleta` com parametro `pontuacao`, mas a assinatura atual do publisher nao recebe esse argumento.
