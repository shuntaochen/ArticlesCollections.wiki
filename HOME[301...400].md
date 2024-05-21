1. mysql8 on ubuntu, passwod set no effect, because the user talbe user is using auth_socket, 

```
alter user root@localhost identified with mysql_native_password by 'new_password';
```