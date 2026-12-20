<a id="top"></a>

# 🅽 News Explorer — Frontend | Documentação técnica

Aplicação para pesquisa e salvamento de notícias, com autenticação JWT,
arquitetura desacoplada e foco em boas práticas de React e UX.

🔗 Aplicação **full‑stack** online: https://news-explorer-full.vercel.app

---

## 📑 Índice

1. [Visão Geral 📘](#-1-visão-geral)
2. [Funcionalidades Implementadas 🚀](#-2-funcionalidades-implementadas)
3. [Decisões Técnicas Relevantes ⚖️](#-3-decisões-técnicas-relevantes)
4. [Autorização e Autenticação 🔐](#-4-autorização-e-autenticação)
5. [Gerenciamento de Estado Global 🧠](#-5-gerenciamento-de-estado-global)
6. [Proteção de Rota 🛡️](#-6-proteção-de-rota)
7. [Validação de Formulários ✅](#-7-validação-de-formulários)
8. [Tratamento de Erros ⚠️](#-8-tratamento-de-erros)
9. [Estrutura do Projeto 🗃️](#-9-estrutura-do-projeto)
10. [Migração de Infraestrutura: Google Cloud VM → Render ☁️](#-10-migração-de-infraestrutura:-Google-Cloud-VM-→-Render)
11. [Capturas Técnicas e Estados da Aplicação 📸](#-11-capturas-técnicas)
12. [Fases do Desenvolvimento 🧩](#-12-fases-do-desenvolvimento)
13. [Principais Aprendizados Técnicos 📚](#-13-principais-aprendizados-técnicos)
14. [Melhorias 📈](#-14-melhorias)
15. [Autora 👩‍💻](#-15-autora)

---

<a id="-1-visão-geral"></a>

## 📘 1. Visão Geral

O **News Explorer** é uma aplicação web full‑stack que permite aos usuários:

- Pesquisar notícias a partir de palavras‑chave (API de terceiros:
  https://newsapi.org)
- Criar conta e autenticar‑se
- Salvar e remover artigos associados ao seu perfil
- Acessar uma área protegida com artigos salvos

O projeto foi desenvolvido em **fases incrementais**, seguindo os critérios
técnicos e de qualidade exigidos pelo bootcamp da **TripleTen**.

📌 A busca de notícias, **em produção**, utiliza o **proxy** fornecido pela
escola para evitar problemas de CORS em navegadores - _comportamento validado em
Chrome, Edge e Firefox (via BrowserStack)_. Em produção real, essa integração
seria feita pelo backend da aplicação.

[Voltar ao topo 🔝](#top)

---

<a id="-2-funcionalidades-implementadas"></a>

## 🚀 2. Funcionalidades Implementadas

- Cadastro de usuário (`/signup`)
- Login (`/signin`)
- Persistência do token **JWT** no `localStorage`, com validação pelo backend
- Busca de notícias via **API externa**
- Salvamento e remoção de artigos
- Formatação de datas com hook reutilizável (`useFormattedDateBR`), aplicado aos
  cards de artigos
- Página de artigos salvos protegida
- Classificação de palavras pesquisadas em ordem descendente por popularidade
- Cabeçalho com estados **autorizado / não autorizado**
- Persistência de sessão após refresh
- Redirecionamento automático para usuários não autorizados e para rotas
  inexistentes
- Validação instantânea de formulários
- Tratamento de erros

### 📌 Hook `useFormattedDateBR`

O hook utilitário para formatação de datas é utilizado para formatar a data de
publicação dos artigos conforme o padrão visual do projeto, definido no Figma,
usando `Intl.DateTimeFormat` com locale `pt-BR`.

Utiliza `useMemo` para evitar processamento desnecessário durante a renderização
de múltiplos cards.

[Voltar ao topo 🔝](#top)

---

<a id="-3-decisões-técnicas-relevantes"></a>

## ⚖️ 3. Decisões Técnicas Relevantes

- Uso de _estado derivado_ com `useMemo`, evitando `useEffect` para
  sincronização de listas
- Separação entre _Auth_ e _User_ para reduzir re-renderizações globais
- _Centralização de lógica de domínio_ em hooks reutilizáveis
- Uso de `Set.has()` para otimizar merge de artigos (`lookup O(1)`)

### Política de Segurança de Conteúdo (CSP)

A aplicação utiliza `Content Security Policy (CSP)` para restringir as origens
de recursos carregados pelo navegador e contribuir para a proteção contra
ataques como `Cross-Site Scripting (XSS)`.

Durante o desenvolvimento, a CSP foi configurada por meio de uma meta tag no
`index.html`.

Na infraestrutura atual, a política é aplicada em duas camadas:

- **Frontend (Vercel)**: configuração dos cabeçalhos HTTP de segurança no
  `vercel.json`, estabelecendo as origens permitidas para o carregamento de
  recursos e a comunicação com serviços externos.
- **Backend (Render)**: configuração da CSP por meio do middleware Helmet,
  aplicada às respostas HTTP da API.

Essa separação permite definir políticas de segurança adequadas às
responsabilidades de cada serviço, mantendo a arquitetura desacoplada.

[Voltar ao topo 🔝](#top)

---

<a id="-4-autorização-e-autenticação"></a>

## 🔐 4. Autorização e Autenticação

A autenticação é baseada em _JWT_ e centralizada no _AuthProvider_, consumido
via hook `useAuth()`.

### Fluxo geral

- O _token JWT_ é persistido no _localStorage_ para manter sessão após refresh.
- No carregamento inicial, a aplicação executa um _bootstrap de autenticação_:
  - lê o token do storage
  - valida o token no backend
  - define `loggedIn` e controla o estado `checkingAuth`

### Responsabilidades separadas

- **AuthProvider**:
  - controla `loggedIn`, `tokenJwt`, `checkingAuth`, `login/logout/register`
  - executa a validação do token com o hook `useAuthBootstrap`
  - realiza `logout` automaticamente quando recebe _401 (Unauthorized)_

- **UserProvider** (ver _seção 5_):
  - busca e armazena os dados do usuário (nome/email)
  - controla `checkingUser`
  - trata erros de API exibindo feedback ao usuário

📌 O frontend _não confia apenas no armazenamento local_, o token é validado via
_requisição ao backend_.

📌 O token mantido em estado React (`state`) é a _fonte da verdade_ durante a
sessão, `localStorage` é usado apenas para _hidratação inicial_.

[Voltar ao topo 🔝](#top)

---

<a id="-5-gerenciamento-de-estado-global"></a>

## 🧠 5. Gerenciamento de Estado Global

A aplicação utiliza `Context API + Providers` do `React` com hooks de consumo
para gerenciar estados globais e organizar responsabilidades, evitando _prop
drilling_ e re-renderizações desnecessárias.

Os contextos são criados com `createContext` e encapsulados em seus respectivos
`Providers`. Estados e ações são consumidos exclusivamente por hooks dedicados,
evitando `imports` diretos de `context` e padronizando o uso nos componentes.

### Providers / Contextos

- **AuthProvider** + `useAuth()`
  - Estados: `loggedIn`, `tokenJwt`, `checkingAuth`
  - Ações: `handleLogin`, `handleLogout`, `handleRegistration`
  - Valida token no hook `useAuthBootstrap` e faz _logout automático em 401_

- **UserProvider** + `useUser()`
  - Estados: `currentUser`, `savedUserNews`, `checkingUser`
  - Responsável por:
    - buscar e armazenar dados do usuário logado (nome/email), aplicando o
      efeito de montagem no hook `useUserData`
    - resetar dados do usuário ao deslogar, com o hook `useResetUserData`
  - O efeito de montagem/refresh trata erros de API e expõe feedback via UI
    (tooltips)

- **NewsProvider** + `useNews()`
  - Estado e ações relacionados às notícias pesquisadas/salvas:
    `isSearchLoading`, `searchedNews`, `handleGetNews`, `handleSaveCard`,
    `handleUnsaveCard`
  - Centraliza lógica de persistência em `useSearchedNewsStorage` e _cálculo de
    derivado_ (merge de artigos salvos) em `useMergeSavedFlag`

    #### 📌 Estado e _derivados_ de notícias

    A lógica de notícias foi centralizada em `NewsProvider` e dividida em hooks
    menores:
    - `useSearchedNewsStorage`: isola a persistência/recuperação de resultados
      de busca (_fallback com storage_)

    - `useMergeSavedFlag`:
      - gera estados _derivados_:
        - `mergedArticles`
        - `derivedSearchedNews`
      - calcula o _merge_ usando _lookup_ eficiente com `Set.has()`
      - evita o uso de `useEffect` para “sincronizar” arrays

    Essa abordagem reduz complexidade e efeitos colaterais, tornando a UI mais
    previsível, já que os dados consumidos pelos componentes passam a ser
    derivados diretamente da fonte de verdade (estado).

- **PopupsProvider** + `usePopups()`
  - Estado global (`popup`) e handlers para abertura/fechamento de popups
  - Também armazena `showApiError`, função que chama o hook `useApiError` para
    renderização do popup de mensagens de erros da Api do servidor

    #### 📌 Outros popups são gerenciados pelo hook `useOpenedPopups`

    Hook auxiliar de UI global responsável por centralizar a lógica de abertura
    de quase todos os popups da aplicação (signin, signup e tooltips). É
    chamado, separadamente, dentro de cada componente, não em `PopupsProvider`.

    O hook encapsula a criação dos objetos de configuração de popups (`type`,
    `tooltipType` e `children`) e expõe funções semânticas: `openSignin`,
    `openSignup`, `openSignupTooltip` e `openSearchTooltip`.

### Organização no entrypoint

Os providers foram elevados para o `main.jsx` para que toda a aplicação tenha
acesso consistente aos estados globais e handlers, antes da renderização do
`App`.

Composição dos Providers:

```jsx
<BrowserRouter>
  <PopupsProvider>
    <AuthProvider>
      <UserProvider>
        <NewsProvider>
          <App />
        </NewsProvider>
      </UserProvider>
    </AuthProvider>
  </PopupsProvider>
</BrowserRouter>
```

_A aplicação inicializa os estados globais no `main.jsx`._

### Motivação arquitetural

A separação entre `AuthProvider` e `UserProvider` reduz o acoplamento entre
autenticação e operações de salvamento ou remoção de notícias, evitando
atualizações desnecessárias do contexto de autenticação.

- _Auth não re-renderiza_ quando o usuário salva/remove notícias
- _User_ gerencia apenas dados do usuário e seus estados de carregamento/erro

### Otimização de re-render em Providers

Os objetos de `value` expostos pelos Providers são memoizados com `useMemo`.

A memoização dos valores dos Providers ajuda a evitar atualizações de contexto
provocadas apenas pela criação de novas referências, contribuindo para reduzir
renderizações desnecessárias.

Essa estratégia complementa a separação de responsabilidades entre `Auth`,
`User` e `News`, mantendo o fluxo previsível e performático.

[Voltar ao topo 🔝](#top)

---

<a id="-6-proteção-de-rota"></a>

## 🛡️ 6. Proteção de Rota

- A rota `/saved-news` é protegida via HOC (`ProtectedRoute`)
- Comportamento:
  - Usuário não autorizado é redirecionado para `/`
  - Popup de login é aberto automaticamente
- A rota `/` permanece pública
- Usuários logados podem acessar rotas diretamente via URL

📌 A aplicação condiciona a renderização inicial aguardando `checkingAuth` e
`checkingUser`, evitando redirecionamentos incorretos durante o bootstrap.

[Voltar ao topo 🔝](#top)

---

<a id="-7-validação-de-formulários"></a>

## ✅ 7. Validação de Formulários

Os formulários de **cadastro** e **login** possuem:

- Validação instantânea (`onChange`)
- Campos obrigatórios (`required`)
- Validação via `pattern` + mensagens customizadas (`title`)
- Inputs controlados pelo React (`useState`)
- Validação visual resetada após envio bem-sucedido
- Validação nativa do HTML desativada (`noValidate`)

### 📌 Hook de validação e controle do formulário

Um hook personalizado (`useFormAndValidationWithReset`) centraliza:

- Estado dos campos (`values`)
- Mensagens de erro por campo (`errors`)
- Estado geral de validade (`isFormValid`)
- Reset de valores/erros/validade (`resetForm`)

A validação usa a `Constraint Validation API` (`validationMessage`,
`patternMismatch`) e verifica a validade do formulário com `checkValidity()`.

[Voltar ao topo 🔝](#top)

---

<a id="-8-tratamento-de-erros"></a>

## ⚠️ 8. Tratamento de Erros

- A aplicação separa responsabilidades de erro entre autenticação e dados do
  usuário:
  - **AuthProvider**
    - trata erros de autenticação (token inválido/expirado)
    - ao receber _401_, realiza `handleLogout` e limpa sessão com segurança
      (`useResetUserData`)
  - **UserProvider**
    - trata erros de API relacionados à busca de dados do usuário
      (`currentUser`)
    - exibe feedback ao usuário via tooltips de erro, usando o hook
      `useApiError`
- Todas as requisições utilizam:
  - Função genérica de verificação de resposta
  - `catch()` no final da cadeia de promessas
- **Erros HTTP** e **erros de rede** são tratados separadamente
- Mensagens de erro são exibidas ao usuário via:
  - Mensagem no próprio formulário (_signin_ e _signup_)
  - Popups (tooltips) de feedback
- Handlers **lançam erros** (`throw`) para que o hook de envio possa distinguir:
  - `onSuccess`
  - `onError`

### 📌 Hook `useFormSubmit`

Um hook personalizado de submissão de formulários que centraliza:

- `preventDefault` no submit
- Estados de _loading_
- Fluxo de sucesso/erro via callbacks (`onSuccess`, `onError`)

### 📌 Hook `useApiError`

Um hook personalizado de tratamento de erro que centraliza a exibição de **erros
retornados pela API do backend**, durante:

- Salvamento e remoção de artigos
- Execução do efeito de montagem, em erros HTTP, como `500` e `429`

O hook é envolto por uma função (`showApiError`) que recebe o erro capturado e é
responsável por:

- Definir a mensagem conforme o status HTTP
- Abrir o popup de erro apropriado (`ApiErrorTooltip`)
- Isolar completamente a lógica de UI do bloco `catch`

Permitindo a reutilização da lógica sem acoplamento aos componentes de UI.

[Voltar ao topo 🔝](#top)

---

<a id="-9-estrutura-do-projeto"></a>

## 🗃️ 9. Estrutura do Projeto

```text
├─ src/
│ ├─ assets/
│ ├─ components/
│ │ ├─ About/
│ │ ├─ App/
│ │ ├─ Footer/
│ │ ├─ Header/
│ │ │ └─ componentes/
│ │ │   ├─ ForMobileHeaderAndNav/
│ │ │   └─ Navigation/
│ │ ├─ NewsCardList/
│ │ │ └─ componentes/
│ │ │   └─ NewsCard/
│ │ ├─ NothingFound/
│ │ ├─ Popups/
│ │ │ └─ componentes/
│ │ │   ├─ ApiErrorTooltip/
│ │ │   ├─ SearchTooltip/
│ │ │   ├─ Signin/
│ │ │   ├─ Signup/
│ │ │   └─ SignupTooltip/
│ │ ├─ Preloader/
│ │ ├─ ProtectedRoute/
│ │ ├─ SavedNewsCardList/
│ │ │ └─ componentes/
│ │ │   └─ SavedNewsCard/
│ │ ├─ SavedNewsHeader/
│ │ │ └─ componentes/
│ │ │   ├─ ForMobileSavedNewsHeaderAndNav/
│ │ │   └─ SavedNewsNavigation/
│ │ └─ SearchMain/
│ │   └─ componentes/
│ │     └─ SearchForm/
│ ├─ contexts/
│ │ ├─ AuthContext.js
│ │ ├─ AuthProvider.jsx
│ │ ├─ NewsContext.js
│ │ ├─ NewsProvider.jsx
│ │ ├─ PopupsContext.js
│ │ ├─ PopupsProvider.jsx
│ │ ├─ UserContext.js
│ │ └─ UserProvider.jsx
│ ├─ hooks/
│ │ ├─ useApiError.jsx
│ │ ├─ useAuth.js
│ │ ├─ useAuthBootstrap.js
│ │ ├─ useFormAndValidationWithReset.js
│ │ ├─ useFormattedDateBR.js
│ │ ├─ useFormSubmit.js
│ │ ├─ useMergeSavedFlag.js
│ │ ├─ useNews.js
│ │ ├─ useOpenedPopups.jsx
│ │ ├─ usePopups.js
│ │ ├─ useResetUserData.js
│ │ ├─ useSearchedNewsStorage.js
│ │ ├─ useUser.js
│ │ └─ useUserData.js
│ ├─ utils/
│ │ ├─ authApi.js
│ │ ├─ mainApi.js
│ │ ├─ newsApi.js
│ │ ├─ token.js
│ │ └─ utilsApis.js
│ ├─ index.css
│ └─ main.jsx
├─ vendor/
│ ├─ fonts/
│ ├─ fonts.css
│ └─ normalize.css
├─ .editorconfig
├─ .env
├─ .gitignore
├─ .npmrc
├─ .nvmrc
├─ .prettierignore
├─ .prettierrc
├─ eslint.config.js
├─ index.html
├─ jsconfig.json
├─ package-lock.json
├─ package.json
├─ postcss.config.js
├─ README.md
├─ README.technical.md
├─ vercel.json
└─ vite.config.js
```

[Voltar ao topo 🔝](#top)

---

<a id="-10-migração-de-infraestrutura:-Google-Cloud-VM-→-Render"></a>

## ☁️ 10. Migração de Infraestrutura: Google Cloud VM → Render

Após a conclusão do projeto, a infraestrutura foi revisada com o objetivo de
reduzir custos operacionais e simplificar a manutenção do ambiente.

Inicialmente, o backend era hospedado em uma máquina virtual (VM) no Google
Cloud, configurada manualmente com Node.js, Nginx, SSL e gerenciamento de
processos. Embora a solução funcionasse adequadamente, ela exigia administração
contínua da infraestrutura e gerava custos recorrentes desnecessários para um
projeto de portfólio.

Como evolução da arquitetura, o backend foi migrado para a plataforma Render,
mantendo o MongoDB Atlas como banco de dados e preservando o domínio público da
API.

#### Arquitetura original

- Frontend: Vercel
- Backend: VM Google Cloud
- Proxy reverso: Nginx
- Banco de dados: MongoDB Atlas

#### Arquitetura atual

- Frontend: Vercel
- Backend: Render (Web Service)
- Banco de dados: MongoDB Atlas
- Domínio personalizado: `api.newsexplorer.sevencomets.com`

#### Processo de migração

- Publicação do backend a partir do repositório GitHub
- Configuração das variáveis de ambiente diretamente no Render
- Migração da API para execução em porta dinâmica utilizando `process.env.PORT`
- Configuração do domínio personalizado da API no Render
- Atualização dos registros DNS do subdomínio
- Emissão automática de certificado SSL pela plataforma
- Configuração de acesso do MongoDB Atlas para nova infraestrutura
- Validação da integração com MongoDB Atlas
- Testes de autenticação, persistência de sessão e salvamento de artigos

#### Resultados

- Redução dos custos de hospedagem
- Eliminação da necessidade de administração da VM
- Simplificação do processo de deploy
- Preservação do domínio customizado da API
- Manutenção do mesmo endpoint público da API
- Continuidade total das funcionalidades da aplicação sem impacto para o
  frontend

Essa migração demonstrou, na prática, conhecimentos de deploy, configuração de
DNS, integração entre provedores de nuvem, configuração segura de variáveis de
ambiente, utilização de banco de dados gerenciado e operação de aplicações
desacopladas em produção.

[Voltar ao topo 🔝](#top)

---

<a id="-11-capturas-técnicas"></a>

## 📸 11. Capturas Técnicas e Estados da Aplicação

- 1️⃣ Preloader em Ação

![Tela do Preloader](./screenshots/03preloader.png)

_Atenção ao UX e uso correto de estado de carregamento._

[Voltar ao topo 🔝](#top)

- 2️⃣ Erro na Pesquisa

![Searched News com Msg de Erro na Pesquisa](./screenshots/05searched-news-msg-de-erro.png)

_Tratamento de erro: algo errado durante a solicitação enviada._

[Voltar ao topo 🔝](#top)

- 3️⃣ Tooltip do Botão 'Salvar' (versão deslogada)

![Searched News com Tooltip Login To Save](./screenshots/06searched-news-com-tooltip-login.png)

_O hover com a mensagem “Faça login para salvar artigos”._

[Voltar ao topo 🔝](#top)

- 4️⃣ Tooltip do botão 'Salvar' (versão logada)

![Searched News com Tooltip Save](./screenshots/07searched-news-com-tooltip-salvar.png)

_O hover com a mensagem “Adicionar aos salvos”._

[Voltar ao topo 🔝](#top)

- 5️⃣ Tooltip do botão 'Des-salvar'

![Searched News com Tooltip Remove](./screenshots/08searched-news-com-tooltip-remover.png)

_Ícone no estado 'salvo' + hover com a mensagem “Remover dos salvos”._

[Voltar ao topo 🔝](#top)

- 6️⃣ Popups de Inscrição e Login com Erros no Processamento

![Signup - Erro](./screenshots/11A-signup-msg-de-erro.png)

![Signin - Erro](./screenshots/11B-signin-msg-de-erro.png)

_Popups com mensagens de erros em cada solicitação enviada._

[Voltar ao topo 🔝](#top)

- 7️⃣ Tooltip do botão 'Des-salvar' na Página de Artigos Salvos

![Saved News - Tooltip](./screenshots/14saved-news-tooltip-remove.png)

_Hover com a mensagem “Remover dos salvos”._

[Voltar ao topo 🔝](#top)

---

<a id="-12-fases-do-desenvolvimento"></a>

## 🧩 12. Fases do Desenvolvimento

### ✅ Fase 1 — Marcação, JSX e API de terceiros

- Interface `React`
- Pesquisa de notícias
- Estados de carregamento e erro
- Layout responsivo
- Persistência local (fallback)

### ✅ Fase 2 — Backend

- `API REST` própria
- Modelos e `schemas` no _MongoDB_
- Rotas de usuários e artigos
- Autenticação via `JWT`

### ✅ Fase 3 — Autorização com React

- Integração frontend ↔ backend
- Registro e login
- Proteção de rotas
- Contexto global de usuário
- Persistência e validação do token
- Validação de formulários

### ✅ Fase 4 — Refatoração

- Testes de integração com `Jest` e `Supertest` (no _backend_)
- Divisão de responsabilidades de `App.jsx`
- Implementação de `Providers` em `main.jsx`
- Divisão do efeito de montagem em `useAuthBootstrap` e `useUserData`
- Merge de artigos pesquisados com artigos salvos calculados por _derivado_,
  usando `useMemo()` e _lookup_ com `Set.has()`

[Voltar ao topo 🔝](#top)

---

<a id="-13-principais-aprendizados-técnicos"></a>

## 📚 13. Principais Aprendizados Técnicos

- Importância de _desacoplar_ autenticação de dados do usuário
- Otimização de `.map()` com `Set` ao invés de `.some()`
- Diferença prática entre _estado base_ e _estado derivado_
- Reduzir efeitos colaterais evitando `useEffect` desnecessário
- Valor de _centralizar regras de domínio_ fora dos componentes de UI
- Configuração de DNS, domínio customizado e SSL em ambiente de produção
- Deploy de aplicações desacopladas utilizando Vercel, Render e MongoDB Atlas

[Voltar ao topo 🔝](#top)

---

<a id="-14-melhorias"></a>

## 📈 14. Melhorias

### ✅ Concluídas:

- **Refatoração do fluxo de autenticação e bootstrap**
  - Separação do efeito de montagem em hooks dedicados (bootstrap de
    autenticação e carregamento de dados do usuário)
  - Introdução de estados explícitos de verificação (`checkingAuth` e
    `checkingUser`) para evitar renderizações e redirecionamentos prematuros

  [Voltar ao topo 🔝](#top)

- **Criação e reorganização de Providers globais**
  - Implementação de `AuthProvider`, `UserProvider`, `NewsProvider` e
    `PopupsProvider`
  - Consumo padronizado via hooks (`useAuth`, `useUser`, `useNews`, `usePopups`)
  - Elevação dos providers essenciais para o `main.jsx`, garantindo
    inicialização consistente da aplicação

  [Voltar ao topo 🔝](#top)

- **Desacoplamento entre autenticação e dados do usuário**
  - Remoção do `CurrentUserContext`
  - Separação clara de responsabilidades:
    - `Auth`: validação de token, controle de sessão e logout automático em 401
    - `User`: busca e armazenamento de dados do usuário, com tratamento de erro
      isolado
  - Redução de re-renderizações desnecessárias ao salvar/remover notícias

  [Voltar ao topo 🔝](#top)

- **Centralização do estado de notícias**
  - Criação do `NewsContext` para unificar regras de busca, salvamento e estados
    derivados
  - Extração da persistência de resultados de busca para o hook
    `useSearchedNewsStorage`

  [Voltar ao topo 🔝](#top)

- **Substituição de efeitos por estado derivado**
  - Extração da lógica de merge para `useMergeSavedFlag`
  - Geração de dados derivados (`mergedArticles`, `derivedSearchedNews`) sem uso
    de `useEffect`
  - Código mais declarativo, previsível e fácil de manter

  [Voltar ao topo 🔝](#top)

- **Otimização de re-render nos Providers**
  - Memoização dos objetos `value` dos Providers com `useMemo`
  - Garantia de que consumidores dos contextos re-renderizam apenas quando
    estados relevantes mudam

  [Voltar ao topo 🔝](#top)

- **Otimização do merge de artigos**
  - Substituição de iteração com `Array.some()` por lookup com `Set.has()`
  - Redução de complexidade do merge para `O(n + m)`

  [Voltar ao topo 🔝](#top)

### 🔜 Possíveis:

#### Arquitetura e estado

- ##### Aplicar `useReducer` no lugar de alguns `useState`

  Quando `Auth` cresce, `useReducer` fica mais previsível: LOGIN_SUCCESS,
  LOGOUT, BOOTSTRAP_DONE, USER_LOADED, AUTH_ERROR

  [Voltar ao topo 🔝](#top)

- ##### Unificar estados em um status

  Para reduzir estados paralelos, exemplo:

  ```JavaScript
  status: 'checking' | 'authenticated' | 'unauthenticated'
  user: null | { email, name }
  token: null | string
  ```

  [Voltar ao topo 🔝](#top)

#### Componentização

- ##### Ajuste no posicionamento do Header

  Revisar o comportamento atual para evitar deslocamento artificial do conteúdo.
  A ideia é reposicionar apenas o Header e eliminar espaçamentos compensatórios
  (como `height: 100vh` usado apenas para empurrar elementos).

  [Voltar ao topo 🔝](#top)

- ##### Refatoração da estrutura do cabeçalho (Header)

  Atualmente, o projeto utiliza diferentes componentes para representar o
  cabeçalho da aplicação, considerando variações de estado (usuário logado e
  deslogado), de rota (página principal e página de artigos salvos) e de
  responsividade (desktop e dispositivos móveis).

  A refatoração visa tornar o código mais modular e sustentável, facilitando
  futuras alterações de layout, estilo ou regras de navegação:
  - Reduzir duplicação de código por meio da extração de componentes menores e
    reutilizáveis (ex.: logo e menu, navegação, botões de autenticação)
  - Centralizar regras comuns de renderização, como links de navegação e estado
    de autenticação do usuário;
  - Preservar o padrão do projeto de um arquivo `.css` para cada componente
    `.jsx`, mantendo a organização e a separação de responsabilidades
  - Melhorar a legibilidade e a manutenibilidade do código sem alterar o
    comportamento visual ou funcional da interface.

  [Voltar ao topo 🔝](#top)

- ##### Unificação de componentes duplicados

  Refatorar componentes que possuem lógica ou estrutura muito semelhante,
  consolidando-os em versões reutilizáveis posicionadas um nível acima na
  arquitetura. Reduz redundância, facilita manutenção e deixa o código mais
  limpo.

  [Voltar ao topo 🔝](#top)

#### Performance

- ##### Passar para cada card o `savedId` (ou `isSaved` + `savedId`) pronto

  Dentro do `NewsCard`, é aplicado o método `.find()` na lista de salvos para
  achar o `_id` baseado em `url`; esse `.find()` dentro de cada card pode ficar
  custoso e mistura responsabilidade. Exemplo:

  No `NewsProvider` (ou no `NewsCardList`):

  Crie um mapa por URL:

  ```JavaScript
  const savedByLink = useMemo(() => {
    const map = new Map();
    savedUserNews.userArticles.forEach(a => map.set(a.link, a._id));
    return map;
  }, [savedUserNews.userArticles]);
  ```

  No `.map()`:

  ```JSX
  const savedId = savedByLink.get(searchedNewsCard.url);

  <NewsCard
    key={searchedNewsCard.url}
    searchedNewsCard={searchedNewsCard}
    savedId={savedId}
    onSave={handleSaveCard}
    onUnsave={handleUnsaveCard}/>
  ```

  E no `NewsCard`, o clique vira:

  ```JavaScript
  if (!isSaved) onSave(searchedNewsCard);
  else if (savedId) onUnsave(savedId);
  ```

  Resultado:
  - `NewsCard` não precisa conhecer `savedUserNews` inteiro
  - Remove `.find()` de dentro do card
  - Menos props “gordas”
  - Menos chance de inconsistência

  [Voltar ao topo 🔝](#top)

- ##### Refatoração da lógica de classificação e exibição de palavras-chave

  A ideia é centralizar a lógica em um trecho mais declarativo e legível,
  tornando o código mais expressivo, reutilizável e fácil de manter, além de
  facilitar ajustes futuros na regra de exibição sem impactar outros pontos da
  aplicação. Ex:

  ```js
  const entries = Object.entries(count).sort(
    (a, b) => b[1] - a[1] || a[0].localeCompare(b[0]),
  );

  const [first, second, third, ...others] = entries.map((e) => e[0]);

  const text =
    entries.length <= 1
      ? first
      : entries.length === 2
        ? `${first} e ${second}`
        : entries.length === 3
          ? `${first}, ${second} e ${third}`
          : `${first}, ${second} e mais ${entries.length - 2}`;
  ```

  [Voltar ao topo 🔝](#top)

#### Segurança

- ##### Mover a integração com a NewsAPI para o backend

  Evitando a exposição da API key no frontend. Atualmente, a chave é enviada via
  query param (`apiKey`) porque o proxy do bootcamp estava gerando erro ao
  encaminhar via header customizado (`x-api-key`).

  [Voltar ao topo 🔝](#top)

#### Qualidade

- ##### Introdução de testes unitários para hooks de domínio

  Com a extração de grande parte da lógica para hooks puros (`useAuth`,
  `useUser`, `useNews`, hooks de merge e storage), o projeto fica bem
  posicionado para introduzir testes unitários focados em lógica de domínio, sem
  dependência direta de UI. Foco inicial:
  - Hooks de estado derivado (`useMergeSavedFlag`)
  - Hooks de persistência (`useSearchedNewsStorage`)
  - Hooks de bootstrap (autenticação e dados do usuário)

  Isso aumentaria a confiabilidade do código e permitiria refatorações futuras
  com maior segurança.

  [Voltar ao topo 🔝](#top)

#### UX e acessibilidade

- ##### Melhoria de acessibilidade no Tooltip

  Os tooltips exibidos ao passar o mouse sobre o botão de salvar funciona via
  CSS. Substituir por um elemento real (como `<span>` ou `<div>`) com
  `role="tooltip"` para maior acessibilidade e compatibilidade com leitores de
  tela.

  [Voltar ao topo 🔝](#top)

- ##### React Suspense e carregamento progressivo da aplicação

  Atualmente, o App condiciona a renderização aguardando `checkingAuth` e
  `checkingUser`, garantindo previsibilidade no bootstrap. Como evolução, é
  possível explorar `React Suspense` para tratar estados de carregamento de
  forma declarativa, especialmente para:
  - Dados do usuário
  - Conteúdos protegidos
  - Listas de notícias dependentes de autenticação

  A adoção de `Suspense` permitiria:
  - Código mais expressivo
  - Redução de estados manuais de loading
  - Melhor experiência de carregamento progressivo

  [Voltar ao topo 🔝](#top)

---

<a id="-15-autora"></a>

## 👩‍💻 15. Autora

Desenvolvido com `React`, dedicação e muitos estudos por **Vanessa Yuri A.
Brito**.

Explorando o universo do `front‑end` um componente por vez. Aplicando boas
práticas, arquitetura, integração com `backend` e autorização segura baseada em
`JWT`.

[Voltar ao topo 🔝](#top)
