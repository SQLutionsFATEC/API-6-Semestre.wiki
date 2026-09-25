# DevOps – Testes de Integração

## 1. Objetivo

Este documento complementa a documentação existente de testes do projeto, descrevendo a implementação de DevOps realizada para o cartão **A6-24 - [DEVOPS] Integration Tests**.

O objetivo é definir um processo padronizado para execução de testes automatizados em ambientes isolados, geração de relatórios de testes e cobertura, execução automática por GitHub Actions e integração dos resultados com o SonarCloud.

A documentação existente de testes define os princípios de testes do projeto, as camadas de testes, convenções de nomenclatura, práticas de Code Review e comandos básicos. Esta seção concentra-se na infraestrutura e na automação necessárias para executar esses testes de forma consistente.

---

## 2. Escopo

A implementação da A6-24 abrange os seguintes componentes do projeto:

| Componente | Principais tecnologias | Solução de testes |
| --- | --- | --- |
| Backend | Django, Python, PostgreSQL | pytest, pytest-django, pytest-cov, Docker |
| Frontend | React, JavaScript/JSX | Vitest, React Testing Library, jsdom, V8 |
| CI/CD | GitHub Actions | Lint, testes, cobertura, build e análise automatizados |
| Qualidade de código | SonarCloud | Análise estática, cobertura e Quality Gate |

A implementação está distribuída entre os repositórios **API-6-Semestre-Backend** e **API-6-Semestre-Frontend**, que fazem parte do projeto principal **API-6-Semestre**.

---

## 3. Ambiente de Testes de Integração do Backend

### 3.1 Visão geral

O ambiente de testes de integração do Backend é executado em Docker e utiliza um banco de dados PostgreSQL isolado.

Esse ambiente evita que a suíte de testes dependa do banco de dados utilizado pelo desenvolvedor e fornece uma execução reproduzível tanto localmente quanto no CI/CD.

O ambiente é composto por dois serviços:

```text
postgres-test
      ↓
backend-test
```

O serviço `postgres-test` fornece o banco de dados PostgreSQL utilizado exclusivamente pelos testes.

O serviço `backend-test` executa as migrations do Django e a suíte de testes do Backend utilizando o banco de testes.

---

### 3.2 Configuração

O ambiente de testes é definido pelo arquivo:

```text
API-6-Semestre-Backend/deploy/docker-compose.test.yml
```

O container do Backend é configurado para utilizar:

```text
DB_NAME=api_test_db
DB_USER=postgres
DB_PASSWORD=<senha de teste>
DB_HOST=postgres-test
DB_PORT=5432
```

O serviço PostgreSQL possui um health check para garantir que o banco esteja disponível antes do início dos testes do Backend.

O ambiente de testes também disponibiliza os artefatos de Machine Learning utilizados pelos testes:

```text
docs/ml_etiqueta/artifacts/modelo_categorizacao_etiqueta.joblib
```

O diretório `docs` é montado no container de testes em modo somente leitura:

```yaml
- ../docs:/docs:ro
```

Essa configuração permite que os testes que utilizam o modelo de classificação tenham acesso ao artefato sem alterar seu conteúdo.

---

### 3.3 Execução local

A partir do repositório do Backend:

```bash
cd API-6-Semestre-Backend
```

Validar a configuração do Docker Compose:

```bash
docker compose -f deploy/docker-compose.test.yml config
```

Construir as imagens de teste:

```bash
docker compose -f deploy/docker-compose.test.yml build
```

Iniciar o banco de dados PostgreSQL de testes:

```bash
docker compose -f deploy/docker-compose.test.yml up -d --wait postgres-test
```

Executar a suíte de testes do Backend:

```bash
docker compose -f deploy/docker-compose.test.yml run --rm backend-test
```

Após a execução, remover containers, rede e volumes de teste:

```bash
docker compose -f deploy/docker-compose.test.yml down -v --remove-orphans
```

---

### 3.4 Migrations do banco de dados

Antes da execução dos testes, o container do Backend aplica automaticamente as migrations do Django:

```bash
python manage.py migrate --noinput
```

Esse processo garante que o banco de dados PostgreSQL de testes possua a estrutura necessária para a aplicação.

A execução das migrations ocorre antes do comando de testes definido no container.

O mecanismo de seed não faz parte do fluxo atual de testes de integração.

---

### 3.5 Execução dos testes e geração de relatórios

A suíte do Backend é executada com pytest, cobertura e geração de relatório em formato xUnit:

```bash
python -m pytest api/tests/ -v \
  --cov=api \
  --cov-config=.coveragerc \
  --cov-report=term-missing \
  --cov-report=xml:coverage.xml \
  --junitxml=test-results.xml
```

Os relatórios gerados são:

```text
django/coverage.xml
django/test-results.xml
```

O arquivo `coverage.xml` contém os dados de cobertura de código.

O arquivo `test-results.xml` contém os resultados da execução dos testes em formato xUnit.

Esses arquivos são artefatos gerados automaticamente e não devem ser versionados no repositório.

---

## 4. Testes Automatizados do Frontend

### 4.1 Visão geral

O Frontend segue o modelo de testes definido pela documentação existente do projeto e utiliza **Vitest** em conjunto com **React Testing Library**.

A implementação da A6-24 utiliza:

- Vitest;
- React Testing Library;
- jsdom;
- `@testing-library/jest-dom`;
- cobertura V8.

---

### 4.2 Configuração dos testes

O arquivo principal de configuração é:

```text
API-6-Semestre-Frontend/vitest.config.js
```

O ambiente de execução utilizado pelos testes é:

```text
jsdom
```

A cobertura é realizada utilizando o provider:

```text
V8
```

O arquivo de configuração do ambiente de testes é:

```text
API-6-Semestre-Frontend/src/test/setup.js
```

Esse arquivo configura as extensões do `jest-dom` utilizadas pelas asserções dos testes.

---

### 4.3 Componentes e páginas testados

A implementação da A6-24 possui testes automatizados para:

```text
DocumentItem
DocumentList
DocumentModal
Pagination
SearchBar
Home
```

Os testes seguem a convenção de nomenclatura utilizada pelo repositório:

```text
*.test.jsx
```

---

### 4.4 Execução local

A partir do repositório do Frontend:

```bash
cd API-6-Semestre-Frontend
```

Instalar as dependências:

```bash
npm ci
```

Executar os testes:

```bash
npm test
```

Executar os testes com cobertura:

```bash
npm run test:coverage
```

Executar o ESLint:

```bash
npm run lint
```

Executar o build de produção:

```bash
npm run build
```

---

### 4.5 Relatório de cobertura

A execução de cobertura gera o arquivo:

```text
coverage/lcov.info
```

O relatório LCOV é utilizado pelo SonarCloud para análise da cobertura do código JavaScript/JSX.

A configuração do caminho do relatório está definida em:

```text
sonar-project.properties
```

A configuração de cobertura dos testes está definida em:

```text
vitest.config.js
```

O diretório `coverage/` é gerado durante a execução dos testes e não deve ser versionado.

---

## 5. Automação com GitHub Actions

A implementação da A6-24 automatiza a execução dos testes por meio do GitHub Actions.

Os workflows são executados a partir de alterações nos repositórios e Pull Requests direcionados às branches de desenvolvimento definidas pelo projeto.

---

### 5.1 Workflow do Backend

O workflow relacionado à análise e aos testes do Backend está localizado em:

```text
API-6-Semestre-Backend/.github/workflows/sonar.yml
```

O fluxo de execução do Backend compreende:

```text
Checkout do repositório
        ↓
Construção do ambiente de testes
        ↓
Inicialização do PostgreSQL
        ↓
Execução das migrations
        ↓
Execução dos testes
        ↓
Geração dos relatórios
        ↓
Limpeza do ambiente Docker
        ↓
Análise do SonarCloud
```

O ambiente PostgreSQL é validado por health check antes da execução dos testes.

Quando o processo termina, o ambiente temporário de testes é removido.

---

### 5.2 Workflow de Build do Backend

O workflow:

```text
API-6-Semestre-Backend/.github/workflows/build.yml
```

é responsável pelas verificações de build e análise estática do Backend.

Entre as etapas estão:

```text
Configuração do Python
        ↓
Instalação das dependências
        ↓
Execução do Flake8
```

O workflow também é executado para Pull Requests direcionados às branches utilizadas pelo projeto.

---

### 5.3 Workflow do Frontend

O workflow do Frontend está localizado em:

```text
API-6-Semestre-Frontend/.github/workflows/ci-frontend.yml
```

O fluxo de execução é:

```text
Checkout do repositório
        ↓
Instalação das dependências
        ↓
Execução do ESLint
        ↓
Execução dos testes com cobertura
        ↓
Build de produção
        ↓
Validação do relatório LCOV
        ↓
Análise do SonarCloud
```

Esse processo permite verificar automaticamente falhas nos testes, problemas de lint, falhas de build e problemas de qualidade de código.

---

## 6. Integração com o SonarCloud

O SonarCloud complementa a execução dos testes automatizados com análise estática de código e informações de cobertura.

---

### 6.1 Backend

O Backend gera os seguintes relatórios:

```text
coverage.xml
test-results.xml
```

O SonarCloud utiliza o relatório de cobertura configurado em:

```properties
sonar.python.coverage.reportPaths=django/coverage.xml
```

O relatório de execução dos testes é configurado por:

