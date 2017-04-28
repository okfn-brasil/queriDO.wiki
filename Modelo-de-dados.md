via https://yuml.me  temos 
```
[Periodico|-issn;name;abbrev;info]<>-1..*>[Fascículo|-id;data;info]
[Fascículo]<>-1..*>[Objeto|-id;data;categId;conteudo;info]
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

[![](https://yuml.me/ad288b5c)](https://yuml.me/ad288b5c)
