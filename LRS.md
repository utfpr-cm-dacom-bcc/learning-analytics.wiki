## LRS 

A função principal de um Learning Record Store (LRS) é armazenar e recuperar Statements (declarações), que são a forma padronizada de evidência para qualquer experiência ou evento de aprendizagem rastreado no xAPI.

No fluxo de dados, os Learning Record Providers (LRPs) – clientes xAPI que enviam dados – criam Learning Records e os enviam para um ou mais LRSs. O LRS armazena esses registros e os disponibiliza a qualquer cliente autorizado. Um Learning Record Consumer ([[LRC]]) é um tipo de cliente que acessa e utiliza esses dados.

A comunicação em xAPI entre o LRP (cliente) e o LRS (servidor) é feita por meio de requisições HTTP e segue as diretrizes do estilo de arquitetura de software REST (Representational State Transfer). O LRS interage via métodos HTTP RESTful para os recursos definidos na especificação.

### Implementações 

Existem diversas implementações de servidores LRS disponíveis no mercado, que variam entre soluções de código aberto (open source), comerciais, independentes (standalone) ou integradas em plataformas maiores.

No campo do código aberto, uma das implementações mais populares é o [SQL LRS](https://www.sqllrs.com/) da Yet Analytics. Distribuído sob a licença Apache 2.0, ele é flexível para implantação em servidores próprios ou contêineres Docker e utiliza um banco de dados SQL para armazenar as declarações xAPI, facilitando a consulta por ferramentas de Business Intelligence e análise. Outra plataforma robusta é o [LearningLocker](https://github.com/LearningLocker/learninglocker), que além de um LRS totalmente compatível, já inclui ferramentas de visualização e dashboards para análise.

### API REST: Recursos e Métodos

O LRS opera sob o estilo arquitetural **REST** (*Representational State Transfer*), disponibilizando uma API HTTP padronizada para a troca de dados. A comunicação ocorre através de *endpoints* (recursos) específicos, manipulados pelos verbos HTTP padrão (`GET`, `PUT`).

* **Statement API (`/statements`):** É o recurso principal para o armazenamento e recuperação de dados.
    * **`PUT` / `POST`:** Utilizados para gravar novas Declarações (registros de aprendizagem) e enviar anexos. No contexto do projeto, o plugin [Logstore xAPI](https://github.com/utfpr-cm-dacom-bcc/learning-analytics/wiki/Moodle#logstore-xapi) faz uso desses métodos.
    * **`GET`:** Utilizado para consultar o histórico de atividades, permitindo filtros complexos por ator, verbo, atividade ou período de tempo. Mais detalhes sobre a implementação podem ser encontrados na [wiki da documentação](https://opensource.ieee.org/xapi/xapi-base-standard-documentation/-/blob/main/9274.1.1%20xAPI%20Base%20Standard%20for%20LRSs.md#get-request).

### LRS Escolhido: Ralph

Para este projeto, a solução de LRS escolhida foi o [Ralph](https://github.com/openfun/ralph). Desenvolvido em Python pela Open FUN, o Ralph se destaca por transcender a função de um simples banco de dados de armazenamento, operando como uma "caixa de ferramentas" (*toolbox*) completa e modular para *Learning Analytics*.

Sua arquitetura flexível permite que ele seja utilizado de três formas distintas: como um servidor LRS compatível com os padrões da ADL; como uma biblioteca Python para integração direta em scripts; e, notadamente, através de sua [Interface de Linha de Comando (CLI)](https://openfun.github.io/ralph/latest/tutorials/cli/). Esta última funcionalidade é essencial para a construção de *pipelines* de dados robustos, facilitando tarefas de validação, limpeza e conversão de grandes volumes de registros de forma eficiente.

Além da versatilidade, a escolha justifica-se pelo seu caráter *open source* (licença MIT/Apache), que elimina riscos de *vendor lock-in*, e pelo suporte nativo a *backends* de alto desempenho, como Elasticsearch e ClickHouse, garantindo a escalabilidade necessária para o processamento massivo de dados educacionais.