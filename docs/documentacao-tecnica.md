# Documentação Técnica — Labirinto Game

## 1. Identificação do projeto

**Instituição:** Universidade Tecnológica Federal do Paraná (UTFPR)

**Curso:** Engenharia de Software

**Disciplina:** Oficina de Integração 2

**Projeto:** Labirinto Game

**Ano:** 2026

### Integrantes

| Integrante | GitHub |
|---|---|
| João Marcos Araujo | @joaomarcosaa |
| Rômulo Augusto Custodio Souza | @RotyDPD |
| Gabriel Deroldo | @Deroldo-21 |
| Gabriel Sumida | Não informado |

## 2. Introdução

O Labirinto Game é uma aplicação web educacional desenvolvida
com o objetivo de auxiliar no aprendizado de comandos básicos
de movimentação, orientação espacial e raciocínio lógico.

A proposta inicial consistia na criação de uma ferramenta
visual para controlar um personagem utilizando comandos de
frente, trás, direita e esquerda.

Durante o desenvolvimento, o projeto evoluiu de um protótipo
bidimensional para um jogo tridimensional, com autenticação
de usuários, níveis de dificuldade crescente e armazenamento
do progresso individual.

A aplicação permite que o usuário controle um personagem
dentro de um labirinto, desviando de obstáculos até encontrar
a saída e desbloquear a próxima fase.

## 3. Objetivos

### 3.1. Objetivo geral

Desenvolver uma ferramenta educacional interativa que permita
ao usuário praticar comandos básicos de movimentação e
desenvolver o raciocínio lógico por meio da resolução de
labirintos.

### 3.2. Objetivos específicos

- Desenvolver uma interface interativa.
- Permitir o controle do personagem por teclado e botões.
- Implementar cadastro e autenticação de usuários.
- Disponibilizar autenticação utilizando conta Google.
- Desenvolver níveis com dificuldade progressiva.
- Armazenar o progresso individual dos jogadores.
- Validar as regras de movimentação e conclusão das fases.
- Utilizar testes automatizados para verificar funcionalidades.
- Aplicar práticas de versionamento e integração contínua.

## 4. Requisitos funcionais

| ID | Requisito | Descrição |
|---|---|---|
| RF01 | Cadastro e login | Permitir cadastro e autenticação por e-mail e senha. |
| RF02 | Login com Google | Permitir autenticação utilizando uma conta Google. |
| RF03 | Iniciar atividade | Permitir que o usuário inicie uma partida. |
| RF04 | Controle do personagem | Permitir comandos por teclado e botões. |
| RF05 | Exibir deslocamento | Atualizar visualmente a posição e orientação do personagem. |
| RF06 | Reiniciar atividade | Retornar o personagem à posição inicial da fase. |
| RF07 | Instruções | Apresentar orientações sobre os controles do jogo. |
| RF08 | Níveis | Disponibilizar fases com dificuldade crescente e desbloqueio progressivo. |
| RF09 | Progresso | Salvar e recuperar o progresso individual do usuário. |

A proposta inicial do RF08 também previa uma tela de seleção
de níveis. A versão descrita na documentação atual utiliza
progressão sequencial pela campanha. A disponibilidade da
tela de seleção deve ser confirmada na versão final.

## 5. Aspectos não funcionais

Além das funcionalidades, foram considerados aspectos
relacionados à qualidade e organização da aplicação.

| Aspecto | Descrição |
|---|---|
| Usabilidade | Interface com controles e instruções para orientar o jogador. |
| Segurança | Autenticação, armazenamento de senhas com hash e validação de sessões. |
| Manutenibilidade | Separação do código em módulos com responsabilidades específicas. |
| Testabilidade | Utilização de testes automatizados no frontend e backend. |
| Integridade | Validação dos comandos pelo servidor antes de salvar o progresso. |
| Persistência | Armazenamento dos usuários e resultados em banco de dados. |
| Compatibilidade | Execução em navegadores com suporte aos recursos gráficos utilizados. |

Esses aspectos descrevem características e decisões técnicas
do projeto, não constituindo uma nova especificação formal
de requisitos aprovada pela equipe.

## 6. Tecnologias utilizadas

