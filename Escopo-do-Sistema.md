# Escopo do Sistema

## Objetivo

O Coleta Premiada gerencia um programa de incentivo a reciclagem em que coletas realizadas em imoveis participantes geram pontos. Esses pontos sao consolidados por ciclo e convertidos em desconto de IPTU, respeitando regras de programa e teto de desconto.

## Fluxo principal

1. **Adesao de imovel**: um imovel e cadastrado no Core (`program.Imovel`) por API em `/api/program/properties`.
2. **Geocodificacao**: quando o imovel nao possui latitude/longitude, o Core agenda `program.tasks.geocodificar_imovel` via Celery. A task consulta Nominatim e atualiza as coordenadas.
3. **Sincronizacao de imoveis via RabbitMQ**: `program.signals.publicar_imovel` publica eventos na fila `imoveis`. O MS de Coleta consome com `python manage.py consumir_imoveis` e faz upsert em seu MongoDB.
4. **Registro de coleta no MS**: o coletor autentica no MS com matricula/senha e registra coletas em `/api/coletas`. O MS persiste `coleta.Coleta` no MongoDB e pode enviar foto ao MinIO.
5. **Publicacao de coleta**: o MS publica a coleta confirmada na fila RabbitMQ `coletas` com `coleta_id`, `inscricao_imobiliaria`, `peso_total_kg` e `data_hora`.
6. **Consumo pelo Core**: `python manage.py consume_queue` consome a fila `coletas`, busca o imovel pela inscricao e evita duplicidade por `id_microservico`.
7. **Calculo de pontos**: o Core calcula `pontuacao = peso_kg * ConstantePontuacao.pontos_por_kg`.
8. **Consolidacao**: gestores executam `/api/program/consolidations/run` para agregar pontos por imovel e ciclo.
9. **Desconto no IPTU**: `program.business_rules.aplicar_teto` aplica o teto de desconto e atualiza `SaldoPontos`.

## Delimitacao por repositorio

| Repositorio | Responsabilidade |
|---|---|
| `Coleta-Premiada` | Core Django/DRF. Usuarios, roles, cidades, programas, regras, imoveis, coletas processadas, evidencias, contestacoes, saldos, consolidacoes, auditoria, relatorios LLM, mensageria, Celery, PostgreSQL, MinIO, RabbitMQ e backup do banco do Core. |
| `cp-collection-ms` | API operacional de coleta. Autenticacao de coletores, cache operacional de imoveis, busca por imovel/proximidade, registro de coletas, sincronizacao offline, upload de foto para MinIO, publicacao/consumo RabbitMQ e MongoDB. |
| `coleta-premiada-frontend` | Aplicacao web Next.js/React. Login, registro, dashboards por perfil, paginas de programas, perfil, imovel e coletas. Consome principalmente o Core API e possui helper para o MS. |
| `coleta-observability` | Stack dedicada de observabilidade com Prometheus, Grafana, node-exporter, cAdvisor, dashboards e alertas. |

## Integracoes

- **RabbitMQ**: infraestrutura interna da solucao. Transporta eventos `imoveis` e `coletas` e tambem atua como broker Celery do Core.
- **Nominatim**: servico externo consultado pelo Core para geocodificacao de enderecos.
- **LLM**: usado pelo Core para relatorios narrativos. O codigo atual usa DeepSeek via API OpenAI-compatible e tambem possui servico local via LM Studio.
- **MinIO**: storage S3-compativel para fotos/evidencias de coleta.
- **Prometheus/Grafana**: observabilidade por metricas, dashboards e alertas.

## Pontos em aberto

- O compose principal do Core nao sobe o MS de Coleta nem o frontend; eles existem em repositorios/compose separados.
- Ha uma divergencia historica entre documentacao antiga e implementacao atual sobre porta do Grafana e topologia completa de compose.
