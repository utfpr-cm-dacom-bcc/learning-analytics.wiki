
## Learning Record Consumer (LRC)

Um **Learning Record Consumer (LRC)** é um cliente xAPI que acessa dados de um Learning Record Store ([[LRS]]) com a intenção de processá-los. Esse processamento inclui etapas de interpretação, análise, tradução, disseminação e agregação das informações de aprendizagem.

Neste contexto, o software desenvolvido neste projeto atua como um **LRC**. A lógica de processamento e análise aplicada aos dados extraídos é detalhada na seção de [[Métricas educacionais]].

### Consultas e Extração de Dados

Durante o desenvolvimento e operação do projeto, a comunicação com o LRS (Ralph) é realizada principalmente através de requisições HTTP (GET). Abaixo estão exemplos das consultas típicas utilizadas para a extração dos dados:

#### 1. Filtragem Temporal (`since`)
Esta consulta é utilizada para buscar declarações registradas a partir de uma data e hora específicas. É fundamental para manter os dados atualizados sem precisar baixar todo o histórico a cada execução.

```bash
curl "http://localhost:8100/xAPI/statements?since=2025-10-23T19:14:00Z" -u "ralph:secret" > teste22102025.json
```

  * **Explicação:** O parâmetro `since` aceita um timestamp no formato ISO 8601. O LRS retornará apenas os *statements* armazenados após esse momento (`2025-10-23T19:14:00Z`).

#### 2\. Filtragem por Agente (`agent`)

Esta consulta filtra as declarações relacionadas a um usuário (ator) específico. É útil para análises individuais ou para construir o histórico de um aluno.

```bash
curl "http://localhost:8100/xAPI/statements?agent=%7B%22account%22%3A%7B%22homePage%22%3A%22http%3A%2F%2Flocalhost%3A8000%22%2C%22name%22%3A%224%22%7D%7D" -u "ralph:secret"
```

  * **Explicação:** O parâmetro `agent` recebe um objeto JSON que identifica o usuário. Na URL acima, o JSON está codificado (URL Encoded).
  * **Valor decodificado:** O filtro corresponde ao seguinte objeto JSON:
    ```json
    {
      "account": {
        "homePage": "http://localhost:8000",
        "name": "4"
      }
    }
    ```
    Isso instrui o LRS a retornar apenas atividades onde o usuário com ID "4" (da plataforma Moodle local) é o ator.

### Parâmetros Adicionais

O padrão xAPI e o Ralph LRS suportam diversos outros parâmetros de filtro, como `verb` (para filtrar por tipo de ação), `activity` (para filtrar por curso ou tarefa específica) e `related_activities`.

A lista completa de parâmetros suportados e detalhes de implementação podem ser consultados na documentação oficial do LRS utilizado no projeto:

  * **Documentação do Ralph (Router Statements):** [[Ralph API Source Code](https://github.com/openfun/ralph/blob/main/src/ralph/api/routers/statements.py)](https://github.com/openfun/ralph/blob/main/src/ralph/api/routers/statements.py)