| Tecnologia | Aplicação no projeto |
|---|---|
| HTML | Estrutura das páginas e elementos da interface. |
| CSS | Estilização e organização visual. |
| JavaScript | Controles, movimentação e comunicação com a API. |
| Three.js | Renderização do ambiente tridimensional. |
| WebGL 2 | Renderização gráfica no navegador. |
| Python | Desenvolvimento do backend. |
| Flask | Framework utilizado na API e entrega da interface. |
| SQLite | Armazenamento de usuários e progresso. |
| SQLAlchemy | Comunicação entre a aplicação e o banco de dados. |
| Werkzeug | Geração e verificação de hashes de senhas. |
| Google Identity Services | Autenticação utilizando conta Google. |
| google-auth | Validação das credenciais Google no servidor. |
| Pytest | Testes automatizados do backend. |
| Pytest-cov | Medição da cobertura de código. |
| Jest | Testes automatizados do JavaScript. |
| node:test | Testes de movimento visual e câmera. |
| Git | Controle de versão. |
| GitHub | Colaboração e armazenamento do código. |
| GitHub Actions | Integração contínua. |

## 7. Arquitetura do sistema

O sistema utiliza uma arquitetura em camadas, separando
a interface, as regras da aplicação e a persistência
dos dados.

Essa organização facilita a manutenção, a compreensão
do código e a implementação de testes automatizados.

### 7.1. Diagrama de arquitetura

```mermaid
flowchart TD
    U[Usuário]
    FE[Frontend - HTML, CSS e JavaScript]
    G[Renderização 3D - Three.js]
    API[Backend - Python e Flask]
    AUTH[Módulo de autenticação]
    GAME[Módulo de jogo]
    DB[(SQLite)]
    JSON[levels.json]
    GOOGLE[Serviço Google]

    U --> FE
    FE --> G
    FE <-->|HTTP e JSON| API
    API --> AUTH
    API --> GAME
    AUTH --> DB
    AUTH <--> GOOGLE
    GAME --> DB
    JSON --> GAME
```

### 7.2. Frontend

O frontend é responsável pela interação com o usuário,
apresentação das telas, controles do personagem e
renderização do ambiente tridimensional.

Também realiza a validação local dos movimentos,
permitindo uma resposta imediata durante a partida.

### 7.3. Backend

O backend foi desenvolvido em Python utilizando Flask.

É responsável pela autenticação, gerenciamento de sessões,
consulta das fases, validação dos comandos e armazenamento
do progresso dos jogadores.

Ao concluir uma fase, o frontend envia os comandos
executados para o backend, que verifica novamente o
caminho antes de registrar o resultado.

### 7.4. Banco de dados

O SQLite é utilizado para armazenar os usuários cadastrados
e os resultados obtidos em cada fase.

A comunicação com o banco é realizada por meio do
Flask-SQLAlchemy.

## 8. Estrutura do repositório

```text
oficina2/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── auth.py
│   │   ├── game.py
│   │   ├── models.py
│   │   ├── extensions.py
│   │   └── levels.json
│   ├── tests/
│   │   ├── test_auth.py
│   │   ├── test_google_auth.py
│   │   ├── test_game.py
│   │   ├── test_health.py
│   │   ├── test_movimentacao.py
│   │   ├── test_auth_adicional.py
│   │   └── test_pagina_inicial.py
│   └── requirements.txt
├── frontend/
│   ├── src/
│   ├── tests/
│   ├── vendor/
│   ├── index.html
│   └── package.json
├── docs/
├── imagens/
├── scripts/
├── .github/
│   └── workflows/
│       └── ci.yml
├── .gitignore
└── README.md
```

A estrutura apresentada destaca os principais arquivos
e diretórios utilizados no desenvolvimento.

## 9. Componentes do sistema

### 9.1. Componentes do backend

| Arquivo | Responsabilidade |
|---|---|
| main.py | Configuração e inicialização da aplicação Flask. |
| auth.py | Cadastro, login, logout e autenticação Google. |
| game.py | Validação de movimentos, fases e progresso. |
| models.py | Definição dos modelos do banco de dados. |
| extensions.py | Configuração da extensão SQLAlchemy. |
| levels.json | Definição dos dez mapas do jogo. |

### 9.2. Componentes do frontend

