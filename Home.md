Дамп локальной базы

`pg_dump -U postgres -Fc --no-acl --no-owner -h localhost bigj > bigj.dump`

или

`pg_dump -U postgres --inserts -f bigj.sql bigj`

Восстановление локальной базы (должна быть пустая)

`pg_restore -U postgres -c -O -d bigj -v latest.dump`

Ссылка на дамп базы

https://s3.amazonaws.com/game-platform/bigj.dump