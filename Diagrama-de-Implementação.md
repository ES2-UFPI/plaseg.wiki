![image](https://github.com/user-attachments/assets/3641a537-ac09-4ee5-bea8-0c43d1ef9ef1)

# Arquitetura do Sistema Plaseg

O sistema Plaseg é uma aplicação web estruturada para gerenciamento de processos de negócios e automação de documentos, utilizando uma arquitetura baseada em contêineres com comunicação via API REST. A seguir, os componentes e suas interações:

## Componentes

- **Interface do Usuário**: O usuário acessa o sistema por meio de um navegador web via protocolos HTTP/HTTPS. A interface é provida pela **Frontend Web Application**, desenvolvida em ReactJS e TypeScript, que consome dados de uma API REST para oferecer uma experiência interativa e responsiva.

- **Frontend Web Application**: Hospedada em um contêiner, esta aplicação é responsável pela camada de apresentação, realizando chamadas HTTP (REST) à API REST para enviar e receber dados, garantindo a interação fluida com o usuário.

- **API REST**: Implementada em um contêiner, a API REST é construída com Node.js, TypeScript, Fastify e Prisma. Ela gerencia a lógica de negócios e operações de dados, servindo como ponto central de comunicação entre o frontend e o banco de dados. A API utiliza WebHooks para enviar dados assíncronos (HTTP/JSON) ao componente de automação e se conecta ao banco de dados PostgreSQL via protocolo TCP/IP (pg).

- **PostgreSQL Database**: Hospedado em um contêiner, o banco de dados PostgreSQL armazena os dados da aplicação, incluindo informações de usuários, registros e documentos. Ele suporta operações de escrita e leitura realizadas pela API REST através do protocolo TCP/IP, assegurando a persistência e integridade dos dados.

- **n8n Workflow Automation**: Executado em um contêiner, o n8n é utilizado para automação de fluxos de trabalho. Ele recebe dados da API REST via WebHooks (HTTP/JSON) e executa processos automatizados, como geração de documentos e otimizando operações de negócio.

## Fluxo de Dados

- O usuário interage com a Frontend Web Application pelo navegador.
- A aplicação frontend realiza chamadas REST à API, que processa as requisições e se comunica com o PostgreSQL para persistência de dados.
- A API envia eventos assíncronos ao n8n via WebHooks para automação de processos.
- O n8n executa os fluxos de automação e, quando necessário, retorna dados à API.

## Tecnologias e Protocolos

- **Frontend**: ReactJS + TypeScript (HTTP/HTTPS).
- **API REST**: Node.js + TypeScript + Fastify + Prisma (HTTP/REST, TCP/IP).
- **Banco de Dados**: PostgreSQL (TCP/IP).
- **Automação**: n8n (HTTP/JSON via WebHooks).