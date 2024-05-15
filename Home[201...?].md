1. Centos failed to start lsb when starting network.service
```
ip addr show
vi /etc/sysconfig/network-scripts/ifcfg-ens33
#add HWADDR=mac address seen from previous command
service network restart
#if want to use dhcp and bridged network, should annotate all static ip related lines, and change bootproto to dhcp other than static, and also, device line is needed, at last restart network service
```
2. 5 ways to deploy in Tomcat [Tomcat Deployment](https://blog.csdn.net/w405722907/article/details/80938804)
3. Install and uninstall jdk by rpm
```
rpm -ivh jdk1.8.rpm
rpm -qa|grep jdk
rpm -e java-1.7.0-openjdkx86_x64
```
4. Start a script on boot
```
#1. write the .sh file and grant +x permission
#2. append the absolute path to /etc/profile
#3. reboot
```
5. Jenkins init not working in China: [Ref](https://www.jianshu.com/p/1e411d225186)
```
#1. replace to real url in: http://192.168.1.123:8081/pluginManager/advanced
#2. change the update site address from https to http, ie. http://updates.jenkins.io/update-center.json
```
6. Vmware bridged network unable to access public network, make sure all other configurations are correct: shutdown firewall for public network in host machine windows defender. Other side reason, using another router to strengthen the signal, change to direct link to the router.
7. Linux download and upload command： **scp**
8. Centos yum dotnet core 2.2 [Microsoft]() rpm -Uvh ** -> yum install **
9. Centos yum install mongodb: config yum repo.d-> yum install [Steps](https://my.oschina.net/soben/blog/2966991)
10. Remove yum mongodb packages: ** 　yum erase $(rpm -qa | grep mongodb-org) **
11. Mongodb centos start failure: directly use mongod, see log, and find /data/db path not exist, mkdir -p /data/db, run the service again, OK
12. Centos cannot install socat, reason: missing epel package, 
```
yum install -y epel
yum install -y socat
```
13. Rabbitmq enable management plugin: **rabbitmq-plugins enable rabbitmq_management**, add user **rabbitmqctl add_user admin password**, grant user to administrator group **rabbitmqctl set_user_tags admin administrator**
14. service redisd/mongod/rabbitmq-server start/stop
15. Mysql allow remote access:  ** create user 'root'@'%' identified by 'password'; GRANT ALL PRIVILEGES ON \*.\* TO 'root'@'%'; flush privileges;**
16. use yum-config-manager to switch in different jdk versions:
```
# install tool
yum install -y yum-utils
yum-config-manager --enable epel-apache-maven
yum -y install apache-maven
# below command to show java version list, then choose the one we want to use, jdk1.8 for now
update-alternatives --config java
java -version
mvn -version
```
17. Jenkins project git config, **use the http protocol  http/something.git**, the ssh one won't work.
18. ssh-copy-id ~/.ssh/id_rsa root@somemachine
19. .sh file created on windows, if copied to linux, open vi filename, :, set ff=unit to change to correct file format, and : set ff to see current file format, in vscode, switch CRLF to LF of end of line sequence
20. use of ansible
```
ssh-copy-id ~/.ssh/id_rsa root@somemachine
#add somemachine in ansible hosts lists
vi /etc/ansible/hosts
ansible somemachine -m copy -a "src=/home/file1 dest=/home/file1 mode=0755"
ansible somemachine -m shell -a "/home/file1"
```
21. Linux command line copy and paste:
```
yum install -y gpm*
service gpm start
```
22. create archive and use gzip to compress
```
tar -cvf src dest.tar.gz
#decompress
tar -zxvf dest.tar.gz
#can view progress of percentage
scp src dest
```
23. Eclipse Mac, show key shortcuts: **Command+Shift+l**
24. Nginx forward level2 domain name to port:
```
# in conf.d, add a new .conf file and add lines
server {
    listen 80;
    server_name blog.caloch.cn article.caloch.cn;
    location / {
       proxy_pass http://127.0.0.1:5000;
    }
}
```
25. yum install -y tomcat, should install tomcat-webapps and tomcat-admin-webapps
```
yum install -y tomcat
yum install -y tomcat-webapps tomcat-admin-webapps
```
26. Linux backup mysql and restore
```
#backup
[root@obj mysql]# mysqldump -u root -p test>/home/bak/2015-09-10/test.sql
Enter password: 123456
#restore
[root@obj root]# mysql -u root -p test < /home/bak/2015-09-10/test.sql
Enter password:123456
#restore.1
test, use test;
source /home/bak/2015-09-10/test.sql;
```
27. Mysql cluster, should install **mysql-cluster version**,i.e.,mysql-cluster-gpl-7.5.6-linux-glibc2.5-x86_64.tar.gz
28. Zentao backup: in UI, find backend-> data-> find the location, **use the ready backup files**!
29. Using forever to keep protecting nodejs program, **cnpm install -g forever;  forever start -l forever.log app.js**
30. CSS3 box-sizing: border-box explaination and digest
```
Originally the width of a div is the width of the content part of the div, border takes extra space that is not included in the width of the div, so, if the width of a div is set to 40%, the actual width the div takes is 40+2*border-width, and height calculates the same way; but if box-sizing:border-box is set on the div, the width now includes the width of the two borders, i.e. divwidth+2*border-width+2*padding-leftright=40%.
```
31. git push --force to force push even when working tree is behind remote, to solve the prolem of first push and set remote stream of branch
```
git push -u github master --force
```
32. Visual Studio use **Analyse->Performace Inspector or Alt+F2** to analyse app memory and CPU etc, to check and determine whether server still has enough memory to run the app.
33. 递归层数太多造成的方法栈溢出，解决就是，把递归的方法体转移到外部另外一个方法，这样就可以把递归的层数分别入栈
Recursion depth too deep causes stack overflow, the resolution is to move the method body of the recursion method to sub methods, so each run round of the recursion goes in and out of method stack and so will not cause stack overflow.
34. C# language unsafe code: first check **allow unsafe code** in project properties, then use unsafe methods. [Unsafe in C#](https://docs.microsoft.com/zh-cn/dotnet/csharp/language-reference/language-specification/unsafe-code)
35. Win10 修改快捷方式箭头后点管理弹出没有程序关联此次解决的方法
```
1、WIN+R组合键，”运行“，输入regedit，打开注册表编辑器；2、定位到  Hkey_classes_root，找到 lnkfile， 新建”字符串值“，命名为 IsShortcut，数值数据空白就行
```
36. Create and run java desktop program GUI, and use Jar output
```
1. add java module
2. add gui form
3. drag controls and give names
4. go to code and ctrl+enter to generate form main
5. edit run configuration: alter add, main class, use class path, 
6. must specify module and class, and class must be in the module specified
7. run the config and see the form running
8. find in project out folder the output of the module
9. press command+; to open project structure, in artifacts, select +, then jar, then from module with dependencies
10. then fill in artifact main class and from module
11. in toolbar intellij, select build artifact, then see project out folder and find in artifact the Jar file, 
12, run the jar, or use java -jar artifactname.jar
13. add dependencies to module: file-> project structure-> modules-> dependencies-> +-> add module dependency/ load from jar
```
37. Transfer my maven library to local:
```
mvn -v #show maven home and find in conf settings.xml, make change to localRepository
#<localRepository>/Volumes/O/Libraries/mvn/repository</localRepository>
mv ~/.m2/repository  /Volumes/O/Libraries/mvn/ #move original libs to dest
```
38. Transfer my npm cache and prefix to local customize:
```
npm config list
npm config get cache
npm config get prefix
npm config set cache /Volumes/O/Libraries/npm/cache
npm config set prefix /Volumes/O/Libraries/npm/prefix
npm cache clean -f
npm cache verify
mv ~/node_modules /Volumes/O/Libraries/npm/prefix
```
39. Using maven to get dependency
```
mvn dependency:get -DremoteRepositories=http://repo1.maven.org/maven2/ -DgroupId=junit -DartifactId=junit -Dversion=4.8.2
```
40. Java changing value type:
```
void change1(){Foo.state=55;}//version 1 on static field
void change(Foo fo){fo.setState(23);}//version 2 on object instance field by setter method
void main(){Foo fo=this; change(Fo);}
```
41. IdeaJ: Invalid distribution source:11; To solve, press command+;, project structure, set language level to lambada and type annotations. Default shortcut for main method is **psvm**
42. Idea keys:
```
option + Enter
Ctrl + Enter
Command + B
Command + option + > / <
Shift + F9
Command + option + M
Command + Option + L
Command + F8
F8
F7
Command + ;
option + F8
option + F7
ctrl + shift + F
shift + F6
Command + -> /<-
option + -> /<-
option + delete
Command + x
Command + shift + z
Command + z
Command + D
option + shift + up/down
Command + option + v  //mac
```

43. Python matpltlib drawing trends and curves [MatPltLib](https://www.runoob.com/numpy/numpy-matplotlib.html)
44. Java Generic type restriction as type **Class<? extends Object> type **, generic type
 **class Message<E extends object>**
45. Java Map interface and HashMap<> ""**Map<Class<? extends Message>,Channel> registry=new HashMap<>();**""
46. Java Exception to throw: use extends RuntimeException can escape code check not handled exception.
47. Initializing arraries in Java
```
int[] a=new int[]{1,2};//no num in square brackets!!
int[] a1= {1,2};
int[] a2=new int[2];
a2[0]=0;
a2[1]=2;//double the same
```
48. Using List<Integer>  **List<Integer> list=new ArrayList<>();**, type is declared in arg name, same with hashmap.
49. Java threadPool:
```
 ExecutorService svc=Executors.newFixedThreadPool(Runtime.getRuntime().availableProcessors()*2);
svc.submit(()->{
Thread.sleep(2000);//try catch interrupted exception
});
if(!svc.isShutdown())
svc.shutDown();
```
50. Java stream() api 
```
List<String> personList2 = persons.stream().
map(Person::getName).limit(10).skip(3).collect(Collectors.toList());
//reuse a stream
    String[] array = {"a", "b", "c", "d", "e"};
    Supplier<Stream<String>> streamSupplier = () -> Stream.of(array);
    //get new stream
    streamSupplier.get().forEach(x-> System.out.println(x));
    //get another new stream
    long count = streamSupplier.get().filter(x -> "b".equals(x)).count();
    System.out.println(count);
```
51. IdeaJ show all breakpoints **Command + Shift + F8**, reverse select first checkbox, remove all
```
//get current project root folder
String rootDir=System.getProperty("user.dir");
```
52. Mac start mysql
```
/usr/local/mysql/bin/mysql -u root -p
alias /usr/local/mysql/bin/mysql
#login use below line
mysql -u root -p
#in mysql, to show version, use either line below
status;
select version();
```
53. Mysql console select command output by format, using back slash G
```
select * from table1\G
```
54. Mac look up CPU info: **sysctl machdep.cpu**
55. dotnet core specify version, use ** dotnet new global.json --sdk-version 2.1.302 **, ** dotnet --list-sdks ** to see all installed, to be tested.
```
{  
  "sdk": { 
       "version": "2.1.302"
  }
}
```
56. psql pgadmin一起使用管理PostgreSQL, \password test 可以为test设置密码, grant all privileges on db to user; 可以为用户添加数据库的权限. create user with password 'pass'; create database db owner user; alter database kong owner to kong;  
57. postgresql execute sql command:
```
psql -d db1 -U userA
\i /path/commands.sql
#or 
psql -d db1 -U userA -f /pathA/xxx.sql
```
58. Task<string>.ConfigureAwait(false).GetAwaiter().GetResult(), task synchronization.
59. Mac **top** to see all processes, and grep something.
60. Mac using Jenkins and sys ssh key to publish to remote server without inputing password
```
7.Mac 上使用Jenkins要配置Jenkins  ssh key到远程不需要输入密码
1.将本机~/.ssh所有Key拷贝到 ~/Users/Shared/Jenkins/.ssh 下面
2.显示出id_rsa.pub里面的密钥
3.将这个密钥添加到Jenkins, 添加凭据, 全局凭据,添加一些凭据里面,类型选择 ssh private key, 然后选择直接输入,在里面粘贴上这个key 的内容
4.远程机器上如果已经添加了这个Key到信任列表里面,authorized_keys, 此时在mac本机上就可以使用scp 直接向远程拷贝文件了
```

61. Using **zip {zipname.zip} {filelist}**, **unzip -d {destDir} {zipname.zip}** to compress files for transportation purpose.
62. Setting up git remote repository, [Git Setting up the Server](https://git-scm.com/book/en/v2/Git-on-the-Server-Setting-Up-the-Server)
```
#creating a local git server repository using git init --bare, for clients, just clone the folder and push code!
mkdir repo.git
cd repo.git
git init --bare  #this creates a git server repository
pwd #show repo path
#clients side
git clone /Users/Mine/repo.git
echo "Hello, first commit to server">> hello.txt
git add *
git commit -m "initial commit to client repo"
git push
```

63. Mac modify non-root user's password, using **sudo passwd jenkins**, and input password
64. chmod 777, 0111-r w x- 4 2 1, owner + group + others
65. To see all processes userlist in must-have-tty format
```
ps aux|grep dotetsite.dll |awk '{print $2}'
#to kill a certain port
kill $(netstat -anp|grep 5008|awk '{print $2}')
#Directly use a process monitor tool like supervisorD/ forever / pm2
forever start site1
forever restart site2
```
66. XCode folder/unfold all code in file : **Command + Option + Shift + LeftArrow/RightArrow**, single function **Command + Option + LeftArrow/RightArrow**
67. The **difference among Apache, Tomcat, Php**: Apache and Tomcat are both standalone web servers, but Tomcat can translate compiled Java binary, Apache can only interpret Html files, but, PHP is a module plugin of Apache that can translate PHP files, so can Tomcat be, so, need to specify different ports for them with different document root and configurations.
68. Mac OSX, disable protection mode:
```
1. reboot computer
2. press and hold command + R till progress bar shows, then enter recovery mode
3. in recovery mode, select util-> console
4. input csrutil disable
5. reboot
```
69. VSCode config XDEBUG for PHP: change the PHP.INI file and attache XDEBUG configurations enabled, then leave the default port 9000.
70. Why \r is followed by \n: **Because \r make the pointer return to the beginning of the line, and \n move the cursor to a new line. So, first return to beginning of line:)**
71. Using VSCode to debug clang programs
```
1. create launch.json, add configuration, check program field, and prelaunchtask field
2. create task with label field same as relaunchtask field in launch.json
3. in task.json, create task node, labeled with name in prelaunchtask filed, command filed use gcc, args, fill in "${file}", "-o", "${something}.out", "-g"}, problemMatcher fill in "$gcc"
```
72. Clang use sprintf to write formated number type to char array: **sprintf(charArray,"%ld",time()); %d, %ld, %lld= int, long, long long; %f, %lf = float, double;**; **return value void * means, the return num can be casted into other types;**, clang direct output string **printf("yes"), with only 1 argument;** 
```
 gcc main.c support.c //with no header file declared or written, directly compile the two code files, can use extern to reference global variables or methods in the other file
#include <signal.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <pthread.h>
```
73. Configuring Apache on OSX adding a virtual directory
```
#1. find httpd.conf
#2. edit it in finding <IfModule alias_module> , add below section
#3. after done, apachectl restart to restart apache server
<IfModule alias_module>
Alias /lab "/Users/shuntaochen/lab" 
<Directory "/Users/shuntaochen/lab"> 
 
Options Indexes FollowSymLinks MultiViews ExecCGI
AllowOverride all 
Order allow,deny 
Allow from all 
DirectoryIndex default.php index.html index.php  
</Directory> 
</IfModule>
```

74. Wordpress error establishing a database connection, [Topic](https://wordpress.org/support/topic/error-establishing-a-database-connection-912/)
```
#manually copy one wp-config.php to wordpress source folder, and change the configs 
```
75. Upgrade php5 to php7
```
rpm -Uvh https://mirror.webtatic.com/yum/el7/epel-release.rpm #更新源
rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm
yum remove php-common -y  #移除系统自带的php-common
yum install -y php72w php72w-opcache php72w-xml php72w-mcrypt php72w-gd php72w-devel php72w-mysql php72w-intl php72w-mbstring  #安装依赖包
```

76. Using pm2
```
pm2 start "dotnet testwebapi.dll" --name testwebapi
pm2 logs testwebapi
```
77. Docker run mongodb with auth
```
docker run -itd --name mongo -p 27017:27017 mongo --auth
$ docker exec -it mongo mongo admin
# 创建一个名为 admin，密码为 123456 的用户。
>  db.createUser({ user:'admin',pwd:'123456',roles:[ { role:'userAdminAnyDatabase', db: 'admin'}]});
# 尝试使用上面创建的用户信息进行连接。
> db.auth('admin', '123456')

```

78. Using docker to host nexus for maven
```
docker pull sonatype/nexus3
docker run -d --name nexus3 \
 --restart=always \
-p 8081:8081 \
-p 8082:8082  \
-p 8083:8083  \
-p 8084:8084  \
-p 8085:8085   \
-v ~/data/docker/nexus/nexus-data:/nexus-data \
sonatype/nexus3
curl http://localhost:8081/
```

79. Springboot throw exception,**org.springframework.context.annotation.Configuration.proxyBeanMethods() method null**, resolution: check maven packages that have below group, make sure they are the same version with the springboot-starter-parent package version!!
```
<groupId>org.springframework.boot</groupId>
```
80. Annonymous Class and Annonymous Object in Java
```
//Anonymous Class
new an interface without creating the concrete class~
//Annonymous Object
one object without assigning a variable name~
```

81. java8 java.util.function package:
```
name	type	description
Consumer	Consumer< T >	接收T对象，不返回值
Predicate	Predicate< T >	接收T对象并返回boolean
Function	Function< T, R >	接收T对象，返回R对象
Supplier	Supplier< T >	提供T对象（例如工厂），不接收值
UnaryOperator	UnaryOperator< T >	接收T对象，返回T对象
BiConsumer	BiConsumer<T, U>	接收T对象和U对象，不返回值
BiPredicate	BiPredicate<T, U>	接收T对象和U对象，返回boolean
BiFunction	BiFunction<T, U, R>	接收T对象和U对象，返回R对象
BinaryOperator	BinaryOperator< T >	接收两个T对象，返回T对象
```
82. using static / import static in C#/Java, call static methods without prequisit class name.  
83. Mysql backing up databases remotely:
```
#after B are all database names
mysqldump -h127.0.0.1 -uroot -ppasswd  -B test mysql
mysqldump -h115.159.155.208 -uroot -ppassword --databases mydb1 >~/data/backup/mydb106260944.sql
```
84. Nginx SSL connection configured:
```
#config redirection on port 80
    listen       80;
    server_name  www.caloch.cn caloch.cn;
    return 301 https://$server_name$request_uri;
#config SSL Connection
        server_name www.caloch.cn caloch.cn;
        listen 443 ssl;
        ssl_certificate  /home/Nginx/1_caloch.cn_bundle.crt;
        ssl_certificate_key /home/Nginx/2_caloch.cn.key;
        ssl_session_cache shared:SSL:1m;
        ssl_session_timeout 5m;
        ssl_ciphers HIGH:!aNULL:!MD5;
        ssl_prefer_server_ciphers on;

```

85. using git remote set-url to rebase URL of remote branch
```
git remote set-url origin git@gitee.com/calo.git
```

86. MySQL restore
```
mysql -uroot -p < ./cs_nopcommerce06260944.sql
```

87. Nginx behind proxy_pass add header host in location section.
```
#below line notifies the app we are using the domain name other than the IP address that we set for proxy_pass, so app can use the header
proxy_set_header Host $host;
#add multi location section to proxy addresses
location /wechat {
   proxy_pass HTTP://www.baidu.com;
}
```

88.  CPP shorthand for calling constructors to create objects. 
```
The line

QApplication app(argc, argv);
creates a new instance of type QApplication and invokes the constructor of this class. In your example, the variable app now stores this instance. It is somewhat (semantically) a shorthand of this:

QApplication app = QApplication(argc, argv);
```

89. C lang & equals ref in C#.
90. c++ const is used to make previous thing not changed, const behind method signature makes the method not able to change members of the class, but mutable type member field.
91. Some good looking English font families
```
Trebuchet、Georgia、Times New Roman、Arial、Lucida
```

92. Go class concept, *Worker means this method belongs to class Worker
```
func (w *Worker) work(done chan *Worker) {
    for {
        req := <-w.requests // get Request from balancer
        req.c <- req.fn()   // call fn and send result
        done <- w           // we've finished this request
    }
}
```
93. vs 2019 如何查看.Net Core源码教程, 指南:工具=》选项=》本文编译器=》C#=》高级=》支持导航到反编译源(打上勾即可)

94. How to see folder disk usage: **du -sh star** or use **ll -h**

95. Linux 中$?是什么意思
```
$0 这个程式的执行名字
$n 这个程式的第n个参数值，n=1..9
$* 这个程式的所有参数,此选项参数可超过9个。
$# 这个程式的参数个数
$$ 这个程式的PID(脚本运行的当前进程ID号)
$! 执行上一个背景指令的PID(后台运行的最后一个进程的进程ID号)
$? 执行上一个指令的返回值 (显示最后命令的退出状态。0表示没有错误，其他任何值表明有错误)  test -d "dirname" && echo $? //0 true, 1 false
$- 显示shell使用的当前选项，与set命令功能相同
$@ 跟$*类似，但是可以当作数组用
```

96. shell中使用 "$somevar" 尤其是在判断字符串相等中使用== ,!=, 如 "aa"== $somevar, 这样结果为 $somevar 可能中间有空格,会出现错误,因此需要加上"$somevar"

97. new and make, reason and illustration [go中new和make为引用类型分配存储空间](https://www.cnblogs.com/kkbill/p/12540316.html)
```
new()

该方法的参数要求传入一个类型，而不是一个值，它会申请一个该类型大小的内存空间，并会初始化为对应的零值，返回指向该内存空间的一个指针。如下：

// The new built-in function allocates memory. The first argument is a type,
// not a value, and the value returned is a pointer to a newly
// allocated zero value of that type.
func new(Type) *Type

make()

make也是用于内存分配，但是和new不同，它只用于slice、map和channel的内存创建，它返回的类型就是类型本身，而不是它们的指针类型。

复制代码
// The make built-in function allocates and initializes an object of type
// slice, map, or chan (only). Like new, the first argument is a type, not a
// value. Unlike new, make's return type is the same as the type of its
// argument, not a pointer to it. The specification of the result depends on
// the type:
//    Slice: The size specifies the length. The capacity of the slice is
//    equal to its length. A second integer argument may be provided to
//    specify a different capacity; it must be no smaller than the
//    length. For example, make([]int, 0, 10) allocates an underlying array
//    of size 10 and returns a slice of length 0 and capacity 10 that is
//    backed by this underlying array.
//    Map: An empty map is allocated with enough space to hold the
//    specified number of elements. The size may be omitted, in which case
//    a small starting size is allocated.
//    Channel: The channel's buffer is initialized with the specified
//    buffer capacity. If zero, or the size is omitted, the channel is
//    unbuffered.
func make(t Type, size ...IntegerType) Type


```

98. send and receive only types of channel are used in declaration, to restrict method body channel usage

```
var request chan<- interface{} //this channel can only receive objects
var response <-chan interface //this channel can only send objects
```

99. align center for boxes row in div container, set container text-align:center, for cards, they display as 'display:inline-block', or use flex layout

100. java connect to docker mysql Chinese unicode display corrupted:

```
#in mysql set, variables of character to utf8;
show variables like 'character%';
set character_set_client=utf8;
set character_set_connection=utf8;
#re-import .sql backupfile  
mysql -uroot -p --default-character-set=utf8<backup.sql;
```
