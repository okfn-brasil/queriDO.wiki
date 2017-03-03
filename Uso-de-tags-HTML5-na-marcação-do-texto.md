A marcação semântica pode ser realizada em estilo [microformat](https://en.wikipedia.org/wiki/Microformat) (acréscimo de atributo `class` padronizado em tag já existente ou acrescentando tag span) ou com marcação [microdata](https://en.wikipedia.org/wiki/Microdata_(HTML)) completa... Todavia não é adequado o uso indiscriminado de tags `span` e `div`, sugere-se que a *tag* siga algum padrão na própria marcação.  

**RECOMENDAÇÃO**:
Sempre que possível evitar a *tag* [`<span>`](https://developer.mozilla.org/en/docs/Web/HTML/Element/span) na marcação; tentar usar tags que já carreguem consigo um pouco do significado da marcação: 

* [cite](https://developer.mozilla.org/en/docs/Web/HTML/Element/cite)
* [data](https://developer.mozilla.org/en/docs/Web/HTML/Element/data)
* [time](https://developer.mozilla.org/en/docs/Web/HTML/Element/time)
* [mark](https://developer.mozilla.org/en/docs/Web/HTML/Element/mark)
* ...

A maioria dessas tags também comporta atributo `value` e similares, que serão uteis para traduzir o texto do seu [*nodeValue*](https://developer.mozilla.org/en-US/docs/Web/API/Node/nodeValue) (ex. data extensa "20 de outubro de 2004" em valor ISO `2004-10-20`).
