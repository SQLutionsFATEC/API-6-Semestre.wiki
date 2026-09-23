# Processo de Continuous Integration (CI) | SQLutions

## Introdução

Este documento detalha o papel e as responsabilidades operacionais de **Continuous Integration (CI)** dentro da equipe SQLutions, descrevendo o fluxo de execução das verificações automáticas, as tecnologias empregadas, os critérios de aceite e os procedimentos de validação.

---

## 1. Dimensão: Processo

### 1.1 Fluxo de Trabalho
* **Descrição da Rotina:**
  A integração contínua tem como objetivo identificar falhas antes que alterações sejam integradas ao projeto. O processo é executado automaticamente por workflows independentes para frontend e backend, em ambientes temporários `ubuntu-latest`.

  * **Frontend:** o workflow instala as dependências com `npm ci`, executa `npm run lint` e realiza o build com `npm run build`. Após a aprovação dessas etapas, é realizada a análise no SonarCloud.
  * **Backend — lint:** as dependências Python são instaladas e o código é verificado com Flake8.
  * **Backend — testes e análise de qualidade:** é iniciado um PostgreSQL temporário, o Django aplica as migrações na base de teste e os testes são executados com `manage.py test`. Em seguida, é gerado o arquivo `django/coverage.xml` e realizada a análise no SonarCloud. Esse fluxo é independente do workflow de lint.

  Os workflows são acionados conforme os eventos configurados para cada um. Pull requests acionam as verificações na abertura, na atualização dos commits e na reabertura. O workflow de Sonar do backend também possui execução semanal, aos sábados às 02h UTC, equivalente às sextas-feiras às 23h em São Paulo (UTC−3).

---

### 1.2 Tecnologias Empregadas
* **Inventário de Ferramentas:**
  * GitHub Actions
  * Node.js 22
  * `npm`
  * Python 3.12
  * Flake8
  * Coverage.py
  * Django
  * PostgreSQL 15
  * `pg_isready`
  * SonarCloud
  * GitHub Secrets e `GITHUB_TOKEN`

* **Propósito de Uso:**
  * **GitHub Actions:** executa automaticamente os workflows de integração contínua em ambientes temporários.
  * **Node.js e npm:** fornecem o ambiente e o gerenciamento de dependências necessários para as verificações do frontend.
  * **Python, Flake8 e Coverage.py:** fornecem o ambiente, a análise estática e a geração das informações de cobertura utilizadas nas verificações do backend.
  * **Django:** executa os testes automatizados do backend e aplica as migrações necessárias na base de testes.
  * **PostgreSQL:** fornece a base de dados temporária utilizada durante os testes do backend.
  * **`pg_isready`:** verifica se o PostgreSQL está pronto para receber as operações dos testes.
  * **SonarCloud:** realiza a análise de qualidade do código.
  * **Secrets e tokens do GitHub:** permitem o uso de credenciais e autenticação sem expor tokens diretamente nos workflows.

* **Por que foram escolhidas:**
  As tecnologias permitem automatizar as principais verificações antes da integração das alterações. O processo combina análise estática, build, testes automatizados, cobertura de testes e análise de qualidade, reduzindo a necessidade de validações manuais repetitivas. O uso de ambientes temporários também permite que as verificações sejam executadas de forma isolada.

* **Critérios de Aceite:**
  * As dependências e ferramentas necessárias devem estar configuradas nos respectivos projetos.
  * O frontend deve possuir `package.json` e `package-lock.json`, utilizando Node.js 22.
  * O backend deve possuir Python 3.12, `django/requirements.txt`, Flake8 e Coverage.py.
  * O banco de testes deve utilizar PostgreSQL 15 em `localhost:5432` e estar disponível antes da execução dos testes.
  * As variáveis `DB_HOST`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` e `DJANGO_SECRET_KEY` devem estar definidas no workflow com valores de teste.
  * O SonarCloud deve estar configurado em `sonar-project.properties` e o secret `SONAR_TOKEN` deve estar cadastrado em **Settings → Secrets and variables → Actions**.
  * Os tokens devem permanecer armazenados como secrets e as credenciais de teste não devem ser reutilizadas em produção.

---

### 1.3 Entrega e Implementação
* **Descrição do Fechamento:**
  A atividade de integração contínua é considerada concluída após a execução das etapas previstas no workflow correspondente. Falhas em uma etapa interrompem o respectivo job. No frontend, execuções anteriores da mesma referência Git são canceladas e cada job possui limite de 10 minutos.

  Os resultados ficam disponíveis nos logs da aba **Actions** do GitHub, enquanto as métricas de qualidade ficam disponíveis no SonarCloud. Os workflows realizam as verificações e análises previstas, mas não executam deploy.

* **Critérios de Aceite da Entrega:**
  * As etapas previstas para o respectivo workflow devem ser executadas sem falhas.
  * O frontend deve concluir lint e build antes da análise no SonarCloud.
  * O backend deve concluir as verificações de lint, quando aplicáveis, e os testes automatizados com a base de testes disponível.
  * O arquivo `django/coverage.xml` deve ser gerado pelo workflow de testes e Sonar do backend.
  * Os resultados das execuções devem permanecer rastreáveis nos logs do GitHub Actions.
  * As métricas de análise de qualidade devem estar disponíveis no SonarCloud quando a análise for executada.
  * Os checks obrigatórios para merge devem ser definidos na proteção das branches, pois os workflows não aguardam o resultado do Quality Gate.
  * Quando o `SONAR_TOKEN` não estiver disponível, o frontend deve apenas pular a análise com um aviso; o backend não possui esse tratamento.

---

### 1.4 Procedimentos de Teste e Validação
* **Descrição da Checagem:**
  A validação é realizada automaticamente pelos workflows de integração contínua. No frontend, são executados o lint e o build. Não são executados testes automatizados nem é medida cobertura de testes nesse workflow.

  No backend, o lint é realizado com Flake8 em um workflow independente. O workflow de testes e Sonar inicia um PostgreSQL temporário, verifica sua disponibilidade com `pg_isready`, aplica as migrações do Django, executa os testes com `manage.py test`, gera `django/coverage.xml` e envia a análise ao SonarCloud.

  Falhas nas etapas interrompem o respectivo job, permitindo identificar problemas antes da integração das alterações. O acompanhamento dos resultados é feito pelos logs na aba **Actions** do GitHub e pelas métricas apresentadas no SonarCloud.