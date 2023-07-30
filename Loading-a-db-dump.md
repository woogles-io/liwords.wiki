We can load a db dump into our local environment.

- Change the `DB_NAME` under `app` in `docker-compose.yml` to something else, i.e. `liwords_backup`
- dump your data in your other system with `pg_dump`
    - i.e. `pg_dump -b -O -x -Z1 liwords > liwords-bak.sql.gz`
- Add a volume to `docker-compose.yml` under `db` (you can uncomment and change the one there)
    - for example, ` - $HOME/data:/opt/data`
- `docker-compose up db`
- `docker-compose exec db sh`
    - `psql -U postgres`
    - if you already have this database you can do `drop database liwords_backup;`
    - `create database liwords_backup;`
    - exit db shell
- `cd /opt/data && psql -U postgres -d liwords_backup -f liwords-bak.sql`