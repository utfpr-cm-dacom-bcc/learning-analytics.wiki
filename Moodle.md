# Moodle

O **Moodle** (Modular Object-Oriented Dynamic Learning Environment) é uma plataforma de gerenciamento de aprendizagem (LMS - Learning Management System) de código aberto, amplamente utilizada globalmente para a criação de ambientes virtuais de ensino-aprendizagem. Ele fornece um conjunto robusto de ferramentas para educadores e alunos, facilitando a organização de cursos, a entrega de conteúdo, a realização de atividades interativas e a gestão do progresso da aprendizagem.

Originado da filosofia do construcionismo social em educação, o Moodle foi concebido por Martin Dougiamas em 2002. Sua natureza de código aberto promove uma vasta comunidade de desenvolvedores e usuários, que contribuem para sua evolução contínua, tradução para diversos idiomas e a criação de uma vasta gama de plugins e extensões. Essa abordagem colaborativa tornou o Moodle uma solução flexível e adaptável para instituições educacionais de todos os níveis, empresas e organizações que buscam gerenciar suas iniciativas de treinamento e desenvolvimento.

### Objetivos do Moodle
Os principais objetivos do Moodle são:

* **Oferecer um ambiente de aprendizagem flexível e personalizável**: Permitindo que educadores adaptem os cursos às suas metodologias e necessidades pedagógicas específicas.
* **Promover a aprendizagem colaborativa e ativa**: Facilitando a interação entre alunos e entre alunos e professores através de ferramentas como fóruns, wikis e atividades em grupo.
* **Garantir acessibilidade e inclusão**: Sendo projetado para ser compatível com padrões de acessibilidade web e disponível em múltiplas línguas.
* **Fornecer ferramentas completas para gestão de cursos**: Incluindo gerenciamento de usuários, acompanhamento de progresso, atribuição de notas e comunicação.
* **Ser uma plataforma de código aberto e sustentável**: Incentivando a inovação e a personalização por parte da comunidade global.

### Funcionalidades e Componentes Chave
O Moodle é estruturado em torno de cursos, nos quais os educadores podem adicionar uma variedade de recursos e atividades. Seus componentes principais incluem:

* **Cursos**: Ambientes dedicados onde o conteúdo, as atividades e os participantes são organizados.
* **Atividades**: Diversas ferramentas interativas que promovem a aprendizagem, tais como:
  * **Fóruns**: Para discussões assíncronas e colaborativas.
  * **Tarefas**: Para envio de trabalhos e avaliação.
  * **Testes/Questionários**: Para avaliações formais.
  * **Wikis**: Para criação colaborativa de conteúdo.
  * **Lições, Glossários, Pesquisas**: Entre outras para enriquecer a experiência de aprendizagem.
* **Recursos**: Conteúdos estáticos ou interativos que podem ser disponibilizados, como arquivos (PDFs, vídeos), páginas web e URLs.
* **Gerenciamento de Usuários**: Permite a inscrição de alunos, professores e administradores, com diferentes níveis de permissão.
* **Livro de Notas**: Ferramenta para organizar, calcular e exibir notas de todas as atividades avaliadas em um curso.
* **Relatórios**: Geração de dados sobre o acesso dos alunos, conclusão de atividades e desempenho geral.
* **Plugins e Extensões**: Uma vasta biblioteca de módulos adicionais que estendem as funcionalidades padrão do Moodle, criados pela comunidade.

# Logstore xAPI
O **Logstore xAPI** é um plugin (uma extensão de software que adiciona novas funcionalidades) para a plataforma Moodle, que atua como uma ponte fundamental entre as atividades de aprendizagem realizadas no ambiente Moodle e a especificação [[xAPI]]. Essencialmente, ele permite que os dados de interação do Moodle sejam capturados, formatados como Declarações XAPI (xAPI Statements) e enviados para um Sistema de Registro de Aprendizagem (LRS - Learning Record Store). Isso estende significativamente as capacidades de rastreamento do Moodle, permitindo que as experiências de aprendizagem ocorridas dentro da plataforma sejam integradas a um ecossistema de dados de aprendizagem mais amplo e distribuído.

Tradicionalmente, o Moodle registra as interações dos usuários em seu próprio banco de dados interno. No entanto, com a crescente necessidade de rastrear aprendizagens que ocorrem fora do LMS (Learning Management System) tradicional (como simulações, jogos, experiências no mundo real) e de consolidar esses dados para uma visão mais completa do perfil do aprendiz, a integração com xAPI tornou-se vital. O Logstore xAPI surgiu para preencher essa lacuna, permitindo que as ricas interações do Moodle contribuam para esse registro de aprendizagem distribuído.

