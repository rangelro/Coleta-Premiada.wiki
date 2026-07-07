# Diagramas Auxiliares

Esta pagina lista os diagramas auxiliares encontrados nos repositorios locais e registra lacunas quando o artefato nao foi encontrado de forma versionada.

## Diagramas encontrados

| Artefato | Caminho | Observacao |
|---|---|---|
| Diagrama de arquitetura | `Coleta-Premiada/docs/diagrams/diagrama-arquiterura.png` | Imagem versionada existente. O nome do arquivo esta como `diagrama-arquiterura.png`. |
| Diagramas C4 | `Coleta-Premiada/docs/architecture/c4/` | Fontes PlantUML e PNGs documentados em [[Modelo C4|Modelo-C4]]. |
| Documentos ADR/processo | `Coleta-Premiada/docs/adr/` | PDFs de proposta/processo de software. |
| Logs de auditoria em PDF | `Coleta-Premiada/docs/auditoria_logs/logs.pdf` | Evidencia documental de auditoria. |

## Diagrama de classes

TODO: nao foi encontrado, nos repositorios analisados, um diagrama de classes PlantUML versionado para o dominio atual.

Sugestao de escopo para criacao futura:

- `accounts.Usuario`, `accounts.Role`, `accounts.Cidade`
- `program.Programa`, `RegraPrograma`, `Imovel`, `SaldoPontos`, `Consolidacao`, `ConstantePontuacao`
- `collection.RegistroColeta`, `Evidencia`, `Contestacao`
- `coletores.Coletor`, `coleta.Imovel`, `coleta.Coleta`

## Diagrama de casos de uso

TODO: nao foi encontrado, nos repositorios analisados, um diagrama de casos de uso PlantUML versionado.

Casos de uso candidatos:

- Morador consulta pontos, beneficios, historico e abre contestacao.
- Gestor administra usuarios, programas, imoveis, consolidacoes, auditoria e relatorios.
- Supervisor consulta dados operacionais e ajusta constante de pontuacao.
- Coletor autentica, busca imovel, registra coleta e sincroniza pendencias.

## Referencias

- [[Modelo C4|Modelo-C4]]
- Repositorio principal: `Coleta-Premiada/docs/`
