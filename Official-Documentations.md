1. AutoMapper [Official](https://automapper.readthedocs.io/en/latest/Static-and-Instance-API.html)
2. Docker-Compose Tutorial **<u>[Official Docker-Compose](https://docs.docker.com/compose/gettingstarted/)</u>** <u>[Docker Machine](https://docs.docker.com/machine/install-machine/#how-to-uninstall-docker-machine)</u> **<u>[Docker](https://docs.docker.com/get-started/)</u>** [Docker Compose Explanation And Combat](https://blog.csdn.net/pushiqiang/article/details/78682323) [Another Tutorial](https://blog.csdn.net/chinrui/article/details/79155688) 
3. Kubernetes <u>[Official Documentation](https://kubernetes.io/docs/home/?path=browse)</u>  <u>[Another Tutorial](https://blog.csdn.net/Dustin_CDS/article/details/79439596)</u> [Chinese Documentation](https://www.kubernetes.org.cn/course/page/2) [Tutorials](https://kubernetes.io/docs/tutorials/kubernetes-basics/deploy-app/deploy-interactive/)
4. [Spring Cloud](https://springcloud.cc/)
5. NodeJs [Official Chinese](http://nodejs.cn/api/net.html)
6. Linux [Official Docs](https://www.linux.org/docs/)
7. Python [Official Docs Python3](https://docs.python.org/3/)
8. C# [Official](https://docs.microsoft.com/zh-cn/dotnet/csharp/programming-guide/)
10. Dotnetcore [Official](https://www.microsoft.com/net/learn/dotnet/hello-world-tutorial)
11. ABP [Official](https://aspnetboilerplate.com/Pages/Documents)
12. Nuxt [Official](https://nuxtjs.org/guide/installation)
13. Vue [Official](https://cn.vuejs.org/v2/guide/)
14. React [Official](https://reactjs.org/docs/getting-started.html)
15. Entity Framework [Official](https://docs.microsoft.com/zh-cn/ef/core/)
16. VS Code [Official](https://code.visualstudio.com/docs)
17. T4 [Official](https://msdn.microsoft.com/zh-cn/library/bb126445.aspx)
18. MockJs [Official](http://mockjs.com/)
19. Salesforce [Official](https://developer.salesforce.com/) [Chinese](https://www.salesforce.com/cn/products/platform/overview/)
20. Html5 [Html5 Specifications](https://www.w3.org/TR/html5/infrastructure.html#xml)
21. MassTransit [Origin](http://masstransit-project.com/MassTransit/)
22. Git [Chinese](https://git-scm.com/book/zh/v2)
23. BPMN [Official](http://www.bpmn.org/)
24. Maven [Official](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html) 
25. Maven packages [Repository](https://mvnrepository.com/artifact/io.joynr.java.core/clustercontroller-inprocess-runtime/1.6.0)
26. Gradle [Official](https://docs.gradle.org/current/userguide/installation.html)
27. Ant [Official](http://ant.apache.org/manual/index.html)
28. Swift [Official Blog](https://developer.apple.com/swift/blog/) [Documentation](https://swift.org/documentation/#the-swift-programming-language)
29. [IOS official development library](https://developer.apple.com/documentation/uikit/about_app_development_with_uikit)
30. [Android Official Doc](https://developer.android.google.cn/docs/)
31. [Java](https://docs.oracle.com/en/java/javase/11/)
32. ECMA Script 6 [Doc](http://es6-features.org/#TypedArrays)
33. Learn C [C Tutorial](https://www.learn-c.org/)
34. CPlusPlus [CPP Tutorial](http://www.cplusplus.com/doc/tutorial/)
35. On windows: [Running Docker and Kubernetes](http://dockone.io/article/8136)
36. Difference among docker, docker-compose, kubernetes [Comparison](https://stackshare.io/stackups/docker-compose-vs-docker-swarm-vs-kubernetes)
37. StackShare[Welcome](https://stackshare.io/onboarding/welcome)
38. Perl [Official](https://www.perl.org/docs.html)
39. Workflow-core [CTOLib..:),I like the name,aha](https://github.com/danielgerlag/workflow-core)
40. VsCode tutorial for Java [Java tutorial](https://code.visualstudio.com/docs/languages/java)
41. Windows Workflow [Developer's introduction](https://msdn.microsoft.com/en-us/library/ee342461.aspx)
42. Serializing HttpRequest to params JObject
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