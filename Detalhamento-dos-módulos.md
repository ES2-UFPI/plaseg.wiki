## Módulo de Gerenciamento de Usuários

Este módulo é responsável pelo gerenciamento das contas de usuários na plataforma.

#### Funcionalidades:

- Cadastro de novos usuários (Município, Empresa, Consultor)
- Autenticação de usuários
- Recuperação de senha
- Exclusão de conta

#### Interfaces:

- Tela de cadastro com validação de dados pessoais e empresariais
- Tela de login seguro
- Formulário de recuperação de senha
- Modal de confirmação para exclusão de conta

#### Integrações:

- Sistema de envio de e-mails para recuperação de senha
- Mecanismo de autenticação com geração de tokens

#### Padrões de Projeto Utilizados:

- **Proxy**: Utilizado para controlar o acesso ao serviço de autenticação e gerenciamento de usuários, permitindo adicionar camadas de segurança, como validações adicionais, limitação de requisições e cache de dados temporários sem modificar diretamente o serviço original. O proxy atua como um intermediário entre a interface do usuário e os serviços reais, garantindo maior controle e proteção das operações sensíveis.
- **Facade**: utilizado para organizar e facilitar o uso dos vários casos de uso do módulo, como cadastrar usuário, autenticar, recuperar senha e excluir conta. O Facade expõe métodos simples e claros, mas internamente continua chamando cada UseCase especializado separadamente (não mistura responsabilidades).
- **Factory**: usado para criar entidades de usuário de forma padronizada, centralizando validações e configurações iniciais (ex: perfis, status de ativação, regras de senha).

## Módulo de Gestão de Produtos

Este módulo gerencia o cadastro e controle de produtos no sistema, tanto produtos gerais quanto produtos específicos das empresas.

#### Funcionalidades:

- Cadastro de produtos gerais (Admin, Município)
- Cadastro de produtos específicos (Empresa)
- Listagem de produtos
- Exclusão de produtos

#### Interfaces:

- Formulário de cadastro de produtos gerais com categorização
- Formulário detalhado para cadastro de produtos específicos de empresas
- Tabela de listagem de produtos com ações
- Modal de confirmação para exclusão

#### Integrações:

- Base de dados categorizada de produtos
- Vinculação com módulo de Atas de Registro de Preço

#### Padrões de Projeto Utilizados:

- **Factory**: Para criar instâncias de Produto, principalmente se o cadastro de produto geral e específico tiver pequenas variações na criação (e para não deixar essa lógica poluída nos casos de uso).
- **Facade**: O padrão Facade é utilizado para simplificar a interação com os casos de uso de produtos. O use case de Products oferece uma interface única para operações como cadastro, listagem e exclusão de produtos, evitando que o controller precise interagir com cada caso de uso separadamente.

## Módulo de Atas de Registro de Preço

Gerencia o cadastro e controle de atas de registro de preço das empresas.

#### Funcionalidades:

- Cadastro de atas com vinculação a produtos
- Listagem de atas com detalhamento
- Exclusão de atas

#### Interfaces:

- Formulário de cadastro com seleção de produtos
- Visualização detalhada de atas com informações financeiras e técnicas
- Modal de confirmação para exclusão

#### Integrações:

- Vínculo com o módulo de produtos
- Sistema de conversão de moedas para valores internacionais


#### Padrões de Projeto Utilizados:

- **Factory**: Utilizado para criar instâncias de atas de registro de preço de maneira padronizada, considerando variações como o tipo de empresa, o conjunto de produtos associados e a moeda utilizada. A Factory centraliza a lógica de montagem das atas, garantindo que todos os campos obrigatórios sejam preenchidos corretamente e que valores financeiros sejam ajustados de acordo com o sistema de conversão de moedas, quando necessário. Isso facilita a manutenção e permite a criação de atas de forma flexível para diferentes contextos.
- **Facade**: Organiza o acesso aos diversos casos de uso do módulo de atas (como cadastrar, listar e excluir), deixando a camada superior (Controller, Service) mais limpa.

## Módulo de Oportunidades

Responsável pela gestão de oportunidades de financiamento disponíveis para os municípios.

#### Funcionalidades:

- Cadastro de oportunidades (Administrador)
- Listagem de oportunidades disponíveis
- Visualização detalhada de oportunidades
- Inscrição em oportunidades (Município)

