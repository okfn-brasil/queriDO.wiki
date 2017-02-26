O nome "TrazDia" foi adotado no Diário Livre, está sendo utilizado como rótulo de referência, pode eventualmente mudar (ex. "get Official Gazette", `getOG`).

## Definição geral

O TrazDia é um [padrão de software](https://en.wikipedia.org/wiki/Software_design_pattern) do tipo [*Web crawler*](https://en.wikipedia.org/wiki/Web_crawler) especializado em [Diários Oficiais](https://en.wikipedia.org/wiki/Government_gazette), onde diferentes diários ou edições são abstraídos através de [*strategy*](https://en.wikipedia.org/wiki/Strategy_pattern).

## Padrões de referência

* Request ID: [URN LEX](https://en.wikipedia.org/wiki/Lex_(URN))

* [MIME](https://en.wikipedia.org/wiki/MIME) primary inputs: `text/plain`, `text/html`, `application/pdf`, `application/epub+zip`, `image/jpeg`, `image/png`.

* MIME secondary inputs: `application/msword`, `vnd.oasis.opendocument.text`, `application/vnd.openxmlformats-officedocument.wordprocessingml.document`, `audio/mp3`, `video/mp4`, etc.

* [*Digest* de função hash criptográfica](https://en.wikipedia.org/wiki/Cryptographic_hash_function): apenas padrões universais, MD5, SHA1, SHA256, etc.

* Outputs: 
  * CSV ou JSON com listas de URNs LEX, parciais ou canônicas, e *digests*.
  * [HTML5-polyglot](https://www.w3.org/TR/html-polyglot/) [UTF-8](https://en.wikipedia.org/wiki/UTF-8).
  * `text/plain` normalizado com "extrato TXT do documento"
  * EPUB ou [BagIt](https://en.wikipedia.org/wiki/BagIt) com o documento e seus metadados, incluindo *digests* de autenticidade.

* Terminologia e considerações sobre preservação de longo-prazo (anos ou décadas), [`nap.edu/`Record Integrity and Authenticity](https://www.nap.edu/read/11332/chapter/7). Capítulo 5 de *"Building an Electronic Records Archive at the National Archives and Records Administration: Recommendations for a Long-Term Strategy (2005)"*

* [WHOIS](https://en.wikipedia.org/wiki/WHOIS) dos domínios onde se encontram disponibilizados os Diários Oficiais

* Metadados das entidades (CNPJ de cada empresa, etc.) responsáveis pela publicação online, publicação original oficial, etc.  envolvidos na [cadeia](https://en.wikipedia.org/wiki/Supply_chain) de cada fascículo monitorado pelo TrazDia.

* `crontab` e [iCalendar](https://en.wikipedia.org/wiki/ICalendar): referencial de repetição das verificações para garantir monitoramento de longo prazo sobre os sites ou espelhos de distribuição online dos Diários Oficiais.

## Especificação

...

### Casos de uso 
... breve descrição dos casos de uso com [yUML](https://yuml.me/diagram/scruffy/usecase/samples) ...

### Endpoints
... especificação completa da API via [padrão OpenAPI](https://www.openapis.org), oferecendo página HTML com [Swagger tools](http://swagger.io/tools/).

