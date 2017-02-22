Quanto ao "conteúdo bruto" é importante estabelecer qual, em meio digital, é a fonte que melhor se aproxima da publicação oficial (**aceita como prova**). O Projeto QueriDO tem como primeiro alvo a recuperação e preservação desse conteúdo bruto.

## Caso geral: todas as possibilidades

Existem as mais diversas situações, a cada município, a cada tipo/época de edição de um Diário Oficial.

* Em edições mais antigas a única prova é o que restou *em papel*: o "conteúdo bruto" é a fotografia digital (scan) desse papel, uma fotografia capturada por "pessoa juramentada" e processo tecnologicamente confiável (sem distorções e com alta resolução).

* Edições com **PDF-monolítico** (tipicamente texto de n-colunas e *sem* separatas): quase tão ruim quanto a fotografia, requer da mesma forma procedimentos de OCR. Não temos interesse em referenciar a paginação, e sim isolar e referenciar a matéria por um identificador oficial.

* Edições em **PDF-separata**: quando o distribuidor oficial do DO se dá ao trabalho de "fracionar o DO" em suas seções ou suas matérias (artigos individuais), mas ainda as publica em PDF. Há indiretamente um metadado associado ao arquivo que já ajuda a identificar a separata e  

* Edições em **HTML-separata**: quando por fim oferece o conteúdo em formato minimamente estruturado (pode também ser LivreOffice, MS-Word, página de WordPress, etc.) 

* Edições com *"filhos gêmeos HTML+PDF"*: ficamos com o *HTML-separata* e ignoramos o PDF. Se requisitado pode-se gerar de ambos um TXT normalizado e atestar que ambos são **idênticos-por-txt**.

* Partes com *múltiplas "fontes de prova"*: algumas matérias, tais como as Leis que tem origem na Câmara Municipal, podem apresentar como prova também o documento assinado pelos vereadores... Há que se escolher a fonte com formato mais adequado (ex. MS-Word) e, se requisitado, comprovar que são idênticos-por-txt.

## Caso do DOM do Rio de Janeiro

Parece que o jeito de capturar dados do Diário Oficial eletrônico da prefeitura do Rio de Janeiro e por meio de um query direto no [http://doweb.rio.rj.gov.br/do/navegadorhtml/](http://doweb.rio.rj.gov.br/do/navegadorhtml/).

Parâmetros:
mostrar.htm?id=2328&edi_id=1784

Onde edi_id e o numero da edicao do Diario Oficial (incrementada por 1 por dia). edi_id=3320 corresponde ao dia 09 de Janeiro de 2017. id aparenta ser incremental também, mas sem uma distinção aparente entre uma edição e outra. Pelo menos eles parecem ser únicos.

Dada uma edição, vc pode tmbm pedir a lista de arquivos:
load_tree.php?edi_id=1784

Isso retorna uma lista hierárquica dos arquivos de uma edição.

**Meldels eles usam framesets no website deles :/**

## Caso do DOM de São Paulo