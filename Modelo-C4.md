# Modelo C4

O Modelo C4 organiza a arquitetura em niveis progressivos:

- **Contexto**: atores, sistema principal e dependencias externas/internas relevantes.
- **Containers**: aplicacoes, bancos, filas e infraestrutura que compoem a solucao.
- **Componentes**: modulos internos relevantes de cada container.
- **Code**: nivel de classes/codigo, nao detalhado nesta entrega.

Os diagramas foram produzidos em PlantUML usando C4-PlantUML no repositorio `Coleta-Premiada`, em `docs/architecture/c4/`.

## Nivel 1 - Contexto

Mostra Gestor, Supervisor e Coletor interagindo com o Coleta Premiada, alem de Nominatim, LLM e RabbitMQ. RabbitMQ foi modelado como infraestrutura interna operada pela solucao.

![Contexto](images/c4/context.png)

Fonte no repositorio principal: `docs/architecture/c4/context.puml`.

## Nivel 2 - Containers

Mostra Core API, PostgreSQL, MS de Coleta, MongoDB, App/Frontend, RabbitMQ, MinIO, Prometheus e Grafana.

![Containers](images/c4/containers.png)

Fonte no repositorio principal: `docs/architecture/c4/containers.puml`.

## Nivel 3 - Componentes do Core

Detalha os apps e modulos do Core: `accounts`, `program`, `collection`, `reports`, `messaging`, `custom_audit`, alem das relacoes com PostgreSQL, RabbitMQ, Nominatim e LLM.

![Componentes do Core](images/c4/components-core.png)

Fonte no repositorio principal: `docs/architecture/c4/components-core.puml`.

## Nivel 3 - Componentes do MS de Coleta

Detalha os apps `coletores` e `coleta`, os services de fila/storage, o comando `reenviar_coletas` e a relacao com o `MS Consumer`.

![Componentes do MS](images/c4/components-ms.png)

Fonte no repositorio principal: `docs/architecture/c4/components-ms.puml`.

## Como regenerar os PNGs

No repositorio `Coleta-Premiada`:

```bash
docker run --rm -v "$PWD:/workspace" -w /workspace plantuml/plantuml:latest -tpng -o png docs/architecture/c4/*.puml
```

Saida esperada:

- `docs/architecture/c4/png/context.png`
- `docs/architecture/c4/png/containers.png`
- `docs/architecture/c4/png/components-core.png`
- `docs/architecture/c4/png/components-ms.png`

## Pontos em aberto

- O requisito original mencionava App React Native, mas o repositorio analisado e Next.js/React.
- Os diagramas de classe e casos de uso ainda nao foram encontrados como PlantUML versionado.
