# Métricas de Porcentagem de Feedback Lido (FR)

Essa métrica identifica, para cada usuário individualmente, a porcentagem de feedbacks de atividades que foram lidos (visualizados) em relação ao total de feedbacks que estavam disponíveis para ele em uma determinada seção do curso.

O objetivo é medir o nível de engajamento do estudante com o retorno fornecido sobre suas atividades avaliativas.

#### Como funciona:

1.  A métrica é calculada a partir de um arquivo JSON pré-processado (`atividades.json`), criado pelo algoritmo de [[adivinhação]], que já contém os dados agregados de visualização e recebimento de reviews por atividade. 

2.  O script itera por cada curso e, em seguida, por cada seção dentro desse curso.

3.  Para cada seção, ele analisa todas as atividades e constrói um "placar" individual para cada usuário, contando:
    * **Feedbacks Disponíveis (Denominador):** O número total de vezes que um usuário aparece na lista `usuarios_received_review` de todas as atividades daquela seção.
    * **Feedbacks Lidos (Numerador):** O número total de vezes que o mesmo usuário aparece na lista `usuarios_viewed_review`.

4.  A porcentagem de FR é calculada para cada usuário na seção usando a fórmula:
    `FR_Usuario = (Total de Feedbacks Lidos / Total de Feedbacks Disponíveis) * 100`

5.  O resultado final é um arquivo JSON que agrupa por curso e seção, detalhando:
    * Um resumo geral da seção (`geral_sessao`) com os totais.
    * Um objeto `usuarios` contendo o ID de cada estudante e suas métricas individuais: `feedbacks_disponiveis`, `feedbacks_lidos` e a `fr_porcentagem_lida` calculada.

Essa métrica é útil para entender quais alunos estão ativamente buscando e consumindo o feedback fornecido pelos instrutores.

---
### Detalhes de Implementação
* **Arquivo:** [`gerador-de-medida/src/metricas/metrica_proporcao_reviews_lidos.py`](https://github.com/utfpr-cm-dacom-bcc/learning-analytics/blob/f0cd187e35770109afe62c98f7828e5df38e0056/gerador-de-medida/src/metricas/metrica_proporcao_reviews_lidos.py)
* **Função responsável:** `calcular_feedback_lido_por_usuario(caminho_entrada, caminho_saida)`