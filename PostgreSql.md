`create user superuser with password 'password';`

`create database my_database with encoding='utf8' owner = superuser;`

`sudo -u user psql my_database < my_db_dump.sql`

`alter user kuser with createdb`