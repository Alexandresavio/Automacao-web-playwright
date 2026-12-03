# 🎭 Automação Web com Playwright — Do Agile ao CI/CD

![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Allure](https://img.shields.io/badge/Allure_Report-FF6C37?style=for-the-badge)

<!--
  Badge do pipeline: descomente a linha abaixo depois de trocar USUARIO/REPOSITORIO
  pelo caminho real do seu repositório e de criar o workflow .github/workflows/playwright.yml

[![Playwright Tests](https://github.com/USUARIO/REPOSITORIO/actions/workflows/playwright.yml/badge.svg)](https://github.com/USUARIO/REPOSITORIO/actions/workflows/playwright.yml)
-->

Repositório do projeto prático da formação **[Automação Web com Playwright](https://gotasdetecnologia.com.br/cursos/playwright-web/)**, da **Gotas de Tecnologia**, com o instrutor **Everton Ulisses**.

A formação leva do zero técnico até uma suíte de testes E2E rodando em pipeline no GitHub Actions, com projeto real, stack moderna e resultado pronto para portfólio.

| 📚 Aulas | ⏱️ Conteúdo | 🧩 Módulos |
|:---:|:---:|:---:|
| 94 | 15 horas | 9 |

---

## 📑 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Para quem é](#-para-quem-é)
- [Stack](#️-stack)
- [Estrutura do projeto](#-estrutura-do-projeto)
- [Nivelamento: JavaScript para QA](#-nivelamento-javascript-para-qa)
- [Como executar](#-como-executar)
- [Relatórios e evidências](#-relatórios-e-evidências)
- [CI/CD](#-cicd)
- [Conteúdo da formação](#-conteúdo-da-formação)
- [Boas práticas adotadas](#-boas-práticas-adotadas)
- [Links](#-links)

---

## 🎯 Sobre o projeto

A aplicação testada é o **[App Northwind](https://app-northwind.vercel.app)**, um sistema de gestão de produtos hospedado na Vercel. Ele tem as funcionalidades que aparecem em projetos reais:

- 🔐 Autenticação
- 📦 CRUD completo de produtos (cadastro, edição, visualização e exclusão)
- 🔎 Busca dinâmica e filtros
- 📄 Paginação
- 🪟 Modais de confirmação

**Entregas ao final da formação:**

- ✅ Repositório no GitHub com Page Objects, fixtures e README
- ✅ Pipeline no GitHub Actions com badge de status
- ✅ Relatório Allure com evidências de execução

---

## 👥 Para quem é

- QAs manuais em transição para automação
- Iniciantes sem base técnica (o curso começa do zero)
- Desenvolvedores que querem entender QA
- QAs que buscam a carreira de **SDET**

---

## 🛠️ Stack

| Categoria | Ferramentas |
|---|---|
| Linguagem | JavaScript |
| Ambiente | Node.js, VS Code |
| Framework de testes | Playwright (Codegen, Inspector, Trace Viewer, UI Mode) |
| Massa de dados | Faker.js, JSON, CSV |
| Configuração | dotenv (`.env`) |
| Padrões | Page Object Model, fixtures, Data-Driven Testing |
| Relatórios | Playwright HTML Report, Allure Report |
| Versionamento | Git, GitHub |
| Gestão ágil | Azure DevOps, Figma |
| CI/CD | GitHub Actions |
| IA | GitHub Copilot, ChatGPT |

---

## 📁 Estrutura do projeto

O repositório tem duas frentes de estudo, cada uma na sua pasta:

```
Automacao-Web-com-Playwright/
├── app-northwind/              # Projeto de automação com Playwright (App Northwind)
├── js-para-qa/                 # Nivelamento de JavaScript para QA (Módulo 02)
└── README.md
```

| Pasta | Conteúdo |
|---|---|
| [`app-northwind/`](./app-northwind) | Suíte de testes E2E do App Northwind: Page Objects, fixtures, massa de dados, relatórios e configuração do Playwright |
| [`js-para-qa/`](./js-para-qa) | Exercícios de JavaScript que dão a base para a automação |

> A organização interna do `app-northwind/` (pastas `tests/`, `pages/`, `fixtures/`, `data/` etc.) vai sendo construída ao longo do Módulo 04.

---

## 🧠 Nivelamento: JavaScript para QA

A pasta `js-para-qa/` reúne os exercícios do **Módulo 02**. Ela nivela a base de JavaScript antes de entrar na automação. Cada arquivo trata de um tema e roda direto no Node.js, sem depender do Playwright.

```
js-para-qa/
├── 01-variaveis.js             # let e const
├── 02-tipos.js                 # string, number, boolean, array
├── 03-operadores.js            # operadores e lógica condicional
├── 04-arrays.js                # arrays e índices
├── 05-funcoes.js               # funções, parâmetros e retorno
├── 06-arrow-functions.js       # arrow functions
├── 07-condicionais.js          # if/else
├── 08-loops.js                 # for e forEach
├── 09-async-await.js           # código assíncrono com async/await
├── 10-try-catch.js             # tratamento de erros
├── 11-assertions.js            # assertions e expect
├── 12-objetos.js               # objetos chave/valor
├── 13-metodos-array.js         # map, filter e find
├── 14-classes.js               # classes e constructor
└── 15-page-object-base.js      # this, métodos e a base do Page Object
```

Para executar um exercício, a partir da raiz do repositório:

```bash
node js-para-qa/01-variaveis.js
```

> 💡 A sequência termina no `15-page-object-base.js` de propósito: classes, `this` e métodos são exatamente o que você vai usar para montar os Page Objects no Módulo 04.

---

## 🚀 Como executar

### Pré-requisitos

- [Node.js](https://nodejs.org/) (versão LTS)
- [Git](https://git-scm.com/)
- [VS Code](https://code.visualstudio.com/) (recomendado, com a extensão *Playwright Test for VS Code*)

### 1. Clonar o repositório

```bash
git clone git@github.com:USUARIO/Automacao-Web-com-Playwright.git
cd Automacao-Web-com-Playwright
```

### 2. Instalar as dependências

Os comandos do Playwright rodam **dentro da pasta `app-northwind/`**. Os passos 2 a 4 partem dela:

```bash
cd app-northwind
npm install
npx playwright install --with-deps
```

### 3. Configurar as variáveis de ambiente

Copie o arquivo de exemplo e preencha com suas credenciais:

```bash
cp .env.example .env
```

```env
BASE_URL=https://app-northwind.vercel.app
USER_EMAIL=seu-email@exemplo.com
USER_PASSWORD=sua-senha
```

> ⚠️ O arquivo `.env` está no `.gitignore` e **nunca** deve ser enviado ao repositório. No CI, use **GitHub Secrets**.

### 4. Rodar os testes

| Objetivo | Comando |
|---|---|
| Todos os testes (headless) | `npx playwright test` |
| Com navegador visível | `npx playwright test --headed` |
| Modo interativo (UI Mode) | `npx playwright test --ui` |
| Um arquivo específico | `npx playwright test tests/produtos.spec.js` |
| Filtrar pelo nome do teste | `npx playwright test -g "cadastrar produto"` |
| Um navegador específico | `npx playwright test --project=chromium` |
| Modo debug (Inspector) | `npx playwright test --debug` |
| Gravar um teste (Codegen) | `npx playwright codegen https://app-northwind.vercel.app` |

---

## 📊 Relatórios e evidências

### Relatório HTML nativo

```bash
npx playwright show-report
```

### Trace Viewer

Para investigar falhas passo a passo, com DOM, rede e console:

```bash
npx playwright show-trace test-results/<pasta-do-teste>/trace.zip
```

### Allure Report

```bash
npm install -D allure-playwright allure-commandline
npx playwright test --reporter=allure-playwright
npx allure generate allure-results --clean -o allure-report
npx allure open allure-report
```

Screenshots, vídeos e traces são gerados automaticamente em caso de falha, conforme o `playwright.config.js`.

---

## 🔄 CI/CD

Os testes rodam no **GitHub Actions** a cada `push` e `pull request` na branch principal. O pipeline:

1. Faz checkout do código
2. Instala Node.js e as dependências
3. Instala os navegadores do Playwright
4. Executa a suíte de testes com as credenciais vindas de **Secrets**
5. Publica os relatórios como artefatos da execução

Configure os secrets em **Settings → Secrets and variables → Actions**: `BASE_URL`, `USER_EMAIL` e `USER_PASSWORD`.

> 📌 O GitHub só lê workflows na pasta `.github/workflows/` da **raiz** do repositório. Como o projeto Playwright fica em `app-northwind/`, o workflow precisa apontar para essa pasta:
>
> ```yaml
> defaults:
>   run:
>     working-directory: app-northwind
> ```

---

## 📚 Conteúdo da formação

<details>
<summary><strong>Módulo 01 — Ambiente Profissional</strong> (14 aulas)</summary>

- Instalação de Node.js, VS Code e Git
- Conta no GitHub e configuração da identidade Git
- VS Code + Git + Terminal integrados
- Autenticação SSH no GitHub e resolução de erros
- Commit semântico
- Git visual: staged, diff e histórico
- Pull, push e sincronização
- Repositório, README, branches, `.gitignore` e pull request
- Instalação do Playwright

</details>

<details>
<summary><strong>Módulo 02 — JavaScript para QA</strong> (19 aulas)</summary>

- GitHub Copilot no VS Code
- Nomenclatura de arquivos
- Variáveis (`let` e `const`) e tipos
- Operadores, lógica condicional, `if/else`
- Arrays, índices e métodos `map`, `filter`, `find`
- Funções, parâmetros, retorno e arrow functions
- Loops: `for` e `forEach`
- `async/await` e `try/catch`
- Assertions e `expect`
- Objetos chave/valor
- Classes, `constructor`, `this` e métodos: a base do Page Object

</details>

<details>
<summary><strong>Módulo 03 — QA no Mundo Real</strong> (3 aulas)</summary>

- Como funciona um time ágil, do ponto de vista do QA
- Agile na prática com Azure DevOps
- Do protótipo à Sprint

</details>

<details>
<summary><strong>Módulo 04 — Automação com Playwright</strong> (33 aulas)</summary>

- De requisito a validação automatizada
- Estruturação do projeto
- Primeiros testes com Codegen
- Assertions, elementos de tela e locators
- Organização com `describe` e `beforeEach`
- `.env`, BaseURL e estratégia para credenciais
- Automação guiada por critérios de aceite
- Page Object Model: mapeamento de elementos e métodos
- Arquitetura para escalar um CRUD e distribuição de responsabilidades
- Critérios de aceite em JSON e testes baseados em dados
- IA para critérios de aceite, nomenclatura e geração de Page Objects
- Massa de teste dinâmica com Faker.js
- Cadastro, edição, exclusão com confirmação e visualização de detalhes

</details>

<details>
<summary><strong>Módulo 05 — Execução, Debug e Evidências</strong> (9 aulas)</summary>

- Headless, headed e UI Mode
- Execução de testes específicos pelo terminal
- Múltiplos browsers e workers
- Relatório HTML nativo
- Evidências automáticas
- Trace Viewer e Playwright Inspector
- Relatórios para gestores
- Boas práticas de configuração

</details>

<details>
<summary><strong>Módulo 06 — Data-Driven Testing</strong> (2 aulas)</summary>

- Massa de testes em JSON gerada com IA
- Massa de testes em CSV gerada com IA

</details>

<details>
<summary><strong>Módulo 07 — Testes Avançados</strong> (4 aulas)</summary>

- Validação de itens em caixas de combinação
- Busca dinâmica de produtos
- Reset de filtros
- Sincronização com esperas inteligentes

</details>

<details>
<summary><strong>Módulo 08 — CI/CD com GitHub Actions</strong> (3 aulas)</summary>

- CI/CD descomplicado para QA
- Criação do primeiro pipeline
- Relatórios no CI/CD

</details>

<details>
<summary><strong>Módulo 09 — Portfólio e Próximos Passos</strong> (2 aulas)</summary>

- Perfil profissional no GitHub
- Próximos passos na carreira

</details>

---

## ✅ Boas práticas adotadas

- **Page Object Model** para separar mapeamento de elementos da lógica dos testes
- **Fixtures** para reaproveitar setup e manter os testes enxutos
- **Locators semânticos** (`getByRole`, `getByLabel`, `getByText`) em vez de seletores frágeis
- **Esperas inteligentes** (auto-wait e `expect` assíncrono) em vez de `waitForTimeout`
- **Dados dinâmicos** com Faker.js para evitar conflito entre execuções
- **Credenciais fora do código**, em `.env` localmente e Secrets no CI
- **Commits semânticos** (`feat:`, `fix:`, `test:`, `refactor:`, `docs:`, `ci:`)
- **Testes independentes**, que podem rodar em paralelo e em qualquer ordem

---

## 🔗 Links

- 🎓 [Página da formação](https://gotasdetecnologia.com.br/cursos/playwright-web/)
- 🧪 [App Northwind (aplicação testada)](https://app-northwind.vercel.app)
- 📖 [Documentação oficial do Playwright](https://playwright.dev/docs/intro)
- 📊 [Allure Report](https://allurereport.org/docs/playwright/)

---

<p align="center">
  Feito durante a formação <strong>Automação Web com Playwright</strong> · <a href="https://gotasdetecnologia.com.br">Gotas de Tecnologia</a>
</p>