1. C# string util, word plural and singular
```
public static class StringUtil
    {
        /// <summary>
        /// 单词变成单数形式
        /// </summary>
        /// <param name="word"></param>
        /// <returns></returns>
        public static string ToSingular(string word)
        {
            Regex plural1 = new Regex("(?<keep>[^aeiou])ies$");
            Regex plural2 = new Regex("(?<keep>[aeiou]y)s$");
            Regex plural3 = new Regex("(?<keep>[sxzh])es$");
            Regex plural4 = new Regex("(?<keep>[^sxzhyu])s$");
 
            if (plural1.IsMatch(word))
                return plural1.Replace(word, "${keep}y");
            else if (plural2.IsMatch(word))
                return plural2.Replace(word, "${keep}");
            else if (plural3.IsMatch(word))
                return plural3.Replace(word, "${keep}");
            else if (plural4.IsMatch(word))
                return plural4.Replace(word, "${keep}");
 
            return word;
        }
        /// <summary>
        /// 单词变成复数形式
        /// </summary>
        /// <param name="word"></param>
        /// <returns></returns>
        public static string ToPlural(string word)
        {
            Regex plural1 = new Regex("(?<keep>[^aeiou])y$");
            Regex plural2 = new Regex("(?<keep>[aeiou]y)$");
            Regex plural3 = new Regex("(?<keep>[sxzh])$");
            Regex plural4 = new Regex("(?<keep>[^sxzhy])$");
 
            if (plural1.IsMatch(word))
                return plural1.Replace(word, "${keep}ies");
            else if (plural2.IsMatch(word))
                return plural2.Replace(word, "${keep}s");
            else if (plural3.IsMatch(word))
                return plural3.Replace(word, "${keep}es");
            else if (plural4.IsMatch(word))
                return plural4.Replace(word, "${keep}s");
 
            return word;
        }
    }
```
2. EF Core specify migration table name when more than one dbcontext is migrated in one database
```
return new DbContextOptionsBuilder<T>().UseMySql(connStr, x => x.MigrationsHistoryTable("__MigrationsHistoryForDynamicFormsDbContext")).Options;
```
3. Git delete remote branch
```
git push --delete origin gitee
#above line deletes remote remotes/origin/gitee
```
4. Abp default tenant and identity values
```
#for not logged in
MultiTenancyEnabled=false; => AbpSession.UserId=null;&AbpSession.TenantId=1
MultiTenancyEnabled=true; => AbpSession.UserId=null;&AbpSession.TenantId=null
```
5. Windows bash run notepad in background
```
#remember to add **&** to the end
nohup notepad demo.sh &
```
6. CentOS inspect memory
```
free -m
# below command is more detailed
top
```
7. Set up VPN using PPTPD on centos [Manual](https://yq.aliyun.com/articles/427931)
8. The reason why I am not having my gitlab on my cloud machine so stable is that ***my server is not having enough memory*** to run docker gitlab, gitlab requires at least 2 gigabytes at least to serve as code version server
9. If you are going to set up a series of services, and you can specify the ports, for instance, you are using docker, I feel mapping the ports in a range is much easier to remember, eg. 18029,18030,18031
10. Mysql check and set connection count:
```
mysql -u root -p
show processlist;
#Or
mysqladmin -uroot -p*** status
```
11. Show logs **from file end using tail** on CentOs:
```
#equal to -n 100, -f means follow, show last 100 lines
tail -100 webapp.log
#show first 100 lines
head 100 webapp.log
# using sed to specify range of lines
sed -n '5,10p' webapp.log
```
12. Show a certain field in every line:
```
#-F specifies the splitter is white space, **awk** is a pattern scan and processing language 
docker ps| awk -F ' ' '{print $2}'
```
13. **Statistic** lines in a file in Linux
```
#-w for words -c for bytes
wc -l webapp.log
```
14. **Sed** search and replace content in file
```
#-i.bak backs up the file to .bak file and saves the changes, like below application.yml.bak
sed -i.bak s/0.0.0.0/192.168.1.7/g application.yml
```
15. Linux command **alias**
```
#uncomment alias in .bashrc or use \command, eg. \cp src dest
alias
```
16. **WGET to download file, curl -X get url to issue request**
17. View java processes on CentOS, use **jps**
18. User and group management in CentOS
```
#add group es
groupadd es
#add user to group
useradd es -g es
#show groups
cat /etc/group
#show user infos
cat /etc/passwd
#show user group
groups es
#modify user es password
passwd es
```
19. Linux create soft link shortcut
```
ln -s /srcdir/ linkname
rm -rf linkname
```
20. **zip** to pack folder, and **unzip** to unpack, **tar -zxvf filename.tar.gz** to unpack package
```
#pack
tar -cvjpf etc.tar.bz2 /etc
#view
tar -tvjf　etc.tar.bz2
#unpack
tar -xvjf　etc.tar.bz2　
#network
netstat -anp|grep someport
```
21. iptables firewall usage:
```
iptables -A INPUT -p tcp --dport 9001 -j ACCEPT
iptables -A OUTPUT -p tcp --sport 9001 -j ACCEPT
iptables -L -n
service iptables save
```
22. Docker remove stopped containers
```
#-f option removes all containers
docker rm $(sudo docker ps -a -q)
```
23. Pip install specify target folder
```
pip install --target=/Volumes/o/pipsource tensorflow
```
24. Mac and linux, rename files or folders
```
#rename is also effective for folders
rename s/oldpart/newpart/ `ls`
```
25. Centos a program start with system
```
#Meaning same to below commond, like alias, will redirect
chkconfig sendmail on
#This service starts at system startup
systemctl enable sendmail
```
26. Configure mail server using sendmail [Setup](https://tecadmin.net/install-sendmail-server-on-centos-rhel-server/)
```
#View mail queue
mailq
#Send mail
echo "test content"|mail -s "TestSubject" mail@caloch.cn
#See logs
cat /var/log/maillog
```
27. Remember to use telnet tool to check destination server and port is accessible
```
yum install -y telnet
telnet caloch.cn 25
```
28. Docker change and migrate default data repository
```
# For current version I am using
dockerd --data-root /home/docker
```
29. Configuration management in .net core[Explanation and Comparison Mainly on Consul](https://www.cnblogs.com/chenug/p/9610172.html)
```
```
30. How to call XiaoAi classmate with XiaoMi blue tooth ear phone youth version:
```
1. Short press call button
2. Hold and press call button a second time for 2 seconds
```
31. Linux **"cd"** change to previous directory, **cd -**
32. Elasticsearch everything right, but meet with error complaining Java version too low, but java_home is java8
```
Hints:
1. Make sure you are trying to start elasticsearch under anti-root account
2. When you have switched to ie. user "es", switch to elasticsearch bin folder from root dir again, ie. cd /home/elasticsearch/es6.*/bin
3. Run "sh elasticsearch -d"
```
33. Sending List<string> in c# webapi on URL
```
#It should be able to receive List<string> with multi-values for the parameter
http://192.168.31.81:18040/api/services/app/ConfigCenter/GetServiceConfigAsync?serviceDir=ConfigCenter&settings=appsettings.json&settings=appsettings.Development.json
```
34. A Loop to handle C# Json data tree, flatten to tree
```
           //start loop of content of new setting file
                    foreach (var newItem in newSettings)
                    {
                        var newSettingVal = newItem.Value;

                        JToken originalVal = originalContent;

                        var keyIndexerArray = newItem.Key.Split(':');

                        var newVal = new JObject();
                        var newValObj = new JObject();
                        for (int i = 0; i < keyIndexerArray.Length; i++)
                        {
                            var key = keyIndexerArray[i];
                            newVal[key] = new JObject();
                            if (0 == i) newValObj = newVal as JObject;
                            if (i == keyIndexerArray.Length - 1) newVal[key] = newSettingVal;
                            newVal = newVal[key] as JObject;
                        }

                        originalContent.Merge(newValObj);

                    }
```
35. Use of NewtonSoft JToken select
```
            var a = @"{a:{b:{c:1}}}";
            JObject jobj = JObject.Parse(a);
            //var obja = jobj["a"];
            //var objb = obja["b"];
            //var objc = objb["c"];
            var expression = "a:b:c";
            var expList = expression.Split(':').ToList();
            var lastEl = expList.Last();
            expList.RemoveAt(expList.Count - 1);
            var jPath = string.Join('.', expList.ToArray());
            bool assert = jPath == "a.b";
            JToken dest = jobj.SelectToken(jPath);
            dest[lastEl] = 5;
//Result is {a:{b:{c:5}}}, variable jobj is modified
```
36. The use of **sed** command explanation in details [Sed](https://m.pythontab.com/article/1324)
```
sed -i "s/old/new/g" {fileName}
#"s/" stands for to replace, **substitute for**, substitution,"stitute" is word root for "stand"
#g stands for the whole line globally
# execute multi replace, ^ for start of whole text, $ for end of whole text, /& to append
#below line to append newstart to text and replace and append to tail the tail message
sed -I "s/^/newstart&/g; s/$/&{tail}/g"

```
37. The **read** command in shell
```
avariable=54
#should not include $ to apply new value from input read, below line changes the value of variable to new read from shell
read avariable
```
38. EFCore create migration and update database
```
dotnet ef migrations add {MigrationName} -c {DbContextName}
dotnet ef database update -c {DbContextName}
```
39. EFCore create database at on runtime
```
RelationalDatabaseCreator databaseCreator = 
    (RelationalDatabaseCreator) context.Database.GetService<IDatabaseCreator>();
databaseCreator.CreateTables();
```
40. [EF build a model on runtime](https://romiller.com/2012/03/26/dynamically-building-a-model-with-code-first/)
<details>

<summary>EFCore dynamically add entity set into DbContext. </summary>

```
//way1:
[AttributeUsage(AttributeTargets.Class)]
public class PersistentAttribute : Attribute
{
}
//Scan all assemblies and types and add to dbcontext dynamically
public class MyContext : DbContext
{
  protected override void OnModelCreating(DbModelBuilder modelBuilder)
  {
//Generates entity dbsets for Persistent annotated entity types from all assemblies
    var entityMethod = typeof(ModelBuilder).GetMethods().FirstOrDefault(m => m.Name == "Entity");

    foreach (var assembly in AppDomain.CurrentDomain.GetAssemblies())
    {
      var entityTypes = assembly
        .GetTypes()
        .Where(t =>
          t.GetCustomAttributes(typeof(PersistentAttribute), inherit: true)
          .Any());

      foreach (var type in entityTypes)
      {
        entityMethod.MakeGenericMethod(type)
          .Invoke(modelBuilder, new object[] { });
      }
    }
  }
}
//------
//way2: An Alternative Using EntityConfiguration<TEntity>
public class MyContext : DbContext
{
  protected override void OnModelCreating(DbModelBuilder modelBuilder)
  {
    var addMethod = typeof(ConfigurationRegistrar)
      .GetMethods()
      .Single(m => 
        m.Name == "Add" 
        && m.GetGenericArguments().Any(a => a.Name == "TEntityType"));

    foreach (var assembly in AppDomain.CurrentDomain
      .GetAssemblies()
      .Where(a => a.GetName().Name != "EntityFramework"))
    {
      var configTypes = assembly
        .GetTypes()
        .Where(t => t.BaseType != null
          && t.BaseType.IsGenericType
          && t.BaseType.GetGenericTypeDefinition() == typeof(EntityTypeConfiguration<>));

      foreach (var type in configTypes)
      {
        var entityType = type.BaseType.GetGenericArguments().Single();

        var entityConfig = assembly.CreateInstance(type.FullName);
        addMethod.MakeGenericMethod(entityType)
          .Invoke(modelBuilder.Configurations, new object[] { entityConfig });
      }
    }
  }
}
//To handle model changes
var config = new DbMigrationsConfiguration<MyContext> { AutomaticMigrationsEnabled = true };
var migrator = new DbMigrator(config);
migrator.Update();
```
</details>

41. C# IL Programming to create methods dynamically, the things important to know are opcodes!
```
public delegate void VoidNoParamsMethod();
DynamicMethod dm = new DynamicMethod("SetValueMethod", null, new Type[] { /*typeof(object), typeof(object)*/ }, true);
            ILGenerator generator = dm.GetILGenerator();
            generator.DeclareLocal(typeof(int));    //声明变量
            generator.Emit(OpCodes.Ldc_I4, 123);
            generator.Emit(OpCodes.Stloc_0)
 MethodInfo toStringMethodInfo = typeof(Int32).GetMethod("ToString", new Type[] { });
            generator.Emit(OpCodes.Call, toStringMethodInfo);

//将函数作为 委托
VoidNoParamsMethod delegateMethod = (VoidNoParamsMethod)dm.CreateDelegate(typeof(VoidNoParamsMethod));
delegateMethod.Invoke();



```
42. On Distinct in C#, when comparing, equality comparer gethashcode method using obj.tostring.gethashcode() works fine, how to calculate this hashcode?
```
    public class SameLangTextEqualityComparer : IEqualityComparer<LanguageTextListDto>
    {
        public bool Equals(LanguageTextListDto x, LanguageTextListDto y)
        {
            return x.Key == y.Key && x.BaseValue == y.BaseValue && x.TargetValue == y.TargetValue;
        }

        public int GetHashCode(LanguageTextListDto obj)
        {//must be overall unique, obj.targetvalue.gethashcode throws exception, but below works.
            return obj.ToString().GetHashCode();
        }
    }
```
43. How to query MongoDb on nested objects:
```
//condition can be $eq, $lt, $ht, etc. Refer to the official documents for more information on my Wiki page of official documents page.
db.MongoEditorTree.find({"formConfigData.formInfo.version":{ $eq: 48}})
db.MongoEditorTree.find({"formConfigData.formInfo.version":48})
```
44. Ways to record http request time using httpclient[Record time elapsed](https://stackoverflow.com/questions/53567006/how-to-get-elapsed-time-getting-rest-get-request-in-async-await-with-httpclien)
```
.Change Log Level to Information or Trace

{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      //"System.Net.Http.HttpClient": "Information"
    }
  }
}
Sample output

info: System.Net.Http.HttpClient.MyClient.LogicalHandler[100]
  Start processing HTTP request GET https://api.github.com/repos/aspnet/docs/branches

info: System.Net.Http.HttpClient.MyClient.ClientHandler[100]
  Sending HTTP request GET https://api.github.com/repos/aspnet/docs/branches

info: System.Net.Http.HttpClient.MyClient.ClientHandler[101]
  Received HTTP response after 682.9818ms - OK

info: System.Net.Http.HttpClient.MyClient.LogicalHandler[101]
  End processing HTTP request after 693.1094ms - OK
2.public class TimingHandler : DelegatingHandler
{
    private readonly ILogger<TimingHandler> _logger;

    public TimingHandler(ILogger<TimingHandler> logger)
    {
        _logger = logger;
    }

    protected override async Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, 
        CancellationToken cancellationToken)
    {
        var sw = Stopwatch.StartNew();

        _logger.LogInformation("Starting request");

        var response = await base.SendAsync(request, cancellationToken);

        _logger.LogInformation($"Finished request in {sw.ElapsedMilliseconds}ms");

        return response;
    }
}
```
45. Execute async method in console main method
```
 // 声明一个委托实例
            Action act = async () =>
             {
                 await RunAsync();
             };

            // 执行委托
            act();
```
46. Use of ThreadLocal<T> or AsyncLocal<T> in C#
```
//This keeps the value the same in threads
```
47. Computers use byte as address accumulation unit. Eg. int type each time adds 4, ie. 4bytes, but it counts in bytes. Pointers add method each time adds one corresponding unit.
48. When to use C# unsafe code [Doc](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/unsafe-code-pointers/)
```
//Unsafe can increase software performance in some cases, and interaction with native code requires unsafe code blocks and pointers. 
```
49. How to see windows expiration time:
```
1. Windows+R
2. lmgr.vbs -xpr
3. See it.
```
50. Ip address and the categories [IP Explained](https://baike.baidu.com/item/IP%E5%9C%B0%E5%9D%80/150859?fr=aladdin)
51. **"yum install -y java-1.8.0-openjdk*"**, dir: /usr/lib/jvm, vi /etc/profile, **yum install gcc-c++.x86_64**
52. Subnet mask,hosts count, subnets, ip substitution, broadcast and multicast [Ip Addr](https://jingyan.baidu.com/article/ae97a646d936ddbbfd461d02.html)
53. logout ssh from linux: **logout**
54. ***Linux login without password with anti-root account***
```
1. create user on linux same with current machine username: eg windows admin, then create admin, then passwd admin to set the password of admin
2. ssh-keygen to create ssh key on current machine
3. ssh-copy-id {destMachineIp}: eg "ssh-copy-id 192.168.1.7", and input password to ensure copy success
4. login without password is available now: **"ssh 192.168.1.7"**, this logs in with user admin
```
55. Linux remote execute command: **"ssh 192.168.1.7 "cd /home ; ls""** or **"ssh admin@192.168.1.7 'cd /home ; ls'"**, below to execute script
```
#!/bin/bash 
#上面行指定解释器specify intepretor,下面行重定向标准错误到标准输出，输出重定向到空设备表示不输出, redirect standard output to null device, and error to standard output,<<eeooff 和eeooff可以为其他内容，为开始结束符，如<<jieshule, jieshule
ssh 192.168.1.7 > /dev/null 2>&1 <<eeooff  
cd ~
touch test.txt
exit
eeooff
echo done

```
56. **Flexibly use alias command as command shortcuts, eg "alias srv=ssh 192.168.1.7"**
57. Curl to issue http post request or download files
```
curl -X POST {url} -H "{header1}" -H "{header1}" -d ""
curl -o a.html www.baidu.com
```
58. Efcore query sql to viewmodel or dto
```
await IocManager.Instance.Resolve<QueryDbContext>().Query<JObject>().FromSql("select * from users").AsNoTracking().ToListAsync();
```
59. Mysql table or view definition clauses:
```
show tables;
show columns from {tableName};
descibe {viewOrTable};

```
60. **AutoMapper Dto mapping sucks with lazy loading**
61. 3rd layer switcher explained [3rdLayerSwitcher](http://network.51cto.com/art/201711/558221.htm?utm_source=tuicool&utm_medium=referral)
62. ExecuteNonquery returns -1 always, ExecuteScarlar returns first row first column as object like count(*)
63. Today when I was running Exceptionless which used to run really well, I was getting no data, no exception thrown in Exceptionless, finally I noticed the server time was not right, it was 2015, when I corrected the server time, the data came back, time on the server was reset by power failure yesterday, strange hardware or OS problem, I fixed it, trouble shooting is really a detective job!
64. Unit testing aspnetboilerplate framework [Article](https://www.jianshu.com/p/4876599247d5) [Explained](https://www.cnblogs.com/zd1994/p/7705069.html)
65. When initializing a DTO, to substitute child which has a parent, if validation is on parent, should avoid creating initial value for navigation property in child, i.e. should leave it null!!!Or else, validation won`t stop!As to automapper, just make sure every property has same name and type, just ignore the methods or functions!Creation of Dto is,
initialize the List or Array, but to substitution children or parent, it depends.
66. Make domain model constructor private, but still add domain events to constructor so that activator creates instance and triggers the event!
67. Unit testing EF Core [InMemoryDbSqlite](https://docs.microsoft.com/en-us/ef/core/miscellaneous/testing/sqlite)
68. Linux show file last modification time **ls -l --time-style=long-iso**
69. Hangfire and Cron [Cron Expression](https://en.wikipedia.org/wiki/Cron#CRON_expression)
70. Newer version or current version of ASPnetboilderplate only supports specifying http vers in Application method, no interface is needed, and specifying http verbs in application service interface makes no sense! Complex type must be past through anti-get methods.
71. Regular expression should have no specific symbol in full match, square brackets must be included to match groups
```
'@"^(\d+)[|](\d+)$"' for '23|34'
```
72. Check whether crontab is executing jobs:
```
crontab -e
* * * * * env > /tmp/env.output

cat /tmp/env.output

crontab -r
```
73. Datetime string format options in C# [Datetime format string](https://docs.microsoft.com/zh-cn/dotnet/standard/base-types/custom-date-and-time-format-strings) [Github Doc](https://github.com/dotnet/docs.zh-cn/blob/live/docs/standard/base-types/custom-date-and-time-format-strings.md)
74. curl complex usage
```
curl -X GET www.baidu.com -F "filepath" -H "a:2334" -d "{a:2}" -v
```
74. 字符串替换技巧： string replacement trick **echo $str|sed s/true/11/g**
75. Mac docker images and containers store place change:
```
Mac下Docker的数据文件目录在~/Library/Containers/com.docker.docker/Data，你可以把整个目录搬到另外一块硬盘上：

mv ~/Library/Containers/com.docker.docker/Data /mnt/docker
然后建立一个软链接链接回来就可以了：

ln -s /mnt/docker/Data ~/Library/Containers/com.docker.docker/Data
```
76. Vs git client submit single or partial changes:
```
1. right click file or bunch
2. add to temporary store
3. submit temporary data
4. sync
```
77. AutoMapper by default can execute map between two objects of same type, but, if map is not configured, dest object is not modified.
78. Visual Stuio customize code snippet
```
ctrl+k, ctrl+b or tools-> custom snippets
open folder, and write new snippets following the samples
```
79. In vscode
```
press F1, then customize the snippets
Folder path:
Mac/Linux:  $HOME/.vscode/extensions/
Windows: %USERPROFILE%\.vscode\extensions/
```
80. Using ***npm link {packageName}*** to link npm packages locally
81. EF, to change column type of a table, must empty table data first
82. JObject convert failure case: colname same with wrong datatype 
83. **IPassivable** defines IsActive for entities
84. EF Core discriminator to mark inherited class hierachy [Currently only TPH is supported, others are considered for inclusion](https://www.learnentityframeworkcore.com/inheritance)
```
//put to dbcontext on model creating
            modelBuilder.Entity<WorkItemBase>()
            .HasDiscriminator<string>("workitem_type")
            .HasValue<WorkItem>("workitem")
            .HasValue<WorkItemFinished>("workitemfinished");

```
85. Dotnet core migration error, the specified version is not installed solution:
**Mark efcore dbcontext project as start up project**

86. Pure quey use no transaction to be performant
87. Using JObject to clone, or direct implement ICloneable, suddenly thought of:
```
//1. searilize to json
//2. use string.clone()
//3. desearialize to jobject
//4. to object type
WorkItem b = JObject.FromObject(JObject.FromObject(mi2).ToString().Clone()).ToObject<WorkItem>();
WorkItem b = JObject.FromObject(mi2).ToObject<WorkItem>();
```
88. EF spefify foreign key deletion strategy: ** If foreign key field in sub model is required, ie. not null, the strategy would be Cascade, or else, if nullable foreign key field, deletion strategy is Restrict **
89. flex-wrap attribute on container to enable new line
```
* {
  margin: 0 auto;
  font-family: Helvetica;
}
html {
  background-color: #e9e9e9;
}
body{
  display:flex;
  flex-wrap: wrap;
}
.top{
  width:100%;
  height:20px;
  background:yellow;
}
.left{
  background:red;
  width:50px;
  height:100px;
}
.main{
  background:green;
  width: calc(100% - 100px);
  height:100px;
}
.right{
  width:50px;
  background:pink;
}
.bottom{
  width:100%;
  height:30px;
  background: blue;
}
<div class="top">
</div>
<div class="left">
  
</div>

<div class="main">

</div>

<div class="right">
</div>
<div class="bottom">
</div>

```
90. Use JObject Merge method to replace clone
```
            JObject a = JObject.FromObject(new { a = 2, b = 3, d = 5, e = 7 });
            JObject b = JObject.FromObject(new { a = 2, b = 4, d = 6 });
            JObject c = (JObject)a.DeepClone();
            c.Merge(b);
```
91. MAc view java_home: /usr/libexec/java_home -V, ~/.bash_profile edit, if permission denied error met with, see the hint, and correct the error: sample for mine once was, do not use semicolon;, but use colon:
92. Windows Notepad, append modification time after each edit:
```
.LOG
//Just add above line to beginning of the txt file, and the date and time will be inserted automatically
```
93. VMWare CentOs network bridge mode failure gainning IP address [Refresh networking configuration](https://jingyan.baidu.com/article/11c17a2ccb50c6f446e39dda.html)
94. Mysql backup whole database 
```
present=`date +%Y%m%d%H%M%S`
mysqldump -u{root} -p{passwd} {--all-databases}or{dbname} > all${present}.sql
```
95. ES5 的Object.defineProperty 类似c#的get set 语法糖的用法。Using this method can audit changes to a property and trigger a watch method.
96. Ansible [Common usage](https://blog.51cto.com/13858237/2163582)
97. VMWare 设置仅主机模式，编辑子网192.168.9.0，需要在当前网络连接上共享中允许共享给主机网络vmnet0,虚拟机内部设置：
```
192.168.9.3
192.168.9.1
dns:
114.114.114.114
8.8.8.8
```
允许ping通过本地电脑：在防火墙中允许列表里勾选 “文件和打印机共享”

98. VMWare 仅主机模式centos编辑网络配置连接外网， 在centos
```
su -
ip addr# 查看当前使用的网络我的是ifcfg-ens33,下面的对应更改
vi /etc/sysconfig/network-scripts/ifcfg-eth0  
#在文件后面追加入IpDns相关信息,我本来的可能是dns没有设置
IPADDR=192.168.9.4
NETMASK=255.255.255.0
GATEWAY=192.168.9.1
DNS1=114.114.114.114
DNS2=8.8.8.8
#上面五行保存到该文件
ping www.baidu.com #可以ping通
```
若想主机外面主机通信，还可以点右下角虚拟机网络图标，添加新网卡，使用桥接通信，双网卡模式配置
```
cp ifcfg-ens33 ifcfg-ens37 # 34不管用，37可以
vi ifcfg-ens37
#BOOTPROTO如果是dhcp则把它改为none或者static均可
#名称的device都改掉，ip也改掉，为192.168.9.20
service network resart
#在本机上ping 192.168.9.20，可以ping通，在虚拟机上可以看到ip地址为ens37 192.168.9.20,理论上本地局域网的机器可以通过这块桥接的网卡连接到虚拟机
```
99. Centos modify hostname permantly: vi /etc/hostname, temperarily hostname {newname}
100. linxu install .rpm packages
```
rpm -ivh {***}.rpm
#for repeative install, add --replacepkgs
#for legacy files, add --replacefiles
#for lacking of dependencies, add --nodeps
#to force install and ignore dependencies and file conflicts, add --force
```