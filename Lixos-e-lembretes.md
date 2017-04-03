A seguir copia/cola de "lixos" (jaja deletemos) e "lembretes" (precisamos transformar em texto legivel).

----

# Novo TrazDia, especificação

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

----

# Metodologia, subsídios para alinhamentos e consenso

No projeto existem dois grupos que cooperam entre si com especialidades e interesses eventualmente distintos:

 * grupo de [preservação digital](https://en.wikipedia.org/wiki/Digital_preservation) e *transcrição*: conforme se destaca a relevância de um  diário oficial de determinado município, o grupo forma uma "força-tarefa" para obter regras heurísticas e algoritmos de captura ou [scraping](https://en.wikipedia.org/wiki/Data_scraping) dos originais em meio digital mais confiáveis e preservá-los no git do projeto, bem como 
 
 * grupos de curadores:  interessados por um tema a ser levantado nos Diários Oficiais, tal com o grupo inicial do QueriDO em torno do tema "acidente da ciclovia Tim Maia, obra da Concremat". Eles estabelecem o Diário (ex. do Rio ou de São Paulo) e as matérias ou perfil das matérias a serem recuperadas e eventualmente preservadas.


O passo-a-passo metodológico proposto é mais ou menos o seguinte:

 1. Um grupo de interesse se convida no *Projeto QueriDO*  para se tornar uma *curadoria* com determinado foco, e começa a listar matérias do Diário Oficial que satisfazem o tema.

 2. Outros curadores e o grupo de preservação "vota" se concorda com a adesão da nova *curadoria* (novo tema).

 3. Uma "força-tarefa" do grupo de *preservação* (que a essa altura pode até ter integrantes da nova curadoria) gera um conjunto de arquivos HTML UTF8 que assarão a integrar o acervo de preservação dos originais aqui no git.

 4. Os curadores ajudam a testar e em seguida homologam etapas seguintes de desenvolvimento: marcação automática detalhada dos metadados relavantes ao tema, além dos metadados já previstos por padrão.

 5. .. apresentação dos resultados, etc...

  

------

# Arquitetura do sistema

Teremos dois pacotes bem independentes:

* O pacote preservação e gestão das colaborações via base de dados e destinação final no git, aquela coisa que estamos fazendo com as pastas html_original , html_filtrado e html_marcado, mas idealmente só teria o html_original (e etc_original para imgs e PDFs conforme decisão #16) no git (filesystem), o resto seria mantido e servido em base de dados.

* O pacote de transcrição (ou diversos pacotinhos especializados, ex. em Rio de Janeiro, em São Paulo, em Lei, em contrato, etc). Neles entram o reconhecimento automático de template (identificar se é texto de Lei ou texto de Portaria por exemplo) e as regular expressions de anotação, aquelas do nosso objetivo maior de destacar CNPJ, CEP, CPF, RG, etc. etc. 
Os algoritmos pegam de uma etapa (ex. original) e devolvem a etapa seguinte para homologação...


-----

# Instalação e preparo

```
git clone https://github.com/okfn-brasil/queriDO.git
cd querido
```

## Uso
(supondo já na pasta do clone)

... qual a sequência de comandos?  Como reconfigurar a cidade ou os objetivos de busca?

... o more do código-fonte não tem documentação, seria bom para quem for dar continuidade e até para escrever esse tutorial.

### getMateria

```sh
python src/collectors/getMateria.py --help
```

* opção `--edition=<value>` o que faz?
* opção `--document=<value>` o que faz?
* opção `--store` o que faz?

### getHtm

```sh
python src/collectors/getHtm.py --help
```

* sem opção roda?
* `--edition=<value>` o que faz?

### collect_htmls
...

### collect_structures.py

...

