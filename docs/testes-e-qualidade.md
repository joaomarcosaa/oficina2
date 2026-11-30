# Testes Automatizados e Qualidade de Software

## 1. Identificação

- Projeto: Labirinto Game
- Instituição: Universidade Tecnológica Federal do Paraná (UTFPR)
- Disciplina: Oficina de Integração 2

### Integrantes

- João Marcos Araujo
- Rômulo Augusto Custodio Souza
- Gabriel Deroldo

### Responsável pelos testes adicionais

Rômulo Augusto Custodio Souza (@RotyDPD)

## 2. Introdução

Este documento apresenta o processo de testes e avaliação da
qualidade do projeto Labirinto Game, uma aplicação web voltada
ao aprendizado de comandos básicos de movimentação por meio
de um personagem em um labirinto tridimensional.

O trabalho realizado teve como objetivo complementar os testes
automatizados existentes, identificar situações que ainda não
eram verificadas e aumentar a cobertura de código do backend.

## 3. Objetivos

- Verificar o funcionamento das funcionalidades do backend.
- Validar as regras de movimentação do personagem.
- Verificar o tratamento de comandos inválidos.
- Testar situações adicionais de autenticação.
- Verificar o tratamento de sessões inválidas.
- Validar a entrega da página inicial da aplicação.
- Aumentar a cobertura de código.
- Preservar os testes e funcionalidades existentes.
- Integrar os novos testes ao processo de integração contínua.

## 4. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Python | Desenvolvimento dos testes do backend |
| Pytest | Criação e execução dos testes automatizados |
| Pytest-cov | Medição da cobertura de código |
| SQLite | Banco de dados utilizado nos testes |
| Flask Test Client | Simulação de requisições HTTP |
| Visual Studio Code | Desenvolvimento e análise do código |
| Git | Controle de versão |
| GitHub | Armazenamento e integração das contribuições |
| GitHub Actions | Execução automatizada dos testes |

## 5. Análise inicial

Inicialmente, foi realizada uma análise dos arquivos de código
e dos testes existentes no projeto.

O backend possuía 36 testes automatizados, distribuídos entre
os seguintes arquivos:

| Arquivo | Responsabilidade |
|---|---|
| test_auth.py | Cadastro, login, sessão e logout |
| test_game.py | Fases, validação de caminhos e progresso |
| test_google_auth.py | Autenticação utilizando conta Google |
| test_health.py | Disponibilidade da API |

Todos os 36 testes existentes foram executados com sucesso.

Após essa execução, foi realizada uma análise de cobertura
para identificar instruções que ainda não eram executadas
durante os testes.

A cobertura inicial do backend era de 96%, com 10 instruções
não cobertas.

## 6. Metodologia de testes

Os testes foram desenvolvidos utilizando o framework Pytest.

A estratégia adotada consistiu em analisar os módulos da
aplicação, identificar situações ainda não verificadas e
implementar novos casos de teste.

Foram utilizados testes unitários para verificar regras
específicas e testes de integração para verificar o
comportamento das rotas HTTP e dos componentes do backend.

Os testes utilizam um banco SQLite em memória, evitando
alterações nos dados utilizados durante a execução normal
da aplicação.

A autenticação externa do Google é simulada nos testes
automatizados, evitando dependência de contas reais e
da disponibilidade do serviço externo.

## 7. Novos testes implementados

Foram adicionados três arquivos de testes ao backend,
totalizando 18 novos casos de teste.

### 7.1. test_movimentacao.py

Foram implementados 12 casos de teste relacionados às
regras de movimentação e validação do jogo.

Os cenários abrangem:

- Movimentação do personagem.
- Alterações de direção.
- Validação de comandos.
- Colisões com paredes.
- Limites do mapa.
- Validação de caminhos.
- Tratamento de situações inválidas.
- Validação de fases.

Esses testes complementam as verificações existentes
no módulo game.py.

### 7.2. test_auth_adicional.py

Foram implementados cinco casos de teste adicionais
relacionados à autenticação.

Os cenários abrangem:

- Tratamento de sessões inválidas.
- Situações adicionais de autenticação.
- Tratamento de erros.
- Verificação de comportamentos ainda não contemplados
  pelos testes originais.

Esses testes complementam as verificações existentes
no módulo auth.py.

### 7.3. test_pagina_inicial.py

Foi implementado um teste para verificar a entrega
da página inicial da aplicação pelo servidor Flask.

O teste verifica:

- Código de resposta HTTP 200.
- Tipo de conteúdo text/html.
- Presença da estrutura HTML na resposta.

