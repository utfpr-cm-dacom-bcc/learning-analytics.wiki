# Métrica de Nível de Confusão

Esta métrica tem como objetivo mensurar o grau de incerteza (ou dúvida) manifestado pelo estudante durante o processo de resolução de uma questão. Fundamentada na proposta de Leitão (2017, p. 34), a incerteza é inferida a partir da volatilidade da resposta, ou seja, da quantidade de vezes que uma alternativa diferente da atual foi marcada antes da submissão final.

A premissa pedagógica é que múltiplas trocas de resposta indicam insegurança na tomada de decisão. Quando esse comportamento é acompanhado de um tempo de resolução excessivamente longo, infere-se uma dificuldade acentuada na compreensão do conteúdo abordado.

#### Limitações Técnicas e Inviabilidade Atual:

A aplicação efetiva desta métrica enfrenta barreiras significativas devido à estrutura atual dos dados coletados nos logs padrões, que não capturam a granularidade necessária das interações do usuário durante a resolução. Os principais impedimentos são:

1.  **Ausência de Logs de Eventos de Interface (Trocas de Resposta):**
    Para inferir confusão, é necessário registrar cada clique de "escolha" ou "mudança" de alternativa dentro de uma mesma questão.
    * O padrão atual de registro (Logstore xAPI padrão) tende a gerar apenas *statements* do estado final da atividade (`completed` ou `viewed`).
    * Não há, no conjunto de dados atual, registros de eventos intermediários que permitam rastrear o histórico de escolhas do aluno antes do envio definitivo. Sem esse histórico, não é possível contabilizar quantas vezes o aluno trocou de opinião.

2.  **Indisponibilidade do Tempo Esperado para Comparação:**
    Para qualificar se o tempo gasto foi um indicativo de "dificuldade", seria necessário contrastar o tempo real do aluno com um "Tempo Médio Estimado" para aquela questão específica.
    * Atualmente, os metadados das atividades não incluem essa estimativa pedagógica.
    * Sem um parâmetro de comparação, é impossível determinar objetivamente se um aluno demorou "excessivamente" ou se apenas utilizou o tempo necessário para uma leitura atenta.

3.  **Interpretação de Comportamento (Cenário Ideal):**
    Caso os dados de cliques estivessem disponíveis, a análise qualitativa do comportamento do aluno seguiria a seguinte lógica de interpretação:

    | Nível de Incerteza | Comportamento Observado | Interpretação Pedagógica |
    | :--- | :--- | :--- |
    | **Baixa (Fluxo Direto)** | Nenhuma troca de resposta e tempo adequado | Decisão Segura e domínio do conteúdo |
    | **Moderada** | Poucas trocas de resposta | Dúvida Pontual entre distratores |
    | **Alta** | Muitas trocas de resposta | Confusão Conceitual ou "chute" |
    | **Crítica** | Muitas trocas + Tempo muito acima da média | Dificuldade Extrema de compreensão |

Dessa forma, a implementação atual da métrica no código serve como uma estrutura preparada para o futuro. Ela processa a lógica de classificação, mas reporta "Dados Insuficientes" até que a coleta de dados seja enriquecida com a telemetria de cliques (*intra-activity events*).

---
### Detalhes de Implementação
* **Arquivo:** [`gerador-de-medida/src/metricas/metrica_nivel_confusao.py`](https://github.com/utfpr-cm-dacom-bcc/learning-analytics/blob/main/gerador-de-medida/src/metricas/metrica_nivel_confusao.py)
* **Função responsável:** `calcular_nivel_confusao(arquivo_entrada, arquivo_saida)`