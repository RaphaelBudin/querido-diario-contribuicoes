# Contribuições ao Querido Diário

Este é o plano das minhas contribuições ao [Querido Diário](https://queridodiario.ok.org.br/), da Open Knowledge Brasil. O projeto reúne num só lugar, aberto e pesquisável, os diários oficiais dos municípios brasileiros. Ali saem gastos, licitações, nomeações e leis de cada prefeitura. Ele é reconhecido como [Digital Public Good](https://digitalpublicgoods.net/r/querido-diario).

Cada município entra no projeto por um **raspador** (*spider*, em Python/Scrapy) que busca os diários no site da prefeitura. Cada raspador aceito coloca uma cidade inteira ao alcance de qualquer cidadão, jornalista ou pesquisador, para sempre.

O código vai para o repositório oficial, [okfn-brasil/querido-diario](https://github.com/okfn-brasil/querido-diario), por pull request de um fork. Este repositório guarda só o plano, o registro do que foi enviado e as lições aprendidas.

**Estado em 26/11/2026:** plano escrito, nada enviado ainda.

## Como vou trabalhar

- O código é escrito com o Claude Code, e eu reviso, testo e respondo por cada pull request. Todo PR declara isso.
- Um PR aberto por vez. Os revisores do projeto são voluntários.
- Sigo o [guia de contribuição](https://docs.queridodiario.ok.org.br/pt-br/latest/contribuindo/guia-de-contribuicao.html) e o [CONTRIBUTING.md](https://github.com/okfn-brasil/querido-diario/blob/main/docs/CONTRIBUTING.md). Antes de começar, comento na issue para assumir a tarefa. Pelo guia, issue reservada sem PR por mais de um mês fica livre.

## Onde contribuir (levantado em 26/11/2026)

| Frente | Onde | Por que |
|---|---|---|
| 1. Revisar raspadores gerados por script | [issue 1284](https://github.com/okfn-brasil/querido-diario/issues/1284) | O próprio projeto gerou raspadores automaticamente a partir dos padrões de site conhecidos, e eles **precisam de revisão humana**. É exatamente o ponto em que IA e revisão humana se encaixam. |
| 2. Raspadores novos, começando pelos fáceis | issues com [`spider`](https://github.com/okfn-brasil/querido-diario/labels/spider) e [`dificuldade:baixa`](https://github.com/okfn-brasil/querido-diario/labels/dificuldade%3Abaixa) (68 abertas com `spider`) | Cada um é uma cidade nova no ar. |
| 3. Amazônia Legal | [meta "100 cidades da Amazônia Legal"](https://github.com/okfn-brasil/querido-diario/milestone/5) | É a região com menos transparência coberta. É a prioridade declarada do projeto. |
| 4. Manutenção | issues `[Manutenção]`, por exemplo [raspador de Belo Horizonte parou](https://github.com/okfn-brasil/querido-diario/issues/1339) | Raspador quebrado tira uma cidade do ar. Conserto rápido, impacto alto. |
| 5. Mapeamento de sistemas replicáveis | issues `[Mapeamento]` e a [lista de sistemas replicáveis](https://docs.queridodiario.ok.org.br/pt-br/latest/contribuindo/lista-sistemas-replicaveis.html) | Um padrão mapeado abre dezenas de municípios de uma vez. |

## Passos

### Passos humanos (uma vez)
1. Fazer o fork de `okfn-brasil/querido-diario` na conta pessoal do GitHub.
2. Entrar na comunidade do projeto, pelo link de Discord que está no guia, e se apresentar. Dizer que vai contribuir com assistência de IA e revisão própria.

### Trabalho da IA (por município)
1. Ler a issue e o site da prefeitura. Identificar o padrão do site: um dos sistemas replicáveis, ou um site próprio.
2. Configurar o ambiente com `uv`, como manda o CONTRIBUTING.
3. Escrever o raspador `uf_municipio.py`, ou ajustar o que foi gerado por script.
4. Rodar contra o site real com um intervalo curto de datas e conferir que os PDFs baixam e as datas batem.
5. Rodar as verificações do projeto e preparar a descrição do PR, com o resultado da execução.

### Passos humanos (por PR)
1. Comentar na issue para assumir.
2. Revisar o código e o resultado da execução.
3. Abrir o PR pela conta pessoal, com esta nota:
   > Código escrito com assistência de IA (Claude Code), revisado e testado por mim contra o site real.
4. Responder à revisão.

## Registro

| Data | Município / issue | PR | Estado |
|---|---|---|---|
| | | | |

## Pronto quando

O primeiro PR é aceito e o município aparece na busca de <https://queridodiario.ok.org.br/>.
