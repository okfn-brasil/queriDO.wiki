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