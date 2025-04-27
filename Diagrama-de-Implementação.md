# Projeto de Software - PlaSeg

## Diagrama de Implantação

![image](https://github.com/user-attachments/assets/0488d68d-2bab-425b-9ad2-977e4eb77dfc)

O diagrama C4 de implantação do **Plaseg** descreve a interação de um **Usuário** via navegador (**HTML5**) com a Plaseg. O sistema é composto por três contêineres:

1. **Frontend Web Application** (React.js + TypeScript.js): Interface interativa, se comunica com a API via **HTTPS (REST)**.
2. **API REST** (Node.js + TypeScript.js + Fastify + Prisma): Gerencia a lógica de negócios, conectando-se ao banco de dados por **TCP/IP (pg)**.
3. **PostgreSQL Database** (PostgreSQL): Armazena dados da aplicação (usuários, registros, etc.).