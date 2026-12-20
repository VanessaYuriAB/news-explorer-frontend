<a id="top"></a>

# 🗞️ News Explorer — Frontend | Apresentação do projeto

**Frontend**

[![React](https://img.shields.io/badge/React-19.2.0-blue?style=flat&logo=react&logoColor=blue)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7.1.12-646CFF?style=flat&logo=vite&logoColor=989CFF)](https://vitejs.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat&logo=javascript&logoColor=yellow)](https://developer.mozilla.org/docs/Web/JavaScript)

**Qualidade de código**

[![ESLint](https://img.shields.io/badge/ESLint-Airbnb%20base-darkblue?logo=eslint&logoColor=darkblue)](https://www.npmjs.com/package/eslint-config-airbnb)
[![Prettier](https://img.shields.io/badge/Prettier-Code_Formatter-red?style=flat&logo=prettier&logoColor=black)](https://prettier.io/)
[![EditorConfig](https://img.shields.io/badge/EditorConfig-config-orange?logo=editorconfig&logoColor=white)](https://editorconfig.org/)
[![Husky](https://img.shields.io/badge/Husky-Git_Hooks-pink?logo=git)](https://typicode.github.io/husky/)
[![Lint-Staged](https://img.shields.io/badge/Lint_Staged-Precommit-green?logo=git)](https://github.com/okonet/lint-staged)

**Infraestrutura**

[![Deploy na Vercel](https://img.shields.io/badge/Vercel-Deploy-black?logo=vercel&logoColor=black)](https://vercel.com)

[Voltar ao topo 🔝](#top)

---

## Índice

1. [Descrição e contexto 📘](#-1-descrição-e-contexto)
2. [Principais funcionalidades ✨](#-2-principais-funcionalidades)
3. [Deploy atual 🌐](#-3-deploy-atual)
4. [Demonstração 🎥](#-4-demonstração)
5. [Capturas de tela 📸](#-5-capturas-de-tela)
6. [Tecnologias 🧱](#-6-tecnologias)
7. [Arquitetura resumida 📂](#-7-arquitetura-resumida)
8. [Execução local ▶️](#-8-execução-local)
9. [Principais conceitos aplicados 🧠](#-9-principais-conceitos-aplicados)
10. [Evolução da infraestrutura 🚀](#-10-evolução-da-infraestrutura)
11. [Documentação técnica 📚](#-11-documentação-técnica)
12. [Possíveis melhorias ](#-12-possíveis-melhorias)
13. [Autora 👩‍💻](#-13-autora)

---

<a id="-1-descrição-e-contexto"></a>

## 📘 1. Descrição e contexto

Aplicação **frontend** do projeto **News Explorer**, uma plataforma full stack
para pesquisa e salvamento de notícias, com autenticação JWT e arquitetura
desacoplada.

Foi desenvolvido como projeto final do bootcamp de Desenvolvimento Web Full
Stack da TripleTen, em fases incrementais que contemplaram a construção da
interface React, a implementação da API REST e a integração entre frontend e
backend.

Este repositório contém a interface web, desenvolvida com foco em gerenciamento
previsível de estado com uso de dados derivados, boas práticas de React e
experiência do usuário.

[Voltar ao topo 🔝](#top)

---

<a id="-2-principais-funcionalidades"></a>

## ✨ 2. Principais funcionalidades

- Cadastro e login de usuários
- Autenticação JWT
- Pesquisa de notícias por palavras-chave
- Salvamento e remoção de artigos
- Página protegida de notícias salvas
- Persistência de sessão
- Validação instantânea de formulários
- Feedback visual para carregamento e erros
- Interface responsiva

[Voltar ao topo 🔝](#top)

---

<a id="-3-deploy-atual"></a>

## 🌐 3. Deploy atual

- Aplicação na Vercel: https://news-explorer-full.vercel.app

- API do News Explorer (backend): https://api.newsexplorer.sevencomets.com
- Repositório do servidor:
  https://github.com/VanessaYuriAB/news-explorer-backend

[Voltar ao topo 🔝](#top)

---

<a id="-4-demonstração"></a>

## 🎥 4. Demonstração

Vídeo no Loom:
[clique aqui](https://www.loom.com/share/35eb573676a84098822b770295206871)

[Voltar ao topo 🔝](#top)

---

<a id="-5-capturas-de-tela"></a>

## 📸 5. Capturas de tela

### Pesquisa de notícias

#### Tela inicial

![Início Deslogado](./screenshots/01inicio-deslogado.png)

_Campo de busca, header, layout limpo. "Porta de entrada" do app._

[Voltar ao topo 🔝](#top)

#### Resultado de pesquisa

![Searched News](./screenshots/02searched-news.png)

_Cards organizados em 3 colunas, botão “Mostrar mais”, imagens, títulos e
fontes. O funcionamento principal do projeto._

[Voltar ao topo 🔝](#top)

#### Nenhum artigo encontrado

![Tela do Nothing Found](./screenshots/04nothing-found.png)

_Estado vazio._

[Voltar ao topo 🔝](#top)

### Autenticação

#### Cadastro e login

![Signup](./screenshots/09A-signup-ok.png)

![Signin](./screenshots/09B-signin-ok.png)

_Popups preenchidos, no estado 'ok', sem erros de validação e botão ativo._

[Voltar ao topo 🔝](#top)

#### Validação de formulários

![Signup - Validação](./screenshots/10A-signup-msg-validation.png)

![Signin - Validação](./screenshots/10B-signin-msg-validation.png)

_Popups com mensagens de erros de validação de cada campo._

[Voltar ao topo 🔝](#top)

### Artigos salvos

#### Artigos salvos

![Saved News](./screenshots/12saved-news.png)

_Estado logado, ícones de lixeira, lista de artigos salvos, header especial de
“Artigos Salvos”. O CRUD (parcial)._

[Voltar ao topo 🔝](#top)

#### Lista de artigos salvos vazia

![Saved News - Vazia](./screenshots/13saved-news-vazia.png)

_Mensagem ao usuário, informando que não há artigos salvos._

[Voltar ao topo 🔝](#top)

---

<a id="-6-tecnologias"></a>

## 🧱 6. Tecnologias

- **Frontend**: React, Vite, JavaScript, CSS
- **Estado**: Context API, Hooks personalizados
- **Autenticação**: JWT, rotas protegidas
- **Comunicação**: Fetch API, API REST
- **Backend integrado**: Node.js, Express, MongoDB
- **Qualidade**: ESLint, Prettier, Husky
- **Deploy atual**: Vercel, Render, MongoDB Atlas
- **Deploy original**: Vercel, GCP, MongoDB Atlas

[Voltar ao topo 🔝](#top)

---

<a id="-7-arquitetura-resumida"></a>

## 📂 7. Arquitetura resumida

```text
news-explorer-frontend/
├── src/
│   ├── assets/
│   ├── components/
│   ├── contexts/
│   ├── hooks/
│   └── utils/
├── vendor/
├── README.md
└── README.technical.md
```

[Voltar ao topo 🔝](#top)

---

<a id="-8-execução-local"></a>

## ▶️ 8. Execução local

### 1️⃣ Clone e acesse o repositório:

```bash
git clone git@github.com:VanessaYuriAB/news-explorer-frontend.git
cd news-explorer-frontend
```

### 2️⃣ Instale as dependências:

```bash
npm install
```

### 3️⃣ Crie o arquivo `.env.development` na raiz do projeto, com as variáveis da News Api:

- URL base:

  ```env
  # endpoint base da News API

  VITE_BASE_NEWS_API_URL=https://api.exemplo.com
  ```

- Chave de acesso:

  ```env
  VITE_NEWS_API_KEY=sua-chave-aqui
  ```

📌 Essas variáveis são utilizadas apenas em ambiente de desenvolvimento. Em
_produção_, a aplicação utiliza o _proxy_ fornecido pela _TripleTen_. O proxy
fornecido resolve _CORS_, mas não elimina a _exposição da API key no frontend_.

📌 Como melhoria futura, a integração com a NewsAPI poderá ser transferida para
o backend, mantendo a chave de acesso exclusivamente nas variáveis de ambiente
do servidor.

### 4️⃣ Execute o projeto em modo de desenvolvimento:

```bash
npm run dev
```

📌 O frontend funciona sem o backend ativo, porém:

- Salvamento e autenticação dependem da API
- O fallback com `localStorage` é usado apenas para a pesquisa de artigos

[Voltar ao topo 🔝](#top)

---

<a id="-9-principais-conceitos-aplicados"></a>

## 🧠 9. Principais conceitos aplicados

- Gerenciamento global de estado com **Context API + Providers especializados**
- Separação clara entre **Auth** (autenticação), **User** (dados do usuário) e
  **News** (artigos de notícia)
- Otimização da associação entre artigos pesquisados e salvos utilizando
  `Set.has()`
- **Estado derivado** com `useMemo`, evitando sincronização por `useEffect`
- Autenticação baseada em **JWT com validação no backend**
- Proteção de rotas com **HOC** (`ProtectedRoute`)
- Validação instantânea de formulários
- Tratamento centralizado de erros da API
- Integração com `API REST`, em deploy independente (frontend ↔ backend
  desacoplados)

[Voltar ao topo 🔝](#top)

---

<a id="-10-evolução-da-infraestrutura"></a>

## 🚀 10. Evolução da infraestrutura

O News Explorer foi inicialmente desenvolvido com frontend hospedado na Vercel e
backend executado em uma VM Linux na Google Cloud.

Posteriormente, o backend foi migrado para a Render, mantendo o MongoDB Atlas
como banco de dados e preservando o domínio personalizado da API.

A migração eliminou a necessidade de administrar diretamente a VM Linux,
simplificou a manutenção da infraestrutura e reduziu os custos de hospedagem,
preservando o endereço público da API utilizado pelo frontend.

Mais detalhes sobre a migração disponíveis no
[README técnico](https://github.com/VanessaYuriAB/news-explorer-frontend/blob/main/README.technical.md).

[Voltar ao topo 🔝](#top)

---

<a id="-11-documentação-técnica"></a>

## 📚 11. Documentação técnica

O projeto contém um **README técnico** que contempla detalhes aprofundados.

➡️ Consulte a
[documentação aqui](https://github.com/VanessaYuriAB/news-explorer-frontend/blob/main/README.technical.md).

[Voltar ao topo 🔝](#top)

---

<a id="-12-possíveis-melhorias"></a>

## 📈 12. Possíveis melhorias

- Refatoração e reutilização de componentes do Header
- Otimização da identificação de artigos salvos
- Melhorias de acessibilidade em tooltips
- Integração da NewsAPI diretamente pelo backend
- Testes unitários para hooks personalizados
- Avaliação de carregamento progressivo com React Suspense

[Voltar ao topo 🔝](#top)

---

<a id="-13-autora"></a>

## 👩‍💻 13. Autora

Desenvolvido com `React`, dedicação e muitos estudos por **Vanessa Yuri A.
Brito**.

Explorando o universo do `front‑end` um componente por vez. Aplicando boas
práticas, arquitetura, integração com `backend` e autorização segura baseada em
`JWT`.

[Voltar ao topo 🔝](#top)
