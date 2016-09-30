Дамп локальной базы

`pg_dump -U postgres -Fc --no-acl --no-owner -h localhost bigj > bigj.dump`

Восстановление локальной базы (должна быть пустая)

`pg_restore -U postgres -c -O -d bigj -v latest.dump`
