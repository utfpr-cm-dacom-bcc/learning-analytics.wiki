# Métrica de Pontuação:

- Essa é uma métrica clássica que calcula a média de pontuação obtida por um estudante em atividades avaliativas.

- Os statements utilizados para esse cálculo devem conter o verbo:
`http://adlnet.gov/expapi/verbs/completed`

Também é necessário verificar a existência dos campos `actor` e `result.score.raw` em cada *statement*, pois páginas apenas visualizadas/completadas por alunos podem conter o mesmo verbo, mas não possuem pontuação associada e, portanto, não devem ser consideradas nessa métrica.

### Detalhes de Implementação
* **Arquivo:** [`gerador-de-medida/src/metricas/metrica_pontuacao.py`](https://github.com/utfpr-cm-dacom-bcc/learning-analytics/blob/main/gerador-de-medida/src/metricas/metrica_pontuacao.py)
* **Função responsável:** `calcular_pontuacao(statements)`