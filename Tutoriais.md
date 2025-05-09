## Índice

1. [Introdução](#introducao)  
2. [Configurando o Ambiente para Rodar JavaScript](#configurando-o-ambiente-para-rodar-javascript)  
3. [Gerenciando Backlog, issues, commits e pull requests no GitHub](#gerenciando-backlog-issues-commits-e-pull-requests-no-github)  
4. [Introdução ao NodeJS](#introdução-ao-nodejs)  
5. [Arquitetura Limpa em APIs REST](#arquitetura-limpa-em-apis-rest)  
6. [Aplicação Node.js](#aplicação-nodejs)  
7. [Testes unitários e ponta-a-ponta na API](#testes-unitários-e-ponta-a-ponta-na-api)  
8. [Introdução ao ReactJS](#introdução-ao-reactjs)

## Introdução

Nesta página, estão disponíveis os tutorais para alinhamento das equipes, tais como:

1. Como configurar o ambiente para rodar JavaScript.
2. Como gerenciar backlogs, issues, branches, commits e pull requests no GitHub.
3. Como construir sua primeira API REST com Node.js.
4. Como uma API REST deve ser arquitetada buscando a melhor escalabilidade e manutenibilidade.

Os tutoriais estarão disponíveis nos links logo abaixo e também em texto ao decorrer da página.

- Configurando ambiente, git e GitHub: https://youtu.be/qz3rzKueHs4?si=5_reB9HRiY97BBEW
- Introdução ao Node.js e Arquitetura Limpa para APIs: https://youtu.be/FOhUD7J1Ag4?si=02kqBqDDtyDkWJcn

## Configurando o Ambiente para Rodar JavaScript

### Node.js

Para executar as aplicações que usaremos no projeto, será necessário ter o Node.js instalado na máquina. Ele pode ser instalado em [link](https://nodejs.org/pt).

Após instalar o Node.js na sua máquina, você poderá utilizar alguns comandos que confirmarão que ele foi corretamente instalado. Primeiro, abra o seu terminal (recomendo utilizar o [Windows Terminal](https://apps.microsoft.com/detail/9n0dx20hk701?hl=pt-BR&gl=BR)) e digite:
```bash
node -v
```

O terminal deve exibir algo como:
```bash
v22.15.0
```

### Nvm

Outra forma de utilizar o Node.js é utilizando o nvm, que é um gerenciador de versões do Node. Para instalar o nvm basta acessar o seguinte repositório do GitHub e seguir os passos para instalação: [link](https://github.com/nvm-sh/nvm)

Para confirmar a instalação do nvm, basta abrir o terminal e digitar:
```bash
nvm -v
```

O terminal deve exibir algo como:
```bash
v0.39.5
```

Para instalar alguma versão do Node usando o nvm basta utilizar `nvm install [número inicial da versão desejada]`, por exemplo:
```bash
nvm install 20
```

Depois disso, basta utilizar o comando `nvm list`, que vai exibir as versões instaladas do node no nvm:
```bash
nvm list
```

O terminal irá exibir:
```bash
    v14.21.3
->  v20.18.1
```

Para trocar de versão, basta utilizar `nvm use [número inicial da versão desejada, ou o próprio número da versão completo]`
```bash
nvm use 20.18.1
```

Agora tendo a versão do Node instalada, o que vem junto ao node é o **npm**, que é um gerenciador de pacotes para JavaScript, assim com o pip do python, ou seja, todas as bibliotecas do JavaScript estão no [npm](https://www.npmjs.com/); No entanto, é recomendado que se instale o **pnpm**, que funciona da mesma maneira que o **npm**, só que muito mais rápido e performático, pois ele funciona como um sistema de cash, em que ele salva downloads de bibliotecas anteriores em cash, acelerando as próximas instalações. Para instalar **pnpm**, use:
```bash
npm install pnpm
```

Após isso é só verificar a versão do `pnpm` com `pnpm -v`, e o que deve ser exibido é algo como:
```bash
10.10.0
```

Após isso, o ambiente está pronto para rodar tanto a aplicação backend com Node.js, quanto a aplicação frontend com ReactJS.

## Gerenciando Backlog, issues, commits e pull requests no GitHub

### Backlog

O GitHub oferece uma funcionalidade muito importante no gerenciamento de tarefas, controle de versão, bugs, etc, que são os backlogs.

Na página de um repositório, indo na aba **Projects** você pode visualizar os projetos associados ao seu repositório; pode conectar o repositório com algum projeto ou criar um novo projeto do zero.

![image](https://github.com/user-attachments/assets/d088c1c7-8ded-4c47-a73a-6b9e400af8b3)

A tela principal de um projeto geralmente é como essa abaixo (se ele for do tipo quadro de atividades):

![image](https://github.com/user-attachments/assets/8acf9b14-f313-43eb-b98c-8c7373df84d8)

Ao criarmos as issues (que é basicamente a nomenclatura para tarefas no GitHub), seguiremos sempre um padrão de nomenclatura, que consistem em descrever de forma clara e breve a tarefa a ser realizada (funcionalidade, bug, etc), por exemplo: Adicionar arquivo readme na raíz do projeto.

### Branches

Após isso, clicaremos em "Create a branch", para criar uma branch com o nome da tarefa quase que automaticamente. Isso vai ser importante pois as alterações no código devem ser feitas em branches separadas da main.

![Captura de tela 2025-05-04 130050](https://github.com/user-attachments/assets/a5a02d0a-a13d-48be-a909-b6582e8ffee8)

O nome da branch deverá ser algo como `task-[número da issue]-adicionar-arquivo-readme-na-raiz-do-projeto`. Vamos considerar aqui que o número seja #10, então termos que acessar essa branch na nossa máquina usando
```bash
git fetch origin
git checkout task-10-adicionar-arquivo-readme-na-raíz-do-projeto
```
### Commits

Após as alterações serem feitas, a mensagem de commit escrita também deve ser padronizada, como:
```bash
git commit -m "feat: arquivo readme adicionado a raiz do projeto. closes #10"
```

Esse padrão segue os [padrões de commit](https://medium.com/linkapi-solutions/conventional-commits-pattern-3778d1a1e657), e uso da flag **closes** segue o padrão de automação do GitHub para [conectar um commit, pull request com uma issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue).

### Pull Requests

Após isso, basta criar o pull request no GitHub e colocar alguém como revisor para revisar e fechar a issue.

## Introdução ao Node.js

### O que é Node.js

Node.js é um runtime JavaScript que permite executar código JavaScript fora do navegador. Ele utiliza o motor V8 do Google Chrome para executar JavaScript no servidor, possibilitando a criação de aplicações de backend.

### Como criar APIs com Node.js

![api-rest](https://github.com/user-attachments/assets/dc3180ca-1827-498d-b006-7034822dd1d6)

Na imagem acima vemos uma stack (conjunto de tecnologias) que é construída com base no Node.js para construir APIs REST. O Node.js permite que usemos o npm (ou pnpm) para instalar bibliotecas com **typescript** para escrever código em TypeScript e **fastify**, que será o micro-framework utilizado para montar a estrutura do backend da aplicação. O fastify é interessante pois permite uma fácil integração com o **Swagger**, que vai servir para documentar as rotas dessa API, e também permite uma fácil integração com o **JWT** (Json Web Token), que é um padrão de autenticação global; além disso, o fastify permite uma fácil integração com o **PrismaORM**, para gerenciar operações no banco de dados, que por sua vez possui uma simples integração com bancos de dados SQL como o **PostgreSQL**.

### Criando sua primeira API com Node.js e Fastify

Na raíz do seu terminal, digite:

```bash
mkdir fastify-api
cd fastify-api
```

Agora inicie um projeto com TypeScript usando:

```bash
pnpm init -y
```

Agora, instale (usando pnpm install ou pnpm add) as dependências necessárias para rodar a aplicação:

```bash
pnpm add fastify
pnpm add typescript @types/node tsx -D
```

Ao usar TypeScript com Node.js, o `@types/node` é essencial para ter o suporte completo de tipagem, melhorando a experiência de desenvolvimento e reduzindo erros potenciais relacionados a tipos incompatíveis. A flag `-D` (ou sua forma completa `--save-dev`) quando usada com gerenciadores de pacotes como npm, yarn ou pnpm, indica que o pacote está sendo instalado como uma dependência de desenvolvimento.

Agora, na raíz do projeto crie um arquivo `server.ts` com o seguinte código:

```typescript
import fastify from "fastify";

export const app = fastify();

app.get("/products", async (_, reply) => {
	return reply.send({
		products: [
			{ id: 1, name: "Notebook", price: 2500 },
			{ id: 2, name: "Mouse", price: 50 },
			{ id: 3, name: "Teclado", price: 150 },
		],
	});
});

try {
	app.listen({ port: 3333, host: "0.0.0.0" });
	console.log(`HTTP server running at PORT 3333`);
} catch (err) {
	app.log.error(err);
	process.exit(1);
}
```

Ao abrir a url http://localhost:3333/products no seu navegador você verá algo como:

![image](https://github.com/user-attachments/assets/3e9ff58a-ca6c-4ff8-be47-a210ac4c3899)

## Arquitetura Limpa em APIs REST

A Arquitetura Limpa (Clean Architecture) é um padrão de design que organiza o código em camadas concêntricas, onde as regras de dependência apontam para dentro, com as entidades no centro. Ela separa claramente as regras de negócio (entities e use cases) da infraestrutura externa (controllers, gateways e frameworks). Esta separação é fundamental para APIs escaláveis pois permite que mudanças em camadas externas (como banco de dados ou frameworks) não afetem o núcleo da aplicação, facilitando testes isolados, manutenção contínua e evolução do sistema sem comprometer sua estabilidade ou desempenho ao longo do tempo.

Na imagem abaixo, está um exemplo de como utilizaremos a arquitetura limpa para estruturar um backend com Node.js que busca ter o máximo de escalabilidade e manutenibilidade possível.

![image](https://github.com/user-attachments/assets/79a08f97-3a82-44b0-80df-2ea3d12793cf)

## Aplicação Node.js

## Testes unitários e ponta-a-ponta na API
Para executar os testes em nossa aplicação, precisamos entender os dois tipos principais de testes que utilizamos: testes unitários e testes end-to-end (e2e).

Disponível em: [Tutorial Testes](https://drive.google.com/file/d/1VlC3IqnBaHUfV3RmtB6kLUBXo8emfYBO/view?usp=drive_link)
### Testes Unitários

Os testes unitários são identificados pelos arquivos que terminam em `.spec.ts` ou `.test.ts`. Eles testam componentes isolados da aplicação.

### Estrutura dos Testes Unitários

1. **Value Objects** (`.test.ts`):
   - `email.test.ts`: Testa a validação de emails
   - `role.test.ts`: Testa a criação de roles (ADMIN/MEMBER)

2. **Use Cases** (`.spec.ts`):
   - `sign-up.spec.ts`: Testa o registro de usuários
   - `sign-in.spec.ts`: Testa a autenticação
   - `get-profile.spec.ts`: Testa a obtenção de perfil

### Executando Testes Unitários

Para executar os testes unitários, use o comando:

```bash
pnpm test
```

### Testes End-to-End (E2E)

Os testes e2e são identificados por arquivos que contêm `e2e` no nome (`.e2e-spec.ts`). Eles testam o fluxo completo da aplicação.

### Estrutura dos Testes E2E

1. **Controllers de Autenticação**:
   - `sign-up.controller.e2e-spec.ts`: Testa o fluxo de registro
   - `sign-in.controller.e2e-spec.ts`: Testa o fluxo de login
   - `get-profile.controller.e2e-spec.ts`: Testa o fluxo de perfil

### Executando Testes E2E

Para executar os testes e2e, use o comando(é necessário estar com o banco ativo, portanto esteja com o docker aberto):

```bash
docker compose up
pnpm test:e2e
```

### Exemplo de Teste Unitário

```typescript
import { describe, it, expect } from "vitest";
import { Email } from "./email";

describe("Email Value Object", () => {
  it("should create a valid email", () => {
    const email = Email.create("test@example.com");
    expect(email.toString()).toBe("test@example.com");
  });

  it("should throw error for invalid email format", () => {
    expect(() => Email.create("invalid-email")).toThrow("Invalid email format");
  });
});
```

### Exemplo de Teste E2E

```typescript
import request from "supertest";
import { describe, it, expect } from "vitest";
import { buildApp } from "../../app";

describe("Sign Up (e2e)", () => {
  it("should be able to register", async () => {
    const response = await request(app.server)
      .post("/auth/sign-up")
      .send({
        name: "Acme",
        email: "acme@gmail.com",
        password: "00000000",
      });

    expect(response.statusCode).toEqual(201);
  });
});
```

### Boas Práticas

1. **Testes Unitários**:
   - Teste um componente por vez
   - Use mocks para dependências externas
   - Teste casos de sucesso e erro
   - Mantenha os testes simples e focados

2. **Testes E2E**:
   - Teste fluxos completos
   - Verifique respostas HTTP
   - Teste integração com banco de dados
   - Limpe dados de teste após cada teste

### Cobertura de Testes

Para verificar a cobertura de testes:

```bash
pnpm test:cov
```

Isso gerará um relatório mostrando a porcentagem de código coberta por testes.

## Introdução ao ReactJS

ReactJS é uma biblioteca JavaScript desenvolvida pelo Facebook para a construção de interfaces de usuário (UI), especialmente em aplicações web de página única (SPA - _Single Page Applications_). Ele facilita a criação de componentes reutilizáveis e a atualização eficiente da interface conforme os dados mudam, tornando o desenvolvimento mais modular e produtivo.

Para mais informações sobre como os exemplos e as configurações foram implementadas, acessar ao link que explica passo a passo do tutorial em vídeo: [Tutorial React](https://drive.google.com/file/d/1zcxuCOqFDSW4WjyPMPrisfDG3cdpY8dC/view?usp=sharing)

### Como criar projeto com ReactJS

Para iniciar um projeto em ReactJS, uma das formas mais recomendadas é utilizar o Vite, uma ferramenta de build rápida, com suporte nativo ao TypeScript e ao React.

```bash
npm create vite@latest nome-do-projeto
```

Esse comando cria um novo projeto com o Vite, perguntando o framework (React) e linguagem (TypeScript) que serão utilizadas.

Em seguida, digite:

```bash
cd nome-do-projeto
npm install
npm dev
```

Essa sequência de comandos entra na pasta do projeto criado, instala as dependências (como React, Vite, etc) e inicia o servidor de desenvolvimento local, com recarregamento automático no navegador.

No final, o terminal irá retornar algo como http://localhost:5173/, que é onde o projeto poderá ser visualizado.

Em seguida, acesse a pasta do projeto recém-criado e abra-a no Visual Studio Code com os seguintes comandos no terminal:

```bash
cd nome-do-projeto
code .
```

### Estrutura básica de um projeto React

Ao entrarmos na pasta através do VSCode, temos a estrutura inicial do projeto,, que conterá uma pasta src/ com arquivos como:
* **main.tsx**: ponto de entrada da aplicação.
* **App.tsx**: componente principal da aplicação.
* **App.css**: estilos específicos do componente App.
* **index.css**: estilos globais da aplicação.

### Exemplos Práticos

Nessa seção, apresentaremos os exemplos desenvolvidos com React, demonstrando seus principais recursos e funcionalidades.

### Exemplo 1: Hello World com TypeScript

O primeiro exemplo ilustra como manipular o estado e lidar com entradas do usuário de maneira eficiente no React com TypeScript.

Código: [Olá, Visitante!](https://pastebin.com/9kFHemJX)

Ao analisar a implementação, temos um aplicativo simples com TypeScript e React. Ele usa o hook `useState` para controlar o estado de um nome, que inicialmente é "Visitante". Quando o usuário digita no campo de entrada, o valor de name é atualizado e refletido na tela. Isso permite uma interação básica com o usuário, onde o nome exibido na página é alterado conforme a digitação

### Exemplo 2: Lista de Tarefas com Armazenamento Local

O segundo exemplo mostra como manipular o estado e persistir dados de forma simples, utilizando o `localStorage` para salvar a lista de tarefas.

Código: [Persistência Local](https://pastebin.com/uTxFDRfC)

A implementação  mostra uma Lista de Tarefas que utiliza o `localStorage` do navegador para persistir as tarefas mesmo após a recarga da página. As tarefas são armazenadas em um estado (tasks), que é inicializado com dados do `localStorage `quando o componente é montado, através do hook `useEffect`.

Quando o usuário adiciona uma nova tarefa, a função addTask a insere no estado e a salva no `localStorage`. Outra função, `toggleComplete`, marca as tarefas como concluídas ou não concluídas ao clicar nelas, alterando seu estilo (exibindo ou não uma linha riscada). 

### Exemplo 3: Comunicação com API

O terceiro exemplo demonstra como integrar um componente React com uma API externa de maneira eficiente e como atualizar dinamicamente a interface com os dados obtidos.

Código: [Comunicação com API](https://pastebin.com/60v9ww0a)

Na implementação, o foco está em consumir dados de uma API externa usando Axios, que é uma biblioteca para fazer requisições HTTP de forma mais simples e legível que o fetch nativo. Para isso, é necessário primeiro instalar o Axios com um comando para adicionar a dependência ao projeto, permitindo importá-la e utilizá-la para realizar requisições.

```bash
npm install axios
```

Por fim, usamos o hook `useEffect` para disparar a função `fetchUsers` assim que o componente é montado. Essa função faz uma requisição GET à URL de uma API pública e, ao obter a resposta, atualiza o estado users com os dados recebidos. Esses dados são então renderizados na tela em forma de lista. 

### Conclusão

Neste tutorial, exploramos os fundamentos do ReactJS por meio de três exemplos práticos: um componente básico com manipulação de estado, uma lista de tarefas com persistência de dados no navegador, e uma integração com API para exibir e cadastrar usuários. Cada exemplo abordou aspectos importantes do desenvolvimento com React, como uso de hooks (`useState`, `useEffect`), boas práticas de estruturação de componentes, manipulação de entradas e consumo de dados externos. A combinação desses recursos mostra o potencial do React para construir aplicações modernas, interativas e escaláveis. 
