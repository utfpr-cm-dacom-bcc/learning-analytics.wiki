# Métricas de Porcentagem do Curso Acessado (CA)

Essa métrica identifica, para cada usuário individualmente, a porcentagem de atividades do curso que foram acessadas (visualizadas ou completadas) em relação ao número total de atividades disponíveis.

O objetivo é medir a cobertura de conteúdo que cada estudante alcançou, tanto em seções específicas quanto no curso como um todo.

#### Como funciona:

1.  A métrica é calculada a partir de um arquivo JSON pré-processado (`atividades.json`), criado pelo algoritmo de [[adivinhação]], que já contém os dados agregados de quais usuários interagiram com quais atividades.

2.  O script primeiro itera por todas as atividades de todas as seções para identificar o conjunto completo de usuários (`usuarios_curso`) que participaram do curso.

3.  Em seguida, para cada usuário individualmente, o script re-analisa o curso:
    * **Para cada seção:** Ele conta o número total de atividades na seção e quantas delas o usuário acessou (verificando se o ID do usuário está nas listas `usuarios_viewed` ou `usuarios_completed` da atividade). Uma porcentagem de acesso por seção é calculada.
    * **Para o curso geral:** Ele soma o total de atividades acessadas pelo usuário em *todas* as seções e divide pelo número total de atividades em *todas* as seções do curso.

4.  A porcentagem de CA é calculada para cada usuário usando a fórmula:
    `CA_Usuario = (Total de Atividades Acessadas pelo Usuário / Total de Atividades) * 100`

5.  O resultado final é um arquivo JSON (`resultado_porcentagem_do_curso_acessada.json`) que agrupa por curso e, dentro de cada curso, por usuário. Para cada usuário, ele detalha:
    * Um objeto `sessoes` contendo a porcentagem de acesso do usuário em cada seção individual.
    * Uma chave `geral` com a porcentagem de acesso total do usuário no curso.

Essa métrica é útil para entender o quão completamente um estudante explorou o conteúdo do curso, permitindo identificar alunos com baixo engajamento ou seções que podem estar sendo ignoradas.

---
### Detalhes de Implementação
* **Arquivo:** [`gerador-de-medida/src/metricas/metrica_porcentagem_do_curso_acessada.py`](https://github.com/utfpr-cm-dacom-bcc/learning-analytics/blob/f0cd187e35770109afe62c98f7828e5df38e0056/gerador-de-medida/src/metricas/metrica_porcentagem_do_curso_acessada.py)
* **Função responsável:** `calcular_porcentagem_do_curso_acessada(arquivo_json)`