| Arquivo | Responsabilidade |
|---|---|
| index.html | Estrutura da interface e telas de autenticação. |
| game.js | Controle da partida e comunicação com o backend. |
| maze.js | Regras de movimentação e colisão. |
| scene3d.js | Construção e renderização do ambiente 3D. |
| scene-motion.mjs | Animação dos movimentos e controle da câmera. |
| game.css | Estilização dos elementos do jogo. |
| login-theme.css | Estilização das telas de autenticação. |

## 10. Modelagem do banco de dados

O banco de dados possui duas tabelas principais:
usuario e progresso.

### 10.1. Tabela usuario

| Campo | Descrição |
|---|---|
| id | Identificador do usuário. |
| nome | Nome do usuário. |
| email | E-mail utilizado na autenticação. |
| senha_hash | Hash da senha da conta local. |
| google_id | Identificador da conta Google. |
| criado_em | Data de criação da conta. |

### 10.2. Tabela progresso

| Campo | Descrição |
|---|---|
| id | Identificador do registro. |
| usuario_id | Identificador do usuário relacionado. |
| nivel_id | Identificador da fase concluída. |
| melhor_movimentos | Melhor quantidade de movimentos registrada. |

### 10.3. Relacionamento entre as tabelas

```mermaid
erDiagram
    USUARIO ||--o{ PROGRESSO : possui

    USUARIO {
        int id PK
        string nome
        string email UK
        string senha_hash
        string google_id
        datetime criado_em
    }

    PROGRESSO {
        int id PK
        int usuario_id FK
        int nivel_id
        int melhor_movimentos
    }
```

Um usuário pode possuir diversos registros de progresso.

A combinação entre usuario_id e nivel_id é única,
evitando registros duplicados para a mesma fase.

## 11. API da aplicação

A comunicação entre o frontend e o backend ocorre
por meio de requisições HTTP.

| Método | Endpoint | Finalidade |
|---|---|---|
| GET | / | Entregar a página inicial. |
| GET | /health | Verificar a disponibilidade da API. |
| POST | /auth/register | Cadastrar usuário. |
| POST | /auth/login | Autenticar usuário. |
| POST | /auth/logout | Encerrar sessão. |
| GET | /auth/me | Consultar usuário autenticado. |
| GET | /auth/google/config | Obter configuração do login Google. |
| POST | /auth/google | Validar credencial Google. |
| GET | /game/progress | Consultar progresso. |
| GET | /game/levels/{id} | Consultar uma fase. |
| POST | /game/levels/{id}/complete | Validar e registrar conclusão. |

Os movimentos individuais são processados no navegador.
O servidor recebe a sequência de comandos no momento
da conclusão da fase.

## 12. Funcionamento do jogo

Após realizar a autenticação, o usuário acessa o ambiente
tridimensional e controla um personagem dentro do labirinto.

Os comandos são executados utilizando as setas do teclado,
as teclas WASD ou os botões disponíveis na interface.

| Comando | Ação |
|---|---|
| Frente | Desloca o personagem para frente. |
| Trás | Desloca o personagem para trás. |
| Direita | Gira o personagem 90 graus à direita. |
| Esquerda | Gira o personagem 90 graus à esquerda. |
| Reiniciar | Retorna à posição inicial da fase. |
| M | Exibe ou oculta o minimapa. |

O objetivo é alcançar o portal de saída evitando paredes
e obstáculos.

Ao concluir uma fase, o servidor verifica os comandos
executados e libera a próxima fase após validar o resultado.

### 12.1. Fluxo de execução

```mermaid
flowchart TD
    A[Início] --> B[Cadastro ou login]
    B --> C[Consultar progresso]
    C --> D[Carregar fase liberada]
    D --> E[Executar comandos]
    E --> F{Alcançou a saída?}
    F -->|Não| E
    F -->|Sim| G[Enviar comandos ao servidor]
    G --> H{Caminho válido?}
    H -->|Não| I[Informar erro]
    I --> E
    H -->|Sim| J[Salvar progresso]
    J --> K{Última fase?}
    K -->|Não| L[Liberar próxima fase]
    L --> D
    K -->|Sim| M[Concluir campanha]
```

## 13. Níveis e dificuldade

O jogo possui dez fases com dificuldade crescente.

