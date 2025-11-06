### Métrica de Pontuação:

- Essa é uma métrica clássica que calcula a média de pontuação obtida por um estudante em atividades avaliativas.

- Os statements utilizados para esse cálculo devem conter o verbo:
`http://adlnet.gov/expapi/verbs/completed`

Também é necessário verificar a existência dos campos `actor` e `result.score.raw` em cada *statement*, pois páginas apenas visualizadas/completadas por alunos podem conter o mesmo verbo, mas não possuem pontuação associada — e, portanto, não devem ser consideradas nessa métrica.

Veja um [exemplo completo de statement de pontuação](statements-exemplos/statement_pontuacao.json).