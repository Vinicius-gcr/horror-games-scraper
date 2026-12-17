# Horror Games Data Scraper

Coleta automatizada de dados públicos sobre jogos eletrônicos de terror, feita com o [Browse AI](https://www.browse.ai/). O robô percorre a categoria de jogos de terror da Wikipédia em português e exporta os títulos e os links de cada página em CSV.

A base pode servir de contexto para chatbots especializados em jogos ou para análises sobre o catálogo do gênero.

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `jogos-de-terror.csv` | Base coletada: 100 registros com as colunas `Position`, `Game Title` e `Game Link` |
| `relatorio.pdf` | Relatório do trabalho: configuração do robô, execução, capturas de tela, desafios, aspectos éticos e conclusão |

## Como os dados foram coletados

- **Fonte:** categoria de jogos eletrônicos de terror da Wikipédia em português.
- **Ferramenta:** Browse AI.
- **Robô:** treinado para identificar a lista repetitiva de itens da página e capturar título e link de cada jogo.
- **Resultado:** 100 registros exportados em CSV.

O link do robô no painel do Browse AI está no final do relatório.

## Aspectos éticos

Foram usados apenas dados públicos da Wikipédia. O projeto respeita os termos de uso do site e evita coletas abusivas, sem sobrecarregar o servidor de origem.
