## xAPI

O **[xAPI](https://xapi.com/overview/)** é uma especificação técnica moderna projetada para rastrear e registrar todas as formas de experiências de aprendizagem. Ele especifica a estrutura para descrever uma experiência de aprendizado, define como são essas descrições e como elas devem ser trocadas eletronicamente.

Ao avaliar a adequação de candidatos para vagas ou sua capacidade de realizar diversas tarefas, é necessário considerar uma ampla gama de experiências de aprendizagem formais e informais, tanto online quanto offline. Na maioria das vezes, essa informação está espalhada por uma grande variedade de fontes.

A partir deste ambiente descentralizado, a iniciativa *Advanced Distributed Learning (ADL)* criou a comunidade e a [especificação original do xAPI](https://github.com/adlnet/xAPI-Spec). O esforço do grupo de trabalho foi transferido para o [IEEE](https://opensource.ieee.org/xapi/xapi-base-standard-documentation) em 2019, que mantém a padronização atual. Para garantir a interoperabilidade semântica entre diferentes domínios, a especificação também define diretrizes para o uso de [Perfis xAPI](https://adlnet.github.io/xapi-profiles/xapi-profiles-about.html).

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

#### Exemplo de Statement xAPI

O JSON a seguir representa um aluno que completou uma tentativa de um questionário.

```json
{
    "id": "afe7ef2e-bbc0-4ed2-b754-7b268aef8830",
    "actor": {
        "account": {
            "homePage": "http://localhost:8000",
            "name": "4"
        }
    },
    "verb": {
        "id": "[http://adlnet.gov/expapi/verbs/completed](http://adlnet.gov/expapi/verbs/completed)",
        "display": {
            "en": "Completed"
        }
    },
    "object": {
        "id": "http://localhost:8000/mod/quiz/attempt.php?attempt=11&cmid=14",
        "objectType": "Activity",
        "definition": {
            "type": "[http://adlnet.gov/expapi/activities/attempt](http://adlnet.gov/expapi/activities/attempt)",
            "name": {
                "en": "String Variables Review Quiz Attempt 11"
            }
        }
    },
    "result": {
        "score": {
            "raw": 60.60609,
            "min": 0,
            "max": 100,
            "scaled": 0.21212180000000003
        },
        "completion": true,
        "success": false,
        "duration": "PT165S"
    },
    "context": {
        "platform": "Moodle",
        "registration": "2d25773d-5da6-5acb-b117-5c650465f393",
        "language": "en",
        "contextActivities": {
            "parent": [
                {
                    "objectType": "Activity",
                    "id": "http://localhost:8000/mod/quiz/view.php?id=14",
                    "definition": {
                        "type": "[http://adlnet.gov/expapi/activities/assessment](http://adlnet.gov/expapi/activities/assessment)",
                        "name": {
                            "en": "String Variables Review Quiz"
                        }
                    }
                },
                {
                    "objectType": "Activity",
                    "id": "http://localhost:8000/course/view.php?id=7",
                    "definition": {
                        "type": "[https://w3id.org/xapi/cmi5/activitytype/course](https://w3id.org/xapi/cmi5/activitytype/course)",
                        "name": {
                            "en": "Python for Beginners 1 - Python Language Basics"
                        }
                    }
                }
            ],
            "category": [
                {
                    "objectType": "Activity",
                    "id": "http://localhost:8000",
                    "definition": {
                        "type": "[http://id.tincanapi.com/activitytype/lms](http://id.tincanapi.com/activitytype/lms)",
                        "name": {
                            "en": "Moodle"
                        }
                    }
                }
            ]
        }
    },
    "timestamp": "2025-06-03T17:05:16.000Z",
    "stored": "2025-06-03T17:05:16.968615+00:00",
    "authority": {
        "mbox": "mailto:ralph@example.com",
        "objectType": "Agent"
    }
}
```

#### Análise do Exemplo

Analisando este Statement, podemos identificar claramente as propriedades que você descreveu:

* **`id`**: `afe7ef2e-bbc0-4ed2-b754-7b268aef8830` é o identificador único desta declaração específica.
* **`actor`**: O ator é o aluno identificado pela conta (`account`) de nome `"4"` na plataforma (`homePage`) `http://localhost:8000`. Isso corresponde ao "Eu" da frase "Eu fiz isso".
* **`verb`**: O verbo é `"completed"` (completou), que, conforme a descrição, está no tempo passado, indicando a ação que o ator realizou.
* **`object`**: O objeto é a atividade que foi completada. Neste caso, foi a `"String Variables Review Quiz Attempt 11"` (Tentativa 11 do Quiz de Revisão de Variáveis String).
* **`result`**: O resultado mostra o desempenho do aluno:
    * **`score`**: Atingiu uma pontuação bruta (`raw`) de `60.60609` de um máximo (`max`) de `100`, resultando em uma pontuação escalada (`scaled`) de `0.21...`.
    * **`completion`**: O valor `true` indica que a atividade foi concluída.
    * **`success`**: O valor `false` indica que, apesar de ter completado, o aluno não atingiu a nota para ser considerado aprovado.
    * **`duration`**: A tentativa durou `PT165S` (165 segundos).
* **`context`**: O contexto fornece informações adicionais valiosas:
    * **`platform`**: A plataforma usada foi o `"Moodle"`.
    * **`registration`**: O UUID `2d25...` identifica a inscrição específica do aluno nesta atividade ou curso.
    * **`contextActivities`**: Mostra a hierarquia da atividade. A tentativa de quiz (`parent`) faz parte do "String Variables Review Quiz", que, por sua vez, está dentro do curso "Python for Beginners 1 - Python Language Basics". A categoria (`category`) identifica a instância do Moodle.
* **`timestamp`**: A ação ocorreu em `2025-06-03T17:05:16.000Z`.
* **`stored`**: O LRS armazenou esta declaração em `2025-06-03T17:05:16.968615+00:00`.
* **`authority`**: A autoridade que validou a declaração é identificada pelo email `mailto:ralph@example.com`, que seria o sistema ou o usuário autenticado no LRS.