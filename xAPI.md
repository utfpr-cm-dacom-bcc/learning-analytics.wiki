## xAPI

O **xAPI** é uma especificação técnica moderna projetada **para** rastrear e registrar todas as formas de experiências de aprendizagem. Ele especifica a estrutura para descrever uma **experiência** de aprendizado, define como são essas descrições e como elas devem ser **trocadas eletronicamente**.

Ao avaliar a adequação de candidatos para vagas ou sua capacidade de realizar diversas tarefas, é necessário considerar uma ampla gama de experiências de aprendizagem formais e informais, tanto online quanto offline. Na maioria das vezes, essa informação está espalhada por uma grande variedade de fontes.

A partir deste ambiente descentralizado, a iniciativa *Advanced Distributed Learning (ADL)* criou a comunidade e a especificação originais do xAPI. O esforço do grupo de trabalho foi transferido para o IEEE em 2019.

### Objetivos do xAPI

Os principais objetivos do xAPI são:

* Facilitar a compreensão e comparação de experiências de aprendizagem e seus resultados, independentemente do contexto, plataforma ou tecnologia em que foram registrados.
* Maximizar a interoperabilidade de serviços que criam, coletam, armazenam e processam informações sobre experiências de aprendizagem.
* Servir como guia para quem deseja construir aplicações que estejam em conformidade e implementem esta especificação.
* Fornecer critérios para testar a conformidade com a especificação.

### Statements (Declarações)

* São a evidência de qualquer tipo de experiência ou evento a ser rastreado no xAPI como um Registro de Aprendizagem (Learning Record).
* Seguem um formato JSON legível por máquina, mas também podem ser facilmente descritos em linguagem natural.
* Normalmente representam informações que já aconteceram, e a linguagem natural usada na descrição de um Verbo geralmente usa o tempo passado.
* São imutáveis (não podem ser alterados), o que é um fator chave para a natureza distribuída do xAPI. A única forma de "desfazer" um Statement é "anulá-lo" (*voiding*), o que indica que a evidência deve ser desconsiderada, sem destruí-lo.
* **Propriedades Chave de um Statement**:
    * `id`: Um UUID (Universally Unique Identifier).
    * `actor` (Ator): Define quem realizou a ação, sendo o "Eu" em "Eu fiz isso". Pode ser um Agente (indivíduo) ou um Grupo. Um Agente deve ser identificado por um dos quatro tipos de Identificadores Inversos Funcionais (IFI): `"mbox"`, `"mbox_sha1sum"`, `"openid"` ou `"account"`. Um Grupo representa uma coleção de Agentes e pode ser Anônimo (sem identificador, como uma equipe ad hoc) ou Identificado (para rastrear e agregar dados de um grupo).
    * `verb` (Verbo): Define a ação realizada pelo Ator dentro de uma Atividade, sendo o "fez" em "Eu fiz isso". O xAPI não especifica verbos, mas define como criá-los, permitindo que Comunidades de Prática estabeleçam verbos significativos.
    * `object` (Objeto): Define a coisa sobre a qual a ação foi realizada. Pode ser uma Atividade, um Agente/Grupo, um SubStatement (uma declaração aninhada que não representa um evento ocorrido, como uma intenção) ou uma Referência de Statement (um ponteiro para um Statement pré-existente).
    * `result` (Resultado): Uma propriedade opcional que representa um resultado medido relacionado ao Statement. Inclui um objeto `Score` opcional para resultados de atividades avaliadas.
    * `context` (Contexto): Uma propriedade opcional que adiciona informações contextuais ao Statement, como o instrutor, se a experiência ocorreu como parte de uma atividade em equipe, ou como se encaixa em uma atividade mais ampla. Inclui a propriedade `registration` (uma instância de um Ator experimentando uma Atividade específica) e `contextActivities` (atividades relacionadas, categorizadas como Parent, Grouping, Category ou Other).
    * `timestamp`: O tempo em que a experiência ocorreu, formatado conforme ISO 8601. Se não for fornecido pelo Learning Record Provider, o LRS o preencherá.
    * `stored`: O tempo em que o Statement é armazenado pelo LRS. Esta propriedade é definida e sobrescrita pelo LRS.
    * `authority` (Autoridade): Fornece informações sobre quem ou o que afirmou que o Statement é verdadeiro (o usuário autenticado ou um sistema/aplicação). O LRS geralmente sobrescreve esta propriedade com base nas credenciais usadas para enviar o Statement.