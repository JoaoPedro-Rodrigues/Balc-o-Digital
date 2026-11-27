# Documentação técnica — Sistema Web de Vendas

## 1. Fontes e escopo

| Arquivo de referência | O que define para este sistema |
|---|---|
| `sistema-web-vendas-aula-guiada.ipynb` (apostila) | **Fonte principal**: funcionalidades, telas, as 5 tabelas, regras de negócio, mensagens de erro, critérios de aceite, revisão técnica e roteiro de testes. |
| `roteiro_vibe_coding_completo.pdf` | Roteiro acadêmico do trabalho em grupo. Usa o "sistema web de vendas" como exemplo e exige coerência *problema → requisito → interface → código → teste*, README executável, testes com evidências e documentação honesta do que foi/não foi feito. |

**O que foi usado do PDF:** README com execução comprovada, testes das regras, rastreabilidade (seção 5) e separação clara entre o que foi testado e o que não foi (seção 9).
**O que ficou fora, por não fazer parte do pedido (sistema executável localmente):** slides, papéis da equipe, cronograma, Design System/mockups, Docker e deploy. A apostila declara explicitamente "sem nuvem e sem Docker".

Os "Desafios para os alunos" da apostila (categorias, forma de pagamento, desconto, vendedor, **login/perfis**, gráfico, lucro) são extensões opcionais, **não requisitos**; portanto **não há autenticação** nesta entrega (ver decisão D1).

## 2. Arquitetura

```
Navegador (HTML + CSS + JS)  ──fetch JSON──▶  Flask (API REST)  ──SQL parametrizado──▶  PostgreSQL
   frontend/                                      backend/                                  database/
```

