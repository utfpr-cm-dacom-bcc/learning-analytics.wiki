# Métrica de Tempo de Resposta:

 Essa métrica mede quanto tempo o estudante levou para concluir uma determinada atividade.

- Os statements utilizados para esse cálculo devem conter o verbo:
`http://adlnet.gov/expapi/verbs/completed`

- E, são utilizados *statements* que contenham os campos:
  - `result.duration` (tempo de realização da atividade).

- Também são extraídas informações complementares sobre:
  - **Matéria** (via `context.contextActivities.parent.definition.name.en`),
  - **Atividade** (via `object.definition.name.en`).

Os *statements* que contêm todos esses campos são considerados válidos para esta métrica.

O resultado gerado é um arquivo JSON com as seguintes informações por usuário:
- Nome do usuário,
- Tempo de resposta (no padrão ISO 8601, ex: `"PT1M30S"`),
- Timestamp,
- Matéria,
- Atividade.
