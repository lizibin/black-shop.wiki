# 后端技术选型
框架| 版本 |  描述 | maven | doc
-|-|-|-|-
Spring Boot | 2.1.13.RELEASE  | Spring Boot可以轻松创建可以运行的独立的，基于生产级Spring的应用程序。我们对Spring平台和第三方库进行了自以为是的观点，以便您可以尽量少开始。大多数Spring Boot应用程序需要非常少的Spring配置。 | [查看](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-dependencies) | [打开](https://docs.spring.io/spring-boot/docs/2.1.13.RELEASE/reference/html/ )
Spring Cloud | Greenwich.SR5 | Spring Cloud为开发人员提供了快速构建分布式系统中一些常见模式的工具（例如配置管理，服务发现，断路器，智能路由，微代理，控制总线）。 | [查看](https://mvnrepository.com/artifact/org.springframework.cloud/spring-cloud-dependencies)|[打开](https://cloud.spring.io/spring-cloud-static/Greenwich.SR5/)
Spring Cloud Alibaba | 2.1.2.RELEASE | Spring Cloud Alibaba 致力于提供微服务开发的一站式解决方案。此项目包含开发分布式应用微服务的必需组件，方便开发者通过 Spring Cloud 编程模型轻松使用这些组件来开发分布式应用服务。| [查看](https://search.maven.org/artifact/com.alibaba.cloud/spring-cloud-alibaba-dependencies) | [打开](https://spring-cloud-alibaba-group.github.io/github-pages/greenwich/spring-cloud-alibaba.html)
Spring Cloud Gateway| 依赖SpringCloud | 提供统一的路由方式，并且基于Filter链的方式提供了网关基本的功能，例如：安全，监控/埋点，和限流等。| 依赖SpringCloud | [打开](https://cloud.spring.io/spring-cloud-static/Greenwich.SR5/single/spring-cloud.html#_spring_cloud_gateway)
Nacos | 依赖SpringCloudAlibaba | nacos是一个更易于构建云原生应用的动态服务发现、配置管理和服务管理平台。| 依赖SpringCloudAlibaba | [打开](https://nacos.io/zh-cn/docs/quick-start.html)
Sentinel | 依赖SpringCloudAlibaba | 把流量作为切入点，从流量控制、熔断降级、系统负载保护等多个维度保护服务的稳定性。| 依赖SpringCloudAlibaba | [打开](https://sentinelguard.io/zh-cn/docs/introduction.html)
Undertow | 依赖SpringBoot |Undertow 是红帽公司开发的一款基于 NIO 的高性能 Web 嵌入式服务器 | 依赖SpringBoot | [打开](http://undertow.io/undertow-docs/undertow-docs-2.0.0/index.html)
Druid | 1.1.18 | Druid 是一个分布式内存实时分析系统，用于解决如何在大规模数据集下进行快速的、交互式的查询和分析的问题。| [查看](https://mvnrepository.com/artifact/com.alibaba/druid-spring-boot-starter) | [打开](https://druid.apache.org/docs/latest/design/index.html)
# 前端技术选型

# 项目架构图
![系统架构图.jpg](https://github.com/lizibin/black-shop/blob/master/doc/pic/%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84%E5%9B%BE.jpg)