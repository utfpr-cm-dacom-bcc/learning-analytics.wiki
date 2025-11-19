# Suporte xAPI em Software Educacional

A **Experience API (xAPI)**, ou API de Experiência, é uma especificação que permite coletar dados sobre uma vasta gama de experiências de aprendizagem, tanto online quanto offline. Essa flexibilidade torna o xAPI uma ferramenta poderosa para entender e personalizar a jornada educacional em diversos softwares educacionais.

## Ambientes Virtuais de Aprendizagem (AVAs)

Vários AVAs no mercado oferecem suporte para o padrão xAPI, permitindo um rastreamento de aprendizado mais rico e detalhado. Embora plataformas como o **[[Moodle]]** dependam de plugins para essa funcionalidade, outros sistemas já incorporam o suporte de forma mais integrada ou também por meio de extensões. Entre as alternativas, destacam-se:

* **[[Moodle]]:** Uma das plataformas de código aberto mais utilizadas no mundo, o [[Moodle]] possui suporte nativo ao xAPI em seu núcleo (através do subsistema core_xapi), o que permite o gerenciamento de declarações e estados. Para o envio de logs de atividades para um LRS externo, a integração é realizada por meio de plugins, como o Logstore xAPI.
* **Canvas LMS:** Um popular AVA, especialmente no setor acadêmico, que pode ser integrado com xAPI para rastrear atividades de aprendizagem.
* **Blackboard Learn:** Uma plataforma comercial robusta que também suporta a integração com xAPI.
* **iSpring Learn:** Um LMS focado no mercado corporativo que possui compatibilidade com conteúdo xAPI.
* **Adobe Learning Manager:** Oferece funcionalidades para criar e rastrear módulos de atividade baseados em xAPI.

## Bibliotecas e Plugins de Suporte

Para desenvolvedores que desejam implementar o xAPI em seus próprios softwares ou conteúdos de aprendizagem, diversas bibliotecas e plugins de código aberto simplificam a comunicação com um **Learning Record Store (LRS)**, que é o repositório onde os dados de aprendizagem são armazenados.

* **[Logstore xAPI](https://moodle.org/plugins/logstore_xapi):** Este é um plugin específico para o [[Moodle]] que traduz os eventos nativos da plataforma (logs de atividades) em declarações xAPI e as envia para um LRS configurado, permitindo um rastreamento detalhado das interações do usuário.
* **[xapijs](https://github.com/xapijs/xapi):** Uma biblioteca JavaScript robusta e fortemente tipada que facilita a comunicação com um LRS. Ela é ideal para aplicações web e conteúdos de e-learning que precisam enviar e receber declarações de aprendizado de forma padronizada.
* **[xapi-java](https://github.com/BerryCloud/xapi-java):** Uma biblioteca para a linguagem de programação Java, oferecendo ferramentas para que aplicações do lado do servidor ou aplicações Android possam construir, enviar e receber declarações xAPI.
* **[TinCanJS](https://github.com/RusticiSoftware/TinCanJS):** Desenvolvida pela Rustici Software, a empresa que originalmente liderou a criação da especificação, a TinCanJS é uma biblioteca JavaScript fundamental que fornece uma maneira simples e eficaz de integrar a funcionalidade xAPI em conteúdo de e-learning e aplicações web.