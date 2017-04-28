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


A representação dos arquivos PDF através de tabelas está [ilustrada nesta planilha com estatísticas](https://docs.google.com/spreadsheets/d/1HU5-4Z8_P3nRij3YySApcVEW9nFoPXveeVxAeHdn6eA/edit#gid=960231532)