# NutriConect

Sistema de gestão desenvolvido para apoiar Organizações Não Governamentais (ONGs) no processo de captação, organização e distribuição de alimentos doados por comércios locais. O sistema busca reduzir o desperdício alimentar e fortalecer a capacidade operacional de instituições que atuam diretamente no combate à fome.

## API na nuvem (Entrega 5)

> **🌐 URL pública da API: [https://nutriconect-api.onrender.com](https://nutriconect-api.onrender.com)**
>
> A API roda no **Render** e o banco de dados PostgreSQL no **Supabase**. Sem token, a rota `/api/ingredientes` responde `401`, o que mostra que a API está no ar e protegida.
>
> No plano gratuito do Render, a API dorme depois de 15 minutos sem uso, e a primeira requisição pode levar cerca de 50 segundos. Para usar o front-end com essa API, veja [Apontando o front-end para a API na nuvem](#apontando-o-front-end-para-a-api-na-nuvem).

## 🎥 Vídeo explicativo (Entrega 4)

> **▶️ [Assista ao vídeo do NutriConect](https://youtu.be/g0QE6MFsL3s)**
>
> Em 3 a 5 minutos, a equipe mostra as telas do aplicativo funcionando, apresenta o código do front-end e explica como ele se comunica com a API (back-end).

## Índice

* [API na nuvem (Entrega 5)](#api-na-nuvem-entrega-5)
* [Vídeo explicativo (Entrega 4)](#-vídeo-explicativo-entrega-4)
* [Sobre o Projeto](#sobre-o-projeto)
* [Contextualização: por que o ODS 2](#contextualização-por-que-o-ods-2-fome-zero-e-agricultura-sustentável)
* [O Problema](#o-problema-desperdício-de-alimentos-no-comércio-local-e-vulnerabilidade-das-ongs)
* [Objetivo do Sistema](#objetivo-do-sistema)
* [Público Alvo](#público-alvo)
* [Inteligência Artificial no Aplicativo](#inteligência-artificial-iagenerativareceitas)
* [Modelagem do Sistema (UML)](#modelagem-do-sistema-uml)
* [Arquitetura do Sistema (Modelo C4)](#arquitetura-do-sistema-modelo-c4)
* [NutriConect como SaaS](#nutriconect-como-saas)
* [Funcionalidades](#funcionalidades)
* [Tecnologias Utilizadas](#tecnologias-utilizadas)
* [Instalação](#instalação)
* [Deploy na nuvem](#deploy-na-nuvem)
* [Apontando o front-end para a API na nuvem](#apontando-o-front-end-para-a-api-na-nuvem)
* [Como Usar](#como-usar)
* [Contribuição](#contribuição)
* [Segurança](#segurança)

## Sobre o Projeto

Este repositório contém o código fonte de um sistema de gestão desenvolvido para apoiar Organizações Não Governamentais (ONGs) no processo de captação, organização e distribuição de alimentos doados por comércios locais. O sistema busca reduzir o desperdício alimentar e fortalecer a capacidade operacional de instituições que atuam diretamente no combate à fome.

## Contextualização: por que o ODS 2 (Fome Zero e Agricultura Sustentável)?

A escolha do Objetivo de Desenvolvimento Sustentável (ODS) 2, Fome Zero e Agricultura Sustentável, definido pela Agenda 2030 da ONU, se justifica pela conexão direta entre o problema identificado e as metas propostas por esse objetivo.

O ODS 2 não trata apenas da produção de alimentos, mas também da garantia de acesso a alimentação adequada e da redução de perdas ao longo de toda a cadeia produtiva e de distribuição. Entre suas metas, destaca-se o compromisso de reduzir pela metade o desperdício de alimentos per capita mundial nos níveis de varejo e consumo, além de diminuir as perdas na cadeia de produção e abastecimento.

No contexto local, observa-se um paradoxo recorrente: enquanto estabelecimentos comerciais descartam diariamente alimentos ainda próprios para consumo, famílias em situação de insegurança alimentar continuam sem acesso regular à comida. Esse projeto se propõe a atuar exatamente nessa lacuna, funcionando como uma ponte tecnológica entre a oferta (comércios com excedentes) e a demanda (ONGs que atendem populações vulneráveis), contribuindo diretamente para as metas do ODS 2.

## O Problema: Desperdício de Alimentos no Comércio Local e Vulnerabilidade das ONGs

### O desperdício nos comércios locais

Supermercados, feiras, padarias, restaurantes e outros estabelecimentos comerciais descartam, diariamente, grandes volumes de alimentos que ainda estão em condições adequadas para consumo. Esse desperdício ocorre por diversos motivos, entre eles:

* Vencimento de prazos comerciais, muitas vezes anteriores à data real de validade;
* Excesso de produção ou compra, gerando sobras não comercializadas;
* Padrões estéticos de mercado, que descartam alimentos com aparência fora do padrão, mesmo estando próprios para consumo;
* Ausência de processos estruturados de doação, que fazem com que o descarte se torne o caminho mais simples e imediato para o comerciante.

Esse cenário resulta em perdas econômicas para os comércios, impacto ambiental significativo (como emissão de gases de efeito estufa por alimentos em decomposição em aterros) e, sobretudo, no desperdício de um recurso que poderia estar suprindo necessidades básicas da população.

### A vulnerabilidade das ONGs

Do outro lado dessa cadeia, muitas ONGs que atuam na distribuição de alimentos e no combate à fome enfrentam desafios estruturais significativos:

* Dependência de doações irregulares, sem previsibilidade de volume, tipo ou frequência;
* Falta de recursos tecnológicos para gerenciar cadastros de beneficiários, estoque de doações e logística de distribuição;
* Processos manuais e descentralizados, que dificultam o registro de informações, a comunicação com doadores e a tomada de decisão;
* Limitação de equipe e infraestrutura, o que reduz a capacidade de resposta rápida a excedentes disponíveis nos comércios.

Essa combinação de fatores evidencia a necessidade de uma solução que organize, sistematize e facilite essa conexão, otimizando o aproveitamento de alimentos e fortalecendo a atuação das ONGs junto às comunidades que atendem.

## Objetivo do Sistema

Diante desse cenário, o sistema desenvolvido neste projeto tem como objetivo oferecer às ONGs uma ferramenta de gestão que permita:

* Registrar e organizar doações recebidas de comércios locais;
* Gerenciar estoque de alimentos de forma simples e acessível;
* Acompanhar a distribuição para beneficiários;
* Facilitar a comunicação e o histórico de parcerias com doadores.

Com isso, busca-se reduzir o desperdício de alimentos, fortalecer a capacidade operacional das ONGs e contribuir de forma concreta para as metas do ODS 2 no contexto local.

## Público Alvo

Dentro do projeto NutriConect, existem dois principais públicos alvo: os Doadores e os Receptores. Embora possuam necessidades e objetivos diferentes, ambos estão diretamente relacionados à proposta do aplicativo, que busca criar uma ponte entre alimentos que poderiam ser desperdiçados e pessoas ou instituições que necessitam desses recursos.

### Doadores

O primeiro público alvo é formado pelos doadores, que podem ser comerciantes, feirantes, supermercados locais, pequenos estabelecimentos e também moradores que possuam alimentos próprios para consumo que não serão mais utilizados. Esses usuários terão um papel fundamental no funcionamento do NutriConect, pois serão responsáveis por disponibilizar os alimentos que poderão ser destinados a instituições e comunidades em situação de vulnerabilidade social.

Entre as principais características desse público está a necessidade de encontrar uma forma simples, rápida e segura de realizar doações, evitando que alimentos ainda próprios para consumo sejam descartados. No caso de comerciantes e estabelecimentos, por exemplo, podem existir produtos próximos da data de validade, alimentos que não atendem mais aos padrões comerciais de aparência ou itens que não foram vendidos dentro do período esperado, mas que ainda apresentam condições adequadas para consumo.

O aplicativo pretende facilitar esse processo, permitindo que o doador informe quais alimentos estão disponíveis, a quantidade, as condições para retirada e outras informações necessárias. Dessa forma, além de contribuir para a redução do desperdício, o doador poderá participar de uma ação social de maneira prática e organizada.

### Receptores

O segundo público alvo é formado pelos receptores, que incluem gestores de Organizações Não Governamentais (ONGs), abrigos, cozinhas comunitárias, projetos sociais e outras instituições que atendam pessoas em situação de vulnerabilidade social.

Esse público enfrenta, em muitos casos, dificuldades relacionadas à falta de recursos financeiros para a aquisição regular de alimentos, além dos desafios para encontrar doações e organizar sua logística de recebimento. Por esse motivo, o NutriConect busca oferecer uma maneira mais direta de localizar alimentos disponíveis para doação e estabelecer contato com possíveis doadores.

## Modelagem do Sistema (UML)

* **Entidade (Classe Base):** Centraliza os dados cadastrais gerais e geolocalização (id: int, razaoSocial: String, cnpj: String, cep: String, telefone: String, endereco: String, latitude: double, longitude: double).
* **Usuario:** Gerencia autenticação e papéis de acesso no sistema (id: int, authId: String, nome: String, email: String, papel: String) com o método fazerLogin(): boolean.
* **Doador (Especialização de Entidade):** Representa o doador da plataforma, contendo o atributo de negócio tipoComercio: Enum.
* **ONG (Especialização de Entidade):** Representa a instituição receptora com registroSocial: String e limiteReservasAtivas: int.
* **Serviços de Localização:** O ServicoGeocodificacao faz a conversão via buscarCoordenadasPorCep(cep: String): Coordenadas, enquanto o ServicoGeolocalizacao realiza o cálculo via calcularDistanciaHaversine(...) e a ordenação de feed por proximidade via ordenarFeedPorProximidade(...).

### Diagrama do Banco de Dados (modelo conceitual)

Proposta de modelagem relacional elaborada pelo grupo:

![Diagrama do banco de dados](docs/diagrama-banco-de-dados.drawio.png)

> **Observação:** as entidades JPA implementam este diagrama (10 tabelas: `tb_usuario`, `tb_doador`, `tb_receptor`, `tb_doacao`, `tb_status_doacao`, `tb_item_doacao`, `tb_ingrediente`, `tb_estoque`, `tb_receita` e `tb_receita_ingrediente`). Pequenas diferenças: `doador` e `receptor` compartilham o `id` do `usuario` (herança JPA, equivalente à relação 1:1 do diagrama), e foram mantidos os campos extras `doador.documento`, `receptor.cnpj`, `receptor.endereco` e `ingrediente.categoria`.

### Material de referência

* [`docs/nutriconect-esqueleto-diana.zip`](docs/nutriconect-esqueleto-diana.zip): esqueleto Spring Boot elaborado pela Diana (pacote `br.com.nutriconect`), com um `GlobalExceptionHandler` e exemplos de controllers. Serve como consulta e **não faz parte da aplicação**; o tratamento de erros em uso está em `com.nutriconect.exception`.
* [`docs/REVISAO-REPOSITORIO.md`](docs/REVISAO-REPOSITORIO.md): histórico da revisão do repositório, com o status de cada problema encontrado.

## Inteligência Artificial (IAGenerativaReceitas)

Um dos grandes diferenciais do projeto é a integração com Inteligência Artificial Generativa, focada no Aproveitamento Total dos Alimentos e no combate ao desperdício.

### Como Funciona

Enquanto o sistema gerencia as doações e a logística de estoque, o serviço de IA auxilia as ONGs e doadores a reaproveitarem ao máximo os insumos disponíveis (incluindo sobras próprias para consumo, talos e cascas).

* **Entrada de Dados:** O usuário ou ONG seleciona ou digita a lista de ingredientes disponíveis em mãos (ex: arroz de ontem, casca de abóbora, frango).
* **Processamento:** A aplicação envia essa lista para a classe de serviço IAGenerativaReceitas.
* **Resposta Criativa:** A IA processa os itens e retorna uma receita culinária passo a passo, criativa e nutritiva, evitando o descarte desnecessário de alimentos.

## Arquitetura do Sistema (Modelo C4)

Para garantir que todas as frentes de desenvolvimento (Frontend e Backend) estejam alinhadas e que a integração com os serviços de Inteligência Artificial seja viável e segura, a arquitetura do NutriConect foi documentada utilizando o Modelo C4.

### Diagrama de Contexto (Nível 1)

O diagrama de contexto ilustra a visão macro do NutriConect, mostrando nossos principais usuários (Doadores e Gestores de ONG) e como o nosso sistema interage com plataformas externas para entregar valor.

> **Nota:** O Nível 1 demonstra a relação de atores externos com o ecossistema NutriConect.

![c4 nível 1](docs/c4-nivel1.jpeg)

### Diagrama de Contêineres (Nível 2)

> **Nota:** O Nível 2 deste diagrama faz um zoom no nosso sistema, detalhando os grandes blocos de execução, suas tecnologias e como os dados fluem entre eles.

![c4 nível 2](docs/c4-nivel2.jpeg)

### Justificativas Técnicas

As escolhas arquiteturais foram feitas pensando no crescimento sustentável da plataforma e na segurança dos dados:

* **Backend em Java com Spring Boot:** A escolha deste ecossistema garante alta escalabilidade para lidar com um volume crescente de doações e acessos simultâneos. Além disso, oferece um módulo nativo rigoroso de segurança (Spring Security), essencial para proteger dados sensíveis de usuários e organizações.
* **Consumo Isolado da Google Gemini API (Inteligência Artificial):** A comunicação com o Google AI Studio para a nossa geração de receitas focada no ODS 2 é feita exclusivamente pelo nosso servidor Backend (Java). Esse isolamento protege nossas chaves de API contra interceptação no lado do cliente e centraliza as regras de negócio. O aplicativo apenas interage com a nossa API, que por sua vez consome a IA e devolve o resultado seguro.
* **Banco de Dados Relacional (PostgreSQL/MySQL):** Garante a integridade referencial complexa necessária para vincular de forma consistente os Doadores, ONGs, Estoques e Históricos de Transações.
* **Integração com API de Geocodificação:** Vital para o nosso algoritmo de Matching Geográfico por Raio. O backend converte os CEPs cadastrados em coordenadas (Latitude e Longitude), permitindo que o sistema calcule a distância e sugira as ONGs mais próximas de forma eficiente.

## NutriConect como SaaS

**O que é SaaS?** SaaS (Software como Serviço) significa que o usuário usa o sistema pela internet, sem instalar servidor nem banco de dados no próprio computador. No NutriConect, a API e o banco de dados ficam hospedados na nuvem, e o usuário só usa o front-end.

**Onde cada parte roda:**

- **Front-end:** no aparelho do usuário (navegador).
- **API (back-end):** no Render.
- **Banco de dados (PostgreSQL):** no Supabase.
- **Inteligência artificial:** no Google Gemini.

**Por que isso ajuda uma ONG pequena:** ela não precisa de computador servidor, de técnico nem de manutenção. A IA fica disponível sem a ONG instalar nada.

**O que muda para o projeto:** quando atualizamos a API, a atualização vale para todos os usuários ao mesmo tempo.

### Fluxo

```text
App (navegador) -> API (Render) -> Banco (Supabase)
                        |
                        v
                  Google Gemini
```

## Funcionalidades

### Disponíveis nesta versão
* **Cadastro de doadores**, com senha criptografada (BCrypt) e verificação de e-mail duplicado.
* **Cadastro de receptores (ONGs) com geocodificação**: a ONG informa o CEP, o servidor converte o CEP em latitude e longitude pela AwesomeAPI (gratuita; em hospedagens com IP compartilhado, como o Render, use a chave grátis em `GEOCODIFICACAO_API_KEY`) e guarda as coordenadas no banco.
* **Busca de ONGs próximas**: dado o CEP do doador e um raio em km, devolve as ONGs dentro do raio, da mais perto para a mais longe, com a distância em linha reta (fórmula de Haversine).
* **Login com Spring Security e token JWT**: as rotas, exceto o cadastro de doador, o cadastro de ONG e o login, exigem o token. Os papéis `DOADOR` e `RECEPTOR` definem o que cada usuário pode fazer; só um doador registra doações, e sempre em seu próprio nome.
* **Cadastro e listagem de ingredientes** (nome, categoria, unidade e validade).
* **Registro de doações com vários itens**: cada doação tem um doador, um ou mais itens (ingrediente + quantidade) e, opcionalmente, um receptor; nasce com o status `PENDENTE` (os status ficam em uma tabela própria).
* **Geração de receitas com IA (Google Gemini)**: a partir de uma lista de ingredientes, devolve uma receita de aproveitamento total, alinhada ao ODS 2. Inclui tempo limite e novas tentativas automáticas quando o serviço está sobrecarregado.
* **Validação de dados e respostas de erro padronizadas** em JSON (`400`, `404`, `405`, `422`, `500` e `503`), sem expor detalhes internos.
* **Modelo de dados relacional alinhado ao diagrama do grupo**: usuário, doador, receptor, doação, item da doação, status da doação, ingrediente, estoque, receita e receita–ingrediente (10 tabelas).
* **API e banco hospedados na nuvem**: a API roda no Render (Docker, plano gratuito) e o PostgreSQL no Supabase, com URL pública. Os segredos ficam nas variáveis de ambiente do Render, fora do código.
* **Front-end em React (2 telas)**, que consome a API do back-end:
  * **Acesso** (`/`): apresentação do projeto, com login e cadastro de doador ou ONG.
  * **Painel** (`/painel`, só para quem fez login): buscar ONGs próximas pelo CEP, registrar uma nova doação e gerar uma receita com IA.

### Como o front-end se comunica com a API
Todas as chamadas passam pela função `api()` em [`frontend/src/services/api.js`](frontend/src/services/api.js), que usa o `fetch` do navegador:

1. Monta a URL a partir de `VITE_API_URL` (padrão `http://localhost:8080`) e envia o corpo em JSON.
2. Depois do login, o token JWT devolvido pela API fica no `localStorage` e vai no cabeçalho `Authorization: Bearer <token>` de cada requisição.
3. Se a API responde com erro, a mensagem padronizada do back-end (campo `mensagem`) é mostrada na tela.

| Tela / componente | Método | Endereço |
|---|---|---|
| Login (`LoginForm`) | `POST` | `/api/auth/login` |
| Cadastro (`CadastroForm`) | `POST` | `/api/doadores` ou `/api/receptores` |
| ONGs perto (`BuscaOngs`) | `GET` | `/api/receptores/proximos` |
| Nova doação (`NovaDoacao`) | `GET` / `POST` | `/api/ingredientes` / `/api/doacoes` |
| Gerar receita (`GerarReceita`) | `GET` / `POST` | `/api/ingredientes` / `/api/receitas/gerar` |

O back-end libera o endereço do front-end local por CORS (veja [Segurança](#segurança)), e a chave do Gemini nunca chega ao navegador: o front-end só conversa com a nossa API.

### Planejadas
* Gestão de estoque com data de validade.
* Listagem, acompanhamento e atualização do status das doações.
* Sugerir a ONG mais próxima já no registro da doação (hoje a busca por proximidade é uma consulta separada).
* Salvar no banco as receitas geradas pela IA.

## Tecnologias Utilizadas

| Área | Tecnologia |
|---|---|
| Linguagem | Java 17 |
| Framework | Spring Boot 3.2.5 (Spring Web, Spring Data JPA, Bean Validation) |
| Banco de dados | PostgreSQL (produção/desenvolvimento) e H2 em memória (testes) |
| Persistência | JPA / Hibernate |
| Segurança | Spring Security (filtros, papéis), tokens JWT assinados com HS256 e BCrypt para senhas |
| Inteligência Artificial | Google Gemini API, consumida apenas pelo backend |
| Front-end | React 19, React Router e Vite |
| Build | Maven (back-end) e npm (front-end) |
| Contêineres | Docker (Dockerfile em duas etapas: Maven compila e uma imagem menor só roda o `.jar`) |
| Hospedagem da API | Render (plano gratuito, via Docker) |
| Banco na nuvem | PostgreSQL no Supabase (conexão pelo Session pooler) |
| Testes | JUnit 5, Mockito e Spring Test (`MockRestServiceServer`) |
| Arquitetura e modelagem | Modelo C4 e diagramas UML (veja as seções acima) |

## Instalação

### Pré-requisitos
* **JDK 17 ou superior**
* **PostgreSQL 15 ou superior** (testado com a 17)
* **Maven 3.9+**, ou o IntelliJ IDEA, que já traz o Maven embutido
* Uma **chave da API do Google Gemini** (criada no [Google AI Studio](https://aistudio.google.com/apikey)), necessária só para gerar receitas
* **Node.js LTS** (já traz o npm), para rodar o front-end

### 1. Clonar o repositório
```bash
git clone https://github.com/mariliamezalheiradev/NutriConect.git
cd NutriConect
```

### 2. Criar o banco de dados
No pgAdmin ou no `psql`:
```sql
CREATE DATABASE nutriconect;
```
As tabelas são criadas automaticamente na primeira execução.

> **Já rodou uma versão anterior do projeto?** O modelo de dados mudou (por exemplo, `tb_doacao` agora tem itens e status em tabelas próprias). Como não há ferramenta de migração, recrie o banco antes de subir esta versão: no pgAdmin, apague o banco `nutriconect` e crie-o de novo, ou execute `DROP SCHEMA public CASCADE; CREATE SCHEMA public;` conectado a ele.

### 3. Configurar as variáveis de ambiente
Nenhum segredo fica no código: a aplicação lê tudo de variáveis de ambiente.

| Variável | Obrigatória | Padrão | Descrição |
|---|---|---|---|
| `DB_URL` | não | `jdbc:postgresql://localhost:5432/nutriconect` | URL do banco |
| `DB_USER` | não | `postgres` | Usuário do banco |
| `DB_PASSWORD` | sim, se o usuário tiver senha | vazio | Senha do banco |
| `GEMINI_API_KEY` | só para gerar receitas | vazio | Chave da API do Gemini |
| `GEMINI_MODEL` | não | `gemini-flash-latest` | Modelo do Gemini, caso o padrão seja descontinuado |
| `JWT_SECRET` | recomendada | gerada ao iniciar | Segredo que assina os tokens de login, com **no mínimo 32 caracteres**. Sem ela, a aplicação gera um segredo aleatório a cada início e os tokens deixam de valer ao reiniciar |
| `JWT_EXPIRACAO_MINUTOS` | não | `60` | Validade do token, em minutos |
| `GEOCODIFICACAO_URL` | não | `https://cep.awesomeapi.com.br/json/` | Endereço da API que converte CEP em coordenadas. Só mude para trocar de API |
| `GEOCODIFICACAO_API_KEY` | recomendada na nuvem | vazio | Chave grátis da AwesomeAPI (conta em awesomeapi.com.br, seção **API Keys**; 100 mil consultas por mês). Sem ela, hospedagens com IP compartilhado, como o Render, recebem o erro `429` e o cadastro de ONG e a busca por CEP falham. É enviada no cabeçalho `x-api-key` |

> **Nunca** escreva a chave ou a senha em arquivos do projeto nem as envie ao Git.

**Gerando o `JWT_SECRET`** (uma vez, e guarde o valor só no seu computador). No PowerShell:
```powershell
$b = New-Object byte[] 48; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); [Convert]::ToBase64String($b)
```
ou, onde houver o `openssl` (Linux, macOS, Git Bash): `openssl rand -base64 48`. Se você trocar o segredo, os tokens já emitidos deixam de valer e é preciso fazer login de novo.

### 4. Executar

**Pelo IntelliJ IDEA**
1. Abra a pasta do projeto (**File → Open**) e aguarde o Maven carregar as dependências.
2. Abra `NutriConectApplication.java` e clique no triângulo verde ao lado do `main`.
3. Em **Edit Configurations → Modify options → Environment variables**, informe, por exemplo:
   `DB_PASSWORD=sua_senha;GEMINI_API_KEY=sua_chave;JWT_SECRET=seu_segredo`

**Pelo terminal**

Linux/macOS:
```bash
export DB_PASSWORD=sua_senha
export GEMINI_API_KEY=sua_chave
export JWT_SECRET=seu_segredo
mvn spring-boot:run
```
Windows (PowerShell):
```powershell
$env:DB_PASSWORD = "sua_senha"
$env:GEMINI_API_KEY = "sua_chave"
$env:JWT_SECRET = "seu_segredo"
mvn spring-boot:run
```

A aplicação sobe em `http://localhost:8080`. O console termina com `Started NutriConectApplication`.

### 5. Executar o front-end
Com o back-end rodando, abra outro terminal:
```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```
No Windows (cmd), use `copy .env.example .env` no lugar do `cp`. O `.env` define `VITE_API_URL`, o endereço da API (padrão `http://localhost:8080`).

O aplicativo abre em `http://localhost:5173`. Cadastre-se como doador, faça login e use o Painel.

### 6. Executar os testes
```bash
mvn clean test
```
Os testes usam um banco H2 em memória e não precisam de PostgreSQL nem de chave do Gemini.

## Deploy na nuvem

A API roda no **Render** (a partir do `Dockerfile` da raiz do projeto) e o banco PostgreSQL roda no **Supabase**. Todas as configurações e segredos ficam nas **variáveis de ambiente** do painel do Render, e **nenhum valor real** aparece neste repositório.

| Variável | Para que serve | De onde vem o valor |
|---|---|---|
| `DB_URL` | Endereço do banco, no formato `jdbc:postgresql://<host-do-pooler>:5432/postgres?sslmode=require` | Supabase: botão **Connect** → **Connection string** → **JDBC** → **Session pooler** |
| `DB_USER` | Usuário do banco (no pooler tem a forma `postgres.<código-do-projeto>`) | Supabase, na mesma tela da `DB_URL` |
| `DB_PASSWORD` | Senha do banco | A senha definida ao criar o projeto no Supabase |
| `JWT_SECRET` | Segredo que assina os tokens de login (mínimo de 32 caracteres) | Gerado **só para a nuvem**, diferente do usado no computador (veja "Gerando o `JWT_SECRET`" na seção de instalação) |
| `GEMINI_API_KEY` | Chave da API do Gemini, usada para gerar receitas | Google AI Studio |
| `GEOCODIFICACAO_API_KEY` | Chave da API de CEP (AwesomeAPI), usada no cadastro de ONG e na busca por CEP | Conta gratuita em awesomeapi.com.br, seção **API Keys** |
| `PORT` | Porta em que a API escuta | O próprio Render define esta variável; não é preciso cadastrá-la |

As variáveis opcionais (`GEMINI_MODEL`, `JWT_EXPIRACAO_MINUTOS` e `GEOCODIFICACAO_URL`) estão descritas na seção de instalação.

**Por que os segredos ficam no painel do Render e não no código?** Tudo o que vai para o GitHub fica visível no histórico do repositório, e uma senha ou chave publicada ali precisa ser considerada vazada. Guardando os valores só no painel do Render, o código pode ser público e os segredos podem ser trocados sem alterar o projeto, bastando editar a variável e reiniciar o serviço.

**Cuidados com o plano gratuito**
* Use o **Session pooler** do Supabase na `DB_URL`, e não a conexão direta: a conexão direta só funciona por IPv6, que o Render gratuito não tem.
* No Render gratuito, a API **dorme** depois de 15 minutos sem uso e a primeira requisição demora cerca de 50 segundos. Abra a URL da API alguns minutos antes de uma demonstração.
* O Supabase gratuito **pausa** o projeto depois de 7 dias sem uso. Para reativar, entre no painel e clique em **Restore**.
* Sem a `GEOCODIFICACAO_API_KEY`, o Render pode receber erro `429` da API de CEP (a cota é por endereço de rede e o do Render é compartilhado). Nesse caso, o cadastro de ONG e a busca por CEP respondem `503`.

## Apontando o front-end para a API na nuvem

Para o front-end usar a API publicada no Render, em vez de uma API rodando no seu computador:

1. Entre na pasta `frontend`.
2. Crie o arquivo `.env` a partir do modelo:
   ```
   copy .env.example .env
   ```
   No Linux, macOS ou Git Bash, use `cp .env.example .env`.
3. Abra o `.env` e defina a URL da API:
   ```
   VITE_API_URL=https://nutriconect-api.onrender.com
   ```
   Não deixe espaços antes ou depois do `=` e não coloque barra no final da URL.
4. Instale as dependências e rode o servidor de desenvolvimento:
   ```
   npm install
   npm run dev
   ```
5. Acesse http://localhost:5173.

O arquivo `.env` não vai para o repositório, porque está no `.gitignore`. Se o `npm run dev` já estava rodando quando você editou o `.env`, pare o servidor com `Ctrl+C` e rode de novo, pois o Vite só lê a variável na inicialização.

**Atenção:** a API está no plano gratuito do Render, que entra em modo de espera após 15 minutos sem uso. A primeira requisição pode levar cerca de 50 segundos. Se aparecer "Não foi possível conectar à API", espere um minuto e tente novamente.

## Como Usar

A API recebe e devolve JSON. Os exemplos abaixo usam `curl`; no IntelliJ você pode colar o mesmo conteúdo em um arquivo `.http`, e no Postman basta criar as requisições com o mesmo método, endereço e corpo.

Com exceção do cadastro de doador, do cadastro de ONG e do login, **todas as rotas exigem o token** no cabeçalho `Authorization: Bearer <token>`.

| Método | Endereço | Quem acessa | Função |
|---|---|---|---|
| `POST` | `/api/doadores` | público | Cadastra um doador |
| `POST` | `/api/receptores` | público | Cadastra uma ONG e guarda as coordenadas do CEP |
| `GET` | `/api/receptores/proximos` | qualquer usuário logado | Lista as ONGs dentro de um raio, da mais perto para a mais longe |
| `POST` | `/api/auth/login` | público | Faz login e devolve o token |
| `POST` | `/api/ingredientes` | qualquer usuário logado | Cadastra um ingrediente |
| `GET` | `/api/ingredientes` | qualquer usuário logado | Lista os ingredientes |
| `POST` | `/api/doacoes` | somente `DOADOR` | Registra uma doação em nome do próprio doador |
| `POST` | `/api/receitas/gerar` | qualquer usuário logado | Gera uma receita com IA |

### Fluxo básico
**1. Cadastrar um doador**
```bash
curl -X POST http://localhost:8080/api/doadores \
  -H "Content-Type: application/json" \
  -d '{"nome":"Mercado Bom Preço","email":"contato@bompreco.com","senha":"senha123","telefone":"11999990000","documento":"12345678000199"}'
```
Resposta (`201`): `{"id":1,"nome":"Mercado Bom Preço","email":"contato@bompreco.com"}`. A senha é guardada criptografada (BCrypt) e nunca é devolvida.

**2. Fazer login**
```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"contato@bompreco.com","senha":"senha123"}'
```
Resposta (`200`): `{"token":"eyJ...","tipo":"Bearer","expiraEmSegundos":3600,"papel":"DOADOR"}`. Copie o valor de `token`; nos próximos passos ele vai no cabeçalho `Authorization`. Se o e-mail ou a senha estiverem errados, a resposta é `401` com a mesma mensagem nos dois casos.

**3. Cadastrar um ingrediente**
```bash
curl -X POST http://localhost:8080/api/ingredientes \
  -H "Authorization: Bearer SEU_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nome":"Arroz","categoria":"Grãos","unidade":"kg","validade":"2026-12-31"}'
```

**4. Registrar uma doação** (use o `id` do ingrediente devolvido no passo anterior)
```bash
curl -X POST http://localhost:8080/api/doacoes \
  -H "Authorization: Bearer SEU_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"itens":[{"ingredienteId":1,"quantidade":10.5}]}'
```
O doador é sempre o usuário logado, identificado pelo token. Se você enviar `doadorId`, ele precisa ser o seu próprio id, senão a resposta é `403`. Uma doação pode ter vários itens (um por ingrediente, sem repetir o mesmo ingrediente) e nasce com o status `PENDENTE`. O campo `receptorId` é opcional.

**5. Gerar uma receita de aproveitamento total**
```bash
curl -X POST http://localhost:8080/api/receitas/gerar \
  -H "Authorization: Bearer SEU_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"ingredientes":["arroz","frango","casca de abóbora"]}'
```
Resposta (`200`): `{"receita":"..."}`. A resposta da IA pode levar até cerca de 30 segundos.

**6. Cadastrar uma ONG** (o CEP é convertido em coordenadas pela API de CEP)
```bash
curl -X POST http://localhost:8080/api/receptores \
  -H "Content-Type: application/json" \
  -d '{"nome":"Mesa Cheia","email":"mesa@ong.com","senha":"senha12345","cnpj":"12.345.678/0001-90","endereco":"Rua Direita, 120","cep":"01001-000"}'
```
Resposta (`201`): `{"id":2,"nome":"Mesa Cheia","email":"mesa@ong.com"}`. O CEP aceita com ou sem traço. Se o CEP não existir, a resposta é `404`; se a API de CEP estiver fora do ar, é `503`.

**7. Buscar ONGs próximas** (precisa do token)
```bash
curl "http://localhost:8080/api/receptores/proximos?cep=01001-000&raioKm=10" \
  -H "Authorization: Bearer SEU_TOKEN"
```
Resposta (`200`), da mais perto para a mais longe:
```json
[
  {"id":2,"nome":"Mesa Cheia","endereco":"Rua Direita, 120","cep":"01001000","distanciaKm":0.0},
  {"id":3,"nome":"Cozinha Solidária","endereco":"Av. Paulista, 1000","cep":"01310100","distanciaKm":2.52}
]
```
O `raioKm` é opcional (padrão: 10) e vai de mais que 0 até 100. A distância é em linha reta entre os CEPs, não a distância percorrida. ONGs cadastradas sem coordenadas não aparecem na busca.

### Respostas de erro
Todo erro volta em JSON, no mesmo formato:
```json
{
  "timestamp": "2026-10-08T22:35:28.68",
  "status": 422,
  "erro": "Regra de negócio violada",
  "mensagem": "Já existe um usuário com este e-mail.",
  "caminho": "/api/doadores"
}
```
Nos erros de validação, o objeto também traz `"campos"`, com a mensagem de cada campo inválido.

| Código | Quando acontece |
|---|---|
| `400` | Campos inválidos ou ausentes, JSON malformado ou corpo ausente, parâmetro com tipo errado, doação sem itens, quantidade menor ou igual a zero |
| `401` | Sem token, token inválido ou expirado, e-mail ou senha incorretos no login |
| `403` | Usuário logado sem permissão: por exemplo, um receptor tentando registrar doação, ou um doador tentando doar em nome de outro |
| `404` | Doador, ingrediente ou receptor informado não existe, CEP não encontrado, ou o endereço não existe |
| `405` | Método HTTP não aceito naquele endereço |
| `422` | Regra de negócio violada: e-mail já cadastrado, ingrediente repetido na doação |
| `500` | Erro inesperado. A resposta traz uma mensagem genérica e o detalhe fica só no log do servidor |
| `503` | A IA não está configurada, falhou ou está sobrecarregada (em caso de sobrecarga, `503` ou `429` do Google, o sistema tenta até 3 vezes antes de desistir), ou a API de CEP está fora do ar |

> **Segurança:** em qualquer ambiente real, defina `JWT_SECRET` com um valor longo e secreto e use HTTPS, porque o token viaja em cada requisição. Ainda não há limite de tentativas de login.

## Contribuição

Contribuições são bem-vindas! Para manter o projeto organizado:

1. **Crie uma branch** a partir da `main`, com um nome que descreva o trabalho. Exemplos: `feature/cadastro-receptor`, `fix/validacao-doacao`, `docs/atualiza-readme`.
2. **Faça commits pequenos e claros**, com o prefixo do tipo de mudança: `feat:`, `fix:`, `docs:`, `test:`, `refactor:` ou `chore:`.
3. **Rode os testes** antes de enviar: `mvn clean test`. Eles precisam passar.
4. **Não versione arquivos gerados nem segredos**: `target/`, `.idea/`, chaves de API e senhas ficam de fora (o `.gitignore` já cobre os principais). Use variáveis de ambiente.
5. **Abra um Pull Request** para a `main`, descrevendo o que mudou e como foi testado. Sempre que existir uma issue relacionada, cite-a (por exemplo, `Closes #28`).
6. Aguarde a revisão de pelo menos uma pessoa do grupo antes do merge.

## Segurança

### CORS (Cross-Origin Resource Sharing)

Para permitir a comunicação segura entre o front-end e a API, as seguintes origens estão liberadas:

* `http://localhost:5173` (Vite)
* `http://127.0.0.1:5173` (Vite)
* `http://localhost:3000` (React)

**Métodos permitidos:** `GET`, `POST`, `PUT`, `DELETE`, `OPTIONS`.
**Cabeçalhos permitidos:** `Authorization`.

A configuração de CORS é integrada ao Spring Security (junto com a autenticação JWT), garantindo que as requisições `OPTIONS` (preflight) não sejam bloqueadas, permitindo o correto funcionamento das chamadas do front-end.
