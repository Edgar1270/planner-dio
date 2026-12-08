# Estrutura do planner no Notion

Crie uma página principal e cinco bases de dados. Para cada uma das quatro bases de apoio, crie a propriedade de relação **Objetivo relacionado** apontando para **Objetivos**, com limite de um objetivo, se desejado. As relações são unidirecionais neste modelo; criar propriedades inversas é opcional.

## Objetivos

| Propriedade | Tipo | Opções / uso |
| --- | --- | --- |
| Nome do objetivo | Título | Identifica o objetivo |
| Descrição | Texto | Contexto e detalhes |
| Categoria | Seleção | Estudos, Carreira, Negócio, Pessoal |
| Data de início | Data | Data real, quando conhecida |
| Prazo final | Data | Data real, quando conhecida |
| Prioridade | Seleção | Alta, Média, Baixa |
| Status | Status | Não iniciado, Em andamento, Concluído |
| Progresso | Número | Registro manual de 0 a 100 |
| Resultado esperado | Texto | Resultado final desejado |

Crie uma visualização em tabela e outra em calendário pela propriedade **Prazo final**.

## Plano de Ação

| Propriedade | Tipo | Opções / uso |
| --- | --- | --- |
| Tarefa | Título | Nome da atividade |
| Objetivo relacionado | Relação | Aponta para Objetivos |
| Descrição | Texto | Detalhes e dependências |
| Prioridade | Seleção | Alta, Média, Baixa |
| Prazo | Data | Data real, quando conhecida |
| Status | Status | Pendente, Em andamento, Concluída |
| Etapa | Seleção | Planejamento, Execução, Revisão |

Crie uma tabela e uma visualização em calendário pela propriedade **Prazo**.

## Rotina

| Propriedade | Tipo | Opções / uso |
| --- | --- | --- |
| Atividade | Título | Nome da atividade |
| Objetivo relacionado | Relação | Aponta para Objetivos |
| Dia | Seleção | Segunda-feira a Domingo |
| Horário | Texto | Horário combinado, quando conhecido |
| Duração | Número | Minutos |
| Frequência | Seleção | Diária, Semanal, Mensal |
| Status | Status | Planejada, Adiada, Realizada |

## Obstáculos e Alternativas

| Propriedade | Tipo | Opções / uso |
| --- | --- | --- |
| Obstáculo | Título | Identifica a dificuldade |
| Objetivo relacionado | Relação | Aponta para Objetivos |
| Impacto | Seleção | Alto, Médio, Baixo |
| Possível causa | Texto | Hipótese ou causa conhecida |
| Alternativa | Texto | Solução e ação preventiva |
| Status | Status | Identificado, Em resolução, Resolvido |

## Acompanhamento

| Propriedade | Tipo | Opções / uso |
| --- | --- | --- |
| Registro | Título | Identifica a revisão |
| Objetivo relacionado | Relação | Aponta para Objetivos |
| Data da revisão | Data | Quando foi feita |
| Tarefas concluídas | Número | Quantidade confirmada |
| Progresso | Número | Percentual manual de 0 a 100 |
| Dificuldades | Texto | Dificuldades e limitações |
| Próximos passos | Texto | Ações seguintes |

As visualizações de calendário só mostram registros com datas reais preenchidas. O exemplo Aurora usa dias relativos, portanto não aparecerá no calendário sem uma data de início e conversão apropriada dos prazos.
