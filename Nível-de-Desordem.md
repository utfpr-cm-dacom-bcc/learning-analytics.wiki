### Nível de Desordem (Adaptação por Atividades):

- Essa métrica calcula a desordem na sequência de realização das atividades de uma seção, com base na **entropia das permutações** ($H_o$). A ideia é medir o quanto o caminho de aprendizagem percorrido pelo aluno difere da sequência linear proposta pelo professor na estrutura do curso.

- Valores próximos de `1` indicam alta desordem (o aluno "pula" entre atividades aleatoriamente). Valores próximos de `0` indicam que o aluno seguiu a sequência sugerida (ex: Atividade 1 -> Atividade 2 -> Atividade 3).

- Para calcular essa métrica, comparamos:
  1. A **ordem ideal**: Inferida pelos IDs das atividades (assumindo que IDs sequenciais representam a ordem de criação/apresentação).
  2. A **ordem real**: A sequência temporal em que o aluno completou (`completed`) 

- **Adaptação Técnica:** Originalmente, esta métrica focaria na ordem das *questões* dentro de um quiz. Contudo, os statements xAPI do [[Moodle]] são enviados em lote ao final da tentativa, gerando *timestamps* idênticos que impedem a reconstrução da ordem de resposta intra-quiz. Por isso, a métrica foi adaptada para analisar a macronavegação entre atividades, onde os *timestamps* são distintos e confiáveis.

- Os statements utilizados devem conter verbos de conclusão ou visualização, como:
`http://adlnet.gov/expapi/verbs/completed`

Campos necessários:
- `actor.account.name` (identificador do estudante)
- `object.id` (para inferir a ordem original via ID numérico)
- `context.contextActivities.parent` (para agrupar por seção do curso)
- `timestamp` (para estabelecer a ordem de realização pelo aluno)

P.S.: Vale ressaltar que, embora o banco de dados do [[Moodle]] armazene as resoluções parciais (o que permite ao professor visualizar tentativas "em andamento"), o plugin nativo de xAPI não exporta esses dados intermediários. Alterar o [[Moodle]] para enviar esses registros exigiria uma customização complexa no código PHP do plugin para interceptar eventos de salvamento de página, além de ser necessário remover a lógica de envio em lote para garantir o recebimento das questões na ordem correta.

### Detalhes de Implementação
* **Arquivo:** [`gerador-de-medida/src/metricas/metrica_nivel_desordem.py`](https://github.com/utfpr-cm-dacom-bcc/learning-analytics/blob/f0cd187e35770109afe62c98f7828e5df38e0056/gerador-de-medida/src/metricas/metrica_nivel_desordem.py)
* **Função responsável:** `calcular_nivel_desordem(caminho_arquivo_entrada, caminho_arquivo_saida, D)`