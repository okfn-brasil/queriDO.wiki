Primeira tentativa em [postgrest/issues/811](https://github.com/begriffs/postgrest/issues/811)...

```sh
sudo apt update
sudo apt install postgresql postgresql-contrib

# service postgresql restart Failed: Unit postgesql.service not found.
systemctl unmask postgresql
service postgesql restart   # ok 

cd ~
wget -c https://github.com/begriffs/postgrest/releases/download/v0.4.0.0/postgrest-0.4.0.0-ubuntu.tar.xz
tar xf  postgrest-0.4.0.0-ubuntu.tar.xz
postgrest --help # NOT RUN...
./postgrest --help  # ok!!
```

preparing database:

```
psql -h localhost -U postgres
CREATE DATABASE restest
WITH OWNER = postgres
        ENCODING = 'UTF8'
        TABLESPACE = pg_default
        LC_COLLATE = 'pt_BR.UTF-8'
        LC_CTYPE = 'pt_BR.UTF-8'
    CONNECTION LIMIT = -1
   TEMPLATE template0;
\q
psql -h localhost -U postgres restest
CREATE table t (
  id serial NOT NULL PRIMARY KEY,
  label text NOT NULL,
  note text,
  created date NOT NULL default now(),
  UNIQUE(label)
);
INSERT INTO t (label,note) VALUES 
  ('first','the first'),
  ('second','the 2nd'),
  ('a',NULL),
  ('b','last')
;
```

Config file: `cat > postgrest.conf`
```
  db-uri = "postgres://postgres:postgres@localhost:5432/restest"
  db-schema = "public"
  db-anon-role = "postgres"
  db-pool = 10
  
  server-host = "*4"
  server-port = 3000
^D
./postgrest postgrest.conf </dev/null >/var/log/postgrest.log 2>&1 &
```
check `systemctl status postgresql` (if not exit) and the process pid.

em seguida continuar a partir do guia em [hardening-postgrest](http://postgrest.com/en/v0.4/admin.html#hardening-postgrest).

## testes
* http://jats.science:3000/t devolve JSON com a tabela `t` que criamos acima.
* http://jats.science:3000/t?select=note&label=eq.b  devolve JSON com `SELECT note FROM t WHERE label='b'`.

## Apoio
* [how-to-install-and-use-postgresql-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04)
* ...
* testes em http://jats.science:3000 http://querido.jats.science e  http://pg.science:3000/