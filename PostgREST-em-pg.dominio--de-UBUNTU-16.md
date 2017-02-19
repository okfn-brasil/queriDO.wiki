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