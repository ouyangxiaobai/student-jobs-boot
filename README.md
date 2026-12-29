# 大学生兼职信息平台

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/51183) · [GitHub](https://github.com/ouyangxiaobai/student-jobs-boot) · [Gitee](https://gitee.com/asdfasdasdfe/student-jobs-boot)

本项目用 Spring Boot、JPA 和 FreeMarker 实现兼职信息浏览、企业岗位维护及求职申请。使用者可以从求职和招聘两个角度检查同一条岗位信息。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 账号登录

![账号登录](docs/1.png)

### 岗位发布表单

![岗位发布表单](docs/2.png)

### 岗位管理

![岗位管理](docs/3.png)

### 资讯页面

![资讯页面](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 12 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE db_lagou CHARACTER SET utf8mb4;
USE db_lagou;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8 和 Maven。在 [开发配置](src/main/resources/application-dev.properties) 填写数据库信息，创建 local/photos 目录。JavaMail 已改用 Maven 依赖，原测试邮件工具不随包分发。若要使用邮箱验证，需在本地设置 yjq.sender.email 下的账号、口令和发件地址。执行 `mvn spring-boot:run`，访问 `http://localhost:8082/`。

请勿将本机数据库口令提交到仓库。

## 功能检查

创建测试企业和候选人资料，发布一条虚构的校内兼职，检查职位搜索、申请和企业端接收记录。请勿使用真实简历、联系方式或证件。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
