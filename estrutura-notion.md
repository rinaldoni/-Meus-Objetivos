# Estrutura do Planner no Notion

Crie uma página principal chamada **Planner IA — Do Objetivo à Ação**. Dentro dela, crie cinco bases de dados. No Notion, use uma visualização de banco de dados (Table / Tabela), não uma tabela simples.

## 1. Base: Objetivos

| Propriedade | Tipo no Notion | Observação |
|---|---|---|
| Objetivo | Title | Nome curto e claro |
| Categoria | Select | Estudos, Carreira, Negócio, Pessoal, Outro |
| Descrição | Text | Contexto e resultado desejado |
| Data de início | Date | Início previsto |
| Prazo | Date | Data limite |
| Prioridade | Select | Alta, Média, Baixa |
| Status | Status ou Select | Não iniciado, Em andamento, Pausado, Concluído |
| Progresso (%) | Number | De 0 a 100 |
| Critério de sucesso | Text | Como saber que foi alcançado |

## 2. Base: Plano de Ação

| Propriedade | Tipo no Notion | Observação |
|---|---|---|
| Tarefa | Title | Ação iniciada por verbo |
| Objetivo relacionado | Relation | Relacionar à base Objetivos |
| Etapa | Select | Diagnóstico, Preparação, Execução, Revisão, Finalização |
| Data | Date | Prazo da tarefa |
| Prioridade | Select | Alta, Média, Baixa |
| Status | Status ou Select | Não iniciado, Em andamento, Concluído, Bloqueado |
| Duração estimada (min) | Number | Estimativa em minutos |
| Observações | Text | Instruções ou contexto |

## 3. Base: Rotina

| Propriedade | Tipo no Notion | Observação |
|---|---|---|
| Bloco de rotina | Title | Ex.: Estudo de teoria |
| Objetivo relacionado | Relation | Relacionar à base Objetivos |
| Tarefa relacionada | Relation | Relacionar à base Plano de Ação, se aplicável |
| Dia | Multi-select | Segunda a domingo |
| Horário | Text | Ex.: 08:00–09:30 |
| Frequência | Select | Diária, Semanal, Quinzenal, Pontual |
| Duração (min) | Number | Tempo previsto |
| Observações | Text | Pausas, local ou restrições |

## 4. Base: Obstáculos e Soluções

| Propriedade | Tipo no Notion | Observação |
|---|---|---|
| Obstáculo | Title | Descrição curta |
| Objetivo relacionado | Relation | Relacionar à base Objetivos |
| Probabilidade | Select | Alta, Média, Baixa |
| Impacto | Select | Alto, Médio, Baixo |
| Sinal de alerta | Text | Como perceber que está ocorrendo |
| Plano alternativo | Text | Ação para responder ao obstáculo |
| Status | Select | A monitorar, Ocorreu, Resolvido |

## 5. Base: Acompanhamento

| Propriedade | Tipo no Notion | Observação |
|---|---|---|
| Revisão | Title | Ex.: Revisão da semana 1 |
| Objetivo relacionado | Relation | Relacionar à base Objetivos |
| Data da revisão | Date | Data em que foi feita |
| Planejado | Text | O que estava previsto |
| Realizado | Text | O que realmente aconteceu |
| Dificuldades | Text | Dificuldades relatadas |
| Aprendizados | Text | O que foi aprendido |
| Próximos ajustes | Text | Mudanças acordadas |
| Progresso (%) | Number | Estimativa informada/validada |

## Relações recomendadas

- **Objetivos ↔ Plano de Ação:** um objetivo pode ter muitas tarefas.
- **Objetivos ↔ Rotina:** um objetivo pode ter vários blocos de rotina.
- **Objetivos ↔ Obstáculos e Soluções:** um objetivo pode ter vários riscos.
- **Objetivos ↔ Acompanhamento:** um objetivo pode ter várias revisões.
- **Plano de Ação ↔ Rotina:** uma tarefa pode ser executada em um ou mais blocos de rotina.

No Notion, crie a propriedade Relation em uma base e selecione a base correspondente. Se desejar, habilite a relação recíproca para visualizar a ligação nos dois lados.

## Visualizações úteis

- Objetivos: tabela geral e quadro por Status.
- Plano de Ação: quadro por Status e calendário por Data.
- Rotina: tabela agrupada por Dia.
- Obstáculos: tabela filtrada por Status diferente de Resolvido.
- Acompanhamento: tabela ordenada por Data da revisão, mais recente primeiro.

## Dados fictícios para iniciar

Na base Objetivos, adicione uma linha:
- Objetivo: Preparar-se para um concurso público
- Categoria: Estudos
- Descrição: Exemplo fictício para demonstrar o Planner
- Prioridade: Alta
- Status: Não iniciado
- Progresso (%): 0
- Critério de sucesso: Definir após consultar o edital e o formato da prova

Não invente disciplinas, datas de prova ou conteúdo programático. Esses dados só devem ser preenchidos depois de escolher um concurso real ou construir um cenário fictício explicitamente identificado.