```properties
sonar.python.xunit.reportPath=django/test-results.xml
```

O SonarCloud também reconhece as duas categorias de testes definidas pelo projeto:

```properties
sonar.tests=django/api/tests,django/api/tests_unit
sonar.test.inclusions=django/api/tests/**/*.py,django/api/tests_unit/**/*.py
```

Dessa forma:

```text
django/api/tests/
```

continua representando os testes que exercitam endpoints, banco de dados e fluxo HTTP, enquanto:

```text
django/api/tests_unit/
```

continua representando os testes unitários.

---

### 6.2 Frontend

O Frontend gera:

```text
coverage/lcov.info
```

O caminho utilizado pelo SonarCloud é configurado por:

```properties
sonar.javascript.lcov.reportPaths=coverage/lcov.info
```

---

### 6.3 Quality Gate

A análise do SonarCloud faz parte do processo automatizado de CI.

O **Quality Gate** adiciona uma etapa de validação da qualidade do código após a execução dos testes e da análise estática.

Um Pull Request não deve ser considerado totalmente validado quando os checks obrigatórios do CI ou do SonarCloud falham.

---

## 7. Diretrizes de Execução e Validação

### 7.1 Backend

O ambiente Docker Compose de testes deve ser utilizado para os testes de integração do Backend.

O banco de desenvolvimento não deve ser utilizado como banco dos testes de integração.

O PostgreSQL de testes deve estar disponível antes da execução da suíte.

As migrations devem ser aplicadas antes dos testes.

Após a execução, o ambiente deve ser removido:

```bash
docker compose -f deploy/docker-compose.test.yml down -v --remove-orphans
```

---

### 7.2 Frontend

As dependências devem ser instaladas com:

```bash
npm ci
```

A suíte de testes deve ser executada com:

```bash
npm test
```

Para validar a cobertura:

```bash
npm run test:coverage
```

Para validar o código:

```bash
npm run lint
```

Para validar o build:

```bash
npm run build
```

---

### 7.3 Code Review

Durante o Code Review, devem ser verificadas:

- nomenclatura clara dos testes;
- cobertura dos casos relevantes e casos de borda;
- existência de testes para a nova lógica;
- utilização da camada de testes apropriada;
- cobertura compatível com o código afetado;
- execução bem-sucedida dos checks de CI;
- execução bem-sucedida da análise do SonarCloud.

A documentação existente do projeto já define os critérios de Code Review e diferencia testes unitários de testes que exercitam endpoints, banco de dados ou comportamento de componentes.

---

## 8. Critérios de Validação

Uma alteração relacionada a testes é considerada validada quando:

- todos os testes obrigatórios passam;
- os relatórios necessários são gerados;
- o ESLint é executado sem erros;
- o build de produção é concluído com sucesso, quando aplicável;
- os workflows do GitHub Actions são concluídos com sucesso;
- a análise do SonarCloud é concluída com sucesso;
- o Quality Gate obrigatório é aprovado.

---

## 9. Resultados da Validação da A6-24

A implementação da A6-24 foi validada localmente utilizando os ambientes automatizados de testes do projeto.

### Backend

```text
42 testes
42 passaram
0 falhas
94% de cobertura
```

Também foram validados:

```text
PostgreSQL em container
Migrations do Django
Ambiente Docker Compose de testes
Modelo de Machine Learning utilizado pelos testes
coverage.xml
test-results.xml
Limpeza do ambiente Docker
```

### Frontend

```text
8 arquivos de teste
49 testes
49 passaram
0 falhas
93,13% de cobertura de statements
```

Também foram validados:

```text
npm ci
npm test
npm run test:coverage
npm run lint
npm run build
coverage/lcov.info
```

### CI/CD

A estrutura dos workflows de GitHub Actions foi validada durante a implementação da A6-24.

Os testes locais confirmaram a execução da suíte completa do Backend com 42 testes e da suíte do Frontend com 49 testes.

A validação dos checks remotos de GitHub Actions e SonarCloud deve ser realizada após cada atualização da branch e do Pull Request.

---

## 10. Manutenção

A infraestrutura de testes deve ser atualizada sempre que a estratégia de testes da aplicação ou o processo de CI/CD for alterado.

Alterações nos seguintes itens devem ser refletidas nesta documentação:

```text
Ambiente Docker de testes
Comandos de execução dos testes
Frameworks de testes
Configuração de cobertura
GitHub Actions
Configuração do SonarCloud
Localização dos relatórios
```

Relatórios de testes e artefatos de cobertura gerados durante a execução devem permanecer fora do versionamento quando definidos como artefatos temporários pelo projeto.

Esta documentação deve ser revisada sempre que o processo de testes for alterado, garantindo que o procedimento documentado permaneça compatível com a implementação atual.