| Fase | Dimensão | Menor caminho |
|---|---|---:|
| 1 | 7 x 7 | 16 movimentos |
| 2 | 9 x 9 | 24 movimentos |
| 3 | 11 x 11 | 38 movimentos |
| 4 | 13 x 13 | 58 movimentos |
| 5 | 15 x 15 | 66 movimentos |
| 6 | 17 x 17 | 98 movimentos |
| 7 | 19 x 19 | 106 movimentos |
| 8 | 21 x 21 | 146 movimentos |
| 9 | 23 x 23 | 166 movimentos |
| 10 | 25 x 25 | 212 movimentos |

Os mapas são gerados de maneira determinística utilizando
busca em profundidade com retorno (DFS/backtracking).

A busca em largura (BFS) é utilizada para determinar
distâncias e selecionar metas alcançáveis.

As definições das fases são armazenadas no arquivo
levels.json.

## 14. Segurança e autenticação

A aplicação disponibiliza autenticação por e-mail e senha
e autenticação utilizando uma conta Google.

As senhas das contas locais são armazenadas utilizando
hash, evitando o armazenamento direto das senhas originais.

O backend utiliza sessões para identificar os usuários
autenticados.

As rotas relacionadas ao jogo exigem autenticação e
consultam apenas o progresso associado ao usuário da sessão.

O servidor também valida os comandos enviados pelo frontend,
evitando que uma fase seja registrada como concluída apenas
com base em uma informação enviada pelo navegador.

## 15. Organização do desenvolvimento

O projeto utiliza Git e GitHub para organizar o
desenvolvimento em equipe.

As atividades são representadas por issues, permitindo
registrar requisitos, tarefas, testes e entregas.

O planejamento inicial está disponível no backlog do
repositório.

A organização das atividades no GitHub contempla duas
sprints, com tarefas relacionadas à implementação das
funcionalidades, testes, qualidade e revisão das entregas.

Os registros de execução, responsáveis, datas e revisões
devem ser consultados nas respectivas issues e no quadro
de acompanhamento da equipe.

## 16. Testes automatizados

Foram utilizadas diferentes ferramentas de testes,
de acordo com os componentes da aplicação.

### 16.1. Backend

Os testes do backend utilizam Pytest e verificam:

- Cadastro e autenticação.
- Login com Google.
- Sessões de usuários.
- Disponibilidade da API.
- Regras de movimentação.
- Colisões e limites do mapa.
- Validação de fases.
- Persistência do progresso.
- Isolamento entre usuários.
- Entrega da página inicial.

### 16.2. Frontend

Os testes do frontend utilizam Jest e node:test.

São verificadas as regras de movimentação, geração dos
mapas, colisões, animações e comportamento da câmera.

A documentação anterior registra 17 testes Jest e
12 testes node:test executados com sucesso em 09/11/2026.

### 16.3. Evolução dos testes do backend

Durante a etapa de qualidade, foram implementados
18 novos testes automatizados.

| Arquivo adicionado | Quantidade de testes |
|---|---:|
| test_movimentacao.py | 12 |
| test_auth_adicional.py | 5 |
| test_pagina_inicial.py | 1 |
| Total | 18 |

## 17. Resultados e cobertura de código

A execução inicial do backend apresentou 36 testes
aprovados e cobertura de 96%.

Após a implementação dos novos testes, foram obtidos
os seguintes resultados:

| Indicador | Antes | Depois |
|---|---:|---:|
| Testes automatizados | 36 | 54 |
| Testes aprovados | 36 | 54 |
| Testes reprovados | 0 | 0 |
| Cobertura de instruções | 96% | 100% |
| Instruções cobertas | 213 | 223 |
| Instruções não cobertas | 10 | 0 |

A quantidade de testes do backend aumentou em 50%.

A cobertura final foi medida utilizando Pytest-cov.

Os resultados representam a cobertura de instruções
do backend, não a cobertura completa de todos os
comportamentos do sistema.

Para informações detalhadas, consulte:

[Testes Automatizados e Qualidade](testes-e-qualidade.md)

## 18. Integração contínua

O projeto utiliza GitHub Actions para executar testes
automatizados durante o processo de desenvolvimento.

O workflow está localizado em:

`.github/workflows/ci.yml`

As verificações são executadas em pushes e pull requests
relacionados à branch main, conforme a configuração
do repositório.

```mermaid
flowchart LR
    A[Desenvolvimento] --> B[Commit]
    B --> C[Push]
    C --> D[Pull Request]
    D --> E[Testes Backend]
    D --> F[Testes Frontend]
    E --> G{Verificações aprovadas?}
    F --> G
    G -->|Sim| H[Revisão e integração]
    G -->|Não| I[Correção]
    I --> A
```

