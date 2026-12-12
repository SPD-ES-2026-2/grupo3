# Relatório Individual - Jonatas

| | |
|---|---|
| **Nome** | Jonatas Kaleb |
| **Usuário no GitHub** | [`jonatas-kalebe`](https://github.com/jonatas-kalebe) |
| **Grupo** | 3, AstroTrace |
| **Disciplina** | Software para Persistência de Dados |
| **Responsabilidades** | testes das fatias Investigação e Evento: serviços da API com repositórios simulados, controladores e persistência do desktop com SQLite em memória |

## Resumo

Fiz os testes das fatias Investigação e Evento, organizados em três camadas:

- **Serviços da API (Mockito):** a integridade referencial nos serviços das cinco raízes, com os
  repositórios simulados.
- **Controladores da API (`@WebMvcTest`):** validação das requisições, filtros das consultas e o
  subrecurso do laudo, conferindo os códigos HTTP.
- **Persistência do desktop (SQLite em memória):** o serviço de investigação contra um banco real,
  com as restrições do SQLite: transação, índice único parcial e `ON DELETE CASCADE`.

O foco foi a regra que sustenta o integrador: os identificadores precisam ser os mesmos no SQLite e
no MongoDB. Por isso vários testes conferem que ids, versões e datas são preservados quando a
investigação, a equipe ou o laudo mudam.

| Item | Quantidade |
|---|---|
| Commits na `main` (sem contar merges) | 3 |
| Pull requests | 1: [#43], aprovado pelo Bruno, com o CI verde |
| Issues sob minha responsabilidade, todas fechadas | 2: #22 e #28 |
| Testes automatizados | 38, em 4 classes, todos passando |
| Linhas nos meus commits | 725 acrescentadas e 0 removidas, em 4 arquivos novos |

Os números são da `main` no commit `c6ac019`, de 11/12/2026. A Seção 4 mostra como conferir.

## 1. Testes da Investigação e do Evento, PR [#43] (issues #22 e #28)

O PR veio de um fork, porque na etapa 1 eu ainda não estava na equipe do grupo na organização
(ver `docs/03-divisao-de-tarefas.md`).

### 1.1 Serviços da API com repositórios simulados: `ServicosDominioTest` (14 testes)

Os serviços das cinco raízes, com os repositórios do MongoDB trocados por *mocks* do Mockito:

- **Remoção recusada enquanto houver referência (409):** pesquisador que participa de
  investigação, estação com observações de câmera, evento com observações e evento com
  investigações. Também o caso livre: a estação sem observações é removida.
- **Referência inexistente apontada no campo (422):** evento inexistente em `eventoId`, estação
  inexistente em `estacaoId` e pesquisador inexistente apontando a posição na lista
  (`participantes[i].pesquisadorId`). A observação visual sem evento não consulta nada.
- **Investigação e laudo:**
  - o `PUT` da investigação preserva o laudo e o id de quem já participava;
  - gravar um laudo novo mantém o id e a data do laudo anterior;
  - o primeiro laudo recebe a data atual;
  - remover um laudo inexistente responde 404 sem gravar nada.

### 1.2 Controladores da API: `ControladorInvestigacaoTest` (9) e `ControladorEventoTest` (8)

Com `@WebMvcTest`, só a camada web, com o serviço simulado:

- **Investigação:**
  - `POST` sem líder, com dois líderes ou com o mesmo pesquisador duas vezes responde 400;
  - um laudo no corpo do `POST` é ignorado, porque ele só entra pelo subrecurso;
  - `GET ?pesquisadorId=` lista as investigações do pesquisador;
  - no subrecurso `/{id}/laudo`: `GET` sem laudo responde 404, `PUT` grava e devolve o laudo,
    confiança acima de 1 responde 400 e `DELETE` responde 204 (404 se não houver laudo).
- **Evento:**
  - `GET` sem parâmetro lista todos;
  - `?status=` aceita minúsculas e deixa o período em aberto;
  - os três filtros juntos repassam situação e período;
  - só `de` filtra a partir do instante;
  - situação fora da enumeração responde 400 com as opções válidas;
  - data fora do ISO-8601 e período invertido respondem 400;
  - `POST` com fim antes do início responde 400.

### 1.3 Persistência do desktop: `ServicoInvestigacaoTest` (7 testes)

Um banco SQLite real em memória (`jdbc:sqlite::memory:`), novo a cada teste, para exercitar as
restrições do próprio banco, e não uma simulação:

- **Agregado numa transação só:** investigação, equipe e laudo criados juntos, e o laudo sem data
  recebe o instante atual.
- **Regras da equipe:** sem líder, com dois líderes ou com pesquisador repetido, a gravação é
  recusada no campo `equipe`.
- **Troca de líder num único salvar:** rebaixa o líder antigo antes de promover o novo e mantém os
  UUIDs das linhas de participação. Promover sem rebaixar antes esbarra no índice único parcial, e
  o erro chega traduzido como "a investigação já tem um líder".
- **Remoção de membro e de laudo:** o laudo atualizado mantém o id e a data.
- **Tudo ou nada:** se a gravação do laudo falha dentro da transação, a equipe e a versão da
  investigação voltam a ser as de antes.
- **Exclusão em cascata:** excluir a investigação leva a equipe e o laudo (`ON DELETE CASCADE`).

A consulta das investigações por pesquisador e a de eventos por situação e período, no MongoDB
real com Testcontainers, ficaram no `ConsultasDominioMongoTest`, do Pedro.

| Commit | Data | Mensagem |
|---|---|---|
| [`730ce09`](https://github.com/SPD-ES-2026-2/grupo3/commit/730ce09ef65707402ed88ffe44c4e24784b32b37) | 2026-12-05 | test(desktop): investigação com equipe e laudo numa transação só (#22) |
| [`6d88fdf`](https://github.com/SPD-ES-2026-2/grupo3/commit/6d88fdfae717655f958a684ba17fb07f31a9062d) | 2026-12-05 | test(api): endpoints de investigações e de eventos (#22, #28) |
| [`38d206c`](https://github.com/SPD-ES-2026-2/grupo3/commit/38d206c77a69084e5ac2ad9eaada7be87a2b2862) | 2026-12-05 | test(api): integridade referencial nos serviços das cinco raízes (#22, #28) |

## 2. Apresentação

Na apresentação do grupo, mostrei a parte de testes: as três camadas e a diferença entre a mesma
investigação no SQLite (três tabelas ligadas por chaves estrangeiras) e no MongoDB (um documento
com a equipe em lista e o laudo embutido). Também mostrei os testes mais importantes e a execução
no terminal, sem falhas.

## 3. Issues sob minha responsabilidade

| Issue | Título | Onde foi resolvida |
|---|---|---|
| [#22](https://github.com/SPD-ES-2026-2/grupo3/issues/22) | Testes da fatia Investigação | PR [#43] |
| [#28](https://github.com/SPD-ES-2026-2/grupo3/issues/28) | Testes da fatia Evento | PR [#43] |

As duas estão sem *assignee* no GitHub porque, quando foram abertas, eu ainda não estava na equipe
da organização. O corpo de cada uma traz o meu nome como responsável.

## 4. Como conferir

Os commits, no formato das tabelas acima:

```powershell
git fetch origin
git log origin/main --author="jonatas-kalebe" --no-merges --reverse --date=short --format="%h %ad %s"
```

Os commits do PR, pelo merge dele na `main`:

```powershell
git log 4ebaccb^1..4ebaccb^2 --author="jonatas-kalebe" --no-merges --reverse --format="%h %s"   # PR #43
```

Os 38 testes, rodando só as quatro classes:

```powershell
.\mvnw.cmd -pl desktop,api -am test "-Dtest=ServicoInvestigacaoTest,ServicosDominioTest,ControladorInvestigacaoTest,ControladorEventoTest" "-Dsurefire.failIfNoSpecifiedTests=false"
```

[#43]: https://github.com/SPD-ES-2026-2/grupo3/pull/43