Esse teste verifica a integração básica entre o servidor
e os arquivos do frontend, sem depender da abertura
de um navegador.

## 8. Relação com os requisitos funcionais

| Requisito | Funcionalidade | Verificação |
|---|---|---|
| RF01 | Cadastro e autenticação local | Testes de autenticação |
| RF02 | Autenticação com Google | Testes de credenciais e sessões |
| RF04 | Comandos de movimentação | Validação dos comandos |
| RF05 | Deslocamento do personagem | Regras de movimentação |
| RF08 | Níveis e dificuldade crescente | Validação e bloqueio de fases |
| RF09 | Persistência do progresso | Testes de conclusão e isolamento |

A tabela apresenta a relação entre os requisitos e as
verificações realizadas pelo conjunto de testes do projeto.

Os testes do backend não substituem a validação visual
das funcionalidades executadas no navegador.

## 9. Execução dos testes

Para executar os testes no Windows PowerShell, a partir
da raiz do repositório:

```powershell
cd backend
.\.venv\Scripts\Activate.ps1
python -m pytest -v
```

Caso o ambiente virtual ainda não esteja configurado:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Para instalar a ferramenta de cobertura:

```powershell
python -m pip install pytest-cov
```

Para executar os testes com análise de cobertura:

```powershell
python -m pytest --cov=app --cov-report=term-missing
```

## 10. Resultados obtidos

Após a implementação dos novos testes, todos os casos
foram executados novamente.

| Indicador | Antes | Depois |
|---|---:|---:|
| Testes automatizados | 36 | 54 |
| Testes aprovados | 36 | 54 |
| Testes reprovados | 0 | 0 |
| Cobertura do backend | 96% | 100% |
| Instruções cobertas | 213 | 223 |
| Instruções não cobertas | 10 | 0 |

A quantidade de testes automatizados aumentou em 50%.

Todos os testes originais foram preservados e continuaram
funcionando após a inclusão dos novos casos.

## 11. Cobertura final por módulo

| Módulo | Cobertura |
|---|---:|
| auth.py | 100% |
| game.py | 100% |
| main.py | 100% |
| extensions.py | 100% |
| models.py | 100% |
| Total do backend | 100% |

O resultado demonstra que todas as instruções consideradas
pela ferramenta de cobertura foram executadas durante
os testes automatizados.

Entretanto, atingir 100% de cobertura de instruções não
significa que todos os comportamentos possíveis foram
testados ou que a aplicação esteja completamente livre
de defeitos.

## 12. Integração contínua

O projeto utiliza GitHub Actions para executar verificações
automatizadas do backend e do frontend.

Após a publicação dos novos testes, foi criado o Pull
Request #14 para integrar as alterações à branch principal.

As verificações realizadas pelo GitHub Actions apresentaram
os seguintes resultados:

| Verificação | Resultado |
|---|---|
| CI / backend | Aprovado |
| CI / frontend | Aprovado |
| Conflitos de integração | Nenhum detectado |

Após a aprovação do líder do grupo, o Pull Request foi
integrado à branch main.

A cobertura de 100% foi medida localmente. A aprovação
do CI confirma a execução bem-sucedida das verificações
configuradas no repositório.

## 13. Versionamento e contribuição individual

| Informação | Registro |
|---|---|
| Autor | Rômulo Augusto Custodio Souza |
| Usuário GitHub | RotyDPD |
| Branch | testes-romulo |
| Commit | 62a64b6 |
| Pull Request | #14 |
| Issues relacionadas | #11 e #13 |
| Arquivos adicionados | 3 |
| Linhas adicionadas | 195 |
| Linhas removidas | 0 |
| Situação | Integrado à main |

Mensagem do commit:

`test: amplia cobertura do backend com 18 novos testes automatizados`

Pull Request:

https://github.com/joaomarcosaa/oficina2/pull/14

A contribuição foi desenvolvida em uma branch separada,
preservando a estabilidade da branch principal durante
a implementação dos testes.

## 14. Evidências

As imagens a seguir apresentam as etapas realizadas durante
o desenvolvimento dos testes automatizados, desde a análise
inicial até a integração das alterações ao projeto.

### 14.1. Execução inicial dos testes

Inicialmente, foram executados os 36 testes existentes
no backend. Todos foram aprovados.

![Execução inicial](evidencias/01_testes_antes_das_alteracoes.png)

### 14.2. Análise inicial de cobertura

A análise apresentou cobertura de 96%, com 10 instruções
ainda não cobertas pelos testes existentes.

![Cobertura inicial](evidencias/02_cobertura_antes_das_alteracoes.png)