| Camada | Tecnologia | Responsabilidade |
|---|---|---|
| Front-end | HTML5, CSS3, JavaScript puro (módulos ES), sem build | Telas, carrinho, formatação, exibição das mensagens da API. Nunca acessa o banco. |
| Back-end | Python 3 + Flask + psycopg2 | Validação, regras de negócio, transações, erros em JSON. |
| Banco | PostgreSQL | Persistência e última linha de defesa (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`). |

**Por que estas tecnologias:** são as da apostila (Flask, JavaScript puro, PostgreSQL); não exigem build nem Node no cliente; só 3 dependências de runtime (`Flask`, `psycopg2-binary`, `python-dotenv`) + `pytest` para testes. Não há ORM, framework JS nem camadas extras.

**Organização do back-end** (`backend/`):

| Arquivo | Papel |
|---|---|
| `app.py` | `create_app()`: registra as rotas, serve o front-end, formato JSON (dinheiro/datas) e tratamento global de erros. |
| `rotas/` | Um módulo por assunto: `clientes`, `produtos`, `estoque`, `vendas`, `relatorios`, `dashboard`. |
| `validadores.py` | Conversões e validações **puras** (sem banco/Flask), por isso testáveis isoladamente. |
| `db.py` | `transacao()` (COMMIT/ROLLBACK/fechamento automáticos), `consultar()`, `executar()`. |
| `erros.py` | `ErroApi` (status + mensagem) e leitura segura do corpo JSON. |
| `config.py` | Lê `.env`/ambiente. |

**Front-end** (`frontend/js/`): `main.js` (roteamento por hash, menu), `api.js` (cliente HTTP), `ui.js` (criação segura de elementos, formatação, mensagens) e `paginas/*.js` (uma por tela).

**Segurança aplicada:** SQL sempre parametrizado (`%s`; filtros dinâmicos só concatenam trechos fixos); senha do banco só no `.env` (ignorado pelo Git); texto vindo do banco entra no DOM como texto (nunca `innerHTML`); `%` e `_` da pesquisa são escapados; preço da venda lido do banco, nunca do cliente da API; exclusões só por `DELETE`.

## 3. Modelagem do banco (`database/schema.sql`)

```
clientes 1───N vendas 1───N itens_venda N───1 produtos 1───N movimentacoes_estoque
```

| Tabela | Colunas principais | Regras |
|---|---|---|
| `clientes` | `id`, `nome`*, `cpf`* (único, `000.000.000-00`), `telefone`, `email`, `endereco`, `data_cadastro` | `UNIQUE(cpf)` |
| `produtos` | `id`, `nome`*, `descricao`, `preco` `NUMERIC(10,2)`*, `quantidade_estoque`*, `estoque_minimo`*, `data_cadastro` | `CHECK preco > 0`, `quantidade_estoque >= 0`, `estoque_minimo >= 0` |
| `movimentacoes_estoque` | `id`, `produto_id`→produtos, `tipo` (`ENTRADA`/`SAIDA`), `quantidade`, `data_movimentacao`, `observacao` | `CHECK tipo IN (...)`, `quantidade > 0`; `ON DELETE CASCADE` |
| `vendas` | `id`, `cliente_id`→clientes, `data_venda`, `valor_total` | `CHECK valor_total >= 0`; **sem** cascade (cliente com vendas não é excluído) |
| `itens_venda` | `id`, `venda_id`→vendas, `produto_id`→produtos, `quantidade`, `preco_unitario`, `subtotal` | `CHECK quantidade > 0`; `venda_id` com cascade; `produto_id` **sem** cascade |

(* = `NOT NULL`.) Normalização: o total da venda e o saldo de estoque são valores derivados guardados por desempenho/histórico, mantidos consistentes por transação e verificados pelos testes (saldo = entradas − saídas; total = soma dos itens). `preco_unitario` é o preço **no momento da venda** (reajustes não alteram vendas antigas). Dinheiro usa `NUMERIC`, nunca `FLOAT`. Foram acrescentados índices nas chaves estrangeiras e na data da venda.

## 4. Endpoints

Formato de erro (todos): `{"erro": "mensagem", "detalhes": ["mensagem", ...]}`. Dinheiro trafega como texto com 2 casas (`"80.00"`); datas em ISO 8601.
Códigos: `200` ok · `201` criado · `400` dado inválido · `404` não existe · `409` conflito de regra (CPF duplicado, exclusão bloqueada, estoque insuficiente) · `503` banco indisponível · `500` erro inesperado.

| Método e rota | Função | Respostas de erro |
|---|---|---|
| `GET /api/saude` | API + banco respondem | 503 |
| `GET /api/clientes?busca=` | Lista/pesquisa (nome ou CPF) | |
| `GET /api/clientes/{id}` | Obtém | 404 |
| `POST /api/clientes` | Cadastra | 400, 409 (CPF) |
| `PUT /api/clientes/{id}` | Edita | 400, 404, 409 |
| `DELETE /api/clientes/{id}` | Exclui | 404, 409 (tem vendas) |
| `GET /api/produtos?busca=` | Lista/pesquisa (nome ou descrição), com `estoque_baixo` | |
| `GET /api/produtos/{id}` | Obtém | 404 |
| `POST /api/produtos` | Cadastra; `quantidade_estoque` inicial gera ENTRADA "Estoque inicial" | 400 |
| `PUT /api/produtos/{id}` | Edita nome, descrição, preço, estoque mínimo (**não** altera saldo) | 400, 404 |
| `DELETE /api/produtos/{id}` | Exclui (com seu histórico) | 404, 409 (já vendido) |
| `GET /api/estoque` | Saldo por produto (estoque baixo primeiro) | |
| `POST /api/estoque/entrada` | `{produto_id, quantidade 1..1.000.000, observacao}` | 400, 404 |
| `GET /api/estoque/movimentacoes?produto_id=` | Últimas 100 | |
| `POST /api/vendas` | `{cliente_id, itens:[{produto_id, quantidade}]}` → `{id, valor_total}` | 400, 404, 409 (estoque) |
| `GET /api/vendas` | Lista vendas | |
| `GET /api/vendas/{id}` | Cabeçalho + itens | 404 |
| `GET /api/relatorios/vendas?data_inicial=&data_final=&cliente_id=&produto_id=` | Filtros opcionais → `{resumo{quantidade,total,ticket_medio}, vendas}` | 400 (datas) |
| `GET /api/dashboard` | Indicadores, destaques, estoque baixo, 5 últimas vendas | |

Telas (front-end, rotas por hash): `#/` Dashboard · `#/clientes` · `#/produtos` · `#/estoque` · `#/vendas/nova` · `#/vendas` · `#/vendas/{id}` · `#/relatorios`.

### Fluxo de `POST /api/vendas` (uma única transação)
1. Valida o JSON; soma itens repetidos do mesmo produto.
2. Confere o cliente.
3. Para cada produto (em ordem de id): `SELECT ... FOR UPDATE` (tranca a linha), confere existência e estoque → senão `ErroApi` e **ROLLBACK** de tudo.
4. Insere `vendas`, e para cada item: `itens_venda`, baixa de estoque e `movimentacoes_estoque` `SAIDA` ("Venda #N").
5. `COMMIT`.

## 5. Requisitos da referência → implementação

IDs criados aqui a partir dos **Critérios de aceite** e da **Revisão técnica final** da apostila (que não numera requisitos).

| ID | Requisito (apostila) | Back-end | Front-end | Testes |
|---|---|---|---|---|
| RF-01 | Cadastrar cliente | `POST /api/clientes` | `paginas/clientes.js` | `test_clientes.py` |
| RF-02 | Listar clientes (+ pesquisa) | `GET /api/clientes` | idem | `test_clientes.py` |
| RF-03 | Editar cliente | `PUT /api/clientes/{id}` | idem | `test_clientes.py` |
| RF-04 | Excluir cliente | `DELETE /api/clientes/{id}` | idem | `test_clientes.py` |
| RF-05 | Cadastrar produto (com estoque inicial) | `POST /api/produtos` | `paginas/produtos.js` | `test_produtos_estoque.py` |
| RF-06 | Editar produto | `PUT /api/produtos/{id}` | idem | idem |
| RF-07 | Excluir produto | `DELETE /api/produtos/{id}` | idem | idem |
| RF-08 | Visualizar estoque (alerta de estoque baixo) | `GET /api/estoque` | `paginas/estoque.js` | idem |
| RF-09 | Registrar entrada de estoque | `POST /api/estoque/entrada` | idem | idem |
| RF-10 | Consultar movimentações | `GET /api/estoque/movimentacoes` | idem | idem |
| RF-11 | Criar venda | `POST /api/vendas` | `paginas/nova-venda.js` | `test_vendas.py` |
| RF-12 | Adicionar vários produtos | `itens[]` na venda | carrinho | `test_vendas.py` |
| RF-13 | Calcular subtotal | `itens_venda.subtotal` | prévia/carrinho (centavos inteiros) | `test_vendas.py` |
| RF-14 | Calcular total | `vendas.valor_total` | visor do total | idem |
| RF-15 | Validar estoque | `FOR UPDATE` + comparação | validação no carrinho | idem (+ concorrência) |
| RF-16 | Registrar venda no PostgreSQL | `POST /api/vendas` | — | idem |
| RF-17 | Reduzir estoque | `UPDATE produtos` na venda | — | idem |
| RF-18 | Registrar saída de estoque | `movimentacoes_estoque` `SAIDA` | — | idem |
| RF-19 | Consultar vendas | `GET /api/vendas` | `paginas/vendas.js` | idem |
| RF-20 | Detalhes da venda | `GET /api/vendas/{id}` | idem | idem |
| RF-21 | Filtrar relatório (período, cliente, produto) | `GET /api/relatorios/vendas` | `paginas/relatorios.js` | `test_relatorios_dashboard.py` |
| RF-22 | Dashboard | `GET /api/dashboard` | `paginas/dashboard.js` | idem |
| RF-23 | Executar localmente | `python backend/app.py` | servido em `/` | README |

| ID | Regra de negócio / técnica | Onde está |
|---|---|---|
| RN-01 | CPF obrigatório, 11 dígitos, gravado formatado e **único** | `validadores.formatar_cpf`; `UNIQUE`; 409 |
| RN-02 | Preço > 0; estoque e estoque mínimo ≥ 0 | `validar_produto` + `CHECK` |
| RN-03 | Estoque nunca fica negativo | validação no carrinho + `FOR UPDATE` + `CHECK` |
| RN-04 | Estoque só muda por entrada ou venda (edição não altera) | `PUT /api/produtos` |
| RN-05 | Estoque inicial vira ENTRADA no histórico; saldo = entradas − saídas | `POST /api/produtos`; teste de auditoria |
| RN-06 | Entrada: inteiro entre 1 e 1.000.000 | `validar_entrada_estoque` |
| RN-07 | Venda atômica: nada fica gravado pela metade | `db.transacao()` |
| RN-08 | Preço da venda vem do banco e fica congelado em `preco_unitario` | `rotas/vendas.py` |
| RN-09 | Cliente com vendas / produto já vendido não podem ser excluídos | FKs sem cascade → 409 |
| RN-10 | Produto nunca vendido é excluído com seu histórico | `ON DELETE CASCADE` |
| RN-11 | Estoque baixo = saldo ≤ mínimo | `estoque_baixo` (SQL) |
| RN-12 | Relatório: data final inclui o dia inteiro | `buscar_vendas` (`< dia seguinte`) |
| RN-13 | Banco indisponível → mensagem clara (503) | `app.py` |
| RN-14 | Senhas fora do código; SQL parametrizado; conexões fechadas; commit/rollback corretos | `.env`, `db.py` |

## 6. Decisões diante de ambiguidades

| # | Ambiguidade | Decisão (mais simples que cumpre o requisito explícito) |
|---|---|---|
| D1 | O pedido cita "autenticação necessária", mas a apostila não a exige (login é o *Desafio 6*) | **Não implementada** (escopo restrito às referências). Veja limitação L1. |
| D2 | A apostila é renderizada no servidor (Jinja); o pedido exige front-end consumindo a API | Front-end estático em JS puro + API JSON. Mesmas telas, campos e mensagens. |
| D3 | "Rodar front-end" separado? | O Flask serve o front-end na mesma origem: um só comando, sem CORS. |
| D4 | Datas inválidas/invertidas no relatório: a apostila exibe aviso e ignora o filtro | A API responde **400** com a mensagem (a tela a exibe); ignorar silenciosamente em API seria enganoso. |
| D5 | Códigos HTTP (a apostila só usa 400/503 no JSON de venda) | Adotado o esquema da seção 4 (409 para conflitos, 404 para inexistentes). |
| D6 | Limites das colunas (`VARCHAR`, `INTEGER`) não têm mensagem na apostila | Validados na API (ex.: nome ≤ 150) para evitar erro 500; valores acima de `INTEGER` → 400. |
| D7 | Arredondamento de preço com 3+ casas | `ROUND_HALF_UP` (padrão comercial). Descoberto por teste (o padrão do Python é *half-even*). |
| D8 | Preço digitado `1.250` (sem vírgula) | Lido como `1,25` (ponto = decimal), igual à apostila; para milhar use `1.250,00`. |
| D9 | Dados de exemplo | `seed.sql` usa os dados fictícios da apostila (inclui João da Silva e Mouse Wireless), idempotente. |
| D10 | Empate em "produto mais vendido" | Desempate por ordem alfabética do nome (como na apostila). |

## 7. Testes automatizados

`python -m pytest` → **107 testes** (resultado da última execução: 107 passed), usando banco separado e limpo a cada teste.

| Arquivo | Cobre |
|---|---|
| `test_validadores.py` (55) | CPF, conversão de preço/inteiros, validações de cliente, produto, entrada e pedido de venda |
| `test_clientes.py` | CRUD, CPF duplicado (com/sem máscara), pesquisa, proteção do histórico |
| `test_produtos_estoque.py` | estoque inicial, preço inválido, edição sem mexer no saldo, entradas, exclusões, `CHECK` do banco |
| `test_vendas.py` | cenário da apostila (R$ 160,00; 10→8), vários itens, **atomicidade (rollback)**, estoque insuficiente, preço congelado, **venda simultânea do último item**, as 4 consultas de auditoria da apostila (devem retornar 0 linhas) |
| `test_relatorios_dashboard.py` | filtros (cliente, produto, período), datas inválidas, indicadores, 503 com banco fora |

Além disso, o front-end foi exercitado em um DOM simulado (jsdom) contra a API real: cadastro, erros da API, entrada de estoque, carrinho (subtotal, soma de itens, bloqueio por estoque), finalização da venda, atualização do estoque na tela, detalhe, relatório e dashboard — 28/28 verificações. Esse roteiro **não** faz parte do repositório (evita dependência de Node).

## 8. Implementado por completo

Todos os itens RF-01 a RF-23 e RN-01 a RN-14 acima estão implementados e cobertos pelos testes descritos (RF-23 e a execução de ponta a ponta foram verificados no ambiente de desenvolvimento: Linux, Python 3.12, PostgreSQL 16).

## 9. Limitações conhecidas (honestas)

- **L1 — Sem autenticação/autorização:** qualquer pessoa que alcance a porta 5000 usa o sistema. O servidor escuta apenas em `127.0.0.1`. Não use em rede aberta.
- **L2 — Servidor de desenvolvimento:** `python backend/app.py` usa o servidor embutido do Flask com `debug=True`; não é para produção.
- **L3 — Sem pool de conexões:** uma conexão por operação (simples e suficiente para uso local).
- **L4 — Interface não validada em navegador real:** a lógica das telas foi verificada em DOM simulado; **não** foi aberta em Chrome/Firefox/Edge nem testada visualmente em celular/tablet, e o CSS responsivo não foi conferido por inspeção visual. Conferir manualmente (F12 → modo dispositivo).
- **L5 — Testado apenas em Linux:** os comandos para Windows/macOS estão no README mas não foram executados lá.
- **L6 — Sem paginação:** listas carregam todos os registros (movimentações limitadas às 100 mais recentes, como na apostila).
- **L7 — CPF validado só pelo formato** (11 dígitos), sem cálculo dos dígitos verificadores, como na apostila.
- **L8 — Fuso horário:** datas são gravadas no fuso da sessão do PostgreSQL (`TIMESTAMP` sem fuso) e exibidas como vieram.
- **L9 — Sem Docker, deploy nem os entregáveis de apresentação do PDF** (fora do pedido).
