

Sugestão: criar [miniguia](https://github.com/okfn-brasil/miniguias) a partir das sugestões didáticas de [deste artigo](https://medium.com/@peterkrauss/autenticidade-e-integridade-de-documentos-p%C3%BAblicos-aabea5389f4b)

## Falsa comprovação de autenticidade

Quando lemos, em diversos documentos oficiais, "este documento pode ser verificado"... **é falso**, não é autenticidade, é apenas um ID de reprodução, da fonte oficial.

No DOU por exemplo, cada página tem no seu contato inferior esquerdo (exemplo [em `in.gov.br/imprensa` num diário oficial de 24/04/2017](http://pesquisa.in.gov.br/imprensa/jsp/visualiza/index.jsp?jornal=1&pagina=113&data=24/04/2017)) um código que você copia e cola em http://www.imprensanacional.gov.br/verificacao-autenticidade
para o exemplo dado, digite `00012017042400113`... É apenas isso mesmo, um ID para nova busca, sem garantia de que o documento resgatado não tenha sido adulterado.

## Histórico de alterações

A principal diferença entre uma *alteração* (que em Diários Oficiais não seria permitida!) e uma *adulteração* maliciosa, é que há um histórico de alterações. Nos diários oficiais, de qualquer modo, deve-se publicar errata no lugar de alterar o original.

## Autenticidade garantida

*Checksums* baseados em hashes longos (alta amostragem) e com alta entropia... A partir do SHA2 os padrões de hashes criptográficas vem oferecendo opções de tamanho justamente para garantir essa caraterística.

