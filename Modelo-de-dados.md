via https://yuml.me  temos 
```
[Periodico|-issn;name;abbrev;info]<>-1..*>[Fascículo|-id;data;info]
[Fascículo]<>-1..*>[Objeto|-id;conteudo;info]
[Categoria]1---0..*[Objeto]
[Categoria]<>---*[Subcategoria]
[Categoria]^-[Subcategoria]

[Estilo|colunas;fontes;etc]1---0..*[Fascículo]

[Objeto]^-[Matéria]
[Objeto]^-[Sumário]
[Objeto]^-[Propaganda]
[Fascículo]<>-1..*>[Página|-id;pdf;info]
[Página]<>-1..*>[PDFrow|-id;info]

[PDFrow]1---0..*[PDFimg]
[Objeto]1---0..*[PDFimg]
```

[![](https://yuml.me/e6aad907)](https://yuml.me/e6aad907)

## PDF revisto

A representação dos arquivos PDF através de tabelas está [ilustrada nesta planilha com estatísticas](https://docs.google.com/spreadsheets/d/1HU5-4Z8_P3nRij3YySApcVEW9nFoPXveeVxAeHdn6eA/edit#gid=960231532)

Exemplo de **preservação digital do PDF** e simultânea oferta do mesmo PDF em HTML5, 

* host https://github.com/okfn-brasil/discussOKBr-assets/blob/master/docs/odi-br2017/evt2017-04-25.odi-br2017-sp-sampa.apresOKBr.v2.pdf

* preview https://cloudspace.idrsolutions.com:8181/HTML_Page_Extraction/output/2836cc13-58f5-4ad7-85c0-65ee9e00eb0e/evt2017_04_25_odi_br2017_sp_sampa_apresOKBr_v2/index.html?page=4

## Mudando nomes

Quando em HTML, a matéria, sumário e propaganda são na verdade "blocos de conteúdo", apelidados de *Blockontent*.
 
As imagens não são exclusividade do PDF, e pode ainda ocorrer de haver uma versão em alta resolução (além daquela fornecida pelo PDF) usada apenas pelo *Blockontent*. Podem ser imagens de fato ou ilustrações SVG, ou fundo de página, ou ainda filmes, sons, mapas, etc. Foram rebatizadas para *Mediaobject* por serem objetos genéricos em media distinta do conteúdo.

```
[Periodico|-issn;name;abbrev;info]<>-1..*>[Fascículo|-id;data;info]
[Fascículo]<>-1..*>[Blockontent|-id;conteudo;info]
[Categoria]1---0..*[Blockontent]
[Categoria]<>---*[Subcategoria]
[Categoria]^-[Subcategoria]

[Estilo|colunas;fontes;etc]1---0..*[Fascículo]

[Blockontent]^-[Matéria]
[Blockontent]^-[Sumário]
[Blockontent]^-[Propaganda]
[Fascículo]<>-1..*>[Página|-id;pdf;info]
[Página]<>-1..*>[PDFrow|-id;info]

[PDFrow]1---0..*[Mediaobject|-id;blob]
[Blockontent]1---0..*[Mediaobject]
```


