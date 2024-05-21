1. mysql8 on ubuntu, passwod set no effect, because the user talbe user is using auth_socket, 

```
alter user root@localhost identified with mysql_native_password by 'new_password';
```

2. Deployment of Jfinal project, remember to create an external folder to put project, then in tomcat conf folder, under <Host tag, add a <context pointing to the project folder, as to how to deploy war file, in the project folder, unzip program1.war to flatten files, restart tomcat, and done.