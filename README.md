# Desafio: Pipeline CI/CD Completo com GitHub Actions

## OBJETIVO

Construir uma pipeline de CI/CD profissional utilizando GitHub Actions para uma
API Python simples, integrando testes unitários, análise de segurança estática
(SAST), build de imagem Docker e publicação no Docker Hub — tudo seguindo o
fluxo de trabalho GitFlow

### Organização de diretórios

Os códigos necessários estão disponíveis no GitHub e organizados da seguinte forma:

- app/ → código da API.
• tests/ → testes automatizados da aplicação.
• .github/workflows/ → configurações das pipelines de CI/CD.
• Dockerfile → configuração para criação da imagem Docker.
• requirements.txt → dependências do projeto.
• [README.md](http://readme.md/) → documentação do projeto.
• .gitignore → arquivos e diretórios ignorados pelo Git.

PRINCIPAIS ARQUIVOS

- app/main.py → implementação da API e seus endpoints.
• tests/test_main.py → testes dos endpoints.
• .github/workflows/ci.yml → pipeline de integração contínua.
• .github/workflows/cd.yml → pipeline de entrega contínua.
• Dockerfile → criação da imagem Docker.

### COMANDOS

Execute os comandos abaixo a partir da raiz do projeto:

```jsx
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000
pytest tests/ -v
```

### Execução Local e Resultado Esperado

Após executar a aplicação localmente, ao realizar uma requisição GET para [http://localhost:8000](http://localhost:8000/), a API deve retornar a mensagem “Hello World - CloudOps Pipeline!”, indicando que a aplicação está online.

![image.png](imagens/image.png)

É esperado que os 4 testes sejam executados com sucesso, apresentando a mensagem: “4 passed”

![image.png](imagens/image%201.png)

### Semgrep - Analise de segurança

O comando realiza a análise dos arquivos presentes na pasta `app/`, verificando possíveis vulnerabilidades e problemas de segurança no código.

É esperado que a análise seja concluída sem identificar vulnerabilidades, conforme apresentado na imagem a seguir.

![image.png](imagens/image%202.png)

### Execução em Docker

Para criar e executar a aplicação em um container Docker, execute os comandos a partir da pasta principal do projeto: (Onde está o Dockerfile)

```jsx
docker build -t cloudops-api .
docker images 
docker run --name cloudops-api-container -p 8000:8000 cloudops-api
```

![image.png](imagens/image%203.png)

### **Pipeline de CI/CD**

Os arquivos de CI e CD ficam dentro da pasta `.github/workflows/` e são clonados automaticamente junto com o restante do projeto.

 O arquivo `.github/workflows/ci.yml` é responsável pela integração contínua (CI), sendo executado em Pull Requests para as branches `develop` e `main`. Ele instala as dependências, executa os testes com `pytest tests/ -v` e realiza a análise de segurança com o Semgrep utilizando o ruleset `p/python`. 

Já o arquivo `.github/workflows/cd.yml` é responsável pela entrega contínua (CD) e é executado após um `push` na branch `main`. Nesse processo, é realizado o login no Docker Hub, o build da imagem Docker e sua publicação utilizando as tags `latest` e o SHA do commit.

#### ci.yml

```jsx
name: CI

on:
  pull_request:
    branches:
      - develop
      - main

jobs:
  test:
    name: Testes unitários
    runs-on: ubuntu-latest

    steps:
      - name: Checkout do código
        uses: actions/checkout@v4

      - name: Configurar Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Instalar dependências
        run: pip install -r requirements.txt

      - name: Rodar testes com pytest
        run: PYTHONPATH=. pytest tests/ -v

  sast:
    name: Análise de segurança (Semgrep)
    runs-on: ubuntu-latest

    steps:
      - name: Checkout do código
        uses: actions/checkout@v4

      - name: Rodar Semgrep
        uses: semgrep/semgrep-action@v1
        with:
          config: p/python
```

O código cria uma Action chamada `CI` com `name: CI`. A execução é definida por `on: pull_request`, direcionada às branches `develop` e `main` por meio de `branches: - develop - main`. São definidos dois jobs: `test` e `sast`. O job `test`, definido como `name: Testes unitários`, utiliza `runs-on: ubuntu-latest`, realiza o checkout do código com `actions/checkout@v4`, configura o Python 3.11 com `actions/setup-python@v5`, instala as dependências com `pip install -r requirements.txt` e executa os testes automatizados localizados no diretório `tests/` com `PYTHONPATH=. pytest tests/ -v`, utilizando o framework Pytest e exibindo detalhadamente o resultado de cada teste. O job `sast`, definido como `name: Análise de segurança (Semgrep)`, também utiliza `ubuntu-latest`, realiza o checkout do código e executa o Semgrep com `semgrep/semgrep-action@v1`, utilizando `config: p/python` para analisar o código Python.

#### cd.yml

```jsx
name: CD

on:
  push:
    branches:
      - main

jobs:
  build-and-push:
    name: Build e push da imagem Docker
    runs-on: ubuntu-latest
    steps:
      - name: Checkout do código
        uses: actions/checkout@v4

      - name: Login no Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build e push com tags latest e SHA
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/cloudops-api:latest
            ${{ secrets.DOCKERHUB_USERNAME }}/cloudops-api:${{ github.sha }}
```

O código cria uma Action chamada `CD` com `name: CD`. A execução é definida por `on: push`, direcionada à branch `main` por meio de `branches: - main`. O job `build-and-push`, definido como `name: Build e push da imagem Docker`, utiliza `runs-on: ubuntu-latest` e realiza o checkout do código com `actions/checkout@v4`. Em seguida, o `docker/login-action@v3` realiza o login no Docker Hub utilizando `secrets.DOCKERHUB_USERNAME` e `secrets.DOCKERHUB_TOKEN`. Por fim, o `docker/build-push-action@v6` realiza o build da imagem a partir do diretório atual com `context: .`, publica a imagem com `push: true` e cria duas tags: `latest`, que identifica a versão mais recente, e `${{ github.sha }}`, que identifica o commit responsável pela versão publicada.

### Configuração das Variáveis do Docker Hub no GitHub

Você precisa configurar **dois Secrets no GitHub** para permitir que o GitHub Actions acesse o Docker Hub:

1. No Docker Hub, gere um **Personal Access Token** com permissão **Read & Write**.
2. No GitHub, acesse **Settings → Secrets and variables → Actions → New repository secret**.
3. Crie:
    - `DOCKERHUB_USERNAME` → seu usuário do Docker Hub.
    - `DOCKERHUB_TOKEN` → o token gerado no Docker Hub.
4. Com isso, o **GitHub Actions poderá fazer login no Docker Hub e enviar as imagens Docker**.

### Proteção da branch main

Protegendo a branch main → Acesse as **Settings** (Configurações) do seu repositório. Clique em **Branches** no menu lateral esquerdo. Em *Branch protection rules*, clique no botão **Add rule**. Em *Branch name pattern*, digite exatamente `main`.

![image.png](imagens/image%204.png)

### Estratégia de branching (GitFlow)

O projeto terá:

- `main` → branch de produção
- `develop` → branch de desenvolvimento
- `feature/nome-da-feature` → branch para criar uma nova funcionalidade

## Fluxo de trabalho

```jsx
git branch                                      → Verificar em qual branch estou.

git checkout -b develop                         → Criar a branch develop.
git push -u origin develop                      → Enviar a develop para o GitHub.

git checkout develop                            → Acessar a develop.
git pull origin develop                         → Atualizar a develop.
git checkout -b feature/nome-da-feature         → Criar nova feature a partir da develop

git status                                        → Verificar os arquivos modificados.
git add arquivo-modificado                        → Adicionar os arquivos alterados.
git commit -m "feat: descricao da funcionalidade" → Registrar as alterações.

git push -u origin feature/nome-da-feature        → Enviar a feature para o GitHub.

gh pr create --base develop --head feature/nome-da-feature 
--title "Titulo do PR" --body "Descricao das alteracoes"
                                                → Criar o Pull Request para a develop.

git checkout develop                            → Voltar para a develop após o merge.
git pull origin develop                         → Atualizar a develop com as alterações.
```

## Quando finalizar o desenvolvimento

Quando tudo estiver pronto e for necessário enviar para produção, criar um Pull Request da `develop` para a `main`:

```
gh pr create --base main --head develop --title "Merge develop into main" --body "CI/CD completo"

gh pr merge --merge -> Mesclar o Pull Request:
```

### Importante

Cada `feature` entra primeiro na `develop` por Pull Request.

Depois, quando a `develop` estiver pronta, ela entra na `main` também por Pull Request.

**No seu projeto, o CD só é executado quando existe um Pull Request da `develop` para a `main`.**

### Histórico de Pull Requests Mesclados

A imagem apresenta o histórico de Pull Requests do repositório, com 3 PRs mesclados:

- **#1 — Adicionar aplicação inicial:** `feature/initial-application → develop`
- **#2 — Configurar CI e CD:** `feature/configurar-ci-cd → develop`
- **#3 — Merge develop into main:** `develop → main`

O histórico demonstra a utilização do fluxo GitFlow, com as funcionalidades sendo desenvolvidas em branches `feature/*`, integradas primeiro à `develop` e posteriormente promovidas para `main` por meio de Pull Requests.

![image.png](imagens/image%205.png)

## Conclusão

### Execução do Job de Testes Unitários (CI)

A imagem apresenta a execução do job **Testes unitários**, pertencente ao workflow `CI`, acionado pelo Pull Request **Merge develop into main** (`develop → main`). O job foi concluído com sucesso em 11 segundos. Foram executados os 4 testes da API, validando os endpoints `/` e `/health`, tanto seus códigos de resposta quanto o conteúdo retornado. Todos os testes foram aprovados, conforme indicado por `4 passed in 0.38s`. Essa execução confirma que os testes estão sendo realizados automaticamente pelo pipeline de CI e que uma falha nos testes impede a integração do código.

![image.png](imagens/image%206.png)

A imagem apresenta a execução do job **Análise de segurança (Semgrep)**, pertencente ao workflow `CI`, concluído com sucesso em 24 segundos. O Semgrep foi executado utilizando o ruleset `p/python` durante um evento de `pull_request`. Foram aplicadas 151 regras de segurança, sem identificar vulnerabilidades no código analisado, resultando em **0 findings (0 blocking)**. O scan foi concluído com código de saída 0, confirmando que a etapa de SAST está corretamente integrada ao pipeline e executando a análise de segurança de forma automatizada.

![image.png](imagens/image%207.png)

### Execução do Workflow de CD

A imagem apresenta a execução do workflow `CD`, acionada automaticamente após o merge do Pull Request #3 (`develop → main`). O job **Build e push da imagem Docker** foi concluído com sucesso em 34 segundos. Durante a execução, o workflow realizou o checkout do código, o login no Docker Hub utilizando os secrets `DOCKERHUB_USERNAME` e `DOCKERHUB_TOKEN` e, por fim, realizou o build e o push da imagem com as tags `latest` e o SHA do commit. Dessa forma, fica comprovado que o processo de CD está configurado para executar automaticamente após alterações na branch `main` e publicar a imagem Docker sem necessidade de intervenção manual.

![image.png](imagens/image%208.png)

### Imagem Publicada no Docker Hub

A imagem apresenta o repositório `fabiorsjunior/cloudops-api` no Docker Hub, contendo as imagens publicadas pelo workflow de CD. Entre as tags disponíveis, destacam-se `latest`, que representa a versão mais recente publicada a partir da branch `main`, e as tags baseadas no SHA dos commits, que permitem identificar exatamente qual versão do código originou cada imagem. A presença de diferentes SHAs também demonstra que novas versões foram publicadas automaticamente a cada atualização da `main`, confirmando o funcionamento do processo de CD e o uso das tags `latest` e SHA.

![image.png](imagens/image%209.png)