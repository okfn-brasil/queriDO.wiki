O nome "TrazDia" foi adotado no Diário Livre, está sendo utilizado como rótulo de referência, pode eventualmente mudar (ex. "get Official Gazette", `getOG`).

## Definição geral

O TrazDia é uma aplicação especializado em capturar [Diários Oficiais](https://en.wikipedia.org/wiki/Government_gazette), onde diferentes diários ou edições são abstraídos através de um padrão de design chamado [*strategy*](https://en.wikipedia.org/wiki/Strategy_pattern), ou seja, o código é agnóstico com relação às implementações específicas dos diferentes diários, sempre retornando a mesma estrutura, não importa de onde veio o diário.

## Padrões de referência

* Request ID: [URN LEX](https://en.wikipedia.org/wiki/Lex_(URN))

* [MIME](https://en.wikipedia.org/wiki/MIME) primary inputs: `text/plain`, `text/html`, `application/pdf`, `application/epub+zip`, `image/jpeg`, `image/png`.

* MIME secondary inputs: `application/msword`, `vnd.oasis.opendocument.text`, `application/vnd.openxmlformats-officedocument.wordprocessingml.document`, `audio/mp3`, `video/mp4`, etc.

* Hashes: das [várias existentes](https://en.wikipedia.org/wiki/List_of_hash_functions), escolher apenas "padrões consagrados", 
  * [*Digest* criptográfica](https://en.wikipedia.org/wiki/Cryptographic_hash_function): SHA256, etc.
  * *Digest* de apoio (*checksum*): SHA1, CRC, MD5, etc.
  * Referências: [validade atual dos checksums](http://security.stackexchange.com/questions/87375/why-are-md5-and-sha-1-still-used-for-checksums-and-certificates-if-they-are-call), [validade das composições de checksums](http://security.stackexchange.com/questions/152372/file-authenticity-verification-for-long-term-decades). Truncagem das hashes seguras: [aqui](http://crypto.stackexchange.com/a/9436/42893) e [aqui](http://security.stackexchange.com/a/72675/140435).
* Outputs: 
  * CSV ou JSON com listas de URNs LEX, parciais ou canônicas, e *digests*.
  * [HTML5-polyglot](https://www.w3.org/TR/html-polyglot/) [UTF-8](https://en.wikipedia.org/wiki/UTF-8).
  * `text/plain` normalizado com "extrato TXT do documento"
  * EPUB ou [BagIt](https://en.wikipedia.org/wiki/BagIt) com o documento e seus metadados, incluindo *digests* de autenticidade.

* Terminologia e considerações sobre preservação de longo-prazo (anos ou décadas):
  *  [`nap.edu/`Record Integrity and Authenticity](https://www.nap.edu/read/11332/chapter/7). Capítulo 5 de *"Building an Electronic Records Archive at the National Archives and Records Administration: Recommendations for a Long-Term Strategy (2005)"*.
  * [`umiacs.umd.edu/`Techniques to audit and certify the long-term integrity of digital
archives](http://www.umiacs.umd.edu/~joseph/IJDL_published.pdf).

* [WHOIS](https://en.wikipedia.org/wiki/WHOIS) dos domínios onde se encontram disponibilizados os Diários Oficiais

* Metadados das entidades (CNPJ de cada empresa, etc.) responsáveis pela publicação online, publicação original oficial, etc.  envolvidos na [cadeia](https://en.wikipedia.org/wiki/Supply_chain) de cada fascículo monitorado pelo TrazDia.

* `crontab` e [iCalendar](https://en.wikipedia.org/wiki/ICalendar): referencial de repetição das verificações para garantir monitoramento de longo prazo sobre os sites ou espelhos de distribuição online dos Diários Oficiais.

## Especificação

...

### Casos de uso 
... breve descrição dos casos de uso com [yUML](https://yuml.me/diagram/scruffy/usecase/samples) ...

### Endpoints
... especificação completa da API via [padrão OpenAPI](https://www.openapis.org), oferecendo página HTML com [Swagger tools](http://swagger.io/tools/).

