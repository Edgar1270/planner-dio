# Planner Inteligente — Assistente de Planejamento com IA

Um método de planejamento para transformar objetivos em ações realistas, acompanhar tarefas e revisar o progresso com apoio de inteligência artificial e Notion.

## O que está neste repositório

- `docs/estrutura-notion.md` — bases, propriedades e relações para montar o planner.
- `docs/como-usar.md` — fluxo de uso e regras para o assistente.
- `habilidades/` — cinco instruções reutilizáveis para cada etapa do método.
- `dados-exemplo/projeto-aurora.json` — estudo de caso fictício, com objetivo, plano, rotina, obstáculos e uma revisão demonstrativa.

> **Importante:** este repositório contém documentação, instruções e dados de exemplo. Ele não é um aplicativo executável e não cria bases no Notion automaticamente. Para usá-lo, configure as bases no Notion conforme o guia e copie as instruções para a ferramenta de IA de sua preferência. A disponibilidade de habilidades e conexões varia conforme a ferramenta.

## Comece aqui

1. Leia [a estrutura do Notion](docs/estrutura-notion.md) e crie as cinco bases e as relações.
2. Consulte [como usar](docs/como-usar.md) para seguir o método.
3. Escolha uma das [habilidades](habilidades/) e forneça as informações solicitadas ao assistente.
4. Explore o [Projeto Aurora](dados-exemplo/projeto-aurora.json), um exemplo totalmente fictício.
5. Registre seus próprios objetivos e revise-os com dados confirmados.

## As cinco habilidades

1. [Esclarecer e registrar objetivos](habilidades/01-esclarecer-objetivos.md)
2. [Transformar objetivos em plano de ação](habilidades/02-plano-de-acao.md)
3. [Adaptar o plano à rotina](habilidades/03-adaptar-rotina.md)
4. [Antecipar obstáculos e alternativas](habilidades/04-obstaculos-alternativas.md)
5. [Revisar o progresso](habilidades/05-revisar-progresso.md)

## Princípios

- Fazer perguntas objetivas quando faltarem informações; não inventar fatos ou prazos.
- Dividir objetivos grandes em ações possíveis, considerando tempo, recursos e limitações.
- Não marcar tarefas como concluídas sem confirmação e não inventar progresso.
- Identificar exemplos fictícios como tal e não misturá-los com resultados reais.
- Registrar o progresso manualmente; não há cálculo automático neste modelo.

## Limites e evolução

Integração com Google Agenda e ChatGPT, alertas e revisões automáticas são possibilidades futuras, não funcionalidades implementadas aqui. O exemplo usa prazos relativos porque nenhuma data de início foi definida.
