# Projeto de Software - PlaSeg

## Visão Geral

A Plaseg é uma plataforma voltada para a gestão de segurança pública, com foco em conectar municípios a oportunidades de financiamento e editais que promovam a modernização e o fortalecimento das políticas de segurança. O sistema é estruturado em dois grandes módulos: **Frontend** e **Backend**.

**Arquitetura de Módulos**
* **Frontend**: Responsável pela interação com os usuários, sendo desenvolvido com ReactJS e TypeScript. Ele proporciona uma experiência moderna e dinâmica por meio de interfaces interativas. Para garantir uma boa separação de responsabilidades e facilitar a escalabilidade, é adotado o padrão **MVVM** (Model-View-ViewModel), permitindo uma comunicação eficiente e modular entre os dados, a interface gráfica e a lógica de apresentação.
* **Backend**: A camada de Backend é a responsável por gerenciar as regras de negócio, processar as informações e garantir a persistência de dados. Desenvolvido com Node.js e TypeScript, adota a **Arquitetura Limpa** (Clean Architecture), garantindo alta modularidade e independência entre as camadas de lógica de negócio e infraestrutura.

A comunicação entre o **Frontend** e o **Backend** ocorre via requisições HTTP com o formato JSON, utilizando os métodos padrões do protocolo HTTP.

### Frontend — MVVM

No **Frontend** da **Plaseg**, a arquitetura **MVVM** (Model-View-ViewModel) é adotada, separando o sistema em três componentes principais:
* **Model**: Representa os dados do sistema. Geralmente é a estrutura que organiza e mantém os dados antes de serem manipulados ou apresentados na interface. Ele pode envolver funções de transformação de dados recebidos de APIs ou do Backend, mas sem envolver lógica de apresentação.
* **View**: Responsável por renderizar a interface gráfica, ou seja, a parte visual da aplicação. Ela reflete o estado atual da aplicação, mas não contém lógica de negócios. Sua principal função é exibir dados e capturar eventos de interação do usuário (como cliques ou entradas em formulários).
* **ViewModel**: O ViewModel serve como intermediário entre a View e o Model. Ele reage às interações do usuário, processa esses eventos e atualiza a View de maneira reativa, garantindo também que mudanças na interface gráfica não afetem diretamente a lógica de manipulação de dados.

Essa separação facilita a manutenção, os testes e a escalabilidade da aplicação, permitindo que mudanças na interface gráfica não afetem diretamente a lógica de manipulação de dados.

Abaixo segue uma figura de como a arquitetura funciona no contexto da **Plaseg**:

<img src="https://miro.medium.com/v2/resize:fit:4800/format:webp/1*eL1X_ZvqzQXkds4oy68_jQ.png" alt="" width="600" height="400"/>

### Backend — Clean Architecture

O **Backend** do sistema adota o padrão **Arquitetura Limpa**, uma abordagem que divide a aplicação em camadas bem definidas, permitindo uma separação clara entre a lógica de negócio e os detalhes de infraestrutura, como bancos de dados e frameworks externos.

As camadas do Backend são organizadas da seguinte forma:
* **Core**: Contém componentes fundamentais e reutilizáveis do sistema. Inclui entidades básicas, gerenciamento de erros padronizado e utilitários que podem ser acessados por todas as outras camadas.
* **Domain**: Abriga toda a lógica de negócio da aplicação. Define entidades do domínio, interfaces de repositórios e implementa casos de uso que orquestram as operações do sistema.
* **Infra**: Contêm a lógica de aplicação específica. Os casos de uso são responsáveis por coordenar as operações do sistema, garantindo que as regras de negócio sejam aplicadas corretamente.
* **Tests**: Fornece recursos necessários para testar a aplicação de forma isolada. Inclui mocks criptográficos, factories para criação de objetos de teste e repositórios em memória.

Essa organização permite alta independência entre regras de negócio e detalhes técnicos, além de facilitar a manutenção e evolução do sistema. 

A comunicação entre as camadas é sempre unidirecional, respeitando a separação de responsabilidades.

