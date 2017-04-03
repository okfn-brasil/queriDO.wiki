A seguir copia/cola de "lixos" (jaja deletemos) e "lembretes" (precisamos transformar em texto legivel).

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