O Pull Request #14 apresentou aprovação nas verificações
do backend e frontend e foi integrado à branch principal.

## 19. Contribuição individual

### Rômulo Augusto Custodio Souza

RA: 1478958

GitHub: @RotyDPD

Minha contribuição no projeto esteve relacionada à
implementação de testes automatizados e à documentação
técnica.

Inicialmente, realizei a configuração do ambiente local
e executei os testes existentes para conhecer o estado
do projeto.

Em seguida, analisei a cobertura de código e identifiquei
instruções que ainda não eram executadas pelos testes.

A partir dessa análise, desenvolvi 18 novos casos de teste,
distribuídos em três arquivos.

Após a implementação, executei novamente os testes e
obtive 54 casos aprovados e 100% de cobertura de
instruções do backend.

As alterações foram publicadas em uma branch separada
e integradas ao projeto por meio de um Pull Request.

| Registro | Informação |
|---|---|
| Branch | testes-romulo |
| Commit | 62a64b6 |
| Pull Request | #14 |
| Issues relacionadas | #11 e #13 |
| Arquivos adicionados | 3 |
| Linhas adicionadas | 195 |
| Novos testes | 18 |
| Cobertura final | 100% |
| Situação | Integrado à main |

Pull Request:

https://github.com/joaomarcosaa/oficina2/pull/14

## 20. Instalação e execução

### 20.1. Pré-requisitos

- Git.
- Python.
- Node.js 20 ou superior para os testes JavaScript.
- Navegador com suporte a WebGL 2.

### 20.2. Clonar o repositório

```bash
git clone https://github.com/joaomarcosaa/oficina2.git
cd oficina2
```

### 20.3. Configurar o backend no Windows

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 20.4. Executar a aplicação

```powershell
.\.venv\Scripts\python.exe -m flask --app app.main run --debug
```

A aplicação estará disponível localmente em:

http://127.0.0.1:5000/

O servidor Flask disponibiliza tanto a interface quanto
a API da aplicação.

### 20.5. Executar os testes do backend

Dentro do diretório backend:

```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

### 20.6. Executar a análise de cobertura

```powershell
.\.venv\Scripts\python.exe -m pip install pytest-cov
.\.venv\Scripts\python.exe -m pytest --cov=app --cov-report=term-missing
```

### 20.7. Executar os testes do frontend

A partir da raiz do repositório:

```powershell
cd frontend
npm ci
npm test
```

## 21. Limitações e melhorias futuras

A aplicação apresenta possibilidades de melhorias
em versões futuras:

- Ampliação dos testes de interface.
- Implementação de testes de ponta a ponta.
- Avaliação de desempenho.
- Avaliação de segurança.
- Medição de cobertura do frontend.
- Análise de cobertura de desvios condicionais.
- Ampliação das funcionalidades educacionais.
- Aprimoramento da navegação entre fases.

Atualmente, o progresso é armazenado por fase concluída.
A posição exata do personagem em uma tentativa
interrompida não é armazenada.

## 22. Considerações finais

O desenvolvimento do Labirinto Game permitiu aplicar
conceitos de desenvolvimento web, arquitetura de software,
banco de dados, autenticação, testes automatizados e
versionamento de código.

A evolução do protótipo inicial para um ambiente
tridimensional possibilitou a criação de uma ferramenta
educacional interativa com dez níveis de dificuldade.

A implementação dos testes adicionais contribuiu para
ampliar as verificações automatizadas do backend e
aumentar a cobertura de código.

O projeto também possibilitou a utilização de práticas
de desenvolvimento colaborativo, como issues, branches,
commits, pull requests e integração contínua.

## 23. Documentação complementar

- [Requisitos](requisitos.md)
- [Arquitetura](arquitetura.md)
- [Backlog](backlog.md)
- [Níveis](niveis.md)
- [Guia da versão atual](guia-versao-atual.md)
- [Guia de Git](guia-git.md)
- [Guia do protótipo](guia-apresentacao-prototipo.md)
- [Testes e qualidade](testes-e-qualidade.md)

## 24. Repositório do projeto

https://github.com/joaomarcosaa/oficina2