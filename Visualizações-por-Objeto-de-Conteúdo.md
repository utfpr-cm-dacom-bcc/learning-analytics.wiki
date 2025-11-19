# Métricas de Visualizações por Objeto de Conteúdo (VC)

Essa métrica calcula a média de visualizações por atividade dentro de cada seção de um curso.

O objetivo é medir o nível de engajamento ou a frequência com que os alunos revisitam os conteúdos. Uma média alta pode indicar que um objeto de conteúdo é muito popular, importante ou está sendo revisitado várias vezes.

#### Como funciona:

1.  A métrica é calculada a partir de um arquivo JSON pré-processado (`atividades.json`), criado pelo algoritmo de [[adivinhação]], que já contém os dados agregados de visualização por atividade.

2.  O script itera por cada curso e, em seguida, por cada seção dentro desse curso.

3.  Para cada seção, ele calcula duas coisas:
    * **Total de Visualizações na Seção:** Soma o valor da chave `qtd_viewed` de todas as atividades dentro daquela seção.
    * **Objetos Únicos Acessados:** Conta quantas atividades naquela seção tiveram um `qtd_viewed` maior que zero.

4.  A média de VC (Visualizações por Objeto) da seção é calculada usando a fórmula:
    `VC = (Total de Visualizações na Seção) / (Número de Objetos Únicos Acessados na Seção)`

5.  O resultado final é um arquivo JSON (`resultado_calcular_visualizacoes_por_objeto.json`) que agrupa por curso e seção. Para cada seção, ele detalha:
    * `total_visualizacoes`: A soma de todas as visualizações na seção.
    * `objetos_unicos_acessados`: O número de atividades que foram vistas pelo menos uma vez.
    * `vc_visualizacoes_por_objeto`: A média de visualizações por objeto de conteúdo.

Essa métrica é útil para identificar quais seções do curso contêm os conteúdos mais acessados ou revisitados pelos alunos.

---
### Detalhes de Implementação
* **Arquivo:** [`gerador-de-medida/src/metricas/metrica_visualizacoes_por_objeto.py`](https://github.com/utfpr-cm-dacom-bcc/learning-analytics/blob/main/gerador-de-medida/src/metricas/metrica_visualizacoes_por_objeto.py)
* **Função responsável:** `calcular_visualizacoes_por_objeto(caminho_arquivo_entrada, caminho_arquivo_saida)`