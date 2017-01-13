Parece que o jeito de capturar dados do Diário Oficial eletrônico da prefeitura do Rio de Janeiro e por meio de um query direto no [http://doweb.rio.rj.gov.br/do/navegadorhtml/](http://doweb.rio.rj.gov.br/do/navegadorhtml/).

Parametros:
mostrar.htm?id=2328&edi_id=1784

Onde edi_id e o numero da edicao do Diario Oficial (incrementada por 1 por dia). edi_id=3320 corresponde ao dia 09 de Janeiro de 2017. id aparenta ser incremental também, mas sem uma distinção aparente entre uma edição e outra. Pelo menos eles parecem ser únicos.

Dada uma edição, vc pode tmbm pedir a lista de arquivos:
load_tree.php?edi_id=1784

Isso retorna uma lista hierárquica dos arquivos de uma edição.

**Meldels eles usam framesets no website deles :/**