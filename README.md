# WebAcademy - Laboratório 04

Projeto Node.js/Express com pipeline no GitHub Actions utilizando condicionais de fluxo, lint, build/publicação de imagem de container e deploy simulado.

## Execução local

```bash
npm install
npm start
```

A aplicação responde em `http://localhost:8080` com a mensagem `Bem vindos ao WebAcademy!!`.

## Docker

```bash
docker build . --tag web_app
docker run -it -p 8080:8080 web_app
```

## Pipeline

O workflow `.github/workflows/wa-google-cloudrun-docker.yml` contém três jobs:

1. **lint**: executa `npm run lint`. Quando o lint falha, o passo condicional `check-lint` é executado com `if: failure() && steps.lint-step.outcome == 'failure'`; quando o lint passa, esse passo é ignorado.
2. **build_docker** (`needs: lint`): faz login no registro, cria a imagem Docker e publica `ghcr.io/rayanemferreira/webacademy-lab04:latest`.
3. **deploy** (`needs: build_docker`): simula o deploy com `echo "Deploy com sucesso!"`.

### Observações sobre o registro e o deploy

O roteiro do laboratório utiliza o Docker Hub e o Google Cloud Run (sendo os passos do Google Cloud opcionais no documento). Como não havia conta/token do Docker Hub nem credenciais do Google Cloud disponíveis, o registro foi adaptado para o GitHub Container Registry (GHCR), autenticado pelo `GITHUB_TOKEN` nativo do GitHub Actions (`packages: write`), e o deploy foi simulado, conforme o título do exercício ("Utilizando condições (e simulando um deploy)").