### Objetivos do Logstore xAPI
Os principais objetivos do Logstore xAPI são:

* **Integrar o Moodle ao ecossistema xAPI**: Viabilizando o envio de dados de atividades de aprendizagem do Moodle para qualquer LRS compatível com xAPI.
* **Capturar dados de aprendizagem detalhados**: Converter eventos e interações do Moodle em Declarações xAPI ricas e significativas.
* **Suportar análises e relatórios externos**: Permitir que os dados de aprendizagem gerados no Moodle sejam combinados com dados de outras fontes em um LRS, facilitando análises mais holísticas e personalizadas.
* **Aumentar a interoperabilidade**: Assegurar que as informações de aprendizagem do Moodle possam ser compreendidas e utilizadas por diversas ferramentas e sistemas externos compatíveis com xAPI.
* **Estender as capacidades de rastreamento do Moodle**: Complementar os relatórios internos do Moodle com a flexibilidade e granularidade do xAPI.

### Funcionamento e Propriedades Chave
O Logstore xAPI funciona interceptando os eventos de log do Moodle e, com base em regras de [mapeamento](https://github.com/xAPI-vle/moodle-logstore_xapi/blob/master/src/transformer/get_event_function_map.php), transformando-os em Declarações xAPI padronizadas (formato actor-verb-object). Isso significa que o plugin é composto por três partes: um Expansor, um Tradutor e um Emissor. Cada entrada de log passa por cada uma dessas partes em um processo de seis etapas antes de finalmente chegar ao [[LRS]]:

1. O _plugin_ passa a entrada de log do **logstore_standard_log** (o sistema de registro padrão do Moodle) para o Expansor.
2. O Expansor expande a entrada de log com dados adicionais relevantes provenientes do banco de dados do Moodle.
3. O _plugin_ passa o evento expandido da etapa 2 para o Tradutor.
4. O Tradutor traduz o evento expandido para as opções de receita (ou formato) xAPI/TinCan.
5. O _plugin_ passa o evento traduzido da etapa 4 para o Emissor.
6. O Emissor constrói o evento traduzido como uma Declaração xAPI/TinCan completa e a envia para o LRS configurado.

Exemplificando:

* Geração de Declarações: Cada interação relevante do usuário no Moodle (ex: "Aluno A visualizou um recurso", "Professor B avaliou uma tarefa", "Aluno C respondeu a um questionário") é convertida em uma Declaração xAPI.

* Mapeamento de Verbos e Atividades: O plugin geralmente inclui um conjunto padrão de [mapeamentos](https://github.com/xAPI-vle/moodle-logstore_xapi/blob/master/src/transformer/get_event_function_map.php) que traduzem os eventos internos do Moodle (ex: **\mod_quiz\event\attempt_submitted**) para Verbos xAPI reconhecidos (e.g., "respondeu", "completou") e as Atividades do Moodle para Objetos xAPI com seus respectivos identificadores.

* Configuração do LRS: Os administradores do Moodle configuram o plugin com os detalhes do LRS de destino (URL, credenciais de autenticação), para onde as Declarações xAPI serão enviadas.

* Dados Inclusos nas Declarações: Além do padrão básico *actor-verb-object*, o Logstore xAPI enriquece as Declarações com informações adicionais, utilizando propriedades como:
    * **`result`**: Para registrar resultados da interação (como pontuações de questionários, status de conclusão ou sucesso).
    * **`context`**: Para fornecer o contexto da atividade (incluindo dados do curso, do módulo e identificando o Moodle como sistema de origem).
    * *(Esses valores estão detalhados e exemplificados na seção [Exemplo de Statement xAPI](https://github.com/utfpr-cm-dacom-bcc/learning-analytics/wiki/xAPI#exemplo-de-statement-xapi) na página [[xAPI]].)*
* Flexibilidade: Dependendo da implementação específica do plugin, pode haver opções para configurar quais eventos do Moodle devem ser rastreados ou como os dados devem ser mapeados para Declarações xAPI, permitindo uma granularidade personalizada no rastreamento.

Ao registrar as interações do Moodle em um [[LRS]] via Logstore xAPI, as organizações podem ter uma visão mais rica e centralizada do progresso e engajamento dos seus aprendizes, independentemente de onde a aprendizagem ocorra.