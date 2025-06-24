📁 Estrutura do Projeto - Sistema de Gerenciamento Escolar
```
.
├── app/                          # Camada de Aplicação
│   ├── Http/                     # Camada HTTP
│   │   └── Controllers/          # Controladores da API
│   │       ├── AlunoApi/         # Controladores de Alunos
│   │       │   ├── DeleteAlunoController.js    # Exclusão de alunos
│   │       │   ├── InsertAlunoController.js    # Cadastro de alunos
│   │       │   ├── SelectAlunoController.js    # Consulta de alunos
│   │       │   └── UpdateAlunoController.js    # Atualização de alunos
│   │       ├── AtividadesApi/    # Controladores de Atividades
│   │       │   ├── DeleteAtividadeController.js # Exclusão de atividades
│   │       │   ├── InsertAtividadeController.js # Cadastro de atividades
│   │       │   ├── SelectAtividadeController.js # Consulta de atividades
│   │       │   └── UpdateAtividadeController.js # Atualização de atividades
│   │       ├── PagamentosApi/    # Controladores de Pagamentos
│   │       │   ├── DeletePagamentoController.js # Exclusão de pagamentos
│   │       │   ├── InsertPagamentoController.js # Cadastro de pagamentos
│   │       │   ├── SelectPagamentoController.js # Consulta de pagamentos
│   │       │   └── UpdatePagamentoController.js # Atualização de pagamentos
│   │       ├── PresencasApi/     # Controladores de Presenças
│   │       │   ├── DeletePresencaController.js  # Exclusão de presenças
│   │       │   ├── InsertPresencaController.js  # Registro de presenças
│   │       │   ├── SelectPresencaController.js  # Consulta de presenças
│   │       │   └── UpdatePresencaController.js  # Atualização de presenças
│   │       ├── ProfessorApi/     # Controladores de Professores
│   │       │   ├── DeleteProfessorController.js # Exclusão de professores
│   │       │   ├── InsertProfessorController.js # Cadastro de professores
│   │       │   ├── SelectProfessorController.js # Consulta de professores
│   │       │   └── UpdateProfessorController.js # Atualização de professores
│   │       ├── TurmaApi/         # Controladores de Turmas
│   │       │   ├── DeleteTurmaController.js     # Exclusão de turmas
│   │       │   ├── InsertTurmaController.js     # Cadastro de turmas
│   │       │   ├── SelectTurmaController.js     # Consulta de turmas
│   │       │   └── UpdateTurmaController.js     # Atualização de turmas
│   │       └── ListPublic.js     # Controlador para listagem pública
│   └── Models/                   # Modelos de Dados (Sequelize)
│       ├── AlunoModel.js         # Modelo da entidade Aluno
│       ├── AtividadesModel.js    # Modelo da entidade Atividades
│       ├── PagamentosModel.js    # Modelo da entidade Pagamentos
│       ├── PresencasModel.js     # Modelo da entidade Presenças
│       ├── ProfessorModel.js     # Modelo da entidade Professor
│       └── TurmaModel.js         # Modelo da entidade Turma
├── bootstrap/                    # Inicialização da Aplicação
│   └── app.js                    # Configuração inicial do Express
├── config/                       # Configurações do Sistema
│   ├── constants.js              # Constantes globais da aplicação
│   ├── db.js                     # Configuração do banco de dados
│   ├── sequelize-relations.js   # Relacionamentos entre modelos
│   ├── sequelize.js              # Configuração do Sequelize ORM
│   └── swagger.js                # Configuração da documentação Swagger
├── docker/                       # Configurações Docker
│   ├── nginx/                    # Configurações do Nginx
│   │   ├── default.conf          # Configuração do servidor web
│   │   └── Dockerfile            # Dockerfile do Nginx
│   ├── node22-web/               # Configurações do Node.js
│   │   └── Dockerfile.dev        # Dockerfile de desenvolvimento
│   └── postgres/                 # Configurações do PostgreSQL
│       └── init/                 # Scripts de inicialização
│           └── init.sql          # Script SQL de criação das tabelas
├── Docs/                         # Documentação do Projeto
│   ├── DFD.pdf                   # Diagrama de Fluxo de Dados
│   ├── EXPLICACAO.md             # Explicação detalhada do projeto
│   └── MER.png                   # Modelo Entidade-Relacionamento
├── docs-swagger/                 # Documentação da API (Swagger)
│   ├── alunos.js                 # Documentação das rotas de alunos
│   ├── atividades.js             # Documentação das rotas de atividades
│   ├── pagamentos.js             # Documentação das rotas de pagamentos
│   ├── presencas.js              # Documentação das rotas de presenças
│   ├── professores.js            # Documentação das rotas de professores
│   ├── sistema.js                # Documentação das rotas do sistema
│   └── turmas.js                 # Documentação das rotas de turmas
├── public/                       # Arquivos Públicos
│   └── index.html                # Página inicial estática
├── routes/                       # Definição das Rotas
│   ├── api/                      # Rotas da API REST
│   │   ├── AlunoApi.js           # Rotas CRUD para alunos
│   │   ├── AtividadesApi.js      # Rotas CRUD para atividades
│   │   ├── PagamentosApi.js      # Rotas CRUD para pagamentos
│   │   ├── PresencasApi.js       # Rotas CRUD para presenças
│   │   ├── ProfessorApi.js       # Rotas CRUD para professores
│   │   └── TurmaApi.js           # Rotas CRUD para turmas
│   ├── api.js                    # Agregador das rotas da API
│   └── web.js                    # Rotas web e configuração do Swagger
├── .dockerignore                 # Arquivos ignorados pelo Docker
├── .env                          # Variáveis de ambiente
├── .env.example                  # Exemplo de variáveis de ambiente
├── .gitignore                    # Arquivos ignorados pelo Git
├── docker-compose.yml            # Orquestração dos containers Docker
├── Insomnia_Collection.yaml      # Coleção de testes para Insomnia
├── package-lock.json             # Lock das dependências npm
├── package.json                  # Dependências e scripts do projeto
├── readme.md                     # Documentação principal do projeto
└── server.js                     # Arquivo principal do servidor
```
