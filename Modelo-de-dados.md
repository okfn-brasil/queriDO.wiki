via https://yuml.me  temos 
```
[Periodico|-issn;name;abbrev;info]<>-1..*>[Fascículo|-id;data;info]
[Fascículo]<>-1..*>[Objeto|-id;data;categId;conteudo;info]
[Categoria|isSub]1---0..*[Objeto]
[Categoria]<>-1..*>[Categoria]
[Objeto]^-[Matéria]
[Objeto]^-[Sumário]
[Fascículo]<>-1..*>[Página|-id;pdf;info]
```

![](https://yuml.me/9fbccdce)