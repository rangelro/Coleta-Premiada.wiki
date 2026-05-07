# Projeto Integrador Distribuidos — Registro de Progresso

**Data:** 06/05/2026  
**Repositório:** [https://github.com/rangelro/Coleta-Premiada.git](https://github.com/rangelro/Coleta-Premiada)  
**Project Board:** [Organização de Issues](https://github.com/users/rangelro/projects/2)

---

## 🧑‍💻 Participantes

- **Heitor Queiroga**  
- **Rangel Rocha**  
- **Enzo Gabriel**  
- **Luis Felipe**

---

## 💯 Pontuação

**A DEFINIR**

---

## 📋 Atividades Atribuidas

| Tarefa | Responsáveis | Nivel | Observações |
|--------|----------------|-|--------------|
| Documento de requisitos, no formato de histórias usuários | . | . | . |
| Slide | Luis | . | . |
| Planejamento de implementação de logs de auditoria para operações de banco de dados relevantes | Luis | . | . |
| Monitoramento com grafana | Luis | . | . |
| Mapeamento de endpoints | Enzo| . | . |


## 🕰️ Atividades em andamento

| Tarefa | Responsáveis | Nivel | Observações |
|--------|----------------|-|--------------|
| Diagrama de casos de uso | . | . | . |
| Representação da arquitetura de software utilizada | Rangel | . | . |
| Definição do processo de software a ser utilizado, sendo importante detalhar como será conduzido | Rangel  | . | . |
| Acrescentar no documento da atividade anterior uma seçāo com o planejamento inicial dos endpoints do(s) serviço(s) | Enzo| . | . |
| Implementar endpoints de microserviço de coleta | Heitor | . | . |
| Implementar comunicação com RabbitMQ do microserviço | Heitor | . | . |


## 🔚 Finalizadas

| Tarefa | Responsáveis | Nivel | Observações |
|--------|----------------|-|--------------|
| . | . | . | . | 

---

## 📝 Notas de reunião

### 📂 Core > Collections > `models.py`
- salvar apenas os IDs do regitro de coleta

### 👤 Core > Accounts > `models.py`
#### Classe `Usuario`
- retirar perfil de coletor
- adcionar campo CPF

### 🏠 Core > program > `models.py`
#### Classe `Imovel`
- substituir campos de cpf_titular por um foringkey para usuario(vai ter o campo cpf)
- adicionar constraint e perfil

#### Classe `SaldoPontos`
- o ciclo deve ser de apenas 1 mês
- normalizar endereço

---

## 🧩 Próximos Passos

- A DEFINIR

## 📅 Histórico de Atualizações

| Data | Alterações | Responsável |
|------|-------------|--------------|
| 07/05/2026 | Criação do documento e registro das tarefas atuais | Luis Felipe |