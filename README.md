# Exercício 4.1 — API REST de uma aplicação de TODO list (POST/GET/PUT)

**Aluno:** _Seu Nome Completo Aqui_
**Disciplina:** IDP-TD 2026
**Framework usado:** FastAPI + Uvicorn

---

## O que esta API faz

API REST que serve de **backend de uma aplicação de TODO list** — gerencia
**tarefas** (`{id, titulo, concluida}`), com armazenamento em memória, rodando em
`http://localhost:8000`. Implementa POST (criar), GET (ler) e
PUT (atualizar), seguindo o contrato do
[tutorial_4.1.md](https://github.com/alexlopespereira/idp_governodigital/blob/main/exercicios/tutorial_4.1.md).

## Estrutura

- [app/main.py](app/main.py) — implementação da API
- [requirements.txt](requirements.txt) — dependências (`fastapi`, `uvicorn`)
- [`.autograde-exercise`](.autograde-exercise) — marcador do autograder (conteúdo: `4.1`)

## Como rodar

```bash
pip install -r requirements.txt
uvicorn app.main:app --port 8000
```

## Como validar

Com a API rodando (recém-reiniciada, store vazio), em outro terminal dentro do repo:

```bash
autograde validar 4.1
```

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/health` | liveness — `{"status":"ok"}` |
| POST | `/tarefas` | cria tarefa a partir de `{"titulo": "..."}` |
| GET | `/tarefas/{id}` | lê uma tarefa (404 se não existe) |
| GET | `/tarefas` | lista todas |
| PUT | `/tarefas/{id}` | atualiza `titulo` e `concluida` (404 se não existe) |

Documentação interativa gerada automaticamente: <http://localhost:8000/docs>.

## Decisões de implementação

- **FastAPI + Uvicorn:** a validação do corpo vem de graça com modelos Pydantic
  (`TarefaIn`, `TarefaUpdate`). Um corpo inválido — por exemplo, sem `titulo` —
  recebe `422` automaticamente, sem código de validação manual.
- **Store em memória:** um `dict[int, dict]` indexado pelo `id` dá busca O(1) e
  um contador global `_proximo_id` que começa em `1`. Reiniciar o processo zera
  o estado, que é o que o autograder espera.
- **404 centralizado:** a função auxiliar `_buscar(id)` levanta
  `HTTPException(404)` quando o id não existe, e o GET e o PUT a reutilizam,
  então a regra fica num lugar só.
- **PUT como substituição:** o PUT exige `titulo` e `concluida` (os dois
  obrigatórios) e devolve a tarefa já atualizada. O `id` não muda.
