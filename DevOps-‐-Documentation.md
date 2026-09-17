> **Diretrizes: O que Deve Ser Documentado Nesta Seção**
>
> Esta área é dedicada a explicar o papel técnico de uma função específica (Database, CI/CD, Infraestrutura, etc.) dentro do ecossistema de DevOps da equipe. O foco aqui é a automação, integração contínua, entrega contínua e a estabilidade técnica.
> 
> A documentação deve sempre registrar os parâmetros essenciais para o funcionamento do ambiente, tais como:
> - **Automação e Pipelines:** Configurações necessárias e requisitos técnicos para manter integrações e deploys operando de forma contínua.
> - **Confiabilidade:** Controles que asseguram a disponibilidade, observabilidade e resiliência dos sistemas.
> - **Segurança e Acessos:** Padrões mínimos de segurança, gestão de permissões e políticas do ambiente.
> - **Infraestrutura e Monitoramento:** Condições indispensáveis para manter a operação saudável, incluindo alertas, logs e gestão de recursos.
> 
> **Em resumo:** esta seção detalha os requisitos e parâmetros técnicos que garantem que a função contribua para um ambiente automatizado, estável e seguro.
>
> <br/>

---

# Template de DevOps – [Nome da Prática/Função] | SQLutions

## Introdução
Este documento estabelece os parâmetros e requisitos técnicos de **[Nome da Função – ex: Database, CI/CD, Monitoramento]** dentro da dimensão de DevOps da equipe SQLutions.

---

## 1. Dimensão: DevOps

### 1.1 Visão Geral do Ambiente
* **Objetivo:**
  [Descreva o papel desta função no contexto de DevOps. Como ela contribui para manter os sistemas da equipe operando de forma contínua, automatizada e segura?]

---

### 1.2 Parâmetros e Condições de Funcionamento
* **Requisitos Técnicos:**
  [Mapeie as configurações, infraestrutura e condições essenciais para que esta função opere corretamente (ex: variáveis de ambiente, acessos, limites de recursos, etc.).]

* **Políticas de Automação e Segurança:**
  [Descreva as regras aplicadas para garantir a estabilidade e segurança (ex: quem tem permissão para aprovar PRs, como são geridos os segredos, quais alertas devem estar ativos).]

---

# Continuous Integration (CI) | SQLutions

## Introdução

A integração contínua (CI) do utiliza o GitHub Actions para verificar o código automaticamente. Ela executa análise estática, build do frontend, testes do backend e análise de qualidade no SonarCloud.

---

## 1. Dimensão: DevOps

### 1.1 Visão Geral do Ambiente

**Objetivo:** identificar falhas antes de integrar alterações ao projeto. Frontend e backend possuem workflows próprios, executados em ambientes temporários `ubuntu-latest`.

**Funcionamento:**

- **Frontend:** instala dependências com `npm ci`, executa `npm run lint` e `npm run build`. Se essas etapas passarem, realiza a análise no SonarCloud.
- **Backend — lint:** instala as dependências Python e verifica o código com Flake8.
- **Backend — testes e Sonar:** inicia um PostgreSQL temporário, executa testes com `manage.py test`, gera `django/coverage.xml` e envia a análise ao SonarCloud. O Django aplica as migrações na base de teste. Esse workflow é independente do lint.

| Workflow | Gatilhos |
| --- | --- |
| Frontend — `.github/workflows/ci-frontend.yml` | Push em `main` ou `develop-*`; PR com esses destinos; execução manual |
| Backend — `.github/workflows/build.yml` | PR para `main`, `develop-1`, `develop-2` ou `develop-3` |
| Backend — `.github/workflows/sonar.yml` | Push nessas quatro branches; PR para qualquer branch; execução semanal |

Os PRs acionam os workflows na abertura, atualização dos commits e reabertura. A execução semanal do Sonar do backend ocorre sábado às 02h UTC, equivalente a sexta-feira às 23h em São Paulo (UTC−3).

---

### 1.2 Parâmetros e Condições de Funcionamento

**Requisitos técnicos:**

- **Frontend:** Node.js 22, `package.json` e `package-lock.json`.
- **Backend:** Python 3.12, `django/requirements.txt`, Flake8 e Coverage.py.
- **Banco de testes:** PostgreSQL 15 em `localhost:5432`, com verificação de prontidão por `pg_isready`.
- **Variáveis do backend:** `DB_HOST`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` e `DJANGO_SECRET_KEY`, definidas no workflow com valores de teste.
- **SonarCloud:** projeto configurado em `sonar-project.properties` e secret `SONAR_TOKEN` cadastrado em **Settings → Secrets and variables → Actions**. O `GITHUB_TOKEN` é fornecido automaticamente.

**Automação e segurança:**

- Falhas nas etapas interrompem o respectivo job. O frontend cancela execuções anteriores da mesma referência Git e limita cada job a 10 minutos.
- Tokens devem permanecer em secrets; credenciais de teste não devem ser reutilizadas em produção.
- Sem `SONAR_TOKEN`, o frontend pula a análise com um aviso. O backend não possui esse tratamento.
- Os workflows não aguardam o resultado do Quality Gate. Os checks obrigatórios para merge devem ser definidos na proteção das branches.

**Acompanhamento:** os logs ficam na aba **Actions** do GitHub e as métricas no SonarCloud. O frontend verifica lint e build, mas não executa testes automatizados ou mede cobertura. Os workflows não realizam deploy.
