# Métrica de Nível de Compreensão

Esta métrica visa estimar o nível de entendimento do aluno em relação ao conteúdo, correlacionando o tempo que o aluno demorou para responder uma pergunta com a complexidade intrínseca da questão. Baseada na proposta de Biswas e Ghosh (2007), citada por Leitão (2017), a métrica busca fornecer uma visão aprofundada da compreensão conceitual, permitindo identificar tópicos onde a turma apresenta maiores dificuldades.

#### Limitações Técnicas e Inviabilidade:

 $$ 
L_u = \frac{(IDT * IDC * IDQ * Desvio)}{Tempo de Resposta}
 $$ 

A aplicação da Equação exige parâmetros que não estão disponíveis ou não podem ser deduzidos com precisão apenas através dos *statements* xAPI coletados. Os principais impedimentos são:

1.  **Ausência de Índices de Dificuldade:**
    A métrica depende de três índices hierárquicos pré-definidos:
    * Índice de Dificuldade do Tópico (IDT);
    * Índice de Dificuldade do Conceito (IDC);
    * Índice de Dificuldade da Questão (IDQ).

    Eles são organizados por números de 1 a 5, sendo 1 fácil, 3 médio e 5 difícil.
Os *statements* xAPI registram a interação (quem fez, o que fez, quando fez), mas não carregam metadados pedagógicos sobre a complexidade do objeto de aprendizagem. Não é possível realizar uma "adivinhação" ou inferência desses valores sem uma base de dados externa (Seria possivel gerar o índice a partir da média da nota dos alunos de outra turma) ou uma curadoria prévia de conteúdo que classifique cada questão. 

2. **Complexidade no Cálculo do Desvio:**
   Um componente crucial da métrica é o "Desvio", que mede a proximidade da alternativa marcada pelo aluno em relação à resposta correta.
   * No xAPI, o campo `result.response` armazena apenas a resposta bruta (ex: "alternativa b" ou o texto digitado).
   * Embora seja tecnicamente possível estimar o Desvio através da similaridade textual (palavras parecidas) ou da distância numérica em relação à resposta real, essa abordagem não é a ideal, pois carece de precisão semântica comparada a uma classificação manual.

   Os valores de Desvio são organizados da seguinte maneira:

    | Parâmetro | Correto | Próximo ao correto | Valor médio | Valor abaixo da média | Não tem ideia |
    | :--- | :---: | :---: | :---: | :---: | :---: |
    | **Desvio** | 5 | 4 | 3 | 2 | 0 |

3. **Dados de Tempo Insuficientes para Calibragem:**
   Para determinar se o "Tempo de Resposta" foi adequado, seria necessário um tempo estimado de referência para cada questão (definido pelo professor ou calculado via média histórica de tentativas). No entanto, como os dados disponíveis se limitam aos *statements* de log brutos, **os registros atuais não possuem o valor de tempo de resposta individualizado por questão**. Além disso, os *statements* das questões são enviados em lote com *timestamps* idênticos na conclusão da atividade, impossibilitando a obtenção precisa desse dado sem uma alteração estrutural no funcionamento do plugin Logstore xAPI do [[Moodle]].

Dessa forma, a construção de uma métrica de Nível de Compreensão baseada na complexidade e no desvio requer um enriquecimento de dados que transcende a capacidade atual do plugin de *logstore* xAPI padrão. No entanto, foi desenvolvida inicialmente uma função para o cálculo da métrica, considerando a premissa de que esses valores poderão ser fornecidos em implementações futuras.

---
### Detalhes de Implementação
* **Arquivo:** [`gerador-de-medida/src/metricas/metrica_nivel_compreensao.py`](https://github.com/utfpr-cm-dacom-bcc/learning-analytics/blob/main/gerador-de-medida/src/metricas/metrica_nivel_compreensao.py)
* **Função responsável:** `calcular_nivel_compreensao(arquivo_json, caminho_saida)`