A Figura abaixo demonstra como a **Arquitetura Limpa** funciona no sistema:

<img src="https://miro.medium.com/v2/resize:fit:4800/format:webp/1*Kho5JrsdHfIqwEhUWztaIg.png" alt="" width="600" height="400"/>

### Bibliotecas e Integrações Externas

* **Axios**: Para fazer requisições HTTP no Frontend, garantindo uma comunicação eficiente com o Backend.
* **React Router**: Utilizado para gerenciar as rotas no Frontend, permitindo navegação entre páginas e componentes de forma dinâmica.
* **Zustand**: Para gerenciar o estado global da aplicação no Frontend, garantindo que a interface do usuário reaja de maneira eficiente a mudanças no estado.
* **Express**: Framework para construção do servidor HTTP no Backend.
* **Prisma ORM**: Abstração de acesso a banco de dados no Backend, facilitando a manipulação e consulta de dados.
* **JWT**: Para autenticação baseada em tokens, garantindo que apenas usuários autenticados acessem as funcionalidades da plataforma.
* **Bcrypt**: Biblioteca para criptografar senhas no Backend, garantindo a segurança dos dados sensíveis.
* **CORS, Helmet**: Middlewares de segurança para proteger o sistema contra ataques comuns e garantir uma comunicação segura entre o Frontend e o Backend.
* **Banco de Dados Relacional**: A ser especificado como PostgreSQL, para garantir a persistência de dados de forma eficiente e confiável.

Futuramente, também estão previstas integrações com serviços de dados públicos de municípios e sistemas de editais.
## Detalhamento dos módulos

## Diagrama de Implantação
![image](https://github.com/user-attachments/assets/0488d68d-2bab-425b-9ad2-977e4eb77dfc)


O diagrama C4 de implantação do **Plaseg** descreve a interação de um **Usuário** via navegador (**HTML5**) com a Plaseg. O sistema é composto por três contêineres:

1. **Frontend Web Application** (React.js + TypeScript.js): Interface interativa, se comunica com a API via **HTTPS (REST)**.
2. **API REST** (Node.js + TypeScript.js + Fastify + Prisma): Gerencia a lógica de negócios, conectando-se ao banco de dados por **TCP/IP (pg)**.
3. **PostgreSQL Database** (PostgreSQL): Armazena dados da aplicação (usuários, registros, etc.).

## Definição Tecnológica

### Frontend

Os tecnologias que serão usadas na plataforma web e na Api REST estão descritas abaixo:

| Tecnologia | Motivação                                                                                                   |
|-------------|-------------------------------------------------------------------------------------------------------------|
| TypeScript  | Adiciona tipagem estática ao JavaScript, melhorando a qualidade do código, facilitando a manutenção e reduzindo erros durante o desenvolvimento |
| ReactJS     | Biblioteca para construção de interfaces que utiliza componentes reutilizáveis, oferecendo ótima performance e um ecossistema maduro de ferramentas |
| Vite        | Ferramenta de build moderna que proporciona inicialização instantânea e hot module replacement extremamente rápido, acelerando o desenvolvimento |
| Railway     | Plataforma de deploy que simplifica a implantação e hospedagem, permitindo foco no desenvolvimento em vez de configurações de infraestrutura     |

### Backend

| Tecnologia | Motivação                                                                                                     |
|-------------|---------------------------------------------------------------------------------------------------------------|
| TypeScript  | Fornece tipagem estática para melhorar a robustez do código, documentação em tempo real e reduz bugs em produção |
| Node.js     | Ambiente de execução JavaScript no servidor que permite compartilhar código com o frontend e oferece execução assíncrona eficiente |
| Fastify     | Framework para construir APIs REST de alto desempenho com baixo overhead, rápido e que suporta facilmente plugins e esquemas de validação |
| Railway     | Simplifica o processo de deploy e gerenciamento de infraestrutura, permitindo integração contínua e foco no desenvolvimento |
| Swagger     | Ferramenta para documentação automática de APIs que facilita o teste, desenvolvimento e integração com outros sistemas |