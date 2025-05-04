## Introdução

Nesta página, estão disponíveis os tutorais para alinhamento das equipes, tais como:

1. Como configurar o ambiente para rodar JavaScript.
2. Como gerenciar backlogs, issues, branches, commits e pull requests no GitHub.
3. Como construir sua primeira API REST com Node.js.
4. Como uma API REST deve ser arquitetada buscando a melhor escalabilidade e manutenibilidade.

Os tutoriais estarão disponíveis nos links logo abaixo e também em texto ao decorrer da página.

- Configurando ambiente, git e GitHub: https://youtu.be/qz3rzKueHs4?si=5_reB9HRiY97BBEW
- Introdução ao Node.js e Arquitetura Limpa para APIs: https://youtu.be/FOhUD7J1Ag4?si=02kqBqDDtyDkWJcn

### Índice

1. [Configurando o Ambiente Para Rodar JavaScript](#configurando-o-ambiente-para-rodar-javascript)

## Configurando o Ambiente Para Rodar JavaScript

### Node.js

Para executar as aplicações que usaremos no projeto, será necessário ter o Node.js instalado na máquina. Ele pode ser instalado em [link](https://nodejs.org/pt).

Após instalar o Node.js na sua máquina, você poderá utilizar alguns comandos que confirmarão que ele foi corretamente instalado. Primeiro, abra o seu terminal (recomendo utilizar o Windows Terminal) e digite:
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

Agora tendo a versão do Node instalada, o que vem junto ao node é o `npm`, que é um gerenciador de pacotes para JavaScript, assim com o pip do python, ou seja, todas as bibliotecas do JavaScript estão no [npm](https://www.npmjs.com/); No entanto, é recomendado que se instale o `pnpm`, que funciona da mesma maneira que o `npm`, só que muito mais rápido e performático, pois ele funciona como um sistema de cash, em que ele salva downloads de bibliotecas anteriores em cash, acelerando as próximas instalações. Para instalar `pnpm`, use:
```bash
npm install pnpm
```

Após isso é só verificar a versão do `pnpm` com `pnpm -v`, e o que deve ser exibido é algo como:
```bash
10.10.0
```

Após isso, o ambiente está pronto para rodar tanto a aplicação backend com Node.js, quanto a aplicação frontend com ReactJS.

## Gerenciando Backlog, issues, commits e pull requests no GitHub

## Introdução ao Node.js

## Arquitetura Limpa para APIs REST

## Aplicação Node.js

## Testes unitários e ponta-a-ponta na API

## Introdução ao ReactJS

## Testes de integração com ReactJS