#### Interfaces:

- Formulário de cadastro de oportunidades com campos para documentação necessária
- Listagem visual de oportunidades em formato de cards
- Tela de detalhamento completo da oportunidade
- Modal de confirmação para inscrição

#### Integrações:

- Sistema de notificação para prazos de inscrição
- Vínculo com o módulo de consultoria e projetos

#### Padrões de Projeto Utilizados:

- **Facade**: facilita o acesso organizado aos casos de uso do módulo de oportunidades (cadastrar, listar, detalhar, inscrever), sem misturar as lógicas.
- **Factory**: padroniza a criação de projetos e tarefas (com status, prazos, vínculos com oportunidades).

## Módulo de Consultoria

Gerencia a contratação de consultores por municípios para auxílio em projetos.

#### Funcionalidades:

- Listagem de consultores disponíveis
- Contratação de consultores

#### Interfaces:

- Tabela de consultores com informações de contato e qualificações
- Modal de confirmação para contratação

#### Integrações:

- Vínculo com o módulo de projetos
- Sistema de comunicação entre município e consultor

#### Padrões de Projeto Utilizados:

- **Facade**: organiza e expõe as ações de listagem e contratação de consultores, mantendo cada operação em seu UseCase separado.
-**Factory**: utilizado para criar instâncias padronizadas de Consultores (com perfil, qualificações, status) e de Contratações (registro da solicitação de serviço).

## Módulo de Projetos

Gerencia o processo de criação, acompanhamento e submissão de projetos.

#### Funcionalidades:

- Listagem de tarefas necessárias para criação de projetos
- Upload de documentos para tarefas
- Geração automatizada de projetos via IA
- Listagem de projetos
- Visualização detalhada de projetos
- Exclusão de projetos

#### Interfaces:

- Checklist de tarefas com status de conclusão
- Sistema de upload de arquivos com validação
- Modal de confirmação para geração de projetos
- Tabela de projetos com status e ações
- Tela de detalhamento do projeto com opção de download
- Modal de confirmação para exclusão

#### Integrações:

- Sistema de IA para geração automatizada de projetos (n8n).
- Armazenamento seguro de documentos
- Vínculo com módulo de oportunidades e consultoria

#### Padrões de Projeto Utilizados:

- **Facade**: facilita o controle e uso das operações(Consultas externas ao webhook do sistema de IA n8n) do módulo de projetos (criação, listagem, visualização, exclusão), isolando o Controller da lógica interna dos diversos UseCases.

## Módulo Administrativo

Responsável pela gestão geral da plataforma.

#### Funcionalidades:

- Gerenciamento de usuários
- Monitoramento das atividades
- Configuração de parâmetros do sistema

#### Interfaces:

- Dashboard administrativo
- Painel de controle de usuários
- Configurações do sistema

#### Integrações:

- Integração com todos os outros módulos da plataforma
- Sistema de logs e auditoria

#### Padrões de Projeto Utilizados:

- **Facade**: utilizado para simplificar a comunicação com os diversos módulos da plataforma, fornecendo uma interface única para operações administrativas complexas que envolvem múltiplos sistemas (ex: atualização de usuário e sincronização de permissões).

## Módulo de Segurança e Privacidade

Responsável pela proteção dos dados e controle de acesso.

#### Funcionalidades:

- Autenticação segura
- Controle de acesso baseado em perfis
- Auditoria de ações na plataforma
- Backup e recuperação de dados

#### Interfaces:

- Configurações de segurança de conta
- Logs de acesso ao sistema

#### Integrações:

- Sistema de criptografia
- Mecanismos de detecção de atividades suspeitas
- Rotinas de backup automático


#### Padrões de Projeto Utilizados:

- **Proxy**: utilizado para proteger recursos sensíveis, interceptando requisições e verificando permissões de acesso antes de permitir operações na plataforma.
- **Singleton**: aplicado na configuração de serviços críticos como criptografia, autenticação e rotinas de backup, garantindo que apenas uma instância dos serviços sensíveis esteja ativa durante a execução da aplicação.
- **Observer**: usado para a auditoria de ações, notificando automaticamente o módulo de logs ou segurança sempre que uma operação relevante (login, alteração de dados, tentativa de acesso indevido) ocorre.