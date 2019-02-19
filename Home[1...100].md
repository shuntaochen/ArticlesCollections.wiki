Welcome to the ArticlesCollections wiki!
1. .Net core jwt auth integration:
[JWT.Netcore auth integration with different client js libs](http://jasonwatmore.com/post/2018/08/14/aspnet-core-21-jwt-authentication-tutorial-with-example-api)[code](https://github.com/cornflourblue/aspnet-core-jwt-authentication-api)
2. .net core publish IIS 502.5 solution
[IIS 502.5 .net core publish](https://www.cnblogs.com/qiywtc/p/7923261.html)
3. Python Flask documentation
[Flask Chinese Manual](http://www.pythondoc.com/flask/index.html)
4. EF core many to many code first db initialization[EFCoreMany to many](https://github.com/Sampath-Lokuge/EfCoreManyToMany)
5. OAuth&OpenId integration with .Net core[OAuth&OpenId WeChat,QQ,WeiBo,FB,etc](https://github.com/seven1986/OAuthLogin.AspNetCore)
6. SSH command to push folder remotely to an ssh server: <font color="red">**scp -r localFolder user@serverNameOrIP:RemoteFolder**</font>
7. Html5 Javascript clone dom node: <font color=red>**document.getElementById(id).cloneNode(true)**</font>
8. Html5 Drag&Drop api: **draggable, ondragstart, ondragover, ondrop: event.dataTransfer**;
9. VSCode auto format .js .vue on save: [VSCode auto format js or vue on save](http://www.ptbird.cn/vscode-autosave-eslint-support-vue.html)
10. Frontend Ajax naming shortcut: **request with payload, response with payback**
11. VueJs component inside functions should use annoymous method but not arrow method, because arrow method context points to current scope, but component method context is changed **use somemethod(){} or somemethod:function(){} in vue js but not somemethod:()=>{}, the second one won't work**
12. Npm using Stylus for styling: [Stylus documentation](https://www.zhangxinxu.com/jq/stylus/keyframes.php) | [En](http://stylus-lang.com/docs/variables.html)
13. Html5 Npm Pug templating: [Pug documentation](https://pugjs.org/zh-cn/api/reference.html)
14. Vuejs using element-UI, import Switch component should adopt an alias for Switch since Switch is a grammar preserved keyword **In component section: use *Kaiguan:Switch* to give alias name**
15. Element-UI documentation [Element-UI V2.4.7](http://element-cn.eleme.io/#/zh-CN/component/switch)
16. Search form section, should use **display:flex, row-reverse, justify-content:space-between** to layout items,this looks tidy
17. Front end mock using Axios, integration of axios with mockjs for client mock [Axios-mock-adapter How to use](https://segmentfault.com/a/1190000009464850)
18. Vuejs property binding can be shortcuted as :model to store and dual-way binding is v-model
19. Mockjs documentation [MockJs documentation](http://mockjs.com/examples.html)
20. VueJs watch method call action method not successful, better write methods in triggers.
21. NuxtJs cross-domain using MockJs for mocking [Using Nuxt reverse proxy](https://segmentfault.com/a/1190000010815403)
22. When using VueX, should use computed property getter and setter to map and change state in Vuex Store, getters can call mapped mutations to modify state[VueX store state and form interaction ](https://vuex.vuejs.org/zh/guide/forms.html)
23. Escape character can be used in regs for search start with ".": **ls -a|grep "^\.[a-zA-Z]"**
24. Reserve number 0 for status fields in enum, specify accurate number for each, but leave default for all for convenience of requests
25. Visual Studio DEBUG macro can be configured in project file, can be judged in code
26. Automapper mapped types must not be interface but concrete class
27. MongoDb Filter Eq, use & for meeting all connected conditions
28. Javascript arrow method, asyc should be before passing params **async ()=>{}**
29. A Vue Component EventBus customized event way:
 ```
 Vue.component('child', {
      props: ['value'],
      template: '<input type="text" @input="handleInput" :value=value />',
      methods: {
        handleInput(e){
          console.log(e);
          this.$emit('input', e.target.value);
        }
      }
    })
```
30. AutoMapper mapping configuration only requires mapping dual-way for both types, no need for extra List<type> mapping, it can map automatically.
31. CentOS open port command: 
```
#add port range
firewall-cmd --zone=public --add-port=10000-20000/udp --permanent
firewall-cmd --zone=public --add-port=80/tcp --permanent    
firewall-cmd --reload
#remove port
firewall-cmd --zone=public --remove-port=25/tcp --permanent
firewall-cmd --reload
```
32. Docker enter bash of certain container: 
```
docker exec -it containerID bash
```
33. A template website [Find Frontend styling samples](http://www.cssmoban.com)
34. Linux guardian process [Guardian Process](https://www.cnblogs.com/Flychown/p/6874252.html)
35. EFCore Migrator 
```
                var appConfig = AppConfigurations.Get(Web.WebContentDirectoryFinder.CalculateContentRootFolder());
                DbContextOptionsBuilder<ReadDbContext> builder = new DbContextOptionsBuilder<ReadDbContext>();
                builder.UseMySql(appConfig["ConnectionStrings:defaultRead"]);
                var db1 = new ReadDbContext(builder.Options);
                db1.Database.EnsureCreated();
                db1.SaveChanges();
```
36. Digesting Pub-Sub pattern, sub=> (store handlers and eventmsg in collection), pub=> (search collection for handlers and trigger), sub goes first, pub is the trigger one.
37. To see all running processes, use **"ps -u root"** 
38. To run a service, use **"systemctl start aservice"**
39. To see traffic, use **"netstat -an"**
40. To create a maven project, use **"mvn archetype:generate"**
41. Mysql command to connect, use **"mysql -h192.168.2.102 -p3306 -uroot -p"**
42. Docker rename an image, use **"docker tag oneimage taggedname"**
43. Setting up linux environment variables [Environment variables](https://jingyan.baidu.com/article/a3f121e4b5e848fc9052bbf3.html)
44. .Net Core Practices [Demos](https://github.com/catcherwong/Demos)
45. Using **"nohup dotnet run &"** command on Linux to run a command in background, and continue input
46. Using **"unzip xx.zip/ zip -r xx.zip"** to deal with .zip files
47. Pass current user and permission to docker jenkins container and run : 
```
docker run -d -v /root/jenkins:/var/jenkins_home -u 0 -P --name jenkins-server jenkins
```
48. Remember to use **curl http://address** to test if an address is working on linux
49. Sometimes, restarting docker service solves a lot of problems, then restart the containers
50. Gitlab find webhooks menu item: [Under Setting->Integrations](https://blog.csdn.net/qq_33547169/article/details/83011029)
51. Docker run gitlab image
```
docker run --detach --hostname somesite.cn --publish 9443:443 --publish 9080:80 --publish 9022:22 --name localGitlab --restart always --volume ~/gitlab_home:/etc/gitlab --volume ~/gitlab_home/logs:/var/log/gitlab --volume ~/gitlab_home/data:/var/opt/gitlab gitlab/gitlab-ce:latest
```
52. Linux schedule tasks:
```
#periodically run
[root@bogon ~]# crontab -e
#at time use
[root@bogon ~]# at now+5 minutes    
    at> /usr/bin/wall < /etc/motd    做一个广播，把etc/motd 文件广播出去    
    at>                   可以继续写其它的计划    
    at> <EOT>    
    job 2 at 2012-05-20 13:43      ctrl+d保存计划并退出
#manually start a task
[root@bogon ~]# /etc/rc.d/init.d/atd start
```
53. After Jenkins git is all set up, remember to clone once to add the host to known hosts.
54. Jwt, read claims from user identity [Read claims of things like permissions](https://stackoverflow.com/questions/40290455/cant-get-claims-from-jwt-token-with-asp-net-core)
55. ***Abp PermissionChecker customization, just create one and put it in injection container, application service will have it injected on runtime.***
56. CQRS When to and when not to [Introduction](https://www.codeproject.com/Articles/555855/Introduction-to-CQRS)
57. Extend AbpSession to get more like permissions in project .core, IABPSession and IPrincipleAccessor can be injected from IOC container [Link](https://www.jianshu.com/p/f8f56c611170?utm_source=oschina-app)

58. VSCode auto format javascript on save, open userSetting.json, and config the rules for prettier extension.
59. Do not reference recursively changing member to construct another field in recursion, remember to backup the changing field first.
60. Do not use Chinese in path when deploying on Windows Server, and use back slash for path for paths on Windows server but slash for reletive path.
61. In abp application service, if a temportary login is required, can use resolve abpsession, and use method to use certain user id to pass authorization.
```
IAbpSession se = IocManager.Instance.Resolve<IAbpSession>();
 //assume we are logging in with admin, id is 0, no tenancy,this can pass authorization
se.Use(null, 0);
```
62. Abp Caching naming summarize: use module namespace as cache name, use key&value pair for single cache item, make sure we reuse the cached item
63. Realizing downloading in C#, remember to set the headers, and use response.write, flush, end
```
        private static void AddResponseHeadersToWriteFile(HttpResponse response)
        {
            response.AddHeader("Content-Type", "text/xml;charset=UTF-8");
            response.AddHeader("Content-Disposition", "attachment;filename=CodeShark.xml");
            response.Write("<xml>ht</xml>");
            response.Flush();
            response.End();

        }
```
64. In abp, if [DontWrapResult], add this to interface declaration.
65. HttpModule is a module that is executed for every request, and HttpHandler is the end point of a request, like aspx handler, they must be registered in ***System.WebServer*** section in Web.config
```
<configuration>
<system.webServer><modules><add name="HelloWorldModule" type="HelloWorldModule"/></modules></system.webServer>
</configuration>
```
66. C# Compiling a single file like HttpModule or HttpHandler into dll, can use csc compiler
```
csc.exe the compiler location is ***C:\Windows\Microsoft.NET\Framework64\v4.0.30319***
Csc /r:system.dll HelloWorld.cs
```
67. Customizing web.config section
```
public class NotFoundNoRedirectionOutput : ConfigurationSection
{

    [ConfigurationProperty("NotFoundPathRoot", DefaultValue = "", IsRequired = true, IsKey = false)]

    public string NotFoundPathRoot
    {
        get => (string)this["NotFoundPathRoot"];
        set => this["NotFoundPathRoot"] = value;
    }

    [ConfigurationProperty("FileToWrite", DefaultValue = "", IsRequired = true, IsKey = false)]
    public string FileToWrite
    {
        get => (string)this["FileToWrite"];
        set => this["FileToWrite"] = value;
    }

}
  var noRedirectConfig = ConfigurationManager.GetSection("NotFoundNoRedirectionOutput")
            as NotFoundNoRedirectionOutput;
  in web.config
  <section name="NotFoundNoRedirectionOutput" type="NotFoundNoRedirectionOutput" />
  <NotFoundNoRedirectionOutput NotFoundPathRoot="/ui" FileToWrite="~/ui/index.html" />
```
68. Web.config cross domain settings, in system.webserver section
```
<httpProtocol>
<customHeaders>
<add name="Access-Control-Allow-Origin" value="*"/>
<add name="Access-Control-Allow-Methods" value="GET,POST,PUT,DELETE,OPTIONS"/>
<add name="Access-Control-Allow-Headers" value="Content-Type"/>
</customHeaders>
</httpProtocol>
```
69. Bootstraping Abp Framework, if I want to bootstrap abp framework from console program or some entry project, to launch an abp module, use below
```
var bootstrapper = AbpBootstrapper.Create<RedisTestModule>();

bootstrapper.IocManager.IocContainer.AddFacility<LoggingFacility>(f =>
                f.UseAbpLog4Net().WithConfig("log4net.config"));

bootstrapper.Initialize();
            
var remoteEventBus=bootstrapper.IocManager.Resolve<IRemoteEventBus>();
//A module looks like below:
    [DependsOn(typeof(AbpRemoteEventBusRedisModule))]
    public class RedisTestModule : AbpModule
    {
        public override void Initialize()
        {
            IocManager.RegisterAssemblyByConvention(typeof(RedisTestModule).GetAssembly());
        }

        public override void PostInitialize()
        {
            Configuration.Modules.RemoteEventBus().UseRedis().Configure(setting =>
            {
                var a = ConfigurationManager.ConnectionStrings;
                setting.Server = "127.0.0.1:6379,password=123456,connectTimeout=1000,connectRetry=1,syncTimeout=10000";
            });

            Configuration.Modules.RemoteEventBus().AutoSubscribe();
        }
    }
```
70. Can specify where arguments come from in webapi method, but in ABP, the arguments from client, which are symbolised as parameters come from URL query part, a Url is the link of the address except host and port, but a Uri is the whole link. RawUrl most often represents the Url and Query.
71. Serializing HttpRequest to params JObject
```
        public static JObject ToJObject(this HttpRequest request)
        {
            var ret = new JObject();
            for (int i = 0; i < request.Params.Count; i++)
            {
                var item = request.Params[i];
                ret[request.Params.Keys[i].ToString()] = item.ToString();

            }
            return ret;
        }
```
72. Dockerize dotnet core [Doc](https://docs.docker.com/engine/examples/dotnetcore/#create-a-dockerfile-for-an-aspnet-core-application), ps: vs support for docker is cool, generating all those files fast, may need move the dockerfile
73. Inspecting docker container logs if a container is not starting correctly
```
docker logs -f ${containerIdOrName}
```
74. Docker visit ports of host [Docker run doc](http://www.runoob.com/docker/docker-run-command.html)
```
docker run --net=host ...
```
75. Apt-get update in docker container, apt-get install vim 
76. Docker visits [Subnet](https://blog.csdn.net/lixinyuan1213/article/details/80302495)
77. Docker compose, set networkmode host to visit outer services like db
```
docker-compose down --rmi 'all'
docker-compose up -d --build
---
version: '3.4'

services:
  ep.usercenter.migrator:
    image: ${DOCKER_REGISTRY}epusercentermigrator
    build:
      context: .
      dockerfile: src/EP.UserCenter.Migrator/Dockerfile


  ep.usercenter.webapi:
    image: ${DOCKER_REGISTRY}epusercenterwebapi
    build:
      context: .
      dockerfile: src/EP.UserCenter.WebApi/Dockerfile
    network_mode: "host"
```
78. [Cmder](http://cmder.net/)
79. [KendoUI PivotGrid](https://demos.telerik.com/kendo-ui/pivotgrid/index)
80. Linux get harddisks:
```
df -h
```
81. HttpClient, cancel pending requests, async
82. Web.config seperate source using config source
```
<connectionStrings configSource="connectionStrings.config" />
Another file:
<?xml version="1.0" encoding="utf-8"?><connectionStrings>
  <clear />
  <add name="NWindConnectionString" connectionString="XpoProvider=SQLite;Data Source=|DataDirectory|\nwind.db; FailIfMissing=true; ReadOnly=true" />
  <add name="ContactsConnectionString" connectionString="XpoProvider=SQLite;Data Source=|DataDirectory|\Contacts.db; FailIfMissing=true; ReadOnly=true" />
  <add name="HomesConnectionString" connectionString="XpoProvider=SQLite;Data Source=|DataDirectory|\homes.db; FailIfMissing=true; ReadOnly=true" />
  <add name="VehiclesDBConnectionString" connectionString="XpoProvider=SQLite;Data Source=|DataDirectory|\vehicles.db; FailIfMissing=true; ReadOnly=true" />
</connectionStrings>
```
83.Request to jobject
```
    public static class Extensions
    {
        public static JObject ToJObject(this HttpRequest request)
        {
            var ret = new JObject();
            for (int i = 0; i < request.Params.Count; i++)
            {
                var item = request.Params[i];
                ret[request.Params.Keys[i].ToString()] = item.ToString();

            }
            return ret;
        }
    }

        public static JObject ToJobject(this string queryString)
        {
            var ret = new JObject();
            if (string.IsNullOrEmpty(queryString)) return ret;
            queryString.Split('&').ToList().ForEach(pair =>
            {
                var key = pair.Split('=')[0];
                var value = pair.Split('=')[1];
                ret[key] = value;
            });
            return ret;
        }
```
84. @ in C# string handling: Cancel escape and support multiline; 
```
@"\{.*}"
```
85. Linux show environment variables:
```
#show env 
env
#show one environment variable
echo $VARIABLE
#Add environment variable
export HADOOP_HOME=/home/Hadoop
export PATH="/USR/PATH1:$PATH"
#Permantly add user variables
vim ~/.bashrc
export ***
#Permantly add variable for all users
vim /etc/profile
source /etc/profile
#
ps -aux
#java ps?
jps
#hostname
hostname
#vim commands
dd:删除游标所在的一整行(常用)
ndd:n为数字。删除光标所在的向下n行，例如20dd则是删除光标所在的向下20行
d1G:删除光标所在到第一行的所有数据
dG:删除光标所在到最后一行的所有数据
d$:删除光标所在处，到该行的最后一个字符
d0:那个是数字0,删除光标所在到该行的最前面的一个字符
x,X:x向后删除一个字符(相当于[del]按键),X向前删除一个字符(相当于[backspace]即退格键)
nx:n为数字，连续向后删除n个字符
```
86. Windows add path to path permantly by commandline
```
setx path "%path%;d:\Another\bin\"
#open a directory with path including white space
start /d "c:\Program Files\Java\"
#delete whole lien use ctrl+backspace Or ctrl+c to reinput
```
87. Comparision between scoop and chocolatey [Cmder,Chocolatey,Scoop](https://blog.csdn.net/u013205877/article/details/78993311)
88. Linux display disk usage and partitions
```
df -h
fdisk -l
```
89. How to use git tag: Before pushing a commit, use"git tag -a 'v1.2' -m 'version 1.2 annotation'", then use "git push origin master, git push --tag", so, this commit is tagged with 'v1.2'
90. Docker image import and export, ***backup docker containers***
```
docker ps -a
docker export {containerId} > {packageName}.tar
scp {sourceFile} {destHostOrIp}:{destLocation}
docker import {packageName}.tar
```
91. Response add header to solve cross domain problem [Ref](https://blog.csdn.net/c5113620/article/details/79132047)
92. Naming variable starting with character @ makes it possible to name it with C# grammar keywords, like @if.
93. Docker login to repository
```
docker login --username=cheergoivan registry.cn-hangzhou.aliyuncs.com
cd ~/.docker
cat config.json
docker pull 注册服务器的仓库名/镜像名:Tag
## 例如：
# docker pull registry.hub.docker.com/ubuntu:latest
# docker pull dl.dockerpool.com:5000/ubuntu
docker images  # 查看本地镜像
docker search  # 查找仓库中的镜像
docker pull  # 下载仓库中的镜像到本地
docker login  # 登录Docker registry
docker push  # 推送镜像到Docker registry
docker commit {ContainerId} {NewImageName}
docker rmi -f {ImageTagName}

```
94. Permission class in C#
```
    public static class EPSolidPermissionNames
    {
        public const string Pages_Add = "add";

        public const string Pages_Delete = "delete";

        public const string Pages_Edit = "edit";

        public static List<string> DefinedPermissions
        {
            get
            {
                var ret = new List<string>();
                typeof(EPSolidPermissionNames).GetFields().Where(a => a.IsStatic && a.FieldType == typeof(string)).ToList().ForEach(b => { ret.Add(b.GetValue(null).ToString()); });
                return ret;
            }
        }
    }
```
95. Docker login, if encounter errors, remember to use docker id to login other than email
96. Docker use national civil mirror, use **"cd ~/.docker   vi daemon.json , then in mirrors, fill https://registry.docker-cn.com in square bracket"**
97. Mac check port holder **lsof -i:{portNo.}**
98. Maven Idea 
```
src/main/resources: resource root
src/main/Java:source root 
src/test/java:test root
```
99. Docker remove all images that have no repository and tag:
```
docker rmi `docker images | grep  "<none>" | awk '{print $3}'`
```
100. Ef core scaffolding a dbcontext [Ref](https://codinginfinite.com/entity-framework-core-database-first-net-core-scaffold-mysql-db/)
```
dotnet add package Microsoft.EntityFrameworkCore.Design
mkdir Models
dotnet ef dbcontext scaffold "Server=localhost;User Id=root;Password=abcd_1234;Database=ep-dynamicforms-db" "Pomelo.EntityFrameworkCore.MySql" -c DynamicForms DbContext -o Models
```