# Métricas de Desempenho em Ambientes Virtuais de Aprendizagem

Para avaliar o desempenho do aluno e o impacto das atividades pedagógicas, é possível extrair dados valiosos diretamente dos Ambientes Virtuais de Aprendizagem (AVAs) por meio da utilização de diversas métricas. Essas métricas oferecem _insights_ sobre a interação do estudante com o material didático e seu desempenho em atividades avaliativas, permitindo aos professores uma compreensão mais aprofundada do processo de aprendizagem.

### Métricas Propostas por [Leitão 2017](https://tede.ufam.edu.br/bitstream/tede/5889/2/Disserta%C3%A7%C3%A3o%20-%20Gabriel%20S.%20Leit%C3%A3o.pdf)
[Leitão 2017](https://tede.ufam.edu.br/bitstream/tede/5889/2/Disserta%C3%A7%C3%A3o%20-%20Gabriel%20S.%20Leit%C3%A3o.pdf), baseando-se nos trabalhos de Biswas e Ghosh (2007), propôs a adoção de um conjunto de cinco métricas relevantes para avaliar o impacto de uma aula e o desempenho do estudante em questionários avaliativos dentro do AVA.

1. **[[Métrica de Pontuação]]**: Esta é uma métrica clássica que calcula a média obtida por um estudante em atividades avaliativas. Ela é determinada como o produto do valor de cada questão pelo total de respostas corretas (TRC). Por exemplo, em um questionário de seis questões com pontuação total de 10 pontos, um estudante que acerta todas as seis questões obtém 10 pontos. Essa métrica oferece uma visão geral do desempenho do estudante em termos de respostas corretas. Pode ser expressa pela Equação 4.1 [Leitão 2017, p.34](https://tede.ufam.edu.br/bitstream/tede/5889/2/Disserta%C3%A7%C3%A3o%20-%20Gabriel%20S.%20Leit%C3%A3o.pdf):

$$
Pts=(10/TotalDeQuestões)*TRC
$$

2. **[[Métrica de Nível de Confusão]]**: Esta métrica é utilizada para medir o nível de incerteza (ou dúvida) de um estudante ao responder uma questão. Tal incerteza é inferida a partir da quantidade de vezes que uma alternativa diferente da atual foi marcada. Ou seja, quanto mais vezes a resposta da questão tiver sido trocada, maior a incerteza demonstrada pelo aluno ([Leitão 2017, p. 34](https://tede.ufam.edu.br/bitstream/tede/5889/2/Disserta%C3%A7%C3%A3o%20-%20Gabriel%20S.%20Leit%C3%A3o.pdf)). Um tempo excessivamente longo e múltiplas trocas de resposta podem indicar dificuldade na compreensão do conteúdo abordado.

3. **[[Tempo de Resposta]]**: Esta métrica calcula o tempo que um estudante precisou para resolver cada questão ou um conjunto de questões. A quantidade de tempo gasto na resolução de determinada questão pode dar indícios de que o estudante não compreendeu bem o assunto avaliado, que a questão contém um nível de dificuldade muito elevado ou que precisaria ser reformulada ([Leitão 2017, p. 35](https://tede.ufam.edu.br/bitstream/tede/5889/2/Disserta%C3%A7%C3%A3o%20-%20Gabriel%20S.%20Leit%C3%A3o.pdf)). A análise do tempo de resposta pode ajudar a identificar questões mais desafiadoras ou áreas onde o aluno necessita de mais reflexão. O cruzamento do tempo de resposta com o Nível de Confusão pode revelar a necessidade de reforço em conteúdos ou de modificação da questão/questionário.

4. **[[Nível de Desordem]]**: Esta métrica calcula a desordem das respostas finais usando a entropia das permutações ($H_o$), indicando o quanto um estudante respondeu às questões em uma ordem diferente da originalmente prevista pelo professor ([Leitão 2017, p. 36](https://tede.ufam.edu.br/bitstream/tede/5889/2/Disserta%C3%A7%C3%A3o%20-%20Gabriel%20S.%20Leit%C3%A3o.pdf)). Quanto mais perto de ‘1’, maior a desordem da resposta. Essa métrica pode dar indícios para o professor da lógica de estudo do aluno e auxiliar na avaliação da necessidade de modificações na ordem das questões em futuras aplicações.

5. **[[Métrica de Nível de Compreensão]]**: Esta métrica busca estimar o nível de entendimento do aluno em relação ao conteúdo, relacionando o tempo que o aluno demorou para responder uma pergunta com a dificuldade da pergunta em si (Biswas e Ghosh, 2007, citado por [Leitão 2017, p. 37](https://tede.ufam.edu.br/bitstream/tede/5889/2/Disserta%C3%A7%C3%A3o%20-%20Gabriel%20S.%20Leit%C3%A3o.pdf)). Para isso, ela considera fatores como o Índice de Dificuldade do Tópico (IDT), Índice de Dificuldade do Conceito (IDC) e Índice de Dificuldade da Questão (IDQ). O  “Desvio” da resposta (proximidade da alternativa marcada em relação à resposta correta) e o  “Tempo de Resposta” (se dentro ou fora do tempo estimado) também são parâmetros. O Nível de Compreensão é dado pela Equação 4.3 ([Leitão 2017, p. 37](https://tede.ufam.edu.br/bitstream/tede/5889/2/Disserta%C3%A7%C3%A3o%20-%20Gabriel%20S.%20Leit%C3%A3o.pdf)), abaixo. Essa métrica busca fornecer uma visão mais aprofundada da compreensão conceitual do aluno, permitindo ao professor identificar tópicos em que a turma mostrou maiores dificuldades.

$$
L_u = \frac{(IDT * IDC * IDQ * Desvio)}{Tempo de Resposta}
$$

### Métricas de Engajamento de Aprendizagem em Cursos Online (Li _et al_., 2021)
Em um contexto mais amplo de ambientes de aprendizagem online e sistemas de gestão de aprendizagem (LMS), Li _et al_. (2021) desenvolveram um conjunto de métricas para quantificar o engajamento do aprendiz e explorar sua relação com os resultados de aprendizagem em cursos de engenharia. Essas métricas são baseadas em dados coletados diretamente do LMS (_Brightspace_, neste caso) e oferecem uma perspectiva valiosa sobre o comportamento do estudante.

As métricas de engajamento propostas por Li _et al_. (2021) incluem:

1. **[[Visualizações por Objeto de Conteúdo]] (_Views per content object_ - VC)**: Representa o número total de visualizações de um objeto de conteúdo dividido pelo número total de conteúdos acessados pelos estudantes na seção do curso.

2. **[[Tempo Total Gasto em Visitas Reais]] (_Total time spent in real visits_ - TT)**: Corresponde ao tempo total, em horas, gasto em todas as visitas reais à plataforma (onde o conteúdo é visualizado e o usuário continua ativo).

3. **[[Porcentagem do Curso Acessado]] (_Percentage of course accessed_ - CA)**: Indica o número de conteúdos visitados pelo estudante dividido pelo número total de conteúdos acessados pelos estudantes na seção do curso.

4. **[[Porcentagem de Feedback Lido]] (_Percentage of feedback read_ - FR)**: Mede o número de feedbacks lidos pelos estudantes dividido pelo número total de feedbacks de atividades individuais na seção.

5. **[[Tentativas por Questionário]] (_Attempts per quiz_ - QA)**: Refere-se ao número total de tentativas de questionários realizadas pelo estudante dividido pelo número de questionários na seção.

Os resultados do estudo de Li _et al_. (2021) indicaram que todas essas métricas de engajamento estão positivamente correlacionadas com a nota final dos alunos, sendo preditores significativos do desempenho. Embora a relação entre engajamento e resultados de aprendizagem possa ser mais complexa do que uma simples linearidade, esses achados reforçam a importância de monitorar o comportamento dos alunos em AVAs para compreender e otimizar o processo de ensino-aprendizagem. Notavelmente, o “tempo total gasto na plataforma” foi o preditor menos significativo entre as métricas de engajamento neste estudo, o que pode ser atribuído a diferentes formas de registro de tempo pelos LMSs e ao  “ruído” introduzido por janelas de navegador abertas sem atividade real.

### Discussão e Aplicações das Métricas de Desempenho

A análise dessas métricas, em conjunto com outras informações disponíveis nos AVAs, pode fornecer aos professores insights valiosos sobre o processo de aprendizagem de cada aluno. Ao identificar padrões de comportamento, dificuldades específicas e preferências de estudo, os educadores podem embasar a adoção de estratégias pedagógicas mais personalizadas e eficazes.

As métricas de pontuação e compreensão ([Leitão 2017](https://tede.ufam.edu.br/bitstream/tede/5889/2/Disserta%C3%A7%C3%A3o%20-%20Gabriel%20S.%20Leit%C3%A3o.pdf)) focam diretamente no resultado do aprendizado e na profundidade do entendimento conceitual, enquanto as métricas de confusão, tempo de resposta e desordem ([Leitão 2017](https://tede.ufam.edu.br/bitstream/tede/5889/2/Disserta%C3%A7%C3%A3o%20-%20Gabriel%20S.%20Leit%C3%A3o.pdf)) oferecem pistas sobre o processo cognitivo e a interação do aluno com o material. Complementarmente, as métricas de engajamento (Li et al., 2021) fornecem uma visão mais abrangente da participação e interação do aluno com a plataforma, como o acesso a conteúdos, o tempo de permanência e a utilização de _feedback_.

A combinação dessas diferentes perspectivas permite uma avaliação holística do desempenho do aluno, indo além da simples nota final. Em ambientes de aprendizagem online, onde a observação direta do comportamento do aluno é limitada, a análise de dados de log e a aplicação dessas métricas tornam-se ferramentas indispensáveis para que os instrutores possam diagnosticar necessidades, oferecer suporte individualizado e, em última instância, promover o sucesso acadêmico.