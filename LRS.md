## LRS 

A função principal de um Learning Record Store (LRS) é armazenar e recuperar Statements (declarações), que são a forma padronizada de evidência para qualquer experiência ou evento de aprendizagem rastreado no xAPI.

No fluxo de dados, os Learning Record Providers (LRPs) – clientes xAPI que enviam dados – criam Learning Records e os enviam para um ou mais LRSs. O LRS armazena esses registros e os disponibiliza a qualquer cliente autorizado. Um Learning Record Consumer (LRC) é um tipo de cliente que acessa e utiliza esses dados.

A comunicação em xAPI entre o LRP (cliente) e o LRS (servidor) é feita por meio de requisições HTTP e segue as diretrizes do estilo de arquitetura de software REST (Representational State Transfer). O LRS interage via métodos HTTP RESTful para os recursos definidos na especificação.

### Implementações 

Existem diversas implementações de servidores LRS disponíveis no mercado, que variam entre soluções de código aberto (open source), comerciais, independentes (standalone) ou integradas em plataformas maiores.

No campo do código aberto, uma das implementações mais populares é o SQL LRS da Yet Analytics. Distribuído sob a licença Apache 2.0, ele é flexível para implantação em servidores próprios ou contêineres Docker e utiliza um banco de dados SQL para armazenar as declarações xAPI, facilitando a consulta por ferramentas de Business Intelligence e análise. Outra plataforma robusta é o LearningLocker, que além de um LRS totalmente compatível, já inclui ferramentas de visualização e dashboards para análise. Adicionalmente, o Ralph xAPI, desenvolvido pela Open FUN em Python com o framework Django, destaca-se por ser uma solução leve, escalável e de fácil implantação, ideal para projetos que já utilizam tecnologias Python.