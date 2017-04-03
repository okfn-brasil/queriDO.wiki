A seguir copia/cola de "lixos" (jaja deletemos) e "lembretes" (precisamos transformar em texto legivel).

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

