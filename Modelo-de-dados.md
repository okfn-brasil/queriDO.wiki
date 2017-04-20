via https://yuml.me  temos 
```
[Periodico|-issn;name;abbrev;info]<>-data1..*>[Fascículo|-id;data;info]
[Fascículo]<>-1..*>[Objeto|-id;data;categId;conteudo;info]
[Categoria]1---0..*[Objeto]
[Objeto]^-[Matéria]
```

![](https://yuml.me/a997b5b9)