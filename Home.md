## jutf使用说明 ##
jutf主要解决两个问题
* 数据准备：单测方法开始前执行指定的sql文件，单测方法执行完成后回滚数据
* 恢复污染对象：恢复spring容器中被mockito污染的对象

***
如果你项目中使用了kepler：https://github.com/Kepler-Framework/Kepler-All,

----------
### 步骤一 ###
修改pom文件,增加如下jar包依赖
```xml
<dependency>
	<groupId>com.github.knightliao.test</groupId>
	<artifactId>jutf</artifactId>
	<version>1.0.1-SNAPSHOT</version>
	<scope>test</scope>
</dependency>
```
* 项目中常用数据库是mysql，但单测中不推荐使用mysql作为测试数据源；因为当多人同时运行单元测试时，有可能产生死锁，导致单测失败
* 推荐使用内存数据库H2，这样一来单测运行绝对隔离，不会互相干扰。缺点是：H2只支持标准sql
如果使用H2，请增加如下依赖：
```xml
<dependency>
	<groupId>com.h2database</groupId>
	<artifactId>h2</artifactId>
	<version>1.3.174</version>
	<scope>test</scope>
</dependency>
```