# Processamento e Estruturação de Logs xAPI

O script `adivinhacao.py` atua como o motor de **ETL (Extract, Transform, Load)** do sistema. Sua função principal é converter o fluxo bruto e não estruturado de *statements* xAPI (coletados do LRS) em uma estrutura hierárquica organizada (Curso > Sessão > Atividade), salva no arquivo `atividades.json`.

Este módulo é fundamental para viabilizar o cálculo das métricas, pois normaliza os dados e resolve inconsistências na ordem de chegada dos logs.

#### Funcionalidades Principais:

1.  **Estruturação Hierárquica de Dados:**
    O script varre os *statements* e reconstrói a árvore de dependência do Moodle, identificando a qual **Curso** e **Sessão** (Tópico) cada atividade pertence, baseando-se nos metadados de contexto (`contextActivities`).

2.  **Classificação de Eventos de Aprendizagem:**
    O código categoriza as interações dos alunos em quatro tipos distintos, essenciais para as métricas de engajamento:
    * **Viewed:** O aluno abriu/visualizou o recurso.
    * **Completed:** O aluno completou a atividade.
    * **Received Review:** O aluno recebeu uma correção ou feedback automático/manual.
    * **Viewed Review:** O aluno efetivamente abriu e leu o feedback recebido.

3.  **Normalização e Limpeza:**
    * **Timestamps:** Padroniza datas em diferentes formatos ISO 8601 (com ou sem milissegundos).
    * **Nomes de Atividades:** Utiliza expressões regulares (*Regex*) para remover sufixos técnicos irrelevantes para a análise pedagógica, como "Attempt 1" ou "Review Slot".

#### Estratégia de "Adivinhação" (Dupla Passagem):

Um dos desafios técnicos dos logs xAPI é que eles nem sempre são processados sequencialmente na ordem lógica de causa e efeito, especialmente em eventos de revisão.

Para resolver isso, o script implementa uma função chamada `adivinhar`, que executa o processamento da lista de *statements* **duas vezes consecutivas**.

A identificação de uma ação de "Ler o Feedback" (`viewed_review`) depende logicamente de o feedback já ter sido "Recebido" (`received_review`). Se, na lista bruta, o log de visualização aparecer antes do log de recebimento (devido a atrasos de sincronização do servidor), o primeiro processamento falharia em vincular os dois eventos.

* **Passo 1:** O script popula todas as atividades, visualizações, conclusões e recebimentos de feedback identificáveis.
* **Passo 2:** Com a estrutura já populada com os "Recebimentos", o script roda novamente. Agora, ele consegue validar corretamente os eventos de "Visualização de Feedback", pois pode comparar o *timestamp* da visualização com o *timestamp* do recebimento já armazenado, garantindo que o aluno só "viu" algo que já "existia".

---
### Detalhes de Implementação
* **Arquivo:** [`gerador-de-medida/src/adivinhacao.py`](https://github.com/utfpr-cm-dacom-bcc/learning-analytics/blob/main/gerador-de-medida/src/adivinhacao.py)
* **Função Principal:** `adivinhar(statements)`
* **Saída:** Gera ou atualiza o arquivo `atividades.json`.