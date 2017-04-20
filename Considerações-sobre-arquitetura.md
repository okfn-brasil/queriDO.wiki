
Princípios:

* usar [SOA](https://en.wikipedia.org/wiki/Service-oriented_architecture) com webservices e [microservices](https://en.wikipedia.org/wiki/Microservices) REST.

* concentrar todas as interações, de páginas e serviços, no domínio *OFICIAL.NEWS*.

* garantir máxima performance e simplicidade nos protocolos

* manter todos os dados relevantes em um só repositório SQL
 
Soluções:

1. Redirecionamento no DNS do domínio *OFICIAL.NEWS* para o domínio do serviço de terceiros (outro IP).

2. Redirecionamento em API Gateway, para serviços externos (outro IP) ou internos (mesmo IP)

![](https://raw.githubusercontent.com/ppKrauss/my-sandbox/master/OpenAPI-Gateway-codegen/assets/Reverse_proxy2.svg.png)