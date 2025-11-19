# Métrica de Nível de Compreensão

Esta métrica visa estimar o nível de entendimento do aluno em relação ao conteúdo, correlacionando o tempo que o aluno demorou para responder uma pergunta com a complexidade intrínseca da questão. Baseada na proposta de Biswas e Ghosh (2007), citada por Leitão (2017), a métrica busca fornecer uma visão aprofundada da compreensão conceitual, permitindo identificar tópicos onde a turma apresenta maiores dificuldades.

No entanto, esta métrica não pôde ser implementada no escopo atual do projeto devido a limitações nos dados fornecidos pela especificação xAPI padrão do Moodle.

#### Limitações Técnicas e Inviabilidade:

A aplicação da Equação 4.3 (Leitão, 2017) exige parâmetros que não estão disponíveis ou não podem ser deduzidos com precisão apenas através dos *statements* xAPI coletados. Os principais impedimentos são:

1.  **Ausência de Índices de Dificuldade:**
    A métrica depende de quatro índices hierárquicos pré-definidos:
    * Índice de Dificuldade do Tópico (IDT);
    * Índice de Dificuldade do Conceito (IDC);
    * Índice de Dificuldade da Questão (IDQ).

    Os *statements* xAPI registram a interação (quem fez, o que fez, quando fez), mas não carregam metadados pedagógicos sobre a complexidade do objeto de aprendizagem. Não é possível realizar uma "adivinhação" ou inferência desses valores sem uma base de dados externa ou uma curadoria prévia de conteúdo que classifique cada questão.

2.  **Impossibilidade de Cálculo do Desvio:**
    Um componente crucial da métrica é o "Desvio", que mede a proximidade da alternativa marcada pelo aluno em relação à resposta correta.
    * No xAPI, o campo `result.response` armazena a resposta bruta (ex: "alternativa b" ou "texto da resposta").
    * Não há informações semânticas ou lógicas no *statement* que permitam calcular o quão "perto" o aluno estava do acerto (ex: distinguir um erro grave de um erro por detalhe). Sem uma matriz de pesos para os distratores (respostas erradas), o cálculo do desvio torna-se inviável.

3.  **Dados de Tempo Insuficientes para Calibragem:**
    Para determinar se o "Tempo de Resposta" foi adequado, seria necessário um tempo estimado de referência para cada questão (definido pelo professor ou calculado via média histórica de milhares de tentativas). Como os dados disponíveis se limitam aos *statements* de log brutos, não há base estatística ou metadado para estabelecer o que é um tempo "rápido" ou "lento" para cada questão específica.

Dessa forma, a construção de uma métrica de Nível de Compreensão baseada na complexidade e no desvio requer um enriquecimento de dados que transcende a capacidade atual do plugin de logstore xAPI padrão.