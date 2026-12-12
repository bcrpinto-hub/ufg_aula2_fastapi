# ufg_aula2_fastapi

API de exemplo em FastAPI, com rotas de soma e divisão, desenvolvida na disciplina de Construção de APIs para IA (UFG).

## Pré-requisitos

- [Git](https://git-scm.com/downloads)
- [uv](https://docs.astral.sh/uv/getting-started/installation/), que também instala o Python 3.13 se você não o tiver

## 1. Instalar as bibliotecas

```bash
git clone https://github.com/bcrpinto-hub/ufg_aula2_fastapi.git
cd ufg_aula2_fastapi
uv sync
```

O `uv sync` cria o ambiente virtual `.venv` e instala as dependências. Não é preciso ativá-lo: use `uv run`, como abaixo.

## 2. Arquivo .env

Não é necessário: a aplicação não lê variáveis de ambiente. O token de acesso está fixo em `main.py` (`API_TOKEN = "1234"`), apenas para fins didáticos.

## 3. Executar localmente

```bash
uv run fastapi dev main.py
```

A API fica em http://localhost:8000 e reinicia a cada alteração no código. Para encerrar, use `Ctrl+C`.

## 4. Testar

Abra no navegador:

http://localhost:8000/teste?api_token=1234

Resposta esperada:

```json
{"mensagem": "Hello World"}
```

Todas as rotas exigem o parâmetro `api_token` na URL. Sem ele, a API responde 422; com valor errado, 401.

Para ver e testar as demais rotas, acesse a documentação interativa em http://localhost:8000/docs.