### 14.3. Implementação dos testes de movimentação

Foram implementados inicialmente nove testes relacionados
à movimentação, rotação, colisões, limites do mapa e
validação dos comandos.

![Testes de movimentação](evidencias/03_testes_movimentacao.png)

### 14.4. Execução após os testes de movimentação

Após a inclusão dos primeiros nove testes, o backend
passou a possuir 45 testes aprovados.

A cobertura do módulo game.py atingiu 99%.

![Cobertura após movimentação](evidencias/04_cobertura_apos_testes_movimentacao.png)

### 14.5. Cobertura completa do módulo game.py

Com a implementação de mais três casos de teste,
o módulo game.py atingiu 100% de cobertura de instruções.

O total passou para 48 testes aprovados.

![Cobertura do módulo game](evidencias/05_cobertura_completa_game.png)

### 14.6. Testes adicionais de autenticação

Foram implementados cinco casos de teste relacionados
à ausência de credenciais, sessões com usuários
inexistentes e tratamento de erros de integridade
durante o cadastro com Google.

![Testes de autenticação](evidencias/06_testes_autenticacao.png)

### 14.7. Cobertura após os testes de autenticação

Após a inclusão dos testes de autenticação, o módulo
auth.py atingiu 100% de cobertura de instruções.

O backend passou a possuir 53 testes aprovados e
99% de cobertura total.

![Cobertura após autenticação](evidencias/07_cobertura_apos_autenticacao.png)

### 14.8. Resultado final

Foi implementado um último teste para verificar
a entrega da página inicial da aplicação.

Com isso, foram obtidos 54 testes aprovados e
100% de cobertura das 223 instruções do backend.

![Cobertura final](evidencias/08_cobertura_final_100_porcento.png)

### 14.9. Arquivos adicionados ao repositório

A contribuição foi organizada em três novos arquivos
de testes, publicados na branch testes-romulo.

![Contribuição no GitHub](evidencias/09_contribuicao_github.png)

### 14.10. Criação do Pull Request

Foi criado o Pull Request #14 para integrar os
18 novos testes automatizados à branch principal.

A contribuição adicionou 195 linhas de código,
sem remover linhas existentes.

![Pull Request](evidencias/10_pull_request.png)

### 14.11. Validação pelo GitHub Actions

As verificações automatizadas do backend e do
frontend foram executadas com sucesso.

Também não foram identificados conflitos com
a branch principal.

![Validação do GitHub Actions](evidencias/11_validacao_github_actions.png)

### 14.12. Integração à branch principal

Após a execução bem-sucedida das verificações,
o líder do grupo realizou a integração das alterações
à branch main.

O Pull Request foi concluído e encerrado com sucesso.

![Merge concluído](evidencias/12_merge_concluido.png)

### 14.13. Resumo da evolução

| Etapa | Testes aprovados | Cobertura total | Instruções não cobertas |
|---|---:|---:|---:|
| Análise inicial | 36 | 96% | 10 |
| Primeiros testes de movimentação | 45 | 96% | 8 |
| Complementação dos testes de jogo | 48 | 97% | 7 |
| Testes de autenticação | 53 | 99% | 1 |
| Teste da página inicial | 54 | 100% | 0 |

Os resultados demonstram a evolução das verificações
automatizadas durante o desenvolvimento da atividade.

## 15. Limitações e melhorias futuras

Apesar dos resultados obtidos, existem possibilidades
de ampliação das verificações de qualidade:

- Testes de interface utilizando um navegador.
- Testes de ponta a ponta.
- Testes de desempenho.
- Testes de segurança.
- Medição de cobertura do frontend.
- Análise de cobertura de desvios condicionais.
- Validação manual da autenticação real com Google.

Essas atividades são propostas de melhoria e não fazem
parte dos resultados de cobertura apresentados neste
documento.

## 16. Considerações finais

Durante o desenvolvimento desta atividade, realizei uma
análise dos testes existentes e dos módulos responsáveis
pela autenticação, movimentação e funcionamento do backend.

A partir dessa análise, identifiquei situações que ainda
não eram verificadas e implementei 18 novos testes
automatizados.

Com a inclusão desses testes, a quantidade de casos passou
de 36 para 54, representando um aumento de 50%. A cobertura
de instruções do backend passou de 96% para 100%.

Além dos resultados obtidos localmente, a contribuição
foi submetida ao processo de integração contínua do
GitHub Actions e aprovada pelo líder do grupo.

O trabalho contribuiu para ampliar as verificações
automatizadas, melhorar a capacidade de identificar
regressões e facilitar futuras manutenções no projeto.