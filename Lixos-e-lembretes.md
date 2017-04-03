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

# Metodologia, do original ao marcado

Textos oficiais são delicados porque não pode ser adulterados ou "adaptados". Se o original não está no formato e estrutura que precisamos, a transformação precisa ser fiel, auditável e endossada.

Esse compromisso com a *preservação precisa* do conteúdo e estrutura originais do texto, cria algumas restrições metodológicas, mas não é impedimento. A opção no Projeto QueriDO também foi manter formatos intermediários para auditorias intermediárias, e para suprir demandas de menor custo.

## Segmentação do Diário 

Um Diário Oficial é similar a uma revista, tem suas edições diárias, semanais ou mensais, que são fascículos independentes e, dentro de cada um desses documentos independentes há um conjunto de "matérias" (denominadas opcionalmente de "artigos"). Quando há a opção de se publicar sozinha a matéria, chamamos ela de "separata".

A segmentação do texto do fascículo em matérias é uma das [várias escalas de segmentação](https://en.wikipedia.org/wiki/Text_segmentation) a que se pode submeter um texto. Em alguns casos já chega tudo pronto da publicação oficial, mas via de regra não.

A identificação da matéria como documento autônomo, ou seja, a identificação da separata, deve ser realizada em conformidade com padrões. Foi convencionado o uso do padrão [URN LEX](https://en.wikipedia.org/wiki/Lex_(URN)) generalizado para qualquer matéria.

NOTA: ver também [discussão 38](https://github.com/okfn-brasil/queriDO/issues/38).

## Fontes originais não-HTML 

Existem duas situações onde não haverá "HTML origial", 

1. Quando não existe uma representação "HTML oficial". <br/>Por exemplo o município de São Paulo até inicio de 2017 ainda não oferecia o seu DOM em formato adequado.

2. Quando existe mas ela ainda não se encontra disponível (conversão não-homologada). <br/>Por exemplo para São Paulo, se comprovarmos que o conteúdo estruturado fornecido pela Imprensa do Estado é exatamente, e sempre, o mesmo que o PDF, então poderemos usa-lo, como faz o Diário Livre.

A rigor, todo o legado de documentos digitais oficiais brasileiros, está em PDF. A transformação PDF-para-Texto (formato `plain/text`) é em geral existente, mas perdem-se elementos relevantes da diagramação.
 
## Documento HTML original
Transformado em *HTML5 UTF-8 poliglota* (XML) pelo TrazDia. Exceto pela normalização, toda a informação e representações originais são preservadas. 

No caso de CSS e imagem, ainda é considerada representação original a tabela de conversão das referências para apontar para objetos válidos, por referência relativa.

## Documento limpo

Apesar de ser possível "limpar" com algoritmos simples, tais com a função `strip_tags()` do PHP, limpar requer análise prévia da formatação CSS e alguns cuidados antes de remover por exemplo espaços. 

Antes de fixar a estrutura, a sequência de objetos é também fixada com IDs sequencias:

| Elemento      | Tag HTML5     | Notas  |
| ------------- |:-------------:| ------:|
| parágrafo     | `p`           | texto livre contendo outras tags de formatação (ex. negrito).|
| tabela        | `table`       | objeto externo ou interno |
| linha de tabela        | `tr`       |  |
| figura        | `figure`      | objeto externo |
| título        | `h1`, `h2`,... `h5`      | texto com formatação limitada |
| bloco de citação | `blockquote`      | pode conter parágrafos |
| bloco preformatado | `pre`      | não pode ter os espaços adulterados |
| bloco de código        | `code`      | similar a `pre` |
| bloce de itemização | `ul`, `ol`    | contendo itens `li` |

Alguns outros elementos podem ver a ser preservados quando utilizados consistentemente pelo documento original

| Elemento      | Tag HTML5     | Notas  |
| ------------- |:-------------:| ------:|
| artigo        | `article`      | usualmente semântica de [JATS `body`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/body.html), podendo também assumir papel de [`article`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/article.html), [`sub-article`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/sub-article.html) ou [`app-group`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/app-group.html)   |
| seção        | `section`      | semântica de [JATS `sec`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/sec.html),  válido quando utilizado consistentemente pelo texto original. |
| cabeçalho    | `header`      | semântica de [JATS `front`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/front.html),  válido quando utilizado consistentemente pelo texto original |
| rodapé       | `footer`      | efeito de [JATS `back`](https://jats.nlm.nih.gov/publishing/tag-library/1.1/element/back.html),   válido quando utilizado consistentemente pelo texto original. ver tb [exemplos ISO-STS](http://www.iso.org/schema/isosts/v1.1/doc/index.html). |

Por fim, marcações de texto tais como negrito e itálico devem ser preservadas, mas não requerem ID. Sumarizando as tags restantes: `<sub> <sup> <b> <i> <u> <br> <li> <td> <q> <tt> <a>`. Algumas como a âncora (`a`) podem ser eliminadas em caso de link inconsistente (ex. efeito visual ou navegação do site). 

Cabe ao texto limpo também preservar, para estatísticas e algoritmos de reconhecimento de padrões do original.

* garantir a fidelidade à intensão do original:
   * preservar o atributo *class*  
   * através de conversão de todos as "diretivas CSS aplicáveis" em atributos style, obter bolds, itálicos e indicadores *class* adicionais (de titulo em destaque, conversão para maiúsculas, etc.). Ver bibliotecas ?? em uso para esse fim.  

* preservar atributos  class 
* preservar tags `div` que possam ser indicadores de apêndices, grupos de matéria distintos, seções, etc.  

## Comprovação da integridade e autenticidade


NOTA: ver também [discussão 39](https://github.com/okfn-brasil/queriDO/issues/39).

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


# PostgREST em pg.dominio  de UBUNTU 16

Primeira tentativa em [postgrest/issues/811](https://github.com/begriffs/postgrest/issues/811)...

```sh
sudo apt update
sudo apt install postgresql postgresql-contrib postgresql-client

# service postgresql restart Failed: Unit postgesql.service not found.
systemctl unmask postgresql
service postgesql restart   # ok 

cd ~
wget -c https://github.com/begriffs/postgrest/releases/download/v0.4.0.0/postgrest-0.4.0.0-ubuntu.tar.xz
tar xf  postgrest-0.4.0.0-ubuntu.tar.xz
./postgrest --help  # ok!!
```
... O resto está já documentado em [postgrest-docs/commit](https://github.com/ppKrauss/postgrest-docs/commit/397a678d4b5c36b42076c93ac7bfc73e3b760bdf).

## Apoio
* [how-to-install-and-use-postgresql-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04)
* ...
* testes em http://jats.science:3000 http://querido.jats.science e  http://pg.science:3000/


-----

## NGINX

Na instalação padrão do UBUNTU as páginas estáticas HTTP ficam na pasta `/usr/share/nginx/html`.

Comandos padrão funcionam com o comando `service nginx`, por exemplo `service nginx restart`.
 
`sudo ln -s /etc/nginx/sites-available/lixo /etc/nginx/sites-enabled/lixo`

Para gerenciar outros endpoints ou subdomínios... 

...

```sh
chown -R www-data:www-data /var/www
find /var/www -type d -exec chmod 775 {} \; # permissao para criar pastas
find /var/www -type f -exec chmod 655 {} \; # mais livre que 644
...
rm /etc/nginx/sites-enabled/default 
rm /var/log/nginx/error.log
...
service nginx restart
```

## See also

Official guide:
* [beginners_guide](http://nginx.org/en/docs/beginners_guide.html)

Dummy tutorials:
* [how-do-i-put-up-a-simple-static-website](https://www.digitalocean.com/community/questions/how-do-i-put-up-a-simple-static-website)
* [how-to-set-up-nginx-virtual-hosts](https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-virtual-hosts-server-blocks-on-ubuntu-12-04-lts--3)
* [how-to-install-nginx-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-16-04)


Examples:
* Oficial /usr/share/doc/nginx-doc/examples/
* [example of PHP site config](https://gist.github.com/ghalusa/94614f546d2ee1dc8a70)

## Resultados de testes (RODANDO)

```sh
cd ~
git clone https://github.com/okfn-brasil/queriDO.git
cd queriDO
mkdir html_clean
php src/clean2.php 
```

gera os HTMLs que substituiriam aqueles da pasta preservada como `/html`.

Rodando Python's: por hora o principal demonstrar como a pasta `/newhtml`  foi obtida, pois será o algoritmo de coleta e seus resultados sujeitos da *preservação digital*.

