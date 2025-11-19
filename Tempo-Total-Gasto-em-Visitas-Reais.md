# Métricas de Tempo Total Gasto em Visitas Reais

Essa métrica calcula o tempo gasto por cada usuário em cada sessão de login. Uma sessão é definida como o período entre um evento `logged in` e a última atividade registrada antes do próximo evento `logged in` ou do final dos dados.

O objetivo é medir o tempo de engajamento ativo do usuário dentro da plataforma, em vez de simplesmente subtrair o `logged out` do `logged in`, o que poderia inflar o tempo caso o usuário deixasse a sessão aberta.

#### Como funciona:

1.  A métrica é calculada a partir de uma lista completa de *statements* xAPI.
2.  Os *statements* são primeiramente ordenados cronologicamente por `timestamp` e depois agrupados por usuário (`actor.account.name`).
3.  O script itera pela linha do tempo de cada usuário:
    * Quando um verbo `logged in` é encontrado, ele marca o `timestamp` com à variavel `login_time` e inicia uma nova sessão.
    * Qualquer *statement* subsequente que **não** seja um `logged in` atualiza o `timestamp` da `last_activity_before_next_login`.
    * Quando o próximo `logged in` é encontrado (ou se os *statements* do usuário acabarem), a sessão anterior é "fechada".
4.  A duração da sessão é calculada usando a fórmula:
    `Duração = (Timestamp da Última Atividade) - (Timestamp do Login)`
5.  O resultado final é um arquivo JSON (`resultado_tempo_total_gasto_em_visitas_reais.json`) contendo uma lista de objetos. Cada objeto representa uma sessão de usuário e detalha:
    * `usuario`: O ID do usuário.
    * `timestamp_login`: O horário exato do login.
    * `timestamp_atividade`: O horário da última atividade registrada na sessão.
    * `tempo_passado`: A duração total da sessão, formatada como `PT{segundos}S`.

Essa métrica é útil para obter uma estimativa mais precisa do tempo que os alunos realmente passam interagindo com o conteúdo do curso.

---
### Detalhes de Implementação
* **Arquivo:** [`gerador-de-medida/src/metricas/metrica_tempo_total_gasto_em_visitas_reais.py`](https://github.com/utfpr-cm-dacom-bcc/learning-analytics/blob/main/gerador-de-medida/src/metricas/metrica_tempo_total_gasto_em_visitas_reais.py)
* **Função responsável:** `calcular_tempo_total_gasto_em_visitas_reais(statements)`