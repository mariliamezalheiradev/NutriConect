# Testes ponta a ponta na nuvem

Registro dos testes feitos com a **API no Render** e o **banco no Supabase** (Entrega 5).

- **API:** https://nutriconect-api.onrender.com
- **Banco:** PostgreSQL no Supabase (região São Paulo), pelo Session pooler
- **Data dos testes:** 01/12/2026
- **Como foi testado:** chamadas HTTP diretas à API na nuvem (PowerShell), com contas fictícias criadas só para o teste. Depois de cada passo, o banco foi consultado direto no Supabase para confirmar que os dados foram gravados.
- **Segredos:** nenhuma senha, chave ou endereço de banco aparece neste documento.

## Resultados

| Fluxo | O que foi feito | Esperado | Obtido | Tempo |
|---|---|---|---|---|
| Rota protegida sem token | `GET /api/ingredientes` sem token | 401 | 401 | 0,6 s |
| Cadastro de doador | `POST /api/doadores` com e-mail novo | 201 | 201 | não medido |
| Login do doador | `POST /api/auth/login` | 200 e token | 200, papel `DOADOR`, token válido por 1 h | 1,8 s |
| Login com senha errada | `POST /api/auth/login` com senha inválida | 401 | 401 ("E-mail ou senha inválidos.") | 0,9 s |
| Cadastro de ONG (CEP real) | `POST /api/receptores` com CEP 01310-100 | 201 | 201, com latitude e longitude gravadas | 7,5 s |
| Busca de ONGs próximas | `GET /api/receptores/proximos?cep=01001-000&raioKm=10` | 200 e lista | 200, 1 ONG a 2,5 km | 2 s |
| Busca com CEP inexistente | `GET /api/receptores/proximos?cep=99999-999` | 404 | 404 ("CEP não encontrado") | 0,5 s |
| Doação sem ONG | `POST /api/doacoes` com 2 itens | 201 | 201, status `PENDENTE`, sem ONG | 2,4 s |
| Doação com ONG escolhida | `POST /api/doacoes` com a ONG da busca e 2 itens | 201 | 201, status `PENDENTE`, ONG vinculada | 3 s |
| Geração de receita (Gemini) | `POST /api/receitas/gerar` com 3 ingredientes | 200 e texto | 200, receita gerada | 4 s |

## Conferência no banco (Supabase)

Consulta feita direto no banco da nuvem depois dos testes:

| Item | Valor |
|---|---|
| Tabelas `tb_...` criadas pela aplicação | 10 |
| Usuários | 3 (2 doadores e 1 ONG) |
| Ingredientes | 3 |
| Doações | 3, com 5 itens no total |
| Doações com ONG de destino | 1 |
| ONG gravada | CEP `01310100`, com latitude e longitude do CEP |

Os dados enviados pela API aparecem no banco, o que confirma que a API no Render grava no Supabase. O print do Table Editor (as 10 tabelas e a `tb_doacao` com as 3 doações) está anexado na issue #75.

## Problema encontrado e resolvido

- **O que aconteceu:** no primeiro teste, o cadastro de ONG e a busca por CEP responderam **503 "Serviço de CEP indisponível"** na nuvem, embora funcionassem no computador.
- **Causa:** o log do Render mostrou que a API de CEP (AwesomeAPI) respondia **429 `QuotaExceeded`**. Sem chave, a cota é por endereço de rede, e o Render usa endereços compartilhados com muitos outros projetos.
- **Correção:** o serviço de CEP passou a enviar a chave grátis da AwesomeAPI no cabeçalho `x-api-key`, lida da variável de ambiente `GEOCODIFICACAO_API_KEY` (PR #88). A chave foi cadastrada só no painel do Render.
- **Depois da correção:** cadastro de ONG, busca por CEP e doação com ONG passaram (tabela acima).

Durante o deploy que aplica a variável, as primeiras requisições ainda respondem 503 por alguns segundos, até o serviço trocar de versão.

## O que não foi testado

- **Pelo front-end:** os fluxos acima foram executados direto na API. O front apontando para a nuvem está descrito no README (seção "Apontando o front-end para a API na nuvem") e foi testado antes com a API local.
- **API dormindo:** o tempo da primeira chamada depois de 15 minutos parados não foi medido. O comportamento esperado do plano grátis do Render é de cerca de 50 segundos.

## Outros problemas encontrados nos testes (corrigidos)

- #84: a tela de receita mostrava "A IA está ocupada" mesmo quando o problema era outro. Corrigido no PR #91: a tela passou a mostrar a mensagem real do back-end, e a mensagem de chave ausente não expõe mais o nome da variável de ambiente.
- #85: o aviso da tela de doação mandava "usar a busca acima", mas a busca fica em outra seção. Corrigido no PR #90: o aviso agora manda abrir a seção "ONGs perto".
