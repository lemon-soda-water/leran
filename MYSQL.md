# MYSQL

### 简介

 MySQL 是最流行的关系型数据库管理系统，在 WEB 应用方面 MySQL 是最好的 RDBMS(`Relational Database Management System：关系数据库管理系统`)应用软件之一。

  数据库（Database）是按照数据结构来组织、存储和管理数据的仓库。

  每个数据库都有一个或多个不同的 API 用于创建，访问，管理，搜索和复制所保存的数据。

  我们也可以将数据存储在文件中，但是在文件中读写数据速度相对较慢。

  所以，现在我们使用关系型数据库管理系统（RDBMS）来存储和管理大数据量。所谓的关系型数据库，是建立在关系模型基础上的数据库，借助于集合代数等数学概念和方法来处理数据库中的数据。

  RDBMS 即关系数据库管理系统(`Relational Database Management System`)的特点：

- 1.数据以表格的形式出现
- 2.每行为各种记录名称
- 3.每列为记录名称所对应的数据域
- 4.许多的行和列组成一张表单
- 5.若干的表单组成database

### 下载和安装

  下载之前先检查一下本地有没有安装`MYSQL`，如果你是用rpm安装, 检查一下RPM PACKAGE：

```bash
rpm -qa | grep -i mysql # -i 忽略大小写
```

  如果不是用rpm安装，那么可以去系统中查找有没有安装过`MYSQL`。

  官网：https://www.mysql.com

   打开官网，点击`DOWNLOADS`，然后点击 `MySQL Community(GPL) Downloads(MySQL社区GPL下载)`，继续点击 `MySQL Community Server(MySQL社区服务器)`，选择你所需要的操作系统版本的`MySQL`。如果安装Windows 系统下MySQL ，推荐下载 MSI安装程序；点击 Go to Download Page 进行下载即可

  Windows下的MySQL安装有两种安装程序

* mysql-installer-web-community-8.0.25.0.msi 下载程序大小：2.4M；安装时需要联网安装组件。


* mysql-installer-community-8.0.25.0.msi 下载程序大小：435.7M；安装时离线安装即可，**推荐**。

Linux系统可以选择使用rpm安装。

#### 安装

  点击打开下载的`MySQL`包`(mysql-install-community-verison.msi)`。

  选择`Custom`自定义安装，点击`next`

  进入下一步后，你可以看到`Available Products`，点击`MySQL Servers`左边的`+`号，一直点击`+`号，直到出现`MySQL Server verison -X64`，点击右箭头，将`MySQL Server verison -X64`放到`Products To Be installed`

  当`MySQL Server verison -X64`放进`Products To Be installed`后，点击`MySQL Server verison -X64`，下面会出现`Aovanced Options`，点击`Aovanced Options`，出现一个选项，意思是`MySQL`安装在哪个目录和保存数据在哪个目录。

   点击`next`，再点击`Execute`，安装完成，点击`next`，进行配置。

  `Config Type`： 选择`Development Computer`(开发者电脑)

  默认选择`TCP/IP`连接，端口号`3306`，你也可以修改端口号（但是不建议）。

  点击`next`，在8.0中，你可以选择加密算法，默认是新的加密算法，你也可以选择5.x版本的加密算法。

  点击`next`，需要设置root密码。

  点击`next`，可以指定`MySQL`服务的名称，建议`Start the MySQL Server at System Startup`勾选，意思是电脑启动时，是否启动`MySQL`服务。

  点击`next`，再点击`Execute`，等待配置完成(出现打勾)，点击`finish`，一直点击，直到完成。

#### 配置环境变量

  安装完`MySQL`后，需要在系统环境变量配置一下`MySQL`的环境，在系统变量中的`path`变量下，新建一个环境变量，用于指向`MySQL`安装的路径。如：

  **D:\ProgramData\MYSQL\MYSQL8.0\bin**

  路径要到`bin`文件才算结束。

  配置完系统环境变量后，使用`mysql --version`可以查看当前`MySQL`版本。

#### 登录MySQL

  首先查看`MySQL`服务启没启动。

  你可以去系统的服务查看，可以停止或者启动。

  还可以使用命令行工具，如果你是Windows系统

```mysql
# 启动MySQL服务 服务名一般是 MYSQL80
net start MySQL服务名

# 关闭MySQL服务
net stop MySQL服务名
```

  `MySQL服务名在安装时就配置`

  然后使用mysql -hlocalhost -P3306 -uroot -p 进行登录，在Enter password：录入初始化密码。

  Linux系统可以使用rpm启动。

### 演示MySQL的使用

  首先得连接数据库，使用mysql -hlocalhost -P3306 -uroot -p 进行登录

1、查看所有数据库

```mysql
show databases;
```

  如果你是刚开始使用`MySQL`，会发现有4个默认的数据库

  `information_schema`： 是`MySQL`自带的数据库，主要保存`MySQL`数据库服务器的系统信息，比如数据库名称、数据库表的名称、字段名称、存取权限、数据文件所在的文件夹和系统使用的文件夹等等。

  `performance_schema`： 是`MySQL`自带的数据库，可以监控`MySQL`的各类性能指标。

  `sys`： 是`MySQL`自带的数据库，主要作用是以一种更容易理解的方式展示`MySQL`数据库服务器的各类性能指标，帮助系统管理员和开发人员监控`MySQL`的技术性能。

  `mysql`： 是`MySQL`自带的数据库，主要保存MySQL数据库服务器运行时需要的系统信息，比如数据文件夹、当前使用的字符集、约束检查信息等等。

2、创建自己的数据库

```mysql
create database 数据库名;

# 示例; 创建 myDatabase1 数据库
create database myDatabase1;
```

3、使用数据库

```mysql
use 数据库名;

# 示例; 使用 myDatabase1 数据库
use myDatabase1;
```

  如果没有使用`use`语句，后面针对数据库的操作也没有加数据名的限定，那么就会报错(没有选择数据库)。

  使用完`use`语句后，接下来的SQL语句都是针对同一个数据库时，那就不用重复`use`了，如果要针对另一个数据库，那么要重新`use`。

4、查看某个数据库所有表格

  先`use`某个数据库，如：

```mysql
use myDatabase1;
```

  然后使用下面命令可以查看数据库中的所有表

  ```mysql
show tables;
  ```

  不用`use`命令，则

```mysql
show tables from 数据库名;

# 示例; 查看 myDatabase1 数据库所有表格
show tables from myDatabase1;
```

5、创建一张表

```mysql
create table 表名(字段名 类型, 字段名 类型, ...);

# 示例; 创建 test 表
# int 表示类型为 整型数值 , 如 1、2、100
# varchar(15) 表示类型为 字符串类型, 但长度不能超过15。
create table test(id int, name varchar(15));
```

  创建数据需要用`,`符号分隔每一个字段和其类型。

  使用`show tables`重新查看数据库的表，你会发现原来是`Empty set`，现在多了一个叫`test`的表。

6、查看表中的所有数据

 ```mysql
select * from 表名;

# 示例; 查看 test 表中所有数据
select * from test;
 ```

  默认是空的(`Empty set`)，因为刚创建的表，是没有数据的。

7、往表中插入数据

```mysql
insert into 表名 values(数据1, 数据2, ...);

# 示例; 向 test 表中插入数据
insert into test values(1001, 'Tom');
```

  插入的数据要和字段的类型对应。

8、展示表创建的信息

```mysql
show create table 表名;

# 示例; 查看 test 表创建的信息
show create table test;
```

  如果你是5.X版本的`MySQL`数据库，使用`show create table 表名;`命令，你可以看到`DEFAULT CHARSET=latinl`，表示该版本数据库默认字符编码是`latinl`。

   这就会造成该表不能插入中文的数据。在8.0版本中，就没有这个问题，因为默认字符编码是`utf-8`。

9、查看数据库创建的信息

```mysql
show create database 数据库名;

# 示例; 查看 myDatabase1 数据库信息
show create database myDatabase1;
```

10、删除表格

```mysql
drop table 表名称;

# 示例; 删除 test 表
drop table test;
```

11、删除数据库

```mysql
drop database 数据库名;

# 示例; 删除 myDatabase1 数据库
drop database myDatabase1;
```



### MySQL的编码设置

  在5.X版本的`MySQL`中，默认编码设置为`latinl`，当往表格插入中文的字符串时会报错，所以需要将默认字符编码改为`utf-8`。

**问题解决**

步骤一：查看编码命令

```mysql
show variables like 'chaacter_%';
show variables like 'collation_%';
```

   使用`show variables like 'chaacter_%';`命令后，你可以看到`character_set_database`的值为`latinl`。

​    使用`show variables like 'collation_%';`命令后，你可以看到`collation_server`的值为`latin1_swedish_ci`。

步骤二：修改配置文件

  修改MySQL的数据目录下的`my.ini`配置文件。

  Windows10以上的系统，可以在此电脑，右击选择管理，最左侧下拉服务和应用程序，点击服务，找到`MySQL`服务，一般服务名称为`MySQL57`。右击该服务，选择属性；在可执行文件的路径中，你可以看到`my.ini`文件在哪个路径。

```bash
--defaults-file="C:\ProgramData\MYSQL\MYSQL5.7\my.ini"
```

  如果看不到完整路径，可以使用鼠标拖动，那么就可以看到完整路径。

  当然你还可以使用命令行查找(得连接并登录数据库)

```mysql
select @@datadir;
```

  因为一般`my.ini`一般在数据目录下。

  找到该文件，使用notepad++等高级记事本文件打开，使用记事本打开，可能会导致文件编码修改为”含BOM头“的编码，从而服务重启失败。

```ini
[mysql] # 大概63行左右, 在no-beep下添加
default-character-set=utf8

[mysqld] # 大概76行左右, 在其下添加
character-set-server=utf8
collation-server=utf8_general_ci
```

  上面代码中不需要加空格。

  修改之后重启`MySQL`服务(5.X版本)。可以通过命令行或者系统服务界面重启。

  如果使用`net stop 服务名`报错（发生系统错误5  拒接访问），是因为权限不够导致的，关闭命令行，选择以管理员身份运行CMD。再次使用`net stop 服务名`即可关闭服务。

  重新连接`MySQL`服务，`mysql -hlocalhost -P3306 -uroot -p `，输入密码。

  输入以下命令查看是否修改配置成功

```mysql
show variables like 'chaacter_%';
show variables like 'collation_%';
```

   使用`show variables like 'chaacter_%';`命令后，你可以看到`character_set_database`和`character_set_server`的值为`utf8`。

  使用`show variables like 'collation_%';`命令后，你可以看到`collation_server`和`collation_database`的值为`utf8_general_ci`。

  如果两个命令都发生改变，那么证明修改成功。

  虽然数据库的默认字符编码已经修改成功，但是在修改之前所创建的表默认字符编码还是`latinl`，所以还不能存储中文字符串。

  你可以修改已经创建好的表的字符编码。



### MySQL图形化管理工具

  MySQL图形化工具极大的方便了数据库的操作和管理，常用的图形化管理工具有：MySQL Wokebench、phpMyAdmin、Navicat Preminum、MySQLDumper、SQLyog、dbeaver、MySQL ODBC Connector。

  推荐下载：MySQL Wokebench、Navicat Preminum、SQLyog、dbeaver

#### 如何使用

  首先需要连接到数据库，以Navicat Preminum为例。

  点击连接，会弹出一个对话框（连接数据库之前，确保数据库服务启动中）。

  连接名：因为我们连接数据库可能会有多个，所以这里是给连接数据库取名，以更好的区分不同的数据库连接。

  主机：因为我们是本地，所以是localhost。

  端口：默认是3306.

  用户：默认是root。

  密码：连接数据库所需要的的密码。

#### 错误详情

  如果登录出现1045的错误，说明登录密码不对。

  如果连接出现2002的错误，说明数据库服务未启动，需要重新启动。

  如果连接出现2059的错误，说明当前的数据库版本不支持MySQL8.0版本的最新加密方式。

解决方法有两种：

   1、升级最新版本的MySQL数据库图形可视化工具。

  2、修改MySQL8.0的加密方式（MySQL5.7加密方式是mysql_native_password，MySQL58.0加密方式是caching_sha2_password），使用支持5.7版本的加密方式。

   修改加密方式如下：

* 在命令行中登录连接MySQL8.0的数据库

* 使用mysql数据库

  ```mysql
  # 使用 MySQL 数据库系统自带的 mysql 数据库
  use mysql;
  ```

* 修改加密规则

  ```mysql
  # 修改 'root'@'localhost' 用户的加密方式 和 密码
  # xxxx 表示你想修改的密码
  ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'xxxxx'
  ```

* 刷新权限

  ```mysql
  FLUSH PRIVILEGES
  ```



### MySQL目录结构和源码

#### 主要结构

| MySQL的目录结构                              | 说明                        |
| :-------------------------------------- | ------------------------- |
| bin目录                                   | 所有的MySQL可执行文件，如：mysql.exe |
| MySQLinstanceConfig.exe                 | 数据库的配置向导，在安装时出现的内容        |
| data目录                                  | 系统数据库所在的目录                |
| my.ini                                  | MySQL的主要配置文件              |
| ProgramData\MySQL\MySQL Server8.0\data\ | 用户创建数据库所在目录               |
| sql目录                                   | MySQL源码所在目录               |

#### 源码获取

  在下载MySQL数据库时，在下载界面不要选择默认的`Microsoft Windows`，找到`Source Code`，在下面的操作系统中选择`Windows(Architectrue Independent)`，然后点击下载，接下来解压之后就是源码文件。

* sql 子目录是 MySQL 核心代码
* libmysql 子目录是客户端程序 API
* mysql-test 子目录是测试工具
* mysys 子目录是操作系统相关函数和辅助工具

  源代码是使用c++开发，所以需要c++的开发环境打开。



### 常见问题

#### root用户忘记密码

1、通过任务管理器或服务管理，关掉mysqld进程

2、通过命令行 + 特殊参数开启mysqld

```shell
# 需要找到 my.ini 的文件路径
mysqld --default-file="xxx:\ProgramFiles\mysql\MySQL5.7Data\my.ini" --skip-grant-tables
```

3、此时 mysqld 服务器进程已经打开，且不需要权限

4、mysql -uroot 无密码登录服务器（需要重新开启另外一个终端）。

5、修改权限表

* use mysql
* update user set authentication_string=passwoed('xxx‘) where user='root' and Host='localhost';
* flush privileges

6、通过任务管理器关闭 mysqld 服务进程

#### mysql 不是内部命令

  在命令行输入mysql指令时，报错 mysql 不是内部命令。

  这是因为没有配置系统环境变量或者系统环境变量配置错误。

  需要将环境变量配置在系统变量中的 path 变量中，值为 MySQL 安装的目录到 bin 目录，因为 bin 目录保存所以 MySQL 可执行文件。

#### 错误 没有选择数据库或者表格

  解决方法

* 使用 use 语句
* 在所以表对象前面加上“数据库”

#### 命令行字符集问题

  需要设置命令行字符集编码，点击左上角，选择属性，设置编码为gdk

  修改mysql命令行的字符编码。

```mysql
 SHOW VARIABLES LIKE 'character_set_%';
```

```mysql
set names gbk;
```

#### 修改数据库或表的字符集

  修改数据库编码

```mysql
alter database 数据库名 character set 'utf8';

# 示例; 修改 myDatabase1 数据库字符集
# 可能是这个 alter database myDatabase1 charset utf8;
alter database myDatabase1 character set 'utf8';
```

  修改表的编码

```mysql
alter table 表名 convert to character set 'utf8';

# 示例; 修改 test 数据库字符集
# 可能是这个 alter table test charset utf8;
alter table test convert to character set 'utf8';
```



### 基本的SELECT语句

#### SQL概述

##### SQL背景知识

  在1970年代初，由IBM公司[San Jose,California研究实验室](https://zh.m.wikipedia.org/w/index.php?title=%E6%84%9B%E6%9B%BC%E7%99%BB%E7%A0%94%E7%A9%B6%E4%B8%AD%E5%BF%83&action=edit&redlink=1)（法语：[IBM Almaden Research Center](https://fr.wikipedia.org/wiki/IBM_Almaden_Research_Center)）（IBM San Jose Research Laboratory）的[埃德加·科德](https://zh.m.wikipedia.org/wiki/%E5%9F%83%E5%BE%B7%E5%8A%A0%C2%B7%E7%A7%91%E5%BE%B7)发表将资料组成表格的应用原则（Codd's Relational Algebra）。1974年，同一实验室的[D.D.Chamberlin](https://zh.m.wikipedia.org/w/index.php?title=Donald_D._Chamberlin&action=edit&redlink=1)（英语：[Donald D. Chamberlin](https://en.wikipedia.org/wiki/Donald_D._Chamberlin)）和[R.F. Boyce](https://zh.m.wikipedia.org/w/index.php?title=Raymond_F._Boyce&action=edit&redlink=1)（英语：[Raymond F. Boyce](https://en.wikipedia.org/wiki/Raymond_F._Boyce)）对Codd's Relational Algebra在研制关系数据库管理系统[System R](https://zh.m.wikipedia.org/w/index.php?title=IBM_System_R&action=edit&redlink=1)（英语：[IBM System R](https://en.wikipedia.org/wiki/IBM_System_R)）中，研制出一套规范语言-SEQUEL（Structured English Query Language），并在1976年11月的[IBM Journal of R&D](https://zh.m.wikipedia.org/w/index.php?title=IBM_Journal_of_Research_and_Development&action=edit&redlink=1)（英语：[IBM Journal of Research and Development](https://en.wikipedia.org/wiki/IBM_Journal_of_Research_and_Development)）上公布新版本的SQL（叫SEQUEL/2）。1980年改名为SQL。

  1979年[甲骨文公司](https://zh.m.wikipedia.org/wiki/%E7%94%B2%E9%AA%A8%E6%96%87%E5%85%AC%E5%8F%B8)首先提供商用的SQL，IBM公司在[DB2](https://zh.m.wikipedia.org/wiki/IBM_DB2)和SQL/DS数据库系统中也实现了SQL。

  1986年10月，美国ANSI采用SQL作为关系数据库管理系统的标准语言（ANSI X3. 135-1986），后为国际标准化组织（ISO）采纳为国际标准。

  1989年，美国ANSI采纳在ANSI X3.135-1989报告中定义的关系数据库管理系统的SQL标准语言，称为ANSI SQL 89，该标准替代ANSI X3.135-1986版本。该标准为下列组织所采纳：

- 国际标准化组织（ISO），为ISO 9075-1989报告“Database Language SQL With Integrity Enhancement”
- 美国联邦政府，发布在The Federal Information Processing Standard Publication(FIPS PUB)127

  目前，所有主要的关系数据库管理系统支持某些形式的SQL，大部分数据库至少遵守ANSI SQL89标准。

  ANSI SQL92标准在交叉连接（cross join）和内部连接之上，新增加了外部连接，并支持在FROM子句中写连接表达式。支持集合的并运算、交运算。支持[Case (SQL)](https://zh.m.wikipedia.org/wiki/Case_(SQL))表达式。支持CHECK约束。创建临时表。支持cursor。支持[事务隔离](https://zh.m.wikipedia.org/wiki/%E4%BA%8B%E5%8B%99%E9%9A%94%E9%9B%A2)。

##### SQL语言排行榜

  自从SQL语言诞生到现在，一直保持在排行榜top 10的地位。

##### SQL 能做什么？

- SQL 面向数据库执行查询
- SQL 可从数据库取回数据
- SQL 可在数据库中插入新的记录
- SQL 可更新数据库中的数据
- SQL 可从数据库删除记录
- SQL 可创建新数据库
- SQL 可在数据库中创建新表
- SQL 可在数据库中创建存储过程
- SQL 可在数据库中创建视图
- SQL 可以设置表、存储过程和视图的权限

##### SQL 分类

  SQL语言在功能上分为3大类。

###### 1. DDL

  **DDL（Data Definition Languages、数据定义语言）**，这些语句定义了不同的数据库、表、视图、索引等数据库对象，还可以用来创建、删除、修改数据库和数据表结构

  主要语句关键词：`CREATE`、`DROP`、`ALTER`、`RENAME`、`TRUNCATE`等。

###### 2. DML

  **DML（Data Manipulation Language、数据操作语言）**，用于添加、删除、更新和查询数据库记录，并检查数据完整性。

  主要的语句关键词包括`CREATE`、`DELETE`、`UPDATE`、`SELECT`等。

  **`SELECT`是SQL语言的基础，最为重要。**

###### 3. DCL

  **DCL（Data Control Language、数据控制语言）**，用于定义数据库、表、字段、用户的访问权限和安全级别。

  主要的语句关键词包括`GRANT`、`REVOKE`、`COMMIT`、`ROLLBACK`、`SAVWPOINT`等。

###### 一些其他分类

  因为查询语句使用的非常频繁，所以很多人把查询语句单独拎出来一类：**DQL（数据查询语言）**。

  还有单独将`COMMIT`、`ROLLBACK`取出来称为**TCL（Transaction Control Language，事务控制语言）**。



#### SQL语言的规则和规范

##### 基本规则

* SQL可以写在一行或者多行。为了提高可读性，个子句分行写，必要使用缩进。

  ```mysql
  # myDb 数据库名称、test 表名称
  USE myDb;

  SELECT * FROM test;
  ```

* 每条命令使用`;`、`\g`，`\G`结束。

  ```mysql
  # 分号结束
  USE myDb;
  
  # \g 结束
  # 数据库中使用 \g 结束可能会报错，在命令行中可以使用
  SELECT * FROM test\g
  
  # \G 结束
  # 数据库中使用 \G 结束可能会报错，在命令行中可以使用
  SHOW CREATE TABLE test\G
  ```

  `\G`和`\g`的区别是，打印某些信息时，`\g`以行的方式展示，`\G`以列方式展示。


* 关键字不能被缩写也不能分行。

  ```mysql
  # Error, 关键字换行
  SHOW CRE
  ATE TABLE test;
  ```


* 关于标点符号

  * 必须保证所有的()、单引号、双引号是成对结束的。

    ```mysql
    INSERT INTO test VALUES(1001, 'Tom');
    ```

  * 必须使用英文状态下的半角输入方式。

    ```mysql
    # 使用中文的输入法的单引号会报错
    INSERT INTO test VALUES(1001, ’Tom‘);
    ```

  * 字符串型和日期时间类型的数据可以使用单引号`''`表示。

    ```mysql
    # Tom 为字符串, 使用单引号
    INSERT INTO test VALUES(1001, 'Tom');
    ```

  * 列的别名，尽量使用双引号`""`，而且不建议省略as。

##### SQL大小写规范

* MySQL在Windows环境下大小写不敏感。
* MySQL在Linux环境下大小写敏感。
  * 数据库名、表名、表的别名、变量名是严格区分大小写的
  * 关键字、函数名、列名（字段名）、列的别名（字段的别名）是忽略大小写的。
* 推荐采用统一的书写方式
  * 数据库名、表名、表的别名、字段名、字段的别名等都小写。
  * SQL关键字、函数名、绑定变量等大写。

##### 注释

  可以使用如下格式的注释结构

```mysql
单行注释: #注释文字（MySQL特有的方式）
单行注释: -- 注释文字（-- 后面需要空一格）
多行注释: /* 注释文字 */
```

##### 命名规则

* 数据库、表名不得超过30个字符，变量名限制为29。
* 必须只能保护`A-Z`、`a-z`、`0-9`、`__`共63个字符。
* 数据库名、表名、字段名等对象名中间不要包含空格。
* 同一个MySQL软件中，数据库不能同名；同一个数据库中，表不能同名；同一个表中，字段不能同名。
* 必须保证你的字段没有和保留字、数据库系统或常用方法冲突。如果非要坚持使用，请在SQL语句中使用`符号（着重号）引起了。
* 保持字段名和类型的一致性，在命名字段并为其指定数据类型的时候一定要保证一致性，假如一个数据类型在一个表里是整数，那在另一个表里可能是字符串。

##### 导入现有数据

* 方式一：source 文件全路径名。

  ```mysql
  # 只能在命令行中使用
  source d:\ProgramData\MySQL\MySQL8.0\Data\test.mql;
  ```

* 方式二：基于可视化工具导入。

  找到执行（运行）SQL脚本（文件），选择文件路径，导入即可。

#### 基本的SELECT语句

##### 0. SELECT

  执行一些运算

```mysql
SELECT 1; # 没有任何子句
SELECT 9/2; # 没有任何子句
```

  相当于

```mysql
SELECT 1 + 1 FROM DUAL; # DUAL 相当于一个伪表
```

##### 1. SELECT ... FROM ...

* 语法：

  ```mysql
  SELECT 字段一, 字段二 FROM 表名;

  # 示例, person 表中有 name 、age 字段
  SELECT name, age FROM test;
  ```

* 选择所有列

  ```mysql
  SELECT * FROM 表名;
  
  # 示例, 选择 test 表所有列
  SELECT * FROM test;
  ```

  > >   一般情况下，除非需要使用表中所有字段数据，最好不要使用通配符"*"。使用通配符虽然可以节省输入查询语句的时间，但是获取不需要的列数据通常会降低查询和所使用的应用程序的效率。通配符的优势是，当不知道所需要的列的名称时，可以使用通配符获取。
  > >
  > >   在生产环境中不建议直接使用 SELECT * 进行查询      

##### 2. 列的别名

* 重命名一个列
* 便于计算
* 紧跟列名，也可以在列名和别名之间加入`AS`关键字，别名使用双引号，以便别名中可以使用空格或特殊字符。
* AS 可以省略
* 建议别名简短，见名知意

```mysql
# test 表中有 name、age、id等字段
# 使用别名查询的数据，字段 是以 别名 的方式展示数据，并不会改变 原有表的列名

# 省略 AS
SELECT name uname FROM test;

# 不省略 AS
SELECT name AS uname FROM test;

# 分别给不同字段取 别名
SELECT name AS uname, id AS uID, age AS uAge FROM test;

# 使用双引号 ""
SELECT name AS "username" FROM test;

# 别名 的 特殊字符 和 空格 使用双引号
SELECT name AS "user name", id AS "用户id" FROM test;
```

  使用单引号也可以，但是为了遵循SQL规范，建议使用双引号。

##### 3. 去除重复行

  默认查询会返回全部行，包括重复行。

```mysql
# 查询的 salary 字段中 有些行重复
SELECT salary FROM person;
```

  使用关键字`DISTINCT`去重。

```mysql
SELECT DISTINCT salary FROM person;
```

  错误写法

```mysql
# error, 查询语法错误
SELECT name, DISTINCT salary FROM person;
```

  可以使用，但是没有什么意义的语法

```mysql
SELECT DISTINCT id, salary FROM person;
```

  MySQL会去查询id、salary不重复的行，是对于整体来说是不重复的

| id   | salary |
| ---- | ------ |
| 10   | 10000  |
| 10   | 11000  |
| 20   | 11000  |

  看上面的查询结果，你会发现 id 和 salary 在某些行重复了，这是因为MySQL将 id 和 salary 两个看成了一个整体，只要两个中的某一个数据不重复就算是整体不重复，只有两个一起重复的，才不会被查询到。这种查询不会报错，但是没有什么具体的意义。

##### 4. 空值参与运算

  所有运算符或列值遇到 null 值，运算结果都为 null 。

  null 并不是 0、''、'null'。

  如计算员工一年工资，在表里只有月工资，但是我们可以乘以12来计算，但是某些员工有奖金，而某些员工则没有为 null，那么计算时可能会出现错误。

```mysql
# 计算一年工资
SELECT salary * 12 AS "Annual Salary" FROM person;

# 加上奖金
SELECT (salary * 12 + bonus) AS "Annual Salary" FROM person;
```

  如果奖金为null，那么可能得出的年薪也为null。

  解决问题使用`IFNULL`方法。

```mysql
# IFNULL 如果第一个参数为 null, 那么使用第二个参数
SELECT (salary * 12 + IFNULL(bonus, 0)) AS "Annual Salary" FROM person;
```

##### 5. 着重号

  当你的表名或者数据库名与关键字相冲突，那么得使用着重号（``)包裹表名。

```mysql
# 查询 order 表所有数据
SELECT * FROM order;
```

  由于`order`是关键字，所以上面代码会报错。解决方法如下：

```mysql
# 使用着重号（``）包裹
SELECT * FROM `order`;
```

##### 6. 查询常数

  `SELECT`查询还可以对常数进行查询。也就是`SELECT`查询结果中增加一列固定的常数列，这个列的取值是我们指定的，而不是从表中获取。

   一般我们想整合不同资源，用常数列作为这个表的标记，就需要查询参数。

```mysql
SELECT '员工表' as Employee, name, age FROM person;
```

#### 显示表结构

  使用`DESC`或`DESCRIBE`命令，可以显示表的结构。

```mysql
# 语法
DESC 表名;
或
DESCRIBE 表名;
```

  显示`test`表的结构

```mysql
DESC test;
# 或
DESCRIBE test;
```

  查询的表结构大概如下

| Field | Type        | Null | Key  | Default | Extra |
| ----- | ----------- | ---- | ---- | ------- | ----- |
| name  | varchar(15) | YES  |      | (null)  |       |

* `Field`，字段，如name字段。如果表中有多个字段，那么以多行展示。
* `Type`，类型，该字段的类型。如 int、varchar(15) 等等。
* `Null`，是否可以取值为 null 。值为 YES 或 NO。
* `Key`，约束，展示该字段的约束。
* `Default`，默认值。如上面 name 字段的默认值为 null 。
* `Extra`，额外的描述信息。

#### 过滤数据

  使用`SELECT`可以查某个字段或者所有字段，但是如果想查询某些条件的数据，比如查询工资大于10000的员工，那么就不能只使用`SELECT`，还得使用`WHERE`,`WHERE`使用在`FROM`后面。

* 语法

  ```mysql
  SELECT 字段1, 字段2
  FROM 表名
  WHERE 过滤条件;
  ```

  如查询工资为 10000 的员工。

  ```mysql
  SELECT *
  FROM person
  WHERE salaey = 10000;
  ```

  由于SQL在Windows当中，大小写不敏感。所以字段和关键字是大小写不同，还是可以查询出来的，但是不包括过滤的条件。

```mysql
# 查询 name 为 Tom 的员工
SELECT *
FROM person
WHERE NAME = 'TOM';
```

  在MySQL中，上面的写法不会报错，而且还可以查询到数据，因为MySQL不区分大小写，但是在其他数据库如`Oracle`中就会查询不到，因为'TOM'大写。



### 运算符

#### 算数运算符

  算数运算符主要用于数学运算、其可以连接算数运算符前后的两个数值或表达式，对数值或表达式进行加（+）、减（-）、乘（*）、除（/）、取模（%）运算。

| 运算符     | 名称         | 作用           | 语法           |
| ------- | ---------- | ------------ | ------------ |
| +       | 加法运算符      | 计算两个值或表达式的和  | SELECT A + B |
| -       | 减法运算符      | 计算两个值或表达式的差  | SELECT A - B |
| *       | 乘法运算符      | 计算两个值或表达式的乘积 | SELECT A * B |
| / 或 DIV | 除法运算符      | 计算两个值或表达式的商  | SELECT A / B |
| % 或 MOD | 求模（求余）法运算符 | 计算两个值或表达式的余数 | SELECT A % B |

  示例：

#####   1. 加法和减法运算符

  **数值之间的加减运算：**

```mysql
# 结果为 2 、-1、1、2
SELECT 1 + 1, 1 + (-2), 2 - 1, 1 - (-1) FROM DUAL;
```

  **加减浮点数：**

```mysql
# 结果为 2.0、-1.2、1.0、2.00
SELECT 1 + 1.0, 1.0 + (-2.2), 2.0 - 1, 1.00 - (-1) FROM DUAL;
```

  可以看到结果虽然是整数，但是还是会保留浮点数。

  **加入字符串：**

```mysql
# 结果为 3、1、2、1、-1、1、-2、0
SELECT 1 + '2', 1 + 'a', 1 + '1a', 1 + 'a1', 1 - '2', 1 - 'a', 1 - '3a', 'a' + 'b' FROM DUAL;
```

  如果字符串第一位是数值，那么再加或减的时候会隐式转换将字符串变成数值，如 '1 '转换成 1、'2a' 转换成 2，然后再进行加减，但是对于第一位不是数值的字符串，SQL语句中 + 号没有字符串连接的作用，所以会将 'a' 当做 0 来计算。

  **加入null：**

```mysql
# 计算结果全为 null
SELECT 1 + null, 1.0 + null, 1 - null, 'a' + null, null + null, '1a' + null, 0 + null, '' + null FROM DUAL;
```

  null 参与运算的时候，结果都为 null 。

#####  2. 乘法和除法运算符

  **数值之间的乘除：**

```mysql
# 结果为 2、-2、2.0000、-2.0000、2.0000、 null
SELECT 1 * 2, 1 * (-2), 4 / 2, -4 / 2, -4 / -2, 4 / 0 FROM DUAL;
```

  乘法没有什么问题，但是除法会出现小数，即便是整数除以整数并且没有余数的情况下，还是会出现小数。

  SQL中认为除法运算默认是除不尽的运算，所以默认保留4为小数。

  因为除以0是错误的，所以计算结果为 null 。

  **加入浮点数：**

```mysql
# 结果为 2.00、-2.00000、-2.000000、null、2
SELECT 1.0 * 2.0, 4.0 / (-2.00), 4.00 / (-2.0), 4 DIV 0.00, 4 DIV 2 FROM DUAL;
```

  可以看到小数运算与整数运算一致，使用DIV计算除法，对于除的尽的数不会保留小数。

  如果被除数是浮点数，那么在除法计算结果中保留4位小数的基础上再加上被除数的小数个数（除了使用DIV计算）。

  **加入字符串：**

```mysql
# 计算结果为 0、1、null
SELECT 1 * 'a', 1.0 * '1a', 1 / 'a' FROM DUAL;
```

  字符串在计算的时候，如果第一位字符串不是数值，那么会被当成 0 来计算。

  **加入null：**

```mysql
# 结果全为 null
SELECT null * '', null * null, null * 0, null / null FROM DUAL;
```

  null 在参与运算时，结果为null。

  **/ 与 DIV的不同**

  / 和 DIV 都可以用于除法运算，但是DIV会向下取整。

```mysql
# 计算结果 0.3333、 0
SELECT 1 / 3, 1 DIV 3 FROM DUAL;
```

  因为 DIV 向下取整，所以 1 DIV 3 为 0。

##### 3. 取模运算符

  **数值之间的取模运算：**

```mysql
# 结果为 2、 -2、 -2、 2
SELECT 12 % 5, -12 % 5, -12 % -5, 12 % 5 FROM DUAL;
```

  取模的正负只与被模数的正负有关（也就是上面代码中的 12）。

  **加入浮点数：**

```mysql
# 结果为 2.0、-2.0、-2.00、2.00
SELECT 12.0 % 5, -12 % 5.0, -12.00 % -5.0, 12.0 % 5.00 FROM DUAL;
```

  **加入字符串：**

```mysql
# 结果为 null、2
SELECT 1 % 'a', 12 % '5a' FROM DUAL;
```

   字符串在计算的时候，如果第一位字符串不是数值，那么会被当成 0 来计算。

  **加入null：**

```mysql
# 结果全为 null
SELECT 1 % null, null % 'a', null % null FROM DUAL;
```

#### 比较运算符

  比较运算符用来对表达式左边的操作数和右边的操作数进行比较，比较的结果为真则返回1，为假返回0，其他情况返回null。

  比较运算符经常被用来作为SELECT查询语句的条件来使用，返回符合条件的结果记录。

| 运算符     | 名称      | 作用                              | 语法                            |
| ------- | ------- | ------------------------------- | ----------------------------- |
| =       | 等于运算符   | 判断两个值、字符串或表达式是否相等               | SELECT A = B                  |
| <=>     | 安全等于运算符 | 安全的判断两个值、字符串或表达式是否相等            | SELECT A <=> B                |
| <> 或 != | 不等于运算符  | 判断两个值、字符串或表达式是否不相等              | SELECT A <> B 或 SELECT A <> B |
| <       | 小于运算符   | 判断前面的值、字符串或表达式是否小于后面值、字符串或表达式   | SELECT A < B                  |
| <=      | 小于等于运算符 | 判断前面的值、字符串或表达式是否小于等于后面值、字符串或表达式 | SELECT A <= B                 |
| >       | 大于运算符   | 判断前面的值、字符串或表达式是否大于后面值、字符串或表达式   | SELECT A > B                  |
| >=      | 大于等于运算符 | 判断前面的值、字符串或表达式是否大于等于后面值、字符串或表达式 | SELECT A >= B                 |

##### 1. = 运算符

```mysql
# 结果为 0、1、1、1、null、null、null
SELECT 1 = 2, 1 = '1', 1 = '1a', 1 = null,'ab' = 'ab', 0 = null, null = null FROM DUAL;
```

  字符串在参与比较时，如果第一个是数值并且和数值比较，那么这个字符串会被隐式转换为数值。

  null 参与比较时结果为 null 。

```mysql
# 查找 salary 等于 6000 的员工
SELECT * FROM person WHERE salary = 6000;
```

  查找某些值为null的时候，如果用`=`，可能一条记录也查不到。

```mysql
# 查找 bonus 为 null 的员工
SELECT * FROM person WHERE bonus = null;
```

  上面这行代码一个也查不到，因为 `SELECT `将所有数据拿出，然后一条条比较，但是，比较结果为1才会返回结果，但是`null = null`的结果为`null`，所以没有结果返回，也就一条记录也没有。

##### 2. <=> 运算符

  安全等于运算符和`=`运算符一样，只是`<=>`运算符可以与null比较。

```mysql
# 结果为 1、0
SELECT null <=> null, null <=> 0 FROM DUAL;
```

  ```mysql
# 查找 bonus 为 null 的员工
SELECT * FROM person WHERE bonus <=> null;
  ```

##### 3. != (<>)运算符

  `!=`运算与`=`运算符的运算规则一致

```mysql
# 结果为 1、0、null
SELECT 1 != 2, 1 != '1a', null != null FROM DUAL;
```

##### 4. < 运算符

  数值比较规则与数学一致，但是字符串和null的比较规则不太一样。

```mysql
# 结果为1、1、0、1、null、null
SELECT 1 < 2, 'aaaa' < 'ab', 1 < 'a', '1a' < 2, 1 < null, null < null FROM DUAL;
```

  字符串如果第一个为数值，那么与数值比较时会隐式转换为字符串的第一位数值，如果字符串第一位不是数值，与数值比较时，会转换为0。

  字符串与字符串比较时，比较的不是长度，而是转换为`ASCII`码，左边的第一位与右边的第一位比较，如果没比较出来，拿左边第二位字符串与右边字符串进行比较，以此类推，直到比较出结果。

  null 在比较时， 结果为 null 。

```mysql
# 查找 salary 小于 6000 的员工
SELECT * FROM person WHERE salary < 6000;
```

  如果需要进行字符串长度的比较，则需要用到`LENGTH`方法，`LENGTH`方法会返回对应字符串的长度。

```mysql
# 结果为 4 
SELECT LENGTH('aaaa');
```

##### 5. <= 运算符

  `<=`运算符与`<`运算符比较规则一致。

```mysql
# 结果为 1、1、null
SELECT 0 <= 'a', 'aaaa' <= 'ab', null <= null FROM DUAL;
```

```mysql
# 查找 salary 小于等于 6000 的员工
SELECT * FROM person WHERE salary <= 6000;
```

##### 6. > 运算符

  `>`运算符与`<`运算符比较规则一致。

```mysql
# 结果为 1、0、1、null
SELECT 2 > 1, 'aaaa' > 'ab', 1 > 'a', null > null FROM DUAL;
```

```mysql
# 查找 salary 大于 6000 的员工
SELECT * FROM person WHERE salary > 6000;
```

##### 7. >= 运算符

  `>=`运算符与`<=`运算符比较规则一致。

```mysql
# 结果为 1、0、1、1、null
SELECT 2 >= 1, 'aaaa' >= 'ab', 1 >= 'a', 0 >= 'a', null >= null FROM DUAL;
```

```mysql
# 查找 salary 大于等于 6000 的员工
SELECT * FROM person WHERE salary >= 6000;
```

#### 比较运算的关键字

  在SQL比较中，除了运算符可以比较，还有一些关键字也可以用于比较。

| 运算符                 | 名称       | 作用                 | 语法                        |
| ------------------- | -------- | ------------------ | ------------------------- |
| IS NULL             | 为空运算符    | 判断值、字符串或表达式是否为空    | SELECT A IS NULL          |
| IS NOT NULL         | 不为空运算符   | 判断值、字符串或表达式是否不为空   | SELECT A IS NOT NULL      |
| LEAST               | 最小值运算符   | 在多个值中返回最小值         | SELECT LEAST(A, B, C)     |
| GREATEST            | 最大值运算符   | 在多个值中返回最大值         | SELECT GREATEST(A, B, C)  |
| BETWEEN ... AND ... | 两值之间的运算符 | 判断一个值是否在两个值之间      | SELECT A BETWEEN  B AND C |
| ISNULL              | 为空运算符    | 判断值、字符串或表达式是否为空    | SELECT A ISNULL           |
| IN                  | 属于运算符    | 判断一个值是否为列表中的任意一个值  | SELECT A IN(B, C)         |
| NOT IN              | 不属于运算符   | 判断一个值是否不是列表中的任意一个值 | SELECT A NOT IN(B, C)     |
| LIKE                | 模糊匹配运算符  | 判断一个值是否符合模糊匹配规则    | SELECT A LIKE B           |
| REGEXP              | 正则表达式运算符 | 判断一个值是否符合正则表达式规则   | SELECT A REGEXP B         |
| RLIKE               | 正则表达式运算符 | 判断一个值是否符合正则表达式规则   | SELECT A RLIKE B          |

##### 1. IS NULL

  判断值、字符串或表达式是否为空。

 ```mysql
# 结果为 0、1
SELECT 5 IS NULL, null IS NULL FROM DUAL;
 ```

```mysql
# 查找 bonus 为 null 的员工
SELECT * FROM person WHERE bonus IS NULL;
```

##### 2. IS NOT NULL

  判断值、字符串或表达式是否不为空

```mysql
# 结果为 1、0
SELECT 5 IS NOT NULL, null IS NOT NULL FROM DUAL;
```

```mysql
# 查找 bonus 不为为 null 的员工
SELECT * FROM person WHERE bonus IS NOT NULL;
```

##### 3. LEAST

  在多个值中返回最小值。

```mysql
# 结果 'a'
SELECT LEAST('a', 'c', 'm') FROM DUAL;
```

  字符串比较时，使用`ASCII`码进行比较。

  当出现数值与字符串一起时，数值如果是大于0的，那么整体结果为0，如果数值小于0，那么取数值。

```mysql
# 结果为 0
SELECT LEAST('a', 'c', 'm', 10000) FROM DUAL;

# 结果为 -1
SELECT LEAST('a', 'c', 'm', -1) FROM DUAL;
```

```mysql
# 比较员工 第一个名字 与 第二个名字 
SELECT LEAST(first_name, last_name) FROM DUAL;
```

  如果单独将`LEAST`方法在`WHERE`后面进行比较是没有什么用的，因为`LEST`结果返回不为0，所以会将所有的数据拿出。

```mysql
# 这样是没有任何作用
SELECT * FROM person WHERE LEAST(bonus, 100);

# 如果所有 LEAST 结果返回0, 那么没有任何值
SELECT * FROM person WHERE LEAST(bonus, 0);

# bonus 小于 0, 那么整个结果会被选出来
SELECT * FROM person WHERE LEAST(bonus, 0);
```

```mysql
# 结果为 null
SELECT LEAST(null, 0, -1);
```

##### 4. GREATEST

  在多个值中返回最大值，与`LEAST`规则一致，也是一个方法。

```mysql
# 结果 'm'
SELECT GREATEST('a', 'c', 'm') FROM DUAL;
```

  数值和字符串一起比较时时，情况与`LEAST`相反。

```mysql
# 结果为 1
SELECT GREATEST('a', 'c', 'm', 1) FROM DUAL;

# 结果为 0
SELECT GREATEST('a', 'c', 'm', -1) FROM DUAL;
```

##### 5. BETWEEN...AND...

  判断一个值是否在两个值之间

```mysql
# 结果为 1
SELECT 10 BETWEEN 10 AND 20;
```

  `BETWEEN...AND...`判断时，是会包括边界的，且`AND`左边是边界的下限，`AND`有右边是边界的上限。

```mysql
# 获取员工工资在 6000 ~ 8000 的员工信息（包括6000、8000）
SELECT * FROM person WHERE salary BETWEEN 6000 AND 8000;

# 下限和下限反转过来时, 获取的结果为 空
SELECT * FROM person WHERE salary BETWEEN 8000 AND 6000;
```

##### 6. ISNULL

​    判断值、字符串或表达式是否为空，`ISNULL`相当于一个方法。

```mysql
# 结果为 0、1
SELECT ISNULL(5), ISNULL(null) FROM DUAL;
```

```mysql
# 查找 bonus 为 null 的员工
SELECT * FROM person WHERE ISNULL(bonus);
```

#####  7. IN

  判断一个值是否为列表中的任意一个值，`IN`。是一个方法

```mysql
# 结果为 1
SELECT 10 IN(10, 20, 30);
```

```mysql
# 查找部门 id 为 10、20、30 的员工
SELECT * FROM person WHERE department_id IN(10, 20, 30);
```

##### 8. NOT IN

  判断一个值是否不是列表中的任意一个值，`NOT IN`是一个方法。

```mysql
# 结果为 0
SELECT 10 NOT IN(10, 20, 30);
```

```mysql
# 查找部门 id 不是 10、20、30 的员工
SELECT * FROM person WHERE department_id NOT IN(10, 20, 30);
```

##### 9. LIKE

​    判断一个值是否符合模糊匹配规则，用于查询字符串。

```mysql
# 这种写法 相当于 name = 'a'
SELECT name FROM test WHERE name LIKE 'a';
```

  想要使用模糊查询，那么就得使用`%`和`_`。

  `%`表示不确定有多少个字符（0个、1个或多个），表示的是不确定字符`a`前面有几个或后面有几个字符。

```mysql
# 可以查询类似 ab 、abc、bbaa 的字符
SELECT name FROM test WHERE name LIKE '%a%';

# 查询以 a 开头的字符
SELECT name FROM test WHERE name LIKE 'a%';
# 查询以 a 结尾的字符
SELECT name FROM test WHERE name LIKE '%a';
```

   如果想查询`a`在第二位的字符串，那么得使用`_`。

  `_`表示占一个不确定的字符。

```mysql
# 查询 a 在第二位的字符
SELECT name FROM test WHERE name LIKE '_a';

# 查询 a 在第三位的字符
SELECT name FROM test WHERE name LIKE '__a';
```

  如果某些字符串包含关键词，如果某个name中第二位包含`_`，我们想查找第二位是`_`、第三位是`a`的字符串，那么就得使用转义字符`\`，将`_`进行转义。

```mysql
# 查询 _ 在第二位, a 在第三位的字符
SELECT name FROM test WHERE name LIKE '_\_a';
```

  如果想自定义转义字符，得使用`ESCAPE`。

```mysql
# 自定义 $ 为转义字符
SELECT name FROM test WHERE name LIKE '_$_a' ESCAPE '$';
```

##### 10. REGEXP

  判断一个值是否符合正则表达式规则。

```mysql
# 结果为 1
SELECT 'aa' REGEXP '^a';
```

  一些其他编程语言中，可能正则表达式是以`\^a\`来表示，SQL中，用单引号包裹。

```mysql
# 查找 name 以 ab 开头的员工
SELECT * FROM person WHERE name REGEXP '^ab';
```

  正则表达式的详细教程

> > https://wangdoc.com/javascript/stdlib/regexp.html
> >
> > https://es6.ruanyifeng.com/#docs/regex

##### 11.RLIKE

  与`REGEXP`一样，都可以使用正则表达式。

```mysql
# 查找 name 以 ab 结尾的员工
SELECT * FROM person WHERE name RLIKE 'ab$';
```

####  逻辑运算符

  逻辑运算符主要用来判断表达式的真假，在MySQL中，逻辑运算符的返回结果为1、0或null。

| 运算符       | 作用   | 语法                              |
| --------- | ---- | ------------------------------- |
| NOT 或 !   | 逻辑非  | SELECT NOT A                    |
| AND 或 &&  | 逻辑与  | SELECT A AND B 或 SELECT A && B  |
| OR 或 \|\| | 逻辑或  | SELECT A OR B 或 SELECT A \|\| B |
| XOR       | 逻辑异或 | SELECT A XOR\| B                |

##### 1. 逻辑非运算符

  用于取反操作

```mysql
# 结果为 1
SELECT NOT 5 IS NULL;
```

```mysql
# 查询工资不在 6000 ~ 8000 的员工
SELECT * FROM person WHERE NOT salary BETWEEN 6000 AND 8000;

# 或
SELECT * FROM person WHERE !(salary BETWEEN 6000 AND 8000);
```

##### 2. 逻辑与运算符

  只有两边表达式同时满足才会返回1。

```mysql
# 结果为 1
SELECT 5 > 3 && 6 > 4 FROM DUAL;

# 结果为 0
SELECT 5 > 3 && 6 < 4 FROM DUAL;
```

```mysql
# 查询部门 id 为 20 和工资大于 6000 的员工
SELECT * FROM person WHERE department_id = 20 AND salary > 6000;
```

##### 3. 逻辑或运算符

  两边表达式只要满足一个就返回1。

```mysql
# 结果为 1
SELECT 5 > 3 || 6 < 4 FROM DUAL;

# 结果为 0
SELECT 5 < 3 || 6 < 4 FROM DUAL;
```

```mysql
# 查询工资小于 6000 或大于 8000 的员工
SELECT * FROM person WHERE salary < 6000 OR salary > 8000;
```

​    AND与 OR 运算符可以一起使用，但是AND优先级比OR要高。

##### 4. 逻辑异或运算符

  两边表达式中有一边满足条件，另一边不满足条件时，返回1。

```mysql
# 结果为 0
SELECT 6 > 5 XOR 5 > 4 FROM DUAL;
# 结果为 0
SELECT 5 > 6 XOR 4 > 5 FROM DUAL;

# 结果为 1
SELECT 5 > 6 XOR 5 > 4 FROM DUAL;
# 结果为 1
SELECT 6 > 5 XOR 4 > 5 FROM DUAL;
```

#### 位运算符

  位运算符是在二进制数上进行计算的运算符。位运算符会将操作数变为二进制数，然后进行位运算，最后将结果从二进制数变成十进制数。

| 运算符  | 作用         | 语法            |
| ---- | ---------- | ------------- |
| &    | 按位与（位AND）  | SELECT A & B  |
| \|   | 按位或（位OR）   | SELECT A \| B |
| ^    | 按位异或（位XOR） | SELECT A ^ B  |
| ~    | 按位取反       | SELECT  ~ B   |
| >>   | 按位右移       | SELECT A >> B |
| <<   | 按位左移       | SELECT A << B |

##### 1. 按位与

​    按位与（&）运算符将给定值对应二进制数逐位进行逻辑与运算。当给定值对应的二进制位的数值都为1时，则按位与返回1，否则0。

```mysql
# 结果为 4
SELECT 12 & 5;
```

```mysql
0 0 0 0 1 1 0 0  #12
0 0 0 0 0 1 0 1  #5
--------------------
0 0 0 0 0 1 0 0  #4
```

  上面将 12 和 5 转换成 2 进制进行计算，当两边都是1时，才会返回1，所以结果为 4。

##### 2. 按位或

  按位或（|）运算符将给定值对应二进制数逐位进行逻辑或运算。当给定值对应的二进制位的数值只要有一个为1，则按位或返回1，否则0。

```mysql
# 结果为 13
SELECT 12 | 5;
```

```mysql
0 0 0 0 1 1 0 0  #12
0 0 0 0 0 1 0 1  #5
--------------------
0 0 0 0 1 1 0 1  #13
```

  上面将 12 和 5 转换成 2 进制进行计算，只要有一个是1时，就返回1，所以结果为 13。

##### 3. 按位异或

  按位异或（^）运算符将给定值对应二进制数逐位进行逻辑异或运算。当给定值对应的二进制位的数值一个为1，另一个为0，则按位异或返回1，否则0。

```mysql
# 结果为 13
SELECT 12 | 5;
```

```mysql
0 0 0 0 1 1 0 0  #12
0 0 0 0 0 1 0 1  #5
--------------------
0 0 0 0 1 0 0 1  #9
```

  上面将 12 和 5 转换成 2 进制进行计算，只要有一个是1，另一个是0时，就返回1，所以结果为 9。

##### 4. 按位取反运算符

​    按位取反（~）运算符将给定值对应二进制数逐位进行取反运算，对应的二进制数0，取反为1，二进制数1取反为0。

```mysql
# 结果为 1
SELECT 3 & ~2;
```

  首先`~2`先进行取反运算。

````mysql
0 0 0 0 0 0 1 0  # 2
----------------
1 1 1 1 1 1 0 1  # ~2
````

  上面取反操作将二进制数1取反为0，0取反为1。

  然后再进行逻辑与的运算。

```mysql
0 0 0 0 0 0 0 1 1  # 3
1 1 1 1 1 1 1 0 1  # ~2
----------------------
0 0 0 0 0 0 0 0 1  # 1
```

##### 5. 按位右移

  按位右移（>>）运算符将给定值对应二进制数逐位向右移位，空白的部分补0。

```mysql
# 结果为 2
SELECT 4 >> 1;
```

```mysql
0 0 0 0 0 1 0 0  # 4
----------------
  0 0 0 0 0 1 0 0 # 4 >> 1
```

  上面`4 >> 1`表示4的二进制数逐个向右移1位。不足的部分补0，多出来的部分直接去掉。

```mysql
# 结果为 2
0 0 0 0 0 1 0 0  # 4
----------------
0 0 0 0 0 0 1 0  # 4 >> 1
```

```mysql
SELECT 7 >> 2;
```

  上面`7 >> 2`表示7的二进制数逐个向右移2位。

```mysql
0 0 0 0 0 1 1 1  # 7
----------------
    0 0 0 0 0 1 1 1 # 7 >> 2
```

  不足的部分补0，多出来的部分直接去掉，最终结果为：

```mysql
# 结果为 1
0 0 0 0 0 1 1 1  # 7
----------------
0 0 0 0 0 0 0 1  # 1
```

  右移（>>）运算符，相当于将数值除以2，右移几位就除以2的几次方，然后再向下取整。

````mysql
SELECT 9 >> 2;

# 相当于 9 / 2^2 ，然后向下取整，结果为 2 。
````

##### 6. 左移运算符

  左移（<<）运算符定值对应二进制数逐位向左移位，空白的部分补0。与右移运算符相似，只不过一个向左移，一个向右移。

```mysql
# 结果为 8
SELECT 4 << 1;
```

```mysql
   0 0 0 0 0 0 1 0 0   # 4
   ------------------
 0 0 0 0 0 0 1 0 0     # 4 << 1
```

  多出来的去掉，不足的补0，结果为：

```mysql
0 0 0 0 0 0 1 0 0   # 4
------------------
0 0 0 0 0 1 0 0 0   # 8
```

  左移（<<）运算符，相当于将数值乘以2，左移几位就乘以2的几次方。

```mysql
SELECT 9 << 2;

# 相当于 9 * 2^2 = 36
```

####  运算符优先级

| 优先级  | 运算符                                      |
| :--- | :--------------------------------------- |
| 1    | := , =（赋值）                               |
| 2    | \|\|, XOR, OR                            |
| 3    | &&, AND                                  |
| 4    | NOT                                      |
| 5    | BETWEEN, CASE, WHERE, THEN, ELSE         |
| 6    | =（比较运算符）, <=>, >, >=, <, <=, <>, !=, IS, LIKE,REGEXP, IN |
| 7    | \|                                       |
| 8    | &                                        |
| 9    | <<, >>                                   |
| 10   | -, +                                     |
| 11   | *, /, DIV, %, MOD                        |
| 12   | ^                                        |
| 13   | -（负号）, ~（取反）                             |
| 14   | !                                        |
| 16   | ( )                                      |

  数字编号越大，优先级越高，比如说小括号的优先级最高。



### 排序与分页

#### 排序数据

##### 排序规则

  在不使用`ORDER BY`排序时，默认情况下查询返回的数据是按照添加数据的顺序显示的。。

  使用`ORDER  BY`排序：

* ASC（ascend）：升序。
* DESC（descend）：降序。

  语法：

```mysql
SELECT * FROM 表 ORDER BY 字段 ASC;

# 如查询员工工资，并按照升序方式进行排序
SELECT * FROM person ORDER BY salary ASC;
```

  默认情况下，不添加`ASC`或`DESC`，数据是以升序排序。

```mysql
# 查询员工工资，并按照升序方式进行排序
SELECT * FROM person ORDER BY salary;

# 相当于
SELECT * FROM person ORDER BY salary ASC;
```

##### 单列排序

  默认情况下，数据是单列排序的

```mysql
SELECT * FROM person ORDER BY salary ASC;
```

  可以使用别名进行排序

```mysql
SELECT salary AS 'employee salary' FROM person ORDER BY 'employee salary' ASC;
```

  当查询出现`WHERE`和`ORDER BY`时，`ORDER BY`在`WHERE`后面，且`WHERE`不能使用别名。

```mysql
SELECT salary AS 'employee salary' FROM person WHERE salary >= 6000 ORDER BY 'employee salary' ASC;
```

  这是因为首先执行`FROM`语句，在执行`WHERE`语句，将所有满足`WHERE`条件数据获取到时，通过`SELECT`选择想要的字段和别名，最后进行排序。

  `WHERE`执行的时候还没有别名的出现，所以`WHERE`中不能使用别名。

##### 多列排序

  除了单列排序还有多列排序（多级排序）。

  比如选出工资大于等于6000的员工，并且工资按照升序排序，对于工资相同的员工，又按照年龄的升序进行排序。

```mysql
SELECT * FROM person WHERE salary >= 6000 ORDER BY salary ASC, age ASC;

# 相当于
SELECT * FROM person WHERE salary >= 6000 ORDER BY salary, age;
```

  当然年龄也可以降序排序。

```mysql
SELECT * FROM person WHERE salary >= 6000 ORDER BY salary ASC, age DESC;
```

  工资和年龄都可以降序的方式排序：

```mysql
SELECT * FROM person WHERE salary >= 6000 ORDER BY salary DESC, age DESC;
```

#### 分页

##### 背景

* 背景一：查询返回的记录太多，查看起来不方便。
* 背景二：表里的数据有4条，但是我们只想显示第2、3条

##### 实现规则

  分页原理：所谓分页显示，就是将数据库中的结果集，一段一段显示出来需要的条件。

  在MySQL中使用`LIMIT`进行分页。

  语法：

```mysql
LIMIT [位置偏移量], 查询个数;
```

  当不用位置偏移量时，默认值为0。

```mysql
# 假设数据一共 100 条
# 返回前 20 条数据
SELECT * FROM person LIMIT 0, 20;
# 或者
SELECT * FROM person LIMIT 20;

# 返回 20 ~ 40 条数据
SELECT * FROM person LIMIT 20, 20;

# 返回 40 ~ 60 条数据
SELECT * FROM person LIMIT 40, 20;
```

  通过上面代码可以发现一共分页公式

 ```mysql
LIMIT（位置偏移量 - 1）* 查询个数, 查询个数
 ```

  在MySQL8.0中`LIMIT`进行了语义上的优化。

```mysql
SELECT * FROM 表名 LIMIT 位置偏移量 OFFSET 查询个数
```

  约束返回结果的数量可以减少数据表的网络传输量，也可以提升查询效率。

##### 拓展

  在不同的DBNS中使用关键字可能不同。在MySQL、PostgreSQL、MariaDB和SQLite中使用`LIMIT`关键字，而且要放到`SELECT`语句最后面。

* 如果是SQL Server 和 Access，需要使用`TOP`关键字，比如：

  ```SQL Server
  SELECT TOP 5 name, hp_max FROM heros ORDER BY hp_max DESC;
  ```

* 如果是DB2，使用`FETCH FIRST 5 ROWS ONLY`这样的关键字：

  ```DB2
  SELECT name, hp_max FROM heros ORDER BY hp_max DESC FETCH FIRST 5 ROWS ONLY;
  ```

* 如果是Oracle，你需要基于`ROWNUM`来统计行数：

  ```oracle
  SELECT ROWNUM, last_name, salary FROM employess WHERE ROWNUM < 5 ORDER BY salary DESC;
  ```

  需要说明的是，这条语句先是取出来前五条数据行，然后按照hp_max从高到低的顺序进行排序。但这样产生的结果与上述方法不一样，你可以使用子查询：

  ```oracle
  SELECT ROWNUM, last_name,salary
  FROM (
      SELECT last_name, salary
      FROM employess
      ORDER BY salary DESC 
    )
  WHERE ROWNUM < 10;
  ```



### 多表查询

  多表查询也称为关联查询，指两个或更多个表一起完成查询操作。

  前提条件：这些一起查询的表之间是有关系的（如：一对一、一对多），它们之间一定是有关联字段的，这个关联字段可能是建立了外键。比如：员工表和部门表，这两个表依靠“部门编号”进行关联。

  **为什么会出现多表查询？**

  在实际项目中，数据并不是存放在一张表里面，而是多张存在多张不同的表，这些表通过某些关系互相关联。如果没有多表查询，如果查询员工`张三`的所在部门的城市，那么需要查询多次。

```mysql
# 首先查询员工张三所在部门 id 
SELECT * FROM person WHERE name = '张三';

# 假设查询的部门 id 为 10, 然后查询部门所在城市 id
SELECT * FROM departments WHERE department_id = 10;

# 假设查询的城市 id 为 30, 最后查询所在城市这张表
SELECT * FROM location WHERE location_id = 30;
```

  每一次查询都需要一次http请求，网络请求不仅慢还容易首网络影响，所以就得需要多表查询。

  **那么可以把所有数据放入一张表吗？**

  可以。但是，会造成数据冗余，不建议放入一张表中。

  **如何使用多表查询：**

```mysql
SELECT employ_id, department_id FROM employees, departments;
```

#### 笛卡尔积的错误

  笛卡尔积是一个数学运算。假设我有两个集合X 和 Y，那么 X 和 Y 的笛卡尔积就是 X 和 Y的所有可能组合，也就是第一个对象来自于 X， 第二个对象来自于 Y 的所有可能。组合个数即为两个集合中元素的个数。

  当我们使用多表查询时，有可能会出现笛卡尔积（交叉连接）的错误：

```mysql
SELECT 表1.字段1, 表2.字段1 FROM 表1, 表2;
```

  上面代码中，虽然实现了多表查询，但是没有连接方式，那么就会造成交叉连接的错误。

  笛卡尔积会出现的方式有：

* 省略多个表的连接条件（或关联条件）
* 连接条件（或关联条件）无效
* 所有表中的所有行互相连接

  为了避免笛卡尔积，可以在`WHERE 加入有效的连接条件`。

  另一种出现笛卡尔积错误的代码，使用`CROSS JOIN`：

```mysql
SELECT employ_id, department_id FROM employees CROSS JOIN departments;
```

  加入连接条件后的多表查询语法：

```mysql
SELECT table1.column, table2.column
FROM table1, table2
WHERE table1.column1 = table2.column2; # 连接条件
```

  使用该语法只能查询`table1`中不为null的数据，需要查询为null的数据，得用到外连接。

#### 相同字段的查询

  假设我们有员工表和部门表，员工表和部门表通过`department_id`相关联，那么我们查询员工的名字和所在部门名字，就通过下面方式查询：

```mysql
SELECT employ_name, department_name
FROM employees, departments
WHERE employees.department_id = departments.departments_id;
```

  但是如果我们想同时查询`department_id`的数据就有点问题：

```mysql
SELECT employ_name, department_name, departments_id
FROM employees, departments
WHERE employees.department_id = departments.departments_id;
```

  上面代码将会报错，因为MySQL不知道`departments_id`需要从哪张表获取，因为`employess`和`departments`两张表同时都有`departments_id`。

  正确的写法是：

```mysql
SELECT employ_name, department_name, employees.departments_id
FROM employees, departments
WHERE employees.department_id = departments.departments_id;
```

  给`departments_id`指定从哪张张表获取就可以了。

  从SQL的优化角度来说，查询的字段应该都指定从哪张表获取，这样可以节省SQL查询的时间。

#### 表的别名

  在多表查询的时候，可以给表取别名，可以在`SELECT`和`WHERE`中使用。

```mysql
SELECT e.employ_name, d.department_name, e.departments_id
FROM employees e, departments d
WHERE e.department_id = d.departments_id;
```

   一旦使用了别名，原来表的名字就不能在`SELECT`和`WHERE`中使用。

```mysql
SELECT employees.employ_name, departments.department_name, employees.departments_id
FROM employees e, departments d
WHERE employees.department_id = departments.departments_id;
```

  上面这段代码会报错。

#### 两张以上不同的表查询

  上面我们都是查询了两张表，那么三张、四张表，甚至更多的表该如何查询。

```mysql
SELECT e.employ_name, d.department_name, e.departments_id, l.location_id
FROM employees e, departments d, location l
WHERE e.department_id = d.departments_id
AND d.location_id = l.location_id
```

  使用`AND`或`&&`符号进行表的关联条件连接，如果有n个表实现多表查询，则需要至少n-1个连接条件。

#### 等值连接和非等值连接

  上面代码中，多表查询都基本上是等值连接。如：

```mysql
SELECT e.employ_name, d.department_name, e.departments_id
FROM employees e, departments d
WHERE e.department_id = d.departments_id;
```

  `e.department_id = d.departments_id`中连接条件是让两张表的`department_id`相等。

  非等值连接就是除了`=`的判断，还有`>`、`<`、`>=`、`<=`、`!=`等一系列的连接条件。

  工资等级是一个范围，查询员工工资等级就可以使用非等值连接。

```mysql
SELECT e.last_name, e.alary, j.grade_level
FROM employees e, job_grade j
WHERE e.salary BETWEEN j.lowest_sal AND j.highest_sal;
# 或 WHERE e.salary >= j.lowest_sal AND e.salary <= j.highest_sal
```

#### 自连接和非自连接

  自连接就是一张表连接自己的连接就叫自连接，非自连接就是一张表连接时，不是连接自己的连接叫非自连接。上面我们写的查询员工工资等级就是一个非自连接，如：

```mysql
SELECT e.last_name, e.alary, j.grade_level
FROM employees e, job_grade j
WHERE e.salary BETWEEN j.lowest_sal AND j.highest_sal;
```

  上面代码连接两张不同的表，所以是非自连接。

  在员工表中，除了员工的id，还有员工的上级管理者的id，也就是`manager_id `，这个管理者也在员工表中。如果需要查找员工id、name和员工管理者的id和name，那么就需要如下查找：

```mysql
SELECT emp.employ_id emp.last_name, mgr.employ_id mgr.last_name
FROM employees emp, employess mgr
WHERE emp.manager_id = mgr.employ_id
```

  上面就是自连接，如果不指定字段是来自哪张表，会报错，因为多表查询的自连接，两张表都有相同的字段。

#### 内连接和外连接

* 内连接：连接结果仅包含`符合连接条件`的行组合起来作为结果集，参与连接的`两个表`都应该符合连接条件使用关键词：`INNER JOIN` 连接多张表。

  ![内连接](https://files.mdnice.com/user/16746/37c9d4c7-5609-4a62-8be6-d5cdc8bd441a.png)

  用MySQL实际代码表示：

  ```mysql
  SELECT e.employ_name, d.department_name, e.departments_id
  FROM employees e, departments d
  WHERE e.department_id = d.departments_id;
  ```

  如果在员工表中含有`department_id`等于null的数据，最终查找的数据可能会比总数据少。

* 外连接：连接结果不仅包含符合连接条件的行同时也包含自身不符合条件的行。包括左外连接、右外连接和全外连接。

  * 左外连接：连接的左边表数据行全部保留，右边表保留符合连接条件的行。
  * 右外连接：连接的右边表数据行全部保留，左边表保留符合连接条件的行。
  * 全外连接（满外连接）：连接的两边表数据行全部保留（MySQL不支持）。

##### SQL标准

  在正式开始讲连接表的种类时，我们首先需要知道 SQL 存在不同版本的标准规范，因为不同规范下的表连接操作是有区别的。 

   SQL 有两个主要的标准，分别是 SQL92 和 SQL99 。92 和 99 代表了标准提出的时间，SQL92 就是92年提出的标准规范。当然除了 SQL92 和 SQL99 以外，还存在 SQL-86、SQL-89、SQL:2003、SQL:2008、SQL:2011 和 SQL:2016 等其他的标准。这么多标准，到底该学习哪个呢？**实际上最重要的 SQL 标准就是 SQL92 和 SQL99**。一般来说 SQL92 的形式更简单，但是写的 SQL 语句会比较长，可读性较差。而 SQL99 相比于 SQL92 来说，语法更加复杂，但可读性更强。我们从这两个标准发布的页数也能看出，SQL92 的标准有 500 页，而 SQL99 标准超过了1000 页。实际上从 SQL99 之后，很少有人能掌握所有内容，因为确实太多了。就好比我们使用Windows、Linux 和 Office 的时候，很少有人能掌握全部内容一样。我们只需要掌握一些核心的功能，满足日常工作的需求即可。

  **SQL92 和 SQL99 是经典的 SQL 标准，也分别叫做 SQL-2 和 SQL-3 标准。**也正是在这两个标准发布之后，SQL 影响力越来越大，甚至超越了数据库领域。现如今 SQL 已经不仅仅是数据库领域的主流语言，还是信息领域中信息处理的主流语言。在图形检索、图像检索以及语音检索中都能看到 SQL 语言的使用。

##### 内连接

  连接结果仅包含`符合连接条件`的行组合起来作为结果集，参与连接的`两个表`都应该符合连接条件使用关键词：`INNER JOIN` 连接多张表。

  SQL92的语法：

```mysql
SELECT 字段列表
FROM A表, B表
WHERE 关联条件;
```

  SQL99的语法：

```mysql
SELECT 字段列表
FROM A表 INNER JOIN B表
ON 关联条件
WHERE 等其他子句;

# INNER 可以省略
SELECT 字段列表
FROM A表 JOIN B表
ON 关联条件
WHERE 等其他子句;
```

##### 左外连接

  在多表查询中通过连接条件将两张关联的表进行连接，连接的左边表数据行全部保留，右边表保留符合连接条件的行，就是左外连接。

  SQL92语法：在 SQL92 中采用（+）代表从表所在的位置。即左或右外连接中，(+) 表示哪个是从表。**MySQL不支持SQL92语法。**

```mysql
SELECT table1.column, table2.column
FROM table1, table2
WHERE table1.column1 = table2.column2(+); # 左外连接
```

  SQL99语法：

```mysql
#实现查询结果是A
SELECT 字段列表
FROM A表 LEFT OUTER JOIN B表
ON 关联条件
WHERE 等其他子句;

# OUTER 可以省略
SELECT 字段列表
FROM A表 LEFT JOIN B表
ON 关联条件
WHERE 等其他子句
```

  如果是两个以上的表相连接：

```mysql
SELECT 字段名称
FROM A表 LEFT JOIN B表
ON 关联条件
LEFT JOIN C表 
ON 新的关联条件
```

##### 右外连接

  在多表查询中通过连接条件将两张关联的表进行连接，连接的右边表数据行全部保留，左边表保留符合连接条件的行，就是右外连接。

  SQL92语法：在 SQL92 中采用（+）代表从表所在的位置。即左或右外连接中，(+) 表示哪个是从表。**MySQL不支持SQL92语法。**

```mysql
SELECT table1.column, table2.column
FROM table1, table2
WHERE table1.column1(+) = table2.column2; # 右外连接
```

  SQL99语法：

```mysql
#实现查询结果是B
SELECT 字段列表
FROM A表 RIGHT OUTER JOIN B表
ON 关联条件
WHERE 等其他子句;

# OUTER 可以省略
SELECT 字段列表
FROM A表 RIGHT JOIN B表
ON 关联条件
WHERE 等其他子句
```

  如果是两个以上的表相连接：

```mysql
SELECT 字段名称
FROM A表 RIGHT JOIN B表
ON 关联条件
RIGHT JOIN C表 
ON 新的关联条件
```

##### 满（全）外连接

  在多表查询时，连接的两边表数据行全部保留，满外连接的结果 = 左右表匹配的数据 + 左表没有匹配到的数据 + 右表没有匹配到的数据。

  SQL92不支持满（全）外连接。

  SQL99语法：

```mysql
#实现查询结果是A和B
SELECT 字段列表
FROM A表 FULL OUTER JOIN B表
ON 关联条件
WHERE 等其他子句;

# OUTER 可以省略
SELECT 字段列表
FROM A表 FUll JOIN B表
ON 关联条件
WHERE 等其他子句
```

  如果是两个以上的表相连接：

```mysql
SELECT 字段名称
FROM A表 FULL JOIN B表
ON 关联条件
FULL JOIN C表 
ON 新的关联条件
```

  需要注意的是，`LEFT JOIN` 和 `RIGHT JOIN` 只存在于 SQL99 及以后的标准中，在 SQL92 中不存在，只能用 (+) 表示。

  需要注意的是，**MySQL不支持FULL JOIN，但是可以用 LEFT JOIN UNION RIGHT JOIN代替**。

##### UNION的使用

  **合并查询结果**， 利用UNION关键字，可以给出多条SELECT语句，并将它们的结果组合成单个结果集。合并时，两个表对应的列数和数据类型必须相同，并且相互对应。各个SELECT语句之间使用**UNION**、 **UNION ALL**关键字分隔。

* **UNION 操作符**：返回两个查询的结果集的并集，去除重复记录。

  **语法：**

  ```mysql
  SELECT column,... FROM table1
  UNION
  SELECT column,... FROM table2
  ```

* **UNION ALL操作符**：符返回两个查询的结果集的并集。对于两个结果集的重复部分，不去重。实际操作中能使用`UNION ALL`操作符尽量使用`UNION ALL`操作符。

  **语法：**

  ```mysql
  SELECT column,... FROM table1
  UNION ALL
  SELECT column,... FROM table2
  ```

> >注意：执行UNION ALL语句时所需要的资源比UNION语句少。如果明确知道合并数据后的结果数据不存在重复数据，或者不需要去除重复的数据，则尽量使用UNION ALL语句，以提高数据查询的效率。

   举例：查询部门编号>90或邮箱包含a的员工信息

```mysql
#方式1
SELECT * FROM employees WHERE email LIKE '%a%' OR department_id>90;
```

```mysql
#方式2
SELECT * FROM employees WHERE email LIKE '%a%'
UNION
SELECT * FROM employees WHERE department_id>90;
```

  举例：查询中国用户中男性的信息以及美国用户中年男性的用户信息

```mysql
SELECT id,cname FROM t_chinamale WHERE csex='男'
UNION ALL
SELECT id,tname FROM t_usmale WHERE tGender='male';
```

##### 7种SQL JOINS的实现

![SQL JOINS](https://www.runoob.com/wp-content/uploads/2019/01/sql-join.png)

  以员工表（employees）和部门表（department）为例。

* 内连接：

  ```mysql
  # 中图：内连接 A∩B
  # SQL 99
  SELECT e.employee_id,e.last_name,d.department_name
  FROM employees e JOIN departments d
  ON e.`department_id` = d.`department_id`;

  # SQL 92
  SELECT e.employee_id,e.last_name,d.department_name
  FROM employees e, departments d
  WHERE e.`department_id` = d.`department_id`;
  ```

* 左外连接：

  ```mysql
  # 左上图：左外连接
  # SQL 99
  SELECT e.employee_id,e.last_name,d.department_name
  FROM employees e LEFT JOIN departments d
  ON e.`department_id` = d.`department_id`;

  # SQL 92
  SELECT e.employee_id,e.last_name,d.department_name
  FROM employees e, departments d
  WHERE e.`department_id` = d.`department_id`(+);
  ```

* 右外连接：

  ```mysql
  #右上图：右外连接
  # SQL 99
  SELECT e.employee_id,e.last_name,d.department_name
  FROM employees e RIGHT JOIN departments d
  ON e.`department_id` = d.`department_id`;

  # SQL 92
  SELECT e.employee_id,e.last_name,d.department_name
  FROM employees e, departments d
  WHERE e.`department_id`(+) = d.`department_id`;
  ```

* 左中图

  ```mysql
  # 左中图：A - A∩B
  # SQL 99
  SELECT e.employee_id,e.last_name,d.department_name
  FROM employees e LEFT JOIN departments d
  ON e.`department_id` = d.`department_id`
  WHERE d.`department_id` IS NULL;

  # SQL 92
  SELECT e.employee_id,e.last_name,d.department_name
  FROM employees e, departments d
  WHERE e.`department_id` = d.`department_id`(+)
  AND d.`department_id` IS NULL;
  ```

* 右中图：

  ```mysql
  #右中图：B-A∩B
  # SQL 99
  SELECT e.employee_id,e.last_name,d.department_name
  FROM employees e RIGHT JOIN departments d
  ON e.`department_id` = d.`department_id`
  WHERE e.`department_id` IS NULL;

  # SQL 92
  SELECT e.employee_id,e.last_name,d.department_name
  FROM employees e, departments d
  WHERE e.`department_id`(+) = d.`department_id`
  AND e.`department_id` IS NULL;
  ```

* 左下图：

  ```mysql
  #左下图：满外连接
  # 左中图 + 右上图 A∪B
  # MySQL支持
  SELECT e.employee_id,e.last_name,d.department_name
  FROM employees e LEFT JOIN departments d
  ON e.`department_id` = d.`department_id`
  WHERE d.`department_id` IS NULL
  UNION ALL #没有去重操作，效率高
  SELECT e.employee_id,e.last_name,d.department_name
  FROM employees e RIGHT JOIN departments d
  ON e.`department_id` = d.`department_id`;

  # SQL 99语法
  SELECT e.employee_id,e.last_name,d.department_name
  FROM employees e FULL JOIN departments d
  ON e.`department_id` = d.`department_id`
  ```

* 右下图：

  ```mysql
  #右下图
  #左中图 + 右中图 A ∪B- A∩B 或者 (A - A∩B) ∪ （B - A∩B）
  SELECT e.employee_id,e.last_name,d.department_name
  FROM employees e LEFT JOIN departments d
  ON e.`department_id` = d.`department_id`
  WHERE d.`department_id` IS NULL
  UNION ALL
  SELECT e.employee_id,e.last_name,d.department_name
  FROM employees e RIGHT JOIN departments d
  ON e.`department_id` = d.`department_id`
  WHERE e.`department_id` IS NULL;
  ```

##### SQL 99语法新特性

###### 自然连接

  SQL99 在 SQL92 的基础上提供了一些特殊语法，比如 NATURAL JOIN 用来表示自然连接。我们可以把自然连接理解为 SQL92 中的等值连接。它会帮你自动查询两张连接表中 所有相同的字段 ，然后进行 等值连接 。

  在SQL92标准中：

```mysql
SELECT employee_id,last_name,department_name
FROM employees e JOIN departments d
ON e.`department_id` = d.`department_id`
AND e.`manager_id` = d.`manager_id`;
```

  在 SQL99 中你可以写成：

```mysql
SELECT employee_id,last_name,department_name
FROM employees e NATURAL JOIN departments d;
```

  如果你的连接条件是匹配所有表中相同的字段，那么使用`NATURAL JOIN`就很方便，否则建议使用SQL92语法。

###### USING连接

  当我们进行连接的时候，SQL99还支持使用 USING 指定数据表里的 同名字段 进行等值连接。但是只能配合JOIN一起使用。

  在SQL92标准中：

```mysql
SELECT employee_id,last_name,department_name
FROM employees e, departments d
WHERE e.`department_id` = d.`department_id`
```

   在 SQL99 中你可以写成：

```mysql
SELECT employee_id,last_name,department_name
FROM employees e JOIN departments d
USING (department_id);
```

  你能看出与自然连接 NATURAL JOIN 不同的是，USING 指定了具体的相同的字段名称，你需要在 `USING`的括号 () 中填入要指定的同名字段。同时使用 `JOIN...USING `可以简化` JOIN ON` 的等值连接。

##### 小结

表连接的约束条件可以有三种方式：`WHERE`, `ON`, `USING`

* `WHERE`：适用于所有关联查询。
* `ON `：只能和JOIN一起使用，只能写关联条件。虽然关联条件可以并到WHERE中和其他条件一起写，但分开写可读性更好。
* `USING`：只能和JOIN一起使用，而且要求两个关联字段在关联表中名称一致，而且只能表示关联字段值相等。

**注意：**
  我们要 控制连接表的数量 。多表连接就相当于嵌套 for 循环一样，非常消耗资源，会让 SQL 查询性能下降得很严重，因此不要连接不必要的表。在许多 DBMS 中，也都会有最大连接表的限制。

> > 【强制】超过三个表禁止 join。需要 join 的字段，数据类型保持绝对一致；多表关联查询时， 保证被关联的字段需要有索引。
> >
> > 说明：即使双表 join 也要注意表索引、SQL 性能。
> >
> > 来源：阿里巴巴《Java开发手册》



### 单行函数

#### 函数的理解

##### 什么是函数

  函数在计算机语言的使用中贯穿始终，函数的作用是什么呢？它可以把我们经常使用的代码封装起来，需要的时候直接调用即可。这样既 `提高了代码效率` ，又` 提高了可维护性` 。在 SQL 中我们也可以使用函数对检索出来的数据进行函数操作。使用这些函数，可以极大地` 提高用户对数据库的管理效率 `。

  从函数定义的角度出发，我们可以将函数分成 `内置函数` 和 `自定义函数 `。在 SQL 语言中，同样也包括了内置函数和自定义函数。内置函数是系统内置的通用函数，而自定义函数是我们根据自己的需要编写的。

##### 不同DBMS函数的差异

  我们在使用 SQL 语言的时候，不是直接和这门语言打交道，而是通过它使用不同的数据库软件，即
DBMS。**DBMS 之间的差异性很大，远大于同一个语言不同版本之间的差异**。实际上，只有很少的函数是被 DBMS 同时支持的。比如，大多数 DBMS 使用（||）或者（+）来做拼接符，而在 MySQL 中的字符串拼接函数为concat()。大部分 DBMS 会有自己特定的函数，这就意味着**采用 SQL 函数的代码可移植性是很差的**，因此在使用函数的时候需要特别注意。

##### MySQL的内置函数及分类

  MySQL提供了丰富的内置函数，这些函数使得数据的维护与管理更加方便，能够更好地提供数据的分析与统计功能，在一定程度上提高了开发人员进行数据分析与统计的效率。
  MySQL提供的内置函数从 `实现的功能角度` 可以分为数值函数、字符串函数、日期和时间函数、流程控制函数、加密与解密函数、获取MySQL信息函数、聚合函数等。这里，我将这些丰富的内置函数再分为两类： `单行函数` 、` 聚合函数（或分组函数）` 。

* 单行函数：

  ​    接受参数返回一个结果，只对一行进行变换，每行返回一个结果，可以嵌套，参数可以是一列或一个值

* 多行函数：

     接受多个参数返回一个结果，可以嵌套，参数可以是多列或多个值

#### 数值函数

##### 基本函数

| 函数                     | 用法                                   |
| ---------------------- | ------------------------------------ |
| ABS(x)                 | 返回x的绝对值                              |
| SIGN(X)                | 返回X的符号。正数返回1，负数返回-1，0返回0             |
| PI()                   | 返回圆周率的值                              |
| CEIL(X), CEILING(X)    | 返回大于或等于某个值的最小整数（向上取整）                |
| FLOOR(X)               | 返回小于或等于某个值的最大整数（向下取整）                |
| LEAST(X1, X2, ....)    | 返回列表中的最小值                            |
| GREATEST(X1, X2, ....) | 返回列表中的最大值                            |
| MOD(X1, X2)            | 返回X1除以X2后的余数                         |
| RAND()                 | 返回0~1的随机值                            |
| RAND(X)                | 返回0~1的随机值，其中x的值用作种子值，相同的X值会产生相同的随机数  |
| ROUND(X)               | 返回一个对x的值进行四舍五入后，最接近于X的整数             |
| ROUND(X1, X2)          | 返回一个对X1的值进行四舍五入后最接近X1的值，并保留到小数点后面X2位 |
| TRUNCATE(X1, X2)       | 返回数字X1截断为X2位小数的结果                    |
| SQRT(X)                | 返回x的平方根。当X的值为负数时，返回NULL              |

###### ABS(X)

  返回x的绝对值。

```mysql
# 结果为 5、5、0
SELECT ABS(5), ABS(-5), ABS(0) FROM DUAL;
```

  返回X的符号。正数返回1，负数返回-1，0返回0。

###### SIGN(X)

```mysql
# 结果为 1、-1、0
SELECT SIGN(5), SIGN(-5), SIGN(0) FROM DUAL;
```

###### PI()

  返回圆周率的值。

```mysql
# 结果为 3.141593
SELECT PI() FROM DUAL;
```

###### CEIL(x)，CEILING(x) 

​     返回大于或等于某个值的最小整数（向上取整）。

```mysql
# 结果为 2、2、-1、-1
SELECT CEIL(1.1), CEIL(1.9), CEIL(-1.1), CEIL(-1.9) FROM DUAL;
```

```mysql
# 结果为 2、2、-1、-1
SELECT CEILING(1.1), CEILING(1.9), CEILING(-1.1), CEILING(-1.9) FROM DUAL;
```

###### FLOOR()

  返回小于或等于某个值的最大整数（向下取整）。

```mysql
# 结果为 1、1、-2、-2
SELECT FLOOR(1.1), FLOOR(1.9), FLOOR(-1.1), FLOOR(-1.9) FROM DUAL;
```

###### LEAST(X1, X2, ....)

  返回列表中的最小值。

```mysql
# 结果为 -1
SELECT LEAST(-1, 0, 1) FROM DUAL;
```

###### GREATEST(X1, X2, ...)

   返回列表中的最大值。

```mysql
# 结果为 1
SELECT GREATEST(-1, 0, 1) FROM DUAL;
```

###### MOD(x,y)

  返回X除以Y后的余数。

```mysql
# 结果为 2、-2、2、2
SELECT MOD(12, 5),  MOD(-12, 5), MOD(12, -5), MOD(-12, -5) FROM DUAL;
```

  取余的结果符号与被取余（x）的符号一致。

###### RAND()

  返回0~1的随机值。

```mysql
# 结果为 随机的 0~1 的随机数
SELECT RAND() FROM DUAL;
```

###### RAND(X)

  返回0~1的随机值，其中x的值用作种子值，相同的X值会产生相同的随机数。

```mysql
# 相同参数返回的随机数一致, 在运行一次也不会变化
SELECT RAND(1), RAND(1), RAND(2), RAND(2) FROM DUAL;
```

###### ROUND(x) 

  返回一个对x的值进行四舍五入后，最接近于X的整数。

```mysql
 # 结果 123、123、124
 SELECT ROUND(123.456), ROUND(123.45), ROUND(123.5) FROM DUAL;
```

###### ROUND(x,y) 

  返回一个对x的值进行四舍五入后最接近X的值，并保留到小数点后面Y位。

```mysql
 # 结果 123、123.46、125、120、100、200
SELECT ROUND(123.456, 0), ROUND(123.456, 2), ROUND(123.456, 1), ROUND(123.456, -1), ROUND(123.456, -2), ROUND(150, -2) FROM DUAL;
```

  如果参数y为负数，且超过x的位数，那么结果为0。

```mysql
 # 结果为 0、0
 SELECT ROUND(123, -4), ROUND(1234, -4) FROM DUAL;
```

###### TRUNCATE(x,y) 

  返回数字x截断为y位小数的结果。

```mysql
 # 结果为 123、123.45、123.4、120、100、100
SELECT TRUNCATE(123.456, 0), TRUNCATE(123.456, 2), TRUNCATE(123.456, 1), TRUNCATE(123.456, -1), TRUNCATE(123.456, -2), TRUNCATE(150, -2) FROM DUAL;
```

  如果参数y为负数，且超过x的位数，那么结果为0。

```mysql
 # 结果为 0、0
 SELECT TRUNCATE(123, -4), TRUNCATE(1234, -4) FROM DUAL;
```

  与`ROUND`不同的是，`TRUNCATE`不会四舍五入。

###### SQRT(x) 

  返回x的平方根。当X的值为负数时，返回NULL。

```mysql
 # 结果为 3、2、null
 SELECT SQRT(9), SQRT(4),SQRT(-4) FROM DUAL;
```

##### 角度和弧度转换函数

  角度你可以简单理解就是例如30deg、60deg的数学上的角度，弧度你可以理解为例如π、2π的数学的弧度。

| 函数         | 作用                  |
| ---------- | ------------------- |
| RADIANS(x) | 将角度转化为弧度，其中，参数x为角度值 |
| DEGREES(x) | 将弧度转化为角度，其中，参数x为弧度值 |

######  RADIANS(x)

​     将角度转化为弧度，其中，参数x为角度值。

```mysql
 # 结果为 0.5235987755982988、0.7853981633974483、1.0471975511965976
 SELECT RADIANS(30), RADIANS(45),RADIANS(60) FROM DUAL;
```

###### DEGREES(x) 

  将弧度转化为角度，其中，参数x为弧度值。

```mysql
 # 结果为 180、360
 SELECT DEGREES(PI()), DEGREES(2* PI()) FROM DUAL;
```

##### 三角函数

| 函数         | 作用                                       |
| ---------- | ---------------------------------------- |
| SIN(X)     | 返回x的正弦值，其中，参数x为弧度值                       |
| ASIN(x)    | 返回x的反正弦值，即获取正弦为x的值，该值为弧度值。如果x的值不在-1到1之间，则返回NULL。 |
| COS(x)     | 返回x的余弦值，其中，参数x为弧度值                       |
| ACOS(x)    | 返回x的反余弦值，即获取余弦为x的值，该值为弧度值。如果x的值不在-1到1之间，则返回NULL |
| TAN(x)     | 返回x的正切值，其中，参数x为弧度值                       |
| ATAN(x)    | 返回x的反正切值，即返回正切值为x的值                      |
| ATAN2(m,n) | 返回两个参数的反正切值                              |
| COT(x)     | 返回x的余切值，其中，X为弧度值                         |

###### SIN(X)

   返回x的正弦值，其中，参数x为弧度值。

```mysql
 # 结果为 0.5 
 # 相当于 sin30°
 SELECT SIN(RADIANS(30)) FROM DUAL;
```

###### ASIN(X)

  返回x的反正弦值，即获取正弦为x的值，该值为弧度值。如果x的值不在-1到1之间，则返回NULL。

```mysql
  # 结果为 30、null
 SELECT DEGREES(ASIN(0.5)), ASIN(2) FROM DUAL;
```

###### COS(X)

  返回x的余弦值，其中，参数x为弧度值。

```mysql
 # 结果为 0.5 
 # 相当于 cos60°
 SELECT COS(RADIANS(60)) FROM DUAL;
```

###### ACOS(X)

  返回x的反余弦值，即获取余弦为x的值，该值为弧度值。如果x的值不在-1到1之间，则返回NULL。

```mysql
 # 结果为 60、null
 SELECT DEGREES(ACOS(0.5)), ASIN(2) FROM DUAL;
```

###### TAN(X)

  返回x的正切值，其中，参数x为弧度值。

```mysql
 # 结果为 1 
 # 相当于 tan45°
 SELECT TAN(RADIANS(45)) FROM DUAL;
```

###### ATAN(X)

  返回x的反正切值，即返回正切值为x的值，该值为弧度值。

```mysql
# 结果为 45
SELECT DEGREES(ATAN(1)) FROM DUAL;
```

###### ATAN2(X, Y)

  返回x和y的反正切值，该值为弧度值。

```mysql
# 结果为 45
SELECT DEGREES(ATAN2(1,1)) FROM DUAL;
```

  ATAN2(M,N)函数返回两个参数的反正切值。 与ATAN(X)函数相比，ATAN2(M,N)需要两个参数，例如有两个点point(x1,y1)和point(x2,y2)，使用ATAN(X)函数计算反正切值为ATAN((y2-y1)/(x2-x1))，使用ATAN2(M,N)计算反正切值则为ATAN2(y2-y1,x2-x1)。由使用方式可以看出，当x2-x1等于0时，ATAN(X)函数会报错，而ATAN2(M,N)函数则仍然可以计算。

###### COT(x)

  返回x的余切值，其中，X为弧度值。

```mysql
# 结果为 1
SELECT COT(RADIANS(45)) FROM DUAL;
```

##### 指数与对数

| 函数                  | 作用                                 |
| ------------------- | ---------------------------------- |
| POW(x,y)，POWER(X,Y) | 返回x的y次方                            |
| EXP(X)              | 返回e的X次方，其中e是一个常数，2.718281828459045 |
| LN(X)，LOG(X)        | 返回以e为底的X的对数，当X <= 0 时，返回的结果为NULL   |
| LOG10(X)            | 返回以10为底的X的对数，当X <= 0 时，返回的结果为NULL  |
| LOG2(X)             | 返回以2为底的X的对数，当X <= 0 时，返回NULL       |

###### POW(x,y)，POWER(X,Y) 

  返回x的y次方。

```mysql
# 结果为 0.5、0、4
SELECT POW(2, -1), POW(2, 0), POW(2, 2) FROM DUAL;
```

```mysql
# 结果为 0.5、0、4
SELECT POWER(2, -1), POWER(2, 0), POWER(2, 2) FROM DUAL;
```

###### EXP(X)

  返回e的X次方，其中e是一个常数，2.718281828459045。

```mysql
# 结果为 2.718281828459045、1、0.36787944117144233
SELECT EXP(1), EXP(0), EXP(-1) FROM DUAL;
```

######  LN(X)，LOG(X) 

   返回以e为底的X的对数，当X <= 0 时，返回的结果为NULL。

```mysql
# 结果为 1、null
SELECT LN(EXP(1)), LN(0) FROM DUAL;
```

```mysql
# 结果为 1、null
SELECT LOG(EXP(1)), LOG(0) FROM DUAL;
```

###### LOG10(X)

  返回以10为底的X的对数，当X <= 0 时，返回的结果为NULL。

```mysql
# 结果为 2、null
SELECT LOG10(100), LOG10(0) FROM DUAL;
```

######  LOG2(X) 

  返回以2为底的X的对数，当X <= 0 时，返回NULL。

```mysql
# 结果为 2、null
SELECT LOG2(4), LOG2(0) FROM DUAL;
```

##### 进制转换

| 函数            | 作用             |
| ------------- | -------------- |
| BIN(X)        | 返回x的二进制编码      |
| HEX(X)        | 返回x的十六进制编码     |
| OCT(x)        | 返回x的八进制编码      |
| CONV(x,f1,f2) | 返回f1进制数变成f2进制数 |

###### BIN(X)

  返回x的二进制编码。

```mysql
# 结果为 10、1010
SELECT BIN(2), BIN(10) FROM DUAL;
```

###### HEX(X)

   返回x的十六进制编码 。

```mysql
# 结果为 2, A, F
SELECT HEX(2), HEX(10), HEX(15) FROM DUAL;
```

###### OCT(X)

   返回x的八进制编码 。

```mysql
# 结果为 2, 12
SELECT OCT(2), OCT(10) FROM DUAL;
```

###### CONV(x, f1, f2)

   返回f1进制数变成f2进制数。可以理解返回f2进制的X，X为f1进制。

```mysql
# 结果为 2, A
SELECT CONV(10, 2, 8), CONV(12, 8, 16) FROM DUAL;
```

#### 字符串函数

| 函数                               | 作用                                       |
| -------------------------------- | ---------------------------------------- |
| ASCII(S)                         | 返回字符串S中的第一个字符的ASCII码值                    |
| CHAR_LENGTH(s)                   | 返回字符串s的字符数。作用与CHARACTER_LENGTH(s)相同      |
| LENGTH(s)                        | 返回字符串s的字节数，和字符集有关                        |
| CONCAT(s1,s2,......,sn)          | 连接s1,s2,......,sn为一个字符串                  |
| CONCAT_WS(x,s1,s2,......,sn)     | 拼接字符串，但要在拼接处添加x字符。                       |
| INSERT(str, idx, len,replacestr) | 将字符串str从第idx位置开始，len个字符长的子串替换为字符串replacestr |
| REPLACE(str, a, b)               | 用字符串b替换字符串str中所有出现的字符串a                  |
| UPPER(s) 或 UCASE(s)              | 将字符串s的所有字母转成大写字母                         |
| LOWER(s) 或LCASE(s)               | 将字符串s的所有字母转成小写字母                         |
| LEFT(str,n)                      | 返回字符串str最左边的n个字符                         |
| RIGHT(str,n)                     | 返回字符串str最右边的n个字符                         |
| LPAD(str, len, pad)              | 用字符串pad对str最左边进行填充，直到str的长度为len个字符       |
| RPAD(str ,len, pad)              | 用字符串pad对str最右边进行填充，直到str的长度为len个字符       |
| LTRIM(s)                         | 去掉字符串s左侧的空格                              |
| RTRIM(s)                         | 去掉字符串s右侧的空格                              |
| TRIM(s)                          | TRIM(s)                                  |
| TRIM(s1 FROM s)                  | 去掉字符串s开始与结尾的s1                           |
| TRIM(LEADING s1FROM s)           | TRIM(LEADING s1FROM s)                   |
| TRIM(TRAILING s1FROM s)          | 去掉字符串s结尾处的s1                             |
| REPEAT(str, n)                   | 返回str重复n次的结果                             |
| SPACE(n)                         | 返回n个空格                                   |
| STRCMP(s1,s2)                    | 比较字符串s1,s2的ASCII码值的大小                    |
| SUBSTR(s,index,len)              | 返回从字符串s的index位置其len个字符，作用SUBSTRING(s,n,len)、MID(s,n,len)相同 |
| LOCATE(substr,str)               | 返回字符串substr在字符串str中首次出现的位置，作用于POSITION(substr IN str)、INSTR(str,substr)相同。未找到，返回0 |
| ELT(m,s1,s2,…,sn)                | 返回指定位置的字符串，如果m=1，则返回s1，如果m=2，则返回s2，如果m=n，则返回sn |
| FIELD(s,s1,s2,…,sn)              | 返回字符串s在字符串列表中第一次出现的位置                    |
| FIND_IN_SET(s1,s2)               | 返回字符串s1在字符串s2中出现的位置。其中，字符串s2是一个以逗号分隔的字符串 |
| REVERSE(s)                       | 返回s反转后的字符串                               |
| NULLIF(value1,value2)            | 比较两个字符串，如果value1与value2相等，则返回NULL，否则返回value1 |

> > MySQL中，字符串的位置是从1开始的。

###### ASCII(S)

  返回字符串S中的第一个字符的ASCII码值。

```mysql
# 结果为 97、97
SELECT ASCII('abc'), ASCII('a') FROM DUAL;
```

###### CHAR_LENGTH(s) 

  返回字符串s的字符数。作用与CHARACTER_LENGTH(s)相同。

```mysql
# 结果为 5、2
SELECT CHAR_LENGTH('hello'), CHAR_LENGTH('你好') FROM DUAL;
```

###### LENGTH(s) 

  返回字符串s的字节数，和字符集有关。

```mysql
# 结果为 5、6
SELECT LENGTH('hello'), LENGTH('你好') FROM DUAL;
```

######  CONCAT(s1,s2,......,sn)

   拼接字符串。

```mysql
# 结果为 helloworld
SELECT CONCAT('hello', 'world') FROM DUAL;
```

###### CONCAT_WS(x,s1,s2,......,sn)

  拼接字符串，但要在拼接处添加x字符。

```mysql
# 结果为 hello,world,mysql
SELECT CONCAT_WS(',','hello', 'world', 'mysql') FROM DUAL;
```

###### INSERT(str, idx, len, replacestr)

  将字符串str从第idx位置开始，len个字符长的子串替换为字符串replacestr。

```mysql
# 结果为 hello! world
SELECT INSERT('hello, world', 6, 1, '!') FROM DUAL;
```

  ind不能超过str的字符长度。ind从1开始计算。

###### REPLACE(str, a, b) 

  用字符串b替换字符串str中所有出现的字符串a。

```mysql
# 结果为 bbcdbA
SELECT REPLACE('abcdaA', 'a', 'b') FROM DUAL;
```

######  UPPER(s) 或 UCASE(s) 

  将字符串s的所有字母转成大写字母。

```mysql
# 结果为 HELLO, WORLD
SELECT UPPER('Hello, World') FROM DUAL;

# 结果为 HELLO, WORLD
SELECT UCASE('Hello, World') FROM DUAL;
```

###### LOWER(s) 或LCASE(s)

  将字符串s的所有字母转成小写字母。

```mysql
# 结果为 hello, world
SELECT LOWER('Hello, World') FROM DUAL;

# 结果为 hello, world
SELECT LCASE('Hello, World') FROM DUAL;
```

###### LEFT(str,n) 

  返回字符串str最左边的n个字符。

```mysql
# 结果为 Hel
SELECT LEFT('Hello, World', 3) FROM DUAL;
```

###### RIGHT(str,n) 

  返回字符串str最右边的n个字符。

```mysql
# 结果为 rld
SELECT RIGHT('Hello, World', 3) FROM DUAL;
```

###### LPAD(str, len, pad) 

  用字符串pad对str最左边进行填充，直到str的长度为len个字符。

```mysql
# 结果为 ffffffabcd
SELECT LPAD('abcd', 10, 'f') FROM DUAL;
```

```mysql
# 结果为 fsfsfabcd
SELECT LPAD('abcd', 9, 'fs') FROM DUAL;
```

  如果len没有超过str，则会返回当前str的前len位，负数则返回null。

```mysql
# 结果为 abc
SELECT LPAD('abcd', 3, 'fs') FROM DUAL;

# 结果为 null
SELECT LPAD('abcd', -1, 'fs') FROM DUAL;
```

###### RAND(str, len, pad)

  用字符串pad对str最右边进行填充，直到str的长度为len个字符。

```mysql
# 结果为 abcdffffff abcdfsfsf
SELECT RPAD('abcd', 10, 'f') FROM DUAL;
```

```mysql
# 结果为 abcdfsfsf
SELECT RPAD('abcd', 9, 'fs') FROM DUAL;
```

  如果len没有超过str，则会返回当前str的前len位，负数则返回null。

```mysql
# 结果为 abc
SELECT RPAD('abcd', 3, 'fs') FROM DUAL;

# 结果为 null
SELECT RPAD('abcd', -1, 'fs') FROM DUAL;
```

###### LTRIM(s)

  去掉字符串最左边的空格。

```mysql
# 结果为 'hello, world'
SELECT LTRIM(' hello, world') FROM DUAL;
```

###### RTRIM(s) 

  去掉字符串最右边的空格。

```mysql
# 结果为 'hello, world'
SELECT LTRIM('hello, world ') FROM DUAL;
```

###### TRIM(s)

  去掉字符串最左边和最右边的空格。

```mysql
# 结果为 'hello, world'
SELECT TRIM(' hello, world ') FROM DUAL;
```

###### TRIM(s1 FROM s) 

  去掉字符串s开始与结尾的s1。

```mysql
# 结果为 'hello, world'
SELECT TRIM(' ' FROM ' hello, world ') FROM DUAL;

# 结果为 bc
SELECT TRIM('a' FROM 'aabcaaa') FROM DUAL;

# 结果为 bcabc
SELECT TRIM('a' FROM 'aabcabc') FROM DUAL;
```

###### TRIM(LEADING s1 FROM s)

  去掉字符串s开始处的s1。

```mysql
# 结果为 'hello, world '
SELECT TRIM(LEADING ' ' FROM ' hello, world ') FROM DUAL;

# 结果为 bcaaa
SELECT TRIM(LEADING 'a' FROM 'aabcaaa') FROM DUAL;

# 结果为 bcabc
SELECT TRIM(LEADING 'a' FROM 'aabcabc') FROM DUAL;
```

###### TRIM(TRAILING s1 FROM s)

  去掉字符串s结尾处的s1。

```mysql
# 结果为 ' hello, world'
SELECT TRIM(TRAILING ' ' FROM ' hello, world ') FROM DUAL;

# 结果为 aabc
SELECT TRIM(TRAILING 'a' FROM 'aabcaaa') FROM DUAL;

# 结果为 aabcabc
SELECT TRIM(TRAILING 'a' FROM 'aabcabc') FROM DUAL;
```

###### REPEAT(s, n)

  返回str重复n次的结果。

```mysql
# 结果为 'hello, hello, '
SELECT REPEAT('hello, ', 2) FROM DUAL;
```

  如果n <= 0 , `REPEAT`返回空字符串('')。

```mysql
# 结果为 ''
SELECT REPEAT('hello, ', 0) FROM DUAL;

# 结果为 ''
SELECT REPEAT('hello, ', 0) FROM DUAL;
```

###### SPACE(n) 

  返回n个空格。

```mysql
# 结果为 '  '
SELECT SPACE(2) FROM DUAL;
```

  n<=0则返回 空字符串 ，也就是0个空格。

```mysql
# 结果为 ''
SELECT SPACE(0) FROM DUAL;

# 结果为 ''
SELECT SPACE(-2) FROM DUAL;
```

###### STRCMP(s1,s2) 

  比较字符串s1,s2的ASCII码值的大小。如果s1的ASCII码值大于s2，则返回1；相等返回0，小于返回-1

```mysql
# 结果为 -1、0、1
SELECT STRCMP('a', 'c'), STRCMP('a', 'a'),  STRCMP('c', 'a') FROM DUAL;
```

###### SUBSTR(s,index,len)

  返回从字符串s的index位置其len个字符，作用与SUBSTRING(s,n,len)、 MID(s,n,len)相同。

```mysql
# 结果为 he、hello,wor
SELECT SUBSTR('hello, world', 1, 2), SUBSTR('hello, world', 1, 10) FROM DUAL;
```

###### LOCATE(substr,str)

  返回字符串substr在字符串str中首次出现的位置，作用于POSITION(substr IN str)、INSTR(str,substr)相同。未找到，返回0。

```mysql
# 结果为 3、3
SELECT LOCATE('l', 'hello, world'), LOCATE('ll', 'hello, world') FROM DUAL;
```

###### ELT(m,s1,s2,…,sn)

  返回指定位置的字符串，如果m=1，则返回s1，如果m=2，则返回s2，如果m=n，则返回sn。

```mysql
# 结果为 'b'、'd'
SELECT ELT(2, 'a', 'b', 'c', 'd'), ELT(4, 'a', 'b', 'c', 'd') FROM DUAL;
```

###### FIELD(s,s1,s2,…,sn) 

  返回字符串s在字符串列表中第一次出现的位置。

```mysql
# 结果为 1、2
SELECT FIELD('a', 'a', 'b', 'a', 'd'), FIELD('b', 'a', 'b', 'b', 'd') FROM DUAL;
```

###### FIND_IN_SET(s1,s2)

  返回字符串s1在字符串s2中出现的位置。其中，字符串s2是一个以逗号分隔的字符串。

```mysql
# 结果为 3、0、0
SELECT FIND_IN_SET('a', 'aa,bb,a'), FIND_IN_SET('aa,', 'aa,bb,cc'), FIND_IN_SET('aa,', 'aa,,bb,cc') FROM DUAL;
```

###### REVERSE(s) 

  返回s反转后的字符串。

```mysql
# 结果为 dlrow ,olleh
SELECT REVERSE('hello, world') FROM DUAL;
```

###### NULLIF(value1,value2)

  比较两个字符串，如果value1与value2相等，则返回NULL，否则返回value1。

```mysql
# 结果为 null, 'a'
SELECT NULLIF('', ''), NULLIF('a', '') FROM DUAL;
```



> > MySQL中，字符串的位置是从1开始的。

#### 日期和时间函数

##### 获取时间和日期

| 函数                                       | 作用              |
| ---------------------------------------- | --------------- |
| CURDATE() ，CURRENT_DATE()                | 返回当前日期，只包含年、月、日 |
| CURTIME() ， CURRENT_TIME()               | 返回当前时间，只包含时、分、秒 |
| NOW() / SYSDATE() / CURRENT_TIMESTAMP() / LOCALTIME() /LOCALTIMESTAMP() | 返回当前系统日期和时间     |
| UTC_DATE()                               | 返回UTC（世界标准时间）日期 |
| UTC_TIME()                               | 返回UTC（世界标准时间）时间 |

###### CURDATE() ，CURRENT_DATE()

   返回当前日期，只包含年、月、日。

```mysql
# 结果为 2022-08-18、2022-08-18
SELECT CURDATE(), CURRENT_DATE() FROM DUAL;
```

###### CURTIME() ， CURRENT_TIME()

  返回当前时间，只包含时、分、秒。

```mysql
# 结果为 10:20:21、10:20:21
SELECT CURTIME(), CURRENT_TIME() FROM DUAL;
```

###### NOW() / SYSDATE() / CURRENT_TIMESTAMP() / LOCALTIME() /LOCALTIMESTAMP()

  返回当前系统日期和时间。

```mysql
# 结果为都为 2022-08-18 10:22:47
SELECT NOW(), SYSDATE(), CURRENT_TIMESTAMP(), LOCALTIME(), LOCALTIMESTAMP() FROM DUAL;
```

######  UTC_DATE()

  返回UTC（世界标准时间）日期。

```mysql
# 结果为 2022-08-18
SELECT UTC_DATE() FROM DUAL;
```

###### UTC_TIME()

   返回UTC（世界标准时间）时间。

```mysql
# 结果为 02:25:30
SELECT UTC_TIME() FROM DUAL;
```

##### 日期与时间戳的转换

| 函数                       | 作用                    |
| ------------------------ | --------------------- |
| UNIX_TIMESTAMP()         | 以UNIX时间戳的形式返回当前时间。    |
| UNIX_TIMESTAMP(date)     | 将时间date以UNIX时间戳的形式返回。 |
| FROM_UNIXTIME(timestamp) | 将UNIX时间戳的时间转换为普通格式的时间 |

###### UNIX_TIMESTAMP()

  以UNIX时间戳的形式返回当前时间。

```mysql
# 结果为 1660789914
SELECT UNIX_TIMESTAMP() FROM DUAL;
```

###### UNIX_TIMESTAMP(date)

  将时间date以UNIX时间戳的形式返回。

```mysql
# 结果为 1601481600
SELECT UNIX_TIMESTAMP('2020-10-01') FROM DUAL;
```

###### FROM_UNIXTIME(timestamp)

  将UNIX时间戳的时间转换为普通格式的时间。

```mysql
# 结果为 2020-10-01 00:00:00、2022-08-18 10:31:54
SELECT FROM_UNIXTIME(1601481600), FROM_UNIXTIME(1660789914) FROM DUAL;
```

#####  获取月份、星期、星期数、天数等函数

| 函数                                      | 作用                              |
| --------------------------------------- | ------------------------------- |
| YEAR(date) / MONTH(date) / DAY(date)    | 返回具体的日期值                        |
| HOUR(time) / MINUTE(time) /SECOND(time) | 返回具体的时间值                        |
| MONTHNAME(date)                         | 返回月份：January，..                 |
| DAYNAME(date)                           | 返回星期几：MONDAY，TUESDAY.....SUNDAY |
| WEEKDAY(date)                           | 返回周几，注意，周1是0，周2是1，。。。周日是6       |
| QUARTER(date)                           | 返回日期对应的季度，范围为1～4                |
| WEEK(date) ， WEEKOFYEAR(date)           | 返回一年中的第几周                       |
| DAYOFYEAR(date)                         | 返回日期是一年中的第几天                    |
| DAYOFMONTH(date)                        | 返回日期是一年中的第几天                    |
| DAYOFWEEK(date)                         | 返回周几，注意：周日是1，周一是2，。。。周六是7。      |

######  YEAR(date) / MONTH(date) / DAY(date) 

​     返回具体的日期值。

```mysql
# 结果为 2020、11、2
SELECT YEAR('2020-10-01'), MONTH('2021-11-01'), DAY('2020-10-02') FROM DUAL;
```

###### HOUR(time) / MINUTE(time) /SECOND(time)

```mysql
# 结果为 9、10、36
SELECT HOUR('9:10:36'), MINUTE('9:10:36'), SECOND('9:10:36') FROM DUAL;
```

###### MONTHNAME(date) 

  返回月份：January，...

```mysql
# 结果为 January、February、March
SELECT MONTHNAME('2020-01-01'), MONTHNAME('2021-02-01'), MONTHNAME('2020-03-02') FROM DUAL;
```

###### DAYNAME(date)

  返回星期几：MONDAY，TUESDAY.....SUNDAY

```mysql
# 结果为 Wednesday、Monday、Thursday
SELECT DAYNAME('2020-01-01'), DAYNAME('2021-02-01'), DAYNAME('2022-08-18') FROM DUAL;
```

###### WEEKDAY(date)

  返回周几，注意，周1是0，周2是1，。。。周日是6。

```mysql
# 结果为 2、0、3
SELECT WEEKDAY('2020-01-01'), WEEKDAY('2021-02-01'), WEEKDAY('2022-08-18') FROM DUAL;
```

###### QUARTER(date) 

  返回日期对应的季度，范围为1～4。

```mysql
# 结果为 1、2、3
SELECT QUARTER('2020-01-01'), QUARTER('2021-05-01'), QUARTER('2022-08-18') FROM DUAL;
```

###### WEEK(date) ， WEEKOFYEAR(date) 

  返回一年中的第几周。

```mysql
# 结果为 0、17、17
SELECT WEEK('2020-01-01'), WEEK('2021-05-01'), WEEKOFYEAR('2021-05-01') FROM DUAL;
```

###### DAYOFYEAR(date) 

  返回日期是一年中的第几天。

```mysql
# 结果为 1、121、121
SELECT DAYOFYEAR('2020-01-01'), DAYOFYEAR('2021-05-01'), DAYOFYEAR('2021-05-01') FROM DUAL;
```

###### DAYOFMONTH(date) 

  返回日期位于所在月份的第几天。

```mysql
# 结果为 1、11、30
SELECT DAYOFMONTH('2020-01-01'), DAYOFMONTH('2021-05-11'), DAYOFMONTH('2021-05-30') FROM DUAL;
```

######  DAYOFWEEK(date)

  返回周几，注意：周日是1，周一是2，。。。周六是7。

```mysql
# 结果为 4、3、1
SELECT DAYOFWEEK('2020-01-01'), DAYOFWEEK('2021-05-11'), DAYOFWEEK('2021-05-30') FROM DUAL;
```

#####  日期的操作函数

| 函数                      | 作用                      |
| ----------------------- | ----------------------- |
| EXTRACT(type FROM date) | 返回指定日期中特定的部分，type指定返回的值 |

  EXTRACT(type FROM date)函数中type的取值与含义：

| type取值             | 含义             |
| ------------------ | -------------- |
| MICROSECOND        | 返回毫秒数          |
| SECOND             | 返回秒数           |
| MINUTE             | 返回分钟数          |
| HOUR               | 返回小时数          |
| DAY                | 返回天数           |
| WEEK               | 返回日期在一年中的第几个星期 |
| MONTH              | 返回日期在一年中的第几个月  |
| QUARTER            | 返回日期在一年中的第几季度  |
| YEAR               | 返回日期的年份        |
| SECOND_MICROSECOND | 返回秒和毫秒值        |
| MINUTE_MICROSECOND | 返回分钟和毫秒值       |
| MINUTE_SECOND      | 返回分钟和秒值        |
| HOUR_MICROSECOND   | 返回小时和毫秒值       |
| HOUR_SECOND        | 返回小时和秒值        |
| HOUR_MINUTE        | 返回小时和分钟值       |
| DAY_MICROSECOND    | 返回天和毫秒值        |
| DAY_SECOND         | 返回天和秒值         |
| DAY_MINUTE         | 返回天和分钟值        |
| DAY_HOUR           | 返回天和小时         |
| YEAR_MONTH         | 返回年和月          |

```mysql
 # 结果为 202208
 SELECT EXTRACT(YEAR_MONTH FROM '2022-08-18') FROM DUAL;
```

##### 时间和秒钟转换的函数

| 函数                   | 作用                                       |
| -------------------- | ---------------------------------------- |
| TIME_TO_SEC(time)    | 将 time 转化为秒并返回结果值。转化的公式为： 小时*3600+分钟*60+秒 |
| SEC_TO_TIME(seconds) | 将 `seconds `描述转化为包含小时、分钟和秒的时间            |

###### TIME_TO_SEC(time)

  将 time 转化为秒并返回结果值。转化的公式为： 小时*3600+分钟*60+秒。

```mysql
 # 结果为 45046
 SELECT TIME_TO_SEC('12:30:46') FROM DUAL;
```

###### SEC_TO_TIME(seconds)

  将 `seconds `描述转化为包含小时、分钟和秒的时间。

```mysql
 # 结果为 12:30:46
 SELECT SEC_TO_TIME(45046) FROM DUAL;
```

##### 计算日期和时间的函数

**第一组：**

| 函数                                       | 作用                          |
| ---------------------------------------- | --------------------------- |
| DATE_ADD(datetime, INTERVAL expr type)，ADDDATE(date,INTERVAL expr type) | 返回与给定日期时间相差INTERVAL时间段的日期时间 |
| DATE_SUB(date,INTERVAL expr type)，SUBDATE(date,INTERVAL expr type) | 返回与date相差INTERVAL时间间隔的日期    |

  上面函数`type`的取值：

| type取值        | 含义    |
| ------------- | ----- |
| HOUR          | 小时    |
| MINUTE        | 分钟    |
| SECOND        | 秒     |
| YEAR          | 年     |
| MONTH         | 月     |
| DAY           | 日     |
| YEAR_MONTH    | 年和月   |
| DAY_HOUR      | 日和小时  |
| DAY_MINUTE    | 日和分钟  |
| DAY_SECOND    | 日和秒   |
| HOUR_MINUTE   | 小时和分钟 |
| HOUR_SECOND   | 小时和秒  |
| MINUTE_SECOND | 分钟和秒  |

**第二组：**

| 函数                           | 作用                                       |
| ---------------------------- | ---------------------------------------- |
| ADDTIME(time1,time2)         | 返回time1加上time2的时间。当time2为一个数字时，代表的是秒 ，可以为负数 |
| SUBTIME(time1,time2)         | 返回time1减去time2后的时间。当time2为一个数字时，代表的是 秒 ，可以为负数 |
| DATEDIFF(date1,date2)        | 返回date1 - date2的日期间隔天数                   |
| TIMEDIFF(time1, time2)       | 返回time1 - time2的时间间隔                     |
| FROM_DAYS(N)                 | 返回从0000年1月1日起，N天以后的日期                    |
| TO_DAYS(date)                | 返回日期date距离0000年1月1日的天数                   |
| LAST_DAY(date)               | 返回date所在月份的最后一天的日期                       |
| MAKEDATE(year,n)             | 针对给定年份与所在年份中的天数返回一个日期                    |
| MAKETIME(hour,minute,second) | 将给定的小时、分钟和秒组合成时间并返回                      |
| PERIOD_ADD(time,n)           | 返回time加上n后的时间                            |

###### DATE_ADD(datetime, INTERVAL expr type)，ADDDATE(date,INTERVAL expr type)

  返回与给定日期时间相差INTERVAL时间段的日期时间，expr可以是负数，如果type是带有下划线的，那么expr**也可以**是带有下划线的字符串。

```mysql
# 结果为 2024-08-18 16:20:18
SELECT DATE_ADD(now(), INTERVAL 2 YEAR) FROM DUAL;

# 结果为 2022-08-18 17:21:18
SELECT DATE_ADD('2022-08-18 16:20:18', INTERVAL '1_1' HOUR_MINUTE) FROM DUAL;
```

###### DATE_SUB(date,INTERVAL expr type)，SUBDATE(date,INTERVAL expr type)

  返回与date相差INTERVAL时间间隔的日期，expr可以是负数。

```mysql
# 结果为 2020-08-18 16:20:18
SELECT DATE_SUB(now(), INTERVAL 2 YEAR) FROM DUAL;
```

###### ADDTIME(time1,time2)

  返回time1加上time2的时间。当time2为一个数字时，代表的是秒 ，可以为负数。

```mysql
# 结果为 12:00:20、13:01:01
SELECT ADDTIME('12:00:00', 20), ADDTIME('12:00:00', '1:1:1') FROM DUAL;
```

###### SUBTIME(time1,time2)

  返回time1减去time2后的时间。当time2为一个数字时，代表的是秒 ，可以为负数。



```mysql
# 结果为 12:00:20、10:58:59
SELECT SUBTIME('12:00:00', -20), SUBTIME('12:00:00', '1:1:1') FROM DUAL;
```

###### DATEDIFF(date1,date2) 

  返回date1 - date2的日期间隔天数。

```mysql
# 结果为 249
SELECT DATEDIFF(now(), '2021-12-12 12:00:00') FROM DUAL;
```

###### TIMEDIFF(time1, time2)

  返回time1 - time2的时间间隔。

```mysql
# 结果为 04:06:59
SELECT TIMEDIFF('16:18:09', '12:11:10') FROM DUAL;
```

###### FROM_DAYS(N)

  返回从0000年1月1日起，N天以后的日期。

```mysql
# 结果为 0001-01-01
SELECT FROM_DAYS(366) FROM DUAL;
```

###### TO_DAYS(date)

  返回日期date距离0000年1月1日的天数。

```mysql
# 结果为 738750
SELECT TO_DAYS(NOW()) FROM DUAL;
```

###### LAST_DAY(date)

  返回date所在月份的最后一天的日期。

```mysql
# 结果为 2022-08-31
SELECT LAST_DAY(NOW()) FROM DUAL;
```

###### MAKEDATE(year,n) 

  针对给定年份与所在年份中的天数返回一个日期。

```mysql
# 结果为 2022-02-25
SELECT MAKEDATE(2022, 56) FROM DUAL;
```

###### MAKETIME(hour,minute,second) 

  将给定的小时、分钟和秒组合成时间并返回。

```mysql
# 结果为 10:12:13
SELECT MAKETIME(10, 12, 13) FROM DUAL;
```

###### PERIOD_ADD(time,n) 

  返回time加上n后的时间。

```mysql
# 结果为 200306
SELECT PERIOD_ADD('12:20:12', 30) FROM DUAL;
```

###### 注意

  CURDATE() + 0、CURTIME() + 0、CURTIME() + 0、NOW() + 0。

```mysql
# 结果为 20220818、17:03:11 、170311、20220818170311
SELECT CURDATE() + 0,CURTIME(), CURTIME() + 0, NOW() + 0 FROM DUAL;
```

##### 日期的格式化与解析

| 函数                                | 作用                       |
| --------------------------------- | ------------------------ |
| DATE_FORMAT(date,fmt)             | 按照字符串fmt格式化日期date值       |
| TIME_FORMAT(time,fmt)             | 按照字符串fmt格式化时间time值       |
| GET_FORMAT(date_type,format_type) | 返回日期字符串的显示格式             |
| STR_TO_DATE(str, fmt)             | 按照字符串fmt对str进行解析，解析为一个日期 |

上述 非GET_FORMAT 函数中fmt参数常用的格式符：

| 格式符  | 说明                                  | 格式符   | 说明                                  |
| ---- | ----------------------------------- | ----- | ----------------------------------- |
| %Y   | 4位数字表示年份                            | %y    | 表示两位数字表示年份                          |
| %M   | 月名表示月份（January,....）                | %m    | 两位数字表示月份（01,02,03。。。）               |
| %b   | 缩写的月名（Jan.，Feb.，....）               | %c    | 数字表示月份（1,2,3,...）                   |
| %D   | 英文后缀表示月中的天数（1st,2nd,3rd,...）        | %d    | 两位数字表示月中的天数(01,02...)               |
| %e   | 数字形式表示月中的天数（1,2,3,4,5.....）         |       |                                     |
| %H   | 两位数字表示小数，24小时制（01,02..）             | %h和%I | 两位数字表示小时，12小时制（01,02..）             |
| %K   | 数字形式的小时，24小时制(1,2,3)                | %I    | 数字形式表示小时，12小时制（1,2,3,4....）         |
| %i   | 两位数字表示分钟（00,01,02）                  | %S和%s | 两位数字表示秒(00,01,02...)                |
| %W   | 一周中的星期名称（Sunday...）                 | %a    | 一周中的星期缩写（Sun.，Mon.,Tues.，..）        |
| %w   | 以数字表示周中的天数(0=Sunday,1=Monday....)   |       |                                     |
| %j   | 以3位数字表示年中的天数(001,002...)            | %U    | 以数字表示年中的第几周，（1,2,3。。）其中Sunday为周中第一天 |
| %u   | 以数字表示年中的第几周，（1,2,3。。）其中Monday为周中第一天 |       |                                     |
| %T   | 24小时制                               | %r    | 12小时制                               |
| %p   | AM或PM                               | %%    | 表示%                                 |

GET_FORMAT函数中date_type和format_type参数取值如下：

| data_type | format_type_ | 返回格式化的字符串         |
| --------- | ------------ | ----------------- |
| DATE      | USA          | %m.%d.%Y          |
| DATE      | JIS          | %Y-%m-%d          |
| DATE      | ISO          | %Y-%m-%d          |
| DATE      | EUR          | %d.%m.%Y          |
| DATE      | INTERNAL     | %Y%m%d            |
| TIME      | USA          | %h:%i:%s %p       |
| TIME      | JIS          | %H:%i:%s          |
| TIME      | ISO          | %H:%i:%s          |
| TIME      | EUR          | %H.%i.%s          |
| TIME      | INTERNAL     | %H%i%s            |
| DATETIME  | USA          | %Y-%m-%d %H.%i.%s |
| DATETIME  | JIS          | %Y-%m-%d %H:%i:%s |
| DATETIME  | ISO          | %Y-%m-%d %H:%i:%s |
| DATETIME  | EUR          | %Y-%m-%d %H.%i.%s |
| DATETIME  | INTERNAL     | %Y%m%d%H%i%s      |

###### DATE_FORMAT(date,fmt)

  按照字符串fmt格式化日期date值。

```mysql
# 结果为 2022-August-18th 2022/08/18
SELECT DATE_FORMAT(CURDATE(), '%Y-%M-%D'), DATE_FORMAT(NOW(), '%Y/%m/%d') FROM DUAL;
```

###### TIME_FORMAT(time,fmt)

  按照字符串fmt格式化时间time值。

```mysql
# 结果为 19:05:41 07/05/41
SELECT TIME_FORMAT(CURTIME(), '%H:%i:%S'), TIME_FORMAT(NOW(), '%h/%i/%s') FROM DUAL;
```

###### GET_FORMAT(date_type,format_type)

  返回日期字符串的显示格式。

```mysql
# 结果为 %m.%d.%Y
SELECT GET_FORMAT(DATE, 'USA') FROM DUAL;
```

###### STR_TO_DATE(str, fmt)

  按照字符串fmt对str进行解析，解析为一个日期。

```mysql
# 结果为 2022-08-18
SELECT STR_TO_DATE('2022-August-18th', '%Y-%M-%D') FROM DUAL;
```



#### 流程控制函数

  流程处理函数可以根据不同的条件，执行不同的处理流程，可以在SQL语句中实现不同的条件选择。
MySQL中的流程处理函数主要包括IF()、IFNULL()和CASE()函数。

| 函数                                       | 作用                                 |
| ---------------------------------------- | ---------------------------------- |
| IF(value,value1,value2)                  | 如果value的值为TRUE，返回value1，否则返回value2 |
| IFNULL(value1, value2)                   | 如果value1不为NULL，返回value1，否则返回value2 |
| CASE WHEN 条件1 THEN 结果1 WHEN 条件2 THEN 结果2.... [ELSE resultn] END | 相当于一些语言的if...else if...else...     |
| CASE expr WHEN 常量值1 THEN 值1 WHEN 常量值1 THEN值1 .... [ELSE 值n] END | 相当于一些语言的switch...case..            |

###### IF(value,value1,value2)

  如果value的值为TRUE，返回value1，否则返回value2。

```mysql
# 结果为 'a'
SELECT IF(2 > 1, 'a', 'b') FROM DUAL;
```

###### IFNULL(value1, value2)

  如果value1不为NULL，返回value1，否则返回value2。

```mysql
# 结果为 'a'、'b'
SELECT IFNULL('a', 'b'), IFNULL(null, 'b') FROM DUAL;
```

###### CASE WHEN 条件1 THEN 结果1 WHEN 条件2 THEN 结果2.... [ELSE resultn] END

  相当于其他语言的if...else if...else...。

```mysql
SELECT last_name, salary, CASE WHEN salary >= 10000 THEN '一等奖'
								   WHEN salary >= 8000 THEN '二等奖'
								   WHEN salary >= 6000 THEN '三等奖'
								   ELSE '参与奖' END 'detail'
FROM employees;
```

  ELSE可以省略，省略之后，之前满足ELSE的数据将变为null。

###### CASE expr WHEN 常量值1 THEN 值1 WHEN 常量值1 THEN值1 .... [ELSE 值n] END

  相当于其他语言的SWITCH...CASE。

```mysql
SELECT last_name, department_id, CASE department_id WHEN 10 THEN salary * 1.1
                                                 WHEN 20 THEN salary * 1.2
                                                 WHEN 30 THEN salary * 1.3
                                                 ELSE salary * 1.4 END
FROM employees;
```

  ELSE可以省略，省略之后，之前满足ELSE的数据将变为null。

#### 加密与解密函数

  加密与解密函数主要用于对数据库中的数据进行加密和解密处理，以防止数据被他人窃取。这些函数在保证数据库安全时非常有用。

| 函数                          | 作用                                       |
| --------------------------- | ---------------------------------------- |
| PASSWORD(str)               | 返回字符串str的加密版本，41位长的字符串。加密结果 不可逆 ，常用于用户的密码加密 |
| MD5(str)                    | 返回字符串str的md5加密后的值，也是一种加密方式。若参数为NULL，则会返回NULL |
| SHA(str)                    | 从原明文密码str计算并返回加密后的密码字符串，当参数为NULL时，返回NULL。 SHA加密算法比MD5更加安全 。 |
| ENCODE(value,password_seed) | 返回使用password_seed作为加密密码加密value           |
| DECODE(value,password_seed) | 返回使用password_seed作为加密密码解密value           |

###### PASSWORD(str)

  返回字符串str的加密版本，41位长的字符串。加密结果 不可逆 ，常用于用户的密码加密。

  MySQL8.0不支持`PASSWORD`函数。

```mysql
# 结果为 '*FF051C055989F0D4D3E061F738DD68E277934095'
SELECT PASSWORD('123456abc') FROM DUAL;
```

###### MD5(str)

  返回字符串str的md5加密后的值，也是一种加密方式。若参数为NULL，则会返回NULL。

```mysql
# 结果为 'df10ef8509dc176d733d59549e7dbfaf'
SELECT MD5('123456abc') FROM DUAL;
```

###### SHA(str)

   从原明文密码str计算并返回加密后的密码字符串，当参数为NULL时，返回NULL。 SHA加密算法比MD5更加安全 。

```mysql
# 结果为 'a172ffc990129fe6f68b50f6037c54a1894ee3fd'
SELECT SHA('123456abc') FROM DUAL;
```

###### ENCODE(value,password_seed)

  返回使用password_seed作为加密密码加密value，MySQL8.0不支持。

```mysql
# 结果为 一个乱码的字符 。'mysql' 相当于一个秘钥
SELECT ENCODE('123456abc', 'mysql') FROM DUAL;
```

###### DECODE(value,password_seed)

  返回使用password_seed作为加密密码解密value，MySQL8.0不支持。

```mysql
# 结果为 '123456abc'。'mysql' 相当于一个秘钥
SELECT DECODE(ENCODE('123456abc', 'mysql'), 'mysql') FROM DUAL;
```

#### MySQL信息函数

  MySQL中内置了一些可以查询MySQL信息的函数，这些函数主要用于帮助数据库开发或运维人员更好地对数据库进行维护工作。

| 函数                                       | 作用                               |
| ---------------------------------------- | -------------------------------- |
| VERSION()                                | 返回当前MySQL的版本号                    |
| CONNECTION_ID()                          | 返回当前MySQL服务器的连接数                 |
| DATABASE()，SCHEMA()                      | 返回MySQL命令行当前所在的数据库               |
| USER()，CURRENT_USER()、SYSTEM_USER()，SESSION_USER() | 返回当前连接MySQL的用户名，返回结果格式为“主机名@用户名” |
| CHARSET(value)                           | 返回字符串value自变量的字符集                |
| COLLATION(value)                         | 返回字符串value的比较规则                  |

###### VERSION()

  返回当前MySQL的版本号。

```mysql
# 结果为 8.0.28
SELECT VERSION() FROM DUAL;
```

######  CONNECTION_ID()

  返回当前MySQL服务器的连接数。

```mysql
# 结果为 16
SELECT CONNECTION_ID() FROM DUAL;
```

###### DATABASE()，SCHEMA()

  返回MySQL命令行当前所在的数据库。

```mysql
# 结果为 atguigudb、atguigudb
SELECT DATABASE(), SCHEMA() FROM DUAL;
```

###### USER()，CURRENT_USER()、SYSTEM_USER()，SESSION_USER()

  返回当前连接MySQL的用户名，返回结果格式为“主机名@用户名”。

```mysql
# 结果为 root@localhost、root@localhost、root@localhost、root@localhost
SELECT USER(), CURRENT_USER(), SYSTEM_USER(), SESSION_USER() FROM DUAL;
```

###### CHARSET(value)

  返回字符串value自变量的字符集。

```mysql
# 结果为 utf8mb4
SELECT CHARSET('hello') FROM DUAL;
```

  utf8：表示编码为utf-8。

  mb4：表示一个字符占4个字节。

###### COLLATION(value)

  返回字符串value的比较规则。

```mysql
# 结果为 utf8mb4_0900_ai_ci
SELECT COLLATION('hello') FROM DUAL;
```

#### 其他函数

  MySQL中有些函数无法对其进行具体的分类，但是这些函数在MySQL的开发和运维过程中也是不容忽视的。

| 函数                             | 作用                                       |
| ------------------------------ | ---------------------------------------- |
| FORMAT(value,n)                | 返回对数字value进行格式化后的结果数据。n表示 四舍五入 后保留到小数点后n位 |
| CONV(value,from,to)            | 将value的值进行不同进制之间的转换                      |
| INET_ATON(ipvalue)             | 将以点分隔的IP地址转化为一个数字                        |
| INET_NTOA(value)               | 将数字形式的IP地址转化为以点分隔的IP地址                   |
| BENCHMARK(n,expr)              | 将表达式expr重复执行n次。用于测试MySQL处理expr表达式所耗费的时间  |
| CONVERT(value USING char_code) | 将value所使用的字符编码修改为char_code               |

###### FORMAT(value,n)

   返回对数字value进行格式化后的结果数据。n表示 四舍五入 后保留到小数点后n位。

```mysql
# 结果为 123.12、123.13、123
SELECT FORMAT(123.123, 2), FORMAT(123.125, 2), FORMAT(123.125, -2) FROM DUAL;
```

###### CONV(value,from,to)

  将value的值进行不同进制之间的转换。

```mysql
# 结果为 100、4D2
SELECT CONV(4, 10, 2), CONV(1234, 10, 16) FROM DUAL;
```

###### INET_ATON(ipvalue) 

  将以点分隔的IP地址转化为一个数字。

```mysql
# 结果为 2130706433
SELECT INET_ATON('127.0.0.1') FROM DUAL;
```

###### NET_NTOA(value) 

  将数字形式的IP地址转化为以点分隔的IP地址.

```mysql
# 结果为 127.0.0.1
SELECT INET_NTOA(2130706433) FROM DUAL;
```

###### BENCHMARK(n,expr)

  将表达式expr重复执行n次。用于测试MySQL处理expr表达式所耗费的时间。

```mysql
# 结果为 0.056s
SELECT BENCHMARK(10000, MD5('123456abc')) FROM DUAL;
```

######  CONVERT(value USING char_code)

  将value所使用的字符编码修改为char_code。

```mysql
# 结果为 utf8mb3
SELECT CHARSET(CONVERT('hello' USING 'utf8mb3')) FROM DUAL;
```



### 聚合函数

  做聚合（或聚集、分组）函数，它是对一组数据进行汇总的函数，输入的是一组数据的集合，输出的是单个值。聚合函数也可以叫多行函数。

#### 聚合函数介绍

* 什么是聚合函数

  聚合函数作用于一组数据，并对一组数据返回一个值。

* 聚合函数类型
  * AVG()
  * SUM()
  * MAX()
  * MIN()
  * COUNT()
* 聚合函数不能嵌套调用。比如不能出现类似“AVG(SUM(字段名称))”形式的调用。

##### AVG和SUM函数

  可以对数值型数据使用AVG 和 SUM 函数，AVG表示求平均数，SUN表示求总和。AVG和SUM在计算时会过滤为NULL的数据。如果说一个字段中总共有40条数据，2条数据为null；那么AVG在计算平均值时，拿38条数据之和除以38，也就是自动过滤null的数据。

```mysql
# 结果为 6461.682243、691400.000000
SELECT AVG(salary), AVG(salary) * 107 FROM employees;
```

```mysql
# 结果为 691400.00
SELECT SUM(salary) FROM employees;
```

##### MIN和MAX函数

  可以对任意数据类型的数据使用 MIN 和 MAX 函数，MIN表示求最小值，MAX表示求最大值。

```mysql
# 结果为 24000.00
SELECT MAX(salary) FROM employees;
```

```mysql
# 结果为 2100.00
SELECT MIN(salary) FROM employees;
```

  MIN和MAX可以用来比较字符串、日期等类型。

```mysql
# 结果为 Abel、Zlotkey
SELECT MIN(last_name), MAX(last_name) FROM employees;
```

##### COUNT函数

* COUNT(*)返回表中记录总数，适用于任意数据类型

  ```mysql
  # 结果为 107
  SELECT COUNT(*) FROM employees;
  ```

* COUNT(expr) 返回expr不为空的记录总数（计算指定字段在查询结构中出现的个数）。

  ```mysql
  # 结果为 107、107、107
  SELECT COUNT(salary), COUNT(salary), COUNT(1) FROM employees;
  ```

  ```mysql
  # 结果为 35
  SELECT COUNT(commission_pct) FROM employees;
  ```

    commission_pct字段中含有很多的null数据，COUNT不会计算出包含null数据的行。常数也可以计算出总数。

* 问题：**用count(*)，count(1)，count(列名)谁好呢?**

    其实，对于MyISAM引擎的表是没有区别的，三者效率一样，复杂度都是O(n)。这种引擎内部有一计数器在维护着行数。Innodb引擎的表用count(*),count(1)直接读行数，复杂度是O(n)，因为innodb真的要去数一遍。但好于具体的count(列名)。

* 问题：**能不能使用count(列名)替换count(*)?**

    不要使用 count(列名)来替代 count(*) ， count(*) 是 SQL92 定义的标准统计行数的语法，跟数
      据库无关，跟 NULL 和非 NULL 无关。
    说明：count(*)会统计值为 NULL 的行，而 count(列名)不会统计此列为 NULL 值的行。

#### GROUP BY

##### 基本使用

  假设查询每个部门的平均工资，不使用分组查询就需要计算，就很麻烦，那么如何使用GROUP BY

```mysql
SELECT department_id, AVG(salary)
FROM employees
GROUP BY department_id;
```

  如果分组的条件为null（如某些员工的 department_id = null ），那么这些条件为null的数据被分为一组。

##### 使用多个列分组

  使用多个字段对数据进行分组。

```mysql
SELECT department_id, job_id, AVG(salary)
FROM employees
GROUP BY department_id, job_id;
# 等同于
SELECT job_id, department_id, AVG(salary)
FROM employees
GROUP BY job_id, department_id;
```

  错误的写法：

```mysql
SELECT job_id, department_id, AVG(salary)
FROM employees
GROUP BY department_id;
```

  在`SELECT`出现的非函数包裹的字段，必须出现在`GROUP BY`中。反之，出现在在`GROUP BY`中的字段可以不出现在`SELECT`中。

  `GROUP BY`声明在`FROM`后面、`WHERE`后面、`ORDER BY`前面、`LIMIT`前面。

##### GROUP BY中使用WITH ROLLUP

  使用 `WITH ROLLUP` 关键字之后，在所有查询出的分组记录之后增加一条记录，该记录计算查询出的所有记录的总和，即统计记录数量。

```mysql
# 会多出一条所有员工的平均工资
SELECT department_id, AVG(salary)
FROM employees
GROUP BY department_id WITH ROLLUP;
```

  在MySQL5.7版本中，不能将`ORDER BY`和`WITH ROLLUP`一起使用。8.0版本可以。

```mysql
# 5.7版本会报错、8.0不会
SELECT department_id, AVG(salary) avg_sal
FROM employees
GROUP BY department_id WITH ROLLUP
ORDER BY avg_sal ASC;
```

#### HAVING

##### 基本使用

  HAVING是用来过滤数据的。

  比如查询各个部门最高工资比10000高的部门信息。

```mysql
SELECT department_id, MAX(salary)
FROM employees
GROUP BY department_id
HAVING MAX(salary) > 10000;
```

  如果过滤条件中（`WHERE`）使用了聚合函数，则必须使用`HAVING`，否则，报错。

  `HAVING`要放在`GROUP BY`后面。开发中使用 `HAVING`要和`GROUP BY`一起使用。

##### WHERE和HAVING的对比

  区别1：**WHERE 可以直接使用表中的字段作为筛选条件，但不能使用分组中的计算函数作为筛选条件；HAVING 必须要与 GROUP BY 配合使用，可以把分组计算的函数和分组字段作为筛选条件。**

  这决定了，在需要对数据进行分组统计的时候，HAVING 可以完成 WHERE 不能完成的任务。这是因为，在查询语法结构中，WHERE 在 GROUP BY 之前，所以无法对分组结果进行筛选。HAVING 在 GROUP BY 之后，可以使用分组字段和分组中的计算函数，对分组的结果集进行筛选，这个功能是 WHERE 无法完成的。另外，WHERE排除的记录不再包括在分组中。

  区别2：**如果需要通过连接从关联表中获取需要的数据，WHERE 是先筛选后连接，而 HAVING 是先连接后筛选。** 

  这一点，就决定了在关联查询中，WHERE 比 HAVING 更高效。因为 WHERE 可以先筛选，用一个筛选后的较小数据集和关联表进行连接，这样占用的资源比较少，执行效率也比较高。HAVING 则需要先把结果集准备好，也就是用未被筛选的数据集进行关联，然后对这个大的数据集进行筛选，这样占用的资源就比较多，执行效率也较低。

|        | 优点             | 缺点                  |
| ------ | -------------- | ------------------- |
| WHERE  | 先筛选数据再关联，执行效率高 | 不能使用分组中的计算函数进行筛选    |
| HAVING | 可以使用分组中的计算函数   | 在最后的结果集中进行筛选，执行效率较低 |

  `WHERE `和 `HAVING` 也不是互相排斥的，我们可以在一个查询里面同时使用 WHERE 和 `HAVING`。包含分组统计函数的条件用 `HAVING`，普通条件用 `WHERE`。这样，我们就既利用了 WHERE 条件的高效快速，又发挥了 `HAVING` 可以使用包含分组统计函数的查询条件的优点。当数据量特别大的时候，运行效率会有很大的差别。

  当过滤条件中有聚合函数时，则使用`HAVING`，如果过滤条件没有聚合函数，则可以将过滤条件声明在`WHERE`中。

#### SELECT的执行过程

##### 查询的结构

```mysql
# 方式一 SQL92
SELECT 字段1, 字段2, ...
FROM 表1, 表2
WHERE 多表连接的条件 AND 不包含聚合函数的过滤条件
GROUP BY 分组条件
HAVING 包含聚合函数的过滤条件
ORDER BY 排序
LIMIT 分页;

# 方式二 SQL99
SELECT 字段1, 字段2, ...
FROM 表1 (LEFT, RIGHT)JOIN 表2
ON 多表连接的条件
WHERE 不包含聚合函数的过滤条件
GROUP BY 分组条件
HAVING 包含聚合函数的过滤条件
ORDER BY 排序
LIMIT 分页;
```

#####  SELECT执行顺序

  需要记住 SELECT 查询时的两个顺序：

*  **关键字的顺序是不能颠倒的：**

  ```mysql
  SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY ... LIMIT...
  ```

* **SELECT 语句的执行顺序**（在 MySQL 和 Oracle 中，SELECT 执行顺序基本相同）：

  ```mysql
  FROM-->ON-->(LEFT/RIGHT  JOIN)-->WHERE-->GROUP BY-->HAVING-->SELECT--> DISTINCT-->ORDER BY --> LIMIT
  ```

  在 SELECT 语句执行这些步骤的时候，每个步骤都会产生一个 虚拟表 ，然后将这个虚拟表传入下一个步骤中作为输入。需要注意的是，这些步骤隐含在 SQL 的执行过程中，对于我们来说是不可见的。

##### SQL 的执行原理

  `SELECT `是先执行 `FROM `这一步的。在这个阶段，如果是多张表联查，还会经历下面的几个步骤：

* 首先先通过 `CROSS JOIN` 求笛卡尔积，相当于得到虚拟表 `vt（virtual table）1-1`；
* 通过 `ON `进行筛选，在虚拟表 `vt1-1` 的基础上进行筛选，得到虚拟表 `vt1-2`；
* 添加外部行。如果我们使用的是左连接、右链接或者全连接，就会涉及到外部行，也就是在虚拟表` vt1-2 `的基础上增加外部行，得到虚拟表` vt1-3`。

  当然如果我们操作的是两张以上的表，还会重复上面的步骤，直到所有表都被处理完为止。这个过程得到是我们的原始数据。

  当我们拿到了查询数据表的原始数据，也就是最终的虚拟表 `vt1` ，就可以在此基础上再进行` WHERE` 阶段 。在这个阶段中，会根据` vt1 `表的结果进行筛选过滤，得到虚拟表 `vt2` 。

  首先在 `SELECT `阶段会提取想要的字段，然后在 `DISTINCT `阶段过滤掉重复的行，分别得到中间的虚拟表`vt5-1 `和 `vt5-2` 。

  当我们提取了想要的字段数据之后，就可以按照指定的字段进行排序，也就是 `ORDER BY` 阶段 ，得到虚拟表` vt6` 。

  最后在 `vt6` 的基础上，取出指定行的记录，也就是 `LIMIT` 阶段 ，得到最终的结果，对应的是虚拟表`vt7` 。

  当然我们在写 `SELECT` 语句的时候，不一定存在所有的关键字，相应的阶段就会省略。

  同时因为 SQL 是一门类似英语的结构化查询语言，所以我们在写 SELECT 语句的时候，还要注意相应的关键字顺序，所谓底层运行的原理，就是我们刚才讲到的执行顺序。



### 子查询

  子查询指一个查询语句嵌套在另一个查询语句内部的查询，这个特性从MySQL 4.1开始引入。

  SQL 中子查询的使用大大增强了 SELECT 查询的能力，因为很多时候查询需要从结果集中获取数据，或者需要从同一个表中先计算得出一个数据结果，然后与这个数据结果（可能是某个标量，也可能是某个集合）进行比较。

##### 需求分析与问题解决

###### 实际问题

  假设查询员工工资大于员工名字为Abel的员工。

```mysql
# 方式一 查询两次
SELECT salary
FROM employees
WHERE last_name = 'Abel';
# 查出Abel工资为 11000
SELECT last_name,salary
FROM employees
WHERE salary > 11000;

# 方式二 自连接
SELECT e2.last_name, e2.salary
FROM employees e1, employees e2
WHERE e1.last_name = 'Abel' AND e2.salary > e1.salary;
```

  如果使用子查询

```mysql
#方式三：子查询
SELECT last_name,salary
FROM employees
WHERE salary > (
        SELECT salary
        FROM employees
        WHERE last_name = 'Abel'
);
```

##### 子查询的基本使用

* 子查询（内查询）在主查询之前一次执行完成。
* 子查询的结果被主查询（外查询）使用 。
* 注意事项
  * 子查询要包含在括号内
  * 将子查询放在比较条件的右侧
  * 单行操作符对应单行子查询，多行操作符对应多行子查询

##### 子查询的分类

  我们按内查询的结果返回一条还是多条记录，将子查询分为 单行子查询 、 多行子查询 。

  我们按内查询是否被执行多次，将子查询划分为 相关(或关联)子查询 和 不相关(或非关联)子查询 。

  子查询从数据表中查询了数据结果，如果这个数据结果只执行一次，然后这个数据结果作为主查询的条件进行执行，那么这样的子查询叫做不相关子查询。

##### 单行子查询

###### 单行比较操作符

| 操作符  | 含义                       |
| ---- | ------------------------ |
| =    | equal to                 |
| >    | greater than             |
| >=   | greater than or equal to |
| <    | less than                |
| <=   | less than or equal to    |
| <>   | not equal to             |

###### 代码示例

  **查询工资大于149号员工工资的员工的信息**

```mysql
SELECT salary, last_name
FROM employees
WHERE salary > (
        SELECT salary
        FROM employees
        WHERE employee_id = 149
     )
```

  **返回job_id与141号员工相同，salary比143号员工多的员工姓名，job_id和工资**

```mysql
SELECT last_name, salary, job_id
FROM employees
WHERE salary > (
        SELECT salary
        FROM employees
        WHERE employee_id = 143
)
AND job_id = (
      SELECT job_id
      FROM employee
      WHERE employee_id = 141
)

```

  **返回公司工资最少的员工的last_name,job_id和salary**

```mysql
SELECT last_name, job_id, salary
FROM employees
WHERE salary = (
		SELECT MIN(salary)
		FROM employees
)
```

  **查询与141号或174号员工的manager_id和department_id相同的其他员工的employee_id，**
**manager_id，department_id**

```mysql
# 实现方式1：不成对比较
SELECT employee_id, manager_id, department_id
FROM employees
WHERE manager_id IN(
        SELECT manager_id
        FROM employees
        WHERE employees_id IN(141, 174)
)
AND department_id IN(
        SELECT department_id
        FROM employees
        WHERE employees_id IN(141, 174)
)
AND employee_id NOT IN(174,141);

# 实现方式2：成对比较
SELECT employee_id, manager_id, department_id
FROM employees
WHERE (manager_id, department_id) IN(
        SELECT manager_id, department_id
        FROM employees
        WHERE employees_id IN(141, 174)
)
AND employee_id NOT IN(174,141);
```

######  HAVING 中的子查询

  首先执行子查询，向主查询中的HAVING 子句返回结果。

  **查询最低工资大于50号部门最低工资的部门id和其最低工资**

```mysql
SELECT department_id, MIN(salary)
FROM employees
GROUP BY department_id
HAVING MIN(salary) > (
			SELECT MIN(salary)
			FROM employees
			WHERE department_id = 50
)
```

######  CASE中的子查询

  在CASE表达式中使用单列子查询：

  **显式员工的employee_id,last_name和location。其中，若员工department_id与location_id为1800的department_id相同，则location为’Canada’，其余则为’USA’。**

```mysql
SELECT employee_id, last_name, 
          (CASE department_id 
           WHEN
               (SELECT department_id 
                FROM departments
                WHERE location_id = 1800)
           THEN 'Canada' ELSE 'USA' END) location
FROM employees
```

######  子查询中的空值问题

```mysql
SELECT last_name, job_id
FROM employees
WHERE job_id =
			(SELECT job_id
			FROM employees
			WHERE last_name = 'Haas');
```

> > 子查询不返回任何行

###### 非法使用子查询

```mysql
SELECT employee_id, last_name
FROM employees
WHERE salary =
            (SELECT MIN(salary)
            FROM employees
            GROUP BY department_id)
```

> > 多行子查询使用单行比较符

##### 多行子查询

  多行子查询也称为集合比较子查询，内查询返回多行，使用多行比较操作符。

| 操作符  | 含义                           |
| ---- | ---------------------------- |
| IN   | 等于列表中的**任意一个**               |
| ANY  | 需要和单行比较操作符一起使用，和子查询返回的某一个值比较 |
| ALL  | 需要和单行比较操作符一起使用，和子查询返回的所有值比较  |
| SOME | 实际上是ANY的别名，作用相同，一般常使用ANY     |

###### 代码演示

  **返回其它job_id中比job_id为‘IT_PROG’部门任一工资低的员工的员工号、姓名、job_id 以及salary**

```mysql
SELECT last_name, job_id, salary
FROM employees
WHERE job_id <> 'IT_PROG'
AND salary < ANY (
    SELECT salary
    FROM employees
    WHERE job_id = 'IT_PROG'
)
```

  **返回其它job_id中比job_id为‘IT_PROG’部门所有工资都低的员工的员工号、姓名、job_id以及salary**

```mysql
SELECT last_name, job_id, salary
FROM employees
WHERE job_id <> 'IT_PROG'
AND salary < ALL (
    SELECT salary
    FROM employees
    WHERE job_id = 'IT_PROG'
)
```

  **查询平均工资最低的部门id**

```mysql
# 方式一：
SELECT department_id
FROM employees
GROUP BY department_id
HAVING AVG(salary) = (
	SELECT MIN(avg_sal)
    FROM (
      SELECT AVG(salary) avg_sal
      FROM employees
      GROUP BY department_id
    ) t_dept_avg_sal
);

# 方式二：
SELECT department_id
FROM employees
GROUP BY department_id
HAVING AVG(salary) <= ALL (
      SELECT AVG(salary) avg_sal
      FROM employees
      GROUP BY department_id
);
```

###### 空值问题

  如果内查询有null值，那么查询时，整个查询结果为空表。

##### 相关子查询

###### 相关子查询执行流程

  如果子查询的执行依赖于外部查询，通常情况下都是因为子查询中的表用到了外部的表，并进行了条件关联，因此每执行一次外部查询，子查询都要重新计算一次，这样的子查询就称之为 关联子查询 。

  相关子查询按照一行接一行的顺序执行，主查询的每一行都执行一次子查询。

```mysql
GET 从主查询中获取候选列--> EXECUTR 子查询使用主查询的数据 --> USE 如果满足子查询的条件则返回该行 --> GET...（重复上面步骤）
```

  子查询中使用主查询中的列。

###### 代码示例

  **查询员工中工资大于本部门平均工资的员工的last_name,salary和其department_id**

```mysql
# 方式一
SELECT last_name, salary, department_id
FROM employees e1
WHERE salary > (
        SELECT AVG(salary)
        FROM employees e2
        WHERE e1.department_id = e2.department_id
);

# 方式二
SELECT last_name, salary, department_id
FROM employees e1, (
  SELECT AVG(salary) avg_sal, department_id
  FROM employees
  GROUP BY department_id
) e2
WHERE e1.department_id = e2.department_id;
```

  **查询员工的id,salary,按照department_name 排序**

```mysql
SELECT employee_id,salary
FROM employees e
ORDER BY (
				SELECT department_name
				FROM departments d
				WHERE e.`department_id` = d.`department_id`
				);
```

  **若employees表中employee_id与job_history表中employee_id相同的数目不小于2，输出这些相同id的员工的employee_id,last_name和其job_id**

```mysql
SELECT employee_id, last_name, job_id
FROM employees e
WHERE 2 <= (
  	SELECT COUNT(*)
  	FROM job_history j
  	WHERE e.employee_id = j.employee_id
)
```

######  **EXISTS** 与 NOT EXISTS关键字

* 关联子查询通常也会和 `EXISTS`操作符一起来使用，用来检查在子查询中是否存在满足条件的行。
* **如果在子查询中不存在满足条件的行：**
  * 条件返回 FALSE
  * 继续在子查询中查找
* **如果在子查询中存在满足条件的行：**
  * 不在子查询中继续查找
  * 条件返回 TRUE
* NOT EXISTS关键字表示如果不存在某种条件，则返回TRUE，否则返回FALSE。

**代码示例**

  查询公司管理者的employee_id，last_name，job_id，department_id信息。

```mysql
SELECT employee_id, last_name, job_id, department_id
FROM employees e1
WHERE EXISTS (
  	SELECT *
    FROM employees e2
  	WHERE e1.employee_id = e2.manager_id
)

# 自连接
SELECT DISTINCT e1.employee_id, e1.last_name, e1.job_id, e1.department_id
FROM employees e1, employees e2
WHERE e1.employee_id = e2.manager_id;

# IN
SELECT employee_id,last_name,job_id,department_id
FROM employees
WHERE employee_id IN (
    SELECT DISTINCT manager_id
    FROM employees
);
```

  **查询departments表中，不存在于employees表中的部门的department_id和department_name**

```mysql
SELECT department_id, department_name
FROM departments d
WHERE NOT EXISTS (
  		SELECT *
  		FROM employees e
  		WHERE d.department_id = e.department_id
);

# 连接查询
SELECT d.department_id, d.department_name
FROM departments d LEFT JOIN employees e
ON d.department_id = e.department_id
WHERE e.department_id IS NULL;
```

###### 相关更新

```mysql
UPDATE table1 alias1
SET column = (SELECT expression
              FROM table2 alias2
              WHERE alias1.column = alias2.column);
```

  使用相关子查询依据一个表中的数据更新另一个表的数据。

  **在employees中增加一个department_name字段，数据为员工对应的部门名称**

```mysql
# 1）
ALTER TABLE employees
ADD(department_name VARCHAR2(14));

# 2）
UPDATE employees e
SET department_name = (SELECT department_name
                       FROM departments d
                       WHERE e.department_id = d.department_id);
```

###### 相关删除

```mysql
DELETE FROM table1 alias1
WHERE column operator (SELECT expression
                       FROM table2 alias2
                       WHERE alias1.column = alias2.column);
```

  使用相关子查询依据一个表中的数据删除另一个表的数据。

  **删除表employees中，其与emp_history表皆有的数据**

```mysql
DELETE FROM employees e
WHERE employee_id IN
            (SELECT employee_id
             FROM emp_history
             WHERE employee_id = e.employee_id);
```

###### 思考题

  自连接和子查询哪个更好？

  答：自连接。

> > 题目中可以使用子查询，也可以使用自连接。一般情况建议你使用自连接，因为在许多 DBMS 的处理过程中，对于自连接的处理速度要比子查询快得多。
> >
> > 可以这样理解：子查询实际上是通过未知表进行查询后的条件判断，而自连接是通过已知的自身数据表进行条件判断，因此在大部分 DBMS 中都对自连接处理进行了优化。



### 创建和管理表

#### 基础知识

##### 一条数据存储的过程

  存储数据是处理数据的第一步 。只有正确地把数据存储起来，我们才能进行有效的处理和分析。否则，只能是一团乱麻，无从下手。

  那么，怎样才能把用户各种经营相关的、纷繁复杂的数据，有序、高效地存储起来呢？ 在 MySQL 中，一个完整的数据存储过程总共有 4 步，分别是创建数据库、确认字段、创建数据表、插入数据。

> >创建数据库 --> 确认字段 --> 创建数据表 --> 插入数据

  我们要先创建一个数据库，而不是直接创建数据表呢？

  因为从系统架构的层次上看，MySQL 数据库系统从大到小依次是 数据库服务器 、 数据库 、 数据表 、数据表的 行与列 。

  MySQL 数据库服务器之前已经安装。所以，我们就从创建数据库开始。

##### 标识符命名规则

- 数据库、表名不得超过30个字符，变量名限制为29。
- 必须只能保护`A-Z`、`a-z`、`0-9`、`__`共63个字符。
- 数据库名、表名、字段名等对象名中间不要包含空格。
- 同一个MySQL软件中，数据库不能同名；同一个数据库中，表不能同名；同一个表中，字段不能同名。
- 必须保证你的字段没有和保留字、数据库系统或常用方法冲突。如果非要坚持使用，请在SQL语句中使用`符号（着重号）引起了。
- 保持字段名和类型的一致性，在命名字段并为其指定数据类型的时候一定要保证一致性，假如一个数据类型在一个表里是整数，那在另一个表里可能是字符串。

##### MySQL 数据类型

| 类型       | 类型举例                                     |
| -------- | ---------------------------------------- |
| 整数类型     | TINYINT、SMALLINT、MEDIUMINT、**INT(或INTEGER)**、BIGINT |
| 浮点类型     | FLOAT、DOUBLE                             |
| 定点数类型    | **DECIMAL**                              |
| 位类型      | BIT                                      |
| 日期时间类型   | YEAR、TIME、**DATE**、DATETIME、TIMESTAMP    |
| 文本字符串类型  | CHAR、**VARCHAR**、TINYTEXT、TEXT、MEDIUMTEXT、LONGTEXT |
| 枚举类型     | ENUM                                     |
| 集合类型     | SET                                      |
| 二进制字符串类型 | BINARY、VARBINARY、TINYBLOB、BLOB、MEDIUMBLOB、LONGBLOB |
| JSON类型   | JSON对象、JSON数组                            |
| 空间数据类型   | 单值：GEOMETRY、POINT、LINESTRING、POLYGON； 集合：MULTIPOINT、MULTILINESTRING、MULTIPOLYGON、GEOMETRYCOLLECTION |

  其中，常用的几类类型介绍如下：

| 数据类型          | 描述                                       |
| ------------- | ---------------------------------------- |
| INT           | 从-2^31到2^31-1的整型数据。存储大小为 4个字节            |
| CHAR(size)    | 定长字符数据。若未指定，默认为1个字符，最大长度255              |
| VARCHAR(size) | 可变长字符数据，根据字符串实际长度保存，必须指定长度               |
| FLOAT(M,D)    | 单精度，占用4个字节，M=整数位+小数位，D=小数位。 D<=M<=255,0<=D<=30，默认M+D<=6 |
| DOUBLE(M,D)   | 双精度，占用8个字节，D<=M<=255,0<=D<=30，默认M+D<=15  |
| DECIMAL(M,D)  | 高精度小数，占用M+2个字节，D<=M<=65，0<=D<=30，最大取值范围与DOUBLE相同。 |
| DATE          | 日期型数据，格式'YYYY-MM-DD'                     |
| BLOB          | 二进制形式的长文本数据，最大可达4G                       |
| TEXT          | 长文本数据，最大可达4G                             |

#### 创建和管理数据库

##### 创建数据库

* 方式1：创建数据库，重复创建会报错。

```mysql
CREATE DATABASE 数据库名;
```

* 方式2：创建数据库并指定字符集。

```mysql
CREATE DATABASE 数据库名 CHARACTER SET 字符集;
```

* 方式3：判断数据库是否已经存在，不存在则创建数据库（ 推荐 ），数据库存在也不会报错。

```mysql
CREATE DATABASE IF NOT EXISTS 数据库名;
```

  如果MySQL中已经存在相关的数据库，则忽略创建语句，不再创建数据库。

> >注意：DATABASE 不能改名。一些可视化工具可以改名，它是建新库，把所有表复制到新库，再删旧库完成的。

##### 使用数据库

* 查看当前所有的数据库

```mysql
SHOW DATABASES; #有一个S，代表多个数据库
```

* 查看当前正在使用的数据库

```mysql
SELECT DATABASE(); #使用的一个 mysql 中的全局函数
```

* 查看指定库下所有的表

```mysql
SHOW TABLES FROM 数据库名;
```

* 查看数据库的创建信息

```mysql
SHOW CREATE DATABASE 数据库名;
或者：
SHOW CREATE DATABASE 数据库名\G
```

* 使用/切换数据库

```mysql
USE 数据库名;
```

> >注意：要操作表格和数据之前必须先说明是对哪个数据库进行操作，否则就要对所有对象加上“数据库名.”。

##### 修改数据库

* 更改数据库字符集

```mysql
ALTER DATABASE 数据库名 CHARACTER SET 字符集; #比如：gbk、utf8等
```

##### 删除数据库

* 方式1：删除指定的数据库

```mysql
DROP DATABASE 数据库名;
```

* 方式2：删除指定的数据库（ 推荐 ）

```mysql
DROP DATABASE IF EXISTS 数据库名;
```

#### 创建表

##### 创建方式1

* **必须具备：**

  * CREATE TABLE权限
  * 存储空间

* **语法格式：**

  ```mysql
  CREATE TABLE [IF NOT EXISTS] 表名(
        字段1, 数据类型 [约束条件] [默认值],
        字段2, 数据类型 [约束条件] [默认值],
        字段3, 数据类型 [约束条件] [默认值],
        ……
        [表约束条件]
  );
  ```

  > >加上了IF NOT EXISTS关键字，则表示：如果当前数据库中不存在要创建的数据表，则创建数据表；如果当前数据库中已经存在要创建的数据表，则忽略建表语句，不再创建数据表。

* **必须指定：**

  * 表名
  * 列名(或字段名)，数据类型，长度

* **可选指定：**

  * 约束条件
  * 默认值



创建举例：

```mysql
-- 创建表
CREATE TABLE emp (
    -- int类型
    emp_id INT,
    -- 最多保存20个中英文字符
    emp_name VARCHAR(20),
    -- 总位数不超过15位
    salary DOUBLE,
    -- 日期类型
    birthday DATE
);
DESC emp #查看表的结构
```

  MySQL在执行建表语句时，将id字段的类型设置为int(11)，这里的11实际上是int类型指定的显示宽度，默认的显示宽度为11。也可以在创建数据表的时候指定数据的显示宽度。

创建举例：

```mysql
CREATE TABLE dept(
    -- int类型，自增
    deptno INT(2) AUTO_INCREMENT,
    dname VARCHAR(14),
    loc VARCHAR(13),
    -- 主键
    PRIMARY KEY (deptno)
);
DESCRIBE dept #查看表的结构
```

> > 在MySQL 8.x版本中，不再推荐为INT类型指定显示长度，并在未来的版本中可能去掉这样的语法。

##### 创建方式2

* 使用 AS subquery 选项，**将创建表和插入数据结合起来**
* 指定的列和子查询中的列要一一对应
* 通过列名和默认值定义列

  举例1：

```mysql
CREATE TABLE emp1 AS SELECT * FROM employees;
CREATE TABLE emp2 AS SELECT * FROM employees WHERE 1=2; -- 创建的emp2是空表
CREATE TABLE dept80
AS
SELECT employee_id, last_name, salary*12 ANNSAL, hire_date
FROM employees
WHERE department_id = 80;
DESCRIBE dept80 #查看表的结构
```

  也就是通过现有的表1，创建一个新的表2与表1选择的列及列的类型一致，同时还会导入表1中的数据。

  举例2：

```mysql
CREATE TABLE emp2
AS
SELECT employee_id, last_name
FROM employees;
```

  如果只想复制表的结构，但是不想复制表的数据

```mysql
CREATE TABLE emp2
AS
SELECT *
FROM employees
WHERE 1 = 2;
```

##### 查看数据表结构

  在MySQL中创建好数据表之后，可以查看数据表的结构。MySQL支持使用 DESCRIBE/DESC 语句查看数据表结构，也支持使用 SHOW CREATE TABLE 语句查看数据表结构。
  语法格式如下：

```mysql
SHOW CREATE TABLE 表名\G
```

  使用SHOW CREATE TABLE语句不仅可以查看表创建时的详细语句，还可以查看存储引擎和字符编码。

#### 修改表

  修改表指的是修改数据库中已经存在的数据表的结构。

  **使用 ALTER TABLE 语句可以实现：**

* 向已有的表中添加列
* 修改现有表中的列
* 删除现有表中的列
* 重命名现有表中的列

##### 追加一个列（字段）

  语法格式如下：

```mysql

```

  举例：

```mysql
ALTER TABLE dept80
ADD job_id varchar(15);
```

  `FIRST`：将追加的字段放在第一位。

```mysql
ALTER TABLE dept80
ADD phone_number varchar(20) FIRST;
```

  `AFTER 字段名`：将追加的字段放在指定字段后面。

```mysql
ALTER TABlE dept80
ADD email VARCHAR(45) AFTER phone_number;
```

##### 修改一个列（字段）

  可以修改列的数据类型，长度、默认值和位置，在开发中基本上不会去修改字段类型，最多也只是修改长度之类的。

  修改字段数据类型、长度、默认值、位置的语法格式如下：

```mysql
ALTER TABLE 表名 MODIFY 【COLUMN】 字段名1 字段类型 【DEFAULT 默认值】【FIRST|AFTER 字段名2】;
```

  举例：

```mysql
ALTER TABLE dept80
MODIFY last_name VARCHAR(30);
```

```mysql
ALTER TABLE dept80
# 修改 salary 字段 和 默认值
MODIFY salary double(9,2) default 1000;
```

  对默认值的修改只影响今后对表的修改，除了这些，还可以对约束修改。

##### 重命名一个列（字段）

  使用 `CHANGE old_column new_column dataType`子句重命名列。语法格式如下：

```mysql
ALTER TABLE 表名 CHANGE 【column】 列名 新列名 新数据类型;
```

  举例·：

```mysql
ALTER TABLE dept80
# 重命名列时，可以修改原来列的类型
CHANGE department_name dept_name varchar(15);
```

##### 删除一个列（字段）

  删除表中某个字段的语法格式如下：

```mysql
ALTER TABLE 表名 DROP 【COLUMN】字段名
```

  举例：

````mysql
ALTER TABLE dept80
DROP COLUMN job_id;
````

#### 重命名表

* 方式一：使用RENAME

  ```mysql
  RENAME TABLE emp
  TO myemp;
  ```

* 方式二：

  ```mysql
  ALTER table dept
  RENAME [TO] detail_dept; -- [TO]可以省略
  ```

* 必须是对象的拥有者

#### 删除表

* 在MySQL中，当一张数据表 `没有与其他任何数据表形成关联关系` 时，可以将当前数据表直接删除。
* 数据和结构都被删除
* 所有正在运行的相关事务被提交
* 所有相关索引被删除
* 语法格式：

```mysql
DROP TABLE [IF EXISTS] 数据表1 [, 数据表2, …, 数据表n];
```

  `IF EXISTS` 的含义为：如果当前数据库中存在相应的数据表，则删除数据表；如果当前数据库中不存在相应的数据表，则忽略删除语句，不再执行删除数据表的操作。

  举例：

```mysql
DROP TABLE dept80;
```

  **DROP TABLE 语句不能回滚**

#### 清空表

* TRUNCATE TABLE语句：
  * 删除表中所有的数据
  * 释放表的存储空间

  举例：

```mysql
TRUNCATE TABLE detail_dept
```

  `DELECT`和`TEUNCATE`都可以实现对表的清空，区别是，`TRUNCATE`语句不能回滚，而使用 `DELETE` 语句删除数据，可以回滚。

```mysql
SET autocommit = FALSE;
DELETE FROM emp2;
#TRUNCATE TABLE emp2;
SELECT * FROM emp2;
ROLLBACK;
SELECT * FROM emp2
```

> > 阿里开发规范：
>
> > 【参考】TRUNCATE TABLE 比 DELETE 速度快，且使用的系统和事务日志资源少，但 TRUNCATE 无事务且不触发 TRIGGER，有可能造成事故，故不建议在开发代码中使用此语句。
>
> > 说明：TRUNCATE TABLE 在功能上与不带 WHERE 子句的 DELETE 语句相同。

#### DCL中 COMMIT 和 ROLLBACK

  `COMMIT`：提交数据。一旦执行COMMIT，则数据就被永久保存在数据库中，意味着数据不可以回滚。

  `ROLLBACK`： 回滚数据。一旦执行`ROLLBACK`，则可以实现数据的回滚。回滚到最近一次的COMMIT之后。

   **DDL和DML说明**

 `DDL`：DDL的操作，一旦执行，就不可以回滚。因为在DDL执行的内部，会默认执行一次COMMIT。

  `DML`：DML的操作，默认情况下不支持回滚。但是如果在执行DML的操作之前，执行了`SET autocommit = FALSE`，则执行的DML操作就可以支持回滚。

#### 内容拓展

* 【 强制 】表名、字段名必须使用小写字母或数字，禁止出现数字开头，禁止两个下划线中间只出现数字。数据库字段名的修改代价很大，因为无法进行预发布，所以字段名称需要慎重考虑。
  * 正例：aliyun_admin，rdc_config，level3_name
  * 反例：AliyunAdmin，rdcConfig，level_3_name
* 【 强制 】禁用保留字，如 desc、range、match、delayed 等，请参考 MySQL 官方保留字。
* 【 强制 】表必备三字段：id, gmt_create, gmt_modified。
  * 说明：其中 id 必为主键，类型为BIGINT UNSIGNED、单表时自增、步长为 1。gmt_create,gmt_modified 的类型均为 DATETIME 类型，前者现在时表示主动式创建，后者过去分词表示被动式更新
* 【 推荐 】表的命名最好是遵循 “业务名称_表的作用”。
  * 正例：alipay_task 、 force_project、 trade_config
* 【 推荐 】库名与应用名称尽量一致。
* 【参考】合适的字符存储长度，不但节约数据库表空间、节约索引存储，更重要的是提升检索速度。
  * 正例：无符号值可以避免误存负数，且扩大了表示范围。

**拓展2：如何理解清空表、删除表等操作需谨慎？！**

  `表删除` 操作将把表的定义和表中的数据一起删除，并且MySQL在执行删除操作时，不会有任何的确认信息提示，因此执行删除操时应当慎重。在删除表前，最好对表中的数据进行` 备份` ，这样当操作失误时可以对数据进行恢复，以免造成无法挽回的后果。

  同样的，在使用` ALTER TABLE `进行表的基本修改操作时，在执行操作过程之前，也应该确保对数据进行完整的 `备份` ，因为数据库的改变是 `无法撤销` 的，如果添加了一个不需要的字段，可以将其删除；相同的，如果删除了一个需要的列，该列下面的所有数据都将会丢失。

**拓展3：MySQL8新特性—DDL的原子化**

  在MySQL 8.0版本中，InnoDB表的DDL支持事务完整性，`即 DDL操作要么成功要么回滚` 。DDL操作回滚日志写入到data dictionary数据字典表mysql.innodb_ddl_log（该表是隐藏的表，通过show tables无法看到）中，用于回滚操作。通过设置参数，可将DDL操作日志打印输出到MySQL错误日志中。

  在MySQL5.7中同时删除1个存在和1个不存在的表时，虽然报错，但还是会删除存在的表。

```mysql
DROP TABLE book1,book2;
```

  在MySQL8.0中同时删除1个存在和1个不存在的表时，报错，不会删除存在的表，也就是说的回滚操作。



### 数据处理之增删改

#### 插入数据

##### 方式1：VALUES的方式添加

  使用这种语法一次只能向表中插入一条数据。

  首先创建一张表。

```mysql
CREATE TABLE test(id INT, name VARCHAR(15), salary DOUBLE(10, 2), start_date DATE)
```

###### 情况一

  为表所有字段默认顺序添加数据。

```mysql
INSERT INTO test VALUES(1, 'tom', 5000, '2022-08-19');
```

  首先添加数据的类型必须跟创建表的字段类型顺序一致，否则会报错。

  错误的写法：

```mysql
INSERT INTO test VALUES(2, 5000, '2022-08-19', 'jerry');
```

###### 情况二

   为表的指定字段插入数据。

```mysql
INSERT INTO test(id, start_date, name, salary) VALUES(3, '2022-08-22', '张三', 5500);
```

  给表插入数据时，数据的类型要和你指定字段类型数据一致，否则会报错。

  对于没有数据插入的字段，如果没有限制或者是默认值，那么该字段的数据为null。

```mysql
INSERT INTO test(id, name, salary) VALUES(4, '李四', 5700);
```

  对于上面代码，由于插入数据时没有指定`start_date`字段的数据，且没有默认值和一些限制，那么`start_date`的值为null。

###### 情况三

  `INSERT`语句可以同时向数据表中插入多条记录，插入时指定多个值列表，每个值列表之间用逗号分隔开。

```mysql
INSERT INTO test(id, name, salary)
VALUES
(5, '关羽', 7000),
(6, '赵云', 6500);
```

  使用INSERT同时插入多条记录时，MySQL会返回一些在执行单行插入时没有的额外信息，这些信息的含义如下：

* Records：表明插入的记录条数。
* Duplicates：表明插入时被忽略的记录，原因可能是这些记录包含了重复的主键值。
* Warnings：表明有问题的数据值，例如发生数据类型转换。

> >一个同时插入多行记录的INSERT语句等同于多个单行插入的INSERT语句，但是多行的INSERT语句在处理过程中 `效率更高 `。因为MySQL执行单条INSERT语句插入多行数据比使用多条INSERT语句快，所以在插入多条记录时最好选择使用单条INSERT语句的方式插入。

##### 方式2：将查询结果插入到表中

  INSERT还可以将SELECT语句查询的结果插入到表中，此时不需要把每一条记录的值一个一个输入，只需要使用一条INSERT语句和一条SELECT语句组成的组合语句即可快速地从一个或多个表中向一个表中插入多行。

  语法格式：

```mysql
INSERT INTO 目标表名
(tar_column1 [, tar_column2, …, tar_columnn])
SELECT
(src_column1 [, src_column2, …, src_columnn])
FROM 源表名
[WHERE condition]
```

  举例：

```mysql
INSERT INTO test(id, salary, name, start_date)
SELECT employee_id, salary, last_name, hire_date
FROM employees
WHERE department_id IN (10, 20, 30);
```

  查询的数据类型要与插入数据的类型一一对应。还得确定查询表的数据字段长度是否小于等于插入表的数据的长度。

#### 更新数据

  使用`UPDATE`关键字更新数据。

```mysql
UPDATE test
SET salary = 10000
WHERE id = 1
```

  当没有`WHERE`时，更新数据会更新整个字段。

  更新多个字段数据：

```mysql
UPDATE test
SET name = 'Jerry', salary = 11000
WHERE id = 0
```

  更新多条数据：

```mysql
UPDATE test
SET salary = salary * 1.2
WHERE id IN(3, 4, 5)
```

  更新数据时，可能字段类型不匹配或者是`WHERE`问题，可能会导致更新不成功，如果需要回滚数据，需要保证在DML前，进行设置：**SET AUTOCOMMIT = FALSE;**

#### 删除数据

  使用`DELETE`删除数据。

```mysql
# 删除 id 为 1 的数据
DELETE FROM test
WHERE id = 1;
```

  删除多条数据

```mysql
# 删除 id 大于 1 的数据
DELETE FROM test
WHERE id > 1;
```

  清空数据表

```mysql
DELETE FROM test;
```

  可能由于约束问题，会导致删除数据失败。

#### 8.0 新特性 计算列

  什么叫计算列呢？简单来说就是某一列的值是通过别的列计算得来的。例如，a列值为1、b列值为2，c列不需要手动插入，定义a+b的结果为c的值，那么c就是计算列，是通过别的列计算得来的。
  在MySQL 8.0中，CREATE TABLE 和 ALTER TABLE 中都支持增加计算列。下面以CREATE TABLE为例进行讲解。
  举例：定义数据表tb1，然后定义字段id、字段a、字段b和字段c，其中字段c为计算列，用于计算a+b的值。 首先创建测试表tb1，语句如下：

```mysql
CREATE TABLE tb1(
  a INT,
  b INT,
  c INT GENERATED ALWAYS AS (a + b) VIRTUAL
)
```

  添加数据

```mysql
INSERT INTO tb1 VALUES(100, 200)
```

  查看数据

```mysql
SELECT * FROM tb1
```

  可以看到c的数据为300。

  增加表的字段为计算列：

```mysql
ALTER TABLE tb1
ADD d INT GENERATED ALWAYS AS (a + c) VIRTUAL;
```

  修改表的计算列：

```mysql
ALTER TABLE tb1
MODIFY b INT GENERATED ALWAYS AS (a * 2) VIRTUAL;
```



### MySQL数据类型

| 类型       | 类型举例                                     |
| -------- | ---------------------------------------- |
| 整数类型     | TINYINT、SMALLINT、MEDIUMINT、**INT(或INTEGER)**、BIGINT |
| 浮点类型     | FLOAT、DOUBLE                             |
| 定点数类型    | **DECIMAL**                              |
| 位类型      | BIT                                      |
| 日期时间类型   | YEAR、TIME、**DATE**、DATETIME、TIMESTAMP    |
| 文本字符串类型  | CHAR、**VARCHAR**、TINYTEXT、TEXT、MEDIUMTEXT、LONGTEXT |
| 枚举类型     | ENUM                                     |
| 集合类型     | SET                                      |
| 二进制字符串类型 | BINARY、VARBINARY、TINYBLOB、BLOB、MEDIUMBLOB、LONGBLOB |
| JSON类型   | JSON对象、JSON数组                            |
| 空间数据类型   | 单值：GEOMETRY、POINT、LINESTRING、POLYGON； 集合：MULTIPOINT、MULTILINESTRING、MULTIPOLYGON、GEOMETRYCOLLECTION |

  常见数据类型的属性，如下

| MySQL关键字           | 含义            |
| ------------------ | ------------- |
| NULL               | 数据列可包含NULL值   |
| NOT NULL           | 数据列不允许包含NULL值 |
| DEFAULT            | 默认值           |
| PRIMARY KEY        | 主键            |
| AUTO_INCREMENT     | 自动递增，适用于整数类型  |
| UNSIGNED           | 无符号           |
| CHARACTER SET name | 指定一个字符集       |

  `CHARACTER SET name`创建数据库、表或者字段时可以使用。

```mysql
# 创建数据库时使用
CREATE DATABASE IF NOT EXISTS myDB CHARACTER SET 'utf8';

# 创建表时使用
CREATE TABLE IF NOT EXISTS myTable(id INT(7)) CHARACTER SET 'utf8';

# 创建字段时使用
CREATE TABLE IF NOT EXISTS myTable2(id INT(7), name VARCHAR(15) CHARACTER SET 'utf8');
```

#### 整数类型

##### 类型介绍

  整数类型一共有 5 种，包括 TINYINT、SMALLINT、MEDIUMINT、INT（INTEGER）和 BIGINT。它们的区别如下表所示：

| 整数类型        | 字节   | 有符号数值取值范围                                | 无符号数值取值范围                |
| ----------- | ---- | ---------------------------------------- | ------------------------ |
| TINYINT     | 1    | -128 ~ 127                               | 0 ~ 255                  |
| SMALLINT    | 2    | -32768~32767                             | 0 ~ 65535                |
| MEDIUMINT   | 3    | -8388608 ~ 8388607                       | 0 ~ 16777215             |
| INT、INTEGER | 4    | -2147483648 ~ 2147483647                 | 0 ~ 4294967295           |
| BIGINT      | 8    | - 9223372036854775808 ~ 9223372036854775807 | 0 ~ 18446744073709551615 |

##### 可选属性

  整数类型的可选属性有三个：M、 UNSIGNED、ZEROFILL

###### M

  `M `: 表示显示宽度，M的取值范围是(0, 255)。例如，int(5)：当数据宽度小于5位的时候在数字前面需要用字符填满宽度。该项功能需要配合“` ZEROFILL `”使用，表示用“0”填满宽度，否则指定显示宽度无效。

  如果设置了显示宽度，那么插入的数据宽度超过显示宽度限制，会不会截断或插入失败？

  答案：不会对插入的数据有任何影响，还是按照类型的实际宽度进行保存，即 `显示宽度与类型可以存储的值范围无关` 。**从MySQL 8.0.17开始，整数数据类型不推荐使用显示宽度属性**。

  整型数据类型可以在定义表结构时指定所需要的显示宽度，如果不指定，则系统为每一种类型指定默认的宽度值。

```mysql
CREATE TABLE test_int1 ( x TINYINT, y SMALLINT, z MEDIUMINT, m INT, n BIGINT );
```

  在MySQL5.7版本创建表，然后查看表的结构：

```mysql
DESC test_int1;
```

  在表的结构中，你可以看到这样的结构：

```mysql
tinyint(4)、smallint(6)、mediumint(9)、int(11)、bigint(20) 
```

  这些括号后面的数字就是显示宽度的意思。

  `M`和`ZEROFILL`一起使用：

```mysql
CREATE TABLE test_int2 ( x INT, Y INT(5) ZEROFILL );
```

  上面代码中，定义了两个字段，其中y字段的显示宽度为5。

```mysql
INSERT INTO test_int2(x, y)
VALUES
(123, 123),
(123456, 123456);
```

  查看数据：

```mysql
SELECT * FROM test_int2;
```

  你会发现y字段中`123`的数据显示为`00123`，`M`和`ZEROFILL`一起使用的意思就是，当数据的长度超过设定`M`的大小，MySQL不作处理；当数据的长度小于`M`设定的大小，且使用`ZEROFILL`补零，那么MySQL会将数据长度补零补至`M`的大小。

###### UNSIGNED

  `UNSIGNED `: 无符号类型（非负），所有的整数类型都有一个可选的属性`UNSIGNED`（无符号属性），无符号整数类型的最小取值为0。所以，如果需要在MySQL数据库中保存非负整数值时，可以将整数类型设置为无符号类型。

  int类型默认显示宽度为int(11)，无符号int类型默认显示宽度为int(10)。

  如何使用：

```mysql
CREATE TABLE test_int3(
	f1 INT UNSIGNED
);
```

######  ZEROFILL

  `ZEROFILL `: 0填充,（如果某列是`ZEROFILL`，那么MySQL会自动为当前列添加`UNSIGNED`属性），如果指定了`ZEROFILL`只是表示不够M位时，用0在左边填充，如果超过M位，只要不超过数据存储范围即可。

  原来，在 int(M) 中，M 的值跟 int(M) 所占多少存储空间并无任何关系。 int(3)、int(4)、int(8) 在磁盘上都是占用` 4 bytes `的存储空间。也就是说，int(M)，必须和`UNSIGNED ZEROFILL`一起使用才有意义。如果整数值超过M位，就按照实际位数存储。只是无须再用字符 0 进行填充。

  如何使用：

```mysql
CREATE TABLE test_int3(
	f1 INT(5) ZEROFILL
);
```

  使用`ZEROFILL`相当于下面写法：

```mysql
# MySQL会自动补 UNSIGNED
CREATE TABLE test_int3(
	f1 INT(5) UNSIGNED ZEROFILL
);
```

##### 适用范围

  `TINYINT `：一般用于枚举数据，比如系统设定取值范围很小且固定的场景。
  `SMALLINT `：可以用于较小范围的统计数据，比如统计工厂的固定资产库存数量等。
  `MEDIUMINT `：用于较大整数的计算，比如车站每日的客流量等。
  `INT、INTEGER` ：取值范围足够大，一般情况下不用考虑超限问题，用得最多。比如商品编号。
  `BIGINT `：只有当你处理特别巨大的整数时才会用到。比如双十一的交易量、大型门户网站点击量、证券公司衍生产品持仓等。

##### 如何选择

  在评估用哪种整数类型的时候，你需要考虑 **存储空间** 和 **可靠性** 的平衡问题：一方 面，用占用字节数少的整数类型可以节省存储空间；另一方面，要是为了节省存储空间， 使用的整数类型取值范围太小，一旦遇到超出取值范围的情况，就可能引起 **系统错误** ，影响可靠性。

  举个例子，商品编号采用的数据类型是 INT。原因就在于，客户门店中流通的商品种类较多，而且，每天都有旧商品下架，新商品上架，这样不断迭代，日积月累。

  如果使用 SMALLINT 类型，虽然占用字节数比 INT 类型的整数少，但是却不能保证数据不会超出范围65535。相反，使用 INT，就能确保有足够大的取值范围，不用担心数据超出范围影响可靠性的问题。

  你要注意的是，在实际工作中，**系统故障产生的成本远远超过增加几个字段存储空间所产生的成本**。因此，建议首先确保数据不会超过取值范围，在这个前提之下，再去考虑如何节省存储空间。

#### 浮点类型

##### 类型介绍

  浮点数和定点数类型的特点是可以 `处理小数` ，你可以把整数看成小数的一个特例。因此，浮点数和定点数的使用场景，比整数大多了。 MySQL支持的浮点数类型，分别是 `FLOAT`、`DOUBLE`、`REAL`。

* `FLOAT `表示单精度浮点数，占用字节数4；
* `DOUBLE `表示双精度浮点数，占用字节数8；

  `REAL`默认就是 `DOUBLE`。如果你把 SQL 模式设定为启用“ `REAL_AS_FLOAT` ”，那 么，MySQL 就认为`REAL `是 `FLOAT`。如果要启用“`REAL_AS_FLOAT`”，可以通过以下 SQL 语句实现：

```mysql
SET sql_mode = “REAL_AS_FLOAT”;
```

**问题1**：FLOAT 和 DOUBLE 这两种数据类型的区别是啥呢？

  FLOAT 占用字节数少，取值范围小；DOUBLE 占用字节数多，取值范围也大。

**问题2**：为什么浮点数类型的无符号数取值范围，只相当于有符号数取值范围的一半，也就是只相当于有符号数取值范围大于等于零的部分呢？

  MySQL 存储浮点数的格式为： `符号(S)` 、` 尾数(M)` 和 `阶码(E)` 。因此，无论有没有符号，MySQL 的浮点数都会存储表示符号的部分。因此， 所谓的无符号数取值范围，其实就是有符号数取值范围大于等于零的部分。

#####  数据精度说明

  对于浮点类型，在MySQL中单精度值使用 4 个字节，双精度值使用 8 个字节。

* MySQL允许使用 `非标准语法` （其他数据库未必支持，因此如果涉及到数据迁移，则最好不要这么用）： `FLOAT(M,D) `或 `DOUBLE(M,D)` 。这里，M称为` 精度` ，D称为 `标度` 。**(M,D)中 M=整数位+小数位**，**D=小数位**。 D<=M<=255，0<=D<=30。

  例如，定义为`FLOAT(5,2)`的一个列可以显示为-999.99-999.99。

     如果整数位超过3位数则会报错，如`1000`、`1234.00`，

     如果是小数位超过2位，那么会有一个四舍五入的情况，如：`123.456`，查看数据你会发     现存储的数据变为了`123.46`，如果四舍五入之后的数整数部分超过3位也会报错，如：`999.995`、`999.996`。

* `FLOAT`和`DOUBLE`类型在不指定(M,D)时，默认会按照实际的精度（由实际的硬件和操作系统决定）来显示。

* 说明：浮点类型，也可以加 `UNSIGNED `，但是不会改变数据范围，例如：`FLOAT(3,2) UNSIGNED`仍然只能表示0-9.99的范围。

* 不管是否显式设置了精度(M,D)，这里MySQL的处理方案如下：

  * 如果存储时，整数部分超出了范围，MySQL就会报错，不允许存这样的值
  * 如果存储时，小数点部分若超出范围，就分以下情况：
    * 若四舍五入后，整数部分没有超出范围，则只警告，但能成功操作并四舍五入删除多余的小数位后保存。例如在`FLOAT(5,2)`列内插入999.009，近似结果是999.01。
    * 若四舍五入后，整数部分超出范围，则MySQL报错，并拒绝处理。如`FLOAT(5,2)`列内插入999.995和-999.995都会报错。

* **从MySQL 8.0.17开始，FLOAT(M,D) 和DOUBLE(M,D)用法在官方文档中已经明确不推荐使用**，将来可能被移除。另外，关于浮点型`FLOAT`和`DOUBLE`的`UNSIGNED`也不推荐使用了，将来也可能被移除。

##### 精度误差说明

  浮点数类型有个缺陷，就是不精准。下面我来重点解释一下为什么 MySQL 的浮点数不够精准。比如，我们设计一个表，有f1这个字段，插入值分别为0.47,0.44,0.19，我们期待的运行结果是：0.47 + 0.44 + 0.19 = 1.1，结果却是 1.0999999999999999。

  查询结果是 1.0999999999999999。虽然误差很小，但确实有误差。 尝试把数据类型改成 `FLOAT`，然后运行求和查询，得到的是1.0999999940395355。显然，误差更大了。

  那么，为什么会存在这样的误差呢？问题还是出在 MySQL 对浮点类型数据的存储方式上。

  MySQL 用 4 个字节存储 `FLOAT` 类型数据，用 8 个字节来存储 `DOUBLE` 类型数据。无论哪个，都是采用二进制的方式来进行存储的。比如 9.625，用二进制来表达，就是 1001.101，或者表达成 1.001101×2^3。如果尾数不是 0 或 5（比如 9.624），你就无法用一个二进制数来精确表达。进而，就只好在取值允许的范围内进行四舍五入。

  在编程中，如果用到浮点数，要特别注意误差问题，**因为浮点数是不准确的，所以我们要避免使用“=”来判断两个数是否相等**。同时，在一些对精确度要求较高的项目中，千万不要使用浮点数，不然会导致结果错误，甚至是造成不可挽回的损失。那么，MySQL 有没有精准的数据类型呢？当然有，这就是定点数类型： `DECIMAL `。

#### 定点数类型

##### 类型介绍

  MySQL中的定点数类型只有 DECIMAL 一种类型。

| 数据类型                     | 字节数   | 含义         |
| ------------------------ | ----- | ---------- |
| DECIMAL(M,D),DEC,NUMERIC | M+2字节 | 有效范围由M和D决定 |

  使用 `DECIMAL(M,D)` 的方式表示高精度小数。其中，**M被称为精度，D被称为标度。0<=M<=65，0<=D<=30，D<M**, 例如：

  定义`DECIMAL（5,2)`的类型，表示该列取值范围是-999.99~999.99。

  `DECIMAL(M,D)`的最大取值范围与`DOUBLE`类型一样，但是有效的数据范围是由M和D决定的。`DECIMAL `的存储空间并不是固定的，由精度值M决定，总共占用的存储空间为M+2个字节。也就是说，在一些对精度要求不高的场景下，比起占用同样字节长度的定点数，浮点数表达的数值范围可以更大一些。

  定点数在MySQL内部是以` 字符串 `的形式进行存储，这就决定了它一定是精准的。

  当`DECIMAL`类型不指定精度和标度时，其默认为`DECIMAL(10,0)`。当数据的精度超出了定点数类型的精度范围时，则MySQL同样会进行四舍五入处理。

  如何使用：

```mysql
CREATE TABLE test_decimal1(
  f1 DECIMAL,
  f2 DECIMAL(5,2)
);
```

  f1默认精度是`DECIMAL(10, 0)`。

  对于f2来说，如果整数位超过3位数则会报错，如`1000`、`1234.00`，如果是小数位超过2位，那么会有一个四舍五入的情况，如：`123.456`，查看数据你会发     现存储的数据变为了`123.46`，如果四舍五入之后的数整数部分超过3位也会报错，如：`999.995`、`999.996`。

  **浮点数 vs 定点数**

* 浮点数相对于定点数的优点是在长度一定的情况下，浮点类型取值范围大，但是不精准，适用于需要取值范围大，又可以容忍微小误差的科学计算场景（比如计算化学、分子建模、流体动力学等）
* 定点数类型取值范围相对小，但是精准，没有误差，适合于对精度要求极高的场景 （比如涉及金额计算的场景）

> >“由于 DECIMAL 数据类型的精准性，在我们的项目中，除了极少数（比如商品编号）用到整数类型外，其他的数值都用的是 DECIMAL，原因就是这个项目所处的零售行业，要求精准，一分钱也不能差。 ” ——来自某项目经理

#### 位类型：BIT

  BIT类型中存储的是二进制值，类似010110。

| 二进制字符串类型 | 长度   | 长度范围         | 占用空间           |
| -------- | ---- | ------------ | -------------- |
| BIT(M)   | M    | 1 <= M <= 64 | 约为(M + 7)/8个字节 |

  BIT类型，如果没有指定(M)，默认是1位。这个1位，表示只能存1位的二进制值。这里(M)是表示二进制的位数，位数最小值为1，最大值为64。

```mysql
CREATE TABLE test_bit1(
  f1 BIT,
  f2 BIT(5),
  f3 BIT(64)
);
```

  注意：在向BIT类型的字段中插入数据时，一定要确保插入的数据在BIT类型支持的范围内。

  使用SELECT命令查询位字段时，可以用 BIN() 或 HEX() 函数进行读取。

```mysql
SELECT BIN(f1), HEX(f2)
FROM test_bit1;
```

  加0可以隐式转换为十进制数

```mysql
SELECT f1 + 0, f2 + 0
FROM test_bit1;
```

#### 日期与时间类型

  日期与时间是重要的信息，在我们的系统中，几乎所有的数据表都用得到。原因是客户需要知道数据的时间标签，从而进行数据查询、统计和处理。

  MySQL有多种表示日期和时间的数据类型，不同的版本可能有所差异，MySQL8.0版本支持的日期和时间类型主要有：YEAR类型、TIME类型、DATE类型、DATETIME类型和TIMESTAMP类型。

* YEAR 类型通常用来表示年
* DATE 类型通常用来表示年、月、日
* TIME 类型通常用来表示时、分、秒
* DATETIME 类型通常用来表示年、月、日、时、分、秒
* TIMESTAMP 类型通常用来表示带时区的年、月、日、时、分、秒

| 类型        | 名称   | 字节   | 日期格式               | 最小值                    | 最大值                   |
| --------- | ---- | ---- | ------------------ | ---------------------- | --------------------- |
| YEAR      | 年    | 1    | YYYY或YY            | 1901                   | 2155                  |
| TIME      | 时间   | 3    | HH:MM:SS           | -838:59:59             | 838:59:59             |
| DATE      | 日期   | 3    | YYYY-MM-DD         | 1000-01-01             | 9999-12-03            |
| DATETIME  | 日期时间 | 8    | YYYY-MM-DDHH:MM:SS | 1000-01-0100:00:00     | 9999-12-3123:59:59    |
| TIMESTAMP | 日期时间 | 4    | YYYY-MM-DDHH:MM:SS | 1970-01-0100:00:00 UTC | 2038-01-1903:14:07UTC |

  可以看到，不同数据类型表示的时间内容不同、取值范围不同，而且占用的字节数也不一样，要根据实际需要灵活选取。

  为什么时间类型 TIME 的取值范围不是 -23:59:59～23:59:59 呢？原因是 MySQL 设计的 TIME 类型，不光表示一天之内的时间，而且可以用来表示一个时间间隔，这个时间间隔可以超过 24 小时。

##### YEAR类型

  YEAR类型用来表示年份，在所有的日期时间类型中所占用的存储空间最小，只需要 1个字节 的存储空间。

  在MySQL中，YEAR有以下几种存储格式：

* 以4位字符串或数字格式表示YEAR类型，其格式为YYYY，最小值为1901，最大值为2155。
* 以2位字符串格式表示YEAR类型，最小值为00，最大值为99。
  * 当取值为01到69时，表示2001到2069；
  * 当取值为70到99时，表示1970到1999；
  * 当取值整数的0或00添加的话，那么是0000年；
  * 当取值是日期/字符串的'0'添加的话，是2000年。

**从MySQL5.5.27开始，2位格式的YEAR已经不推荐使用**。YEAR默认格式就是“YYYY”，没必要写成YEAR(4)，从MySQL 8.0.19开始，不推荐使用指定显示宽度的YEAR(4)数据类型。

  如何使用：

```mysql
CREATE TABLE test_year(
  f1 YEAR,
  f2 YEAR(4)
);
```

  YEAR默认格式就是“YYYY”，所以f1的格式为`YEAR(4)`。插入数据时，可以是带引号的字符串，也可以是数值。

```mysql
INSERT INTO test_year
VALUES
('2021'),
(2022);
```

  但是不能超过范围，也就是`1901~21555`。

##### DATE类型

  DATE类型表示日期，没有时间部分，格式为 `YYYY-MM-DD` ，其中，YYYY表示年份，MM表示月份，DD表示日期。需要 `3个字节` 的存储空间。在向DATE类型的字段插入数据时，同样需要满足一定的格式条件。

* 以 `YYYY-MM-DD` 格式或者` YYYYMMDD` 格式表示的字符串日期，其最小取值为1000-01-01，最大取值为9999-12-03。YYYYMMDD格式会被转化为YYYY-MM-DD格式。
* 以 `YY-MM-DD` 格式或者 `YYMMDD` 格式表示的字符串日期，此格式中，年份为两位数值或字符串满足YEAR类型的格式条件为：当年份取值为00到69时，会被转化为2000到2069；当年份取值为70到99时，会被转化为1970到1999。
* 使用 `CURRENT_DATE()` 或者 `NOW()` 函数，会插入当前系统的日期。

  如何使用：

```mysql
CREATE TABLE test_date1(
  f1 DATE
);
```

  插入数据可以是字符串，也可以是数值，但是得按照规定的格式，建议使用`YYYY`4个字符的年份：

```mysql
INSERT INTO test_date1
VALUES ('2020-10-01'), ('20201001'),(20201001);
```

  插入当前时间：

```mysql
INSERT INTO test_date1
VALUES (CURRENT_DATE()), (NOW());
```

##### TIME类型

  TIME类型用来表示时间，不包含日期部分。在MySQL中，需要 `3个字节 `的存储空间来存储TIME类型的数据，可以使用“HH:MM:SS”格式来表示TIME类型，其中，HH表示小时，MM表示分钟，SS表示秒。

  在MySQL中，向TIME类型的字段插入数据时，也可以使用几种不同的格式。

​    （1）可以使用带有冒号的字符串，比如' `D HH:MM:SS`' 、' `HH:MM:SS` '、' `HH:MM` '、' `D HH:MM `'、' `D HH` '或' `SS` '格式，都能被正确地插入TIME类型的字段中。其中**D表示天**，**其最小值为0，最大值为34**。如果使用带有D格式的字符串插入TIME类型的字段时，D会被转化为小时，计算格式为D*24+HH。当使用带有冒号并且不带D的字符串表示时间时，表示当天的时间，比如12:10表示12:10:00，而不是00:12:10。

​      （2）可以使用不带有冒号的字符串或者数字，格式为' `HHMMSS` '或者 `HHMMSS` 。如果插入一个不合法的字符串或者数字，MySQL在存储数据时，会将其自动转化为00:00:00进行存储。比如1210，MySQL会将最右边的两位解析成秒，表示00:12:10，而不是12:10:00。

​       （3）使用 CURRENT_TIME() 或者 NOW() ，会插入当前系统的时间。

  如何使用： 

```mysql
CREATE TABLE test_time1(
  f1 TIME
);	
```

  插入数据：

```mysql
INSERT INTO test_time1
VALUES
# 60:30:29
('2 12:30:29'), 
# 12:35:29
('12:35:29'),
# 12:40:00
('12:40'), 
# 60:40:00
('2 12:40'),
# 29:00:00
('1 05'),
# 00:00:45
('45');

INSERT INTO test_time1
VALUES 
# 12:35:20
('123520'), 
# 12:40:11
(124011),
# 00:12:10
(1210);


INSERT INTO test_time1
# 当前系统时间
VALUES (NOW()), (CURRENT_TIME());
```

##### DATETIME类型

  DATETIME类型在所有的日期时间类型中占用的存储空间最大，总共需要 `8` 个字节的存储空间。在格式上为DATE类型和TIME类型的组合，可以表示为 `YYYY-MM-DD HH:MM:SS `，其中YYYY表示年份，MM表示月份，DD表示日期，HH表示小时，MM表示分钟，SS表示秒。

  在向DATETIME类型的字段插入数据时，同样需要满足一定的格式条件。

* 以` YYYY-MM-DD HH:MM:SS `格式或者 `YYYYMMDDHHMMSS `格式的字符串插入DATETIME类型的字段时，最小值为1000-01-01 00:00:00，最大值为9999-12-03 23:59:59。
  * 以YYYYMMDDHHMMSS格式的数字插入DATETIME类型的字段时，会被转化为YYYY-MM-DD HH:MM:SS格式。
* 以 `YY-MM-DD HH:MM:SS` 格式或者 `YYMMDDHHMMSS` 格式的字符串插入DATETIME类型的字段时，两位数的年份规则符合YEAR类型的规则，00到69表示2000到2069；70到99表示1970到1999。
* 使用函数 CURRENT_TIMESTAMP() 和 NOW() ，可以向DATETIME类型的字段插入系统的当前日期和时间。

##### TIMESTAMP类型

  TIMESTAMP类型也可以表示日期时间，其显示格式与DATETIME类型相同，都是` YYYY-MM-DD HH:MM:SS` ，需要4个字节的存储空间。但是TIMESTAMP存储的时间范围比DATETIME要小很多，只能存储“1970-01-01 00:00:01 UTC”到“2038-01-19 03:14:07 UTC”之间的时间。其中，UTC表示世界统一时间，也叫作世界标准时间。

* **存储数据的时候需要对当前时间所在的时区进行转换，查询数据的时候再将时间转换回当前的时区。因此，使用TIMESTAMP存储的同一个时间值，在不同的时区查询时会显示不同的时间。**

  向TIMESTAMP类型的字段插入数据时，当插入的数据格式满足`YY-MM-DD HH:MM:SS`和`YYMMDDHHMMSS`时，两位数值的年份同样符合YEAR类型的规则条件，只不过表示的时间范围要小很多。
  如果向TIMESTAMP类型的字段插入的时间超出了TIMESTAMP类型的范围，则MySQL会抛出错误信息。

**TIMESTAMP和DATETIME的区别：**

* TIMESTAMP存储空间比较小，表示的日期时间范围也比较小
* 底层存储方式不同，TIMESTAMP底层存储的是毫秒值，距离1970-1-1 0:0:0 0毫秒的毫秒值。
* 两个日期比较大小或日期计算时，TIMESTAMP更方便、更快。
* TIMESTAMP和时区有关。TIMESTAMP会根据用户的时区不同，显示不同的结果。而DATETIME则只能反映出插入时当地的时区，其他时区的人查看数据必然会有误差的。

##### 开发中经验

  用得最多的日期时间类型，就是 `DATETIME` 。虽然 MySQL 也支持 YEAR（年）、 TIME（时间）、DATE（日期），以及 TIMESTAMP 类型，但是在实际项目中，尽量用 DATETIME 类型。因为这个数据类型包括了完整的日期和时间信息，取值范围也最大，使用起来比较方便。毕竟，如果日期时间信息分散在好几个字段，很不容易记，而且查询的时候，SQL 语句也会更加复杂。

  此外，一般存注册时间、商品发布时间等，不建议使用DATETIME存储，而是使用 `时间戳 `，因为DATETIME虽然直观，但不便于计算。

#### 文本字符串类型

  在实际的项目中，我们还经常遇到一种数据，就是字符串数据。

  MySQL中，文本字符串总体上分为 `CHAR`、`VARCHAR`、 `TINYTEXT` 、`TEXT` 、`MEDIUMTEXT `、`LONGTEXT `、 `ENUM `、 `SET `等类型。

| 文本字符串类型    | 值的长度 | 长度范围                 | 占用的字符空间         |
| ---------- | ---- | -------------------- | --------------- |
| CHAR(M)    | M    | 0 <= M <= 255        | M 个字节           |
| VARCHAR(M) | M    | 0 <= M <= 65535      | M + 1 个字节       |
| TINYTEXT   | L    | 0 <= L <= 255        | L + 2 个字节       |
| TEXT       | L    | 0 <= L <= 65535      | L + 2 个字节       |
| MEDIUMTEXT | L    | 0 <= L <= 16777215   | L + 3 个字节       |
| LONGTEXT   | L    | 0 <= L <= 4294967295 | L + 4 个字节       |
| ENUM       | L    | 1 <= L <= 65535      | 1 或 2 个字节       |
| SET        | L    | 0 <= L <= 64         | 1,2,3,4 或 8 个字节 |

#####  CHAR与VARCHAR类型

  CHAR和VARCHAR类型都可以存储比较短的字符串。

  **CHAR类型：**

* CHAR(M) 类型一般需要预先定义字符串长度。如果不指定(M)，则表示长度默认是1个字符。
* 如果保存时，数据的实际长度比CHAR类型声明的长度小，则会在 右侧填充 **空格**以达到指定的长度。当**MySQL检索CHAR类型的数据时，CHAR类型的字段会去除尾部的空格**。
* 定义CHAR类型字段时，声明的字段长度即为CHAR类型字段所占的存储空间的字节数。

```mysql
CREATE TABLE test_char1(
  c1 CHAR,
  c2 CHAR(5)
);

INSERT INTO test_char1
VALUES('a','Tom');
# 查询出来的数据，没有空格
SELECT c1,CONCAT(c2,'***') FROM test_char1;

INSERT INTO test_char1(c2)
VALUES('a ');

# 使用 CHAR_LENGTH() 结果为1
SELECT CHAR_LENGTH(c2)
FROM test_char1;
```

  c1字段默认字节长度为1，对于`CHAR_LENGTH()`方法，如果数据是CHAR类型，会将数据的空格去掉。

  **VARCHAR类型：**

* VARCHAR(M) 定义时， 必须指定 长度M，否则报错。
* MySQL4.0版本以下，varchar(20)：指的是20字节，如果存放UTF8汉字时，只能存6个（每个汉字3字节） ；MySQL5.0版本以上，varchar(20)：指的是20字符。
* 检索VARCHAR类型的字段数据时，会保留数据尾部的空格。VARCHAR类型的字段所占用的存储空间为字符串实际长度加1个字节。
* VARCHAR(M)，M看似可以取到最大值65535，但是**实际上最多只能取到21845**，因为utf8中一个汉字3个字节，如果是`utf8mb4`，那么一个汉字占4个字节，M最大能取到`16383`。

  如何使用：

```mysql
CREATE TABLE test_varchar3(
	NAME VARCHAR(5)
);
```

  插入数据：

```mysql
INSERT INTO test_varchar3 VALUES('tom');
```

| 字符串(文本)类型  | 特点   | 长度   | 长度范围            | 占用的存储空间        |
| ---------- | ---- | ---- | --------------- | -------------- |
| CHAR(M)    | 固定长度 | M    | 0 <= M <= 255   | M个字节           |
| VARCHAR(M) | 可变长度 | M    | 0 <= M <= 65535 | (实际长度 + 1) 个字节 |

  情况1：存储很短的信息。比如门牌号码101，201……这样很短的信息应该用char，因为varchar还要占个byte用于存储信息长度，本来打算节约存储的，结果得不偿失。

  情况2：固定长度的。比如使用uuid作为主键，那用char应该更合适。因为他固定长度，varchar动态根据长度的特性就消失了，而且还要占个长度信息。

  情况3：十分频繁改变的column。因为varchar每次存储都要有额外的计算，得到长度等工作，如果一个非常频繁改变的，那就要有很多的精力用于计算，而这些对于char来说是不需要的。

  情况4：具体存储引擎中的情况：

* `MyISAM` 数据存储引擎和数据列：MyISAM数据表，最好使用固定长度(CHAR)的数据列代替可变长度(VARCHAR)的数据列。这样使得整个表静态化，从而使 数据检索更快 ，用空间换时间。
* `MEMORY `存储引擎和数据列：MEMORY数据表目前都使用固定长度的数据行存储，因此无论使用CHAR或VARCHAR列都没有关系，两者都是作为CHAR类型处理的。
* `InnoDB `存储引擎，建议使用VARCHAR类型。因为对于InnoDB数据表，内部的行存储格式并没有区分固定长度和可变长度列（所有数据行都使用指向数据列值的头指针），而且主要影响性能的因素是数据行使用的存储总量，由于char平均占用的空间多于varchar，所以除了简短并且固定长度的，其他考虑varchar。这样节省空间，对磁盘I/O和数据存储总量比较好。

#####  TEXT类型

  在MySQL中，TEXT用来保存文本类型的字符串，总共包含4种类型，分别为TINYTEXT、TEXT、MEDIUMTEXT 和 LONGTEXT 类型。

  在向TEXT类型的字段保存和查询数据时，系统自动按照实际长度存储，不需要预先定义长度。这一点和VARCHAR类型相同。

  每种TEXT类型保存的数据长度和所占用的存储空间不同，如下：

| 文本字符串类型    | 特点        | 长度   | 长度范围                        | 占用的存储空间   |
| ---------- | --------- | ---- | --------------------------- | --------- |
| TINYTEXT   | 小文本、可变长度  | L    | 0 <= L <= 255               | L + 2 个字节 |
| TEXT       | 文本、可变长度   | L    | 0 <= L <= 65535             | L + 2 个字节 |
| MEDIUMTEXT | 中等文本、可变长度 | L    | 0 <= L <= 16777215          | L + 3 个字节 |
| LONGTEXT   | 大文本、可变长度  | L    | 0 <= L<= 4294967295（相当于4GB） | L + 4 个字节 |

  由于实际存储的长度不确定，MySQL 不允许 TEXT 类型的字段做主键。遇到这种情况，你只能采用CHAR(M)，或者 VARCHAR(M)。

  如何使用：

```mysql
CREATE TABLE test_text(
  tx TEXT
);
```

  插入数据：

```mysql
INSERT INTO test_text
VALUES('test ');
```

  查找数据：

```mysql
# 6
SELECT CHAR_LENGTH(tx)
FROM test_text; 
```

  在保存和查询数据时，并没有删除TEXT类型的数据尾部的空格。

**开发中经验：**
  TEXT文本类型，可以存比较大的文本段，搜索速度稍慢，因此如果不是特别大的内容，建议使用CHAR，VARCHAR来代替。还有TEXT类型不用加默认值，加了也没用。而且text和blob类型的数据删除后容易导致“空洞”，使得文件碎片比较多，所以频繁使用的表不建议包含TEXT类型字段，建议单独分出去，单独用一个表。

#### ENUM类型

  ENUM类型也叫作枚举类型，ENUM类型的取值范围需要在定义字段时进行指定。设置字段值时，**ENUM类型只允许从成员中选取单个值，不能一次选取多个值**。
  其所需要的存储空间由定义ENUM类型时指定的成员个数决定。

| 文本字符串类型 | 长度   | 长度范围            | 占用的存储空间 |
| ------- | ---- | --------------- | ------- |
| ENUM    | L    | 1 <= L <= 65535 | 1或2个字节  |

* 当ENUM类型包含1～255个成员时，需要1个字节的存储空间；
* 当ENUM类型包含256～65535个成员时，需要2个字节的存储空间。
* ENUM类型的成员个数的上限为65535个。

  如何使用：

```mysql
CREATE TABLE test_enum(
  season ENUM('春','夏','秋','冬','unknow')
);
```

  插入数据：

```mysql
INSERT INTO test_enum
VALUES('春'),('秋');

# 可以忽略大小写
INSERT INTO test_enum
VALUES('UNKNOW');

# 允许按照角标的方式获取指定索引位置的枚举值
# 1 就是 春，3 就是秋
INSERT INTO test_enum
VALUES('1'),(3);

# 当ENUM类型的字段没有声明为NOT NULL时，插入NULL也是有效的
INSERT INTO test_enum
VALUES(NULL);
```

####  SET类型

  SET表示一个字符串对象，可以包含0个或多个成员，但成员个数的上限为 64 。设置字段值时，**可以选取取值范围内的 0 个或多个值**。

  当SET类型包含的成员个数不同时，其所占用的存储空间也是不同的，具体如下：

| 成员个数范围（L表示实际成员个数） | 占用的存储空间 |
| ----------------- | ------- |
| 1 <= L <= 8       | 1个字节    |
| 9 <= L <= 16      | 2个字节    |
| 17 <= L <= 24     | 3个字节    |
| 25 <= L <= 32     | 4个字节    |
| 33 <= L <= 64     | 8个字节    |

  SET类型在存储数据时成员个数越多，其占用的存储空间越大。注意：SET类型在选取成员时，可以一次选择多个成员，这一点与ENUM类型不同。

  如何使用：

```mysql
CREATE TABLE test_set(
	s SET('A', 'B', 'C')
)
```

  插入数据：

```mysql
INSERT INTO test_set (s) VALUES ('A'), ('A,B');

#插入重复的SET类型成员时，MySQL会自动删除重复的成员
INSERT INTO test_set (s) VALUES ('A,B,C,A');

#向SET类型的字段插入SET成员中不存在的值时，MySQL会抛出错误。
INSERT INTO test_set (s) VALUES ('A,B,C,D');
```

#### 二进制字符串类型

  MySQL中的二进制字符串类型主要存储一些二进制数据，比如可以存储图片、音频和视频等二进制数据。

  MySQL中支持的二进制字符串类型主要包括BINARY、VARBINARY、TINYBLOB、BLOB、MEDIUMBLOB 和LONGBLOB类型。

**BINARY与VARBINARY类型**

  BINARY和VARBINARY类似于CHAR和VARCHAR，只是它们存储的是二进制字符串。

  BINARY (M)为固定长度的二进制字符串，M表示最多能存储的字节数，取值范围是0~255个字符。**如果未指定(M)，表示只能存储 1个字节** 。例如BINARY (8)，表示最多能存储8个字节，如果字段值不足(M)个字节，将在右边填充'\0'以补齐指定长度。

  VARBINARY (M)为可变长度的二进制字符串，M表示最多能存储的字节数，总字节数不能超过行的字节长度限制65535，另外还要考虑额外字节开销，VARBINARY类型的数据除了存储数据本身外，还需要1或2个字节来存储数据的字节数。VARBINARY类型 必须指定(M) ，否则报错。

| 二进制字符串类型     | 特点   | 值的长度               | 占用空间   |
| ------------ | ---- | ------------------ | ------ |
| BINARY(M)    | 固定长度 | M （0 <= M <= 255）  | M个字节   |
| VARBINARY(M) | 可变长度 | M（0 <= M <= 65535） | M+1个字节 |

**BLOB类型**

  BLOB是一个 二进制大对象 ，可以容纳可变数量的数据。
  MySQL中的BLOB类型包括TINYBLOB、BLOB、MEDIUMBLOB和LONGBLOB 4种类型，它们可容纳值的最大长度不同。可以存储一个二进制的大对象，比如 图片 、 音频 和 视频 等。
  需要注意的是，在实际工作中，往往不会在MySQL数据库中使用BLOB类型存储大对象数据，通常会将图片、音频和视频文件存储到 服务器的磁盘上 ，并将图片、音频和视频的访问路径存储到MySQL中。

| 二进制字符串类型   | 值的长度 | 长度范围                         | 占用空间      |
| ---------- | ---- | ---------------------------- | --------- |
| TINYBLOB   | L    | 0 <= L <= 255                | L + 1 个字节 |
| BLOB       | L    | 0 <= L <= 65535（相当于64KB）     | L + 2 个字节 |
| MEDIUMBLOB | L    | 0 <= L <= 16777215 （相当于16MB） | L + 3 个字节 |
| LONGBLOB   | L    | 0 <= L <= 4294967295（相当于4GB） | L + 4 个字节 |

  如何使用：

```mysql
CREATE TABLE test_blob1(
  id INT,
  img MEDIUMBLOB
)
```

  **TEXT和BLOB的使用注意事项：**

  在使用text和blob字段类型时要注意以下几点，以便更好的发挥数据库的性能。

  ① BLOB和TEXT值也会引起自己的一些问题，特别是执行了大量的删除或更新操作的时候。删除这种值会在数据表中留下很大的" `空洞 `"，以后填入这些"`空洞`"的记录可能长度不同。为了提高性能，建议定期使用 OPTIMIZE TABLE 功能对这类表进行` 碎片整理` 。

  ② 如果需要对大文本字段进行模糊查询，MySQL 提供了 `前缀索引` 。但是仍然要在不必要的时候避免检索大型的BLOB或TEXT值。例如，SELECT * 查询就不是很好的想法，除非你能够确定作为约束条件的WHERE子句只会找到所需要的数据行。否则，你可能毫无目的地在网络上传输大量的值。

  ③ 把BLOB或TEXT列 `分离到单独的表` 中。在某些环境中，如果把这些数据列移动到第二张数据表中，可以让你把原数据表中的数据列转换为固定长度的数据行格式，那么它就是有意义的。这会 `减少主表中的碎片` ，使你得到固定长度数据行的性能优势。它还使你在主数据表上运行 SELECT * 查询的时候不会通过网络传输大量的BLOB或TEXT值。

#### JSON 类型

  JSON（JavaScript Object Notation）是一种轻量级的 `数据交换格式` 。简洁和清晰的层次结构使得 JSON 成为理想的数据交换语言。它易于人阅读和编写，同时也易于机器解析和生成，并有效地提升网络传输效率。**JSON 可以将 JavaScript 对象中表示的一组数据转换为字符串，然后就可以在网络或者程序之间轻松地传递这个字符串，并在需要的时候将它还原为各编程语言所支持的数据格式。**

  在MySQL 5.7中，就已经支持JSON数据类型。在MySQL 8.x版本中，JSON类型提供了可以进行自动验证的JSON文档和优化的存储结构，使得在MySQL中存储和读取JSON类型的数据更加方便和高效。 

  创建数据表，表中包含一个JSON类型的字段 js 。

```mysql
CREATE TABLE test_json(
  js json
);
```

  插入数据：

```mysql
INSERT INTO test_json (js)
VALUES 
('{"name":"tom", "age":18, "address":{"province":"beijing",
"city":"beijing"}}');
```

  当需要检索JSON类型的字段中数据的某个具体值时，可以使用“->”和“->>”符号。

```mysql
# tom
SELECT js -> '$.name' AS NAME FROM test_json;
```

  通过“->”和“->>”符号，从JSON字段中正确查询出了指定的JSON数据的值。

#### 空间类型

  MySQL 空间类型扩展支持地理特征的生成、存储和分析。这里的地理特征表示世界上具有位置的任何东西，可以是一个实体，例如一座山；可以是空间，例如一座办公楼；也可以是一个可定义的位置，例如一个十字路口等等。MySQL中使用 Geometry（几何） 来表示所有地理特征。Geometry指一个点或点的集合，代表世界上任何具有位置的事物。

  MySQL的空间数据类型（Spatial Data Type）对应于OpenGIS类，包括单值类型：GEOMETRY、POINT、LINESTRING、POLYGON以及集合类型：MULTIPOINT、MULTILINESTRING、MULTIPOLYGON、GEOMETRYCOLLECTION 。

* Geometry是所有空间集合类型的基类，其他类型如POINT、LINESTRING、POLYGON都是Geometry的子类。
  * Point，顾名思义就是点，有一个坐标值。例如POINT(121.213342 31.234532)，POINT(30 10)，坐标值支持DECIMAL类型，经度（longitude）在前，维度（latitude）在后，用空格分隔。
  * LineString，线，由一系列点连接而成。如果线从头至尾没有交叉，那就是简单的
    （simple）；如果起点和终点重叠，那就是封闭的（closed）。例如LINESTRING(30 10,10 30,40 40)，点与点之间用逗号分隔，一个点中的经纬度用空格分隔，与POINT格式一致。
  * Polygon，多边形。可以是一个实心平面形，即没有内部边界，也可以有空洞，类似纽扣。最简单的就是只有一个外边界的情况，例如POLYGON((0 0,10 0,10 10, 0 10))。



* MultiPoint、MultiLineString、MultiPolygon、GeometryCollection 这4种类型都是集合类，是多个Point、LineString或Polygon组合而成。



#### 小结及选择建议

  在定义数据类型时，如果确定是 `整数` ，就用 `INT` ； 如果是` 小数` ，一定用定点数类型`DECIMAL(M,D)` ； 如果是`日期与时间`，就用 `DATETIME` 。

  这样做的好处是，首先确保你的系统不会因为数据类型定义出错。不过，凡事都是有两面的，可靠性好，并不意味着高效。比如，`TEXT` 虽然使用方便，但是效率不如 `CHAR(M)` 和 `VARCHAR(M`)。

  关于字符串的选择，建议参考如下阿里巴巴的《Java开发手册》规范：
  **阿里巴巴《Java开发手册》之MySQL数据库：**

* 任何字段如果为非负数，必须是 UNSIGNED
* 【 强制 】小数类型为 DECIMAL，禁止使用 FLOAT 和 DOUBLE。
  * 说明：在存储的时候，FLOAT 和 DOUBLE 都存在精度损失的问题，很可能在比较值的时候，得到不正确的结果。如果存储的数据范围超过 DECIMAL 的范围，建议将数据拆成整数和小数并分开存储。
* 【 强制 】如果存储的字符串长度几乎相等，使用 CHAR 定长字符串类型。
* 【 强制 】VARCHAR 是可变长字符串，不预先分配存储空间，长度不要超过 5000。如果存储长度大于此值，定义字段类型为 TEXT，独立出来一张表，用主键来对应，避免影响其它字段索引效率。



### 约束

#### 约束(constraint)概述

##### 为什么需要约束

  数据完整性（Data Integrity）是指数据的精确性（Accuracy）和可靠性（Reliability）。它是防止数据库中存在不符合语义规定的数据和防止因错误信息的输入输出造成无效操作或错误信息而提出的。

  为了保证数据的完整性，SQL规范以约束的方式对**表数据进行额外的条件限制**。从以下四个方面考虑：

* `实体完整性（Entity Integrity）` ：例如，同一个表中，不能存在两条完全相同无法区分的记录
* `域完整性（Domain Integrity）` ：例如：年龄范围0-120，性别范围“男/女”
* `引用完整性（Referential Integrity）` ：例如：员工所在部门，在部门表中要能找到这个部门
* `用户自定义完整性（User-defined Integrity）` ：例如：用户名唯一、密码不能为空等，本部门经理的工资不得高于本部门职工的平均工资的5倍。

##### 什么是约束

  约束是表级的强制规定。
  可以在**创建表时规定约束（通过 CREATE TABLE 语句）**，或者在表创建之后通过 **ALTER TABLE 语句规定约束**。

##### 约束的分类

* **根据约束数据列的限制**，约束可分为：
  * **单列约束**：每个约束只约束一列
  * **多列约束**：每个约束可约束多列数据
* **根据约束的作用范围**，约束可分为：
  * **列级约束**：只能作用在一个列上，跟在列的定义后面
  * **表级约束**：可以作用在多个列上，不与列一起，而是单独定义

|      | 位置     | 支持的约束类型       | 是否可以起约束名   |
| ---- | ------ | ------------- | ---------- |
| 列级约束 | 列的后面   | 语法都支持，但外键没有效果 | 不可以        |
| 表级约束 | 所有列的下面 | 默认和非空不支持，其他支持 | 可以（主键没有效果） |

* 根据约束起的作用，约束可分为：
  * NOT NULL 非空约束，规定某个字段不能为空
  * UNIQUE 唯一约束，规定某个字段在整个表中是唯一的
  * PRIMARY KEY 主键(非空且唯一)约束
  * FOREIGN KEY 外键约束
  * CHECK 检查约束
  * DEFAULT 默认值约束

> > 注意： MySQL不支持check约束，但可以使用check约束，而没有任何效果

  查看某个表已有的约束

```mysql
#information_schema数据库名（系统库）
#table_constraints表名称（专门存储各个表的约束）
SELECT * FROM information_schema.table_constraints
WHERE table_name = '表名称';
```

#### 非空约束

##### 作用

  限定某个字段/某列的值不允许为空（不能为 null）。

##### 关键词

  NOT NULL

##### 特点

* 默认，所有的类型的值都可以是NULL，包括INT、FLOAT等数据类型
* 非空约束只能出现在表对象的列上，只能某个列单独限定非空，不能组合非空
* 一个表可以有很多列都分别限定了非空
* 空字符串''不等于NULL，0也不等于NULL

##### 添加非空约束

###### 创建表时

  语法：

```mysql
CREATE TABLE 表名称(
  字段名 数据类型,
  字段名 数据类型 NOT NULL,
  字段名 数据类型 NOT NULL
)
```

  举例：

```mysql
CREATE TABLE emp(
  id INT(10) NOT NULL,
  NAME VARCHAR(20) NOT NULL,
  sex CHAR NOT NULL,
  salary DECIMAL(10, 2) NULL
);
```

  插入数据：

```mysql
INSERT INTO emp
VALUES(1, 'Tom', '男', 3400);
```

  不能包含有null的数据。插入数据时，必须保证没有隐式null的插入，修改数据时，也不能修改NOT NULL的字段数据为null。

```mysql
# Error, 插入数据时, sex字段为null
INSERT INTO emp(id, name, salary)
VALUES(2, 'Jerry', 5000);
```

###### 修改表

```mysql
alter table 表名称 modify 字段名 数据类型 not null;
```

  举例：

```mysql
ALTER TABLE emp
MODIFY salary DECIMAL(10, 2) NOT NULL;
```

  如果修改的字段数据中存在 null 值，那么修改字段为 NOT NULL 将会失败。

##### 删除非空约束

  语法：

```mysql
alter table 表名称 modify 字段名 数据类型 NULL;#去掉not null，相当于修改某个非注解字段，该字段允许为空

或

alter table 表名称 modify 字段名 数据类型;#去掉not null，相当于修改某个非注解字段，该字段允许为空
```

  举例：

```mysql
# 方式一
ALTER TABLE emp
MODIFY salary DECIMAL(10, 2) NULL;

# 方式二
ALTER TABLE emp
MODIFY salary DECIMAL(10, 2);
```

#### 唯一性约束

##### 作用

  用来限制某个字段/某列的值不能重复，但是允许出现多个null值。

##### 关键字

  UNIQUE

##### 特点

* 同一个表可以有多个唯一约束。
* 唯一约束可以是某一个列的值唯一，也可以多个列组合的值唯一。
* 唯一性约束允许列值为空。
* 在创建唯一约束的时候，如果不给唯一约束命名，就默认和列名相同。
* MySQL会给唯一约束的列上默认创建一个唯一索引。

##### 添加唯一约束

###### 创建表

  语法：

```mysql
# 单列约束
create table 表名称(
  字段名 数据类型,
  字段名 数据类型 unique,
  字段名 数据类型 unique key,
  字段名 数据类型
);
# 表级约束
create table 表名称(
  字段名 数据类型,
  字段名 数据类型,
  字段名 数据类型,
  [constraint 约束名] unique key(字段名)
);
```

  举例：

```mysql
# 单列约束 UNIQUE 和 UNIQUE KEY 一样， KEY 可以省略不写
CREATE TABLE emp(
	id INT UNIQUE,
  	# id INT UNIQUE KEY,
	last_name VARCHAR(15),
	email VARCHAR(25),
	salary DECIMAL(10,2)
)

# 表级约束: uk_emp2相当于约束名
CREATE TABLE emp2(
	id INT,
	last_name VARCHAR(15),
	email VARCHAR(25),
	salary DECIMAL(10,2),
  	CONSTRAINT uk_emp2 UNIQUE(id)
)

# 表级约束: 没有约束名，默认是列名
CREATE TABLE emp3(
	id INT,
	last_name VARCHAR(15),
	email VARCHAR(25),
	salary DECIMAL(10,2),
  	UNIQUE(email)
)

# 查看约束信息
SELECT * FROM information_schema.table_constraints
WHERE table_name = 'emp';
```

  插入数据：

```mysql
INSERT INTO emp
VALUES(1, 'tom', 'tom@qq.com', 5000)
```

###### 修改表

```mysql
# 字段列表中如果是一个字段，表示该列的值唯一。如果是两个或更多个字段，那么复合唯一，即多个字段的组合是唯一的

# 方式1：
alter table 表名称 add unique key(字段列表);

#方式2：
alter table 表名称 modify 字段名 字段类型 unique;
```

  举例：

```mysql
# 方式一：表级约束 KEY 可以省略
ALTER TABLE emp ADD UNIQUE(email);

# 方式一：表级约束，给表一个约束名 uk_mep
ALTER TABLE emp ADD CONSTRAINT uk_mep UNIQUE(email);

# 方式二：单列约束
ALTER TABLE emp MODIFY salary DECIMAL(10, 2) UNIQUE;
```

  修改字段的约束为`UNIQUE`时，字段里面的数据不能有重复数据，不然修改失败。

##### 关于复合唯一约束

  语法：

```mysql
create table 表名称(
  字段名 数据类型,
  字段名 数据类型,
  字段名 数据类型,
  #字段列表中写的是多个字段名，多个字段名用逗号分隔，表示那么是复合唯一，即多个字段的组合是唯一的
  [constraint 约束名] unique key(字段列表)
);
```

 举例：

```mysql
# KEY 可以省略
CREATE TABLE users(
	id INT,
  	`name` VARCHAR(15),
  	`password` VARCHAR(25),
  	CONSTRAINT uk_name_pwd UNIQUE(name, password)
)
```

  插入数据：

```mysql
# 只要 name 和 password 有一个不同， 就可以成功插入数据
INSERT INTO users
VALUES
(1,'tom', '123456'),
(2, 'jerry', '123456'),
(3, 'tom', '0123456')
```

##### 删除唯一约束

* 添加唯一性约束的列上也会自动创建唯一索引。
* 删除唯一约束只能通过删除唯一索引的方式删除。
* 删除时需要指定唯一索引名，唯一索引名就和唯一约束名一样。
* 如果创建唯一约束时未指定名称，如果是单列，就默认和列名相同；如果是组合列，那么默认和()中排在第一个的列名相同。也可以自定义唯一性约束名。

```mysql
# 删除 emp 表中 id 的唯一约束
ALTER TABLE emp
DROP INDEX id;
```

  查看是否成功：

```mysql
# 在 KEY 那一列中，id那一行中，只要是没有 NUI 就表示删除成功
DESC emp;
```

> > 注意：可以通过 show index from 表名称; 查看表的索引

#### PRIMARY KEY 约束

##### 作用

  用来唯一标识表中的一行记录。

##### 关键字

  PRIMARY KEY

##### 特点

* 主键约束相当于**唯一约束+非空约束的组合**，主键约束列不允许重复，也不允许出现空值。
* 一个表最多只能有一个主键约束，建立主键约束可以在列级别创建，也可以在表级别上创建。
* 主键约束对应着表中的一列或者多列（复合主键）
* 如果是多列组合的复合主键约束，那么这些列都不允许为空值，并且组合的值不允许重复。
* **MySQL的主键名总是PRIMARY**，就算自己命名了主键约束名也没用。
* 当创建主键约束时，系统默认会在所在的列或列组合上建立对应的**主键索引**（能够根据主键查询的，就根据主键查询，效率更高）。如果删除主键约束了，主键约束对应的索引就自动删除了。
* 需要注意的一点是，不要修改主键字段的值。因为主键是数据记录的唯一标识，如果修改了主键的值，就有可能会破坏数据的完整性。

##### 添加主键约束

###### 创建表

  语法：

```mysql
create table 表名称(
  字段名 数据类型 primary key, #列级模式
  字段名 数据类型,
  字段名 数据类型
);
create table 表名称(
  字段名 数据类型,
  字段名 数据类型,
  字段名 数据类型,
  [constraint 约束名] primary key(字段名) #表级模式
);
```

  示例：

```mysql
# 一个表中，最多只能有一个主键约束
# 列级约束
CREATE TABLE test(
 	id INT PRIMARY KEY,
  	last_name VARCHAR(15),
  	salary DECIMAL(10, 2)
)

# 表级约束
# MySQL的主键名总是PRIMARY，就算自己命名了主键约束名也没用
CREATE TABLE test(
 	id INT,
  	last_name VARCHAR(15),
  	salary DECIMAL(10, 2),
  	CONSTRAINT pk_id PRIMARY KEY(id)
)
```

  插入数据：

```mysql
INSERT INTO test VALUE(1, 'Tom', 5000);
```

###### 修改表

  语法：

```mysql
# 字段列表可以是一个字段，也可以是多个字段，如果是多个字段的话，是复合主键
ALTER TABLE 表名称 ADD PRIMARY KEY(字段列表);
```

  示例：

```mysql
ALTER TABLE test2 ADD PRIMARY KEY(id)
```

  添加主键约束的表不能有主键约束。

##### 关于复合主键

  语法：

```mysql
create table 表名称(
    字段名 数据类型,
    字段名 数据类型,
    字段名 数据类型,
    primary key(字段名1,字段名2) #表示字段1和字段2的组合是唯一的，也可以有更多个字段
);
```

  示例：

```mysql
# 创建符合约束
CREATE TABLE users(
	id INT,
  	name VARCHAR(15),
  	password VARCHAR(25),
  	PRIMARY KEY(name, password)
)

# 插入数据
# 只要 name 和 password 有一个不同， 就可以成功插入数据，但是不能有null
INSERT INTO users
VALUES
(1,'tom', '123456'),
(2, 'jerry', '123456'),
(3, 'tom', '0123456')
```

##### 删除主键约束

  语法：

```mysql
alter table 表名称 drop primary key;
```

  示例：

```mysql
ALTER TABLE test DROP PRIMARY KEY;
```

> > 说明：删除主键约束，不需要指定主键名，因为一个表只有一个主键，删除主键约束后，非空还存在。

#### 自增列：AUTO_INCREMENT

##### 作用

  某个字段的值自增

##### 关键字

  AUTO_INCREMENT

##### 特点和要求

（1）**一个表最多只能有一个自增长列**
（2）当需要产生唯一标识符或顺序值时，可设置自增长
（3）**自增长列约束的列必须是键列**（主键列，唯一键列）
（4）自增约束的列的数据类型必须是**整数类型**
（5）如果自增列指定了 0 和 null，会在当前最大值的基础上自增；如果自增列手动指定了具体值，直接赋值为具体值。

##### 如何指定自增约束

###### 创建表

  语法：

```mysql
create table 表名称(
   字段名 数据类型 primary key auto_increment,
);

create table 表名称(
   字段名 数据类型 unique key auto_increment,
);
```

  示例：

```mysql
# 添加 AUTO_INCREMENT 约束的字段必须是 整型 类型的数据，且含有 UNIQUE KEY 和 PRIMARY KRY 约束
CREATE TABLE emp(
	id INT UNIQUE KEY AUTO_INCREMENT,
	last_name VARCHAR(15),
	email VARCHAR(25),
	salary DECIMAL(10,2)
)
```

  插入数据：

```mysql
# 插入数据时，可以不用添加 AUTO_INCREMENT 列的数据, MySQL会自动添加
# 此时表中 'tom' id 为 1, 'Jerry' id 为 2.
INSERT TABLE emp
VALUES
('tom', 'tom@qq.com', 2000),
('Jerry', 'jerry@qq.com', 2000)

# 当给 AUTO_INCREMENT 列手动添加 0 或 null 值时，MySQL会自动修改该值，找到表中 AUTO_INCREMENT 列最大值，然后 + 1
# 此时表中 '张三' id 为 3, '李四' id 为 4.
INSERT TABLE emp
VALUES
(0, '张三', 'zhangsan@qq.com', 2000),
(null, '李四', 'lisi@qq.com', 2000);

# 当给 AUTO_INCREMENT 列手动添加非0的INT类型的数据时，该值会作为 AUTO_INCREMENT 列的值
# 此时表中 'andy' id 为 10。
INSERT TABLE emp
VALUES
(10, 'andy', 'andy@qq.com', 2000);
```

###### 修改表

  语法：

```mysql
alter table 表名称 modify 字段名 数据类型 auto_increment;
```

  示例：

```mysql
ALTER TABLE test2 MODIFY id INT AUTO_INCREMENT;

或

ALTER TABLE test2 MODIFY id INT [UNIQUE | PRIMARY KEY] AUTO_INCREMENT;
```

  要求test2中的id字段有`UNIQUE KEY`或`PRIMARY KEY`。

##### 如何删除自增约束

```mysql
# 去掉auto_increment相当于删除
alter table 表名称 modify 字段名 数据类型;
```

  示例：

```mysql
ALTER TABLE test MODIFY id INT;
```

##### MySQL 8.0新特性—自增变量的持久化

  在MySQL 8.0之前，自增主键AUTO_INCREMENT的值如果大于max(primary key)+1，在MySQL重启后，会重置AUTO_INCREMENT=max(primary key)+1，这种现象在某些情况下会导致业务主键冲突或者其他难以发现的问题。 下面通过案例来对比不同的版本中自增变量是否持久化。 在MySQL 5.7版本中，测试步骤如下： 创建的数据表中包含自增主键的id字段，语句如下：

```mysql
CREATE TABLE test1(
  id INT PRIMARY KEY AUTO_INCREMENT
);
```

  插入4个空值，执行如下：

```mysql  
INSERT INTO test1
VALUES(0),(0),(0),(0);
```

  查询数据表test1中的数据，结果如下：

```mysql
id: 1, 2, 3, 4
```

  删除id为4的记录，语句如下：

```mysql
DELETE FROM test1 WHERE id = 4;
```

  再次插入一个空值，语句如下：

```mysql
INSERT INTO test1 VALUES(0);
```

  查询数据表test1中的数据，结果如下：

```mysql
id: 1, 2, 3, 5
```

  删除id为5的记录，语句如下：

```mysql
DELETE FROM test1 WHERE id = 4;
```

  重启MySQL5.7服务器之后，在插入一条数据：

```mysql
INSERT INTO test1 VALUES(0);
```

  查询数据表test1中的数据，结果如下：

```mysql
id: 1, 2, 3, 4
```

  从结果可以看出，新插入的0值分配的是4，按照重启前的操作逻辑，此处应该分配6。出现上述结果的主要原因是自增主键没有持久化。 在MySQL 5.7系统中，对于自增主键的分配规则，是由InnoDB数据字典内部一个 计数器 来决定的，而该计数器只在 内存中维护 ，并不会持久化到磁盘中。当数据库重启时，该计数器会被初始化。

  在MySQL 8.0版本中，上述测试步骤最后一步的结果如下：

```mysql
id: 1, 2, 3, 6
```

  从结果可以看出，自增变量已经持久化了。
  MySQL 8.0将自增主键的计数器持久化到 重做日志 中。每次计数器发生改变，都会将其写入重做日志中。如果数据库重启，InnoDB会根据重做日志中的信息来初始化计数器的内存值。

#### FOREIGN 约束

##### 作用

  限定某个表的某个字段的引用完整性。
  比如：员工表的员工所在部门的选择，必须在部门表能找到对应的部分。

##### 关键字

  FOREIGN KEY

##### 主表和从表/父表和子表

  主表（父表）：被引用的表，被参考的表
  从表（子表）：引用别人的表，参考别人的表
  例如：员工表的员工所在部门这个字段的值要参考部门表：部门表是主表，员工表是从表。
  例如：学生表、课程表、选课表：选课表的学生和课程要分别参考学生表和课程表，学生表和课程表是主表，选课表是从表。

#####  特点

（1）**从表的外键列，必须引用/参考主表的主键或唯一约束的列**
为什么？因为被依赖/被参考的值必须是唯一的
（2）在创建外键约束时，如果不给外键约束命名，**默认名不是列名，而是自动产生一个外键名**（例如student_ibfk_1;），也可以指定外键约束名。
（3）**创建(CREATE)表时就指定外键约束的话，先创建主表，再创建从表**
（4）**删表时，先删从表（或先删除外键约束），再删除主表**
（5）当主表的记录被从表参照时，主表的记录将不允许删除，如果要删除数据，需要先删除从表中依赖该记录的数据，然后才可以删除主表的数据
（6）在“从表”中指定外键约束，并且**一个表可以建立多个外键约束**
（7）从表的外键列与主表被参照的列名字可以不相同，但是数据类型必须一样，逻辑意义一致。如果类型不一样，创建子表时，就会出现错误“ERROR 1005 (HY000): Can't create table'database.tablename'(errno: 150)”。
  例如：都是表示部门编号，都是int类型。
（8）**当创建外键约束时，系统默认会在所在的列上建立对应的普通索引**。但是索引名是外键的约束名。（根据外键查询效率很高）
（9）删除外键约束后，必须 手动 删除对应的索引

##### 添加外键约束

###### 创建表

```mysql
# (从表的某个字段)的数据类型必须与主表名(被参考字段)的数据类型一致，逻辑意义也一样
# (从表的某个字段)的字段名可以与主表名(被参考字段)的字段名一样，也可以不一样
-- FOREIGN KEY: 在表级指定子表中的列
-- REFERENCES: 标示在父表中的列

create table 主表名称(
  字段1 数据类型 primary key,
  字段2 数据类型
);

create table 从表名称(
  字段1 数据类型 primary key,
  字段2 数据类型,
  [CONSTRAINT <外键约束名称>] FOREIGN KEY（从表的某个字段) references 主表名(被参考字段)
);
```

  示例：

```mysql
# 主表的外键约束，得有primary key 或 nuique key
create table dept( #主表
  dept_id int primary key, #部门编号
  dept_name varchar(50) #部门名称
);
create table emp(#从表
  eid int primary key, #员工编号
  ename varchar(5), #员工姓名
  deptid int, #员工所在的部门
  #在从表中指定外键约束
  #emp表的deptid和和dept表的did的数据类型一致，意义都是表示部门的编号
  FOREIGN KEY (deptid) REFERENCES dept(dept_id) 
);

说明：
（1）主表dept必须先创建成功，然后才能创建emp表，指定外键成功。
（2）删除表时，先删除从表emp，再删除主表dept
```

  插入数据：

```mysql
# 先插入 主表 的数据
INSERT INTO dept VALUES(1, 'IT');

# 再添加 从表 的数据
INSERT INTO dept VALUES(1, 'tom', 1);
```

  插入数据时，要保证主表有相应的值，要删除数据时，得保证从表的数据先被删除。

###### 修改表

  一般情况下，表与表的关联都是提前设计好了的，因此，会在创建表的时候就把外键约束定义好。不过，如果需要修改表的设计（比如添加新的字段，增加新的关联关系），但没有预先定义外键约束，那么，就要用修改表的方式来补充定义。

```mysql
ALTER TABLE 从表名 ADD [CONSTRAINT 约束名] FOREIGN KEY (从表的字段) REFERENCES 主表名(被引用字段) [on update xx][on delete xx];
```

  示例：

```mysql
create table dept(
  did int primary key, #部门编号
  dname varchar(50) #部门名称
);
create table emp(
  eid int primary key, #员工编号
  ename varchar(5), #员工姓名
  deptid int #员工所在的部门
);

#这两个表创建时，没有指定外键的话，那么创建顺序是随意
alter table emp add foreign key (deptid) references dept(did);
```

 约束关系是针对双方的：

* 添加了外键约束后，主表的修改和删除数据受约束
* 添加了外键约束后，从表的添加和修改数据受约束
* 在从表上建立外键，要求主表必须存在
* 删除主表时，要求从表从表先删除，或将从表中外键引用该主表的关系先删除

##### 约束等级

* `Cascade方式` ：在父表上update/delete记录时，同步update/delete掉子表的匹配记录
* `Set null方式` ：在父表上update/delete记录时，将子表上匹配记录的列设为null，但是要注意子表的外键列不能为not null
* `No action方式` ：如果子表中有匹配的记录，则不允许对父表对应候选键进行update/delete操作
* `Restrict方式` ：同no action， 都是立即检查外键约束
* `Set default方式` （在可视化工具SQLyog中可能显示空白）：父表有变更时，子表将外键列设置成一个默认的值，但Innodb不能识别

  如果没有指定等级，就相当于Restrict方式。

  对于外键约束，最好是采用: `ON UPDATE CASCADE ON DELETE RESTRICT `的方式。

  演示1：on update cascade on delete set null

```mysql
create table dept(
  did int primary key, #部门编号
  dname varchar(50) #部门名称
);

create table emp(
  eid int primary key, #员工编号
  ename varchar(5), #员工姓名
  deptid int, #员工所在的部门
  foreign key (deptid) references dept(did) on update cascade on delete set null
  #把修改操作设置为级联修改等级，把删除操作设置为set null等级
);
```

  演示2：on update set null on delete cascade

```mysql
create table dept(
  did int primary key, #部门编号
  dname varchar(50) #部门名称
);
create table emp(
  eid int primary key, #员工编号
  ename varchar(5), #员工姓名
  deptid int, #员工所在的部门
  foreign key (deptid) references dept(did) on update set null on delete cascade
  #把修改操作设置为set null等级，把删除操作设置为级联删除等级
);
```

##### 删除外键约束

  (1) 第一步先查看约束名和删除外键约束

```mysql
SELECT * FROM information_schema.table_constraints WHERE table_name = '表名称';

ALTER TABLE 从表名 DROP FOREIGN KEY 外键约束名;
```

  (2) 第二步查看索引名和删除索引。（注意，只能手动删除）

```mysql
# 查看某个表的索引名
SHOW INDEX FROM 表名称;

ALTER TABLE 从表名 DROP INDEX 索引名;
```

##### 开发场景

  **问题1：如果两个表之间有关系（一对一、一对多），比如：员工表和部门表（一对多），它们之间是否一定要建外键约束？**
  答：不是的
**问题2：建和不建外键约束有什么区别？**
  答：建外键约束，你的操作（创建表、删除表、添加、修改、删除）会受到限制，从语法层面受到限制。例如：在员工表中不可能添加一个员工信息，它的部门的值在部门表中找不到。

不建外键约束，你的操作（创建表、删除表、添加、修改、删除）不受限制，要保证数据的 `引用完整性` ，只能依 `靠程序员的自觉` ，或者是 `在应用层限制（Java程序中进行限定）` 。例如：在员工表中，可以添加一个员工的信息，它的部门指定为一个完全不存在的部门。
**问题3：那么建和不建外键约束和查询有没有关系？**  
  答：没有

> >在 MySQL 里，外键约束是有成本的，需要消耗系统资源。对于大并发的 SQL 操作，有可能会不适合。比如大型网站的中央数据库，可能会 **因为外键约束的系统开销而变得非常慢** 。所以， MySQL 允许你不使用系统自带的外键约束，在 **应用层面** 完成检查数据一致性的逻辑。也就是说，即使你不用外键约束，也要想办法通过应用层面的附加逻辑，来实现外键约束的功能，确保数据的一致性。

#####  阿里开发规范

  【 强制 】不得使用外键与级联，一切外键概念必须在应用层解决。
  说明：（概念解释）学生表中的 student_id 是主键，那么成绩表中的 student_id 则为外键。如果  更新学生表中的 student_id，同时触发成绩表中的 student_id 更新，即为级联更新。外键与级联更新适用于 **单机低并发** ，不适合 **分布式 、 高并发集群** ；级联更新是强阻塞，存在数据库 更新风暴 的风险；外键影响数据库的 **插入速度** 。

#### CHECK 约束

##### 作用

  检查某个字段的值是否符号xx要求，一般指的是值的范围

##### 关键字

  CHECK

##### 说明：MySQL 5.7 不支持

  MySQL5.7 可以使用check约束，但check约束对数据验证没有任何作用。添加数据时，没有任何错误或警告
  但是**MySQL 8.0中可以使用check约束了**。

##### 添加 CHECK 约束

###### 创建表

```mysql
create table employee(
    eid int primary key,
    ename varchar(5),
    # 设置 salary 在 3000 到 100000 的范围
    salary DECIMAL(10, 2) CHECK(100000 > salary >= 3000)
);
```

  插入数据：

```mysql
INSERT INTO employees VALUES(1, '张三', 3000);
```

  一些其他的例子：

```mysql
age tinyint check(age >20)
sex char(2) check(sex in(‘男’,’女’))
height CHECK(height>=0 AND height<3)
```

###### 修改表

````mysql
ALTER TABLE 表名 MODIFY 字段名 字段类型 CHECK(条件);
````

  示例：

```mysql
ALTER TABLE emp MODIFY salary DECIMAL(10, 2) CHECK(salary >= 3000)
```

  修改为 `CHECK `约束的字段，要保证修改之前的数据是满足约束条件的。比如上面代码中，如果emp表中有个salary为1000的值，那么CHECK修改不成功。

###### 删除约束

```mysql
# 首先查看表的约束名
SELECT * FROM information_schema.table_constraints WHERE table_name = '表名称';

ALTER TABLE 表名 DROP CHECK 约束名;
```

  示例：

```mysql
SELECT * FROM information_schema.table_constraints WHERE table_name = 'emp';

ALTER TABLE emp DROP CHECK emp_chk_1;
```

#### DEFAULT约束

##### 作用

  给某个字段/某列指定默认值，一旦设置默认值，在插入数据时，如果此字段没有显式赋值，则赋值为默认值。

##### 关键字

  DEFAULT

##### 如何给字段加默认值

###### 创建表

```mysql
# 说明：默认值约束一般不在唯一键和主键列上加
create table 表名称(
  字段名 数据类型 default 默认值 ,
  字段名 数据类型 not null default 默认值,
);
```

  举例：

```mysql
CREATE TABLE emp(
	id INT primary key auto_increment,
 	salary DECIMAL(10, 2) DEFAULT 3000
)
```

  插入数据：

```mysql
INSERT INTO emp
VALUES
(null,10000),
()
```

###### 修改表

```mysql
alter table 表名称 modify 字段名 数据类型 default 默认值;
#如果这个字段原来有非空约束，如果想保留非空约束，那么在加默认值约束时，还得保留非空约束，否则非空约束就被删除了

#同理，在给某个字段加非空约束也一样，如果这个字段原来有默认值约束，你想保留，也要在modify语句中保留默认值约束，否则就删除了
alter table 表名称 modify 字段名 数据类型 default 默认值 not null;
```

##### 如何删除默认值约束

```mysql
alter table 表名称 modify 字段名 数据类型 ;#删除默认值约束，也不保留非空约束

alter table 表名称 modify 字段名 数据类型 not null; #删除默认值约束，保留非空约束
```

#### 面试

**面试1、为什么建表时，加 not null default '' 或 default 0**

  答：不想让表中出现null值。
**面试2、为什么不想要 null 的值**
  答:（1）不好比较。null是一种特殊值，比较时只能用专门的is null 和 is not null来比较。碰到运算符，通常返回null。
（2）效率不高。影响提高索引效果。因此，我们往往在建表时 not null default '' 或 default 0
**面试3、带AUTO_INCREMENT约束的字段值是从1开始的吗？** 

  在MySQL中，默认AUTO_INCREMENT的初始值是1，每新增一条记录，字段值自动加1。设置自增属性（AUTO_INCREMENT）的时候，还可以指定第一条插入记录的自增字段的值，这样新插入的记录的自增字段值从初始值开始递增，如在表中插入第一条记录，同时指定id值为5，则以后插入的记录的id值就会从6开始往上增加。添加主键约束时，往往需要设置字段自动增加属性。
**面试4、并不是每个表都可以任意选择存储引擎？ 外键约束（FOREIGN KEY）不能跨引擎使用。**
  MySQL支持多种存储引擎，每一个表都可以指定一个不同的存储引擎，需要注意的是：外键约束是用来保证数据的参照完整性的，如果表之间需要关联外键，却指定了不同的存储引擎，那么这些表之间是不能创建外键约束的。所以说，存储引擎的选择也不完全是随意的。



### 视图

#### 常见的数据库对象

| 对象              | 描述                                       |
| --------------- | ---------------------------------------- |
| 表(TABLE)        | 表是存储数据的逻辑单元，以行和列的形式存在，列就是字段，行就是记录        |
| 数据字典            | 就是系统表，存放数据库相关信息的表。系统表的数据通常由数据库系统维护，程序员通常不应该修改，只可查看 |
| 约束(CONSTRAINT)  | 执行数据校验的规则，用于保证数据完整性的规则                   |
| 视图(VIEW)        | 一个或者多个数据表里的数据的逻辑显示，视图并不存储数据              |
| 索引(INDEX)       | 用于提高查询性能，相当于书的目录                         |
| 存储过程(PROCEDURE) | 用于完成一次完整的业务处理，没有返回值，但可通过传出参数将多个值传给调用环境   |
| 触发器(TRIGGER)    | 相当于一个事件监听器，当数据库发生特定事件后，触发器被触发，完成相应的处理    |

#### 视图概述

##### 为什么使用视图？

  视图一方面可以帮我们使用表的一部分而不是所有的表，另一方面也可以针对不同的用户制定不同的查询视图。比如，针对一个公司的销售人员，我们只想给他看部分数据，而某些特殊的数据，比如采购的价格，则不会提供给他。再比如，人员薪酬是个敏感的字段，那么只给某个级别以上的人员开放，其他人的查询视图中则不提供这个字段。
  刚才讲的只是视图的一个使用场景，实际上视图还有很多作用。最后，我们总结视图的优点。

##### 视图的理解

* 视图是一种 `虚拟表 `，本身是 `不具有数据` 的，占用很少的内存空间，它是 SQL 中的一个重要概念。
* **视图建立在已有表的基础上**, 视图赖以建立的这些表称为**基表**。
* 视图的创建和删除只影响视图本身，不影响对应的基表。但是当对视图中的数据进行增加、删除和修改操作时，数据表中的数据会相应地发生变化，反之亦然。
* 向视图提供数据内容的语句为 SELECT 语句, 可以将视图理解为**存储起来的 SELECT 语句**
  * 在数据库中，视图不会保存数据，数据真正保存在数据表中。当对视图中的数据进行增加、删除和修改操作时，数据表中的数据会相应地发生变化；反之亦然。
* 视图，是向用户提供基表数据的另一种表现形式。通常情况下，小型项目的数据库可以不使用视图，但是在大型项目中，以及数据表比较复杂的情况下，视图的价值就凸显出来了，它**可以帮助我们把经常查询的结果集放到虚拟表中，提升使用效率**。理解和使用起来都非常方便。

#### 创建视图

  语法：

```mysql
CREATE VIEW 视图名称
AS 查询语句
```

  完整语句：

```mysql
CREATE [OR REPLACE]
[ALGORITHM = {UNDEFINED | MERGE | TEMPTABLE}]
VIEW 视图名称 [(字段列表)]
AS 查询语句
[WITH [CASCADED|LOCAL] CHECK OPTION]
```

##### 创建单表视图

  首先得有相应的表，假设数据库有一个emp表，字段为id、last_name、salary、department_id等。

  创建单表视图：

```mysql
CREATE VIEW vu_emp
AS
SELECT id, last_name, salary
FROM emp
```

  查看视图：

```mysql
SELECT *
FROM vu_emp;
```

  可以使用WHERE进行过滤，还可以起别名，也就是查询语句中出现的字段别名会作为视图的字段。

```mysql
CREATE VIEW vu_emp2
AS
SELECT id lid, last_name lname, salary
FROM emp
WHERE salary >= 3000;
```

  另一种起别名的方式：

```mysql
# 别名为 id, name, monthly_sal
CREATE VIEW vu_emp3(id, name, monthly_sal)
AS
SELECT id, last_name, salary
FROM emp
```

  别名字段个数要与查询字段个数一致。

  说明1：实际上就是我们在 SQL 查询语句的基础上封装了视图 VIEW，这样就会基于 SQL 语句的结果集形成一张虚拟表。
  说明2：在创建视图时，没有在视图名后面指定字段列表，则视图中字段列表默认和SELECT语句中的字段列表一致。如果SELECT语句中给字段取了别名，那么视图中的字段名和别名相同。

##### 创建多表联合视图

  基于多表查询创建视图。

```mysql
CREATE VIEW vu_emp_dep
AS
SELECT e.id, e.department_id, d.department_name
FROM emp e JOIN dep d
ON e.department_id = d.department_id
```

  利用视图对数据进行格式化

  我们经常需要输出某个格式的内容，比如我们想输出员工姓名和对应的部门名，对应格式为emp_name(department_name)，就可以使用视图来完成数据格式化的操作：

```mysql
CREATE VIEW emp_depart
AS
SELECT CONCAT(last_name,'(',department_name,')') AS emp_dept
FROM emp e JOIN dep d
WHERE e.department_id = d.department_id
```

##### 基于视图创建视图

  当我们创建好一张视图之后，还可以在它的基础上继续创建视图。
  举例：联合“emp_dept”视图和“emp_year_salary”视图查询员工姓名、部门名称、年薪信息创建“emp_dept_ysalary”视图。

```mysql
CREATE VIEW vu_emp4
AS
SELECT id, name
FROM vu_emp3
```

#### 查看视图

  语法1：查看数据库的表对象、视图对象

```mysql
SHOW TABLES;
```

  语法2：查看视图的结构

```mysql
DESC(DESCRIBE) 视图名称;
```

  语法3：查看视图的属性信息

```mysql
# 查看视图信息（显示数据表的存储引擎、版本、数据行数和数据大小等）
SHOW TABLE STATUS LIKE '视图名称';
```

  执行结果显示，注释Comment为VIEW，说明该表为视图，其他的信息为NULL，说明这是一个虚表。

  语法4：查看视图的详细定义信息

```mysql
SHOW CREATE VIEW 视图名称;
```

#### 更新视图的数据

##### 一般情况

  MySQL支持使用INSERT、UPDATE和DELETE语句对视图中的数据进行插入、更新和删除操作。当视图中的数据发生变化时，数据表中的数据也会发生变化，反之亦然。

  更新视图数据：

```mysql
UPDATE vu_emp
SET salary = 5000
WHERE id = 1
```

  查看原表数据：

```mysql
SELECT * FROM emp WHERE id = 1;
```

  查看数据后发现 id 为 1 的员工工资改为了 5000。

  反过来修改原表数据也会影响视图的数据。

  删除视图数据：

```mysql
DELETE FROM vu_emp
WHERE id = 1
```

  查看原表数据：

```mysql
SELECT * FROM emp;
```

  找不到该数据。

  反过来删除原表数据也会影响视图的数据。

##### 不可更新的视图

  要使视图可更新，视图中的行和底层基本表中的行之间必须存在 **一对一** 的关系。另外当视图定义出现如下情况时，视图不支持更新操作：

* 在定义视图的时候指定了“ALGORITHM = TEMPTABLE”，视图将不支持INSERT和DELETE操作；
* 视图中不包含基表中所有被定义为非空又未指定默认值的列，视图将不支持INSERT操作；
* 在定义视图的SELECT语句中使用了 **JOIN联合查询** ，视图将不支持INSERT和DELETE操作；
* 在定义视图的SELECT语句后的字段列表中使用了 **数学表达式** 或 **子查询** ，视图将不支持INSERT，也不支持UPDATE使用了数学表达式、子查询的字段值；
* 在定义视图的SELECT语句后的字段列表中使用 **DISTINCT 、 聚合函数 、 GROUP BY 、 HAVING 、UNION** 等，视图将不支持INSERT、UPDATE、DELETE；
* 在定义视图的SELECT语句中包含了子查询，而子查询中引用了FROM后面的表，视图将不支持INSERT、UPDATE、DELETE；
* 视图定义基于一个 **不可更新视图** ；
* 常量视图。

  在定义视图的SELECT语句中使用了JOIN联合查询，视图将不支持更新操作。

> > 虽然可以更新视图数据，但总的来说，视图作为 `虚拟表` ，主要用于 `方便查询` ，不建议更新视图的数据。**对视图数据的更改，都是通过对实际数据表里数据的操作来完成的。**

##### 修改、删除视图

##### 修改视图

  方式1：使用CREATE **OR REPLACE** VIEW 子句修改视图

```mysql
CREATE OR REPLACE VIEW vu_emp
AS
SELECT id, last_name, salary, dep_id, email
FROM emp
```

  会替换原来的视图

  方式2：ALTER VIEW

````mysql
ALTER VIEW vu_emp
AS
SELECT id, last_name, salary, dep_id, email
FROM emp
````

##### 删除视图

  删除视图只是删除视图的定义，并不会删除基表的数据。

  语法：

```mysql
DROP VIEW IF EXISTS 视图名称
```

  删除多个视图：

```mysql
DROP VIEW IF EXISTS 视图名称1,视图名称2,视图名称3,...;
```

  举例：

```mysql
DROP VIEW IF EXISTS vu_emp;
```

  说明：基于视图a、b创建了新的视图c，如果将视图a或者视图b删除，会导致视图c的查询失败。这样的视图c需要手动删除或修改，否则影响使用。

#### 总结

##### 视图优点

**1. 操作简单**
  将经常使用的查询操作定义为视图，可以使开发人员不需要关心视图对应的数据表的结构、表与表之间的关联关系，也不需要关心数据表之间的业务逻辑和查询条件，而只需要简单地操作视图即可，极大简化了开发人员对数据库的操作。

**2. 减少数据冗余**
  视图跟实际数据表不一样，它存储的是查询语句。所以，在使用的时候，我们要通过定义视图的查询语句来获取结果集。而视图本身不存储数据，不占用数据存储的资源，减少了数据冗余。

**3. 数据安全**
  MySQL将用户对数据的 访问限制 在某些数据的结果集上，而这些数据的结果集可以使用视图来实现。用户不必直接查询或操作数据表。这也可以理解为视图具有 隔离性 。视图相当于在用户和实际的数据表之间加了一层虚拟表。

  同时，MySQL可以根据权限将用户对数据的访问限制在某些视图上，用户不需要查询数据表，可以直接通过视图获取数据表中的信息。这在一定程度上保障了数据表中数据的安全性。

**4.适应灵活多变的需求** 

  当业务系统的需求发生变化后，如果需要改动数据表的结构，则工作量相对较大，可以使用视图来减少改动的工作量。这种方式在实际工作中使用得比较多。

**5. 能够分解复杂的查询逻辑** 

  数据库中如果存在复杂的查询逻辑，则可以将问题进行分解，创建多个视图获取数据，再将创建的多个视图结合起来，完成复杂的查询逻辑。

##### 视图不足

  如果我们在实际数据表的基础上创建了视图，那么，如果实际数据表的结构变更了，我们就需要及时对相关的视图进行相应的维护。特别是嵌套的视图（就是在视图的基础上创建视图），维护会变得比较复杂， 可读性不好 ，容易变成系统的潜在隐患。因为创建视图的 SQL 查询可能会对字段重命名，也可能包含复杂的逻辑，这些都会增加维护的成本。
  实际项目中，如果视图过多，会导致数据库维护成本的问题。
  所以，在创建视图的时候，你要结合实际项目需求，综合考虑视图的优点和不足，这样才能正使用视图，使系统整体达到最优。



### 存储过程与函数

  MySQL从5.0版本开始支持存储过程和函数。存储过程和函数能够将复杂的SQL逻辑封装在一起，应用程序无须关注存储过程和函数内部复杂的SQL逻辑，而只需要简单地调用存储过程和函数即可。

#### 存储过程概述

##### 理解

  **含义：**存储过程的英文是 `Stored Procedure` 。它的思想很简单，就是一组经过 **预先编译** 的 SQL 语句的封装。
  **执行过程：**存储过程预先存储在 MySQL 服务器上，需要执行的时候，客户端只需要向服务器端发出调用存储过程的命令，服务器端就可以把预先存储好的这一系列 SQL 语句全部执行。

  **和视图、函数的对比：**
  它和视图有着同样的优点，清晰、安全，还可以减少网络传输量。不过它和视图不同，视图是 `虚拟表` ，通常不对底层数据表直接操作，而存储过程是程序化的 SQL，可以 `直接操作底层数据表 `，相比于面向集合的操作方式，能够实现一些更复杂的数据处理。
一旦存储过程被创建出来，使用它就像使用函数一样简单，我们直接通过调用存储过程名即可。相较于函数，存储过程是 没有返回值 的。

##### 分类

  存储过程的参数类型可以是IN、OUT和INOUT。根据这点分类如下：
   1、没有参数（无参数无返回）

   2、仅仅带 IN 类型（有参数无返回） 

   3、仅仅带 OUT 类型（无参数有返回） 

   4、既带 IN 又带 OUT（有参数有返回） 

   5、带 INOUT（有参数有返回）
  注意：IN、OUT、INOUT 都可以在一个存储过程中带多个。

#### 创建存储过程

##### 语法分析

  语法：

```mysql
CREATE PROCEDURE 存储过程名(IN|OUT|INOUT 参数名 参数类型,...)
[characteristics ...]
BEGIN
存储过程体
END
```

  1、参数前面的符号的意思

* `IN` ：当前参数为输入参数，也就是表示入参；

  存储过程只是读取这个参数的值。如果没有定义参数种类， 默认就是 IN ，表示输入参；

* `OUT` ：当前参数为输出参数，也就是表示出参；

  执行完成之后，调用这个存储过程的客户端或者应用程序就可以读取这个参数返回的值了。

* `INOUT` ：当前参数既可以为输入参数，也可以为输出参数。

  2、形参类型可以是 MySQL数据库中的任意类型。

  3、 `characteristics` 表示创建存储过程时指定的对存储过程的约束条件，其取值信息如下：

* `LANGUAGE SQL` ：说明存储过程执行体是由SQL语句组成的，当前系统支持的语言为SQL。
* `[NOT] DETERMINISTIC` ：指明存储过程执行的结果是否确定。DETERMINISTIC表示结果是确定的。每次执行存储过程时，相同的输入会得到相同的输出。NOT DETERMINISTIC表示结果是不确定的，相同的输入可能得到不同的输出。如果没有指定任意一个值，默认为NOT DETERMINISTIC。
* `{ CONTAINS SQL | NO SQL | READS SQL DATA | MODIFIES SQL DATA } `：指明子程序使用SQL语句的限制。
  * `CONTAINS SQL`表示当前存储过程的子程序包含SQL语句，但是并不包含读写数据的SQL语句；
  * `NO SQL`表示当前存储过程的子程序中不包含任何SQL语句；
  * `READS SQL DATA`表示当前存储过程的子程序中包含读数据的SQL语句；
  * `MODIFIES SQL DATA`表示当前存储过程的子程序中包含写数据的SQL语句。
  * 默认情况下，系统会指定为`CONTAINS SQL`。
* `SQL SECURITY { DEFINER | INVOKER } `：执行当前存储过程的权限，即指明哪些用户能够执行当前存储过程。
  * `DEFINER` 表示只有当前存储过程的创建者或者定义者才能执行当前存储过程；
  * `INVOKER `表示拥有当前存储过程的访问权限的用户能够执行当前存储过程。
  * 如果没有设置相关的值，则MySQL默认指定值为`DEFINER`。

  4、存储过程体中可以有多条 SQL 语句，如果仅仅一条SQL 语句，则可以省略 BEGIN 和 END编写存储过程并不是一件简单的事情，可能存储过程中需要复杂的 SQL 语句。

```mysql
1. BEGIN…END：BEGIN…END 中间包含了多个语句，每个语句都以（;）号为结束符。
2. DECLARE：DECLARE 用来声明变量，使用的位置在于 BEGIN…END 语句中间，而且需要在其他语句使用之前进行变量的声明。
3. SET：赋值语句，用于对变量进行赋值。
4. SELECT… INTO：把从数据表中查询的结果存放到变量中，也就是为变量赋值。
```

  5、需要设置新的结束标记

  因为MySQL默认的语句结束符号为分号‘;’。为了避免与存储过程中SQL语句结束符相冲突，需要使用DELIMITER改变存储过程的结束符。
  比如：“DELIMITER //”语句的作用是将MySQL的结束符设置为//，并以“END //”结束存储过程。存储过程定义完毕之后再使用“DELIMITER ;”恢复默认结束符。DELIMITER也可以指定其他符号作为结束符。
  当使用DELIMITER命令时，应该避免使用反斜杠（‘\’）字符，因为反斜线是MySQL的转义字符。
  示例：

```mysql
DELIMITER $

CREATE PROCEDURE 存储过程名(IN|OUT|INOUT 参数名 参数类型,...)
[characteristics ...]
BEGIN
  sql语句1;
  sql语句2;
END $

DELIMITER ;
```

  先将结束语句改为`$`，后面又改为`;`。

##### 代码举例

  举例1：创建存储过程select_all_data()，查看 emps 表的所有数据，无参数无返回值。

```mysql
DELIMITER $

CREATE PROCEDURE select_all_data()
BEGIN
	SELECT * FROM emps;
END $

DELIMITER ;
```

  如何使用：

```mysql
CALL select_all_data();

# 相当于使用了
SELECT * FROM emps;
```

  举例2：创建存储过程show_min_salary()，查看“emps”表的最低薪资值。并将最低薪资通过OUT参数“ms”输出

```mysql
DELIMITER //

CREATE PROCEDURE show_min_salary(OUT ms DOUBLE)
BEGIN
	SELECT MIN(salary) INTO ms 
	FROM emps;
END //

DELIMITER ;
```

  如何调用：

```mysql
# @表示用户自定义的变量
CALL show_min_salary(@ms);

# 查看变量值
SELECT @ms;
```

  举例3：创建存储过程show_someone_salary()，查看“emps”表的某个员工的薪资，并用IN参数empname输入员工姓名。

```mysql
DELIMITER //

CREATE PROCEDURE show_someone_salary(IN empname VARCHAR(20))
BEGIN
	SELECT salary FROM emps 
	WHERE last_name = empname;
END //

DELIMITER ;
```

  如何调用：

````mysql
# 查询员工名字为 Abel 的工资
CALL show_someone_salary('Abel');

# 相当于
SELECT salary
FROM emps 
WHERE last_name = 'Abel';
````

  调用方式二：

```mysql
# 定义变量
SET @empname = 'Abel';
CALL show_someone_salary(@empname);
```

  举例4：创建存储过程show_someone_salary2()，查看“emps”表的某个员工的薪资，并用IN参数empname输入员工姓名，用OUT参数empsalary输出员工薪资。

```mysql
DELIMITER //

CREATE PROCEDURE show_someone_salary2(IN empname VARCHAR(20),OUT empsalary DOUBLE)
BEGIN
	SELECT salary INTO empsalary 
	FROM emps 
	WHERE ename = empname;
END //

DELIMITER ;
```

  调用：

```mysql
# 设置变量
SET @empname = 'Abel';
CALL show_someone_salary2(@empname, @empsalary);

# 查看变量值
SELECT @empsalary;
```

  举例5：创建存储过程show_mgr_name()，查询某个员工领导的姓名，并用INOUT参数“empname”输入员工姓名，输出领导的姓名。

```mysql
DELIMITER //

CREATE PROCEDURE show_mgr_name(INOUT empname VARCHAR(20))
BEGIN
  SELECT last_name INTO empname
  FROM emps
  WHERE eid = (
    SELECT manger_id 
    FROM emps 
    WHERE last_name = empname
  );
END //

DELIMITER ;
```

  调用：

```mysql
SET @empname = 'Abel';
CALL show_mgr_name(@empname);

SELECT @empname;
```

##### 如何调试

  在 MySQL 中，存储过程不像普通的编程语言（比如 VC++、Java 等）那样有专门的集成开发环境。因此，你可以通过 SELECT 语句，把程序执行的中间结果查询出来，来调试一个 SQL 语句的正确性。调试成功之后，把 SELECT 语句后移到下一个 SQL 语句之后，再调试下一个 SQL 语句。这样 逐步推进 ，就可以完成对存储过程中所有操作的调试了。当然，你也可以把存储过程中的 SQL 语句复制出来，逐段单独调试。

#### 存储函数的使用

  MySQL支持自定义函数，定义好之后，调用方式与调用MySQL预定义的系统函数一样。

##### 语法分析

  语法：

```mysql
CREATE FUNCTION 函数名(参数名 参数类型,...)
RETURNS 返回值类型
[characteristics ...]
BEGIN
	函数体 #函数体中肯定有 RETURN 语句
END
```

  说明：

  1、参数列表：指定参数为IN、OUT或INOUT只对PROCEDURE是合法的，FUNCTION中总是默认为IN参数。
  2、RETURNS type 语句表示函数返回数据的类型；
  RETURNS子句只能对FUNCTION做指定，对函数而言这是 强制 的。它用来指定函数的返回类型，而且函数体必须包含一个 RETURN value 语句。
  3、characteristic 创建函数时指定的对函数的约束。取值与创建存储过程时相同，这里不再赘述。
  4、函数体也可以用BEGIN…END来表示SQL代码的开始和结束。如果函数体只有一条语句，也可以省略BEGIN…END。

##### 调用存储函数

  在MySQL中，存储函数的使用方法与MySQL内部函数的使用方法是一样的。换言之，用户自己定义的存储函数与MySQL内部函数是一个性质的。区别在于，存储函数是 用户自己定义 的，而内部函数是MySQL的 开发者定义 的。

##### 代码举例

  创建存储函数，名称为email_by_name()，参数定义为空，该函数查询Abel的email，并返回，数据类型为字符串型。

```mysql
DELIMITER //

CREATE FUNCTION email_by_name()
RETURNS VARCHAR(25)
DETERMINISTIC
CONTAINS SQL

BEGIN
  RETURN (SELECT email FROM employees WHERE last_name = 'Abel');
END //

DELIMITER ;
```

  调用：

```mysql
SELECT email_by_name();
```

  创建存储函数，名称为email_by_id()，参数传入emp_id，该函数查询emp_id的email，并返回，数据类型为字符串型。

```mysql
DELIMITER //

CREATE FUNCTION email_by_id(emp_id INT)
RETURNS VARCHAR(25)
DETERMINISTIC
CONTAINS SQL

BEGIN
  RETURN (SELECT email FROM employees WHERE employee_id = emp_id);
END //

DELIMITER ;
```

  调用：

```mysql
SET @emp_id = 102;
SELECT email_by_id(102);
```

**注意：**

  若在创建存储函数中报错“ you might want to use the less safe log_bin_trust_function_creators variable ”，有两种处理方法：

* 方式1：加上必要的函数特性“[NOT] DETERMINISTIC”和“{CONTAINS SQL | NO SQL | READS SQL DATA | MODIFIES SQL DATA}”

* 方式2：

  ```mysql
  mysql> SET GLOBAL log_bin_trust_function_creators = 1;
  ```

##### 对比存储函数和存储过程

|      | 关键字       | 调用语法          | 返回值       | 应用场景             |
| ---- | --------- | ------------- | --------- | ---------------- |
| 存储过程 | PROCEDURE | CALL 存储过程名()  | 理解为有0个或多个 | 一般用于更新           |
| 存储函数 | FUNCTION  | SELECT 存储函数() | 只能是一个     | 一般用于查询结果为一个值并返回时 |

  此外，存储函数可以放在查询语句中使用，存储过程不行。反之，存储过程的功能更加强大，包括能够执行对表的操作（比如创建表，删除表等）和事务操作，这些功能是存储函数不具备的。

#### 存储过程和函数的查看、修改、删除

##### 查看

  创建完之后，怎么知道我们创建的存储过程、存储函数是否成功了呢？
  MySQL存储了存储过程和函数的状态信息，用户可以使用SHOW STATUS语句或SHOW CREATE语句来查看，也可直接从系统的information_schema数据库中查询。这里介绍3种方法。

**1. 使用SHOW CREATE语句查看存储过程和函数的创建信息**

  基本语法结构如下：

```mysql
SHOW CREATE {PROCEDURE | FUNCTION} 存储过程名或函数名
```

  举例：

```mysql
SHOW CREATE FUNCTION test_db.CountProc;
```

**2. 使用SHOW STATUS语句查看存储过程和函数的状态信息**

  基本语法结构如下：

```mysql
SHOW {PROCEDURE | FUNCTION} STATUS [LIKE 'pattern']
```

  这个语句返回子程序的特征，如数据库、名字、类型、创建者及创建和修改日期。

  [LIKE 'pattern']：匹配存储过程或函数的名称，可以省略。当省略不写时，会列出MySQL数据库中存在的所有存储过程或函数的信息。

**3. 从information_schema.Routines表中查看存储过程和函数的信息**

  MySQL中存储过程和函数的信息存储在information_schema数据库下的Routines表中。可以通过查询该表的记录来查询存储过程和函数的信息。其基本语法形式如下：

```mysql
SELECT * FROM information_schema.Routines
WHERE ROUTINE_NAME='存储过程或函数的名' [AND ROUTINE_TYPE = {'PROCEDURE|FUNCTION'}];
```

  说明：如果在MySQL数据库中存在存储过程和函数名称相同的情况，最好指定ROUTINE_TYPE查询条件来指明查询的是存储过程还是函数。

##### 修改

  修改存储过程或函数，不影响存储过程或函数功能，只是修改相关特性。使用ALTER语句实现。

```mysql
ALTER {PROCEDURE | FUNCTION} 存储过程或函数的名 [characteristic ...]
```

  其中，characteristic指定存储过程或函数的特性，其取值信息与创建存储过程、函数时的取值信息略有不同。

```mysql
{ CONTAINS SQL | NO SQL | READS SQL DATA | MODIFIES SQL DATA }
| SQL SECURITY { DEFINER | INVOKER }
| COMMENT 'string'
```

* `CONTAINS SQL` ，表示子程序包含SQL语句，但不包含读或写数据的语句。
* NO SQL ，表示子程序中不包含SQL语句。
* READS SQL DATA ，表示子程序中包含读数据的语句。
* MODIFIES SQL DATA ，表示子程序中包含写数据的语句。
* SQL SECURITY { DEFINER | INVOKER } ，指明谁有权限来执行。
  * DEFINER ，表示只有定义者自己才能够执行。
  * INVOKER ，表示调用者可以执行。
* COMMENT 'string' ，表示注释信息。

> > 修改存储过程使用ALTER PROCEDURE语句，修改存储函数使用ALTER FUNCTION语句。但是，这两个语句的结构是一样的，语句中的所有参数也是一样的。

  代码示例：

```mysql
ALTER PROCEDURE shiw_max_salary
SQL SECURITY INVOKER
COMMENT '查询最高工资'
```

##### 删除

  删除存储过程和函数，可以使用DROP语句，其语法结构如下：

```mysql
DROP {PROCEDURE | FUNCTION} [IF EXISTS] 存储过程或函数的名;
```

  IF EXISTS：如果程序或函数不存储，它可以防止发生错误，产生一个用SHOW WARNINGS查看的警告。



#### 关于存储过程使用的争议

  尽管存储过程有诸多优点，但是对于存储过程的使用，一直都存在着很多争议，比如有些公司对于大型项目要求使用存储过程，而有些公司在手册中明确禁止使用存储过程，为什么这些公司对存储过程的使用需求差别这么大呢？

##### 优点 

  1、**存储过程可以一次编译多次使用**。存储过程只在创建时进行编译，之后的使用都不需要重新编译，这就提升了 SQL 的执行效率。
  2、**可以减少开发工作量**。将代码 `封装` 成模块，实际上是编程的核心思想之一，这样可以把复杂的问题拆解成不同的模块，然后模块之间可以` 重复使用 `，在减少开发工作量的同时，还能保证代码的结构清晰。
  3、**存储过程的安全性强**。我们在设定存储过程的时候可以 设置对用户的使用权限 ，这样就和视图一样具有较强的安全性。
  4、**可以减少网络传输量**。因为代码封装到存储过程中，每次使用只需要调用存储过程即可，这样就减少了网络传输量。
  5、**良好的封装性**。在进行相对复杂的数据库操作时，原本需要使用一条一条的 SQL 语句，可能要连接多次数据库才能完成的操作，现在变成了一次存储过程，只需要 连接一次即可 。

##### 缺点

  基于上面这些优点，不少大公司都要求大型项目使用存储过程，比如微软、IBM 等公司。但是国内的阿里并不推荐开发人员使用存储过程，这是为什么呢？

> > **阿里开发规范**
> > 【强制】禁止使用存储过程，存储过程难以调试和扩展，更没有移植性。

  存储过程虽然有诸如上面的好处，但缺点也是很明显的。
  1、**可移植性差**。存储过程不能跨数据库移植，比如在 MySQL、Oracle 和 SQL Server 里编写的存储过程，在换成其他数据库时都需要重新编写。
  2、**调试困难**。只有少数 DBMS 支持存储过程的调试。对于复杂的存储过程来说，开发和维护都不容易。虽然也有一些第三方工具可以对存储过程进行调试，但要收费。
  3、**存储过程的版本管理很困难**。比如数据表索引发生变化了，可能会导致存储过程失效。我们在开发软件的时候往往需要进行版本管理，但是存储过程本身没有版本控制，版本迭代更新的时候很麻烦。
  4、**它不适合高并发的场景**。高并发的场景需要减少数据库的压力，有时数据库会采用分库分表的方式，而且对可扩展性要求很高，在这种情况下，存储过程会变得难以维护， 增加数据库的压力 ，显然就不适用了。

小结：
  存储过程既方便，又有局限性。尽管不同的公司对存储过程的态度不一，但是对于我们开发人员来说，不论怎样，掌握存储过程都是必备的技能之一。



### 变量、流程控制与游标

#### 变量

  在MySQL数据库的存储过程和函数中，可以使用变量来存储查询或计算的中间结果数据，或者输出最终的结果数据。
在 MySQL 数据库中，变量分为 `系统变量` 以及` 用户自定义变量 `。

##### 系统变量

  变量由系统定义，不是用户定义，属于 服务器 层面。启动MySQL服务，生成MySQL服务实例期间，MySQL将为MySQL服务器内存中的系统变量赋值，这些系统变量定义了当前MySQL服务实例的属性、特征。这些系统变量的值要么是 编译MySQL时参数 的默认值，要么是 配置文件 （例如my.ini等）中的参数值。可以通过网址 https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html 查看MySQL文档的系统变量。

  系统变量分为全局系统变量（需要添加 `global` 关键字）以及会话系统变量（需要添加 `session `关键字），有时也把全局系统变量简称为全局变量，有时也把会话系统变量称为local变量。**如果不写，默认会话级别**。静态变量（在 MySQL 服务实例运行期间它们的值不能使用 set 动态修改）属于特殊的全局系统变量。

  每一个MySQL客户机成功连接MySQL服务器后，都会产生与之对应的会话。会话期间，MySQL服务实例会在MySQL服务器内存中生成与该会话对应的会话系统变量，这些会话系统变量的初始值是全局系统变量值的复制。

* 全局系统变量针对于所有会话（连接）有效，但 `不能跨重启`
* 会话系统变量仅针对于当前会话（连接）有效。会话期间，当前会话对某个会话系统变量值的修改，不会影响其他会话同一个会话系统变量的值。
* 会话1对某个全局系统变量值的修改会导致会话2中同一个全局系统变量值的修改。

##### 查看系统变量

* **查看所有或部分系统变量**

````mysql
#查看所有全局变量
SHOW GLOBAL VARIABLES;

#查看所有会话变量
SHOW SESSION VARIABLES;
或
SHOW VARIABLES;
````

```mysql
#查看满足条件的部分系统变量。
SHOW GLOBAL VARIABLES LIKE '%标识符%';
#查看满足条件的部分会话变量
SHOW SESSION VARIABLES LIKE '%标识符%';
```

* **查看指定系统变量**

  作为 MySQL 编码规范，MySQL 中的系统变量以 两个“@” 开头，其中“@@global”仅用于标记全局系统变量，“@@session”仅用于标记会话系统变量。“@@”首先标记会话系统变量，如果会话系统变量不存在，则标记全局系统变量。

```mysql
#查看指定的系统变量的值
SELECT @@global.变量名;

#查看指定的会话变量的值
SELECT @@session.变量名;
#或者
SELECT @@变量名;
```

* **修改系统变量的值**

  有些时候，数据库管理员需要修改系统变量的默认值，以便修改当前会话或者MySQL服务实例的属性、特征。具体方法：
  方式1：修改MySQL 配置文件 ，继而修改MySQL系统变量的值（该方法需要重启MySQL服务）
  方式2：在MySQL服务运行期间，使用“set”命令重新设置系统变量的值

```mysql
#为某个系统变量赋值
#方式1：
SET @@global.变量名=变量值;
#方式2：
SET GLOBAL 变量名=变量值;
```

```mysql
#为某个会话变量赋值
#方式1：
SET @@session.变量名=变量值;
#方式2：
SET SESSION 变量名=变量值;
```

  方式二重启MySQL服务器时，GLOBAL变量将会失效，需要重新定义或修改GOLBAL变量；对于SESSION变量，会话结束，重新建立新的会话时，将会失效。

##### 用户变量

###### 用户变量分类

  用户变量是用户自己定义的，作为 MySQL 编码规范，MySQL 中的用户变量以` 一个“@” 开头`。根据作用范围不同，又分为 `会话用户变量` 和 `局部变量` 。

* 会话用户变量：作用域和会话变量一样，只对 当前连接 会话有效。
* 局部变量：只在 `BEGIN` 和 `END `语句块中有效。局部变量只能在 `存储过程和函数` 中使用。

###### 会话用户变量

* 变量的定义

```mysql
#方式1：“=”或“:=”
SET @用户变量 = 值;
SET @用户变量 := 值;

#方式2：“:=” 或 INTO关键字
SELECT @用户变量 := 表达式 [FROM 等子句];
SELECT 表达式 INTO @用户变量 [FROM 等子句];
```

* 查看用户变量的值 （查看、比较、运算等）

```mysql
SELECT @用户变量
```

* 举例：

```mysql
SET @a = 1;
SELECT @a;

SELECT @num := COUNT(*) FROM employees;
SELECT @num;

SELECT AVG(salary) INTO @avgsalary FROM employees;
SELECT @avgsalary;
```

###### 局部变量

  定义：可以使用 `DECLARE` 语句定义一个局部变量
  作用域：仅仅在定义它的` BEGIN ... END `中有效
  位置：只能放在 `BEGIN ... END` 中，而且只能放在第一句

```mysql
BEGIN

#声明局部变量
DECLARE 变量名1 变量数据类型 [DEFAULT 变量默认值];
DECLARE 变量名2,变量名3,... 变量数据类型 [DEFAULT 变量默认值];

#为局部变量赋值
SET 变量名1 = 值;
SELECT 值 INTO 变量名2 [FROM 子句];

#查看局部变量的值
SELECT 变量1,变量2,变量3;

END
```

**1.定义变量**

```mysql
DECLARE 变量名 类型 [default 值]; # 如果没有DEFAULT子句，初始值为NULL
```

  举例：

```mysql
DECLARE myparam INT DEFAULT 100;
```

**2.变量赋值**

  方式1：一般用于赋简单的值

```mysql
SET 变量名=值;
SET 变量名:=值;
```

  方式2：一般用于赋表中的字段值

```mysql
SELECT 字段名或表达式 INTO 变量名 FROM 表;
```

  **3.使用变量（查看、比较、运算等）**

```mysql
SELECT 局部变量名;
```

**代码举例** 

   声明局部变量，并分别赋值为employees表中employee_id为102的last_name和salary。

```mysql
DELIMITER //

CREATE PROCEDURE set_value()
BEGIN

    DECLARE emp_name VARCHAR(25);
    DECLARE sal DOUBLE(10,2);
    
    SELECT last_name,salary INTO emp_name,sal
    FROM employees
    WHERE employee_id = 102;
    SELECT emp_name,sal;

END //

DELIMITER ;
```

  声明两个变量，求和并打印 （分别使用会话用户变量、局部变量的方式实现）

```mysql
#方式1：使用用户变量
SET @m=1;
SET @n=1;
SET @sum=@m+@n;

SELECT @sum;
```

```mysql
#方式2：使用局部变量
DELIMITER //

CREATE PROCEDURE add_value()
BEGIN

#局部变量
    DECLARE m INT DEFAULT 1;
    DECLARE n INT DEFAULT 3;
    DECLARE SUM INT;
    
    SET SUM = m+n;
    SELECT SUM;

END //

DELIMITER ;
```

  创建存储过程“different_salary”查询某员工和他领导的薪资差距，并用IN参数emp_id接收员工id，用OUT参数dif_salary输出薪资差距结果。

```mysql

#声明
DELIMITER //

CREATE PROCEDURE different_salary(IN emp_id INT,OUT dif_salary DOUBLE)
BEGIN

#声明局部变量
    DECLARE emp_sal,mgr_sal DOUBLE DEFAULT 0.0;
    DECLARE mgr_id INT;

    SELECT salary INTO emp_sal FROM employees WHERE employee_id = emp_id;
    SELECT manager_id INTO mgr_id FROM employees WHERE employee_id = emp_id;
    SELECT salary INTO mgr_sal FROM employees WHERE employee_id = mgr_id;
    
    SET dif_salary = mgr_sal - emp_sal;
    
END //

DELIMITER ;

#调用
SET @emp_id = 102;
CALL different_salary(@emp_id,@diff_sal);

#查看
SELECT @diff_sal;
```

###### 对比会话用户变量与局部变量

|        | 作用域            | 定义位置           | 语法            |
| ------ | -------------- | -------------- | ------------- |
| 会话用户变量 | 当前会话           | 会话的任何地方        | 加@符号，不用加类型    |
| 局部变量   | 定义它的BEGIN END中 | BEGIN END的第一句话 | 一般不用加@,需要指定类型 |

#### 定义条件与处理程序

  在存储过程中未定义条件和处理程序，且当存储过程中执行的SQL语句报错时，MySQL数据库会抛出错误，并退出当前SQL逻辑，不再向下继续执行。

##### 定义条件

  定义条件就是给MySQL中的错误码命名，这有助于存储的程序代码更清晰。它将一个 `错误名字` 和 `指定的错误条件` 关联起来。这个名字可以随后被用在定义处理程序的` DECLARE HANDLER `语句中。
  定义条件使用DECLARE语句，语法格式如下：

```mysql
DECLARE 错误名称 CONDITION FOR 错误码（或错误条件）
```

  错误码的说明：

* MySQL_error_code 和 sqlstate_value 都可以表示MySQL的错误。
  * MySQL_error_code是数值类型错误代码。
  * MySQL_error_code是数值类型错误代码。
* 例如，在ERROR 1418 (HY000)中，1418是MySQL_error_code，'HY000'是sqlstate_value。
* 例如，在ERROR 1142（42000）中，1142是MySQL_error_code，'42000'是sqlstate_value。

举例：

  定义“Field_Not_Be_NULL”错误名与MySQL中违反非空约束的错误类型是“ERROR 1048 (23000)”对
应。

```mysql
#使用MySQL_error_code
DECLARE Field_Not_Be_NULL CONDITION FOR 1048;

#使用sqlstate_value
DECLARE Field_Not_Be_NULL CONDITION FOR SQLSTATE '23000';
```

  定义"ERROR 1148(42000)"错误，名称为command_not_allowed。

```mysql
#使用MySQL_error_code
DECLARE command_not_allowed CONDITION FOR 1148;

#使用sqlstate_value
DECLARE command_not_allowed CONDITION FOR SQLSTATE '42000';
```

##### 定义处理程序

  可以为SQL执行过程中发生的某种类型的错误定义特殊的处理程序。定义处理程序时，使用DECLARE语句的语法如下：

```mysql
DECLARE 处理方式 HANDLER FOR 错误类型 处理语句
```

* **处理方式**：处理方式有3个取值：CONTINUE、EXIT、UNDO。
  * `CONTINUE` ：表示遇到错误不处理，继续执行。
  * `EXIT` ：表示遇到错误马上退出。
  * `UNDO `：表示遇到错误后撤回之前的操作。MySQL中暂时不支持这样的操作。
* **错误类型**（即条件）可以有如下取值：
  * `SQLSTATE '字符串错误码`' ：表示长度为5的sqlstate_value类型的错误代码；
  * `MySQL_error_code` ：匹配数值类型错误代码；
  * `错误名称` ：表示DECLARE ... CONDITION定义的错误条件名称。
  * `SQLWARNING` ：匹配所有以01开头的SQLSTATE错误代码；
  * `NOT FOUND` ：匹配所有以02开头的SQLSTATE错误代码；
  * `SQLEXCEPTION` ：匹配所有没有被SQLWARNING或NOT FOUND捕获的SQLSTATE错误代码；
* **处理语句**：如果出现上述条件之一，则采用对应的处理方式，并执行指定的处理语句。语句可以是像`“ SET 变量 = 值 ”`这样的简单语句，也可以是使用` BEGIN ... END `编写的复合语句。

  定义处理程序的几种方式，代码如下：

```mysql
#方法1：捕获sqlstate_value
DECLARE CONTINUE HANDLER FOR SQLSTATE '42S02' SET @info = 'NO_SUCH_TABLE';

#方法2：捕获mysql_error_value
DECLARE CONTINUE HANDLER FOR 1146 SET @info = 'NO_SUCH_TABLE';

#方法3：先定义条件，再调用
DECLARE no_such_table CONDITION FOR 1146;
DECLARE CONTINUE HANDLER FOR NO_SUCH_TABLE SET @info = 'NO_SUCH_TABLE';

#方法4：使用SQLWARNING
DECLARE EXIT HANDLER FOR SQLWARNING SET @info = 'ERROR';

#方法5：使用NOT FOUND
DECLARE EXIT HANDLER FOR NOT FOUND SET @info = 'NO_SUCH_TABLE';

#方法6：使用SQLEXCEPTION
DECLARE EXIT HANDLER FOR SQLEXCEPTION SET @info = 'ERROR';
```

##### 案例解决

  在存储过程中，定义处理程序，捕获sqlstate_value值，当遇到MySQL_error_code值为1048时，执行CONTINUE操作，并且将@proc_value的值设置为-1。

```mysql
DELIMITER //

CREATE PROCEDURE UpdateDataNoCondition()
BEGIN

    #定义处理程序
    DECLARE CONTINUE HANDLER FOR 1048 SET @proc_value = -1;
    SET @x = 1
    UPDATE employees SET email = NULL WHERE last_name = 'Abel';
    SET @x = 2;
    UPDATE employees SET email = 'aabbel' WHERE last_name = 'Abel';
    SET @x = 3;
    
END //

DELIMITER ;
```

  调用过程：

```mysql
 CALL UpdateDataWithCondition();
```

  创建一个名称为“InsertDataWithCondition”的存储过程，代码如下。
  在存储过程中，定义处理程序，捕获sqlstate_value值，当遇到sqlstate_value值为23000时，执行EXIT操作，并且将@proc_value的值设置为-1。

```mysql
DELIMITER //

CREATE PROCEDURE InsertDataWithCondition()
BEGIN

    DECLARE duplicate_entry CONDITION FOR SQLSTATE '23000' ;
    DECLARE EXIT HANDLER FOR duplicate_entry SET @proc_value = -1;
    
    SET @x = 1;
    INSERT INTO departments(department_name) VALUES('测试');
    SET @x = 2;
    INSERT INTO departments(department_name) VALUES('测试');
    SET @x = 3;

END //

DELIMITER ;
```

  调用方式：

```mysql
CALL InsertDataWithCondition();
```

#### 流程控制

  解决复杂问题不可能通过一个 SQL 语句完成，我们需要执行多个 SQL 操作。流程控制语句的作用就是控制存储过程中 SQL 语句的执行顺序，是我们完成复杂操作必不可少的一部分。只要是执行的程序，流程就分为三大类：

* `顺序结构` ：程序从上往下依次执行
* `分支结构 `：程序按条件进行选择执行，从两条或多条路径中选择一条执行
* `循环结构` ：程序满足一定条件下，重复执行一组语句

  针对于MySQL 的流程控制语句主要有 3 类。注意：只能用于存储程序。

* `条件判断语句` ：IF 语句和 CASE 语句
* `循环语句` ：LOOP、WHILE 和 REPEAT 语句
* `跳转语句` ：ITERATE 和 LEAVE 语句

##### 分支结构之 IF

* IF 语句的语法结构是：

```mysql
IF 表达式1 THEN 操作1
[ELSEIF 表达式2 THEN 操作2]……
[ELSE 操作N]
END IF
```

  根据表达式的结果为TRUE或FALSE执行相应的语句。这里“[]”中的内容是可选的。

* 特点：① 不同的表达式对应不同的操作 ② 使用在begin end中

  举例：

```mysql
IF val IS NULL
	THEN SELECT 'val is null';
ELSE SELECT 'val is not null';

END IF;
```

  声明存储过程“update_salary_by_eid1”，定义IN参数emp_id，输入员工编号。判断该员工薪资如果低于8000元并且入职时间超过5年，就涨薪500元；否则就不变。

```mysql
DELIMITER //

CREATE PROCEDURE update_salary_by_eid1(IN emp_id INT)
BEGIN

    DECLARE emp_salary DOUBLE;
    DECLARE hire_year DOUBLE;
    
    SELECT salary INTO emp_salary FROM employees WHERE employee_id = emp_id;
    SELECT DATEDIFF(CURDATE(),hire_date)/365 INTO hire_year
    FROM employees WHERE employee_id = emp_id;
    
    IF emp_salary < 8000 AND hire_year > 5
    	THEN UPDATE employees SET salary = salary + 500 WHERE employee_id = emp_id;
    END IF;

END //
```

  声明存储过程“update_salary_by_eid2”，定义IN参数emp_id，输入员工编号。判断该员工薪资如果低于9000元并且入职时间超过5年，就涨薪500元；否则就涨薪100元。

```mysql
DELIMITER //

CREATE PROCEDURE update_salary_by_eid2(IN emp_id INT)
BEGIN

    DECLARE emp_salary DOUBLE;
    DECLARE hire_year DOUBLE;
    
    SELECT salary INTO emp_salary FROM employees WHERE employee_id = emp_id;
    SELECT DATEDIFF(CURDATE(),hire_date)/365 INTO hire_year
    FROM employees WHERE employee_id = emp_id;
    IF emp_salary < 8000 AND hire_year > 5
    	THEN UPDATE employees SET salary = salary + 500 WHERE employee_id =
    emp_id;
    ELSE
    	UPDATE employees SET salary = salary + 100 WHERE employee_id = emp_id;
    END IF;

END //

DELIMITER ;

```

  声明存储过程“update_salary_by_eid3”，定义IN参数emp_id，输入员工编号。判断该员工薪资如果低于9000元，就更新薪资为9000元；薪资如果大于等于9000元且低于10000的，但是奖金比例为NULL的，就更新奖金比例为0.01；其他的涨薪100元。

```mysql
DELIMITER //

CREATE PROCEDURE update_salary_by_eid3(IN emp_id INT)
BEGIN

    DECLARE emp_salary DOUBLE;
    DECLARE bonus DECIMAL(3,2);

    SELECT salary INTO emp_salary FROM employees WHERE employee_id = emp_id;
    SELECT commission_pct INTO bonus FROM employees WHERE employee_id = emp_id;
    IF emp_salary < 9000
    	THEN UPDATE employees SET salary = 9000 WHERE employee_id = emp_id;
    ELSEIF emp_salary < 10000 AND bonus IS NULL
    	THEN UPDATE employees SET commission_pct = 0.01 WHERE employee_id =
    emp_id;
    ELSE
    	UPDATE employees SET salary = salary + 100 WHERE employee_id = emp_id;
    END IF;

END //

DELIMITER ;
```

##### 分支结构之 CASE

  CASE 语句的语法结构1：

```mysql
#情况一：类似于switch
CASE 表达式
	WHEN 值1 THEN 结果1或语句1(如果是语句，需要加分号)
	WHEN 值2 THEN 结果2或语句2(如果是语句，需要加分号)
    ...
    ELSE 结果n或语句n(如果是语句，需要加分号)
END [case]（如果是放在begin end中需要加上case，如果放在select后面不需要）
```

  CASE 语句的语法结构2：

```mysql
#情况二：类似于多重if
CASE
    WHEN 条件1 THEN 结果1或语句1(如果是语句，需要加分号)
    WHEN 条件2 THEN 结果2或语句2(如果是语句，需要加分号)
    ...
    ELSE 结果n或语句n(如果是语句，需要加分号)
END [case]（如果是放在begin end中需要加上case，如果放在select后面不需要）
```

  **代码举例**

  使用CASE流程控制语句的第1种格式，判断val值等于1、等于2，或者两者都不等。

```mysql
DELIMITER //

CREATE PROCEDURE test_case()
BEGIN
	DECLARE var INT DEFAULT 2;
	
    CASE val
        WHEN 1 THEN SELECT 'val is 1';
        WHEN 2 THEN SELECT 'val is 2';
        ELSE SELECT 'val is not 1 or 2';
	END CASE;

END //

DELIMITER ;
```

  使用CASE流程控制语句的第2种格式，判断val是否为空、小于0、大于0或者等于0。

```mysql
DELIMITER //

CREATE PROCEDURE test_case()
BEGIN
	DECLARE var INT DEFAULT 2;
	
    CASE
        WHEN val IS NULL THEN SELECT 'val is null';
        WHEN val < 0 THEN SELECT 'val is less than 0';
        WHEN val > 0 THEN SELECT 'val is greater than 0';
        ELSE SELECT 'val is 0';
    END CASE;

END //

DELIMITER ;
```

  声明存储过程update_salary_by_eid5，定义IN参数emp_id，输入员工编号。判断该员工的入职年限，如果是0年，薪资涨50；如果是1年，薪资涨100；如果是2年，薪资涨200；如果是3年，薪资涨300；如果是4年，薪资涨400；其他的涨薪500。

```mysql
DELIMITER //

CREATE PROCEDURE update_salary_by_eid5(IN emp_id INT)
BEGIN

    DECLARE emp_sal DOUBLE;
    DECLARE hire_year DOUBLE;

    SELECT salary INTO emp_sal FROM employees WHERE employee_id = emp_id;
    SELECT ROUND(DATEDIFF(CURDATE(),hire_date)/365) INTO hire_year FROM employees
    WHERE employee_id = emp_id;
    
    CASE hire_year
      WHEN 0 THEN UPDATE employees SET salary=salary+50 WHERE employee_id = emp_id;
      WHEN 1 THEN UPDATE employees SET salary=salary+100 WHERE employee_id = emp_id;
      WHEN 2 THEN UPDATE employees SET salary=salary+200 WHERE employee_id = emp_id;
      WHEN 3 THEN UPDATE employees SET salary=salary+300 WHERE employee_id = emp_id;
      WHEN 4 THEN UPDATE employees SET salary=salary+400 WHERE employee_id = emp_id;
      ELSE UPDATE employees SET salary=salary+500 WHERE employee_id = emp_id;
    END CASE;

END //

DELIMITER ;
```

##### 循环结构之LOOP

  LOOP循环语句用来重复执行某些语句。LOOP内的语句一直重复执行直到循环被退出（使用LEAVE子句），跳出循环过程。

  LOOP语句的基本格式如下：

```mysql
[loop_label:] LOOP
循环执行的语句
END LOOP [loop_label]
```

  其中，loop_label表示LOOP语句的标注名称，该参数可以省略。

  **代码举例**

  使用LOOP语句进行循环操作，id值小于10时将重复执行循环过程。

```mysql
DECLARE id INT DEFAULT 0;

add_loop:LOOP
  SET id = id +1;
  IF id >= 10 
  	THEN LEAVE add_loop;
  END IF;
END LOOP add_loop;
```

  当市场环境变好时，公司为了奖励大家，决定给大家涨工资。声明存储过程“update_salary_loop()”，声明OUT参数num，输出循环次数。存储过程中实现循环给大家涨薪，薪资涨为原来的1.1倍。直到全公司的平均薪资达到12000结束。并统计循环次数。

```mysql
DELIMITER //

CREATE PROCEDURE update_salary_loop(out num INT)
BEGIN

		DECLARE avg_sal DOUBLE;
		DECLARE loop_count INT DEFAULT 0;
		
		SELECT AVG(salary) INTO avg_sal
		FROM employees;
		
		loop_lab: LOOP
			IF avg_sal >= 12000
				THEN LEAVE loop_lab;
			END IF;
			
			UPDATE employees SET salary = salary * 1.1;
			
			SELECT AVG(salary) INTO avg_sal
			FROM employees;
			
			SET loop_count = loop_count + 1;
		END LOOP loop_lab;
		
		SET num = loop_lab;
		
END //

DELIMITER ;
```

  调用：

```mysql
CALL update_salary_loop(@num);

SELECT @num;
```

##### 循环结构之WHILE

  WHILE语句创建一个带条件判断的循环过程。WHILE在执行语句执行时，先对指定的表达式进行判断，如为真，就执行循环内的语句，否则退出循环。WHILE语句的基本格式如下：

```mysql
[while_label:] WHILE 循环条件 DO
    循环体
END WHILE [while_label]
```

  while_label为WHILE语句的标注名称；如果循环条件结果为真，WHILE语句内的语句或语句群被执行，直至循环条件为假，退出循环。

  **代码举例**

  WHILE语句示例，i值小于10时，将重复执行循环过程，代码如下：

```mysql
DELIMITER //

CREATE PROCEDURE test_while()
BEGIN

    DECLARE i INT DEFAULT 0;
    
    WHILE i < 10 DO
    	SET i = i + 1;
    END WHILE;
    
    SELECT i;

END //

DELIMITER ;

#调用
CALL test_while();
```

  市场环境不好时，公司为了渡过难关，决定暂时降低大家的薪资。声明存储过程“update_salary_while()”，声明OUT参数num，输出循环次数。存储过程中实现循环给大家降薪，薪资降为原来的90%。直到全公司的平均薪资达到5000结束。并统计循环次数。

```mysql
DELIMITER //

CREATE PROCEDURE update_salary_while(out num INT)
BEGIN

		DECLARE avg_sal DOUBLE;
		DECLARE while_count INT DEFAULT 0;
		
		SELECT AVG(salary) INTO avg_sal
		FROM employees;
		
		WHILE avg_sal > 5000 DO
		
       		UPDATE employees SET salary = salary * 0.9;
       		
        	SET while_count = while_count + 1;
        	
        	SELECT AVG(salary) INTO avg_sal FROM employees;
        	
       END WHILE;

		SET num = while_count;
		
END //

DELIMITER ;
```

  调用：

```mysql
CALL update_salary_while(@num);

SELECT @num;
```

##### 循环结构之REPEAT

  REPEAT语句创建一个带条件判断的循环过程。与WHILE循环不同的是，REPEAT 循环首先会执行一次循环，然后在 UNTIL 中进行表达式的判断，如果满足条件就退出，即 END REPEAT；如果条件不满足，则会就继续执行循环，直到满足退出条件为止。

  REPEAT语句的基本格式如下：

```mysql
[repeat_label:] REPEAT
    循环体的语句
UNTIL 结束循环的条件表达式
END REPEAT [repeat_label]
```

  repeat_label为REPEAT语句的标注名称，该参数可以省略；REPEAT语句内的语句或语句群被重复，直至expr_condition为真。

```mysql
DELIMITER //

CREATE PROCEDURE test_repeat()
BEGIN

    DECLARE i INT DEFAULT 0;
    
    REPEAT
      SET i = i + 1;
      UNTIL i >= 10
    END REPEAT;
    
    SELECT i;

END //

DELIMITER ;
```

  当市场环境变好时，公司为了奖励大家，决定给大家涨工资。声明存储过程“update_salary_repeat()”，声明OUT参数num，输出循环次数。存储过程中实现循环给大家涨薪，薪资涨为原来的1.15倍。直到全公司的平均薪资达到13000结束。并统计循环次数。

```mysql
DELIMITER //

CREATE PROCEDURE update_salary_repeat(OUT num INT)
BEGIN

    DECLARE avg_sal DOUBLE ;
    DECLARE repeat_count INT DEFAULT 0;
    SELECT AVG(salary) INTO avg_sal FROM employees;
    
    REPEAT
      UPDATE employees SET salary = salary * 1.15;
      
      SET repeat_count = repeat_count + 1;
      
      SELECT AVG(salary) INTO avg_sal FROM employees;
      
    UNTIL avg_sal >= 13000
    END REPEAT;
    
    SET num = repeat_count;

END //

DELIMITER ;
```

  调用：

```mysql
CALL update_salary_repeat(@num);

SELECT @num;
```

##### 对比三种循环结构

  1、这三种循环都可以省略名称，但如果循环中添加了循环控制语句（LEAVE或ITERATE）则必须添加名称。

   2、 LOOP：一般用于实现简单的"死"循环 WHILE：先判断后执行 REPEAT：先执行后判断，无条件至少执行一次

##### 跳转语句之LEAVE语句

  LEAVE语句：可以用在循环语句内，或者以 BEGIN 和 END 包裹起来的程序体内，表示跳出循环或者跳出程序体的操作。如果你有面向过程的编程语言的使用经验，你可以把 LEAVE 理解为 break。
基本格式如下：

```mysql
LEAVE 标记名
```

  其中，label参数表示循环的标志。LEAVE和BEGIN ... END或循环一起被使用。

**代码举例**

  创建存储过程 “leave_begin()”，声明INT类型的IN参数num。给BEGIN...END加标记名，并在BEGIN...END中使用IF语句判断num参数的值。

* 如果num<=0，则使用LEAVE语句退出BEGIN...END；
* 如果num=1，则查询“employees”表的平均薪资；
* 如果num=2，则查询“employees”表的最低薪资；
* 如果num>2，则查询“employees”表的最高薪资。

  IF语句结束后查询“employees”表的总人数。

```mysql
DELIMITER //

CREATE PROCEDURE leave_begin(IN num INT)
begin_label: BEGIN

    IF num<=0
    	THEN LEAVE begin_label;
    ELSEIF num=1
    	THEN SELECT AVG(salary) FROM employees;
    ELSEIF num=2
    	THEN SELECT MIN(salary) FROM employees;
    ELSE
    	SELECT MAX(salary) FROM employees;
    END IF;
    
    SELECT COUNT(*) FROM employees;

END //

DELIMITER ;
```

  调用：

```mysql
CALL leave_begin(1);
```

  使用`LEAVE`不仅可以跳出循环，还能跳出`BEGIN...END`。

  当市场环境不好时，公司为了渡过难关，决定暂时降低大家的薪资。声明存储过程“leave_while()”，声明OUT参数num，输出循环次数，存储过程中使用WHILE循环给大家降低薪资为原来薪资的90%，直到全公司的平均薪资小于等于10000，并统计循环次数。

```mysql
DELIMITER //

CREATE PROCEDURE leave_while(OUT num INT)
BEGIN

	DECLARE avg_sal DOUBLE;#记录平均工资
	DECLARE while_count INT DEFAULT 0; #记录循环次数
	SELECT AVG(salary) INTO avg_sal FROM employees; #① 初始化条件
	
    while_label:WHILE TRUE DO #② 循环条件
   	  #③ 循环体
      IF avg_sal <= 10000 THEN
      LEAVE while_label;
      END IF;
      
      UPDATE employees SET salary = salary * 0.9;
      SET while_count = while_count + 1;
      
      #④ 迭代条件
      SELECT AVG(salary) INTO avg_sal FROM employees;
    END WHILE;
    
    #赋值
    SET num = while_count;

END //

DELIMITER ;
```

##### 跳转语句之ITERATE语句

  ITERATE语句：只能用在循环语句（LOOP、REPEAT和WHILE语句）内，表示重新开始循环，将执行顺序转到语句段开头处。如果你有面向过程的编程语言的使用经验，你可以把 ITERATE 理解为 continue，意思为“再次循环”。

  语句基本格式如下：

```mysql
ITERATE label
```

  **代码举例**

   定义局部变量num，初始值为0。循环结构中执行num + 1操作。

* 如果num < 10，则继续执行循环；
* 如果num > 15，则退出循环结构；

```mysql
DELIMITER //

CREATE PROCEDURE test_iterate()
BEGIN

    DECLARE num INT DEFAULT 0;
    
    my_loop:LOOP
      SET num = num + 1;
      
      IF num < 10
      	THEN ITERATE my_loop;
      ELSEIF num > 15
      	THEN LEAVE my_loop;
      END IF;
      
      SELECT '天下没有难学的技术';
     END LOOP my_loop;
      
END //
DELIMITER 
```

#### 游标

##### 什么是游标（或光标）

  虽然我们也可以通过筛选条件 WHERE 和 HAVING，或者是限定返回记录的关键字 LIMIT 返回一条记录，但是，却无法在结果集中像指针一样，`向前定位一条记录、向后定位一条记录`，或者是 `随意定位到某一条记录 `，并对记录的数据进行处理。

  这个时候，就可以用到游标。游标，提供了一种灵活的操作方式，让我们能够对结果集中的每一条记录进行定位，并对指向的记录中的数据进行操作的数据结构。**游标让 SQL 这种面向集合的语言有了面向过程开发的能力**。

  在 SQL 中，游标是一种临时的数据库对象，可以指向存储在数据库表中的数据行指针。这里游标 `充当了指针的作用 `，我们可以通过操作游标来对数据行进行操作。

  **MySQL中游标可以在存储过程和函数中使用**。

##### 使用游标步骤

  游标必须在声明处理程序之前被声明，并且变量和条件还必须在声明游标或处理程序之前被声明。如果我们想要使用游标，一般需要经历四个步骤。不同的 DBMS 中，使用游标的语法可能略有不同。

  **第一步，声明游标**

  在MySQL中，使用DECLARE关键字来声明游标，其语法的基本形式如下：

```mysql
DECLARE cursor_name CURSOR FOR select_statement;
```

  这个语法适用于 MySQL，SQL Server，DB2 和 MariaDB。如果是用 Oracle 或者 PostgreSQL，需要写成：

```mysql
DECLARE cursor_name CURSOR IS select_statement;
```

  要使用 SELECT 语句来获取数据结果集，而此时还没有开始遍历数据，这里 select_statement 代表的是SELECT 语句，返回一个用于创建游标的结果集。

  比如：

```mysql
DECLARE cur_emp CURSOR FOR
SELECT employee_id,salary FROM employees;
```

```mysql
DECLARE cursor_fruit CURSOR FOR
SELECT f_name, f_price FROM fruits ;
```

  **第二步，打开游标**

  打开游标的语法如下：

```mysql
OPEN cursor_name
```

  当我们定义好游标之后，如果想要使用游标，必须先打开游标。打开游标的时候 SELECT 语句的查询结果集就会送到游标工作区，为后面游标的 逐条读取 结果集中的记录做准备。

```mysql
OPEN cur_emp ;
```

  **第三步，使用游标（从游标中取得数据）**

  语法如下：

```mysql
FETCH cursor_name INTO var_name [, var_name] ...
```

  这句的作用是使用 cursor_name 这个游标来读取当前行，并且将数据保存到 var_name 这个变量中，游标指针指到下一行。如果游标读取的数据行有多个列名，则在 INTO 关键字后面赋值给多个变量名即可。
  注意：var_name必须在声明游标之前就定义好。

```mysql
FETCH cur_emp INTO emp_id, emp_sal ;
```

  注意：游标的查询结果集中的字段数，必须跟 INTO 后面的变量数一致，否则，在存储过程执行的时
候，MySQL 会提示错误。

  **第四步，关闭游标**

```mysql
CLOSE cursor_name
```

  有 OPEN 就会有 CLOSE，也就是打开和关闭游标。当我们使用完游标后需要关闭掉该游标。因为游标会占用系统资源 ，如果不及时关闭，游标会一直保持到存储过程结束，影响系统运行的效率。而关闭游标的操作，会释放游标占用的系统资源。

  关闭游标之后，我们就不能再检索查询结果中的数据行，如果需要检索只能再次打开游标。

```mysql
CLOSE cur_emp;
```

##### 代码举例

  创建存储过程“get_count_by_limit_total_salary()”，声明IN参数 limit_total_salary，DOUBLE类型；声明OUT参数total_count，INT类型。函数的功能可以实现累加薪资最高的几个员工的薪资值，直到薪资总和达到limit_total_salary参数的值，返回累加的人数给total_count。

```mysql
DELIMITER //

CREATE PROCEDURE get_count_by_limit_total_salary(IN limit_total_salary DOUBLE,OUT
total_count INT)
BEGIN

    DECLARE sum_salary DOUBLE DEFAULT 0; #记录累加的总工资
    DECLARE cursor_salary DOUBLE DEFAULT 0; #记录某一个工资值
    DECLARE emp_count INT DEFAULT 0; #记录循环个数
    
    #定义游标
    DECLARE emp_cursor CURSOR FOR SELECT salary FROM employees ORDER BY salary DESC;
    #打开游标
    OPEN emp_cursor;
    
    REPEAT
      #使用游标（从游标中获取数据）
      FETCH emp_cursor INTO cursor_salary;
      
      SET sum_salary = sum_salary + cursor_salary;
      SET emp_count = emp_count + 1;
      
      UNTIL sum_salary >= limit_total_salary
    END REPEAT;
    
    SET total_count = emp_count;
    
    #关闭游标
    CLOSE emp_cursor;

END //

DELIMITER ;
```

##### 小结

  游标是 MySQL 的一个重要的功能，为 逐条读取 结果集中的数据，提供了完美的解决方案。跟在应用层面实现相同的功能相比，游标可以在存储程序中使用，效率高，程序也更加简洁。

  但同时也会带来一些性能问题，比如在`使用游标`的过程中，会对数据行进行` 加锁` ，这样在业务并发量大的时候，不仅会影响业务之间的效率，还会 `消耗系统资源` ，造成内存不足，这是因为游标是在内存中进行的处理。

  建议：养成用完之后就关闭的习惯，这样才能提高系统的整体效率。

#### 补充：MySQL 8.0的新特性—全局变量的持久化

  在MySQL数据库中，全局变量可以通过SET GLOBAL语句来设置。例如，设置服务器语句超时的限制，可以通过设置系统变量max_execution_time来实现：

```mysql
SET GLOBAL MAX_EXECUTION_TIME=2000;
```

  使用SET GLOBAL语句设置的变量值只会 `临时生效` 。 `数据库重启 `后，服务器又会从MySQL配置文件中读取变量的默认值。 MySQL 8.0版本新增了` SET PERSIST` 命令。例如，设置服务器的最大连接数为1000：

```mysql
SET PERSIST global max_connections = 1000;
```

  MySQL会将该命令的配置保存到数据目录下的 `mysqld-auto.cnf` 文件中，下次启动时会读取该文件，用其中的配置来覆盖默认的配置文件。

  **代码举例**

   查看全局变量max_connections的值，结果如下：

```mysql
# 结果为 151
show variables like '%max_connections%';
```

  设置全局变量max_connections的值：

```mysql
set persist max_connections=1000;
```

 ` 重启MySQL服务器 `，再次查询max_connections的值：

```mysql
# 结果为 1000
show variables like '%max_connections%';
```



### 触发器

  在实际开发中，我们经常会遇到这样的情况：有 2 个或者多个相互关联的表，如 `商品信息` 和 `库存信息` 分别存放在 2 个不同的数据表中，我们在添加一条新商品记录的时候，为了保证数据的完整性，必须同时在库存表中添加一条库存记录。

  这样一来，我们就必须把这两个关联的操作步骤写到程序里面，而且要用 `事务` 包裹起来，确保这两个操作成为一个 `原子操作` ，要么全部执行，要么全部不执行。要是遇到特殊情况，可能还需要对数据进行手动维护，这样就很` 容易忘记其中的一步` ，导致数据缺失。

  这个时候，咱们可以使用触发器。**你可以创建一个触发器，让商品信息数据的插入操作自动触发库存数据的插入操作**。这样一来，就不用担心因为忘记添加库存数据而导致的数据缺失了。

#### 触发器概述

  MySQL从` 5.0.2` 版本开始支持触发器。MySQL的触发器和存储过程一样，都是嵌入到MySQL服务器的一段程序。
  触发器是由 `事件来触发` 某个操作，这些事件包括 `INSERT` 、 `UPDATE` 、 `DELETE` 事件。所谓事件就是指用户的动作或者触发某项行为。如果定义了触发程序，当数据库执行这些语句时候，就相当于事件发生了，就会 `自动` 激发触发器执行相应的操作。
  当对数据表中的数据执行插入、更新和删除操作，需要自动执行一些数据库逻辑时，可以使用触发器来实现。

#### 触发器的创建

##### 创建触发器语法

  创建触发器的语法结构是：

```mysql
CREATE TRIGGER 触发器名称
{BEFORE|AFTER} {INSERT|UPDATE|DELETE} ON 表名
FOR EACH ROW
触发器执行的语句块;
```

  说明：

* 表名 ：表示触发器监控的对象。
* BEFORE|AFTER ：表示触发的时间。BEFORE 表示在事件之前触发；AFTER 表示在事件之后触发。
* INSERT|UPDATE|DELETE ：表示触发的事件。
  * INSERT 表示插入记录时触发；
  * UPDATE 表示更新记录时触发；
  * DELETE 表示删除记录时触发。
* 触发器执行的语句块 ：可以是单条SQL语句，也可以是由BEGIN…END结构组成的复合语句块。

##### 代码举例

1、创建数据表：

```mysql
CREATE TABLE test_trigger (
  id INT PRIMARY KEY AUTO_INCREMENT,
  t_note VARCHAR(30)
);

CREATE TABLE test_trigger_log (
  id INT PRIMARY KEY AUTO_INCREMENT,
  t_log VARCHAR(30)
);
```

2、创建触发器：创建名称为before_insert的触发器，向test_trigger数据表插入数据之前，向test_trigger_log数据表中插入before_insert的日志信息。

```mysql
DELIMITER //

CREATE TRIGGER before_insert
BEFORE INSERT ON test_trigger
FOR EACH ROW
BEGIN

    INSERT INTO test_trigger_log (t_log)
    VALUES('before_insert');

END //

DELIMITER ;
```

3、向test_trigger数据表中插入数据

```mysql
INSERT INTO test_trigger (t_note) VALUES ('测试 BEFORE INSERT 触发器');
```

4、查看test_trigger_log数据表中的数据

```mysql
SELECT * FROM test_trigger_log;
```

举例2：

1、创建名称为after_insert的触发器，向test_trigger数据表插入数据之后，向test_trigger_log数据表中插入after_insert的日志信息。

```mysql
DELIMITER //

CREATE TRIGGER after_insert
AFTER INSERT ON test_trigger
FOR EACH ROW

BEGIN
    INSERT INTO test_trigger_log (t_log)
    VALUES('after_insert');

END //

DELIMITER ;
```

2、向test_trigger数据表中插入数据。

```mysql
INSERT INTO test_trigger (t_note) VALUES ('测试 AFTER INSERT 触发器');
```

3、查看test_trigger_log数据表中的数据

```mysql
SELECT * FROM test_trigger_log;
```

举例3：

  定义触发器“salary_check_trigger”，基于员工表“employees”的INSERT事件，在INSERT之前检查将要添加的新员工薪资是否大于他领导的薪资，如果大于领导薪资，则报sqlstate_value为'HY000'的错误，从而使得添加失败。

```mysql
DELIMITER //

CREATE TRIGGER salary_check_trigger
BEFORE INSERT ON employees FOR EACH ROW
BEGIN

    DECLARE mgrsalary DOUBLE;
    
    SELECT salary INTO mgrsalary FROM employees WHERE employee_id = NEW.manager_id;
    
    IF NEW.salary > mgrsalary 
       THEN SIGNAL SQLSTATE 'HY000' SET MESSAGE_TEXT = '薪资高于领导薪资错误';
    END IF;

END //

DELIMITER ;
```

  上面触发器声明过程中的NEW关键字代表INSERT添加语句的新记录。

  `NEW`可以获取INSERT添加语句记录的数据，`OLD`可以获取UPDATE、DELETE的记录数据。

#### 查看、删除触发器

##### 查看触发器

  查看触发器是查看数据库中已经存在的触发器的定义、状态和语法信息等。

  方式1：查看当前数据库的所有触发器的定义

```mysql
SHOW TRIGGERS\G
```

  方式2：查看当前数据库中某个触发器的定义

```mysql
SHOW CREATE TRIGGER 触发器名;
```

  方式3：从系统库information_schema的TRIGGERS表中查询“salary_check_trigger”触发器的信息。

```mysql
SELECT * FROM information_schema.TRIGGERS;
```

##### 删除触发器

  触发器也是数据库对象，删除触发器也用DROP语句，语法格式如下：

```mysql
DROP TRIGGER IF EXISTS 触发器名称;
```

#### 触发器的优缺点

##### 优点

  **1、触发器可以确保数据的完整性。**

  假设我们用 `进货单头表` （demo.importhead）来保存进货单的总体信息，包括进货单编号、供货商编号、仓库编号、总计进货数量、总计进货金额和验收日期。

  用 `进货单明细表` （demo.importdetails）来保存进货商品的明细，包括进货单编号、商品编号、进货数量、进货价格和进货金额。

  每当我们录入、删除和修改一条进货单明细数据的时候，进货单明细表里的数据就会发生变动。这个时候，在进货单头表中的总计数量和总计金额就必须重新计算，否则，进货单头表中的总计数量和总计金额就不等于进货单明细表中数量合计和金额合计了，这就是数据不一致。

  为了解决这个问题，我们就可以使用触发器，**规定每当进货单明细表有数据插入、修改和删除的操作*时，自动触发 2 步操作**：

  1）重新计算进货单明细表中的数量合计和金额合计；
  2）用第一步中计算出来的值更新进货单头表中的合计数量与合计金额。
  这样一来，进货单头表中的合计数量与合计金额的值，就始终与进货单明细表中计算出来的合计数量与合计金额的值相同，数据就是一致的，不会互相矛盾。

  **2、触发器可以帮助我们记录操作日志。**
  利用触发器，可以具体记录什么时间发生了什么。比如，记录修改会员储值金额的触发器，就是一个很好的例子。这对我们还原操作执行时的具体场景，更好地定位问题原因很有帮助。

  **3、触发器还可以用在操作数据前，对数据进行合法性检查。**
   比如，超市进货的时候，需要库管录入进货价格。但是，人为操作很容易犯错误，比如说在录入数量的时候，把条形码扫进去了；录入金额的时候，看串了行，录入的价格远超售价，导致账面上的巨亏……这些都可以通过触发器，在实际插入或者更新操作之前，对相应的数据进行检查，及时提示错误，防止错误数据进入系统。

##### 缺点

  **1、触发器最大的一个问题就是可读性差。**
  因为触发器存储在数据库中，并且由事件驱动，这就意味着触发器有可能 不受应用层的控制 。这对系统维护是非常有挑战的。
  比如，创建触发器用于修改会员储值操作。如果触发器中的操作出了问题，会导致会员储值金额更新失败。用下面的代码演示一下：

````mysql
update demo.membermaster set memberdeposit=20 where memberid = 2;
````

  结果显示，系统提示错误，字段“aa”不存在。
  这是因为，触发器中的数据插入操作多了一个字段，系统提示错误。可是，如果你不了解这个触发器，很可能会认为是更新语句本身的问题，或者是会员信息表的结构出了问题。说不定你还会给会员信息表添加一个叫“aa”的字段，试图解决这个问题，结果只能是白费力。

  **2、相关数据的变更，可能会导致触发器出错。**
  特别是数据表结构的变更，都可能会导致触发器出错，进而影响数据操作的正常运行。这些都会由于触发器本身的隐蔽性，影响到应用中错误原因排查的效率。

##### 注意点

  注意，如果在子表中定义了外键约束，并且外键指定了ON UPDATE/DELETE CASCADE/SET NULL子句，此时修改父表被引用的键值或删除父表被引用的记录行时，也会引起子表的修改和删除操作，此时基于子表的UPDATE和DELETE语句定义的触发器并不会被激活。
  例如：基于子表员工表（t_employee）的DELETE语句定义了触发器t1，而子表的部门编号（did）字段定义了外键约束引用了父表部门表（t_department）的主键列部门编号（did），并且该外键加了“ON DELETE SET NULL”子句，那么如果此时删除父表部门表（t_department）在子表员工表（t_employee）有匹配记录的部门记录时，会引起子表员工表（t_employee）匹配记录的部门编号（did）修改为NULL，但是此时不会激活触发器t1。只有直接对子表员工表（t_employee）执行DELETE语句时才会激活触发器t1。



### MySQL8其它新特性

  MySQL从5.7版本直接跳跃发布了8.0版本 ，可见这是一个令人兴奋的里程碑版本。MySQL 8版本在功能上做了显著的改进与增强，开发者对MySQL的源代码进行了重构，最突出的一点是多MySQL Optimizer优化器进行了改进。不仅在速度上得到了改善，还为用户带来了更好的性能和更棒的体验。

#### MySQL8.0 新增特性

  **1、更简便的NoSQL支持 NoSQL泛指非关系型数据库和数据存储**。

  随着互联网平台的规模飞速发展，传统的关系型数据库已经越来越不能满足需求。从5.6版本开始，MySQL就开始支持简单的NoSQL存储功能。MySQL 8对这一功能做了优化，以更灵活的方式实现NoSQL功能，不再依赖模式（schema）。

   **2、更好的索引** 

  在查询中，正确地使用索引可以提高查询的效率。MySQL 8中新增了 **隐藏索引** 和 **降序索引** 。隐藏索引可以用来测试去掉索引对查询性能的影响。在查询中混合存在多列索引时，使用降序索引可以提高查询的性能。

  **3.更完善的JSON支持**

  MySQL从5.7开始支持原生JSON数据的存储，MySQL 8对这一功能做了优化，增加了聚合函数 `JSON_ARRAYAGG()` 和 `JSON_OBJECTAGG()` ，将参数聚合为JSON数组或对象，新增了行内操作符 ->>，是列路径运算符 ->的增强，对JSON排序做了提升，并优化了JSON的更新操作。

  **4、安全和账户管理**

   MySQL 8中新增了` caching_sha2_password` 授权插件、角色、密码历史记录和FIPS模式支持，这些特性提高了数据库的安全性和性能，使数据库管理员能够更灵活地进行账户管理工作。

  **5、InnoDB的变化** 

  `InnoDB是MySQL默认的存储引擎` ，是事务型数据库的首选引擎，支持事务安全表（ACID），支持行锁定和外键。在MySQL 8 版本中，InnoDB在自增、索引、加密、死锁、共享锁等方面做了大量的 `改进和优化` ，并且支持原子数据定义语言（DDL），提高了数据安全性，对事务提供更好的支持。

  **6、数据字典** 

  在之前的MySQL版本中，字典数据都存储在元数据文件和非事务表中。从MySQL 8开始新增了事务数据字典，在这个字典里存储着数据库对象信息，这些数据字典存储在内部事务表中。

  **7、原子数据定义语句** 

  MySQL 8开始支持原子数据定义语句（Automic DDL），即 原子DDL 。目前，只有InnoDB存储引擎支持原子DDL。原子数据定义语句（DDL）将与DDL操作相关的数据字典更新、存储引擎操作、二进制日志写入结合到一个单独的原子事务中，这使得即使服务器崩溃，事务也会提交或回滚。使用支持原子操作的存储引擎所创建的表，在执行DROP TABLE、CREATE TABLE、ALTER TABLE、RENAME TABLE、TRUNCATE TABLE、CREATE TABLESPACE、DROP TABLESPACE等操作时，都支持原子操作，即事务要么完全操作成功，要么失败后回滚，不再进行部分提交。 对于从MySQL 5.7复制到MySQL 8版本中的语句，可以添加 `IF EXISTS` 或 `IF NOT EXISTS` 语句来避免发生错误。

  **8、资源管理** 

  MySQL 8开始支持创建和管理资源组，允许将服务器内运行的线程分配给特定的分组，以便线程根据组内可用资源执行。组属性能够控制组内资源，启用或限制组内资源消耗。数据库管理员能够根据不同的工作负载适当地更改这些属性。 目前，CPU时间是可控资源，由“虚拟CPU”这个概念来表示，此术语包含CPU的核心数，超线程，硬件线程等等。服务器在启动时确定可用的虚拟CPU数量。拥有
对应权限的数据库管理员可以将这些CPU与资源组关联，并为资源组分配线程。 资源组组件为MySQL中的资源组管理提供了SQL接口。资源组的属性用于定义资源组。MySQL中存在两个默认组，系统组和用户组，默认的组不能被删除，其属性也不能被更改。对于用户自定义的组，资源组创建时可初始化所有的属性，除去名字和类型，其他属性都可在创建之后进行更改。 在一些平台下，或进行了某些MySQL的配置时，资源管理的功能将受到限制，甚至不可用。例如，如果安装了线程池插件，或者使用的是macOS系统，资源管理将处于不可用状态。在FreeBSD和Solaris系统中，资源线程优先级将失效。在Linux系统中，只有配置了CAP_SYS_NICE属性，资源管理优先级才能发挥作用。

  **9、字符集支持** 

  MySQL 8中默认的字符集由 latin1 更改为 utf8mb4 ，并首次增加了日语所特定使用的集合，utf8mb4_ja_0900_as_cs。
 **10、优化器增强** 

  MySQL优化器开始支持隐藏索引和降序索引。隐藏索引不会被优化器使用，验证索引的必要性时不需要删除索引，先将索引隐藏，如果优化器性能无影响就可以真正地删除索引。降序索引允许优化器对多个列进行排序，并且允许排序顺序不一致。
  **11、公用表表达式**

  公用表表达式（Common Table Expressions）简称为CTE，MySQL现在支持递归和非递归两种形式的CTE。CTE通过在SELECT语句或其他特定语句前 `使用WITH语句对临时结果集` 进行命名。
基础语法如下：

```mysql
WITH cte_name (col_name1,col_name2 ...) AS (Subquery)
SELECT * FROM cte_name;
```

  Subquery代表子查询，子查询前使用WITH语句将结果集命名为cte_name，在后续的查询中即可使用cte_name进行查询。
  **12、窗口函数** 

  MySQL 8开始支持窗口函数。在之前的版本中已存在的大部分 `聚合函数` 在MySQL 8中也可以作为窗口函数来使用。

| 函数名称           | 描述                          |
| -------------- | --------------------------- |
| CUME_DIST()    | 累计的分布值                      |
| DENSE_RANK()   | 对当前记录不间断排序                  |
| FIRST_VALUE()  | 返回窗口首行记录的对应字段值              |
| LAG()          | 返回对应字段的前N行记录                |
| LAST_VALUE()   | 返回窗口尾行记录的对应字段值              |
| LEAD()         | 返回对应字段的后N行记录                |
| NTH_VALUE()    | 返回第N条记录对应的字段值               |
| NTILE()        | 将区划分为N组，并返回组的数量             |
| PERCENT_RANK() | 返回0到1之间的小数，表示某个字段值在数据区分中的排行 |
| RANK()         | 返回分区内每条记录对应的排行              |
| ROW_NUMBER()   | 返回第一条记录对应的序号，且不重复           |

  **13、正则表达式支持** 

  MySQL在8.0.4以后的版本中采用支持Unicode的国际化组件库实现正则表达式操作，这种方式不仅能提供完全的Unicode支持，而且是多字节安全编码。MySQL增加了REGEXP_LIKE()、EGEXP_INSTR()、REGEXP_REPLACE()和 REGEXP_SUBSTR()等函数来提升性能。另外，regexp_stack_limit和regexp_time_limit 系统变量能够通过匹配引擎来控制资源消耗。

  **14.内部临时表** 

  `TempTable存储引擎取代MEMORY存储引擎成为内部临时表的默认存储引擎 `。TempTable存储引擎为VARCHAR和VARBINARY列提供高效存储。internal_tmp_mem_storage_engine会话变量定义了内部临时表的存储引擎，可选的值有两个，TempTable和MEMORY，其中TempTable为默认的存储引擎。temptable_max_ram系统配置项定义了TempTable存储引擎可使用的最大内存数量。
  **15.日志记录** 

  在MySQL 8中错误日志子系统由一系列MySQL组件构成。这些组件的构成由系统变量
log_error_services来配置，能够实现日志事件的过滤和写入。

  **16.备份锁** 

  新的备份锁允许在线备份期间执行数据操作语句，同时阻止可能造成快照不一致的操作。新备份锁由 LOCK INSTANCE FOR BACKUP 和 UNLOCK INSTANCE 语法提供支持，执行这些操作需要备份管理员特权。
  **17.增强的MySQL复制**

  MySQL 8复制支持对 `JSON文档` 进行部分更新的 `二进制日志记录` ，该记录 `使用紧凑的二进制格式 `，从而节省记录完整JSON文档的空间。当使用基于语句的日志记录时，这种紧凑的日志记录会自动完成，并且可以通过将新的binlog_row_value_options系统变量值设置为PARTIAL_JSON来启用。

#### MySQL8.0移除的旧特性

  在MySQL 5.7版本上开发的应用程序如果使用了MySQL8.0 移除的特性，语句可能会失败，或者产生不同的执行结果。为了避免这些问题，对于使用了移除特性的应用，应当尽力修正避免使用这些特性，并尽可能使用替代方法。 

  1、 **查询缓存** `查询缓存已被移除 `，删除的项有： 

**（1）语句**：FLUSH QUERY CACHE和RESET QUERYCACHE。 

**（2）系统变量**：query_cache_limit、query_cache_min_res_unit、query_cache_size、query_cache_type、query_cache_wlock_invalidate。 

**（3）状态变量**：Qcache_free_blocks、Qcache_free_memory、Qcache_hits、Qcache_inserts、Qcache_lowmem_prunes、Qcache_not_cached、Qcache_queries_in_cache、Qcache_total_blocks。 

**（4）线程状态**：checking privileges on cached query、checking query cache for query、invalidating query cache entries、sending cached result to client、storing result in query cache、waiting for query cache lock。

  **2、加密相关** 

  删除的加密相关的内容有：ENCODE()、DECODE()、ENCRYPT()、DES_ENCRYPT()和DES_DECRYPT()函数，配置项des-key-file，系统变量have_crypt，FLUSH语句的DES_KEY_FILE选项，HAVE_CRYPT CMake选项。 对于移除的ENCRYPT()函数，考虑使用SHA2()替代，对于其他移除的函数，使用AES_ENCRYPT()和AES_DECRYPT()替代。
  **3、空间函数相关** 

  在MySQL 5.7版本中，多个空间函数已被标记为过时。这些过时函数在MySQL 8中都已被移除，只保留了对应的ST_和MBR函数。
  **4、\N和NULL**

  在SQL语句中，解析器不再将\N视为NULL，所以在SQL语句中应使用NULL代替\N。这项变化不会影响使用LOAD DATA INFILE或者SELECT...INTO OUTFILE操作文件的导入和导出。在这类操作中，NULL仍等同于\N。

  **5、mysql_install_db** 

  在MySQL分布中，已移除了mysql_install_db程序，数据字典初始化需要调用带着--initialize或者--initialize-insecure选项的mysqld来代替实现。另外，--bootstrap和INSTALL_SCRIPTDIRCMake也已被删除。

  **6、通用分区处理程序** 

  通用分区处理程序已从MySQL服务中被移除。为了实现给定表分区，表所使用的存储引擎需要自有的分区处理程序。 提供本地分区支持的MySQL存储引擎有两个，即InnoDB和NDB，而在MySQL 8中只支持InnoDB。
  **7、系统和状态变量信息** 

  在INFORMATION_SCHEMA数据库中，对系统和状态变量信息不再进行维护。GLOBAL_VARIABLES、SESSION_VARIABLES、GLOBAL_STATUS、SESSION_STATUS表都已被删除。另外，系统变量show_compatibility_56也已被删除。被删除的状态变量有Slave_heartbeat_period、Slave_last_heartbeat,Slave_received_heartbeats、Slave_retried_transactions、Slave_running。以上被删除的内容都可使用性能模式中对应的内容进行替代。
  **8、mysql_plugin工具** 

  mysql_plugin工具用来配置MySQL服务器插件，现已被删除，可使用--plugin-load或--plugin-load-add选项在服务器启动时加载插件或者在运行时使用INSTALL PLUGIN语句加载插件来替代该工具。

#### 新特性1：窗口函数

##### 使用窗口函数前后对比

  假设我现在有这样一个数据表，它显示了某购物网站在每个城市每个区的销售额：

```mysql
CREATE TABLE sales(
    id INT PRIMARY KEY AUTO_INCREMENT,
    city VARCHAR(15),
    county VARCHAR(15),
    sales_value DECIMAL
);

INSERT INTO sales(city,county,sales_value)
VALUES
('北京','海淀',10.00),
('北京','朝阳',20.00),
('上海','黄埔',30.00),
('上海','长宁',10.00);
```

  现在计算这个网站在每个城市的销售总额、在全国的销售总额、每个区的销售额占所在城市销售额中的比率，以及占总销售额中的比率。
  如果用分组和聚合函数，就需要分好几步来计算。
  第一步，计算总销售金额，并存入临时表 a：

```mysql
CREATE TEMPORARY TABLE a -- 创建临时表
SELECT SUM(sales_value) AS sales_value -- 计算总计金额
FROM sales;
```

  查看一下临时表 a ：

```mysql
SELECT * FROM a;
```

  第二步，计算每个城市的销售总额并存入临时表 b：

```mysql
CREATE TEMPORARY TABLE b -- 创建临时表
SELECT city,SUM(sales_value) AS sales_value -- 计算城市销售合计
FROM sales
GROUP BY city;
```

  查看临时表 b ：

```mysql
SELECT * FROM b;
```

  第三步，计算各区的销售占所在城市的总计金额的比例，和占全部销售总计金额的比例。我们可以通过下面的连接查询获得需要的结果：

```mysql
SELECT s.city AS 城市,s.county AS 区,s.sales_value AS 区销售额,
b.sales_value AS 市销售额,s.sales_value/b.sales_value AS 市比率,
a.sales_value AS 总销售额,s.sales_value/a.sales_value AS 总比率
FROM sales s
JOIN b ON (s.city=b.city) -- 连接市统计结果临时表
JOIN a -- 连接总计金额临时表
ORDER BY s.city,s.county;
```

  结果显示：市销售金额、市销售占比、总销售金额、总销售占比都计算出来了。
  同样的查询，如果用窗口函数，就简单多了。我们可以用下面的代码来实现：

```mysql
SELECT city AS 城市,county AS 区,sales_value AS 区销售额,
SUM(sales_value) OVER(PARTITION BY city) AS 市销售额, -- 计算市销售额
sales_value/SUM(sales_value) OVER(PARTITION BY city) AS 市比率,
SUM(sales_value) OVER() AS 总销售额, -- 计算总销售额
sales_value/SUM(sales_value) OVER() AS 总比率
FROM sales
ORDER BY city,county;
```

  结果显示，我们得到了与上面那种查询同样的结果。
  使用窗口函数，只用了一步就完成了查询。而且，由于没有用到临时表，执行的效率也更高了。很显
然，**在这种需要用到分组统计的结果对每一条记录进行计算的场景下，使用窗口函数更好**。

##### 窗口函数分类

  MySQL从8.0版本开始支持窗口函数。窗口函数的作用类似于在查询中对数据进行分组，不同的是，分组操作会把分组的结果聚合成一条记录，而窗口函数是将结果置于每一条数据记录中。
  窗口函数可以分为 `静态窗口函数` 和 `动态窗口函数` 。

* 静态窗口函数的窗口大小是固定的，不会因为记录的不同而不同；
* 动态窗口函数的窗口大小会随着记录的不同而变化。

  MySQL官方网站窗口函数的网址为https://dev.mysql.com/doc/refman/8.0/en/window-function-descriptions.html#function_row-number。
  窗口函数总体上可以分为序号函数、分布函数、前后函数、首尾函数和其他函数，如下表：

| 函数分类 | 函数                 | 函数说明                      |
| ---- | ------------------ | ------------------------- |
| 序号函数 | ROW_NUMBER()       | 顺序排序                      |
| 序号函数 | RANK()             | 并列排序，会跳过重复的序号，比如序号为1、1、3  |
| 序号函数 | DENSE_RANK()       | 并列排序，不会跳过重复的序号，比如序号为1、1、2 |
| 分布函数 | PERCENT_RANK()     | 等级值百分比                    |
| 分布函数 | CUME_DIST()        | 累积分布值                     |
| 前后函数 | LAG(expr, n)       | 返回当前行的前n行的expr的值          |
| 前后函数 | LEAD(expr, n)      | 返回当前行的后n行的expr的值          |
| 首尾函数 | FIRST_VALUE(expr)  | 返回第一个expr的值               |
| 首尾函数 | LAST_VALUE(expr)   | 返回最后一个expr的值              |
| 其他函数 | NTH_VALUE(expr, n) | 返回第n个expr的值               |
| 其他函数 | NTILE(n)           | 将区分中的有序数据分为n个桶，记录桶编号      |

##### 语法结构

  窗口函数的语法结构是：

```mysql
函数 OVER（[PARTITION BY 字段名 ORDER BY 字段名 ASC|DESC]）
```

  或者是：

```mysql
函数 OVER 窗口名 … WINDOW 窗口名 AS （[PARTITION BY 字段名 ORDER BY 字段名 ASC|DESC]）
```

* OVER 关键字指定函数窗口的范围。
  * 如果省略后面括号中的内容，则窗口会包含满足WHERE条件的所有记录，窗口函数会基于所有满足WHERE条件的记录进行计算。
  * 如果OVER关键字后面的括号不为空，则可以使用如下语法设置窗口。
* 窗口名：为窗口设置一个别名，用来标识窗口。
* PARTITION BY子句：指定窗口函数按照哪些字段进行分组。分组后，窗口函数可以在每个分组中分别执行。
* ORDER BY子句：指定窗口函数按照哪些字段进行排序。执行排序操作使窗口函数按照排序后的数据记录的顺序进行编号。
* FRAME子句：为分区中的某个子集定义规则，可以用来作为滑动窗口使用。

##### 分类讲解

###### 序号函数

**1．ROW_NUMBER()函数**

  ROW_NUMBER()函数能够对数据中的序号进行顺序显示。
  举例：查询 goods 数据表中每个商品分类下价格降序排列的各个商品信息。

```mysql
SELECT ROW_NUMBER() OVER(PARTITION BY category_id ORDER BY price DESC) AS
row_num, id, category_id, category, NAME, price, stock
FROM goods;
```

  举例：查询 goods 数据表中每个商品分类下价格最高的3种商品信息。

```mysql
SELECT *
FROM (
  SELECT ROW_NUMBER() OVER(PARTITION BY category_id ORDER BY price DESC) AS
row_num, id, category_id, category, NAME, price, stock
FROM goods) t
WHERE row_num <= 3;
```

  在名称为“女装/女士精品”的商品类别中，有两款商品的价格为89.90元，分别是卫衣和牛仔裤。两款商品的序号都应该为2，而不是一个为2，另一个为3。此时，可以使用RANK()函数和DENSE_RANK()函数解决。

**2．RANK()函数**

  使用RANK()函数能够对序号进行并列排序，并且会跳过重复的序号，比如序号为1、1、3。
  举例：使用RANK()函数获取 goods 数据表中各类别的价格从高到低排序的各商品信息。

```mysql
SELECT RANK() OVER(PARTITION BY category_id ORDER BY price DESC) AS row_num,
id, category_id, category, NAME, price, stock
FROM goods;
```

  举例：使用RANK()函数获取 goods 数据表中类别为“女装/女士精品”的价格最高的4款商品信息。

```mysql
SELECT *
FROM(
   SELECT RANK() OVER(PARTITION BY category_id ORDER BY price DESC) AS row_num, id, category_id, category, NAME, price, stock
FROM goods) t
WHERE category_id = 1 AND row_num <= 4;
```

  可以看到，使用RANK()函数得出的序号为1、2、2、4，相同价格的商品序号相同，后面的商品序号是不连续的，跳过了重复的序号。

**3．DENSE_RANK()函数**

  DENSE_RANK()函数对序号进行并列排序，并且不会跳过重复的序号，比如序号为1、1、2。
  举例：使用DENSE_RANK()函数获取 goods 数据表中各类别的价格从高到低排序的各商品信息。

```mysql
SELECT DENSE_RANK() OVER(PARTITION BY category_id ORDER BY price DESC) AS
row_num, id, category_id, category, NAME, price, stock
FROM goods;
```

  举例：使用DENSE_RANK()函数获取 goods 数据表中类别为“女装/女士精品”的价格最高的4款商品信息。

```mysql
SELECT *
  FROM(
SELECT DENSE_RANK() OVER(PARTITION BY category_id ORDER BY price DESC) AS
row_num, id, category_id, category, NAME, price, stock
FROM goods) t
WHERE category_id = 1 AND row_num <= 3;
```

  可以看到，使用DENSE_RANK()函数得出的行号为1、2、2、3，相同价格的商品序号相同，后面的商品序号是连续的，并且没有跳过重复的序号。

###### 分布函数

**1．PERCENT_RANK()函数**

  PERCENT_RANK()函数是等级值百分比函数。按照如下方式进行计算。

```mysql
(rank - 1) / (rows - 1)
```

  其中，rank的值为使用RANK()函数产生的序号，rows的值为当前窗口的总记录数。
  举例：计算 goods 数据表中名称为“女装/女士精品”的类别下的商品的PERCENT_RANK值。

```mysql
# 写法一：
SELECT RANK() OVER (PARTITION BY category_id ORDER BY price DESC) AS r,
PERCENT_RANK() OVER (PARTITION BY category_id ORDER BY price DESC) AS pr,
id, category_id, category, NAME, price, stock
FROM goods
WHERE category_id = 1;

# 写法二
SELECT RANK() OVER w AS r,
PERCENT_RANK() OVER w AS pr,
id, category_id, category, NAME, price, stock
FROM goods
WHERE category_id = 1 WINDOW w AS (PARTITION BY category_id ORDER BY price
DESC);
```

**2．CUME_DIST()函数**
  CUME_DIST()函数主要用于查询小于或等于某个值的比例。
  举例：查询goods数据表中小于或等于当前价格的比例。

```mysql
SELECT CUME_DIST() OVER(PARTITION BY category_id ORDER BY price ASC) AS cd,
id, category, NAME, price
FROM goods;
```

###### 前后函数

**1．LAG(expr,n)函数**
  LAG(expr,n)函数返回当前行的前n行的expr的值。
  举例：查询goods数据表中前一个商品价格与当前商品价格的差值。

```mysql
SELECT id, category, NAME, price, pre_price, price - pre_price AS diff_price
  FROM (
SELECT id, category, NAME, price,LAG(price,1) OVER w AS pre_price
FROM goods
WINDOW w AS (PARTITION BY category_id ORDER BY price)) t;
```

**2．LEAD(expr,n)函数**
  LEAD(expr,n)函数返回当前行的后n行的expr的值。
  举例：查询goods数据表中后一个商品价格与当前商品价格的差值。

```mysql
SELECT id, category, NAME, behind_price, price,behind_price - price AS
diff_price
FROM(
SELECT id, category, NAME, price,LEAD(price, 1) OVER w AS behind_price
FROM goods WINDOW w AS (PARTITION BY category_id ORDER BY price)) t;
```

###### 首尾函数

**1．FIRST_VALUE(expr)函数**
​    FIRST_VALUE(expr)函数返回第一个expr的值。
​    举例：按照价格排序，查询第1个商品的价格信息。

```mysql
SELECT id, category, NAME, price, stock,FIRST_VALUE(price) OVER w AS
first_price
FROM goods WINDOW w AS (PARTITION BY category_id ORDER BY price);
```

**2．LAST_VALUE(expr)函数**
  LAST_VALUE(expr)函数返回最后一个expr的值。
  举例：按照价格排序，查询最后一个商品的价格信息。

```mysql
 SELECT id, category, NAME, price, stock,LAST_VALUE(price) OVER w AS last_price
FROM goods WINDOW w AS (PARTITION BY category_id ORDER BY price);
```

###### 其他函数

**1．NTH_VALUE(expr,n)函数**
  NTH_VALUE(expr,n)函数返回第n个expr的值。
  举例：查询goods数据表中排名第2和第3的价格信息。

```mysql
SELECT id, category, NAME, price,NTH_VALUE(price,2) OVER w AS second_price,
NTH_VALUE(price,3) OVER w AS third_price
FROM goods WINDOW w AS (PARTITION BY category_id ORDER BY price);
```

**2．NTILE(n)函数**
  NTILE(n)函数将分区中的有序数据分为n个桶，记录桶编号。
  举例：将goods表中的商品按照价格分为3组。

```mysql
SELECT NTILE(3) OVER w AS nt,id, category, NAME, price
FROM goods WINDOW w AS (PARTITION BY category_id ORDER BY price);
```

##### 小 结

  窗口函数的特点是可以分组，而且可以在分组内排序。另外，窗口函数不会因为分组而减少原表中的行数，这对我们在原表数据的基础上进行统计和排序非常有用。

#### 新特性2：公用表表达式

  公用表表达式（或通用表表达式）简称为CTE（Common Table Expressions）。CTE是一个命名的临时结果集，作用范围是当前语句。CTE可以理解成一个可以复用的子查询，当然跟子查询还是有点区别的，CTE可以引用其他CTE，但子查询不能引用其他子查询。所以，可以考虑代替子查询。

  依据语法结构和执行方式的不同，公用表表达式分为 `普通公用表表达式 `和 `递归公用表表达式` 2 种。

##### 普通公用表表达式

  普通公用表表达式的语法结构是：

```mysql
WITH CTE名称
AS （子查询）
SELECT|DELETE|UPDATE 语句;
```

  普通公用表表达式类似于子查询，不过，跟子查询不同的是，它可以被多次引用，而且可以被其他的普通公用表表达式所引用。
  举例：查询员工所在的部门的详细信息。

```mysql
SELECT * FROM departments
WHERE department_id IN (
              SELECT DISTINCT department_id
              FROM employees
              );
```

  这个查询也可以用普通公用表表达式的方式完成：

```mysql
WITH emp_dept_id
AS (SELECT DISTINCT department_id FROM employees)
SELECT *
FROM departments d JOIN emp_dept_id e
ON d.department_id = e.department_id;
```

  例子说明，公用表表达式可以起到子查询的作用。以后如果遇到需要使用子查询的场景，你可以在查询之前，先定义公用表表达式，然后在查询中用它来代替子查询。而且，跟子查询相比，公用表表达式有一个优点，就是定义过公用表表达式之后的查询，可以像一个表一样多次引用公用表表达式，而子查询则不能。

##### 递归公用表表达式

  递归公用表表达式也是一种公用表表达式，只不过，除了普通公用表表达式的特点以外，它还有自己的特点，就是可以**调用自己**。它的语法结构是：

```mysql
WITH RECURSIVE
CTE名称 AS （子查询）
SELECT|DELETE|UPDATE 语句;
```

  递归公用表表达式由 2 部分组成，分别是种子查询和递归查询，中间通过关键字 UNION [ALL]进行连接。**这里的种子查询，意思就是获得递归的初始值**。这个查询只会运行一次，以创建初始数据集，之后递归查询会一直执行，直到没有任何新的查询数据产生，递归返回。
  案例：针对于我们常用的employees表，包含employee_id，last_name和manager_id三个字段。如果a是b的管理者，那么，我们可以把b叫做a的下属，如果同时b又是c的管理者，那么c就是b的下属，是a的下属。
  下面我们尝试用查询语句列出所有具有下下属身份的人员信息。
  如果用我们之前学过的知识来解决，会比较复杂，至少要进行 4 次查询才能搞定：

* 第一步，先找出初代管理者，就是不以任何别人为管理者的人，把结果存入临时表；
* 第二步，找出所有以初代管理者为管理者的人，得到一个下属集，把结果存入临时表；
* 第三步，找出所有以下属为管理者的人，得到一个下下属集，把结果存入临时表。
* 第四步，找出所有以下下属为管理者的人，得到一个结果集。

  如果第四步的结果集为空，则计算结束，第三步的结果集就是我们需要的下下属集了，否则就必须继续进行第四步，一直到结果集为空为止。比如上面的这个数据表，就需要到第五步，才能得到空结果集。而且，最后还要进行第六步：把第三步和第四步的结果集合并，这样才能最终获得我们需要的结果集。

  如果用递归公用表表达式，就非常简单了。我介绍下具体的思路。

* 用递归公用表表达式中的种子查询，找出初代管理者。字段 n 表示代次，初始值为 1，表示是第一代管理者。
* 用递归公用表表达式中的递归查询，查出以这个递归公用表表达式中的人为管理者的人，并且代次的值加 1。直到没有人以这个递归公用表表达式中的人为管理者了，递归返回。
* 在最后的查询中，选出所有代次大于等于 3 的人，他们肯定是第三代及以上代次的下属了，也就是下下属了。这样就得到了我们需要的结果集。

  这里看似也是 3 步，实际上是一个查询的 3 个部分，只需要执行一次就可以了。而且也不需要用临时表保存中间结果，比刚刚的方法简单多了。

```mysql
WITH RECURSIVE cte
AS
(
SELECT employee_id,last_name,manager_id,1 AS n FROM employees WHERE employee_id = 100
-- 种子查询，找到第一代领导
UNION ALL
SELECT a.employee_id,a.last_name,a.manager_id,n+1 FROM employees AS a JOIN cte
ON (a.manager_id = cte.employee_id) -- 递归查询，找出以递归公用表表达式的人为领导的人
)
SELECT employee_id,last_name FROM cte WHERE n >= 3;
```

  总之，递归公用表表达式对于查询一个有共同的根节点的树形结构数据，非常有用。它可以不受层级的限制，轻松查出所有节点的数据。如果用其他的查询方式，就比较复杂了。

##### 小 结

  公用表表达式的作用是可以替代子查询，而且可以被多次引用。递归公用表表达式对查询有一个共同根节点的树形结构数据非常高效，可以轻松搞定其他查询方式难以处理的查询。



### Linux下MySQL的安装与使用

#### 安装前说明

##### Linux系统及工具的准备

* 安装并启动好两台虚拟机： CentOS 7
  * 掌握克隆虚拟机的操作
    * mac地址
    * 主机名
    * ip地址
    * UUID
* 安装有 Xshell 和 Xftp 等访问CentOS系统的工具
* CentOS6和CentOS7在MySQL的使用中的区别

```mysql
1. 防火墙：6是iptables，7是firewalld

2. 启动服务的命令：6是service，7是systemctl
```

##### 查看是否安装过MySQL

* 如果你是用rpm安装, 检查一下RPM PACKAGE：

```bash
rpm -qa | grep -i mysql # -i 忽略大小写
```

* 检查mysql service：

```bash
systemctl status mysqld.service
```

* 如果存在mysql-libs的旧版本包，使用`rpm -qa | grep -i mysql`会列出所有MySQL的包
* 如果不存在mysql-libs的版本，使用`rpm -qa | grep -i mysql`显示为空。

##### MySQL的卸载

**1.关闭 mysql 服务**

```bash
systemctl stop mysqld.service
```

**2.查看当前 mysql 安装状况**

```bash
rpm -qa | grep -i mysql

# 或

yum list installed | grep mysql
```

 **3.卸载上述命令查询出的已安装程序**

```bash
yum remove mysql-xxx mysql-xxx mysql-xxx mysqk-xxxx
```

  务必卸载干净，反复执行` rpm -qa | grep -i mysql `确认是否有卸载残留

**4.删除 mysql 相关文件**

* 查找相关文件

```bash
find / -name mysql
```

* 删除上述命令查找出的相关文件

```bash
rm -rf xxx
```

**5.删除 my.cnf**

```bash
rm -rf /etc/my.cnf
```

#### MySQL的Linux版安装

#####  MySQL的4大版本

> >MySQL Community Server 社区版本，开源免费，自由下载，但不提供官方技术支持，适用于大多数普通用户。
> >
> >MySQL Enterprise Edition 企业版本，需付费，不能在线下载，可以试用30天。提供了更多的功能和更完备的技术支持，更适合于对数据库的功能和可靠性要求较高的企业客户。
> >
> >MySQL Cluster 集群版，开源免费。用于架设集群服务器，可将几个MySQL Server封装成一个Server。需要在社区版或企业版的基础上使用。
> >
> >MySQL Cluster CGE 高级集群版，需付费。

  此外，官方还提供了 MySQL Workbench （GUITOOL）一款专为MySQL设计的 ER/数据库建模工具 。它是著名的数据库设计工具DBDesigner4的继任者。MySQLWorkbench又分为两个版本，分别是 社区版（MySQL Workbench OSS）、 商用版 （MySQL WorkbenchSE）。

##### 下载MySQL指定版本

**1.下载地址**

  官网：https://www.mysql.com

**2.打开官网，点击DOWNLOADS**

  然后，点击 `MySQL Community(GPL) Downloads`

**3.点击 MySQL Community Server**

  选择MySQL社区版本

**4.在General Availability(GA) Releases中选择适合的版本**

* 如果安装Windows 系统下MySQL ，推荐下载 `MSI安装程序` ；点击 `Go to Download Page` 进行下载即可
* Windows下的MySQL安装有两种安装程序
  * `mysql-installer-web-community-8.0.25.0.msi` 下载程序大小：2.4M；安装时需要联网安装组件。
  * `mysql-installer-community-8.0.25.0.msi` 下载程序大小：435.7M；安装时离线安装即可。推荐。

**5. Linux系统下安装MySQL的几种方式**
**5.1 Linux系统下安装软件的常用三种方式：**
**方式1：rpm命令**

  使用rpm命令安装扩展名为".rpm"的软件包

**方式2：yum命令**
  需联网，从 互联网获取 的yum源，直接使用yum命令安装。

**方式3：编译安装源码包**
  针对 tar.gz 这样的压缩格式，要用tar命令来解压；如果是其它压缩格式，就使用其它命令。
**5.2 Linux系统下安装MySQL，官方给出多种安装方式**

| 安装方式           | 特点                         |
| -------------- | -------------------------- |
| rpm            | 安装简单，灵活性差，无法灵活选择版本、升级      |
| rpm repository | 安装包极小，版本安装简单灵活，升级方便，需要联网安装 |
| 通用二进制包         | 安装比较复杂，灵活性高，平台通用性好         |
| 源码包            | 安装最复杂，时间长，参数设置灵活，性能好       |

* 这里不能直接选择CentOS 7系统的版本，所以选择与之对应的 Red Hat Enterprise Linux
* https://downloads.mysql.com/archives/community/ 直接点Download下载RPM Bundle全量包。包括了所有下面的组件。不需要一个一个下载了。

**6.下载的tar包，用压缩工具打开**

  解压后rpm安装包 ，需要安装以下包

```bash
mysql-community-common-8.0.25-1.el7.x86_64.rpm
mysql-community-client-plugins-8.0.25-1.el7.x86_64.rpm
mysql-community-libs-8.0.25-1.el7.x86_64.rpm
mysql-community-client-8.0.25-1.el7.x86_64.rpm
mysql-community-server-8.0.25-1.el7.x86_64.rpm
```

##### CentOS7下检查MySQL依赖

**1.检查/tmp临时目录权限（必不可少）**

  由于mysql安装过程中，会通过mysql用户在/tmp目录下新建tmp_db文件，所以请给/tmp较大的权限。执行 ：

```bash
chmod -R 777 /tmp
```

**2.安装前，检查依赖**

```bash
rpm -qa|grep libaio
```

* 如果存在libaio包如下：

```bash
libao-0.3.109-13.e17.x86_64
```

 

```bash
rpm -qa|grep net-tools
```

* 如果存在net-tools包如下：

```bash
net-tools-2.0-0.22.20131004git.e17.x86_64
```

  如果不存在需要到centos安装盘里进行rpm安装。安装linux如果带图形化界面，这些都是安装好
的。

##### CentOS7下MySQL安装过程

**1.将安装程序拷贝到/opt目录下**

  在mysql的安装文件目录下执行：（必须按照顺序执行）

```bash
rpm -ivh mysql-community-common-8.0.25-1.el7.x86_64.rpm
rpm -ivh mysql-community-client-plugins-8.0.25-1.el7.x86_64.rpm
rpm -ivh mysql-community-libs-8.0.25-1.el7.x86_64.rpm
rpm -ivh mysql-community-client-8.0.25-1.el7.x86_64.rpm
rpm -ivh mysql-community-server-8.0.25-1.el7.x86_64.rpm
```

* 注意: 如在检查工作时，没有检查mysql依赖环境在安装mysql-community-server会报错
* rpm 是Redhat Package Manage缩写，通过RPM的管理，用户可以把源代码包装成以rpm为扩展名的文件形式，易于安装。
* -i , --install 安装软件包
* -v , --verbose 提供更多的详细信息输出
* -h , --hash 软件包安装的时候列出哈希标记 (和 -v 一起使用效果更好)，展示进度条

**2.安装过程**

  安装过程中可能的报错信息：

```mysql
xx 被 xx 取代
```

> >一个命令：**yum remove mysql-libs** 解决，清除之前安装过的依赖即可

**3.查看MySQL版本**

  执行如下命令，如果成功表示安装mysql成功。类似java -version如果打出版本等信息

```bash
mysql --version
#或
mysqladmin --version
```

  执行如下命令，查看是否安装成功。需要增加 -i 不用去区分大小写，否则搜索不到。

```bash
rpm -qa|grep -i mysql
```

**4.服务的初始化**

  为了保证数据库目录与文件的所有者为 mysql 登录用户，如果你是以 root 身份运行 mysql 服务，需要执行下面的命令初始化：

```bash
mysqld --initialize --user=mysql
```

  说明： --initialize 选项默认以“安全”模式来初始化，则会为 root 用户生成一个密码并将 `该密码标记为过期` ，登录后你需要设置一个新的密码。生成的 `临时密码` 会往日志中记录一份。
查看密码：

```bash
cat /var/log/mysqld.log
```

  root@localhost: 后面就是初始化的密码

**5.启动MySQL，查看状态**

```bash
#加不加.service后缀都可以
启动：systemctl start mysqld.service
关闭：systemctl stop mysqld.service
重启：systemctl restart mysqld.service
查看状态：systemctl status mysqld.service
```

> > mysqld 这个可执行文件就代表着 MySQL 服务器程序，运行这个可执行文件就可以直接启动一个服务器进程。

  查看进程：

```bash
ps -ef | grep -i mysql
```

**6.查看MySQL服务是否自启动**

```bash
systemctl list-unit-files|grep mysqld.service
```

  默认是enabled。

* 如不是enabled可以运行如下命令设置自启动

  ```bash
  systemctl enable mysqld.service
  ```

* 如果希望不进行自启动，运行如下命令设置

  ```bash
  systemctl disable mysqld.service
  ```

#### MySQL登录

##### 首次登录

  通过 `mysql -hlocalhost -P3306 -uroot -p` 进行登录，在Enter password：录入初始化密码

##### 修改密码

* 因为初始化密码默认是过期的，所以查看数据库会报错

* 修改密码：

  ```mysql
  ALTER USER 'root'@'localhost' IDENTIFIED BY 'new_password'
  ```

* 5.7版本之后（不含5.7），mysql加入了全新的密码安全机制。设置新密码太简单会报错。

* 改为更复杂的密码规则之后，设置成功，可以正常使用数据库了

##### 设置远程登录

**1.当前问题**

  在用SQLyog或Navicat中配置远程连接Mysql数据库时遇到如下报错信息，这是由于Mysql配置了不支持远程连接引起的。

**2.确认网络**

  在远程机器上使用ping ip地址 `保证网络畅通`

  在远程机器上使用telnet命令` 保证端口号开放 `访问

```bash
telnet ip地址 端口号
```

  拓展：` telnet命令开启` :

  找到所有控制面板 --> 点击程序和功能 --> 点击启用或关闭Windows功能 --> 勾选Telnet客户端

**3.关闭防火墙或开放端口**

**方式一：关闭防火墙**

* CentOS6 ：

```bash
service iptables stop
```

* CentOS7：

```mysql
systemctl start firewalld.service
systemctl status firewalld.service
systemctl stop firewalld.service
#设置开机启用防火墙
systemctl enable firewalld.service
#设置开机禁用防火墙
systemctl disable firewalld.service
```

**方式二：开放端口**

* 查看开放的端口号

```bash
firewall-cmd --list-all
```

* 设置开放的端口号

```bash
firewall-cmd --add-service=http --permanent
firewall-cmd --add-port=3306/tcp --permanent
```

* 重启防火墙

```bash
firewall-cmd --reload
```

**4.Linux下修改配置**

  在Linux系统MySQL下测试：

```mysql
use mysql;
select Host,User from user;
```

  可以看到root用户的当前主机配置信息为localhost。

* **修改Host为通配符%**

  Host列指定了允许用户登录所使用的IP，比如user=root Host=192.168.1.1。这里的意思就是说root用户只能通过192.168.1.1的客户端去访问。 user=root Host=localhost，表示只能通过本机客户端去访问。而 %是个 `通配符` ，如果Host=192.168.1.%，那么就表示只要是IP地址前缀为“192.168.1.”的客户端都可以连接。如果` Host=%` ，表示所有IP都有连接权限。

  注意：在生产环境下不能为了省事将host设置为%，这样做会存在安全问题，具体的设置可以根据生产环境的IP进行设置。

```mysql
update user set host = '%' where user ='root';
```

  Host设置了“%”后便可以允许远程访问。

  Host修改完成后记得执行flush privileges使配置立即生效：

```mysql
flush privileges;
```

**5.测试**

  如果是 MySQL5.7 版本，接下来就可以使用SQLyog或者Navicat成功连接至MySQL了。

  如果是 MySQL8 版本，连接时还会出现如下问题：

  配置新连接报错：错误号码 2058，分析是 mysql 密码加密方法变了。

  **解决方法**：Linux下 mysql -u root -p 登录你的 mysql 数据库，然后 执行这条SQL：

```mysql
ALTER USER 'root'@'%' IDENTIFIED WITH mysql_native_password BY 'abc123';
```

  然后在重新配置SQLyog的连接，则可连接成功了，OK。

#### MySQL8的密码强度评估（了解）

##### MySQL不同版本设置密码(可能出现)

* MySQL5.7中：成功

```mysql
alter user 'root' identified by 'abcd1234';
```

* MySQL8.0中：失败

```mysql
alter user 'root' identified by 'abcd1234';
```

##### MySQL8之前的安全策略

  在MySQL 8.0之前，MySQL使用的是validate_password插件检测、验证账号密码强度，保障账号的安全性。

  **安装/启用插件方式1：在参数文件my.cnf中添加参数**

```ini
[mysqld]
plugin-load-add=validate_password.so
\#ON/OFF/FORCE/FORCE_PLUS_PERMANENT: 是否使用该插件(及强制/永久强制使用)
validate-password=FORCE_PLUS_PERMANENT
```

> > 说明1： plugin library中的validate_password文件名的后缀名根据平台不同有所差异。 对于Unix和Unix-like系统而言，它的文件后缀名是.so，对于Windows系统而言，它的文件后缀名是.dll。
> > 说明2： 修改参数后必须重启MySQL服务才能生效。
> > 说明3： 参数FORCE_PLUS_PERMANENT是为了防止插件在MySQL运行时的时候被卸载。当你卸载插件时就会报错。如下所示。

```mysql
SELECT PLUGIN_NAME, PLUGIN_LIBRARY, PLUGIN_STATUS, LOAD_OPTION
FROM INFORMATION_SCHEMA.PLUGINS
WHERE PLUGIN_NAME = 'validate_password';

UNINSTALL PLUGIN validate_password;
```

  **安装/启用插件方式2：运行时命令安装**（推荐）

```mysql
INSTALL PLUGIN validate_password SONAME 'validate_password.so';
```

  此方法也会注册到元数据，也就是mysql.plugin表中，所以不用担心MySQL重启后插件会失效。

##### MySQL8的安全策略

**1.validate_password说明**

  MySQL 8.0，引入了服务器组件（Components）这个特性，validate_password插件已用服务器组件重新实现。8.0.25版本的数据库中，默认自动安装validate_password组件。

  `未安装插件前，执行如下两个指令` ，执行效果：

```mysql
# 没有数据
SELECT * FROM mysql.component;
```

```mysql
# 报错
show variables like 'validate_password%';
```

  `安装插件后，执行如下两个指令` ，执行效果：

```mysql
# 有数据
SELECT * FROM mysql.component;
# 有数据
show variables like 'validate_password%';
```

  关于 `validate_password` 组件对应的系统变量说明：

| 选项                                   | 默认值    | 参数描述                                     |
| ------------------------------------ | ------ | ---------------------------------------- |
| validate_password_check_user_name    | ON     | 设置为ON的时候表示能将密码设置成当前用户名。                  |
| validate_password_dictionary_file    |        | 用于检查密码的字典文件的路径名，默认为空                     |
| **validate_password_length**         | 8      | 密码的最小长度，也就是说密码长度必须大于或等于8                 |
| validate_password_mixed_case_count   | 1      | 如果密码策略是中等或更强的，validate_password要求密码具有的小写和大写字符的最小数量。对于给定的这个值密码必须有那么多小写字符和那么多大写字符。 |
| validate_password_number_count       | 1      | 密码必须包含的数字个数                              |
| **validate_password_policy**         | MEDIUM | 密码强度检验等级，可以使用数值0、1、2或相应的符号值LOW、MEDIUM、STRONG来指定。 0/LOW ：只检查长度。1/MEDIUM ：检查长度、数字、大小写、特殊字符。 2/STRONG ：检查长度、数字、大小写、特殊字符、字典文件。 |
| validate_password_special_char_count | 1      | 密码必须包含的特殊字符个数                            |

> > 提示：
> > 组件和插件的默认值可能有所不同。例如，MySQL 5.7. validate_password_check_user_name的默认值为OFF。

**2.修改安全策略**
  修改密码验证安全强度

```mysql
SET GLOBAL validate_password_policy=LOW;
SET GLOBAL validate_password_policy=MEDIUM;
SET GLOBAL validate_password_policy=STRONG;
SET GLOBAL validate_password_policy=0; # For LOW
SET GLOBAL validate_password_policy=1; # For MEDIUM
SET GLOBAL validate_password_policy=2; # For HIGH
#注意，如果是插件的话,SQL为set global validate_password_policy=LOW
```

  此外，还可以修改密码中字符的长度

```mysql
set global validate_password_length=1;
```

**3.密码强度测试**

  如果你创建密码是遇到“Your password does not satisfy the current policy requirements”，可以通过函数组件去检测密码是否满足条件： 0-100。当评估在100时就是说明使用上了最基本的规则：大写+小写+特殊字符+数字组成的8位以上密码

```mysql
SELECT VALIDATE_PASSWORD_STRENGTH('medium');

SELECT VALIDATE_PASSWORD_STRENGTH('K354*45jKd5');
```

  注意：如果没有安装validate_password组件或插件的话，那么这个函数永远都返回0。 关于密码复杂度对应的密码复杂度策略。如下表格所示：

| Password Test                            | Return Value |
| ---------------------------------------- | ------------ |
| Length < 4                               | 0            |
| Length ≥ 4 and < validate_password.length | 25           |
| Satisfies policy 1 (LOW)                 | 50           |
| Satisfies policy 2 (MEDIUM)              | 75           |
| Satisfies policy 3 (STRONG)              | 100          |

##### 卸载插件、组件(了解)

  **卸载插件**

```mysql
UNINSTALL PLUGIN validate_password;
```

  **卸载组件**

```mysql
UNINSTALL COMPONENT 'file://component_validate_password';
```

#### 字符集的相关操作

##### 修改MySQL5.7字符集

###### 修改步骤

  在MySQL 8.0版本之前，默认字符集为 latin1 ，utf8字符集指向的是 utf8mb3 。网站开发人员在数据库设计的时候往往会将编码修改为utf8字符集。如果遗忘修改默认的编码，就会出现乱码的问题。从MySQL8.0开始，数据库的默认编码将改为 utf8mb4 ，从而避免上述乱码的问题。

**操作1：查看默认使用的字符集**

```mysql
show variables like 'character%';
# 或者
show variables like '%char%';
```

  MySQL 5.7 默认的客户端和服务器都用了 latin1 ，不支持中文，保存中文会报错。

**操作2：修改字符集**

```bash
vim /etc/my.cnf
```

  在MySQL5.7或之前的版本中，在文件最后加上中文字符集配置：

```ini
character_set_server=utf8
```

**操作3：重新启动MySQL服务**

```bash
systemctl restart mysqld
```

> > 但是原库、原表的设定不会发生变化，参数修改只对新建的数据库生效。

###### 已有库&表字符集的变更

  MySQL5.7版本中，以前创建的库，创建的表字符集还是latin1。

  修改已创建数据库的字符集

```mysql
alter database dbtest1 character set 'utf8';
```

  修改已创建数据表的字符集

```mysql
alter table t_emp convert to character set 'utf8';
```

> > 注意：但是原有的数据如果是用非'utf8'编码的话，数据本身编码不会发生改变。已有数据需要导出或删除，然后重新插入。

##### 各级别的字符集

  MySQL有4个级别的字符集和比较规则，分别是：

* 服务器级别
* 数据库级别
* 表级别
* 列级别

  执行如下SQL语句：

```mysql
show variables like 'character%';
```

* character_set_server：服务器级别的字符集
* character_set_database：当前数据库的字符集
* character_set_client：服务器解码请求时使用的字符集
* character_set_connection：服务器处理请求时会把请求字符串从character_set_client转为character_set_connection
* character_set_results：服务器向客户端返回数据时使用的字符集

###### 服务器级别

* `character_set_server` ：服务器级别的字符集。

  我们可以在启动服务器程序时通过启动选项或者在服务器程序运行过程中使用 SET 语句修改这两个变量的值。比如我们可以在配置文件中这样写：

```ini
[server]
character_set_server=gbk # 默认字符集
collation_server=gbk_chinese_ci #对应的默认的比较规则
```

  当服务器启动的时候读取这个配置文件后这两个系统变量的值便修改了。

###### 数据库级别

* `character_set_database` ：当前数据库的字符集

  我们在创建和修改数据库的时候可以指定该数据库的字符集和比较规则，具体语法如下：

```mysql
CREATE DATABASE 数据库名
    [[DEFAULT] CHARACTER SET 字符集名称]
    [[DEFAULT] COLLATE 比较规则名称];

ALTER DATABASE 数据库名
    [[DEFAULT] CHARACTER SET 字符集名称]
    [[DEFAULT] COLLATE 比较规则名称];
```

###### 表级别

  我们也可以在创建和修改表的时候指定表的字符集和比较规则，语法如下：

```mysql
CREATE TABLE 表名 (列的信息)
    [[DEFAULT] CHARACTER SET 字符集名称]
    [COLLATE 比较规则名称]]

ALTER TABLE 表名
    [[DEFAULT] CHARACTER SET 字符集名称]
    [COLLATE 比较规则名称]
```

  **如果创建和修改表的语句中没有指明字符集和比较规则，将使用该表所在数据库的字符集和比较规则作为该表的字符集和比较规则。**

###### 列级别

  对于存储字符串的列，同一个表中的不同的列也可以有不同的字符集和比较规则。我们在创建和修改列定义的时候可以指定该列的字符集和比较规则，语法如下：

```mysql
CREATE TABLE 表名(
列名 字符串类型 [CHARACTER SET 字符集名称] [COLLATE 比较规则名称],
其他列...
);

ALTER TABLE 表名 MODIFY 列名 字符串类型 [CHARACTER SET 字符集名称] [COLLATE 比较规则名称];

```

  **对于某个列来说，如果在创建和修改的语句中没有指明字符集和比较规则，将使用该列所在表的字符集和比较规则作为该列的字符集和比较规则。**

> > 提示
> > 在转换列的字符集时需要注意，如果转换前列中存储的数据不能用转换后的字符集进行表示会发生错误。比方说原先列使用的字符集是utf8，列中存储了一些汉字，现在把列的字符集转换为ascii的话就会出错，因为ascii字符集并不能表示汉字字符。

###### 小结

  我们介绍的这4个级别字符集和比较规则的联系如下：

* 如果 创建或修改列 时没有显式的指定字符集和比较规则，则该列 默认用表的 字符集和比较规则
* 如果 创建表时 没有显式的指定字符集和比较规则，则该表 默认用数据库的 字符集和比较规则
* 如果 创建数据库时 没有显式的指定字符集和比较规则，则该数据库 默认用服务器的 字符集和比较规则

  知道了这些规则之后，对于给定的表，我们应该知道它的各个列的字符集和比较规则是什么，从而根  据这个列的类型来确定存储数据时每个列的实际数据占用的存储空间大小了。

##### 字符集与比较规则(了解)

###### utf8 与 utf8mb4

  utf8 字符集表示一个字符需要使用1～4个字节，但是我们常用的一些字符使用1～3个字节就可以表示了。而字符集表示一个字符所用的最大字节长度，在某些方面会影响系统的存储和性能，所以设计MySQL的设计者偷偷的定义了两个概念：

* utf8mb3 ：阉割过的 utf8 字符集，只使用1～3个字节表示字符。
* utf8mb4 ：正宗的 utf8 字符集，使用1～4个字节表示字符。

###### 比较规则

  上表中，MySQL版本一共支持41种字符集，其中的 `Default collation` 列表示这种字符集中一种默认的比较规则，里面包含着该比较规则主要作用于哪种语言，比如 `utf8_polish_ci` 表示以波兰语的规则比较， `utf8_spanish_ci` 是以西班牙语的规则比较， `utf8_general_ci `是一种通用的比较规则。
  后缀表示该比较规则是否区分语言中的重音、大小写。具体如下：

| 后缀   | 英文释义               | 描述       |
| ---- | ------------------ | -------- |
| _ai  | accent insensitive | 不区分重音    |
| _as  | accent sensitive   | 区分重音     |
| _ci  | case insensitive   | 不区分大小写   |
| _cs  | case sensitive     | 区分大小写    |
| _bin | binary             | 以二进制方式比较 |

  最后一列` Maxlen` ，它代表该种字符集表示一个字符最多需要几个字节。

  **常用操作1：**

```mysql
#查看GBK字符集的比较规则
SHOW COLLATION LIKE 'gbk%';
#查看UTF-8字符集的比较规则
SHOW COLLATION LIKE 'utf8%';
```

  **常用操作2：**

```mysql
#查看服务器的字符集和比较规则
SHOW VARIABLES LIKE '%_server';
#查看数据库的字符集和比较规则
SHOW VARIABLES LIKE '%_database';
#查看具体数据库的字符集
SHOW CREATE DATABASE dbtest1;
#修改具体数据库的字符集
ALTER DATABASE dbtest1 DEFAULT CHARACTER SET 'utf8' COLLATE 'utf8_general_ci';
```

  **常用操作3：**

```mysql
#查看表的字符集
show create table employees;
#查看表的比较规则
show table status from atguigudb like 'employees';
#修改表的字符集和比较规则
ALTER TABLE emp1 DEFAULT CHARACTER SET 'utf8' COLLATE 'utf8_general_ci';
```

##### 请求到响应过程中字符集的变化

| 系统变量                     | 描述                                       |
| ------------------------ | ---------------------------------------- |
| character_set_client     | 服务器解码请求时使用的字符集                           |
| character_set_connection | 服务器处理请求时会把请求字符串从character_set_client 转为 character_set_connection |
| character_set_results    | 服务器向客户端返回数据时使用的字符集                       |

  为了体现出字符集在请求处理过程中的变化，我们这里特意修改一个系统变量的值：

```mysql
set character_set_connection = gbk;
```

  现在假设我们客户端发送的请求是下边这个字符串：

```mysql
SELECT * FROM t WHERE s = '我';
```

  为了方便大家理解这个过程，我们只分析字符 '我' 在这个过程中字符集的转换。

  现在看一下在请求从发送到结果返回过程中字符集的变化：

1.客户端发送请求所使用的字符集

  一般情况下客户端所使用的字符集和当前操作系统一致，不同操作系统使用的字符集可能不一
样，如下：

* 类 Unix 系统使用的是 utf8
* Windows 使用的是 gbk

  当客户端使用的是 utf8 字符集，字符 '我' 在发送给服务器的请求中的字节形式就是：0xE68891

> > 提示
> > 如果你使用的是可视化工具，比如navicat之类的，这些工具可能会使用自定义的字符集来编码发送到服务器的字符串，而不采用操作系统默认的字符集（所以在学习的时候还是尽量用命令行窗口）。

  2.服务器接收到客户端发送来的请求其实是一串二进制的字节，它会认为这串字节采用的字符集是`character_set_client` ，然后把这串字节转换为 `character_set_connection` 字符集编码的字符。

  由于我的计算机上` character_set_client` 的值是 utf8 ，首先会按照 utf8 字符集对字节串`0xE68891` 进行解码，得到的字符串就是 '我' ，然后按照` character_set_connection` 代表的字符集，也就是 gbk 进行编码，得到的结果就是字节串 `0xCED2` 。

  3.因为表 t 的列 col 采用的是 gbk 字符集，与` character_set_connection` 一致，所以直接到列中找字节值为 `0xCED2` 的记录，最后找到了一条记录。

> > 提示
> > 如果某个列使用的字符集和character_set_connection代表的字符集不一致的话，还需要进行一次字符集转换。

  4.上一步骤找到的记录中的 col 列其实是一个字节串` 0xCED2 `， col 列是采用 gbk 进行编码的，所以首先会将这个字节串使用 gbk 进行解码，得到字符串 '我' ，然后再把这个字符串使用`character_set_results `代表的字符集，也就是 utf8 进行编码，得到了新的字节串：`0xE68891 `，然后发送给客户端。

  5.由于客户端是用的字符集是 utf8 ，所以可以顺利的将 `0xE68891` 解释成字符 我 ，从而显示到我们的显示器上，所以我们人类也读懂了返回的结果。

#### SQL大小写规范

##### Windows和Linux平台区别

  在 SQL 中，关键字和函数名是不用区分字母大小写的，比如 SELECT、WHERE、ORDER、GROUP BY 等关键字，以及 ABS、MOD、ROUND、MAX 等函数名。
  不过在 SQL 中，你还是要确定大小写的规范，因为在 Linux 和 Windows 环境下，你可能会遇到不同的大小写问题。 `windows系统默认大小写不敏感` ，但是 `linux系统是大小写敏感的 `。

  通过如下命令查看：

```mysql
SHOW VARIABLES LIKE '%lower_case_table_names%'
```

* lower_case_table_names参数值的设置：

  * 默认为0，大小写敏感 。
  * 设置1，大小写不敏感。创建的表，数据库都是以小写形式存放在磁盘上，对于sql语句都是转换为小写对表和数据库进行查找。
  * 设置2，创建的表和数据库依据语句上格式存放，凡是查找都是转换为小写进行。

* 两个平台上SQL大小写的区别具体来说：

  > > MySQL在Linux下数据库名、表名、列名、别名大小写规则是这样的：
  > > 1、数据库名、表名、表的别名、变量名是严格区分大小写的；
  > > 2、关键字、函数名称在 SQL 中不区分大小写；
  > > 3、列名（或字段名）与列的别名（或字段别名）在所有的情况下均是忽略大小写的；
  > >
  > > 
  > >
  > > **MySQL在Windows的环境下全部不区分大小写**

##### Linux下大小写规则设置

  当想设置为大小写不敏感时，要在 my.cnf 这个配置文件 [mysqld] 中加入lower_case_table_names=1 ，然后重启服务器。

* 但是要在重启数据库实例之前就需要将原来的数据库和表转换为小写，否则将找不到数据库名。SHOW VARIABLES LIKE '%lower_case_table_names%'

* 此参数适用于MySQL5.7。在MySQL 8下禁止在重新启动 MySQL 服务时将lower_case_table_names 设置成不同于初始化 MySQL 服务时设置的lower_case_table_names 值。如果非要将MySQL8设置为大小写不敏感，具体步骤为：

  ```mysql
  1、停止MySQL服务
  2、删除数据目录，即删除 /var/lib/mysql 目录
  3、在MySQL配置文件（ /etc/my.cnf ）中添加 lower_case_table_names=1
  4、启动MySQL服务
  ```

##### SQL编写建议

  如果你的变量名命名规范没有统一，就可能产生错误。这里有一个有关命名规范的建议：

> > 1. 关键字和函数名称全部大写；
> > 2. 数据库名、表名、表别名、字段名、字段别名等全部小写；
> > 3. SQL 语句必须以分号结尾。

  数据库名、表名和字段名在 Linux MySQL 环境下是区分大小写的，因此建议你统一这些字段的命名规则，比如全部采用小写的方式。
  虽然关键字和函数名称在 SQL 中不区分大小写，也就是如果小写的话同样可以执行。但是同时将关键词和函数名称全部大写，以便于区分数据库名、表名、字段名。

#### sql_mode的合理设置

##### 宽松模式 vs 严格模式

**宽松模式：**
  如果设置的是宽松模式，那么我们在插入数据的时候，即便是给了一个错误的数据，也可能会被接受，并且不报错。
  举例 ：我在创建一个表时，该表中有一个字段为name，给name设置的字段类型时 char(10) ，如果我在插入数据的时候，其中name这个字段对应的有一条数据的 长度超过了10 ，例如'1234567890abc'，超过了设定的字段长度10，那么不会报错，并且取前10个字符存上，也就是说你这个数据被存为了'1234567890'，而'abc'就没有了。但是，我们给的这条数据是错误的，因为超过了字段长度，但是并没有报错，并且mysql自行处理并接受了，这就是宽松模式的效果。
   应用场景 ：通过设置sql mode为宽松模式，来保证大多数sql符合标准的sql语法，这样应用在不同数据库之间进行 迁移 时，则不需要对业务sql 进行较大的修改。

  **严格模式：**
  出现上面宽松模式的错误，应该报错才对，所以MySQL5.7版本就将sql_mode默认值改为了严格模式。所以在 生产等环境 中，我们必须采用的是严格模式，进而 开发、测试环境 的数据库也必须要设置，这样在开发测试阶段就可以发现问题。并且我们即便是用的MySQL5.6，也应该自行将其改为严格模式。
  开发经验 ：MySQL等数据库总想把关于数据的所有操作都自己包揽下来，包括数据的校验，其实开发中，我们应该在自己 开发的项目程序级别将这些校验给做了 ，虽然写项目的时候麻烦了一些步骤，但是这样做之后，我们在进行数据库迁移或者在项目的迁移时，就会方便很多。
改为严格模式后可能会存在的问题：
  若设置模式中包含了 NO_ZERO_DATE ，那么MySQL数据不允许插入零日期，插入零日期会抛出错误而不是警告。例如，表中含字段TIMESTAMP列（如果未声明为NULL或显示DEFAULT子句）将自动分配DEFAULT '0000-00-00 00:00:00'（零时间戳），这显然是不满足sql_mode中的NO_ZERO_DATE而报错。

##### 宽松模式再举例

**宽松模式举例1：**

```mysql
select * from employees group by department_id limit 10;
set sql_mode = ONLY_FULL_GROUP_BY;
select * from employees group by department_id limit 10;
```

##### 模式查看和设置

  查看当前的sql_mode

```mysql
select @@session.sql_mode
select @@global.sql_mode
#或者
show variables like 'sql_mode';
```

  临时设置方式：设置当前窗口中设置sql_mode

```mysql
SET GLOBAL sql_mode = 'modes...'; #全局
SET SESSION sql_mode = 'modes...'; #当前会话
```

举例：

```mysql
#改为严格模式。此方法只在当前会话中生效，关闭当前会话就不生效了。
set SESSION sql_mode='STRICT_TRANS_TABLES';
```

```mysql
#改为严格模式。此方法在当前服务中生效，重启MySQL服务后失效。
set GLOBAL sql_mode='STRICT_TRANS_TABLES';
```

**永久设置方式：在/etc/my.cnf中配置sql_mode**

  在my.cnf文件(windows系统是my.ini文件)，新增：

```ini
[mysqld]
sql_mode=ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION
```

  然后` 重启MySQL` 。
  当然生产环境上是禁止重启MySQL服务的，所以采用 临时设置方式 + 永久设置方式 来解决线上的问题，那么即便是有一天真的重启了MySQL服务，也会永久生效了。



### MySQL的数据目录

#### MySQL8的主要目录结构

```mysql
[root@atguigu01 ~]# find / -name mysql
```

  安装好MySQL 8之后，我们查看如下的目录结构：

##### 数据库文件的存放路径

  **MySQL数据库文件的存放路径：/var/lib/mysql/**

```mysql
show variables like 'datadir';
```

  从结果中可以看出，在我的计算机上MySQL的数据目录就是 /var/lib/mysql/ 。

##### 相关命令目录

  相关命令目录：/usr/bin（mysqladmin、mysqlbinlog、mysqldump等命令）和/usr/sbin。

##### 配置文件目录

  配置文件目录：/usr/share/mysql-8.0（命令及配置文件），/etc/mysql（如my.cnf）

#### 数据库和文件系统的关系

##### 查看默认数据库

查看一下在我的计算机上当前有哪些数据库：

```mysql
SHOW DATABASES;
```

可以看到有4个数据库是属于MySQL自带的系统数据库。

* `mysql`
  MySQL 系统自带的核心数据库，它存储了MySQL的用户账户和权限信息，一些存储过程、事件的定义信息，一些运行过程中产生的日志信息，一些帮助信息以及时区信息等。

* `information_schema`
  MySQL 系统自带的数据库，这个数据库保存着MySQL服务器 维护的所有其他数据库的信息 ，比如有哪些表、哪些视图、哪些触发器、哪些列、哪些索引。这些信息并不是真实的用户数据，而是一些描述性信息，有时候也称之为 元数据 。在系统数据库 information_schema 中提供了一些以innodb_sys 开头的表，用于表示内部系统表。

  ```mysql
  USE information_schema;
  Database changed
  SHOW TABLES LIKE 'innodb_sys%';
  ```

* `performance_schema`
  MySQL 系统自带的数据库，这个数据库里主要保存MySQL服务器运行过程中的一些状态信息，可以用来 `监控 MySQL 服务的各类性能指标` 。包括统计最近执行了哪些语句，在执行过程的每个阶段都花费了多长时间，内存的使用情况等信息。

* `sys`
  MySQL 系统自带的数据库，这个数据库主要是通过 `视图 `的形式把 `information_schema` 和
  `performance_schema` 结合起来，帮助系统管理员和开发人员监控 MySQL 的技术性能。

##### 数据库在文件系统中的表示

  看一下计算机上的数据目录下的内容：

```bash
 cd /var/lib/mysql
 ll
```

  这个数据目录下的文件和子目录比较多，除了 information_schema 这个系统数据库外，其他的数据库在 数据目录 下都有对应的子目录。

  以我的 temp 数据库为例，在MySQL5.7 中打开：

```bash
 cd ./temp
 ll
```

  在MySQL8.0中打开：

```bash
cd ./temp
ll
```

##### 表在文件系统中的表示

###### InnoDB存储引擎模式

**表结构**
  为了保存表结构， InnoDB 在 数据目录 下对应的数据库子目录下创建了一个专门用于 描述表结构的文件 ，文件名是这样：

```mysql
表名.frm
```

  比方说我们在 `atguigu` 数据库下创建一个名为 `test` 的表：

```mysql
USE atguigu;

CREATE TABLE test (
  c1 INT
);
```

  那在数据库 `atguigu` 对应的子目录下就会创建一个名为` test.frm `的用于描述表结构的文件。.frm文件的格式在不同的平台上都是相同的。这个后缀名为.frm是以 `二进制格式` 存储的，我们直接打开是乱码的。

**2.表中数据和索引**
**① 系统表空间（system tablespace）**
  默认情况下，InnoDB会在数据目录下创建一个名为 ibdata1 、大小为 12M 的文件，这个文件就是对应的 系统表空间 在文件系统上的表示。怎么才12M？注意这个文件是 自扩展文件 ，当不够用的时候它会自己增加文件大小。
  当然，如果你想让系统表空间对应文件系统上多个实际文件，或者仅仅觉得原来的 ibdata1 这个文件名难听，那可以在MySQL启动时配置对应的文件路径以及它们的大小，比如我们这样修改一下my.cnf 配置文件：

```ini
[server]
innodb_data_file_path=data1:512M;data2:512M:autoextend
```

  **② 独立表空间(file-per-table tablespace)**

  在MySQL5.6.6以及之后的版本中，InnoDB并不会默认的把各个表的数据存储到系统表空间中，而是为 每一个表建立一个独立表空间 ，也就是说我们创建了多少个表，就有多少个独立表空间。使用 独立表空间 来存储表数据的话，会在该表所属数据库对应的子目录下创建一个表示该独立表空间的文件，文件名和表名相同，只不过添加了一个 .ibd 的扩展名而已，所以完整的文件名称长这样：

```mysql
表名.ibd
```

  比如：我们使用了 `独立表空间` 去存储 atguigu 数据库下的` test `表的话，那么在该表所在数据库对应的 atguigu 目录下会为 test 表创建这两个文件：

```mysql
test.frm
test.ibd
```

  其中 test.ibd 文件就用来存储 test 表中的数据和索引。

**③ 系统表空间与独立表空间的设置**
  我们可以自己指定使用 `系统表空间` 还是 `独立表空间 `来存储数据，这个功能由启动参数`innodb_file_per_table `控制，比如说我们想刻意将表数据都存储到` 系统表空间 `时，可以在启动MySQL服务器的时候这样配置：

```ini
[server]
innodb_file_per_table=0 # 0：代表使用系统表空间； 1：代表使用独立表空间
```

  默认情况：

```mysql
show variables like 'innodb_file_per_table';
```

**④ 其他类型的表空间**
  随着MySQL的发展，除了上述两种老牌表空间之外，现在还新提出了一些不同类型的表空间，比如通用表空间（general tablespace）、临时表空间（temporary tablespace）等。

###### MyISAM存储引擎模式

**1.表结构**
在存储表结构方面， MyISAM 和 InnoDB 一样，也是在 数据目录 下对应的数据库子目录下创建了一个专门用于描述表结构的文件：

```ini
表名.frm
```

**2.表中数据和索引**

在MyISAM中的索引全部都是 `二级索引` ，该存储引擎的 `数据和索引是分开存放` 的。所以在文件系统中也是使用不同的文件来存储数据文件和索引文件，同时表数据都存放在对应的数据库子目录下。假如` test`表使用MyISAM存储引擎的话，那么在它所在数据库对应的` atguigu `目录下会为 `test` 表创建这三个文件：

```mysql
test.frm 存储表结构
test.MYD 存储数据 (MYData)
test.MYI 存储索引 (MYIndex)
```

  创建一个 MyISAM 表，使用 ENGINE 选项显式指定引擎。因为 InnoDB 是默认引擎。

```mysql
CREATE TABLE `student_myisam` (
    `id` bigint NOT NULL AUTO_INCREMENT,
    `name` varchar(64) DEFAULT NULL,
    `age` int DEFAULT NULL,
    `sex` varchar(2) DEFAULT NULL,
    PRIMARY KEY (`id`)
)ENGINE=MYISAM AUTO_INCREMENT=0 DEFAULT CHARSET=utf8mb3;
```

##### 小结

  举例： 数据库a ， 表b 。

1、如果表b采用 InnoDB ，data\a中会产生1个或者2个文件：

* b.frm ：描述表结构文件，字段长度等
* 如果采用 系统表空间 模式的，数据信息和索引信息都存储在 ibdata1 中
* 如果采用 独立表空间 存储模式，data\a中还会产生 b.ibd 文件（存储数据信息和索引信息）

此外：

① MySQL5.7 中会在data/a的目录下生成 `db.opt` 文件用于保存数据库的相关配置。比如：字符集、比较规则。而MySQL8.0不再提供db.opt文件。
② MySQL8.0中不再单独提供b.frm，而是合并在b.ibd文件中。

2、如果表b采用 MyISAM ，data\a中会产生3个文件：

* MySQL5.7 中： b.frm ：描述表结构文件，字段长度等。
* MySQL8.0 中 b.xxx.sdi ：描述表结构文件，字段长度等
* b.MYD (MYData)：数据信息文件，存储数据信息(如果采用独立表存储模式)
* b.MYI (MYIndex)：存放索引信息文件



### 用户与权限管理

#### 用户管理

  MySQL用户可以分为`普通用户`和`root用户`，root用户是超级管理员，拥有所有权限，包括创建用户、删除用户和修改用户的密码等管理权限；普通用户只能拥有被授予的各种权限。

  **MySQL提供了许多语句来管理用户账号**，这些语句可以用来管理包括登录和退出MySQL服务器、创建用户、删除用户、密码管理和权限管理等内容。

  **MySQL数据库的安全性需要通过账户管理来保证**

##### 登录MySQL服务器

  启动MySQL服务后，可以通过mysql命令来登录MySQL服务器，命令如下：

```mysql
mysql –h hostname|hostIP –P port –u username –p DatabaseName –e "SQL语句"
```

  下面详细介绍命令中的参数：

* `-h参数` 后面接主机名或者主机IP，hostname为主机，hostIP为主机IP。
* `-P参数` 后面接MySQL服务的端口，通过该参数连接到指定的端口。MySQL服务的默认端口是3306，不使用该参数时自动连接到3306端口，port为连接的端口号。
* `-u参数` 后面接用户名，username为用户名。
* `-p参数` 会提示输入密码。
* `DatabaseName参数` 指明登录到哪一个数据库中。如果没有该参数，就会直接登录到MySQL数据库中，然后可以使用USE命令来选择数据库。
* `-e参数` 后面可以直接加SQL语句。登录MySQL服务器以后即可执行这个SQL语句，然后退出MySQL服务器。

举例：

```bash
mysql -uroot -p -hlocalhost -P3306 mysql -e "select host,user from user"
```

##### 创建用户

  在MySQL数据库中，官方推荐使用`CREATE USER`语句创建用户，MySQL8.0版本移除了PASSWORD加密方法，因此不再推荐使用`INSERT`语句直接操作mysql中的user表来增加用户。

  使用`CREATE USER`语句创建用户时，**必须拥有CREATE USER权限**。每添加一个用户，CREATE USER语句就会在MySQL.user表中添加一条新纪录，**但是新创建的用户没有任何权限**。如果添加的用户已经存在，那么CREATE USER语句就会返回一个错误。

  CREATE USER语句的基本语法形式如下：

```mysql
CREATE USER 用户名 [IDENTIFIED BY '密码'][,用户名 [IDENTIFIED BY '密码']];
```

* 用户名参数表示新建用户的账户，由 用户（User） 和 主机名（Host） 构成；
* “[ ]”表示可选，也就是说，可以指定用户登录时需要密码验证，也可以不指定密码验证，这样用户可以直接登录。不过，不指定密码的方式不安全，不推荐使用。如果指定密码值，这里需要使用IDENTIFIED BY指定明文密码值。
* CREATE USER语句可以同时创建多个用户。

```mysql
CREATE USER zhang3 IDENTIFIED BY '123123'; # 默认host是 %
CREATE USER 'kangshifu'@'localhost' IDENTIFIED BY '123456';
```

##### 修改用户

  修改用户名：

```mysql
UPDATE mysql.user SET USER='li4' WHERE USER='wang5';

FLUSH PRIVILEGES;
```

##### 删除用户

  在MySQL数据库中，可以使用`DROP USER`语句来删除普通用户，也可以直接在MySQL.user表中删除用户。

  **方式1：使用DROP方式删除（推荐）**

  使用DROP USER语句来删除用户时，必须用于DROP USER权限。DROP USER语句的基本语法形式如下：

```mysql
DROP USER user[,user]…;
```

举例：

```mysql
DROP USER li4 ; # 默认删除host为%的用户

DROP USER 'kangshifu'@'localhost';
```

  **方式2：使用DELETE方式删除**

  可以使用DELETE语句直接将用户的信息从Mysql.user表中删除，但必须拥有对MySQL.user表的DELETE权限。

```mysql
DELETE FROM mysql.user WHERE Host=’hostname’ AND User=’username’;
```

  Host字段和User字段是user表的联合主键，因此**两个字段的值才能唯一确定一条记录**。

  执行完DELETE命令后要使用FLUSH命令来使用户生效，命令如下：

```mysql
FLUSH PRIVILEGES;
```

举例：

```mysql
DELETE FROM mysql.user WHERE Host='localhost' AND User='Emily';

FLUSH PRIVILEGES;
```

> > 注意：不推荐通过 DELETE FROM USER u WHERE USER='li4' 进行删除，系统会有残留信息保留。而drop user命令会删除用户以及对应的权限，执行命令后你会发现mysql.user表和mysql.db表的相应记录都消失了。

##### 设置当前用户密码

  适用于root用户修改自己的密码，以及普通用户登录后修改自己的密码。

  root用户拥有很高的权限，因此必须保证root用户的密码安全。root用户可以拥有多种方式修改密码，使用`ALTER USER`修改用户密码是MySQL官方推荐的方式。此外，也可以通过SET语句修改密码。因为MySQL8.0已经移除了PASSWORD()函数，因此不再使用update语句直接操作user表修改密码。

  旧的写法如下 ：

```mysql
# 修改当前用户的密码：（MySQL5.7测试有效）
SET PASSWORD = PASSWORD('123456');
```

  推荐的写法 ：

**1. 使用ALTER USER命令来修改当前用户密码** 

  用户可以使用ALTER命令来修改自身密码，如下语句代表修改当前登录用户的密码。基本语法如下：

```mysql
ALTER USER USER() IDENTIFIED BY 'new_password';
```

   练习：使用ALTER命令修改root用户密码，将密码改为`Hello123`

```mysql
ALTER USER USER() IDENTIFIED BY 'Hello123';
```

**2. 使用SET语句来修改当前用户密码** 

  使用root用户登录MySQL后，可以使用SET语句来修改密码，具体SQL语句如下：

```mysql
SET PASSWORD='new_password';
```

  该语句会自动将密码加密后再赋给当前用户。

  练习：使用`SET PASSWORD`命令修改root用户密码，将密码改为`Hello123`

```mysql
SET PASSWORD='Hello123';
```

##### 修改其它用户密码

  root用户不仅可以修改自己的密码，还可以修改其他普通用户的密码。root用户登录MySQL服务器后，可以通过`ALTER USER`和`SET 语句`来修改普通用户的密码。因为MySQL8.0已经移除了PASSWORD()函数，因此不再使用update语句直接操作user表修改密码。

**1. 使用ALTER语句来修改普通用户的密码** 

  可以使用ALTER USER语句来修改普通用户的密码。基本语法形式如下：

```mysql
ALTER USER user [IDENTIFIED BY '新密码']
[,user[IDENTIFIED BY '新密码']]…;
```

  其中，user参数表示新用户的账号，由用户名和主机名构成；`IDENTIFIED BY`关键字来设置密码

  练习：使用ALTER语句修改kangshifu用户的密码，将密码改为`HelloWorld_123`

```mysql
ALTER USER 'kangshifu'@'localhost' IDENTIFIED BY 'HelloWord_123';
```

**2. 使用SET命令来修改普通用户的密码** 

  使用root用户登录到MySQL服务器后，可以使用SET语句来修改普通用户的密码。SET语句的代码如下：

```mysql
SET PASSWORD FOR 'username'@'hostname'='new_password';
```

  其中，username是普通用户的用户名，hostname是普通用户的主机名，nwe_password是新密码。

  练习：使用`set password for`语句修改kangshifu用户的密码，将密码改为`HelloWorld_123`

```mysql
SET PASSWORD FOR 'kangshifu'@'localhost'='HelloWorld_123';
```

**3. 使用UPDATE语句修改普通用户的密码（不推荐）**

  使用root用户登录到MySQL服务器后，可以使用update语句修改MySQL数据库的user表的password字段，从而修改普通用户的密码。

```mysql
UPDATE MySQL.user SET authentication_string=PASSWORD("123456")
WHERE User = "username" AND Host = "hostname";

UPDATE MySQL.user SET PASSWORD=PASSWORD("123456")
WHERE User = "username" AND Host = "hostname";
```

  PASSWORD()函数用来加密用户密码，执行update语句后，需要执行`FLUSH PRIVILEGES`重新加载用户权限。

##### MySQL8密码管理(了解)

  MySQL中记录使用过的历史密码，目前包含如下密码管理功能

* 密码过期：要求定期修改密码
* 密码重用限制：不允许使用旧密码
* 密码强度评估：要求使用高强度的密码

> > MySQL密码管理功能只针对使用基于MySQL授权插件的账号，这些插件有mysql_native_password、sha256_password、caching_sha2_password

###### 密码过期策略

  在MySQL中，数据库管理员可以 手动设置 账号密码过期，也可以建立一个 自动 密码过期策略。

  过期策略可以是 全局的 ，也可以为 每个账号 设置单独的过期策略。

**手动设置立马过期**

```mysql
ALTER USER user PASSWORD EXPIRE;
```

  练习：

```mysql
ALTER USER 'kangshifu'@'localhost' PASSWORD EXPIRE;
```

   该语句将kangshifu用户的密码设置为过期，kangshifu用户仍然可以登录进去数据库，但无法进行查询。密码过期后，只能重新设置新密码，才能正常使用。

**手动设置指定时间过期方式1： 全局**

  如果密码使用时间大于允许时间，服务器会自动设置为过期，不需要手动设置

  MySQL使用`default_password_lifetime`系统变量建立全局密码过期政策。

* 它的默认值是0，表示禁用密码自动过期
* 它允许是正整数N，表示允许密码的生存日期。密码必须每隔N天更改

有两种方式实现

**方式①：使用SQL语句更改该变量的值并持久化**

```mysql
SET PERSIST default_password_lifetime = 180; # 建立全局策略，设置密码每隔180天过期
```

**方式②：配置文件my.cnf中进行维护**

```ini
[mysqld]
default_password_lifetime=180 #建立全局策略，设置密码每隔180天过期**手动设置指定时间过期方式2：单独设置**
```

**手动设置指定时间过期方式2： 单独设置**

  每个账号既可延用全局密码过期策略，也可单独设置策略。在 CREATE USER 和 ALTER USER 语句上加入 PASSWORD EXPIRE 选项可实现单独设置策略。下面是一些语句示例。

```mysql
#设置kangshifu账号密码每90天过期：
CREATE USER 'kangshifu'@'localhost' PASSWORD EXPIRE INTERVAL 90 DAY;
ALTER USER 'kangshifu'@'localhost' PASSWORD EXPIRE INTERVAL 90 DAY;
#设置密码永不过期：
CREATE USER 'kangshifu'@'localhost' PASSWORD EXPIRE NEVER;
ALTER USER 'kangshifu'@'localhost' PASSWORD EXPIRE NEVER;
#延用全局密码过期策略：
CREATE USER 'kangshifu'@'localhost' PASSWORD EXPIRE DEFAULT;
ALTER USER 'kangshifu'@'localhost' PASSWORD EXPIRE DEFAULT;
```

###### 密码重用策略

  MySQL限制使用已用过的密码。重用限制策略基于`密码更改的数量`和`使用的时间`。重用策略可以是全局的，也可以是单独设置

  账号的历史密码包含过去已用过的密码。MySQL基于以下规则来限制密码重用

* 如果账号的密码限制基于密码更改的数量，那么新密码不能从最近限制的密码数量中选择，例如，如果密码更改的最小值为3，那么新密码不能和最近3个密码中任意一个相同
* 如果账号密码限制基于时间，那么新密码不能从规定的时间内选择。例如，如果密码重用周期为60天，新密码不能重最近60天内选择

  MySQL使用`password_history`和`password_reuse_interval`系统变量设置密码重用策略。

* password_history：设置密码重用的数量
* password_reuse_interval：设置密码重用的周期

  这两个值可以在服务器配置文件中进行维护，也可以在运行期间使用SQL语句修改变量的值并持久化

* **手动设置密码重用方式1：全局**

  * **方式①：使用SQL**

  ```mysql
  SET PERSIST password_history = 6; #设置不能选择最近使用过的6个密码
  SET PERSIST password_reuse_interval = 365; #设置不能选择最近一年内的密码
  ```

  * 方式②：my.cnf配置文件

  ```ini
  [mysqld]
  password_history=6
  password_reuse_interval=365
  ```

* 手动设置密码重用方式2：单独设置

  ```mysql
  #不能使用最近5个密码：
  CREATE USER 'kangshifu'@'localhost' PASSWORD HISTORY 5;
  ALTER USER 'kangshifu'@'localhost' PASSWORD HISTORY 5;
  
  #不能使用最近365天内的密码：
  CREATE USER 'kangshifu'@'localhost' PASSWORD REUSE INTERVAL 365 DAY;
  ALTER USER 'kangshifu'@'localhost' PASSWORD REUSE INTERVAL 365 DAY;
  
  #既不能使用最近5个密码，也不能使用365天内的密码
  CREATE USER 'kangshifu'@'localhost'
  PASSWORD HISTORY 5
  PASSWORD REUSE INTERVAL 365 DAY;
  
  ALTER USER 'kangshifu'@'localhost'
  PASSWORD HISTORY 5
  PASSWORD REUSE INTERVAL 365 DAY;
  ```

#### 权限管理

  关于MySQL的权限简单的理解就是MySQL允许你做你权利以内的事，不可以越界，比如只允许你执行SELECT操作，那么就不能执行UPDATE操作。只允许你从某台机器连接MySQL，那么就不能从其他机器连接MySQL

##### 权限列表

  MySQL到底都有哪些权限呢？

```mysql
show privileges;
```

（1） `CREATE和DROP权限` ，可以创建新的数据库和表，或删除（移掉）已有的数据库和表。如果将MySQL数据库中的DROP权限授予某用户，用户就可以删除MySQL访问权限保存的数据库。 

（2）`SELECT、INSERT、UPDATE和DELETE权限` ，允许在一个数据库现有的表上实施操作。 

（3） `SELECT权限`，只有在它们真正从一个表中检索行时才被用到。 

（4） `INDEX权限`， 允许创建或删除索引，INDEX适用于已有的表。如果具有某个表的CREATE权限，就可以在CREATE TABLE语句中包括索引定义。 

（5） `ALTER权限`， 可以使用ALTER TABLE来更改表的结构和重新命名表。 

（6） `CREATE ROUTINE权限`， 用来创建保存的程序（函数和程序），ALTER ROUTINE权限用来更改和删除保存的程序， EXECUTE权限 用来执行保存的程序。 

（7） `GRANT权限`， 允许授权给其他用户，可用于数据库、表和保存的程序。 

（8） `FILE权限`， 使用户可以使用LOAD DATA INFILE和SELECT ... INTO OUTFILE语句读或写服务器上的文件，任何被授予FILE权限的用户都能读或写MySQL服务器上的任何文件（说明用户可以读任何数据库目录下的文件，因为服务器可以访问这些文件）。

  **MySQL的权限如何分布**

| 权限分布 | 可能设置的权限                                               |
| -------- | ------------------------------------------------------------ |
| 表权限   | select、insert、update、delete、create、drop、grant、references、index、alter |
| 列权限   | select、insert、update、references                           |
| 过程权限 | execute、alter routine、grant                                |

##### 授予权限的原则

  权限控制主要是出于安全因素，因此需要遵循以下几个` 经验原则 `：
1、只授予能 `满足需要的最小权限` ，防止用户干坏事。比如用户只是需要查询，那就只给select权限就可以了，不要给用户赋予update、insert或者delete权限。
2、创建用户的时候 `限制用户的登录主机` ，一般是限制成指定IP或者内网IP段。
3、为每个用户 `设置满足密码复杂度的密码` 。
4、 `定期清理不需要的用户` ，回收权限或者删除用户。

##### 授予权限

  给用户授权的方式有 2 种，分别是通过把 角色赋予用户给用户授权 和 直接给用户授权 。用户是数据库的使用者，我们可以通过给用户授予访问数据库中资源的权限，来控制使用者对数据库的访问，消除安全隐患。
  授权命令：

```mysql
GRANT 权限1,权限2,…权限n ON 数据库名称.表名称 TO 用户名@用户地址 [IDENTIFIED BY ‘密码口令’];
```

  该权限如果发现没有该用户，则会直接新建一个用户。

比如：给li4用户用本地命令行方式，授予atguigudb这个库下的所有表的插删改查的权限。

```mysql
GRANT SELECT,INSERT,DELETE,UPDATE ON atguigudb.* TO 'li4'@'localhost' ;
```

  授予通过网络方式登录的joe用户 ，对所有库所有表的全部权限，密码设为123。注意这里唯独不包括grant的权限

```mysql
GRANT ALL PRIVILEGES ON *.* TO 'joe'@'%' IDENTIFIED BY '123';
```

其中：

* ALL PRIVILEGES 表示所有权限，你也可以使用create、update等权限
* ON 表示权限针对那些库和表
* `.`前面表示数据库名，后面表示表名，`*.*`表示所有的数据库和所有表
* TO 表示将权限赋予给某个用户
* 'li4'@'localhost'表示li4用户，@后面为限制主机，可以是ip、ip段、域名以及%，%表示任何地方，注意：这里的%有的版本不包括localhost，只要再加一个localhost的li4用户就行。
* IDENTIFIED BY 指定用户的登录密码

> > 我们在开发应用的时候，经常会遇到一种需求，就是要根据用户的不同，对数据进行横向和纵向的分组。
> >
> > * 所谓横向的分组，就是指用户可以接触到的数据的范围，比如可以看到哪些表的数据；
> > * 所谓纵向的分组，就是指用户对接触到的数据能访问到什么程度，比如能看、能改，甚至是删除。

##### 查看权限

  查看当前用户权限

```mysql
SHOW GRANTS;
# 或
SHOW GRANTS FOR CURRENT_USER;
# 或
SHOW GRANTS FOR CURRENT_USER();
```

  查看某用户的全局权限

```mysql
SHOW GRANTS FOR 'user'@'主机地址' ;
```

##### 收回权限

  收回权限就是取消已经赋予用户的某些权限。**收回用户不必要的权限可以在一定程度上保证系统的安全性**。MySQL中使用` REVOKE`语句 取消用户的某些权限。使用REVOKE收回权限之后，用户账户的记录将从db、host、tables_priv和columns_priv表中删除，但是用户账户记录仍然在user表中保存（删除user表中的账户记录使用DROP USER语句）。

**注意：在将用户账户从user表删除之前，应该收回相应用户的所有权限。**

* 收回权限命令

```mysql
REVOKE 权限1,权限2,…权限n ON 数据库名称.表名称 FROM 用户名@用户地址;
```

* 举例

```mysql
#收回全库全表的所有权限
REVOKE ALL PRIVILEGES ON *.* FROM joe@'%';

#收回mysql库下的所有表的插删改查权限
REVOKE SELECT,INSERT,UPDATE,DELETE ON mysql.* FROM joe@localhost
```

* 注意： `须用户重新登录后才能生效`

> > 尽量使用自己的数据库角色和用户来访问数据库，不用轻易使用root用户，因为root账号放在代码里不安全，一旦泄露，数据库就会完全失去保护

#### 权限表

  MySQL通过权限来**限制用户对数据库的访问**，权限表存放在``mysql数据库``，MySQL数据库系统会根据这些权限表的内容为每个用户赋予相应的权限。这些权限表中最重要的是user表、db表。除此之外还有table_priv表、column_priv表、proc_priv表等。在MySQL启动时，**服务器会将这些数据库中的权限表的权限信息内容读取到内存**

##### user表

  user表是MySQL中最重要的一个权限表， 记录用户账号和权限信息 ，有49个字段。

  如果是在MySQL中的mysql数据库中，那么可以直接查看user表。

```mysql
USE mysql;

DESC user;
```

  如果是在其他数据库，可以使用下面的指令：

```mysql
DESC mysql.user;
```

  这些字段可以分成4类，分别是范围列（或用户列）、权限列、安全列和资源控制列。

**1.范围列（或用户列）**

* host ： 表示连接类型
  * `% `表示所有远程通过 TCP方式的连接
  * `IP 地址 `如 (192.168.1.2、127.0.0.1) 通过制定ip地址进行的TCP方式的连接
  * `机器名` 通过制定网络中的机器名进行的TCP方式的连接
  * `::1` IPv6的本地ip地址，等同于IPv4的 127.0.0.1
  * `localhost` 本地方式通过命令行方式的连接 ，比如mysql -u xxx -p xxx 方式的连接。


* user ： 表示用户名，同一用户通过不同方式链接的权限是不一样的。
* password ： 密码
  * 所有密码串通过 password(明文字符串) 生成的密文字符串。MySQL 8.0 在用户管理方面增加了角色管理，默认的密码加密方式也做了调整，由之前的 SHA1 改为了 SHA2 ，不可逆 。同时加上 MySQL 5.7 的禁用用户和用户过期的功能，MySQL 在用户管理方面的功能和安全性都较之前版本大大的增强了。
  * mysql 5.7 及之后版本的密码保存到 authentication_string 字段中不再使用password 字
    段。

**2.权限列**

* Grant_priv字段
  * 表示是否拥有GRANT权限
* Shutdown_priv字段
  * 表示是否拥有停止MySQL服务的权限
* Super_priv字段
  * 表示是否拥有超级权限
* Execute_priv字段
  * 表示是否拥有EXECUTE权限。拥有EXECUTE权限，可以执行存储过程和函数。
* Select_priv , Insert_priv等
  * 为该用户所拥有的权限。

**3.安全列** 

  安全列只有6个字段，其中两个是ssl相关的（ssl_type、ssl_cipher），用于 加密 ；两个是x509相关的（x509_issuer、x509_subject），用于 标识用户 ；另外两个Plugin字段用于 验证用户身份 的插件，该字段不能为空。如果该字段为空，服务器就使用内建授权验证机制验证用户身份。

**4.资源控制列** 

  资源控制列的字段用来 限制用户使用的资源 ，包含4个字段，分别为：

  ①max_questions，用户每小时允许执行的查询操作次数； 

  ②max_updates，用户每小时允许执行的更新操作次数； 

  ③max_connections，用户每小时允许执行的连接操作次数； 

  ④max_user_connections，用户允许同时建立的连接次数。

**一个小时内用户查询或者连接数量超过资源控制限制，用户将被锁定，直到下一个小时才可以再次执行对应的操作。可以使用grant语句更新这些字段**

查看字段：

```mysql
DESC mysql.user;
```

查看用户, 以列的方式显示数据：

```mysql
SELECT * FROM mysql.user \G;
```

查询特定字段：

```mysql
SELECT host,user,authentication_string,select_priv,insert_priv,drop_priv
FROM mysql.user
```

##### db表

  使用DESCRIBE查看db表的基本结构：

```mysql
DESCRIBE mysql.db;
```

**用户列** 

  db表用户列有3个字段，分别是Host、User、Db。这3个字段分别表示主机名、用户名和数据库名。表示从某个主机连接某个用户对某个数据库的操作权限，这3个字段的组合构成了db表的主键。

**权限列**
  Create_routine_priv和Alter_routine_priv这两个字段决定用户是否具有创建和修改存储过程的权限。

##### tables_priv表和columns_priv表

  tables_priv表用来 对表设置操作权限 ，columns_priv表用来对表的 某一列设置权限 。tables_priv表和columns_priv表的结构：

```mysql
desc mysql.tables_priv;
desc mysql.columns_priv;
```

  tables_priv表有8个字段，分别是Host、Db、User、Table_name、Grantor、Timestamp、Table_priv和Column_priv，各个字段说明如下：

* Host 、 Db 、 User 和 Table_name 四个字段分别表示主机名、数据库名、用户名和表名。
* Grantor表示修改该记录的用户。Timestamp表示修改该记录的时间。
* Table_priv 表示对象的操作权限。包括Select、Insert、Update、Delete、Create、Drop、Grant、References、Index和Alter。
* Column_priv字段表示对表中的列的操作权限，包括Select、Insert、Update和References。

  其中Column_name用来指定对哪些数据列具有权限操作。

##### procs_priv表

  procs_priv表可以对 存储过程和存储函数设置操作权限 。

```mysql
desc mysql.procs_priv;
```

* Host 、 Db 、 User 3个字段分别表示主机名、数据库名、用户名
* Routine_name 表示存储过程或函数过程
* Routine_type表示存储过程或函数类型，Routine_type字段只有两个值，分别是PROCEDURE和FUNCTION。PROCEDURE表示存储过程，FUNCTION表示函数
* Grantor是插入或修改该记录的用户
* Proc_priv 表示拥有的权限，包括Execute、Alter Routine、Grant三中
* timestamp 表示记录更新时间

#### 访问控制(了解)

  正常情况下，并不希望每个用户都可以执行所有的数据库操作。当MySQL允许一个用户执行各种操作时，它将首先核实该用户向MySQL服务器发送的连接请求，然后确认用户的操作是否被允许。这个过程称为MySQL访问控制过程，MySQL的访问控制过程分为两个阶段：`连接核实阶段`和`请求核实阶段`。

##### 连接核实阶段

  当用户试图连接MySQL服务器时，服务器基于用户的身份以及用户是否能提供正确的密码验证身份来确定接受或者拒绝连接。即客户端用户会在连接请求中提供用户名、主机地址、用户密码，MySQL服务器接收到用户请求后，会**使用user表中的host、user和authentication_string这3个字段匹配客户端提供信息**。
  服务器只有在user表记录的Host和User字段匹配客户端主机名和用户名，并且提供正确的密码时才接受连接。**如果连接核实没有通过，服务器就完全拒绝访问；否则，服务器接受连接，然后进入阶段2等待用户请求。**

##### 请求核实阶段

  一旦建立了连接，服务器就进入了访问控制的阶段2，也就是请求核实阶段。对此连接上进来的每个请求，服务器检查该请求要执行什么操作、是否有足够的权限来执行它，这正是需要授权表中的权限列发挥作用的地方。**这些权限可以来自user、db、table_priv和column_priv表**。
  确认权限时，MySQL首先 `检查user表` ，如果指定的权限没有在user表中被授予，那么MySQL就会继续 `检查db表` ，db表是下一安全层级，其中的权限限定于数据库层级，在该层级的SELECT权限允许用户查看指定数据库的所有表中的数据；如果在该层级没有找到限定的权限，则MySQL继续 检查`tables_priv`表 以及` columns_priv`表 ，如果所有权限表都检查完毕，但还是没有找到允许的权限操作，MySQL将 返回错误信息 ，用户请求的操作不能执行，操作失败。

> > 提示： MySQL通过向下层级的顺序（从user表到columns_priv表）检查权限表，但并不是所有的权限都要执行该过程。例如，一个用户登录到MySQL服务器之后只执行对MySQL的管理操作，此时只涉及管理权限，因此MySQL只检查user表。另外，如果请求的权限操作不被允许，MySQL也不会继续检查下一层级的表。

#### 角色管理

##### 角色的理解

  角色是权限的集合，可以为角色添加或移除权限，用户可以被赋予角色，也可以被赋予角色中的权限。

  引入角色的目的是 `方便管理拥有相同权限的用户` 。**恰当的权限设定，可以确保数据的安全性，这是至关重要的**。

##### 创建角色

  创建角色使用 CREATE ROLE 语句，语法如下：

```mysql
CREATE ROLE 'role_name'[@'host_name'] [,'role_name'[@'host_name']]...
```

  角色名称的命名规则和用户名类似。如果 host_name省略，默认为% ， role_name不可省略 ，不可为空。

  练习：我们现在需要创建一个经理的角色，就可以用下面的代码：

```mysql
CREATE ROLE 'manager'@'localhost';
```

  如果不给权限，刚开始创建的角色权限很低。

  这里创建了一个角色，角色名称是“manager”，角色可以登录的主机是localhost，当然你也可以直接创建角色，不加localhost

```mysql
CREATE ROLE 'manager';
```

  如果不写主机名，MySQL默认通配符是%。

  还可以一次创建多个角色

```mysql
CREATE ROLE 'manager', 'app_developer', 'app_read';
```

##### 给角色赋予权限

  创建角色之后，默认这个角色是没有任何权限的，我们需要给角色授权。给角色授权的语法结构是：

```mysql
GRANT privileges ON table_name TO 'role_name'[@'host_name'];
```

  上述语句中privileges代表权限的名称，多个权限以逗号隔开。可使用SHOW语句查询权限名称。

```mysql
SHOW PRIVILEGES\G
```

  练习1：我们现在想给经理角色授予商品信息表、盘点表和应付账款表的只读权限，就可以用下面的代码来实现：

```mysql
GRANT SELECT ON demo.settlement TO 'manager';
GRANT SELECT ON demo.goodsmaster TO 'manager';
GRANT SELECT ON demo.invcount TO 'manager';
```

##### 查看角色的权限

  查看root用户权限

```mysql
SHOW GRANTS;
```

  赋予角色权限之后，我们可以通过 SHOW GRANTS 语句，来查看权限是否创建成功了：

```mysql
SHOW GRANTS FOR 'manager';
```

  只要你创建了一个角色，系统就会自动给你一个“ USAGE ”权限，意思是 `连接登录数据库的权限` 。代码的最后三行代表了我们给角色“manager”赋予的权限，也就是对商品信息表、盘点表和应付账款表的只读权限。
  结果显示，库管角色拥有商品信息表的只读权限和盘点表的增删改查权限。

##### 回收角色的权限

  角色授权后，可以对角色的权限进行维护，对权限进行添加或撤销。添加权限使用GRANT语句，与角色授权相同。撤销角色或角色权限使用REVOKE语句。
  修改了角色的权限，会影响拥有该角色的账户的权限。
  撤销角色权限的SQL语法如下：

```mysql
REVOKE privileges ON tablename FROM 'rolename';
```

  练习1：撤销school_write角色的权限。 

  （1）使用如下语句撤销school_write角色的权限。

```mysql
REVOKE INSERT, UPDATE, DELETE ON school.* FROM 'school_write';
```

  （2）撤销后使用SHOW语句查看school_write对应的权限，语句如下。

```mysql
SHOW GRANTS FOR 'school_write';
```

##### 删除角色

  当我们需要对业务重新整合的时候，可能就需要对之前创建的角色进行清理，删除一些不会再使用的角色。删除角色的操作很简单，你只要掌握语法结构就行了。

```mysql
DROP ROLE role [,role2]...
```

  注意， 如果你删除了角色，那么用户也就失去了通过这个角色所获得的所有权限 。

  练习：执行如下SQL删除角色school_read。

```mysql
DROP ROLE 'school_read';
```

##### 给用户赋予角色

  角色创建并授权后，要赋给用户并处于 `激活状态 `才能发挥作用。给用户添加角色可使用GRANT语句，语法形式如下：

```mysql
GRANT role [,role2,...] TO user [,user2,...];
```

  在上述语句中，role代表角色，user代表用户。可将多个角色同时赋予多个用户，用逗号隔开即可。
  练习：给kangshifu用户添加角色school_read权限。 

  （1）使用GRANT语句给kangshifu添加school_read权限，SQL语句如下。

```mysql
GRANT 'school_read' TO 'kangshifu'@'localhost';
```

  （2）添加完成后使用SHOW语句查看是否添加成功，SQL语句如下。

```mysql
SHOW GRANTS FOR 'kangshifu'@'localhost';
```

  （3）使用kangshifu用户登录，然后查询当前角色，如果角色未激活，结果将显示NONE。SQL语句如下。

```mysql
SELECT CURRENT_ROLE();
```

  如果结果为none，说明当前用户没有角色。

  或者你赋予角色的用户去登录、操作，如果显示没有任何权限，这是因为，**MySQL中创建了角色之后，默认都是没有被激活的**，必须手动激活，激活以后才能拥有角色对应的权限。 

##### 激活角色

**方式1：使用set default role 命令激活角色**

```mysql
SET DEFAULT ROLE ALL TO 'kangshifu'@'localhost';
```

  使用 SET DEFAULT ROLE 为下面4个用户默认激活所有已拥有的角色如下：

```mysql
SET DEFAULT ROLE ALL TO
'dev1'@'localhost',
'read_user1'@'localhost',
'read_user2'@'localhost',
'rw_user1'@'localhost';
```

> > 用户需要退出重新登录，才能看到赋予的角色

**方式2：将activate_all_roles_on_login设置为ON**

  默认情况：

```mysql
# 结果为 OFF
show variables like 'activate_all_roles_on_login';
```

  修改：

```mysql
SET GLOBAL activate_all_roles_on_login=ON;
```

  这条 SQL 语句的意思是，对 `所有角色永久激活` 。运行这条语句之后，用户才真正拥有了赋予角色的所有权限。

##### 撤销用户的角色

  撤销用户角色的SQL语法如下：

```mysql
REVOKE role FROM user;
```

  练习：撤销kangshifu用户的school_read角色。 （1）撤销的SQL语句如下

```mysql
REVOKE 'school_read' FROM 'kangshifu'@'localhost';
```

  （2）撤销后，执行如下查询语句，查看kangshifu用户的角色信息

```mysql
SHOW GRANTS FOR 'kangshifu'@'localhost';
```

  执行发现，用户kangshifu之前的school_read角色已被撤销。

##### 设置强制角色(mandatory role)

  强制角色就是给每个创建的用户的默认角色，不需要手动设置。强制角色无法被`REVOKE`或`DROP`

  方式1：服务启动前设置

```mysql
[mysqld]
mandatory_roles='role1,role2@localhost,r3@%.atguigu.com'
```

  方式2：运行时设置

```mysql
SET PERSIST mandatory_roles = 'role1,role2@localhost,r3@%.example.com'; #系统重启后仍然有效
SET GLOBAL mandatory_roles = 'role1,role2@localhost,r3@%.example.com'; #系统重启后失效
```

#### 配置文件的使用

##### 配置文件的格式

  与在命令行中指定启动选项不同的是，配置文件中的启动选项被划分为若干组，每个组有一个组名，使用`[]`包裹。

```ini
[server]
(具体的启动选项...)

[mysqld]
(具体的启动选项...)

[mysqld_safe]
(具体的启动选项...)

[client]
(具体的启动选项...)

[mysql]
(具体的启动选项...)

[mysqladmin]
(具体的启动选项...)
```

  每个组可以定义多个启动项，以`[server]`组为例，看一下填写启动项的形式。

```ini
[server]
option1             #option1 不需要添加选项值
option2=value       #option2 需要添加选项值
```

  在配置文件中指定启动选项的语法类似命令行语法，但是配置文件中指定的启动选项不允许加`--`前缀，并且每行只指定一个启动选项，而且`=`周围可以有空白符号（命令行中选项名、=、选项值之间不能有空白字符）。另外，在配置文件中可以使用`#`添加注释。

##### 启动命令与选项组

  配置文件中不同的选项组是给不同的启动命令使用的，不过有两个启动组比较特别

* `[server]` 组下边的启动选项将作用于所有服务器选项
* `[client]` 组下边的启动选项将作用于所有服务器选项

| 启动命令       | 类别       | 能读取的组                                |
| -------------- | ---------- | ----------------------------------------- |
| `mysqld`       | 启动服务器 | `[server]`、`[mysqld]`                    |
| mysqld_safe    | 启动服务器 | `[server]`、`[mysqld]`、`[mysqld_safe]`   |
| `mysql.server` | 启动服务器 | `[server]`、`[mysqld]`、`[mysqld.server]` |
| `mysql`        | 启动服务器 | `[client]`、`[mysql]`                     |
| `mysqladmin`   |            | `[client]`、`[mysqladmin]`                |
| `mysqldump`    | 启动服务器 | `[client]`、`[mysqldump]`                 |

  比如在`.ini`配置文件中添加一些内容：

```ini
[server]
skip-networking
default-storage-engine=MyISAM
```

  然后直接用mysqld启动服务器程序

```bash
mysqld
```

  虽然在命令行没有添加启动项，但是在程序启动时，就会到默认配置文件路径下找配置文件。mysqld的命令可以读取到`[server]`下的启动选项，所以skip-networking和default-storage-engine=MyISAM两个选项是生效的。

##### 特定MySQL版本的专用选项

  我们可以在选项组添加MySQL版本号，比如对于`[mysqld]`来说，我们可以定义一个`[mysqld-5.7]`的选项组，它的含义与`[mysqld]`一样，但只有MySQL5.7的版本才能使用。

##### 同一个配置文件多个组的优先级

  我们说同一个命令可以访问配置文件中的多个组，比如`[mysqld]`、`[server]`组，如果在同一个配置文件中，比如`~/.my.cnf`，在这些组出现同样的配置项，比如：

```ini
[server]
default-storage-engine=MyISAM

[mysqld]
default-storage-engine=InnoDB
```

  那么，以最后一个出现的组的启动项为准，比如上面的例子中，以`[mysqld]`为准，也就是数据库默认存储引擎为InnoDB。

##### 命令行和配置文件中启动项的区别

  在命令行上指定的绝大部分启动选项都可以放到配置文件中，但是有一些选项是专门为命令行设计的，比如说`default-extra-file`、`default-file`这样的选项本身就是为了指定配置文件的路径，在放到配置文件中执行就没有什么意义了。

  如果同一个启动选项即出现在配置文件，又出现在命令行，那么以**命令行启动项为准**，如在配置文件中：

```ini
[mysqld]
default-storage-engine=InnoDB
```

  但是我们的启动命令是

```bash
mysql.server start --default-storage-engines=MyISAM;
```

  那么最后的`default-storage-engines`为`MyISAM`

### 逻辑结构

#### 逻辑架构剖析

##### 服务器处理客户端请求

  首先MySQL是典型的C/S架构，即`Client/Server架构`，服务器端程序使用的是`mysqld`。

  不论客户端进程和服务器端进程是采用哪种方式通信，最后实现的效果是：**客户端进程向服务端进程发送一段文本（SQL语句），服务器进程处理后再向客户端进程发送一段文本（处理结果）**

  那服务器进程对客户端进程发送的请求做了什么处理，才能产生最后的处理结果呢？这里以查询请求为 例展示：

![image-20220903132124127](D:/typora复制的图片/image-20220903132124127.png)

  具体展开看一下

![image-20220903145916908](D:/typora复制的图片/image-20220903145916908.png)

##### Connectors

  Connectors，指的是不同语言中与MySQL的交互。MySQL首先是一个网络程序，在TCP之上定义了自己的应用层协议。所以要使用MySQL，我们可以编写代码，跟MySQL Server建立TCP连接，之后按照其定义好的协议进行交互。或者比较方便的办法是调用SDK，比如Native C API、JDBC、PHP等各种语言Mysql Connector，或者通过ODBC。但**通过SDK访问MySQL，本质上还是在TCP连接上通过MySQL协议跟MySQL进行交互**。

##### 第1层：连接层

  系统（客户端）访问 `MySQL` 服务器前，做的第一件事就是建立` TCP` 连接。 

  经过三次握手建立连接成功后， `MySQL` 服务器对 TCP 传输过来的账号密码做身份认证、权限获取。 

* 用户名或密码不对，会收到一个Access denied for user错误，客户端程序结束执行
* 用户名密码认证通过，会从权限表查出账号拥有的权限与连接关联，之后的权限判断逻辑，都将依 赖于此时读到的权限 

  一个系统只会和MySQL服务器建立一个连接吗？ 只有一个系统和MySQL建立连接吗？

  当然不是，多个系统都可以和MySQL服务器建立连接，每个系统建立的连接不止一个。所以，为了解决TCP无限创建与TCP频繁创建销毁所带来的资源损耗、性能下降问题。MySQL服务器里有专门的TCP连接池限制连接次数，采用长连接模式复用TCP连接，来解决上述问题。

 `TCP` 连接收到请求后，必须要分配给一个线程专门与这个客户端的交互。所以还会有个线程池，去走后面的流程。每一个连接从线程池中获取线程，省去了创建和销毁线程的开销。

  所以**连接管理**的职责就是负责认证、管理连接、获取权限信息。

##### 第2层：服务层

  第二层架构主要完成大多数的核心服务功能，如SQL接口，并完成缓存的查询，SQL的分析和优化及部分内置函数的执行。所有跨存储引擎的功能也在这一层实现，如过程、函数等。

  在该层，服务器会解析查询并创建相应的内部解析树，并对其完成相应的优化；如确定查询表的顺序，是否利用索引等，最后生成相应的执行操作。

  如果是SELECT语句，服务器还会查询内部缓存。如果缓存空间足够大，这样在解决大量读操作的环境中能够很好的提升系统的性能。

* SQL  Interface: SQL接口 
  * 接收用户的SQL命令，并且返回用户需要查询的结果。比如SELECT ... FROM就是调用SQL Interface 
  * MySQL支持DML（数据操作语言）、DDL（数据定义语言）、存储过程、视图、触发器、自定义函数等多种SQL语言接口

* Parser: 解析器 
  * 在解析器中对 SQL 语句进行语法分析、语义分析。将SQL语句分解成数据结构，并将这个结构传递到后续步骤，以后SQL语句的传递和处理就是基于这个结构的。如果在分解构成中遇到错误，那么就说明这个SQL语句是不合理的。
  *  在SQL命令传递到解析器的时候会被解析器验证和解析，并为其创建 `语法树` ，并根据数据字典丰富查询语法树，会 `验证该客户端是否具有执行该查询的权限` 。创建好语法树后，MySQL还会对SQl查询进行语法上的优化，进行查询重写。

* Optimizer: 查询优化器 

  * SQL语句在语法解析之后、查询之前会使用查询优化器确定 SQL 语句的执行路径，生成一个 执行计划 。

  *  这个执行计划表明应该 使用哪些索引 进行查询（全表检索还是使用索引检索），表之间的连 接顺序如何，最后会按照执行计划中的步骤调用存储引擎提供的方法来真正的执行查询，并将 查询结果返回给用户。 

  * 它使用“ 选取-投影-连接 ”策略进行查询。

    ```mysql
    SELECT id,name FROM student WHERE gender = '女';
    ```

    例如： 这个SELECT查询先根据WHERE语句进行 选取 ，而不是将表全部查询出来以后再进行gender过 滤。 这个SELECT查询先根据id和name进行属性 投影 ，而不是将属性全部取出以后再进行过 滤，将这两个查询条件 连接 起来生成最终查询结果。 

* Caches & Buffers： 查询缓存组件
  * MySQL内部维持着一些Cache和Buffer，比如Query Cache用来缓存一条SELECT语句的执行结 果，如果能够在其中找到对应的查询结果，那么就不必再进行查询解析、优化和执行的整个过 程了，直接将结果反馈给客户端。
  * 这个缓存机制是由一系列小缓存组成的。比如表缓存，记录缓存，key缓存，权限缓存等  
  * 这个查询缓存可以在 `不同客户端之间共享` 。 
  * 从MySQL 5.7.20开始，不推荐使用查询缓存，`并在 MySQL 8.0中删除` 。

 ```tex
 小故事：
 如果我问你9+8×16-3×2×17的值是多少，你可能会用计算器去算一下，最终结果35。如果再问你一遍9+8×16-
 3×2×17的值是多少，你还用再傻呵呵的再算一遍吗？我们刚刚已经算过了，直接说答案就好了。
 ```

##### 第3层：引擎层

  和其他数据库相比MySQL有点与众不同，它的架构可以在多种不同场景中应用并发挥良好作用，主要体现在存储引擎的架构上，插件式的存储引擎架构将查询处理和其他的系统任务以及数据的存储提取相分离。这种架构可以根据业务的需求和实际需求选择合适的存储引擎。同时开源的MySQL还允许开发人员设置自己的存储引擎

  这种高效的模块化架构为那些希望专门针对特定应用程序需求（例如数据仓库、事务处理或高可用性情况）的人提供巨大好处，同时享受使用一组独立于任何接口和服务的优势存储引擎。

  插件式存储引擎层（ Storage Engines），`真正的负责了MySQL中数据的存储和提取，对物理服务器级别 维护的底层数据执行操作`，服务器通过API与存储引擎进行通信。不同的存储引擎具有的功能不同，这样我们可以根据自己的实际需要进行选取。

  MySQL 8.0.25默认支持的存储引擎如下：

```mysql
SHOW ENGINES;
```

##### 存储层

  所有的数据，数据库、表的定义，表的每一行的内容，索引，都是存在 `文件系统` 上，以 `文件` 的方式存 在的，并完成与存储引擎的交互。当然有些存储引擎比如InnoDB，也支持不使用文件系统直接管理裸设 备，但现代文件系统的实现使得这样做没有必要了。在文件系统之下，可以使用本地磁盘，可以使用 DAS、NAS、SAN等各种存储系统。

##### 小结

  MySQL架构图本节开篇所示。下面为了熟悉SQL执行流程方便，我们可以简化如下：

![image-20220903145417340](D:/typora复制的图片/image-20220903145417340.png)

  简化为三层结构： 

1.   **连接层**：客户端和服务器端建立连接，客户端发送 SQL 至服务器端；
2.   **SQL 层（服务层）**：对 SQL 语句进行查询处理；与数据库文件的存储方式无关； 
3.   **存储引擎层**：与数据库文件打交道，负责数据的存储和读取。

#### SQL执行流程

##### MySQL 中的 SQL执行流程

![image-20220903151319785](D:/typora复制的图片/image-20220903151319785.png)

**MySQL的查询流程**

  **1. 查询缓存**：Server 如果在查询缓存中发现了这条 SQL 语句，就会直接将结果返回给客户端；如果没有，就进入到解析器阶段。需要说明的是，因为查询缓存往往效率不高，所以在 MySQL8.0 之后就抛弃了这个功能。 

  **大多数情况查询缓存就是个鸡肋，为什么呢？**

```mysql
SELECT employee_id,last_name FROM employees WHERE employee_id = 101;
```

  查询缓存是提前把查询结果缓存起来，这样下次不需要执行就可以直接拿到结果。需要说明的是，在 MySQL 中的查询缓存，不是缓存查询计划，而是查询对应的结果。这就意味着查询匹配的 `鲁棒性大大降低` ，只有 `相同的查询操作才会命中查询缓存` 。两个查询请求在任何字符上的不同（例如：空格、注释、 大小写），都会导致缓存不会命中。因此 MySQL 的 `查询缓存命中率不高` 。

  同时，如果查询请求中包含某些系统函数、用户自定义变量和函数、一些系统表，如 mysql 、 information_schema、 performance_schema 数据库中的表，那这个请求就不会被缓存。以某些系统函数 举例，可能同样的函数的两次调用会产生不一样的结果，比如`函数 NOW` ，每次调用都会产生最新的当前 时间，如果在一个查询请求中调用了这个函数，那即使查询请求的文本信息都一样，那不同时间的两次 查询也应该得到不同的结果，如果在第一次查询时就缓存了，那第二次查询的时候直接使用第一次查询 的结果就是错误的！

  此外，既然是缓存，那就有它 `缓存失效的时候` 。MySQL的缓存系统会监测涉及到的每张表，只要该表的 结构或者数据被修改，如对该表使用了 `INSERT `、 `UPDATE `、 `DELETE `、 `TRUNCATE TABLE `、` ALTER TABLE` 、` DROP TABLE` 或 `DROP DATABASE` 语句，那使用该表的所有高速缓存查询都将变为无效并从高速缓存中删除！对于 `更新压力大的数据库` 来说，查询缓存的命中率会非常低。

  **总之，因为查询缓存往往弊大于利，查询缓存的失效非常频繁。**

  一般建议大家在静态表里使用查询缓存，什么叫`静态表`呢？就是一般我们极少更新的表。比如，一个系统配置表、字典表，这张表上的查询才适合使用查询缓存。好在MySQL也提供了这种“`按需使用`”的方式。你可以将 my.cnf 参数 query_cache_type 设置成 DEMAND，代表当 sql 语句中有 SQL_CACHE关键字时才缓存。比如：

```ini
# query_cache_type 有3个值。 0代表关闭查询缓存OFF，1代表开启ON，2代表(DEMAND)

query_cache_type=2
```

  这样对于默认的SQL语句都不使用查询缓存。而对于你确定要使用查询缓存的语句，可以供SQL_CACHE显示指定，像下面这个语句一样：

```mysql
SELECT SQl_CACHE * FROM test WHERE ID=5;
```

  如果开启查询缓存，但是查询语句时，不想经过缓存，那么就可以使用`SQL_NO_CHACHE`

```mysql
SELECT SQl_NO_CACHE * FROM test WHERE ID=5;
```

  查看当前 mysql 实例是否开启缓存机制

```mysql
# MySQL5.7中：
show global variables like "%query_cache_type%";
```

  监控查询缓存的命中率：

```mysql
show status like '%Qcache%';
```

  运行结果解析：

  `Qcache_free_blocks`: 表示查询缓存中海油多少剩余的blocks，如果该值显示较大，则说明查询缓存中的`内部碎片`过多了，可能在一定的时间进行整理。

  `Qcache_free_memory`: 查询缓存的内存大小，通过这个参数可以很清晰的知道当前系统的查询内存是否够用，DBA可以根据实际情况做出调整。

  `Qcache_hits`: 表示有 `多少次命中缓存`。我们主要可以通过该值来验证我们的查询缓存的效果。数字越大，缓存效果越理想。

  `Qcache_inserts`: 表示`多少次未命中然后插入`，意思是新来的SQL请求在缓存中未找到，不得不执行查询处理，执行查询处理后把结果insert到查询缓存中。这样的情况的次数越多，表示查询缓存应用到的比较少，效果也就不理想。当然系统刚启动后，查询缓存是空的，这也正常。

  `Qcache_lowmem_prunes`: 该参数记录有`多少条查询因为内存不足而被移除`出查询缓存。通过这个值，用户可以适当的调整缓存大小。

  `Qcache_not_cached`: 表示因为query_cache_type的设置而没有被缓存的查询数量。

  `Qcache_queries_in_cache`: 当前缓存中`缓存的查询数量`。

  `  Qcache_total_blocks`: 当前缓存的block数量。

**2. 解析器：**在解析器中对 SQL 语句进行语法分析、语义分析。

  如果没有命中查询缓存，就要开始真正执行语句了。首先，MySQL需要知道你要做什么，因此需要对SQL语句做解析。SQL语句的分析分为词法分析与语法分析。

  分析器先做“ **词法分析** ”。你输入的是由多个字符串和空格组成的一条 SQL 语句，MySQL 需要识别出里面 的字符串分别是什么，代表什么。 MySQL 从你输入的"select"这个关键字识别出来，这是一个查询语 句。它也要把字符串“T”识别成“表名 T”，把字符串“ID”识别成“列 ID”。

  接着，要做“ **语法分析** ”。根据词法分析的结果，语法分析器（比如：Bison）会根据语法规则，判断你输 入的这个 SQL 语句是否 满足 MySQL 语法 。

  如果SQL语句正确，则会生成一个这样的语法树：

![image-20220903153547607](D:/typora复制的图片/image-20220903153547607.png)

  SQL词法分析步骤：

![image-20220906085802010](D:/typora复制的图片/image-20220906085802010.png)

**3.优化器**：在优化器中会确定 SQL 语句的执行路径，比如是根据` 全表检索` ，还是根据 `索引检索` 等。 

  经过解释器，MySQL就知道你要做什么了。在开始执行之前，还要先经过优化器的处理。**一条查询可以有很多种执行方式，最后都返回相同的结果。优化器的作用就是找到这其中最好的执行计划**。

  比如：优化器是在表里面有多个索引的时候，决定使用哪个索引；或者在一个语句有多表关联 (join) 的时候，决定各个表的连接顺序，还有表达式简化、子查询转为连接、外连接转为内连接等。

  举例：如下语句是执行两个表的 join：

```mysql
select * from test1 join test2 using(ID)
where test1.name='zhangwei' and test2.name='mysql高级课程';
```

```mysq
方案1：可以先从表 test1 里面取出 name='zhangwei'的记录的 ID 值，再根据 ID 值关联到表
test2，再判断 test2 里面 name的值是否等于 'mysql高级课程'。

方案2：可以先从表 test2 里面取出 name='mysql高级课程' 的记录的 ID 值，再根据 ID 值关联
到 test1，再判断 test1 里面 name的值是否等于 zhangwei。

这两种执行方法的逻辑结果是一样的，但是执行的效率会有不同，而优化器的作用就是决定选择使用哪
一个方案。优化器阶段完成后，这个语句的执行方案就确定下来了，然后进入执行器阶段。

如果你还有一些疑问，比如优化器是怎么选择索引的，有没有可能选择错等。后面讲到索引我们再谈。
```

  在查询优化器中，可以分为 `逻辑查询` 优化阶段和 `物理查询` 优化阶段。

  **逻辑查询优化**就是通过改变SQL语句的内容来使得SQL查询更高效，同时为物理查询优化提供更多的候选执行计划。通常采用的方式是对SQL语句进行`等价变换`，对查询进行`重写`，而查询重写的数学基础就是关系代数。对条件表达式进行等价谓词重写、条件简化，对视图进行重写，对子查询进行优化，对连接语义进行了外连接消除、嵌套连接消除等。

  **物理查询优化**是基于关系代数进行的查询重写，而关系代数的每一步都对应着物理计算，这些物理计算往往存在多种算法，因此需要计算各种物理路径的代价，从中选择代价最小的作为执行计划。在这个阶段里，对于单表和多表连接的操作，需要高效地`使用索引`，提升查询效率。

**4. 执行器**： 截止到现在，还没有真正去读写真实的表，仅仅只是产出了一个·。于是就进入了 执行器阶段 。

  在执行之前需要判断该用户是否 `具备权限` 。如果没有，就会返回权限错误。如果具备权限，就执行 SQL 查询并返回结果。在 MySQL8.0 以下的版本，如果设置了查询缓存，这时会将查询结果进行缓存。

```mysql
select * from test where id=1;
```

  比如：表 test 中，`ID 字段没有索引`，那么执行器的执行流程是这样的：

```mysql
调用 InnoDB 引擎接口取这个表的第一行，判断 ID 值是不是1，如果不是则跳过，如果是则将这行存
在结果集中；调用引擎接口取“下一行”，重复相同的判断逻辑，直到取到这个表的最后一行（全表检索）

执行器将上述遍历过程中所有满足条件的行组成的记录集作为结果集返回给客户端
```

  至此，这个语句就执行完成了。对于有索引的表，执行的逻辑也差不多。

  SQL 语句在 MySQL 中的流程是： **SQL语句→查询缓存→解析器→优化器→执行器** 。

![image-20220906090249742](D:/typora复制的图片/image-20220906090249742.png)

##### MySQL8中SQL执行原理

  **确认profiling 是否开启**

  了解查询语句底层执行的过程：`select @profiling` 或者 `show variables like '%profiling'` 查看是否开启计划。开启它可以让MySQL收集在SQL执行时所使用的资源情况，命令如下：

```mysql
select @@profiling;
# 或
show variables like 'profiling';
```

  profiling=0 代表关闭，我们需要把 profiling 打开，即设置为 1：

```mysql
set profiling=1;
```

**多次执行相同SQL查询**

  然后我们执行一个 SQL 查询（你可以执行任何一个 SQL 查询）：

```mysql
select * from employees;
```

**查看profiles**

```mysql
show profiles; # 显示最近的几次查询
```

**查看profile**

  显示执行计划，查看程序的执行步骤：

```mysql
show profile;
```

  当然你也可以查询指定的 Query ID，比如：

```mysql
show profile for query 7;
```

  查询 SQL 的执行时间结果和上面是一样的。 此外，还可以查询更丰富的内容：

  语法及类型：

```mysql
Syntax:
SHOW PROFILE [type [, type] ... ]
	[FOR QUERY n]
	[LIMIT row_count [OFFSET offset]]

type: {
	| ALL -- 显示所有参数的开销信息
	| BLOCK IO -- 显示IO的相关开销
	| CONTEXT SWITCHES -- 上下文切换相关开销
	| CPU -- 显示CPU相关开销信息
	| IPC -- 显示发送和接收相关开销信息
	| MEMORY -- 显示内存相关开销信息
	| PAGE FAULTS -- 显示页面错误相关开销信息
	| SOURCE -- 显示和Source_function,Source_file,Source_line 相关的开销信息
	| SWAPS -- 显示交换次数相关的开销信息
}
```

  例如：查询cpu 和 io 阻塞等参数

```mysql
show profile cpu,block io for query 6;
```

   发现两次查询当前情况都一致，说明没有缓存。

`在 8.0 版本之后，MySQL 不再支持缓存的查询`。一旦数据表有更新，缓存都将清空，因此只有数据表是静态的时候，或者数据表很少发生变化时，使用缓存查询才有价值，否则如果数据表经常更新，反而增加了 SQL 的查询时间。

##### MySQL5.7中SQL执行原理

  上述操作在MySQL5.7中测试，发现前后两次相同的sql语句，执行的查询过程仍然是相同的。不是会使用 缓存吗？这里我们需要 **显式开启查询缓存模式** 。在MySQL5.7中如下设置：

**1. 配置文件中开启查询缓存**

  在 /etc/my.cnf 中新增一行：

```ini
query_cache_type=1;
```

**2. 重启mysql服务**

```bash
# linux 命令行命令
systemctl restart mysqld
```

**3. 开启查询执行计划**

  由于重启过服务，需要重新执行如下指令，开启profiling。

```mysql
set profiling=1;
```

**4. 执行语句两次：**

```mysql
# 第一次
select * from locations;

# 第二次
select * from locations;
```

**5. 查看profiles**

```mysql
SHOW PROFILES;
```

**6. 查看profile**

```mysql
show profile;
```

  查看Query_ID为1和2的数据：

```mysql
 show profile for query 1;
 
 show profile for query 2;
```

  执行编号2时，比执行编号1时少了很多信息，可以看出查询语句直接从缓存中 获取数据。

##### SQL语法顺序

  随着Mysql版本的更新换代，其优化器也在不断的升级，优化器会分析不同执行顺序产生的性能消耗不同 而动态调整执行顺序。 

  需求：查询每个部门年龄高于20岁的人数且高于20岁人数不能少于2人，显示人数最多的第一名部门信息 下面是经常出现的查询顺序：

![image-20220903225510708](D:/typora复制的图片/image-20220903225510708.png)

##### Oracle中的SQL执行流程(了解)

  Oracle 中采用了` 共享池` 来判断 SQL 语句是否存在缓存和执行计划，通过这一步骤我们可以知道应该采用 硬解析还是软解析。 

  先来看下 SQL 在 Oracle 中的执行过程：

![image-20220903231149424](D:/typora复制的图片/image-20220903231149424.png)

  从上面这张图中可以看出，SQL 语句在 Oracle 中经历了以下的几个步骤。

**1.语法检查**：检查 SQL 拼写是否正确，如果不正确，Oracle 会报语法错误。 

**2.语义检查**：检查 SQL 中的访问对象是否存在。比如我们在写 SELECT 语句的时候，列名写错了，系统就会提示错误。语法检查和语义检查的作用是保证 SQL 语句没有错误。

**3.权限检查**：看用户是否具备访问该数据的权限

**4.共享池检查**：共享池（Shared Pool）是一块内存池，**最主要的作用是缓存 SQL 语句和该语句的执行计划**。Oracle 通过检查共享池是否存在 SQL 语句的执行计划，来判断进行软解析，还是硬解析。那软解析 和硬解析又该怎么理解呢？

  在共享池中，Oracle 首先对 SQL 语句进行` Hash 运算` ，然后根据 Hash 值在库缓存（Library Cache）中 查找，如果 `存在 SQL 语句的执行计划` ，就直接拿来执行，直接进入“执行器”的环节，这就是 `软解析` 。 如果没有找到 SQL 语句和执行计划，Oracle 就需要创建解析树进行解析，生成执行计划，进入“优化器” 这个步骤，这就是` 硬解析 `。

  5.`优化器`：优化器中就是要进行硬解析，也就是决定怎么做，比如创建解析树，生成执行计划。 

  6.`执行器`：当有了解析树和执行计划之后，就知道了 SQL 该怎么被执行，这样就可以在执行器中执行语句了。

  共享池是 Oracle 中的术语，包括了库缓存，数据字典缓冲区等。我们上面已经讲到了库缓存区，它主要 缓存 SQL 语句和执行计划。而 `数据字典缓冲区` 存储的是 Oracle 中的对象定义，比如表、视图、索引等对象。当对 SQL 语句进行解析的时候，如果需要相关的数据，会从数据字典缓冲区中提取。

  `库缓存` 这一个步骤，决定了 SQL 语句是否需要进行硬解析。为了提升 SQL 的执行效率，我们应该尽量 避免硬解析，因为在 SQL 的执行过程中，创建解析树，生成执行计划是很消耗资源的。

  你可能会问，如何避免硬解析，尽量使用软解析呢？在 Oracle 中， `绑定变量 `是它的一大特色。`绑定变量 `就是在 SQL 语句中使用变量，通过不同的变量取值来改变 SQL 的执行结果。这样做的好处是能 `提升软解析的可能性` ，不足之处在于可能会导致生成的执行计划不够优化，因此是否需要绑定变量还需要视情况 而定。

  举个例子，使用下面的查询语句：

```mysql
select * from player where player_id = 10001;
```

  也可以使用绑定变量，如：

```mysql
select * from player where player_id = :player_id;
```

  这两个查询语句的效率在 Oracle 中是完全不同的。如果你在查询 player_id = 10001 之后，还会查询 10002、10003 之类的数据，那么每一次查询都会创建一个新的查询解析。而第二种方式使用了绑定变 量，那么在第一次查询之后，在共享池中就会存在这类查询的执行计划，也就是软解析。

  因此，**我们可以通过使用绑定变量来减少硬解析，减少 Oracle 的解析工作量**。但是这种方式也有缺点， 使用动态 SQL 的方式，因为参数不同，会导致 SQL 的执行效率不同，同时 SQL 优化也会比较困难。

  **小结：** 

  Oracle 和 MySQL 在进行 SQL 的查询上面有软件实现层面的差异。Oracle 提出了共享池的概念，通过共享 池来判断是进行软解析，还是硬解析。

#### 数据库缓冲池(buffer pool)

`  InnoDB `存储引擎是`以页为单位`来管理存储空间的，我们进行的增删改查操作其实本质上都是在访问页 面（包括读页面、写页面、创建新页面等操作）。而磁盘 I/O 需要消耗的时间很多，而在内存中进行操作，效率则会高很多，为了能让数据表或者索引中的数据随时被我们所用，DBMS 会申请 `占用内存来作为数据缓冲池 `，在真正访问页面之前，需要把在磁盘上的页缓存到内存中的 Buffer Pool 之后才可以访问。

  这样做的好处是可以让磁盘活动最小化，从而 `减少与磁盘直接进行 I/O 的时间 `。要知道，这种策略对提 升 SQL 语句的查询性能来说至关重要。如果索引的数据在缓冲池里，那么访问的成本就会降低很多。

##### 缓冲池 vs 查询缓存

  **缓冲池和查询缓存是一个东西吗？不是。**

**1. 缓冲池（Buffer Pool）**

  首先我们需要了解在 InnoDB 存储引擎中，缓冲池都包括了哪些。

  在 InnoDB 存储引擎中有一部分数据会放到内存中，缓冲池则占了这部分内存的大部分，它用来存储各种数据的缓存，如下图所示：

![image-20220903235521283](D:/typora复制的图片/image-20220903235521283.png)

  从图中，你能看到 InnoDB 缓冲池包括了数据页、索引页、插入缓冲、锁信息、自适应 Hash 和数据字典 信息等。

  **缓存池的重要性：**

  **缓存原则：**

  “ `位置 * 频次` ”这个原则，可以帮我们对 I/O 访问效率进行优化。

  首先，位置决定效率，提供缓冲池就是为了在内存中可以直接访问数据。

  其次，频次决定优先级顺序。因为缓冲池的大小是有限的，比如磁盘有 200G，但是内存只有 16G，缓冲 池大小只有 1G，就无法将所有数据都加载到缓冲池里，这时就涉及到优先级顺序，会 `优先对使用频次高的热数据进行加载 `。

  **缓冲池的预读特性：**

  缓冲池的作用就是提升 I/O 效率，而我们进行读取数据的时候存在一个“局部性原理”，也就是说我们使用了一些数据，**大概率还会使用它周围的一些数据**，因此采用“预读”的机制提前加载，可以减少未来可能的磁盘 I/O 操作。

**2. 查询缓存**

  那么什么是查询缓存呢？

  查询缓存是提前把 `查询结果缓存` 起来，这样下次不需要执行就可以直接拿到结果。需要说明的是，在 MySQL 中的查询缓存，不是缓存查询计划，而是查询对应的结果。因为命中条件苛刻，而且只要数据表发生变化，查询缓存就会失效，因此命中率低。

##### 缓冲池如何读取数据

  缓冲池管理器会尽量将经常使用的数据保存起来，在数据库进行页面读操作的时候，首先会判断该页面是否在缓冲池中，如果存在就直接读取，如果不存在，就会通过内存或磁盘将页面存放到缓冲池中再进 行读取。

  缓存在数据库中的结构和作用如下图所示：

![image-20220904000248134](D:/typora复制的图片/image-20220904000248134.png)

  **如果我们执行 SQL 语句的时候更新了缓存池中的数据，那么这些数据会马上同步到磁盘上吗？**

  实际上，当我们对数据库中的记录进行修改的时候，首先会修改缓冲池中页里面的记录信息，然后数据库会`以一定的频率刷新`到磁盘中。注意并不是每次发生更新操作，都会立即进行磁盘回写。缓冲池会采用一种叫做 `checkpoint 的机制` 将数据回写到磁盘上，这样做的好处就是提升了数据库的整体性能。

  比如，当`缓冲池不够用`时，需要释放掉一些不常用的页，此时就可以强行采用checkpoint的方式，将不常用的脏页回写到磁盘上，然后再从缓存池中将这些页释放掉。这里的脏页 (dirty page) 指的是缓冲池中被修改过的页，与磁盘上的数据页不一致。

##### 查看/设置缓冲池的大小

  如果你使用的是 MySQL MyISAM 存储引擎，它只缓存索引，不缓存数据，对应的键缓存参数为`key_buffer_size`，你可以用它进行查看。

  如果你使用的是 InnoDB 存储引擎，可以通过查看` innodb_buffer_pool_size` 变量来查看缓冲池的大 小。命令如下：

```mysql
show variables like 'innodb_buffer_pool_size';
```

  你能看到此时 InnoDB 的缓冲池大小只有 134217728/1024/1024=128MB。我们可以修改缓冲池大小，比如 改为256MB，方法如下

```mysql
set global innodb_buffer_pool_size = 268435456;
```

  或者：

```ini
[server]
innodb_buffer_pool_size = 268435456
```

  再来查看缓冲池大小

```mysql
# 值为 268435456
show variables like 'innodb_buffer_pool_size';
```

##### 多个Buffer Pool实例

```ini
[server]
innodb_buffer_pool_instances = 2
```

  这样就表明我们要创建2个 Buffer Pool 实例。

  我们看下如何查看缓冲池的个数，使用命令：

```mysql
show variables like 'innodb_buffer_pool_instances';
```

  那每个` Buffer Pool` 实例实际占多少内存空间呢？其实使用这个公式算出来的：

```mysql
innodb_buffer_pool_size/innodb_buffer_pool_instance
```

  也就是总共的大小除以实例的个数，结果就是每个` Buffer Pool` 实例占用的大小。

  不过也不是说 Buffer Pool 实例创建的越多越好，分别管理各个 Buffer Pool 也是需要性能开销的，InnDB规定：当innodb_buffer_pool_size的值小于1G的时候设置多个实例是无效的，InnoDB会默认把innodb_buffer_pool_instances的值修改为1。而我们鼓励在 Buffer Pool 大于等于 1G 的时候设置多个 Buffer Pool 实例。

##### 引申问题

  Buffer Pool是MySQL内存结构中十分核心的一个组成，你可以先把它想象成一个黑盒子。

  **黑盒下的更新数据流程**

  当我们查询数据的时候，会先去 Buffer Pool 中查询。如果 Buffer Pool 中不存在，存储引擎会先将数据从磁盘加载到 Buffer Pool 中，然后将数据返回给客户端；同理，当我们更新某个数据的时候，如果这个数据不存在于 Buffer Pool，同样会先数据加载进来，然后修改内存的数据。被修改的数据会在之后统一刷入磁盘。

![image-20220906091758817](D:/typora复制的图片/image-20220906091758817.png)

  这个过程看似没啥问题，实则是有问题的。假设我们修改Buffer Pool 数据成功，但是还没来得及将数据刷入磁盘，MySQL就挂了怎么办？按照上图的逻辑，此时更新的数据只存在Buffer Pool中，如果此时MySQL宕机了，这部分数据将会永久的丢失。

  再者，我更新到一半突然发生错误了，想要回滚到更新之前的版本，该怎么办？连数据持久化的保证、事务回滚都做不到还谈什么崩溃恢复？

  答案：**Redo Log & Undo Log**



### 存储引擎

#### 查看存储引擎

  查看mysql提供什么存储引擎：

```mysql
show engines;
```

  使用`show engines \G;`显示如下：

```mysql
*************************** 1. row ***************************
Engine: InnoDB
Support: DEFAULT
Comment: Supports transactions, row-level locking, and foreign keys
Transactions: YES
XA: YES
Savepoints: YES
*************************** 2. row ***************************
Engine: MRG_MYISAM
Support: YES
Comment: Collection of identical MyISAM tables
Transactions: NO
XA: NO
Savepoints: NO
*************************** 3. row ***************************
Engine: MEMORY
Support: YES
Comment: Hash based, stored in memory, useful for temporary tables
Transactions: NO
XA: NO
Savepoints: NO
*************************** 4. row ***************************
Engine: BLACKHOLE
Support: YES
Comment: /dev/null storage engine (anything you write to it disappears)
Transactions: NO
XA: NO
Savepoints: NO
*************************** 5. row ***************************
Engine: MyISAM
Support: YES
Comment: MyISAM storage engine
Transactions: NO
XA: NO
Savepoints: NO
*************************** 6. row ***************************
Engine: CSV
Support: YES
Comment: CSV storage engine
Transactions: NO
XA: NO
Savepoints: NO
*************************** 7. row ***************************
Engine: ARCHIVE
Support: YES
Comment: Archive storage engine
Transactions: NO
XA: NO
Savepoints: NO
*************************** 8. row ***************************
Engine: PERFORMANCE_SCHEMA
Support: YES
Comment: Performance Schema
Transactions: NO
XA: NO
Savepoints: NO
*************************** 9. row ***************************
Engine: FEDERATED
Support: NO
Comment: Federated MySQL storage engine
Transactions: NULL
XA: NULL
Savepoints: NULL
```

#### 设置系统默认的存储引擎

  查看默认的存储引擎：

```mysql
SHOW VARIABLES LIKE '%storage_engine%';
# 或
SELECT @@default_storage_engine;
```

  **修改默认的存储引擎**

  如果在创建表的语句中没有显式指定表的存储引擎的话，那就会默认使用` InnoDB` 作为表的存储引擎。 如果我们想改变表的默认存储引擎的话，可以这样写启动服务器的命令行：

```mysql
SET DEFAULT_STORAGE_ENGINE=MyISAM;
```

  或者修改 my.cnf 文件：

```mysql
default-storage-engine=MyISAM
# 重启服务
systemctl restart mysqld.service
```

#### 设置表的存储引擎

  存储引擎是负责对表中的数据进行提取和写入工作的，我们可以为` 不同的表设置不同的存储引擎 `，也就是说不同的表可以有不同的物理存储结构，不同的提取和写入方式。

##### 创建表时指定存储引擎

  我们之前创建表的语句都没有指定表的存储引擎，那就会使用默认的存储引擎 InnoDB 。如果我们想显式的指定一下表的存储引擎，那可以这么写：

```mysql
CREATE TABLE 表名(
  建表语句;
) ENGINE = 存储引擎名称;
```

  举例：

```mysql
CREATE TABLE test_engines(id INT) ENGINE = MyISAM;
```

  查看表的信息：

```mysql
SHOW CREATE TABLE test_engines;
```

  可以看到表的存储引擎为`MyISAM`。

##### 修改表的存储引擎

  如果表已经建好了，我们也可以使用下边这个语句来修改表的存储引擎：

```mysql
ALTER TABLE 表名 ENGINE = 存储引擎名称;
```

  举例：

```mysql
ALTER TABLE test_engines ENGINE = innoDB;
```

  查看修改后的表信息：

```mysql
SHOW CREATE TABLE test_engines;
```

#### 引擎介绍

##### InnoDB 引擎：具备外键支持功能的事务存储引擎

* MySQL从3.23.34a开始就包含InnoDB存储引擎。` 大于等于5.5之后，默认采用InnoDB引擎` 。 
* InnoDB是MySQL的` 默认事务型引擎` ，它被设计用来处理大量的短期(short-lived)事务。可以确保事务的完整提交(Commit)和回滚(Rollback)。 
* 除了增加和查询外，还需要更新、删除操作，那么，应优先选择InnoDB存储引擎。
* **除非有非常特别的原因需要使用其他的存储引擎，否则应该优先考虑InnoDB引擎**。
* 数据文件结构：
  * `表名.frm` 存储表结构（MySQL8.0时，合并在表名.ibd中）
  * `表名.ibd` 存储数据和索引
* InnoDB是` 为处理巨大数据量的最大性能设计` 。
* 在以前的版本中，字典数据以元数据文件、非事务表等来存储。现在这些元数据文件被删除 了。比如： .frm ， .par ， .trn ， .isl ， .db.opt 等都在MySQL8.0中不存在了。
* 对比MyISAM的存储引擎，` InnoDB写的处理效率差一些` ，并且会占用更多的磁盘空间以保存数据和索引。
* MyISAM只缓存索引，不缓存真实数据；InnoDB不仅缓存索引还要缓存真实数据， 对内存要求较高 ，而且内存大小对性能有决定性的影响。

##### MyISAM 引擎：主要的非事务处理存储引擎

* MyISAM提供了大量的特性，包括全文索引、压缩、空间函数(GIS)等，但MyISAM `不支持事务、行级锁、外键` ，有一个毫无疑问的缺陷就是 `崩溃后无法安全恢复` 。
*  5.5之前默认的存储引擎
*  `优势是访问的速度快` ，对事务完整性没有要求或者以SELECT、INSERT为主的应用 
* 针对数据统计有额外的常数存储。故而 count(*) 的查询效率很高 
* 数据文件结构：
  * 表名.frm 存储表结构
  * 表名.MYD 存储数据 (MYData) 
  * 表名.MYI 存储索引 (MYIndex)
* 应用场景：只读应用或者以读为主的业务

##### Archive 引擎：用于数据存档

  下表展示了ARCHIVE 存储引擎功能

| 特征                                                       | 支持         |
| ---------------------------------------------------------- | ------------ |
| B树索引                                                    | 不支持       |
| **备份/时间点恢复** （在服务器中实现，而不是在存储引擎中） | 支持         |
| 集群数据库支持                                             | 不支持       |
| 聚集索引                                                   | 不支持       |
| **压缩数据**                                               | 支持         |
| 数据缓存                                                   | 不支持       |
| 加密数据（加密功能在服务器中实现）                         | 支持         |
| 外键支持                                                   | 不支持       |
| 全文检索索引                                               | 不支持       |
| 地理空间数据类型支持                                       | 支持         |
| 地理空间索引支持                                           | 不支持       |
| 哈希索引                                                   | 不支持       |
| 索引缓存                                                   | 不支持       |
| **锁粒度**                                                 | 行锁         |
| MVCC                                                       | 不支持       |
| 交易                                                       | 不支持       |
| **更新数据字典的统计信息**                                 | 支持         |
| 存储限制                                                   | 没有任何限制 |

##### Blackhole 引擎：丢弃写操作，读操作会返回空内容

##### CSV 引擎：存储数据时，以逗号分隔各个数据项

  使用案例如下，首先创建CSV引擎的表。

```mysql
 CREATE TABLE test (i INT NOT NULL, c CHAR(10) NOT NULL) ENGINE = CSV;
```

  插入数据：

```mysql
 INSERT INTO test VALUES(1,'record one'),(2,'record two');
```

  创建CSV表还会创建相应的`元文件` ，用于 `存储表的状态` 和 `表中存在的行数` 。此文件的名称与表的名称相同，后缀为` CSM` 。

  如果检查 test.CSV 通过执行上述语句创建的数据库目录中的文件，其内容使用Notepad++打开如下：

```mysql
"1","record one"
"2","record two"
```

  这种格式可以被 Microsoft Excel 等电子表格应用程序读取，甚至写入。

##### Memory 引擎：置于内存的表

  Memory采用的逻辑介质是 `内存` ，` 响应速度很快` ，但是当mysqld守护进程崩溃的时候`数据会丢失` 。另 外，要求存储的数据是数据长度不变的格式，比如，Blob和Text类型的数据不可用(长度不固定的)。

**主要特征：**

* Memory同时 `支持哈希（HASH）索引 `和 `B+树索引` 。
* Memory表至少比MyISAM表要` 快一个数量级 `。
* MEMORY `表的大小是受到限制` 的。表的大小主要取决于两个参数，分别是 `max_rows` 和 `max_heap_table_size` 。其中，max_rows可以在创建表时指定；max_heap_table_size的大小默认为16MB，可以按需要进行扩大。 
* 数据文件与索引文件分开存储。 
* 缺点：其数据易丢失，生命周期短。基于这个缺陷，选择MEMORY存储引擎时需要特别小心。

**使用Memory存储引擎的场景：**

*  **目标数据比较小** ，而且非常 **频繁的进行访问** ，在内存中存放数据，如果太大的数据会造成 **内存溢出** 。可以通过参数 max_heap_table_size 控制Memory表的大小，限制Memory表的最大的大 小。
* 如果 **数据是临时的** ，而且 **必须立即可用** 得到，那么就可以放在内存中。
* 存储在Memory表中的数据如果突然间 **丢失的话也没有太大的关系** 。

##### Federated 引擎：访问远程表

* Federated引擎是访问其他MySQL服务器的一个` 代理 `，尽管该引擎看起来提供了一种很好的 `跨服务器的灵活性` ，但也经常带来问题，因此 `默认是禁用的 `。

##### Merge引擎：管理多个MyISAM表构成的表集合

##### NDB引擎：MySQL集群专用存储引擎

  也叫做 NDB Cluster 存储引擎，主要用于 MySQL Cluster 分布式集群 环境，类似于 Oracle 的 RAC 集 群。

##### 引擎对比

  MySQL中同一个数据库，不同的表可以选择不同的存储引擎。如下表对常用存储引擎做出了对比。

| 特点                 | MyISAM                                                      | InnoDB                                                       | MEMORY | MERGE | NDB  |
| -------------------- | ----------------------------------------------------------- | ------------------------------------------------------------ | ------ | ----- | ---- |
| 存 储 限 制          | 有                                                          | 64TB                                                         | 有     | 没有  | 有   |
| **事务安全**         |                                                             | 支持                                                         |        |       |      |
| **锁机制**           | 表锁，即使操作一条 记录也会锁住整个 表，不适合高并发的 操作 | 行锁，操作时只锁某一行，不 对其它行有影响，适合高并发 的操作 | 表锁   | 表锁  | 行锁 |
| B树 索 引            | 支持                                                        | 支持                                                         | 支持   | 支持  | 支持 |
| 哈 希 索 引          |                                                             |                                                              | 支持   |       | 支持 |
| 全 文 索 引          | 支持                                                        |                                                              |        |       |      |
| 集 群 索 引          |                                                             | 支持                                                         |        |       |      |
| 数 据 缓 存          |                                                             | 支持                                                         | 支持   |       | 支持 |
| **索 引缓 存**       | 只缓存索引，不缓存 真实数据                                 | 不仅缓存索引还要缓存真实数 据，对内存要求较高，而且内 存大小对性能有决定性的影响 | 支持   | 支持  | 支持 |
| 据 可 压 缩          | 支持                                                        |                                                              |        |       |      |
| 空 间 使 用          | 低                                                          | 高                                                           | N/A    | 低    | 低   |
| 内 存 使 用          | 低                                                          | 高                                                           | 中等   | 低    | 高   |
| 批 量 插 入 的 速 度 | 高                                                          | 低                                                           | 高     | 高    | 高   |
| **支 持外 键**       |                                                             | 支持                                                         |        |       |      |

#### MyISAM和InnoDB

  **很多人对 InnoDB 和 MyISAM 的取舍存在疑问，到底选择哪个比较好呢？** 

   MySQL5.5之前的默认存储引擎是MyISAM，5.5之后改为了InnoDB。

| 对比项           | MyISAM                                                    | InnoDB                                                       |
| ---------------- | --------------------------------------------------------- | ------------------------------------------------------------ |
| 外键             | 不支持                                                    | 支持                                                         |
| 事务             | 不支持                                                    | 支持                                                         |
| 行表锁           | 表锁，即使操作一条记录也会锁住 整个表，不适合高并发的操作 | 行锁，操作时只锁某一行，不对其它行有影响， 适合高并发的操作  |
| 缓存             | 只缓存索引，不缓存真实数据                                | 不仅缓存索引还要缓存真实数据，对内存要求较 高，而且内存大小对性能有决定性的影响 |
| 自带系 统表使 用 | Y                                                         | N                                                            |
| 关注点           | 性能：节省资源、消耗少、简单业 务                         | 事务：并发写、事务、更大资源                                 |
| 默认安 装        | Y                                                         | Y                                                            |
| 默认使 用        | N                                                         | Y                                                            |

#### 阿里巴巴、淘宝用哪个

* `Percona` 为 MySQL 数据库服务器进行了改进，在功能和性能上较 `MySQL` 有很显著的提升。
* 该版本提升了在高负载情况下的 InnoDB 的性能、为 DBA 提供一些非常有用的性能诊断工具；另外有更多的参数和命令来控制服务器行为。
* 该公司新建了一款存储引擎叫` Xtradb `完全可以替代 `Innodb` ，并且在性能和并发上做得更好
* 阿里巴巴大部分mysql数据库其实使用的percona的原型加以修改。

#### 课外补充：

##### InnoDB表的优势

  InnoDB存储引擎在实际应用中拥有诸多优势，比如操作便利、提高了数据库的性能、维护成本低等。如 果由于硬件或软件的原因导致服务器崩溃，那么在重启服务器之后不需要进行额外的操作。InnoDB崩溃恢复功能自动将之前提交的内容定型，然后撤销没有提交的进程，重启之后继续从崩溃点开始执行。

  InnoDB存储引擎在主内存中维护缓冲池，高频率使用的数据将在内存中直接被处理。这种缓存方式应用 于多种信息，加速了处理进程。

  在专用服务器上，物理内存中高达80%的部分被应用于缓冲池。如果需要将数据插入不同的表中，可以设置外键加强数据的完整性。更新或者删除数据，关联数据将会被自动更新或删除。如果试图将数据插入从表，但在主表中没有对应的数据，插入的数据将被自动移除。如果磁盘或内存中的数据出现崩溃， 在使用脏数据之前，校验和机制会发出警告。当每个表的主键都设置合理时，与这些列有关的操作会被 自动优化。插入、更新和删除操作通过做改变缓冲自动机制进行优化。 `InnoDB不仅支持当前读写，也会缓冲改变的数据到数据流磁盘` 。

  InnoDB的性能优势不只存在于长时运行查询的大型表。在同一列多次被查询时，自适应哈希索引会提高查询的速度。使用InnoDB可以压缩表和相关的索引，可以` 在不影响性能和可用性的情况下创建或删除索引` 。对于大型文本和BLOB数据，使用动态行形式，这种存储布局更高效。通过查询 INFORMATION_SCHEMA库中的表可以监控存储引擎的内部工作。在同一个语句中，InnoDB表可以与其他 存储引擎表混用。即使有些操作系统限制文件大小为2GB，InnoDB仍然可以处理。 `当处理大数据量时， InnoDB兼顾CPU，以达到最大性能` 。

##### InnoDB和ACID模型

  ACID模型是一系列数据库设计规则，这些规则着重强调可靠性，而可靠性对于商业数据和任务关键型应 用非常重要。MySQL包含类似InnoDB存储引擎的组件，与ACID模型紧密相连，这样出现意外时，数据不 会崩溃，结果不会失真。如果依赖ACID模型，可以不使用一致性检查和崩溃恢复机制。如果拥有额外的 软件保护，极可靠的硬件或者应用可以容忍一小部分的数据丢失和不一致，可以将MySQL设置调整为只 依赖部分ACID特性，以达到更高的性能。下面讲解InnoDB存储引擎与ACID模型相同作用的四个方面。

**1. 原子方面** ACID的原子方面主要涉及InnoDB事务，与MySQL相关的特性主要包括：

* 自动提交设置。 
* COMMIT语句。
*  ROLLBACK语句。 
* 操作INFORMATION_SCHEMA库中的表数据。

**2. 一致性方面** ACID模型的一致性主要涉及保护数据不崩溃的内部InnoDB处理过程，与MySQL相关的特性 主要包括：

* InnoDB双写缓存。
* InnoDB崩溃恢复。

**3. 隔离方面** 隔离是应用于事务的级别，与MySQL相关的特性主要包括：

* 自动提交设置。 
* SET ISOLATION LEVEL语句。 
* InnoDB锁的低级别信息。

**4. 耐久性方面** ACID模型的耐久性主要涉及与硬件配置相互影响的MySQL软件特性。由于硬件复杂多样 化，耐久性方面没有具体的规则可循。与MySQL相关的特性有：

* InnoDB双写缓存，通过innodb_doublewrite配置项配置。 
* 配置项innodb_flush_log_at_trx_commit。 
* 配置项sync_binlog。 
* 配置项innodb_file_per_table。 
* 存储设备的写入缓存。 
* 存储设备的备用电池缓存。
*  运行MySQL的操作系统。 
* 持续的电力供应。 
* 备份策略。 
* 对分布式或托管的应用，最主要的在于硬件设备的地点以及网络情况。

##### InnoDB架构

**1. 缓冲池** 缓冲池是主内存中的一部分空间，用来缓存已使用的表和索引数据。缓冲池使得经常被使用的 数据能够直接在内存中获得，从而提高速度。

**2. 更改缓存** 更改缓存是一个特殊的数据结构，当受影响的索引页不在缓存中时，更改缓存会缓存辅助索 引页的更改。索引页被其他读取操作时会加载到缓存池，缓存的更改内容就会被合并。不同于集群索 引，辅助索引并非独一无二的。当系统大部分闲置时，清除操作会定期运行，将更新的索引页刷入磁 盘。更新缓存合并期间，可能会大大降低查询的性能。在内存中，更新缓存占用一部分InnoDB缓冲池。 在磁盘中，更新缓存是系统表空间的一部分。更新缓存的数据类型由innodb_change_buffering配置项管 理。

**3. 自适应哈希索引** 自适应哈希索引将负载和足够的内存结合起来，使得InnoDB像内存数据库一样运行， 不需要降低事务上的性能或可靠性。这个特性通过innodb_adaptive_hash_index选项配置，或者通过-- skip-innodb_adaptive_hash_index命令行在服务启动时关闭。

**4. 重做日志缓存** 重做日志缓存存放要放入重做日志的数据。重做日志缓存大小通过 innodb_log_buffer_size配置项配置。重做日志缓存会定期地将日志文件刷入磁盘。大型的重做日志缓存 使得大型事务能够正常运行而不需要写入磁盘。

**5. 系统表空间** 系统表空间包括InnoDB数据字典、双写缓存、更新缓存和撤销日志，同时也包括表和索引 数据。多表共享，系统表空间被视为共享表空间。

**6. 双写缓存** 双写缓存位于系统表空间中，用于写入从缓存池刷新的数据页。只有在刷新并写入双写缓存 后，InnoDB才会将数据页写入合适的位置。

**7. 撤销日志** 撤销日志是一系列与事务相关的撤销记录的集合，包含如何撤销事务最近的更改。如果其他 事务要查询原始数据，可以从撤销日志记录中追溯未更改的数据。撤销日志存在于撤销日志片段中，这 些片段包含于回滚片段中。

**8. 每个表一个文件的表空间** 每个表一个文件的表空间是指每个单独的表空间创建在自身的数据文件中， 而不是系统表空间中。这个功能通过innodb_file_per_table配置项开启。每个表空间由一个单独的.ibd数 据文件代表，该文件默认被创建在数据库目录中。

**9. 通用表空间** 使用CREATE TABLESPACE语法创建共享的InnoDB表空间。通用表空间可以创建在MySQL数 据目录之外能够管理多个表并支持所有行格式的表。

**10. 撤销表空间** 撤销表空间由一个或多个包含撤销日志的文件组成。撤销表空间的数量由 innodb_undo_tablespaces配置项配置。

**11. 临时表空间** 用户创建的临时表空间和基于磁盘的内部临时表都创建于临时表空间。 innodb_temp_data_file_path配置项定义了相关的路径、名称、大小和属性。如果该值为空，默认会在 innodb_data_home_dir变量指定的目录下创建一个自动扩展的数据文件。

**12. 重做日志** 重做日志是基于磁盘的数据结构，在崩溃恢复期间使用，用来纠正数据。正常操作期间， 重做日志会将请求数据进行编码，这些请求会改变InnoDB表数据。遇到意外崩溃后，未完成的更改会自 动在初始化期间重新进行。



### 索引的数据结构

#### 为什么使用索引

  **索引**是**存储引擎**用于快速找到数据记录的**一种数据结构**，就好比一本教科书的目录部分，通过目录中找到对应文章的页码，便可快速定位到需要的文章。MySQL中也是一样的道理，进行数据查找时，首先查看查询条件是否命中某条索引，符合则`通过索引查找`相关数据，如果不符合则需要`全表扫描`，即需要一条一条地查找记录，直到找到与条件符合的记录。

  查找数据时，如果没有索引检索，那么需要全表检索，操作耗时。

  数据库没有索引的情况下，数据`分布在硬盘不同的位置上面`，读取数据时，摆臂需要前后摆动查询数据，这样操作非常消耗时间。如果`数据顺序摆放`，那么也需要从1到6行按顺序读取，这样就相当于进行了6次IO操作，`依旧非常耗时`。如果我们不借助任何索引结构帮助我们快速定位数据的话，我们查找 Col 2 = 89 这条记录，就要逐行去查找、去比较。从Col 2 = 34 开始，进行比较，发现不是，继续下一行。我们当前的表只有不到10行数据，但如果表很大的话，有`上千万条数据`，就意味着要做`很多很多次硬盘I/0`才能找到。现在要查找 Col 2 = 89 这条记录。CPU必须先去磁盘查找这条记录，找到之后加载到内存，再对数据进行处理。这个过程最耗时间就是磁盘I/O（涉及到磁盘的旋转时间（速度较快），磁头的寻道时间(速度慢、费时)）

  假如给数据使用 二叉树 这样的数据结构进行存储，如下图所示

![image-20220904150750765](D:/typora复制的图片/image-20220904150750765.png)

  对字段 Col 2 添加了索引，就相当于在硬盘上为 Col 2 维护了一个索引的数据结构，即这个 `二叉搜索树`。二叉搜索树的每个结点存储的是 `(K, V) 结构`，key 是 Col 2，value 是该 key 所在行的文件指针（地址）。比如：该二叉搜索树的根节点就是：`(34, 0x07)`。现在对 Col 2 添加了索引，这时再去查找 Col 2 = 89 这条记录的时候会先去查找该二叉搜索树（二叉树的遍历查找）。读 34 到内存，89 > 34; 继续右侧数据，读 89 到内存，89==89；找到数据返回。找到之后就根据当前结点的 value 快速定位到要查找的记录对应的地址。我们可以发现，只需要 `查找两次` 就可以定位到记录的地址，查询速度就提高了。

  这就是我们为什么要建索引，目的就是为了 `减少磁盘I/O的次数`，加快查询速率。

#### 索引及其优缺点

##### 索引概述

  MySQL官方对索引的定义为：**索引（Index）是帮助MySQL高效获取数据的数据结构**。

 **索引的本质**：索引是数据结构。你可以简单理解为“排好序的快速查找数据结构”，满足特定查找算法。 这些数据结构以某种方式指向数据， 这样就可以在这些数据结构的基础上实现 高级查找算法 。

  `索引是在存储引擎中实现的`，因此每种存储引擎的索引不一定完全相同，并且每种存储引擎不一定支持所有索引类型。同时，存储引擎可以定义每个表的 `最大索引数`和 `最大索引长度`。所有存储引擎支持每个表至少16个索引，总索引长度至少为256字节。有些存储引擎支持更多的索引数和更大的索引长度

##### 优点

（1）类似大学图书馆建书目索引，**提高数据检索的效率，降低数据库的IO成本** ，这也是创建索引最主要的原因。 

（2）通过创建唯一索引，可以保证数据库表中每一行**数据的唯一性** 。 

（3）在实现数据的参考完整性方面，可以 **加速表和表之间的连接** 。换句话说，对于有依赖关系的子表和父表联合查询时， 可以提高查询速度。 

（4）在使用分组和排序子句进行数据查询时，可以显著 **减少查询中分组和排序的时间 ，降低了CPU的消耗**。

##### 缺点

  增加索引也有许多不利的方面，主要表现在如下几个方面：

（1）创建索引和维护索引要 **耗费时间** ，并 且随着数据量的增加，所耗费的时间也会增加。 （2）索引需要**占磁盘空间** ，除了数据表占数据空间之 外，每一个索引还要占一定的物理空间， 存储在磁盘上 ，**如果有大量的索引，索引文件就可能比数据文件更快达到最大文件尺寸**。

（3）虽然索引大大提高了查询速度，同时却会 **降低更新表的速度** 。当对表中的数据进行增加、删除和修改的时候，索引也要动态地维护，这样就降低了数据的维护速度。

  因此，选择使用索引时，需要综合考虑索引的优点和缺点。

> > 提示：
> >
> > 索引可以提高查询的速度，但是会影响插入记录的速度。这种情况下，最好的办法是先删除表中的索引，然后插入数据，插入完成后再创建索引。

#### InnoDB中索引的推演

##### 索引之前的查找

  先来看一个精确匹配的例子：

```mysql
SELECT [列名列表] FROM 表名 WHERE 列名 = xxx;
```

  **1. 在一个页中的查找**

假设目前表中的记录比较少，所有的记录都可以被存放到一个页中，在查找记录的时候可以根据搜索条件的不同分为两种情况：

- 以主键为搜索条件

  可以在页目录中使用 `二分法` 快速定位到对应的槽，然后再遍历该槽对用分组中的记录即可快速找到指定记录。

- 以其他列作为搜索条件

  因为在数据页中并没有对非主键列简历所谓的页目录，所以我们无法通过二分法快速定位相应的槽。这种情况下只能从 `最小记录` 开始 `依次遍历单链表中的每条记录`， 然后对比每条记录是不是符合搜索条件。很显然，这种查找的效率是非常低的。

  **2. 在很多页中查找**

  在很多页中查找记录的活动可以分为两个步骤：

* 定位到记录所在的页。

* 从所在的页内中查找相应的记录。

  在没有索引的情况下，不论是根据主键列或者其他列的值进行查找，由于我们并不能快速的定位到记录 所在的页，所以只能 `从第一个页` 沿着` 双向链表 `一直往下找，在每一个页中根据我们上面的查找方式去查找指定的记录。因为要遍历所有的数据页，所以这种方式显然是 `超级耗时` 的。如果一个表有一亿条记录 呢？此时` 索引 `应运而生。

##### 设计索引

  建一个表：

```mysql
CREATE TABLE index_demo(
 c1 INT,
 c2 INT,
 c3 CHAR(1),
 PRIMARY KEY(c1)
) ROW_FORMAT = Compact;
```

  这个新建的` index_demo` 表中有2个INT类型的列，1个CHAR(1)类型的列，而且我们规定了c1列为主键， 这个表使用 `Compact` 行格式来实际存储记录的。这里我们简化了index_demo表的行格式示意图：

![image-20220904151745303](D:/typora复制的图片/image-20220904151745303.png)

  我们只在示意图里展示记录的这几个部分：

* `record_type` ：记录头信息的一项属性，表示记录的类型， `0 `表示普通记录、` 2` 表示最小记 录、 `3` 表示最大记录、 `1` 表示项目记录。
* `next_record `：记录头信息的一项属性，表示下一条地址相对于本条记录的地址偏移量，我们用 箭头来表明下一条记录是谁。
* `各个列的值 `：这里只记录在` index_demo` 表中的三个列，分别是` c1 `、` c2` 和` c3 `。
* `其他信息` ：除了上述3种信息以外的所有信息，包括其他隐藏列的值以及记录的额外信息。

  将记录格式示意图的其他信息项暂时去掉并把它竖起来的效果就是这样：

![image-20220904152152469](D:/typora复制的图片/image-20220904152152469.png)

  把一些记录放到页里的示意图就是：

![image-20220904152223755](D:/typora复制的图片/image-20220904152223755.png)

###### 一个简单的索引设计方案

  我们在根据某个搜索条件查找一些记录时为什么要遍历所有的数据页呢？因为各个页中的记录并没有规律，我们并不知道我们的搜索条件匹配哪些页中的记录，所以不得不依次遍历所有的数据页。所以如果我们`想快速的定位到需要查找的记录在哪些数据页`中该咋办？我们可以为快速定位记录所在的数据页而`建立一个目录` ，建这个目录必须完成下边这些事：

* **下一个数据页中用户记录的主键值必须大于上一个页中用户记录的主键值。**(单调递增)

  假设：每个数据结构最多能存放3条记录（实际上一个数据页非常大，可以存放下好多记录）。

  ```mysql
  INSERT INTO index_demo VALUES(1, 4, 'u'), (3, 9, 'd'), (5, 3, 'y');
  ```

  那么这些记录以及按照主键值的大小串联成一个单向链表了，如图所示：

  ![image-20220906100959726](D:/typora复制的图片/image-20220906100959726.png)

   从图中可以看出来， index_demo 表中的3条记录都被插入到了编号为10的数据页中了。此时我们再来插入一条记录

  ```mysql
  INSERT INTO index_demo VALUES(4, 4, 'a');
  ```

  ![image-20220906101100163](D:/typora复制的图片/image-20220906101100163.png)

  因为 **页10** 最多只能放3条记录，所以我们不得不再分配一个新页：

  ![image-20220906101234621](D:/typora复制的图片/image-20220906101234621.png)

  注意：新分配的 **数据页编号可能并不是连续的**。它们只是通过维护者上一个页和下一个页的编号而建立了 **链表** 关系。另外，**页10**中用户记录最大的主键值是5，而**页28**中有一条记录的主键值是4，因为5>4，所以这就不符合下一个数据页中用户记录的主键值必须大于上一个页中用户记录的主键值的要求，所以在插入主键值为4的记录的时候需要伴随着一次 **记录移动**，也就是把主键值为5的记录移动到页28中，然后再把主键值为4的记录插入到页10中，这个过程的示意图如下：

  ![image-20220906101600285](D:/typora复制的图片/image-20220906101600285.png)

  这个过程表明了在对页中的记录进行增删改查操作的过程中，我们必须通过一些诸如 **记录移动** 的操作来始终保证这个状态一直成立：下一个数据页中用户记录的主键值必须大于上一个页中用户记录的主键值。这个过程称为 **页分裂**。

* **给所有的页建立一个目录项。**

  由于数据页的 **编号可能是不连续** 的，所以在向 index_demo 表中插入许多条记录后，可能是这样的效果：

  ![image-20220906101756247](D:/typora复制的图片/image-20220906101756247.png)

  我们需要给它们做个 **目录**，每个页对应一个目录项，每个目录项包括下边两个部分：

  1）页的用户记录中最小的主键值，我们用 **key** 来表示。

  2）页号，我们用 **page_on** 表示。

  ![image-20220904152632156](D:/typora复制的图片/image-20220904152632156.png)

  以` 页28 `为例，它对应` 目录项2` ，这个目录项中包含着该页的`页号 28` 以及该页中用户记录的`最小主键值 5` 。我们只需要把几个目录项在物理存储器上连续存储（比如：数组），就可以实现根据主键 值快速查找某条记录的功能了。比如：查找`主键值为 20 `的记录，具体查找过程分两步：

    `1.` 先从目录项中根据` 二分法` 快速确定出`主键值为 20` 的记录在` 目录项3` 中（因为 12 < 20 < 209 ），它对应的页是 页9 。

    `2.` 再根据前边说的在页中查找记录的方式去 `页9` 中定位具体的记录。

  至此，针对数据页做的简易目录就搞定了。这个目录有一个别名，称为 **索引** 。

###### InnoDB中的索引方案

**① 迭代1次：目录项纪录的页**

  InnoDB怎么区分一条记录是普通的 **用户记录** 还是 **目录项记录** 呢？使用记录头信息里的 **record_type** 属性，它的各自取值代表的意思如下：

- 0：普通的用户记录
- 1：目录项记录
- 2：最小记录
- 3：最大记录

  当目录大到非常多的时候，我们也给目录项创建一张表，这张表叫目录项纪录页。我们把前边使用到的目录项放到数据页中的样子就是这样：

![image-20220904155312192](D:/typora复制的图片/image-20220904155312192.png)

  从图中可以看出来，我们新分配了一个编号为30的页来专门存储目录项记录。这里再次强调 `目录项记录` 和普通的 `用户记录` 的不同点：

* `目录项记录` 的 `record_type` 值是1，而 `普通用户记录` 的 record_type 值是0。 
* 目录项记录只有 `主键值和页的编号` 两个列，而普通的用户记录的列是用户自己定义的，可能包含`很多列` ，另外还有InnoDB自己添加的隐藏列。
*  了解：记录头信息里还有一个叫`min_rec_mask`的属性，只有在存储` 目录项记录` 的页中的主键值最小的 `目录项记录` 的 `min_rec_mask` 值为 1 ，其他别的记录的` min_rec_mask` 值都是 0 。

  **相同点**：两者用的是一样的数据页，都会为主键值生成 `Page Directory` （页目录），从而在按照主键 值进行查找时可以使用 `二分法` 来加快查询速度。

  现在以查找主键为 20 的记录为例，根据某个主键值去查找记录的步骤就可以大致拆分成下边两步：

  **1. 先到存储目录项记录的页**，也就是页30中通过 `二分法` 快速定位到对应目录项，因为 12 < 20 < 209 ，所以定位到对应的记录所在的页就是页9。

  **2. 再到存储用户记录的页9中**根据 二分法 快速定位到主键值为 20 的用户记录。

**② 迭代2次：多个目录项纪录的页**

![image-20220904170951744](D:/typora复制的图片/image-20220904170951744.png)

  从图中可以看出，我们插入了一条主键值为320的用户记录之后需要两个新的数据页：

* 为存储该用户记录而新生成了` 页31` 。
* 因为原先存储目录项记录的 `页30的容量已满` （我们前边假设只能存储4条目录项记录），所以不得不需要一个新的 `页32` 来存放` 页31` 对应的目录项。

  现在因为存储目录项记录的页不止一个，所以如果我们想根据主键值查找一条用户记录大致需要3个步骤，以查找主键值为 `20 `的记录为例：

  **1.确定目录项记录页** 

  我们现在的存储目录项记录的页有两个，即 页30 和 页32 ，又因为页30表示的目录项的主键值的 范围是 [1, 320) ，页32表示的目录项的主键值不小于 320 ，所以主键值为 20 的记录对应的目录项记录在 页30 中。

  **2. 通过目录项记录页 确定用户记录真实所在的页 。**

  在一个存储 目录项记录 的页中通过主键值定位一条目录项记录的方式说过了。

  **3. 在真实存储用户记录的页中定位到具体的记录。**



**③ 迭代3次：目录项记录页的目录页**

  如果我们表中的数据非常多则会`产生很多存储目录项记录的页`，那我们怎么根据主键值快速定位一个存储目录项记录的页呢？那就为这些存储目录项记录的页再生成一个`更高级的目录`，就像是一个多级目录一样，`大目录里嵌套小目录`，小目录里才是实际的数据，所以现在各个页的示意图就是这样子：

![image-20220904185143600](D:/typora复制的图片/image-20220904185143600.png)

  如图，我们生成了一个存储更高级目录项的 页33 ，这个页中的两条记录分别代表页30和页32，如果用 户记录的主键值在 [1, 320) 之间，则到页30中查找更详细的目录项记录，如果主键值 不小于320 的 话，就到页32中查找更详细的目录项记录。

  我们可以用下边这个图来描述它：

![image-20220904190627210](D:/typora复制的图片/image-20220904190627210.png)

  这个数据结构，它的名称是 B+树 。

**④ B+Tree**

  **B+ 树**是一种[树数据结构](https://zh.m.wikipedia.org/wiki/树_(数据结构))，通常用于[数据库](https://zh.m.wikipedia.org/wiki/数据库)和[操作系统](https://zh.m.wikipedia.org/wiki/操作系统)的[文件系统](https://zh.m.wikipedia.org/wiki/文件系统)中。

  一个B+树的节点其实可以分成好多层，规定最下边的那层，也就是存放我们用户记录的那层为第 `0` 层， 之后依次往上加。之前我们做了一个非常极端的假设：存放用户记录的页 `最多存放3条记录` ，存放目录项 记录的页 `最多存放4条记录` 。其实真实环境中一个页存放的记录数量是非常大的，假设所有存放用户记录 的叶子节点代表的数据页可以存放 `100条用户记录` ，所有存放目录项记录的内节点代表的数据页可以存放` 1000条目录项记录` ，那么：

* 如果B+树只有1层，也就是只有1个用于存放用户记录的节点，最多能存放 100 条记录。
* 如果B+树有2层，最多能存放 1000×100=10,0000 条记录。
* 如果B+树有3层，最多能存放 1000×1000×100=1,0000,0000 条记录。
* 如果B+树有4层，最多能存放 1000×1000×1000×100=1000,0000,0000 条记录。相当多的记 录！！！

  你的表里能存放 100000000000 条记录吗？所以一般情况下，我们 用到的B+树都不会超过4层 ，那我们 通过主键值去查找某条记录最多只需要做4个页面内的查找（查找3个目录项页和一个用户记录页），又 因为在每个页面内有所谓的 Page Directory （页目录），所以在页面内也可以通过 二分法 实现快速 定位记录。

##### 常见索引概念

  索引按照物理实现方式，索引可以分为 2 种：**聚簇（聚集）**和**非聚簇（非聚集）索引**。我们也把非聚集索引称为**二级索引或者辅助索引**。

 **1. 聚簇索引**

  聚簇索引并不是一种单独的索引类型，而是**一种数据存储方式**（所有的用户记录都存储在了叶子结点），也就是所谓的 `索引即数据，数据即索引`。

> > 术语"聚簇"表示当前数据行和相邻的键值聚簇的存储在一起

特点：

  使用记录主键值的大小进行记录和页的排序，这包括三个方面的含义：

* 页内的记录是按照主键的大小顺序排成一个 `单向链表` 。 
* 各个存放 `用户记录的页` 也是根据页中用户记录的主键大小顺序排成一个` 双向链表` 。 
* 存放` 目录项记录的页` 分为不同的层次，在同一层次中的页也是根据页中目录项记录的主键 大小顺序排成一个 `双向链表` 。

   B+树的` 叶子节点` 存储的是完整的用户记录。 所谓完整的用户记录，就是指这个记录中存储了所有列的值（包括隐藏列）。

**优点：**

* `数据访问更快` ，因为聚簇索引将索引和数据保存在同一个B+树中，因此从聚簇索引中获取数据比非 聚簇索引更快

* 聚簇索引对于主键的 `排序查找` 和 `范围查找` 速度非常快
* 按照聚簇索引排列顺序，查询显示一定范围数据的时候，由于数据都是紧密相连，数据库不用从多 个数据块中提取数据，所以 `节省了大量的io操作 `。

**缺点：**

* 插入速度严重依赖于插入顺序 ，按照主键的顺序插入是最快的方式，否则将会出现页分裂，严重影响性能。因此，对于InnoDB表，**我们一般都会定义一个自增的ID列为主键** 
* 更新主键的代价很高 ，因为将会导致被更新的行移动。因此，对于InnoDB表，**我们一般定义主键为 不可更新** 
* 二级索引访问需要两次索引查找 ，第一次找到主键值，第二次根据主键值找到行数据



**二级索引（辅助索引、非聚簇索引）**

  如果我们想以别的列作为搜索条件该怎么办？肯定不能是从头到尾沿着链表依次遍历记录一遍。

  答案：我们可以`多建几颗B+树`，不同的B+树中的数据采用不同的排列规则。比方说我们用`c2`列的大小作为数据页、页中记录的排序规则，再建一课B+树，效果如下图所示：

![image-20220904233853700](D:/typora复制的图片/image-20220904233853700.png)

这个B+树与上边介绍的聚簇索引有几处不同：

* 使用记录c2列的大小进行记录和页的排序，这包括三个方面的含义：
  * 页的记录是按照c2列的大小顺序排成一个`单向列表`。
  * 各个存放`用户项记录的页`也是根据页中记录的c2列大小顺序排成一个`双向列表`。
  * 存放`目录项记录的页`分为不同层次，在同一层次中的页也是根据页中目录项记录的c2列大小顺序排成一个`双向列表`
* B+树的叶子节点存储的并不是完整的用户记录，而只是`c2列 + 主键`这两个列的值。
* 目录项记录中不再是`主键 + 页号`的搭配，而变成了`c2列 + 页号`的搭配。

  所以我们现在想通过c2列的值查找某些记录的话就可以使用我们刚刚建好的这个B+树。以查找c2列的值为4的记录为例，查找过程如下：

* 确定目录项记录页

  根据根页面，也就是页44，可以快速定位到目录项记录所在的页为页42（因为 2 < 4< 9）。

* 通过目录项记录页确定用户记录真实所在页。

  在页42中可以快速定位到实际存储用户记录的页，但是由于c2列并没有唯一性约束，所以c2列的值为4的记录可能分布在多个数据页中，又因为 2 < 4 <= 4，所以确定实际存储用户记录的页在页34和页35中。

* 在真实存储用户记录的页中定位到具体的记录

  到页34和页35中定位到具体的记录。

* 但是这个B+树的叶子节点中的记录只存储了`c2列`和`c1列`（也就是`主键`）两个列，所以我们必须再根据主键值去聚簇索引中在查找一遍完整的用户记录。

  概念：**回表** 我们根据这个以c2列大小排序的B+树只能确定我们要查找记录的主键值，所以如果我们想根 据c2列的值查找到完整的用户记录的话，仍然需要到聚簇索引中再查一遍，这个过程称为 `回表` 。也就 是根据c2列的值查询一条完整的用户记录需要使用到 2 棵B+树！

  为什么我们还需要一次` 回表` 操作呢？直接把完整的用户记录放到叶子节点不OK吗？

**回答**：

  如果把完整的用户记录放到叶子结点是可以不用回表。但是`太占地方`了，相当于每建立一课B+树都需要把所有的用户记录再都拷贝一遍，这就有点太浪费存储空间了。

  因为这种按照`非主键列`建立的B+树需要一次回表操作才可以定位到完整的用户记录，所以这种B+树也被称为`二级索引`，或者辅助索引。由于使用的是c2列的大小作为B+树的排序规则，所以我们也称这个B+树为c2列简历的索引。

  非聚簇索引的存在不影响数据在聚簇索引中的组织，所以一张表可以有多个非聚簇索引。

![image-20220906122233942](D:/typora复制的图片/image-20220906122233942.png)

小结：聚簇索引与非聚簇索引的原理不同，在使用上也有一些区别：

1. 聚簇索引的`叶子节点`存储的就是我们的`数据记录`, 非聚簇索引的叶子节点存储的是`数据位置`。非聚簇索引不会影响数据表的物理存储顺序。
2. 一个表`只能有一个聚簇索引`，因为只能有一种排序存储的方式，但可以有`多个非聚簇索引`，也就是多个索引目录提供数据检索。
3. 使用聚簇索引的时候，数据的`查询效率高`，但如果对数据进行插入，删除，更新等操作，效率会比非聚簇索引低。

**联合索引**

  我们也可以同时以多个列的大小作为排序规则，也就是同时为多个列建立索引，比方说我们想让B+树按 照 c2和c3列 的大小进行排序，这个包含两层含义：

- 先把各个记录和页按照c2列进行排序。
- 在记录的c2列相同的情况下，采用c3列进行排序

  为c2和c3建立的索引的示意图如下：

![](D:/typora复制的图片/微信图片_20220906123413.png)

  如图所示，我们需要注意以下几点：

- 每条目录项都有c2、c3、页号这三个部分组成，各条记录先按照c2列的值进行排序，如果记录的c2列相同，则按照c3列的值进行排序
- B+树叶子节点处的用户记录由c2、c3和主键c1列组成

  注意一点，以c2和c3列的大小为排序规则建立的B+树称为 联合索引 ，本质上也是一个二级索引。它的意思与分别为c2和c3列分别建立索引的表述是不同的，不同点如下：

- 建立联合索引 只会建立如上图一样的1棵B+树。
- 为c2和c3列分别建立索引会分别以c2和c3列的大小为排序规则建立2棵B+树。

##### InnoDB的B+树索引的注意事项

  **根页面位置万年不动**

  实际上B+树的形成过程是这样的：

- 每当为某个表创建一个B+树索引（聚簇索引不是人为创建的，默认就有）的时候，都会为这个索引创建一个 `根结点` 页面。最开始表中没有数据的时候，每个B+树索引对应的 `根结点` 中即没有用户记录，也没有目录项记录。
- 随后向表中插入用户记录时，先把用户记录存储到这个`根节点` 中。
- 当根节点中的可用 `空间用完时` 继续插入记录，此时会将根节点中的所有记录复制到一个新分配的页，比如 `页a` 中，然后对这个新页进行 `页分裂` 的操作，得到另一个新页，比如`页b` 。这时新插入的记录根据键值（也就是聚簇索引中的主键值，二级索引中对应的索引列的值）的大小就会被分配到 `页a` 或者 `页b` 中，而 `根节点` 便升级为存储目录项记录的页。

  这个过程特别注意的是：一个B+树索引的根节点自诞生之日起，便不会再移动。这样只要我们对某个表建议一个索引，那么它的根节点的页号便会被记录到某个地方。然后凡是 `InnoDB` 存储引擎需要用到这个索引的时候，都会从哪个固定的地方取出根节点的页号，从而来访问这个索引。

  **内节点中目录项记录的唯一性**

  我们知道B+树索引的内节点中目录项记录的内容是 `索引列 + 页号` 的搭配，但是这个搭配对于二级索引来说有点不严谨。还拿 index_demo 表为例，假设这个表中的数据是这样的：

[![image-20220617151918786](D:/typora复制的图片/image-20220617151918786.png)](https://github.com/codinglin/StudyNotes/blob/main/MySQL高级篇/MySQL索引及调优篇.assets/image-20220617151918786.png)

  如果二级索引中目录项记录的内容只是 `索引列 + 页号` 的搭配的话，那么为 `c2` 列简历索引后的B+树应该长这样：

![image-20220906124456377](D:/typora复制的图片/image-20220906124456377.png)

  如果我们想新插入一行记录，其中 `c1` 、`c2` 、`c3` 的值分别是: `9`、`1`、`c`, 那么在修改这个为 c2 列建立的二级索引对应的 B+ 树时便碰到了个大问题：由于 `页3` 中存储的目录项记录是由 `c2列 + 页号` 的值构成的，`页3` 中的两条目录项记录对应的 c2 列的值都是1，而我们 `新插入的这条记录` 的 c2 列的值也是 `1`，那我们这条新插入的记录到底应该放在 `页4` 中，还是应该放在 `页5` 中？答案：对不起，懵了

  为了让新插入记录找到自己在那个页面，我们需要**保证在B+树的同一层页节点的目录项记录除页号这个字段以外是唯一的**。所以对于二级索引的内节点的目录项记录的内容实际上是由三个部分构成的：

- 索引列的值
- 主键值
- 页号

  也就是我们把`主键值`也添加到二级索引内节点中的目录项记录，这样就能保住 B+ 树每一层节点中各条目录项记录除页号这个字段外是唯一的，所以我们为c2建立二级索引后的示意图实际上应该是这样子的：

![image-20220906125048824](D:/typora复制的图片/image-20220906125048824.png)

  这样我们再插入记录`(9, 1, 'c')` 时，由于 `页3` 中存储的目录项记录是由 `c2列 + 主键 + 页号` 的值构成的，可以先把新纪录的 `c2` 列的值和 `页3` 中各目录项记录的 `c2` 列的值作比较，如果 `c2` 列的值相同的话，可以接着比较主键值，因为B+树同一层中不同目录项记录的 `c2列 + 主键`的值肯定是不一样的，所以最后肯定能定位唯一的一条目录项记录，在本例中最后确定新纪录应该被插入到 `页5` 中。

  **一个页面最少存储 2 条记录**

  一个B+树只需要很少的层级就可以轻松存储数亿条记录，查询速度相当不错！这是因为B+树本质上就是一个大的多层级目录，每经过一个目录时都会过滤掉许多无效的子目录，直到最后访问到存储真实数据的目录。那如果一个大的目录中只存放一个子目录是个啥效果呢？那就是目录层级非常非常多，而且最后的那个存放真实数据的目录中只存放一条数据。所以 **InnoDB 的一个数据页至少可以存放两条记录**。

#### MyISAM中的索引方案

  B树索引使用存储引擎如表所示：

| 索引 / 存储引擎 | MyISAM | InnoDB | Memory |
| --------------- | ------ | ------ | ------ |
| B-Tree索引      | 支持   | 支持   | 支持   |

  即使多个存储引擎支持同一种类型的索引，但是他们的实现原理也是不同的。Innodb和MyISAM默认的索引是Btree索引；而Memory默认的索引是Hash索引。

  MyISAM引擎使用 B+Tree 作为索引结构，叶子节点的data域存放的是数据记录的地址 。

##### MyISAM索引的原理

  我们知道InnoDB中索引即数据，也就是聚簇索引的那棵B+树的叶子节点中已经把所有完整的用户记录都包含了，而MyISAM的索引方案虽然也使用树形结构，但是却将索引和数据分开存储。

* 将表中的记录`按照记录的插入顺序`单独存储在一个文件中，称之为`数据文件`。这个数据文件并不划分为若干个数据页，有多少记录就往这个文件中塞多少记录就成了。由于在插入数据的时候并`没有刻意按照主键大小排序`，所以我们并不能在这些数据上使用二分法查找。
* 使用MyISAM存储引擎的表会把索引信息另外存储到一个称为`索引文件`的另一个文件中。MyISAM会单独为表的索引创建一个索引，只不过在索引的叶子节点中存储的不是完整的用户记录，而是`主键值 + 数据记录地址`的组合

![image-20220906132251527](D:/typora复制的图片/image-20220906132251527.png)

  这里设表一共有三列，假设我们以Col1为主键，上图是一个MyISAM表的主索引（Primary Key）示意。可以看出**MyISAM的索引文件仅仅保存数据记录的地址**。在MyISAM中，主键索引和二级索引（Secondary Key）在结构上没有任何区别，只是主键索引要求Key是唯一的，而二级索引的Key可以重复。如果我们在Clo2上建立一个二级索引，则此索引的结构如下图所示：

![image-20220906132949449](D:/typora复制的图片/image-20220906132949449.png)

  同样也是一棵B+树，data域保存数据记录的地址。因此，MyISAM中索引检索的算法为：首先按照B+树搜索算法搜索索引，如果指定的key存在，则取出其data域的值，然后以data域的值为地址，读取相应数据记录。

##### MyISAM 与 InnoDB对比

  **MyISAM的索引方式都是“非聚簇”的，与InnoDB包含1个聚簇索引是不同的。小结两种引擎中索引的区别：**

  ① 在InnoDB存储引擎中，我们只需要根据主键值对 聚簇索引 进行一次查找就能找到对应的记录，而在 MyISAM 中却需要进行一次 回表 操作，意味着MyISAM中建立的索引相当于全部都是 二级索引 。

  ② InnoDB的数据文件本身就是索引文件，而MyISAM索引文件和数据文件是 分离的 ，索引文件仅保存数 据记录的地址。

  ③ InnoDB的非聚簇索引data域存储相应记录 主键的值 ，而MyISAM索引记录的是 地址 。换句话说， InnoDB的所有非聚簇索引都引用主键作为data域。

  ④ MyISAM的回表操作是十分 快速 的，因为是拿着地址偏移量直接到文件中取数据的，反观InnoDB是通 过获取主键之后再去聚簇索引里找记录，虽然说也不慢，但还是比不上直接用地址去访问。

  ⑤ InnoDB要求表 必须有主键 （ MyISAM可以没有 ）。如果没有显式指定，则MySQL系统会自动选择一个 可以非空且唯一标识数据记录的列作为主键。如果不存在这种列，则MySQL自动为InnoDB表生成一个隐 含字段作为主键，这个字段长度为6个字节，类型为长整型。

**小结：**

  了解不同的存储引擎的索引实现方式对于正确使用和优化索引都非常有帮助，比如：

  举例：知道了InnoDB的索引实现后，就很容易明白`为什么不建议使用过长的字段作为主键`，因为所有的二级索引都引用主键索引，过长的主键索引会令二级索引变得过大。

  举例：用非单调的字段作为主键在InnoDB中不是个好主意，因为InnoDB数据文件本身是一课B+树，非单调的主键会造成在插入新纪录时，数据文件为了维护B+树的特性而频繁的分裂调整，十分低效，而使用`自增字段作为主键则是一个很好的选择`。

![image-20220906134440617](D:/typora复制的图片/image-20220906134440617.png)

####  索引的代价

  索引是个好东西，可不能乱建，它在空间和时间上都会有消耗：

- **空间上的代价**

  每建立一个索引都要为它建立一棵B+树，每一棵B+树的每一个节点都是一个数据页，一个页默认会 `占用 16KB `的存储空间，一棵很大的B+树由许多数据页组成，那就是很大的一片存储空间。

- **时间上的代价**

  每次对表中的数据进行 增、删、改 操作时，都需要去修改各个B+树索引。而且我们讲过，B+树每层节点都是按照索引列的值 `从小到大的顺序排序` 而组成了 `双向链表` 。不论是叶子节点中的记录，还 是内节点中的记录（也就是不论是用户记录还是目录项记录）都是按照索引列的值从小到大的顺序 而形成了一个单向链表。而增、删、改操作可能会对节点和记录的排序造成破坏，所以存储引擎需 要额外的时间进行一些 `记录移位` ， `页面分裂` 、 `页面回收` 等操作来维护好节点和记录的排序。如果 我们建了许多索引，每个索引对应的B+树都要进行相关的维护操作，会给性能拖后腿。

> > 一个表上索引建的越多，就会占用越多的存储空间，在增删改记录的时候性能就越差。为了能建立又好又少的索引，我们得学学这些索引在哪些条件下起作用的。

#### MySQL数据结构选择的合理性

  从MySQL的角度讲，不得不考虑一个现实问题就是磁盘IO，如果我们能让索引的数据结构尽量减少磁盘IO操作，所消耗的时间也就越小。可以说，磁盘的IO操作次数对索引的使用效率至关重要。

  查找都是索引操作，一般来说索引非常大，尤其是关系型数据库，当数据量比较大的时候，索引的大小有可能几个G甚至更多，为了减少索引在内存的占用，**数据库索引是存储在外部磁盘上的**。当我们利用索引查询的时候，不可能把整个索引全部加载到内存，只能逐一加载，那么MySQL衡量查询效率的标准就是磁盘IO的次数。

##### 全表查询

  查找数据时，一张表一张表的检索，直到查找到数据为止，时间复杂度为O(n)。

##### Hash查询

  Hash 本身是一个函数，又称为散列函数，它可以帮助我们大幅度提升检索数据的效率。

  Hash 算法是通过某种确定性的算法（比如 MD5，SHA1，SHA2，SHA3）将输入转变为输出。相同的输入永远可以得到相同的输出，假设输入内容有微小偏差，在输出中通常会有不同的结果。

  如果你想要验证两个文件是否相同，那么你不需要把两份文件直接拿来比对，只需要让对方把 Hash 函数计算得到的结果告诉你即可，然后在本地同样对文件进行Hash函数的运算，最后通过比较这两个Hash函数的结果是否相同，就可以知道这两个文件是否相同。

  **加快查找速度的数据结构，常见的有两类：**

(1) 树，例如平衡二叉搜索树，查询/插入/修改/删除的平均时间复杂度都是 `O(log2N)`;

(2)哈希，例如HashMap，查询/插入/修改/删除的平均时间复杂度都是 `O(1)`; (key, value)

![image-20220906151604596](D:/typora复制的图片/image-20220906151604596.png)

  采用Hash进行检索效率非常高，基本上一次检索就可以找到数据，而B+树需要自顶向下依次查找，多次访问节点才能找到数据，中间需要多次IO操作，从效率来说Hash比B+树更快。

  在哈希的方式下，一个元素k处于h(k)中，即利用哈希函数h，根据关键字计算出槽的位置。函数h将关键字域映射到哈希表T[0...m-1]的槽位上。

![image-20220906155127801](D:/typora复制的图片/image-20220906155127801.png)

  上图中哈希函数h有可能将两个不同的关键字映射到相同的位置，这叫做 碰撞 ，在数据库中一般采用 链 接法 来解决。在链接法中，将散列到同一槽位的元素放在一个链表中，如下图所示：

![image-20220906161031728](D:/typora复制的图片/image-20220906161031728.png)

实验：体会数组和hash表的查找方面的效率区别

```java
// 算法复杂度为 O(n)
@Test
public void test1(){
    int[] arr = new int[100000];
    for(int i = 0;i < arr.length;i++){
        arr[i] = i + 1;
    }
    long start = System.currentTimeMillis();
    for(int j = 1; j<=100000;j++){
        int temp = j;
        for(int i = 0;i < arr.length;i++){
            if(temp == arr[i]){
                break;
            }
        }
    }
    long end = System.currentTimeMillis();
    System.out.println("time： " + (end - start)); //time： 823
}
```

```java
// 算法复杂度为 O(1)
@Test
public void test2(){
    HashSet<Integer> set = new HashSet<>(100000);
    for(int i = 0;i < 100000;i++){
    	set.add(i + 1);
    }
    long start = System.currentTimeMillis();
    for(int j = 1; j<=100000;j++) {
        int temp = j;
        boolean contains = set.contains(temp);
    }
    long end = System.currentTimeMillis();
    System.out.println("time： " + (end - start)); //time： 5
}
```

  **Hash结构效率高，那为什么索引结构要设计成树型呢？**

  原因1：Hash 索引仅能满足（=）、（<>）和IN查询。如果进行范围查询，哈希型索引，时间复杂度会退化为O(n)；而树形的有序特性，依然能够保持O(log2N)的高效率。

  原因2：Hash 索引还有一个缺陷，数据的存储是没有顺序的，在ORDER BY的情况下，使用Hash索引还需要对数据重新排序。

  原因3：对于联合索引的情况，Hash值是将联合索引键合并后一起计算的，无法对单独一个键或者几个索引键进行查询。

  原因4：对于等值查询来说，通常Hash索引的效率最高，也不过存在一些情况，就是索引列的重复值如果很多，效率就会降低。这是因为遇到Hash冲突时，需要遍历桶中的行指针来进行比较，找到查询的关键字，非常耗时。所以，Hash索引通常不会用到重复值比较多的列上，比如性别列、年龄的情况等。

**Hash索引适用存储引擎如表所示：**

| 索引 / 存储引擎 | MyISAM | InnoDB | Memory |
| --------------- | ------ | ------ | ------ |
| HASH索引        | 不支持 | 不支持 | 支持   |

**Hash索引的适用性：**

 Hash索引存在很多的限制，相比之下数据库中B+树索引的使用面会更广，不过也有一些场景采用Hash索引效率会更高，比如在键值型（key-value）数据库中，Redis存储的核心就是Hash表。

  MySQL的Memory存储引擎支持Hash存储，如果我们需要用到查询的临时表，就可以选择Memory存储引擎，把某个字段设置为Hash索引，比如字符串类型的字段，进行Hash计算之后长度可以缩短到几个字节。当字段的重复度低，而且经常需要进行等值查询的时候，采用Hash索引是个不错的选择。

  另外，InnoDB本身不支持Hash索引，但是提供自适应Hash索引（Adaptive Hash Index）。什么情况下才会使用自适应Hash索引呢？如果某个数据库经常被访问，当满足一定条件的时候，就会将这个数据页的地址存放到Hash表中。这样下次查询的时候，就可以直接找到这个页面的所在位置。这样让B+树也具备了Hash索引的优点。

![image-20220906185034811](D:/typora复制的图片/image-20220906185034811.png)

  采用自适应 Hash 索引目的是方便根据 SQL 的查询条件加速定位到叶子节点，特别是当 B+ 树比较深的时 候，通过自适应 Hash 索引可以明显提高数据的检索效率。 

  我们可以通过 innodb_adaptive_hash_index 变量来查看是否开启了自适应 Hash，比如：

```mysql
# 结果为 ON
show variables like '%adaptive_hash_index';
```

##### 二叉搜索树

  如果利用二叉树作为结构，那么磁盘的IO次数索引和我们的索引树的高度是相关的。

**1. 二叉搜索树的特点**

- 一个节点最多只能有两个子节点，也就是一个节点度不能超过2
- 左子节点 < 本节点; 子节点>=本节点，比我大的向右，比我小的向左

**2. 查找规则**

  我们先来看下最基础的二叉搜索树（Binary Search Tree），搜索某个节点和插入点的规则一样，我们假设搜索插入的数值为Key；

  1、如果key大于根节点，则在右子树中进行查找；

  2、如果key小于根节点，则在左子树中进行查找；

  3、如何key等于根节点，也就是找到了这个节点，返回根节点即可。

  举个例子，我们对数列（34，22，89，5，23，77,91）创造出来的二分查找树如下图所示：

![image-20220906190534892](D:/typora复制的图片/image-20220906190534892.png)

  但是存在特殊情况，就是有时候二叉树的深度非常大，比如我们给出的数列顺序是（5，22，23，34 ，77,89,91），创造出来的二叉树如下图所示。

![image-20220906190815763](D:/typora复制的图片/image-20220906190815763.png)

  为了提高查询效率，就需要 减少磁盘IO数 。为了减少磁盘IO的次数，就需要尽量 降低树的高度 ，需要把 原来“瘦高”的树结构变的“矮胖”，树的每层的分叉越多越好

##### AVL树

  为了解决上面二叉树退化成链表的问题，人们提出了平衡二叉树（Balanced Binary Tree），又称为AVL树（有别于AVL算法），它在二叉搜索树的基础上增加了约束，具有以下性质：

**它是一棵空树或者它的左右两个子树的高度差的绝对值不超过1，并且左右两个子树都是一棵平衡二叉树**

  常见的平衡二叉树有很多种，包括了平衡二叉搜索树、红黑树、数堆、伸展树。平衡二叉搜索树是最早提出来的自平衡二叉搜索树，当我们提到平衡二叉搜索树时一般指的就是平衡二叉搜索树。事实上，第一棵树就属于平衡二叉搜索树，搜索时间复杂度就是O(log2n)。

  数据查询的时间主要依赖于磁盘IO的次数，如果我们采用二叉树的形式，即使通过平衡二叉搜索树进行了改进，树的深度也就是O(log2n)，当n比较大时，深度也是比较高的

![image-20220906192055727](D:/typora复制的图片/image-20220906192055727.png)

  `每访问一次节点就需要进行一次磁盘 I/O 操作`，对于这样的树来说，我们需要 5 次 I/O 操作。虽然平衡二叉树的效率高，但树的深度也同样高，因此着磁盘I/O操作次数多，会影响整体数据查询的效率。

  同样的数据，如果我们把二叉改成M叉树（M>2）呢？当M=3时，同样的31个异树可以由下面的三叉树来进行存储

![image-20220906192242796](D:/typora复制的图片/image-20220906192242796.png)

  你能看到此时树的高度降低了，当数据量N大的时候，以及树的分叉M大的时候，M叉树的高度会远小于树二叉树的高度（M>2）。所以，我们需要把`树从“瘦高”变“矮胖”。

##### B Tree

  B的英文是Balance Tree，也就是平衡树`多路平衡查找树`。简写为B-Tree。它的高度远小于平衡树二叉树的高度。

![image-20220906192440855](D:/typora复制的图片/image-20220906192440855.png)

  B树作为多路平衡查找树，它的每一个节点最多可以包括M个子节点，`M 称为 B树 的阶`。每个磁盘块中包括了关键字和子节点指针。如果一个磁盘块中包含了x个关键字，那么指针数就是x+1.对于一个100阶的B树来说，如果有3层的话最多可以存储约100万的索引数据。对于大量的索引数据来说，采用B树的结构是非常适合的，因为树的高度远小于二叉树的高度

  一个M阶的B树（M>2）有以下的特性：

1. 根节点的儿子数的范围是[2,M]。
2. 节点中间包含k-1个关键字和k个孩子，孩子的数量=关键字的数量+1，k的取值范围为[ceil(M/2), M]。
3. 节点叶子包括k-1个关键字（叶子节点没有孩子），k的取值范围为[ceil(M/2), M]。
4. 节点节点节点的关键字为：Key[1], Key[2], ..., Key[k-1]，且关键字按照升序示例，即Key[i]<Key[i+1]。此时k-1个关键字相当于划分了k个范围，也就是着k个指针，即为：P[1], P[2], ..., P[k]，其中P[1]指向关键字Key[1] 的小于子树，P[i] 指向关键字属于 (Key[i-1], Key[i]) 的子树，P[k] 指向关键字大于 Key[k-1] 的子树树。
5. 所有节点叶子位于同一个层。

  上面那张图所表示的B树就是一棵3阶的B树。我们可以看下就是磁盘块2，里面的关键字为（8，12），它有3个孩子（3，5），（9 ，10) 和 (13，15)，你看到 (3，5) 小于 8，(9，10) 在 8 和 12 之间，而 (13，15) 大于 12，正好符合我们刚刚给出的特征。

  然后我们想要查找搜索结果的关键字是9，然后我们可以按照下面的顺序进行如下：

1. 我们与根节点的关键字（17，35）进行比较，9下17得到结果P1；
2. 按照指针 P1 找到磁盘块 2，关键字为（8，12），因为 9 在 8 和 12 之间，所以我们得到指针P2 ；
3. 按照指针P2 找到磁盘块 6，关键字为（9，10），然后我们找到了关键字 9。

  你能看出来在 B 树的搜索过程中，我们比较的次数并不少，但如果把数据读取出来然后在内存中进行比较，这个时间就是可以忽略不计的。而读取磁盘块本身需要进行 I/O 操作，消耗的时间比在内存中进行比较所需要的时间要多，是数据查找用时的重要因素。 B 树相比于平衡二叉树来说磁盘 I/O 操作要少 ， 在数据查询中比平衡二叉树效率要高。所以只要树的高度足够低，IO次数足够少，就可以提高查询性能 。

**小结：**

   1、B树在插入和删除节点的时候如果导致树不平衡，就通过自动调整节点的位置来保持树的自平衡。

   2、关键字集合分布在整棵树中，即叶子节点和非叶子节点都存放数据。搜索有可能在非叶子节点结束。

   3、其搜索性能等价于在关键字全集内做一次二分查找

![image-20220906202829063](D:/typora复制的图片/image-20220906202829063.png)

##### B+树

  B+树也是一种多路搜索树，基于 B树 做出了改进，主流道 DBMS 都支持 B+树的索引方式，比如MySQL。相比于 B树，B+树适用于文件索引系统

**B+树和B树的差异**

* 有 k 个孩子的节点就有 k 个关键字。也就是孩子数量 = 关键字数，而 B 树中，孩子数量 = 关键字数 +1。  

* 非叶子节点的关键字也会同时存在在子节点中，并且是在子节点中所有关键字的最大（或最小）。 

* 非叶子节点仅用于索引，不保存数据记录，跟记录有关的信息都放在叶子节点中。而 B 树中， 非叶子节点既保存索引，也保存数据记录 。 

* 所有关键字都在叶子节点出现，叶子节点构成一个有序链表，而且叶子节点本身按照关键字的大小从小到大顺序链接。

 下图就是一棵B+树，阶数为3，根节点中的关键字1、18、35分别是子节点（1,8,14），（18,24,31）和（35,41,53）中的最小值每一层父节点的关键字都会出现在下一层的子节点的关键字中，因此在叶子节点中包括了所有的关键字信息，并且每一个叶子节点都有一个指向下一个节点的指针，这样就形成了一个链表。

![image-20220906204123459](D:/typora复制的图片/image-20220906204123459.png)

  比如，我们想要查找关键字16，B+树会自顶向下逐层进行查询：

  1、与根节点的关键字（1,8,14）进行比较，16在1和18之间，得到指针P1（指向磁盘块 2）

  2、找到磁盘块2，关键字（1,8,14），因为16大于14，所以得到指针P3（指向磁盘块 7）

  3、找到磁盘块7，关键字为（14,16,17），然后我们找到了关键字16，所以可以找到关键字16所对应的数据。

  整个过程一共进行了3次IO操作，看起来B+树和B树查询过程差不多，但是B+树和B树有个根本的差异在于，**B+树的中间节点并不直接存储数据**。这样的好处有什么吗？

  首先，B+树的查询效率更稳定。因为B+树每次都只访问到叶子节点才能找到对应的数据，而在B树中，非叶子节点也会存储数据，这样就会造成查询效率不稳定的情况，有时候访问到了非叶子节点就可以找到关键字，而有时候需要访问到叶子节点才能找到关键字。

  其次，B+树的查询效率更高，这是因为通常B+树比B树更矮胖（阶数更大，深度更低），查询所需要的磁盘IO也会更少。同样的磁盘页大小，B+树可以存储更多的节点关键字。

  不仅是对单个关键字的查询上，在查询范围上，B+树的效率也比B树高。这是因为所有关键字都出现在B+树的叶子节点中，叶子节点之间会有指针，数据又是递增的，这使得我们范围查找可以通过指针连接查找。而在B树中则需要通过中序遍历才能完成查询范围的查找，效率要低很多。

> > B 树和 B+ 树都可以作为索引的数据结构，在 MySQL 中采用的是 B+ 树。
> >
> > 但B树和B+树各有自己的应用场景，不能说B+树完全比B树好，反之亦然。

**思考题：为了减少IO，索引树会一次性加载吗？**

> > 1、数据库索引是存储在磁盘上的，如果数据量很大，必然导致索引的大小也会很大，超过几个G。
> >
> > 2、当我们利用索引查询时候，是不可能将全部几个G的索引都加载进内存的，我们能做的只能是：逐一加载每一个磁盘页，因为磁盘页对应索引树的节点。

**思考题：B+树的存储能力如何？为什么说一般查找行记录，最多只需1~3次IO**

> > InnoDB存储引擎中页的大小为16KB，一般表的主键类型为INT（占用4个字节）或BIGINT（占用8个字节），指针类型也一般为4或8个字节，也就是说一个页（B+树中一个节点）中大概存储16KB/（8B + 8B）= 1K个键值（因为是估值，为方便计算，这里的K值取值为10^3^。也就是说一个深度为3的B+树索引就可以维护 10 亿条记录。（这里假定一个数据页也存储 10^3^条行记录数据）
> >
> > 实际情况中每个节点可能不能填充满，因此在数据库中，B+树的高度一般在2~4层。MySQL的InnoDB存储引擎在设计时将根节点常驻内存的，也就是说查找某一键值的行记录时最多只需要`1~3`次磁盘IO操作。

  **思考题：为什么说B+树比B-树更适合实际应用中操作系统的文件索引和数据库索引？**

> > 1、B+树的磁盘读写代价更低
> >
> >   B+树的内部节点并没有指向关键字具体信息的指针。因此其内部节点相对B树更小。如果把所有同一内部节点的关键字存放在同一盘中，那么盘块所能容纳的关键字数量也越多。一次性读入内存中的需要查找的关键字也就越多。相对来说IO读写次数也就降低了
> >
> > 2、B+树查询效率更加稳定
> >
> >   由于非中节点并不是最终指向文件内容的节点，而只是叶子节点中关键字的索引。所以任何关键字的查找必须走一条从根节点到叶子节点的路。所有关键字查询的路径长度相同，导致每一个数据的查询效率相当。

  **思考题：Hash索引与B+树索引的区别**

> > 1、Hash索引不能进行范围查询，而B+树可以。这是因为Hash索引指向的数据是无序的，而B+树的叶子节点是个有序的链表
> >
> > 2、Hash索引不支持联合索引的最左原则（即联合索引的部分索引无法使用），而B+
> >
> > 树可以。对于联合索引来说，Hash索引在计算Hash值的时候是将索引键合并后在一起计算Hash值，所以不会针对每个索引单独计算Hash值，因此如果用到联合索引的一个或者几个索引时，联合索引无法被利用
> >
> > 3、Hash索引不支持ORDER BY排序，因为Hash索引指向的数据是无序的，因此无法起到排序优化的作用，而B+树索引数据是有序的，可以起到对该字段ORDER BY排序优化的作用。同理，我们也无法用Hash索引进行模糊查询，而B+树使用LIKE进行模糊查询的时候，LIKE后面后模糊查询（比如%结尾）的话就可以起到优化作用。
> >
> > 4、InnoDB不支持Hash索引

  **思考题：Hash 索引与 B+ 树索引是在建索引的时候手动指定的吗？**

> > 去MySQL官网查看存储引擎的信息。
> >
> > 你能看到，针对InnoDB和MyISAM存储引擎，都会默认采用B+树索引，无法使用Hash索引。InnoDB提供自适应Hash是不需要手动指定的。如果是 Memory/Heap 和 NDB存储引擎，是可以进行选择Hash索引的

##### R树

  R-Tree在MySQL很少使用，仅支持 geometry数据类型 ，支持该类型的存储引擎只有myisam、bdb、 innodb、ndb、archive几种。举个R树在现实领域中能够解决的例子：查找20英里以内所有的餐厅。如果 没有R树你会怎么解决？一般情况下我们会把餐厅的坐标(x,y)分为两个字段存放在数据库中，一个字段记 录经度，另一个字段记录纬度。这样的话我们就需要遍历所有的餐厅获取其位置信息，然后计算是否满 足要求。如果一个地区有100家餐厅的话，我们就要进行100次位置计算操作了，如果应用到谷歌、百度 地图这种超大数据库中，这种方法便必定不可行了。R树就很好的 解决了这种高维空间搜索问题 。它把B 树的思想很好的扩展到了多维空间，采用了B树分割空间的思想，并在添加、删除操作时采用合并、分解 结点的方法，保证树的平衡性。因此，R树就是一棵用来 **存储高维数据的平衡树** 。相对于B-Tree，**R-Tree 的优势在于范围查找**。

| 索引/存储引擎 | MyISAM | InnoDB | Memory |
| ------------- | ------ | ------ | ------ |
| R-Tree索引    | 支持   | 支持   | 不支持 |

##### 附录：算法的时间复杂度

  同一问题可用不同算法解决，而一个算法的质量优劣将影响到算法乃至程序的效率。算法分析的目的在于选择合适算法和改进算法

| 数据结构                     | 查找    | 插入    | 删除    | 遍历 |
| ---------------------------- | ------- | ------- | ------- | ---- |
| 数组                         | O(N)    | O(1)    | O(N)    | ——   |
| 有序数组                     | O(logN) | O(N)    | O(N)    | O(N) |
| 链表                         | O(N)    | O(1)    | O(N)    | ——   |
| 有序链表                     | O(N)    | O(N)    | O(N)    | O(N) |
| 二叉树（一般情况）           | O(logN) | O(logN) | O(logN) | O(N) |
| 二叉树（最坏情况）           | O(N)    | O(N)    | O(N)    | O(N) |
| 平衡树（一般情况和最坏情况） | O(logN) | O(logN) | O(logN) | O(N) |
| 哈希表                       | O(1)    | O(1)    | O(1)    | ——   |



### InnoDB数据存储结构

#### 数据库的存储结构：页

  索引结构给我们提供了高效的索引方式，不过索引信息以及数据记录都是保存在文件上的，确切的说是存储在页结构中。另一方面，索引是在存储引擎中实现的，MySQL服务器的存储引擎负责对表中数据的读取和写入工作。不同的存储中存放的格式一般不同的，甚至有的存储引擎比如Memory都不用磁盘来存储引擎。

  InnoDB是MySQL8.0的默认存储引擎。

##### 内存与内存单位：页

  InnoDB将数据划分为若干个页，InnoDB中页的大小默认为**16KB**。

  以页作为磁盘和内存之间交互的基本单位，也就是一次最少要从磁盘中读取16KB的内容到内存中，一次最少把内存中的16KB内容刷新到磁盘中。也就是说，**在数据库中，不论读一行，还是读多行，都是将这些行所在的页进行加载。也就是说，数据库管理存储空间的基本单位是页（Page），数据库IO操作最小的单位是页**。一个页可以存储多个行记录。

> > 记录是按照行来存储的，但是数据库的读取并不以行为单位，否则一次读取（也就是一次IO操作）只能处理一行记录，效率会非常低。

![image-20220907103321566](D:/typora复制的图片/image-20220907103321566.png)

##### 页结构概述

  页a、页b、页c......页n这些页可以不在物理结构上相连，只要通过双向链表相关联即可。每个数据页中的记录会按照主键值从小到大的顺序组成一个单向链表，每个数据页都会为存储在它里边的记录生成一个页目录，在通过主键查找某条记录的时候可以在页目录中使用二分法快速定位到对应的槽，然后再遍历该槽对应分组中的记录即可快速找到指定的记录

##### 页的大小

  不同的数据库管理系统（简称 DBMS）的页大小不同。比如在MySQL的InnoDB存储引擎中，默认的大小是16KB，我们可以通过下面的命令来进行查看：

```mysql
SHOW VARIABLES LIKE '%innodb_page_size%';
```

  SQL Server中页的大小为8KB，而在Oracle中我们用 “块” （Block）来术语表示 “页”，Oracle支持的块大小为2KB、4KB、8KB、16KB、32KB和64KB。

##### 页的上层结构

  另外在数据库中，还存在着区（Extent）、段（Segment）和表空间（Tablespace）的概念。行、页、区、段、表空间的关系图如下：

![image-20220907104553036](D:/typora复制的图片/image-20220907104553036.png)

  区（Extent）是比页大一级的存储结构，在InnoDB存储引擎中，一个区会分配64个连续的页。因为InnoDB中的页大小默认是16KB，所以一个区的大小是 64*16KB = 1MB。

  段（Segment）由一个或多个区组成，区在文件系统是一个连续分配的空间（在InnoDB中是连续的64个页），不过在段中不要求区与区之间是相邻的。段是数据库中分配的单位，不同类型的数据库对象以不同的段形式存在。当我们创建数据表、索引的时候，就会相应创建对应的段，比如创建一张表时会创建一个表段，创建一个索引会创建一个索引段。

  表空间（Tablespace）是一个逻辑容器，表空间存储的对象是段，在一个表空间可以有一个或多个段，但是一个段只能属于一个表空间。数据库有一个或多个表空间组成，表空间从管理上可以划分为系统表空间、用户表空间、撤销表空间、临时表空间等。

#### 页的内部结构

  页如果按类型分类的话，常见的有`数据页（保存B+树节点）、系统表、Undo 页 和 事物数据页`等。数据页是我们最常使用的页。

`16KB`数据页的空间大小划分为七个头部分，分别是文件头（File Header）、页头（Page Header)、最大最小记录（Infimum + supremun）、用户记录（User Records）、空闲空间（Free Space）、页目录（Page Directory）和文件尾（File Tailer）。

  页结构的示意图如下：

  ![image-20220907120521888](D:/typora复制的图片/image-20220907120521888.png)

  这七个部分作用分别如下：

| 名称               | 占用大小 | 说明                                 |
| ------------------ | -------- | ------------------------------------ |
| File Header        | 38 字节  | 文件头，描述页的信息                 |
| Page Header        | 56 字节  | 页头，页的状态信息                   |
| Infimum + Supremum | 26 字节  | 最大和最小记录，这是两个虚拟的行记录 |
| User Records       | 不确定   | 用户记录，存储行记录内容             |
| Free Space         | 不确定   | 空闲记录，页中还没有被使用的空间     |
| Page Directory     | 不确定   | 页目录，存储用户记录的相对位置       |
| File Header        | 8 字节   | 文件尾，检验页是否完整               |

  我们将这7个结构分为3个部分

##### 第一部分：File Header（文件头部）和 File Trailer（文件尾部）

首先是文件通用部分，也就是`文件头`和`文件尾`。

**1. 文件头部信息**

  不同类型的页都会以`File Header`作为第一个组成部分，它描述了一些针对各种页都通用的一些信息，比方说这个页的编码是多少，它的上一个页、下一个页是谁等，所有的数据页都会组成一个双向链表。这个部分占用固定的38个字节，由下边内容组成

| 名称                             | 占用空间大小 | 描述                                                         |
| -------------------------------- | ------------ | ------------------------------------------------------------ |
| FIL_PAGE_SPACE_OR_CHKSUM         | 4 字节       | 页的检验和（checksum值）                                     |
| FIL_PAGE_OFFSET                  | 4 字节       | 页号                                                         |
| FIL_PAGE_PREV                    | 4 字节       | 上一页的页号                                                 |
| FIL_PAGE_NEXT                    | 4 字节       | 下一页的页号                                                 |
| FIL_PAGE_LSN                     | 8 字节       | 页面被最后修改时对应的日志序列位置（英文名是Log Sequence Number） |
| FIL_PAGE_TYPE                    | 2 字节       | 该页的类型                                                   |
| FIL_PAGE_FILE_FLUSH_LSN          | 8 字节       | 仅在系统表空间的一个页定义，代表文件至少被刷新到了对应的LSN值 |
| FIL_PAGE_ARCH_LOG_NO_OR_SPACE_ID | 字节         | 页属于哪个表空间                                             |

其中：

* `FIL_PAGE_OFFSET`

  每一个页都有一个单独的页号，就跟你的身份证号码一样，InnoDB通过页号可以唯一定位一个页。

* `FIL_PAGE_TYPE`

  这个代表当前页的类型。InnoDB为了不同的目的而把页分为不同的类型，上边介绍的其实都是存储记录的数据页，其实还有很多别的类型的页。

  | 类型名称                | 十六进制 | 描述                           |
  | ----------------------- | -------- | ------------------------------ |
  | FIL_PAGE_TYPE_ALLOCATED | 0x0000   | 最新分配还没使用               |
  | FIL_PAGE_UNDO_LOG       | 0x0002   | Undo日志页                     |
  | FIL_PAGE_INODE          | 0x0003   | 段信息节点                     |
  | FIL_PAGE_IBUF_FREE_LIST | 0x0004   | Insert Buffer 空闲列表         |
  | FIL_PAGE_IBUF_BITMAP    | 0x0005   | Insert Buffer 位图             |
  | FIL_PAGE_TYPE_SYS       | 0x0006   | 系统页                         |
  | FIL_PAGE_TYPE_TRX_SYS   | 0x0007   | 事务系统数据                   |
  | FIL_PAGE_TYPE_FSP_HDR   | 0x0008   | 表空间头部信息                 |
  | FIL_PAGE_TYPE_XDES      | 0x0009   | 扩展描述页                     |
  | FIL_PAGE_TYPE_BLOB      | 0x000A   | 溢出页                         |
  | FIL_PAGE_INDEX          | 0x45BF   | 索引页，也就是我们所说的数据页 |

  我们存放记录的数据页类型是FIL_PAGE_INDEX，也就是所谓的数据页。

**2. 数据页的链表实现**

  在文件头部的内容中有两个属性：`FIL_PAGE_PRVE`和`FIL_PAGE_NEXT`

  InnoDB都是以页为单位存放数据的，如果数据分散到多个不连续的页中存储的话需要把这些页关联起来，`FIL_PAGE_PRVE`和`FIL_PAGE_NEXT`就分别代表本页的上一个和下一个页的页号。这样通过建立一个双向链表把许许多多的页就串联起来了，保证这些页之间不需要是物理上的连续，而是逻辑上的连续。

**3. 什么是校验和**

  就是对于一个很长的字节串来说，我们会通过某种算法来计算一个比较短的值来代表这个很长的字节串，这个比较短的值就称为校验和。在比较两个很长的字节串之前，先比较这两个长字节串的校验和，如果校验和都不一样，则两个长字节串肯定是不同的，所以省去了直接比较两个比较长的字节串的时间损耗。 

**4. 检验页的完整性**

  InnoDB存储引擎以页为单位把数据加载到内存进行处理，如果该页中的数据在内存中被修改了，那么在修改后的某个时间需要把数据同步到磁盘中，但是在同步了一半的时候断电了，造成了该页传输的不完整。

  为了检查一个页是否完整（也就是在同步的时候有没有只发生同步一半的尴尬情况），这时可以通过文件尾的校验和（Checksum 值）与文件头的校验和（CHecksum 值）作对比，如果两个值不相等则证明页的传输有问题，需要重新进行传输，否则认为页的传输已经完成。

  **具体的**：每当一个页面在内存中修改了，在同步之前就要把它的校验和算出来，因为File Header在页面的前边，所以校验和会被首先同步到磁盘，当完全写完时，校验和也会被写到页的尾部，如果完全同步成功，则页的首部和尾部的校验和应该是一致的。如果写了一半儿断电了，那么在File Header中的校验和就代表着已经修改过的页，而在File Trailer中的校验和代表着原先的页，二者不同则意味着同步中间出了错。这里，校验方式就是采用 Hash 算法进行校验。

**5. 文件尾部信息**

* **前4个字节代表页的校验和**：这个部分是和File Header中的校验和相对应的。

* **后4个字节代表页面被最后修改时对应的日志序列位置（LSN）**：这个部分也是为了校验页的完整性的，如果首部和尾部的LSN值校验不成功的话，就说明同步过程出现了问题。

##### 第二部分：User Records（用户记录）、最大最小记录（Infimum + supremun）和空闲空间（Free Space）

  第二个部分是记录部分，页的主要作用是存储记录，所以“最大和最小记录”和“用户记录”部分占了页结构的主要空间。

###### 空闲空间（Free Space）

  我们自己存储的记录会按照指定的行格式存储到User Records部分。但是在一开始生成页的时候，其实并没有User Records这个部分，每当我们插入一条记录，都会从Free Space部分，也就是尚未使用的存储空间中申请一个记录大小的空间划分到User Records部分，当Free Space部分的空间全部被User Records部分替代掉之后，也就意味着这个页使用完了，如果还有新的记录插入的话，就需要去申请新的页了。

###### User Records（用户记录）

  User Records中的这些记录按照**指定的行格式**一条一条摆在User Records部分，相互之间形成**单链表**。 

  用户记录里的一条条数据如何记录？这里需要讲讲记录行格式的记录头信息。

###### 最大最小记录（Infimum + supremun）

  记录可以比较大小吗？

  是的，记录可以比大小，对于一条完整的记录来说，比较记录的大小就是比较主键的大小。

  比方说我们插入的4行记录的主键值分别是：1、2、3、4，这也就意味着这4条记录是从小到大依次递增。 InnoDB规定的最小记录与最大记录这两条记录的构造十分简单，都是由5字节大小的记录头信息和8字节大小的一个固定的部分组成的。

![image-20220907143820231](D:/typora复制的图片/image-20220907143820231.png)

  这两条记录不是我们自己定义的记录，所以它们并不存放在页的User Records部分，他们被单独放在一个称为Infimum + Supremum的部分。

##### 第三部分：页目录（Page Directory）和 页头（Page Header)

###### 页目录（Page Directory）

  为什么需要页目录？

  在页中，记录是以**单向链表**的形式进行存储的。单向链表的特点就是插入、删除非常方便，但是**检索效率不高**，最差的情况下需要遍历链表上的所有节点才能完成检索。因此在页结构中专门设计了页目录这个模块，专门给记录做一个目录，通过二分查找法的方式进行检索，提升效率。

   需求：根据主键值查找页中的某条记录，如何实现快速查找呢？

```mysql
SELECT * FROM page_demo WHERE c1 = 3;
```

  **方式1：顺序查找**

  从Infimum记录（最小记录）开始，沿着链表一直往后找，总有一天会找到（或者找不到），在找的时候还能投机取巧，因为链表中各个记录的值是按照从小到大顺序排列的，所以当链表的某个节点代表的记录的主键值大于你想要查找的主键值时，你就可以停止查找了，因为该节点后边的节点的主键值依次递增。 

  如果一个页中存储了非常多的记录，这么查找性能很差。

  **方式2：使用页目录，二分法查找**

   1、将所有的记录分成几个组，这些记录包括最小记录和最大记录，但不包括标记为“已删除”的记录（已删除的记录不会被分组）。

   2、第 1 组，也就是最小记录所在的分组只有 1 个记录； 

​        最后一组，就是最大记录所在的分组，会有 1-8 条记录；  

​        其余的组记录数量在 4-8 条之间。

​        这样做的好处是，除了第 1 组（最小记录所在组）以外，其余组的记录数会尽量平分。

   3、在每个组中最后一条记录的头信息中会存储该组一共有多少条记录，作为 **n_owned** 字段。

   4、页目录用来存储每组最后一条记录的地址偏移量，这些地址偏移量会按照先后顺序存储起来，每组的地址偏移量也被称之为槽（slot），每个槽相当于指针指向了不同组的最后一个记录。

 举例1：

![image-20220907145416703](D:/typora复制的图片/image-20220907145416703.png)

举例2：

  现在的page_demo表中正常的记录共有6条，InnoDB会把它们分成两组，第一组中只有一个最小记录，第二组中是剩余的5条记录。如下图：

![image-20220907150129634](D:/typora复制的图片/image-20220907150129634.png)

  从这个图中我们需要注意这么几点：

*  现在页目录部分中有两个槽，也就意味着我们的记录被分成了两个组，槽1中的值是112，代表最大记录的地址偏移量（就是从页面的0字节开始数，数112个字节）；槽0中的值是99，代表最小记录的地址偏移量。
* 注意最小和最大记录的头信息中的n_owned属性最小记录的n_owned值为1，这就代表着以最小记录结尾的这个分组中只有1条记录，也就是最小记录本身。最大记录的n_owned值为5，这就代表着以最大记录结尾的这个分组中只有5条记录，包括最大记录本身还有我们自己插入的4条记录。

**页目录的个数是如何确定的？**

  为什么最小记录的n_owned值为1，而最大记录的n_owned值为5呢？ 

  InnoDB规定：对于最小记录所在的分组只能有1条记录，最大记录所在的分组拥有的记录条数只能在1~8条之间，剩下的分组中记录的条数范围只能在是 4~8 条之间。

  分组是按照下边的步骤进行的：

* 初始情况下一个数据页里只有最小记录和最大记录两条记录，它们分属于两个分组。
* 之后每插入一条记录，都会从页目录中找到主键值比本记录的主键值大并且差值最小的槽，然后把该槽对应的记录的n_owned值加1，表示本组内又添加了一条记录，直到该组中的记录数等于8个。
* 在一个组中的记录数等于8个后再插入一条记录时，会将组中的记录拆分成两个组，一个组中4条记录，另一个5条记录。这个过程会在页目录中新增一个槽来记录这个新增分组中最大的那条记录的偏移量。     

**页目录结构下如何快速查找记录？**

  现在向page_demo表中添加更多的数据。

  如下：

```mysql
INSERT INTO page_demo 
VALUES(5, 500, 'zhou'), 
(6, 600, 'chen'), 
(7, 700, 'deng'), 
(8, 800, 'yang'), 
(9, 900, 'wang'), 
(10, 1000, 'zhao'), 
(11, 1100, 'qian'), 
(12, 1200, 'feng'), 
(13, 1300, 'tang'), 
(14, 1400, 'ding'), 
(15, 1500, 'jing'), 
(16, 1600, 'quan');
```

  添加了12条记录，现在页里一共有18条记录了（包括最小和最大记录），这些记录被分成了5个组

  这里只保留了16条记录的记录头信息中的n_owned和next_record属性，省略了各个记录之间的箭头。

  现在看怎么从这个页目录中查找记录。因为各个槽代表的记录的主键值都是从小到大排序的，所以我们可以使用二分法来进行快速查找。

  5个槽的编号分别是：0、1、2、3、4，所以初始情况下最低的槽就是low=0，最高的槽就是high=4。

  比方说我们想找主键值为6的记录，过程是这样的： 

  1、计算中间槽的位置：(0+4)/2=2，所以查看槽2对应记录的主键值为8，又因为8 > 6，所以设置high=2，low保持不变。

  2、重新计算中间槽的位置：(0+2)/2=1，所以查看槽1对应的主键值为4，又因为4 < 6，所以设置low=1，high保持不变。

  3.、因为high - low的值为1，所以确定主键值为6的记录在槽2对应的组中。此刻我们需要找到槽2中主键值最小的那条记录，然后沿着单向链表遍历槽2中的记录。

  但是我们前边又说过，每个槽对应的记录都是该组中主键值最大的记录，这里槽2对应的记录是主键值为8的记录，怎么定位一个组中最小的记录呢？

  别忘了各个槽都是挨着的，我们可以很轻易的拿到槽1对应的记录（主键值为4），该条记录的下一条记录就是槽2中主键值最小的记录，该记录的主键值为5。所以我们可以从这条主键值为5的记录出发，遍历槽2中的各条记录，直到找到主键值为6的那条记录即可。由于一个组中包含的记录条数只能是1~8条，所以遍历一个组中的记录的代价是很小的。 

  **小结：在一个数据页中查找指定主键值的记录的过程分为两步：**

  1、通过二分法确定该记录所在的槽，并找到该槽所在分组中主键值最小的那条记录。

  2、通过记录的next_record属性遍历该槽所在的组中的各个记录。    

###### 页头（Page Header)

  为了能得到一个数据页中存储的记录的状态信息，比如本页中已经存储了多少条记录，第一条记录的地址是什么，页目录中存储了多少个槽等等，特意在页中定义了一个叫Page Header的部分，这个部分占用固定的56个字节，专门存储各种状态信息。   

| 名称              | 占用空间大小 | 描述                                                         |
| ----------------- | ------------ | ------------------------------------------------------------ |
| PAGE_N_DIR_SLOTS  | 2 字节       | 在页目录中的槽数量                                           |
| PAGE_HEAP_TOP     | 2 字节       | 还未使用的空间最小地址，也就是说改地址之后就是Free Space     |
| PAGE_N_HEAP       | 2 字节       | 本页中记录的数量（包括最大最小记录以及标记为删除的记录）     |
| PAGE_FREE         | 2 字节       | 第一个已经被标记为删除的记录的地址（各个已删除的记录通过next_record也会组成一个单链表，这个单链表中的记录可以被重复利用） |
| PAGE_GARBAGE      | 2 字节       | 已删除记录所占用的字节数                                     |
| PAGE_LAST_INSERT  | 2 字节       | 最后插入记录的位置                                           |
| PAGE_DIRECTION    | 2 字节       | 记录插入的方向                                               |
| PAGE_N_DIRECTION  | 2 字节       | 一个方向连续插入的记录数量                                   |
| PAGE_N_RECS       | 2 字节       | 该页中记录的数量（不包括最小和最大记录以及被标记为删除的记录） |
| PAGE_MAX_TRX_ID   | 8 字节       | 修改当前页的最大事务ID，该值仅在二级索引中定义               |
| PAGE_LEVEL        | 2 字节       | 当前页在B+树中所处的层级                                     |
| PAGE_INDEX_ID     | 8 字节       | 索引ID，表示当前页属于哪个索引                               |
| PAGE_BTR_SEG_LEAF | 10 字节      | B+树叶子段的头部信息，仅在B+树的Root页定义                   |

**PAGE_DIRECTION**

  假如新插入的一条记录的主键值比上一条记录的主键值大，我们说这条记录的插入方向是右边，反之则是左边。用来表示最后一条记录插入方向的状态就是PAGE_DIRECTION。

**PAGE_N_DIRECTION**

  假设连续几次插入新记录的方向都是一致的，InnoDB会把沿着同一个方向插入记录的条数记下来，这个条数就用PAGE_N_DIRECTION这个状态表示。当然，如果最后一条记录的插入方向改变了的话，这个状态的值会被清零重新统计。

##### 从数据页的角度看B+树如何查询

  一棵B+树按照节点类型可以分为两个部分：

* 叶子节点，B+树最底层的节点，节点高度为0，存储行记录。
* 非叶子节点，节点高度大于0，存储索引键和页面指针，并不存储行记录本身。

**B+树是如何进行记录检索的？**

  如果通过B+树的索引查询行记录，首先是从B+树的根开始，逐层检索，直到找到叶子节点，也就是找到对应的数据页为止，将数据页加载到内存中，页目录中的槽（slot）采用二分查找的方式先找到一个粗略的记录分组，然后再在分组中通过链表遍历的方式查找记录。

**普通索引和唯一索引在查询效率上有什么不同？**

  我们创建索引的时候可以是普通索引，也可以是唯一索引，那么这两个索引在查询效率上有什么不同？

  唯一索引就是在普通索引上增加了约束性，也就是关键字唯一，找到了关键字就停止检索。而普通索引，可能会存在用户记录中关键字相同的情况，根据页结构的原理，当我们读取一条记录的时候，不是单独将这条记录从磁盘中读出去，而是将这个记录所在的页加载到内存中进行读取。InnoDB存储引擎的页大小为16KB，在一个页中可能存储着上千个记录，因此在普通索引的字段上进行查找也就是在内存中多几次判断下一条记录的操作，对于CPU来说，这些操作所消耗的时间是可以忽略不计的。所以对一个索引字段进行检索，采用普通索引还是唯一索引在检查效率上基本上没有差别。

#### InnoDB行格式（或记录格式）

  我们平时的数据以行为单位来向表中插入数据，这些记录在磁盘上的存放方式也被称为`行格式`或者`记录格式`。InnoDB存储引擎设计了4种不同类型的`行格式`，分别是`Compact`、`Redundant`、`Dynamic`和`Compressed`行格式。

  查看MySQL8的默认行格式：

```mysql
# 5.7 和8.0 默认是 Dynamic
SELECT @@innodb_default_row_format;
```

  也可以使用如下语法查看具体表使用的行格式：

```mysql
SHOW TABLE STATUS like '表名'\G  
```

##### 指定行格式的语法

  在创建或修改表的语句中指定行格式：CREATE TABLE 表名 (列的信息) ROW_FORMAT=行格式名称ALTER TABLE 表名 ROW_FORMAT=行格式名称 

```mysql
CREATE TABLE record_test_table (
  col1 VARCHAR(8),
  col2 VARCHAR(8) NOT NULL,
  col3 CHAR(8),
  col4 VARCHAR(8)
) CHARSET=ascii ROW_FORMAT=COMPACT;
```

  修改表的行格式语法：

```mysql
ALTER TABLE 表名 ROW_FORMAT = 行格式;
```

  例如：

```mysql
ALTER TABLE test ROW_FORMAT = compact;
```

##### COMPACT 行格式

  在MySQL 5.1版本中，默认设置为Compact行格式。一条完整的记录其实可以被分为记录的额外信息和记录的真实数据两大部分。

  记录的额外信息包括：变长字段长度列表、NULL值列表、记录头信息。

  记录的真实数据包括：存储的数据和一些隐藏列。

###### 变长字段长度列表

  MySQL支持一些变长的数据类型，比如VARCHAR(M)、VARBINARY(M)、TEXT类型，BLOB类型，这些数据类型修饰列称为**变长字段**，变长字段中存储多少字节的数据不是固定的，所以我们在存储真实数据的时候需要顺便把这些数据占用的字节数也存起来。**在Compact行格式中，把所有变长字段的真实数据占用的字节长度都存放在记录的开头部位，从而形成一个变长字段长度列表**。 

  注意：这里面存储的变长长度和字段顺序是反过来的。比如两个varchar字段在表结构的顺序是a(10)，b(15)。那么在变长字段长度列表中存储的长度顺序就是15，10，是反过来的。 

  以record_test_table表中的第一条记录举例：因为record_test_table表的`col1、col2、col4列都是VARCHAR(8)`类型的，所以这三个列的值的长度都需要保存在记录开头处，注意record_test_table表中的各个列都使用的是ascii字符集（每个字符只需要1个字节来进行编码）。 

| 列名 | 存储内容   | 内容长度（十进制） | 内容长度（十六进制） |
| ---- | ---------- | ------------------ | -------------------- |
| col1 | ‘zhangsan’ | 8                  | 0x08                 |
| col2 | ‘lisi’     | 4                  | 0x04                 |
| col3 | ‘wangwu’   | 6                  | 0x06                 |

​    又因为这些长度值需要按照列的逆序存放，所以最后变长字段长度列表的字节串用十六进制表示的效果就是（各个字节之间实际上没有空格，用空格隔开只是方便理解）：

  06 04 08 

  把这个字节串组成的变长字段长度列表填入的效果就是：  

| 060408 | NULL值列表 | 记录头信息 | zhangsan | lisi | ...... | 列n的值 |
| ------ | ---------- | ---------- | -------- | ---- | ------ | :-----: |

###### NULL值列表

  Compact行格式会把可以为NULL的列统一管理起来，存在一个标记为NULL值列表中。如果表中没有允许存储 NULL 的列，则 NULL值列表也不存在了。

  为什么定义NULL值列表？

  之所以要存储NULL是因为数据都是需要对齐的，如果**没有标注出来NULL值的位置**，就有可能在查询数据的时候**出现混乱**。如果使**用一个特定的符号**放到相应的数据位表示空置的话，虽然能达到效果，但是这样很**浪费空间**，所以直接就在行数据得头部开辟出一块空间专门用来记录该行数据哪些是非空数据，哪些是空数据，格式如下： 

  1、二进制位的值为1时，代表该列的值为NULL。

  2、二进制位的值为0时，代表该列的值不为NULL。 

  例如：字段 a、b、c，其中a是主键，在某一行中存储的数依次是 a=1、b=null、c=2。那么Compact行格式中的NULL值列表中存储：01。第一个0表示c不为null，第二个1表示b是null。与变长字段长度列表一样，NULL列表存储是也是以倒序来存储的。这里之所以没有a是因为数据库会自动跳过主键，因为主键肯定是非NULL且唯一的，在NULL值列表的数据中就会自动跳过主键。使用NOT NULL约束的列，在NULL值列表的数据中也会自动跳过。

###### 记录头信息

```mysql
 CREATE TABLE page_demo(
   c1 INT,
   c2 INT, 
   c3 VARCHAR(10000),
   PRIMARY KEY (c1) 
 ) CHARSET=ascii ROW_FORMAT=Compact
```

  这个表中记录的行格式示意图：

![image-20220908085702597](D:/typora复制的图片/image-20220908085702597.png)

  这些记录头信息中各个属性如下：

| 名称         | 大小（单位 Bit） | 描述                                                         |
| ------------ | ---------------- | ------------------------------------------------------------ |
| 预留位1      | 1                | 没有使用                                                     |
| 预留位2      | 1                | 没有使用                                                     |
| delete_mask  | 1                | 标记该记录是否被删除                                         |
| min_rec_mask | 1                | B+树的每层非叶子节点中的最小记录都会添加该标记               |
| n_owned      | 4                | 每个组中最后一条记录的头信息中会存储该组一共有多少条记录     |
| heap_no      | 13               | 表示当前记录在记录堆的信息                                   |
| record_type  | 3                | 表示当前记录的类型，0代表普通记录，1代表B+树非叶子节点记录，2表示最小记录，3表示最大记录 |
| next_record  | 16               | 表示下一条记录的相对位置                                     |

  往表中插入数据：

```mysql
INSERT INTO page_demo 
VALUES
(1, 100, 'song'), 
(2, 200, 'tong'), 
(3, 300, 'zhan'), 
(4, 400, 'lisi')
```



**delete_mask**

  这个属性标记着当前记录是否被删除，占用1个二进制位。

* 值为0：代表记录并没有被删除
* 值为1：代表记录被删除掉了 

  被删除的记录为什么还在页中存储呢？

  你以为它删除了，可它还在真实的磁盘上。这些被删除的记录之所以不立即从磁盘上移除，是因为移除它们之后其他的记录在磁盘上需要重新排列，导致性能消耗。所以只是打一个删除标记而已，所有被删除掉的记录都会组成一个所谓的**垃圾链表**，在这个链表中的记录占用的空间称之为**可重用空间**，之后如果有新记录插入到表中的话，可能把这些被删除的记录占用的存储空间覆盖掉。

**min_rec_mask**

  B+树的每层非叶子节点中的最小记录都会添加该标记，min_rec_mask值为1。我们自己插入的四条记录的min_rec_mask值都是0，意味着它们都不是B+树的非叶子节点中的最小记录。

**record_type**

  这个属性表示当前记录的类型，一共有4种类型的记录：  

* 0：表示普通记录  
* 1：表示B+树非叶节点记录 
* 2：表示最小记录  
* 3：表示最大记录

  可以看出来，我们自己插入的记录就是普通记录，它们的record_type值都是0，而最小记录和最大记录的record_type值分别为2和3。至于record_type为1的情况，表示目录项。

**heap_no**

  这个属性表示当前记录在本页中的位置。 

  我们插入的4条记录在本页中的位置分别是：2、3、4、5。

  **怎么不见heap_no值为0和1的记录呢？**

  MySQL会自动给每个页里加了两个记录，由于这两个记录并不是我们自己插入的，所以有时候也称为**伪记录或者虚拟记录**。这两个伪记录一个代表最小记录，一个代表最大记录。最小记录和最大记录的heap_no值分别是0和1，也就是说它们的位置最靠前。  

**n_owned**

  页目录中每个组中最后一条记录的头信息中会存储该组一共有多少条记录，作为 n_owned 字段。详情见page directory。

**next_record**

  记录头信息里该属性非常重要，它表示从当前记录的真实数据到下一条记录的真实数据的**地址偏移量**。

  比如：第一条记录的next_record值为32，意味着从第一条记录的真实数据的地址处向后找32个字节便是下一条记录的真实数据。注意，下一条记录指得并不是按照我们插入顺序的下一条记录，而是按照主键值由小到大的顺序的下一条记录。而且规定Infimum记录（也就是最小记录）的下一条记录就是本页中主键值最小的用户记录，而本页中主键值最大的用户记录的下一条记录就是 Supremum记录（也就是最大记录）。

  **删除操作**：从表中删除掉一条记录，这个链表也是会跟着变化

```mysql
DELETE FROM page_demo WHERE c1 = 2;
```

  删除第2条记录前后主要发生了这些变化：

* 第2条记录并没有从存储空间中移除，而是把该条记录的delete_mask值设置为1。
* 第2条记录的next_record值变为了0，意味着该记录没有下一条记录了。
* 第1条记录的next_record指向了第3条记录。 
* 最大记录的n_owned值从 5 变成了 4 。 

  所以，不论我们怎么对页中的记录做增删改操作，InnoDB始终会维护一条记录的单链表，链表中的各个节点是按照主键值由小到大的顺序连接起来的。    

  **添加操作**：

  主键值为2的记录被我们删掉了，但是存储空间却没有回收，如果我们再次把这条记录插入到表中，会发生什么事呢？

```mysql
INSERT INTO page_demo VALUES(2, 200, 'tong');
```

 我们看一下记录的存储情况：直接复用了原来被删除记录的存储空间。 

  说明：当数据页中存在多条被删除掉的记录时，这些记录的next_record属性将会把这些被删除掉的记录组成一个垃圾链表，以备之后重用这部分存储空间。 

###### 记录真实数据

  记录的真实数据除了我们自己定义的列的数据以外，还会有三个隐藏列：

| 列名           | 是否必须 | 占用空间 | 描述                   |
| -------------- | -------- | -------- | ---------------------- |
| row_id         | 否       | 6字节    | 行ID，唯一标识一条记录 |
| transaction_id | 是       | 6字节    | 事务ID                 |
| roll_pointer   | 是       | 7字节    | 回滚指针               |

  实际上这几个列的真正名称其实是：DB_ROW_ID、DB_TRX_ID、DB_ROLL_PTR。

* 一个表没有手动定义主键，则会选取一个Unique键作为主键，如果连Unique键都没有定义的话，则会为表默认添加一个名为row_id的隐藏列作为主键。所以row_id是在没有自定义主键以及Unique键的情况下才会存在的。
* 事务ID和回滚指针在后面的章节中讲解。

  举例：分析Compact行记录的内部结构：

```mysql
CREATE TABLE mytest(
  col1 VARCHAR(10),
  col2 VARCHAR(10),      
  col3 CHAR(10),
  col4 VARCHAR(10)
)ENGINE=INNODB CHARSET=LATIN1 ROW_FORMAT=COMPACT; 
```

  插入数据：

```mysql
INSERT INTO mytest
VALUES('a','bb','bb','ccc'); 
INSERT INTO mytest
VALUES('d','ee','ee','fff'); 
INSERT INTO mytest
VALUES('d',NULL,NULL,'fff');
```

  在Windows操作系统下，可以选择通过程序UltraEdit打开表空间文件mytest.ibd这个二进制文件，使用十六进制打开。

```mysql
 03 02 01           /*变长字段长度列表，逆序*/
 00               /*NULL标志位，第一行没有NULL值*/
 00 00 10 00 2c      /*Record Header，固定5字节长度*/
 00 00 00 2b 68 00    /*RowID InnoDB自动创建，6字节*/
 00 00 00 00 06 05    /*TransactionID*/
 80 00 00 00 32 01 10  /*Roll Pointer*/
 61                /*列1数据'a'*/
 62 62             /*列2数据'bb'*/
 62 62 20 20 20 20 20 20 20 20/*列3数据'bb'*/
 63 63 63           /*列4数据'ccc'*/
```

  注意1：InnoDB每行有隐藏列TransactionID和Roll Pointer。

  注意2：固定长度CHAR字段在未能完全占用其长度空间时，会用0x20来进行填充。 

  接着再来分析下Record Header的最后两个字节，这两个字节代表next_recorder，0x2c代表下一个记录的偏移量，即当前记录的位置加上偏移量0x2c就是下条记录的起始位置， 第二行将不做整理，除了RowID不同外，它和第一行大同小异，现在来分析有NULL值的第三行。

```mysql
03 01                               /*变长字段长度列表，逆序*/
06                                   /*NULL标志位，第三行有NULL值*/
00 00 20 ff 98                  /*Record Header*/
00 00 00 2b 68 02           /*RowID*/
00 00 00 00 06 07           /*TransactionID*/
80 00 00 00 32 01 10       /*Roll Pointer*/
64                                   /*列1数据'd'*/
66 66 66                         /*列4数据'fff'*/
```

  第三行有NULL值，因此NULL标志位不再是00而是06，转换成二进制为00000110，为1的值代表第2列和第3列的数据为NULL。在其后存储列数据的部分，用户会发现没有存储NULL列，而只存储了第1列和第4列非NULL的值。因此这个例子很好地说明了：不管是CHAR类型还是VARCHAR类型，在compact格式下NULL值都不占用任何存储空间。  

##### Dynamic和Compressed行格式

###### 行溢出

  **InnoDB存储引擎可以将一条记录中的某些数据存储在真正的数据页面之外**。 

  很多DBA喜欢MySQL数据库提供的VARCHAR(M)类型，认为可以存放65535字节。这是真的吗？如果我们使用 ascii字符集的话，一个字符就代表一个字节，我们看看VARCHAR(65535)是否可用。

  ```mysql
  CREATE TABLE varchar_size_demo( 
    c VARCHAR(65535) 
  ) CHARSET=ascii ROW_FORMAT=Compact;
  ```

  结果如下：

  ERROR 1118 (42000): Row size too large. The maximum row size for the used table type, not counting BLOBs, is 65535. This includes storage overhead, check the manual. You have to change some columns to TEXT or BLOBs 

  报错信息表达的意思是：

  MySQL对一条记录占用的最大存储空间是有限制的，除BLOB或者TEXT类型的列之外， 其他所有的列（不包括隐藏列和记录头信息）占用的字节长度加起来不能超过65535个字节。

  这个65535个字节除了列本身的数据之外，还包括一些其他的数据，以Compact行格式为例，比如说我们为了存储一个VARCHAR(M)类型的列，除了真实数据占有空间以外，还需要记录的额外信息。 

  如果该VARCHAR类型的列没有NOT NULL属性，那最多只能存储65532个字节的数据，因为变长字段的长度占用 2个字节，NULL值标识需要占用1个字节。

```mysql
CREATE TABLE varchar_size_demo(
  c VARCHAR(65532)
) CHARSET=ascii ROW_FORMAT=Compact;
```

  如果有not null属性，那么就不需要NULL值标识，也就可以多存储一个字节，即65533个字节

```mysql
CREATE TABLE varchar_size_demo(
  c VARCHAR(65533) not null
) CHARSET=ascii ROW_FORMAT=Compact;
```

  通过上面的案例，我们可以知道一个页的大小一般是16KB，也就是16384字节，而一个VARCHAR(M)类型的列就最多可以存储65533个字节，这样就可能出现一个页存放不了一条记录，这种现象称为行溢出。

  在Compact和Reduntant行格式中，对于占用存储空间非常大的列，在记录的真实数据处只会存储该列的一部分数据，把剩余的数据分散存储在几个其他的页中进行分页存储，然后记录的真实数据处用20个字节存储指向这些页的地址（当然这20个字节中还包括这些分散在其他页面中的数据的占用的字节数），从而可以找到剩余数据所在的页。这称为页的扩展。

###### Dynamic和Compressed行格式

  在MySQL 8.0中，默认行格式就是Dynamic，Dynamic、Compressed行格式和Compact行格式挺像，只不过在处理行溢出数据时有分歧：

* Compressed和Dynamic两种记录格式对于存放在BLOB中的数据采用了完全的行溢出的方式。在数据页中只存放20个字节的指针（溢出页的地址），实际的数据都存放在Off Page（溢出页）中。
* Compact和Redundant两种格式会在记录的真实数据处存储一部分数据（存放768个前缀字节）。 

  Compressed行记录格式的另一个功能就是，存储在其中的行数据会以zlib的算法进行压缩，因此对于BLOB、TEXT、VARCHAR这类大长度类型的数据能够进行非常有效的存储。

##### Redundan行格式

  Redundant是MySQL 5.0版本之前InnoDB的行记录存储方式，MySQL 5.0支持Redundant是为了兼容之前版本的页格式。 

  现在我们把表record_test_table的行格式修改为Redundant：

```mysql
ALTER TABLE record_test_table ROW_FORMAT=Redundant;
```

  不同于Compact行记录格式，Redundant行格式的首部是一个字段长度偏移列表，同样是按照列的顺序逆序放置的。 下边我们从各个方面看一下Redundant行格式有什么不同的地方。   

###### 字段长度偏移量

  注意Compact行格式的开头是变长字段长度列表，而Redundant行格式的开头是字段长度偏移列表，与变长字段长度列表有两处不同： 

* 少了“变长”两个字：Redundant行格式会把该条记录中所有列（包括隐藏列）的长度信息都按照逆序存储到字段长度偏移列表。
* 多了“偏移”两个字：这意味着计算列值长度的方式不像Compact行格式那么直观，它是采用两个相邻数值的差值来计算各个列值的长度。 

  举例：比如第一条记录的字段长度偏移列表就是：2B 25 1F 1B 13 0C 06 

  因为它是逆序排放的，所以按照列的顺序排列就是：06 0C 13 1B 1F 25 2B

  按照两个相邻数值的差值来计算各个列值的长度的意思就是： 

* 第一列(row_id)的长度就是 0x06个字节，也就是6个字节。
* 第二列(transaction_id)的长度就是 (0x0C - 0x06)个字节，也就是6个字节。
* 第三列(roll_pointer)的长度就是 (0x13 - 0x0C)个字节，也就是7个字节。
* 第四列(col1)的长度就是 (0x1B - 0x13)个字节，也就是8个字节。
* 第五列(col2)的长度就是 (0x1F - 0x1B)个字节，也就是4个字节。
* 第六列(col3)的长度就是 (0x25 - 0x1F)个字节，也就是6个字节。
* 第七列(col4)的长度就是 (0x2B - 0x25)个字节，也就是6个字节。 

###### 记录头信息

  不同于Compact行格式，Redundant行格式中的记录头信息固定占用6个字节（48位），每位的含义见下表。

| 名称            | 大小（Bit） | 描述                                                         |
| --------------- | ----------- | ------------------------------------------------------------ |
| （）            | 1           | 未使用                                                       |
| （）            | 1           | 未使用                                                       |
| delete_mask     | 1           | 改行是否被删除                                               |
| min_rec_mask    | 1           | B+树的每层非叶子节点中的最小记录都会添加该标记               |
| n_owned         | 4           | 该记录拥有的记录数                                           |
| heap_no         | 13          | 表示当前记录在记录堆的信息                                   |
| n_fields        | 10          | 记录中列的数量                                               |
| 1byte_offs_flag | 1           | 记录字段长度偏移列表中每个列对应的偏移量使用一个字节还是2个字节表示 |
| next_record     | 16          | 页中下一条记录的绝对位置                                     |

  与Compact行格式的记录头信息对比来看，有两处不同：

* Redundant行格式多了n_field和1byte_offs_flag这两个属性。
* Redundant行格式没有record_type这个属性。 

  其中，n_fields：代表一行中列的数量，占用10位，这也很好地解释了为什么MySQL一个行支持最多的列为1023。另一个值为1byte_offs_flags，该值定义了偏移列表占用1个字节还是2个字节。当它的值为1时，表明使用1个字节存储。当它的值为0时，表明使用2个字节存储。

* 1byte_offs_flag的值是怎么选择的？

  我们前边说过每个列对应的偏移量可以占用1个字节或者2个字节来存储，那到底什么时候用1个字节，什么时候用2个字节呢？其实是根据该条Redundant行格式记录的真实数据占用的总大小来判断的：

  * 当记录的真实数据占用的字节数值不大于127（十六进制0x7F，二进制01111111）时，每个列对应的偏移量占用1个字节。
  * 当记录的真实数据占用的字节数大于127，但不大于32767（十六进制0x7FFF，二进制0111111111111111）时，每个列对应的偏移量占用2个字节。 

* 有没有记录的真实数据大于32767的情况呢？有，不过此时的记录已经存放到了溢出页中，在本页中只保留前768个字节和20个字节的溢出页面地址。因为字段长度偏移列表处只需要记录每个列在本页面中的偏移就好了，所以每个列使用2个字节来存储偏移量就够了。

  大家可以看出来，Redundant行格式还是比较简单粗暴的，直接使用整个记录的真实数据长度来决定使用1个字节还是2个字节存储列对应的偏移量。只要整条记录的真实数据占用的存储空间大小大于127，即使第一个列的值占用存储空间小于127，那对不起，也需要使用2个字节来表示该列对应的偏移量。简单粗暴，就是这么简单粗暴（所以这种行格式有些过时了）。为了在解析记录时知道每个列的偏移量是使用1个字节还是2个字节表示的，Redundant行格式特意在`记录头信息`里放置了一个称之为1byte_offs_flag的属性。

* Redundant行格式中NULL值的处理

  因为Redundant行格式并没有NULL值列表，所以Redundant行格式在字段长度偏移列表中的各个列对应的偏移量处做了一些特殊处理 —— 将列对应的偏移量值的第一个比特位作为是否为NULL的依据，该比特位也可以被称之为NULL比特位。也就是说在解析一条记录的某个列时，首先看一下该列对应的偏移量的NULL比特位是不是为1。如果为1，那么该列的值就是NULL，否则不是NULL。

  这也就解释了上边介绍为什么只要记录的真实数据大于127（十六进制0x7F，二进制01111111）时，就采用2个字节来表示一个列对应的偏移量，主要是第一个比特位是所谓的NULL比特位，用来标记该列的值是否为NULL。

  但是还有一点要注意，对于值为NULL的列来说，该列的类型是否为定长类型决定了NULL值的实际存储方式，我们接下来分析一下record_test_table表的第二条记录，它对应的字段长度偏移列表如下：  

     A4 A4 1A 17 13 0C 06

  按照列的顺序排放就是：

    06 0C 13 17 1A A4 A4

  我们分情况看一下：

  * 如果存储NULL值的字段是定长类型的，比方说`CHAR(M)`数据类型的，则NULL值也将占用记录的真实数据部分，并把该字段对应的数据使用0x00字节填充。

* 第二条记录的c3列的值是NULL，而c3列的类型是`CHAR(10)`，占用记录的真实数据部分10字节，所以我们看到在Redundant行格式中使用0x00000000000000000000来表示NULL值。

  另外，c3列对应的偏移量为0xA4，它对应的二进制实际是：10100100，可以看到最高位为1，意味着该列的值是NULL。将最高位去掉后的值变成了0100100，对应的十进制值为36，而c2列对应的偏移量为0x1A，也就是十进制的26。36 - 26 = 10，也就是说最终c3列占用的存储空间为10个字节。

  * 如果该存储NULL值的字段是变长数据类型的，则不在记录的真实数据处占用任何存储空间。

  比如record_test_table表的c4列是VARCHAR(10)类型的，VARCHAR(10)是一个变长数据类型，c4列对应的偏移量为0xA4，与c3列对应的偏移量相同，这也就意味着它的值也为NULL，将0xA4的最高位去掉后对应的十进制值也是36，36 - 36 = 0，也就意味着c4列本身不占用任何记录的实际数据处的空间。

  除了以上的几点之外，Redundant行格式和Compact行格式还是大致相同的。 

#### 区、段与碎片区

##### 为什么要有区？

  B+树的每一层中的页都会形成一个双向链表，如果是以页为单位来分配存储空间的话，双向链表相邻的两个页之间的物理位置可能离得非常远。我们介绍B+树索引的适用场景的时候特别提到范围查询只需要定位到最左边记录和最右边记录，然后沿着双向链表一直扫描就可以了，而如果链表中相邻的两个页物理位置离得非常远，就是所谓的随机IO。再一次强调，磁盘的速度和内存的速度差了好几个数量级，随机IO是非常慢的，所以我们应该尽量让链表中相邻的页的物理位置也相邻，这样进行范围查询的时候才可以使用所谓的顺序IO。

  引入区的概念，一个区就是在物理位置上连续的64个页。因为InnoDB中的页大小默认是16KB，所以一个区的大小是64*16KB = 1M。在表中数据量大的时候，为某个索引分配空间的时候就不再按照页为单位分配了，而是按照区为单位分配，甚至在表中的数据特别多的时候，可以一次性分配到多个连续的区。虽然可能造成一点点空间的浪费（数据不足以填满整个区），但是从性能的角度看，可以消除很多随机IO，功大于过。

##### 为什么要有段？

  对于范围查询，其实是对B+树叶子节点中的记录进行顺序扫描，而如果不区分叶子节点和非叶子节点，通通把节点代表的页面放到申请到的区中的话，进行范围扫描的效果就大打折扣了。所以InnoDB对B+树的叶子节点和非叶子节点进行了区别对待，也就是说叶子节点有自己独有的区，非叶子节点也有自己独有的区。存放叶子节点的区的集合就算是一个段（segment），存放非叶子节点的区的集合也算是一个段。也就是说一个索引会生成2个段，一个叶子节点段，一个非叶子节点段。

   除了索引的叶子节点段和非叶子节点段之外，InnoDB中还有为存储一些特殊的数据而定义的段，比如回滚段。所以，常见的段有数据段、索引段、回滚段。数据段即B+树的叶子节点，索引段即B+树的非叶子节点。

  在InnoDB存储引擎中，对段的管理都是由引擎自身所完成，DBA不能也没有必要对其进行控制。这从一定程度上简化了DBA对于段的管理。

  段其实不对应表空间中某一个连续的物理区域，而是一个逻辑上的概念，由若干个零散的页面以及一些完整的区组成。

##### 为什么要有碎片区？

  默认情况下，一个使用InnoDB存储引擎的表只有一个聚族索引，一个索引会生成2个段，而段是以区为单位申请存储空间的，一个区默认占用1M（64*16Kb=1024Kb）存储空间，所以**默认情况下一个只存了几条记录的小表也需要2M的存储空间么**？以后每次添加一个索引都要多申请2M的存储空间么？这对于存储记录比较少的表简直是天大的浪费。这个问题的症结在于到现在为止我们介绍的区都是非常纯粹的，也就是一个区被整个分配给某一个段，或者说区中的所有页面都是为了存储同一个段的数据而存在的，即使段的数据填不满区中所有的页面，那余下的页面也不能那作他用。

  为了考虑以完整的区为单位分配给某个段对于`数据量较小`的表太浪费存储空间的这种情况，InnoDB提出了一个碎片（fragment）区的概念。在一个碎片区中，并不是所有的页都是为了存储同一个段的数据而存在的，而是碎片区中的页可以用于不同的目的，比如有些页用于段A，有些页用于段B，有些页甚至哪个段都不属于。`碎片区直属于表空间`，并不属于任何一个段。

  所以此后为某个段分配存储空间的策略是这样的
：

* 在刚开始向表中插入数据的时候，段是从某个碎片区以单个页面为单位来分配存储空间的
  。
* 当某个段已经占用了32个碎片区页面之后，就会申请以完整的区为单位来分配存储空间。

  所以现在段不能仅定义为是某些区的集合，更精确的应该是**某些零散的页面**以及**一些完整的区**的集合。

##### 区的分类

  区大体上可以分为4种类型：

- 空闲的区（FREE）：现在还没有用到这个区的任何页面。
- 有剩余空间的碎片区（FREE_FRAG）：表示碎片区中还有可用的页面。
- 没有剩余空间的碎片区（FULL_FRAG）：表示碎片区中的所有页面都被表使用，没有空闲页面。
- 附属于某个段的区（FSEG）：每一个索引都可以分为叶子节点段和非叶子节点段。

  处于FREE、FREE_FRAG以及FULL_FRAG这三种状态的区都是独立的，直属于表空间。而处于FSEG状态的区是附属于某个段的。

> > 如果把表空间比作一个集团军，段就相当于师，区相当于团。一般的团都是隶属于某个师的，就像是处于DSEG的区全部隶属于某个段，而处于FREE、FREE_FRAG以及FULL_FRAG这三种状态的区却直接隶属于表空间，就像独立团直接听命于军部一样

#### 表空间

  表空间可以看做是InnoDB存储引擎逻辑结构的最高层，所有的数据都存放在表空间中。

  表空间是一个`逻辑容器`，表空间存储的对象是段，在一个表空间中可以有一个或多个段，但是一个段只能属于一个表空间。表空间数据库由一个或多个表空间组成，表空间从管理上可以划分为`系统表空间`（System
tablespace）、`独立表空间`（File-per-tabletablespace）、`撤销表空间`（UndoTablespace）和`临时表空间`
（TemporaryTablespace）等。

##### 独立表空间

  独立表空间，即每张表有一个独立的表空间，也就是数据和索引信息都会保存在自己的表空间中。独立的表空间
（即：单表）可以在不同的数据库之间进行`迁移`。

  空间可以回收（`DROP TABLE`操作可自动回收表空间；其他情况，表空间不能自己回收）。如果对于统计分析或是日志表，删除大量数据后可以通过：`alter table TableName engine=innodb；`回收不用的空间。对于使用独立表空间的表，不管怎么删除，表空间的碎片不会太严重的影响性能，而且还有机会处理。

  **独立表空间结构**

  独立表空间由段、区、页组成。

  **真实表空间对应的文件大小**

  我们到数据目录里看，会发现一个新建的表对应的.ibd文件只占用了96k，才6个页面大小（MySQL5.7中），这是因为一开始表空间占用的空间很小，因为表里边都没有数据。不过别忘了这些.ibd文件是自扩展的，随着表中数据的增多，表空间对应的文件也逐渐增大

> > MySQL8.0中，相当于7个页，是因为MySQL8.0将.frm文件添加到了.ibd文件中

  **查看 InnoDB 的表空间类型：**

```mysql
show variables like 'innodb_file_per_table'
```

  你可以看到nodb_file_per_table=ON，这就意味着每张表都会单独保存为一个.ibd文件。

##### 系统表空间

  系统表空间的结构和独立表空间基本类似，只不过由于整个MySQL进程只有一个系统表空间，在系统表空间中会额外记录一些有关整个系统信息的页面，这部分是独立表空间没用的

  **InnoDB数据字典**

  每当我们向一个表中插入一条记录的时候，`MySQL校验过程`如下：

  先要校验一下插入语句对应的表存不存在，插入的列和表中的列是否符合，如果语法没有问题的话，还需要知道该表的聚族索引和所有二级索引对应的根页面是哪个表空间的哪个页面，然后把记录插入对应索引的B+树中。所以说，MySQL除了保存着我们插入的用户数据之外，还需要保存许多额外的信息，比方说：：

* 某个表属于哪个表空间，表里边有多少列
* 表对应的每一个列的类型是什么
* 该表有多少索引，每个索引对应哪几个字段，该索引对应的根页面在哪个表空间的哪个页面
* 该表有哪些外键，外键对应哪个表的哪些列
* 某个表空间对应文件系统上文件路径是什么

  上述这些数据并不是我们使用INSERT语句插入的用户数据，实际上是为了更好的管理我们这些用户数据而不得已引入的一些额外数据，这些数据也称为元数据。InnoDB存储引擎特意定义了一些列的内部系统表（Internal System Table）来记录这些元数据：

| 表名             | 描述                                                       |
| ---------------- | ---------------------------------------------------------- |
| **SYS_TABLES**   | 整个InnoDB存储引擎中所有的表的信息                         |
| **SYS_COLUMNS**  | 整个InnoDB存储引擎中所有的列的信息                         |
| **SYS_INDEXES**  | 整个InnoDB存储引擎中所有的索引的信息                       |
| **SYS_FIELDS**   | 整个InnoDB存储引擎中所有的索引对应的列的信息               |
| SYS_FOREIGN      | 整个InnoDB存储引擎中所有的外键的信息                       |
| SYS_FOREIGN_COLS | 整个InnoDB存储引擎中所有的外键对应列的信息                 |
| SYS_TABLESPACES  | 整个InnoDB存储引擎中所有的表空间信息                       |
| SYS_DATAFILES    | 整个InnoDB存储引擎中所有的表空间对应文件系统的文件路径信息 |
| SYS_VIRTUAL      | 整个InnoDB存储引擎中所有的虚拟生成列的信息                 |

  这些系统表也被称为**数据字典**，它们都是以B+树的形式保存在系统表空间的某些页面中，其中SYS_TABLES、
SYS_COLUMNS、SYS_INDEXES、SYS_FIELDS这四个表尤其重要，称之为基本系统表（basic system tables）
我们先看看这4个表的结构

**SYS_TABLES表结构**

| 列名       | 描述                                                 |
| ---------- | ---------------------------------------------------- |
| NAME       | 表的名称。主键                                       |
| ID         | InnoDB存储引擎中每个表都有一个唯一的ID。（二级索引） |
| N_COLS     | 该表拥有列的个数                                     |
| TYPE       | 表的类型，记录了一些文件格式、行格式、压缩等信息     |
| MIX_ID     | 已过时，忽略                                         |
| MIX_LEN    | 表的一些额外的属性                                   |
| CLUSTER_ID | 未使用，忽略                                         |
| SPACE      | 该表所属表空间的ID                                   |

**SYS_COLUMNS表结构**

| 列名     | 描述                                                         |
| -------- | ------------------------------------------------------------ |
| TABLE_ID | 该列所属表对应的ID。（与POS一起构成联合主键）                |
| POS      | 该列在表中是第几列                                           |
| NAME     | 该列的名称                                                   |
| MTYPE    | main data type，主数据类型，就是那堆INT、CHAR、VARCHAR、FLOAT、DOUBLE之类的东东 |
| PRTYPE   | precise type.精确数据类型，就是修饰主数据类型的那堆东东，比如是否允许NULL值，是否允许负数啥的 |
| LEN      | 该列最多占用存储空间的字节数                                 |
| PREC     | 该列的精度，不过这列貌似都没有使用，默认值都是0              |

**SYS_INDEXES表结构**

| 列名            | 描述                                                         |
| --------------- | ------------------------------------------------------------ |
| TABLE_ID        | 该索引所属表对应的ID。（与ID一起构成联合主键）               |
| ID              | InnoDB存储引擎中每个索引都有一个唯一的ID                     |
| NAME            | 该索引的名称                                                 |
| N_FIELDS        | 该索引包含列的个数                                           |
| TYPE            | 该索引的类型，比如聚族索引、唯一索引、更改缓冲区的索引、全文索引、普通的二<br/>级索引等等各种类型 |
| SPACE           | 该索引根页面所在的表空间ID                                   |
| PAGE_NO         | 该索引根页面所在的页面号                                     |
| MERGE_THRESHOLD | 如果页面中的记录被删除到某个比例，就把该页面和相邻页面合并，这个值就是这个这个比例 |

**SYS_FIELDS表结构**

| 列名     | 描述                                              |
| -------- | ------------------------------------------------- |
| INDEX_ID | 该索引列所属的索引的ID。（与POS一起构成联合主键） |
| POS      | 该索引列在某个索引中是第几列                      |
| COL_NAME | 该索引列的名称                                    |

  **注意**：用户是`不能直接访问`InnoDB的这些内部系统表，除非你直接去解析系统表空间对应文件系统上的文件。不过考虑到查看这些表的内容可能有助于大家分析问题，所以在系统数据库information-schema中提供了一些
以`innodb-sys`开头的表；

```mysql
use information_schema;
```

  在`information_schema`数据库中的这些以`INNODB_SYS`开头的表并不是真正的内部系统表（内部系统表就是我们上边以SYS开头的那些表），而是在存储引擎启动时读取这些以`SYS`开头的系统表，然后填充到这些以
`INNODB_SYS`开头的表中。以`INNODB_SYS`开头的表和以`SYS`开头的表中的字段并不完全一样，但供大家参考已经足矣。

##### 附录：数据页加载的三种方式

  InnoDB从磁盘中读取数据的`最小单位`是数据页。而你想得到的id=xxx的数据，就是这个数据页众多行中的一行。对于MySQL存放的数据，逻辑概念上我们称之为表，在磁盘等物理层面而言是按`数据页`形式进行存放的，当其加载到MySQL中我们称之为`缓存页`。

  如果缓冲池中没有该页数据，那么缓冲池有以下三种读取数据的方式，每种方式的读取效率都是不同的：

  **1. 内存读取**

  如果该数据存在于内存中，基本上执行时间在1ms左右，效率还是很高的。

  **2. 随机读取**

  如果数据没有在内存中，就需要在磁盘上对该页进行查找，整体时间预估在`10ms`左右，这10ms中有6ms是磁盘的实际繁忙时间（包括了`寻道和半圈旋转时间`），有3ms是对可能发生的排队时间的估计值，另外还有1ms的传输时间，将页从磁盘服务器缓冲区传输到数据库缓冲区中。这10ms看起来很快，但实际上对于数据库来说消耗的时间已经非常长了，因为这还只是一个页的读取时间

  **3. 顺序读取**

  顺序读取其实是一种批量读取的方式，因为我们请求的`数据在磁盘上往往都是相邻存储的`，顺序读取可以帮我们批量读取页面，这样的话，一次性加载到缓冲池中就不需要再对其他页面单独进行磁盘I/O操作了。如果一个磁盘的吞吐量是40MB/S，那么对于一个16KB大小的页来说，一次可以顺序读取2560（40MB/16KB）个页，相当于一个页的读取时间为0.4ms。采用批量读取的方式，即使是从磁盘上进行读取，效率也比从内存中只单独读取一个页的效率要高。



### 索引的创建与设计原则

#### 索引的声明与使用

##### 索引的分类

  MySQL的索引包括普通索引、唯一性索引、全文索引、单列索引、多列索引和空间索引等。 

* 从 `功能逻辑 `上说，索引主要有 4 种，分别是普通索引、唯一索引、主键索引、全文索引。 
* 按照 `物理实现方式` ，索引可以分为 2 种：聚簇索引和非聚簇索引。 
* 按照 `作用字段个数` 进行划分，分成单列索引和联合索引。

**普通索引**

  在创建普通索引时，不附加任何限制条件，只是用于提高查询效率。这类索引可以创建在`任何数据类型`中，其值是否唯一和非空，要由字段本身的完整性约束条件决定。建立索引以后，可以通过索引进行查询。例如，在表student的字段name上建立一个普通索引，查询记录时就可以根据该索引进行查询。

**唯一性索引**

  使用`UNIQUE参数`可以设置索引为唯一性索引，在创建唯一性索引时，限制该索引的值必须是唯一的，但允许有空值。在一张数据表里`可以有多个`唯一索引。

  例如，在表student的字段emai1中创建唯一性索引，那么字段emai的值就必须是唯一的。通过唯一性索引，
可以更快速地确定某条记录

**主键索引**

  主键索引就是一种`特殊的唯一性索引`，在唯一索引的基础上增加了不为空的约束，也就是`NOT NULL+UNIQUE`一张表里`最多只有一个`主键索引。

  why？这是由主键索引的物理实现方式决定的，因为数据存储在文件中只能按照一种顺序进行存储

**单列索引**

  在表中的单个字段上创建索引。单列索引只根据该字段进行索引。单列索引可以是普通索引，也可以是唯一性索
引，还可以是全文索引。只要保证该索引只对应一个字段即可。一个表可以`有多个`单列索引。

**多列（组合、联合）索引**

  多列索引是在表的多`个字段组合`上创建一个索引。该索引指向创建时对应的多个字段，可以通过这几个字段进行查询，但是只有查询条件中使用了这些字段中的第一个字段时才会被使用。例如，在表中的字段id、name和
gender上建立一个多列索引idx_id_name-gender，只有在查询条件中使用了字段id时该索引才会被使用。使用
组合索引时遵循`最左前缓集合`。

**全文索引**

   全文索引（也称全文检索）是目前`搜索引擎`使用的一种关键技术。它能够利用【`分词技术`】等多种算法智能分析出文本文字中关键词的频率和重要性，然后按照一定的算法法规则智能地筛选出我们想要的搜索结果。`全文索引非常适合大型数据集`，对于小的数据集，它的用处比较小。

   使用参数FULLTEXT可以设置索引为全文索引。在定义索引的列上支持值的全文查找，允许在这些索引列中插入重复值和空值。全文索引只能创建在`CHAR`、`VARCHAR`或`TEXT`类型及其系列类型的字段上，**查询数据量较大的字符串类型的字段时，使用全文索引可以提高查询速度**。例如，表student的字段information是TEXT类型该字段包含了很多文字信息。在字段information上建立全文索引后，可以提高查询字段information的速度。

  全文索引典型的有两种类型：自然语言的全文索引和布尔全文索引。

* 自然语言搜索引擎将计算每一个文档对象和查询的相关度。这里，相关度是基于匹配的关键词的个数，以及关键词在文档中出现的次数。**在整个索引中出现次数越少的词语，匹配时的相关度就越高**。相反，非常常见的单词将不会被搜索，如果一个词语的在超过50%的记录中都出现了，那么自然语言的搜索将不会搜索这类词语。

  MySQL数据库从3.23.23版开始支持全文索引，但MySQL5.6.4以前`只有Myisam支持`，5.6.4版本以后innodb才支持，但是官方版本不支持`中文分词`，需要第三方分词插件。在5.7.6版本，MySQL内置了`ngram全文解析器`，用来支持亚洲语种的分词。测试或使用全文索引时，要先看一下自己的MySQL版本、存储引擎和数据类型是否支持全
  文索引。

  随着大数据时代的到来，关系型数据库应对全文索引的需求已力不从心，逐渐被solr、ElasticSearch等专门的搜索引擎所替代。

**补充：空间索引**

  使用`参数SPATIAL`可以设置索引为`空间索引`。空间索引只能建立在空间数据类型上，这样可以提高系统获取空间数据的效率。MySQL中的空间数据类型包括`GEOMETRY`、`POINT`、`LINESTRING`和`POLYGON`等。目前只有MyISAM
存储引擎支持空间检索，而且索引的字段不能为空值。对于初学者来说，这类索引很少会用到。

**小结：不同的存储引擎支持的索引类型也不一样** 

  **InnoDB** ：支持 B-tree、Full-text 等索引，不支持 Hash 索引；

  MyISAM ： 支持 B-tree、Full-text 等索引，不支持 Hash 索引；

  **Memory** ：支持 B-tree、Hash 等 索引，不支持 Full-text 索引； 

  **NDB** ：支持 Hash 索引，不支持 B-tree、Full-text 等索引； 

  Archive ：不支 持 B-tree、Hash、Full-text 等索引；

##### 创建索引

  MySQL支持多种方法在单个或多个列上创建索引：在创建表的定义语句`CREATE TABLE`中指定索引列，使用
`ALTER TABLE`语句在存在的表上创建索引，或者使用`CREATE INDEX`语句在已存在的表上添加素引。

###### 创建表时创建索引

  使用`CREATE TABLE`创建表时，除了可以定义列的数据类型外，还可以定义主键约束、外键约束或者唯一性约束而不论创建哪种约束，在定义约束的同时相当于在指定列上创建了一个索引。

```mysql
CREATE TABLE dept(
  dept_id INT PRIMARY KEY AUTO_INCREMENT,
  dept_name VARCHAR(20)
);

CREATE TABLE emp(
  emp_id INT PRIMARY KEY AUTO_INCREMENT,
  emp_name VARCHAR(20) UNIQUE,
  dept_id INT,
  CONSTRAINT emp_dept_id_fk FOREIGN KEY(dept_id) REFERENCES dept(dept_id)
);
```

  但是，如果显式创建表时创建索引的话，基本语法格式如下：

```mysql
CREATE TABLE table_name [col_name data_type]
[UNIQUE | FULLTEXT | SPATIAL] [INDEX | KEY] [index_name] (col_name [length]) [ASC | DESC]
```

* UNIQUE 、 FULLTEXT 和 SPATIAL 为可选参数，分别表示唯一索引、全文索引和空间索引； 
* INDEX 与 KEY 为同义词，两者的作用相同，用来指定创建索引； 
* index_name 指定索引的名称，为可选参数，如果不指定，那么MySQL默认col_name为索引名； 
* col_name 为需要创建索引的字段列，该列必须从数据表中定义的多个列中选择； 
* length 为可选参数，表示索引的长度，只有字符串类型的字段才能指定索引长度； 
* ASC 或 DESC 指定升序或者降序的索引值存储。

**1. 创建普通索引**

  在book表中的year_publication字段上建立普通索引，SQL语句如下：

```mysql
CREATE TABLE book(
  book_id INT ,
  book_name VARCHAR(100),
  authors VARCHAR(100),
  info VARCHAR(100) ,
  comment VARCHAR(100),
  year_publication YEAR,
  INDEX(year_publication)
);
```

  查看索引信息：

```mysql
# 方式一
SHOW CREATE TABLE book;

# 方式二
SHOW INDEX FROM book;
```

  其中各个主要参数的含义为

  （1）Table表示创建索引的表

  （2）Non_unique表示素引非唯一，1代表非唯一索引，0代表唯一索引

  （3）Key_name表示素引的名称。

  （4）Seq_in_index表示该字段在索引中的位置，单列索引该值为1，组合索引为每个字段在索引定义中的顺序。

  （5）Column_name表示定义素引的列字段

  （6）Sub_part表示素引的长度。

  （7）Nul表示该字段是否能为空值

  （8）Index_type表示索引类型。

**2. 创建唯一索引**

   创建唯一索引的目的也是减少`查询素引列操作的执行时间`，尤其是对比较庞大的数据表。它与前面的普通索引类
似，不同的是：索引列的值必须唯一，但允许有空值。如果是组合索引，则列值的组合必须唯一。

```mysql
CREATE TABLE test1(
  id INT NOT NULL,
  name varchar(30) NOT NULL,
  UNIQUE INDEX uk_idx_id(id)
);
```

**3. 主键索引**

  设定为主键后数据库会自动建立索引，innodb为聚簇索引，语法：

  随表一起建索引：

```mysql
CREATE TABLE student (
  id INT(10) UNSIGNED AUTO_INCREMENT ,
  student_no VARCHAR(200),
  student_name VARCHAR(200),
  PRIMARY KEY(id)
);
```

  删除主键索引：

```mysql
ALTER TABLE student
drop PRIMARY KEY ;
```

  修改主键索引：必须先删除掉(drop)原索引，再新建(add)索引。

**4. 创建单列索引**

  单列素引是在数据表中的某一个字段上创建的索引，一个表中可以创建多个单列素引。前面例子中创建的索引都为单列素引。

```mysql
CREATE TABLE test2(
  id INT NOT NULL,
  name CHAR(50) NULL,
  INDEX single_idx_name(name(20))
);
```

**5.  创建组合索引**

  举例：创建表test3，在表中的id、name和age字段上建立组合索引，SQL语句如下：

```mysql
CREATE TABLE test3(
  id INT(11) NOT NULL,
  name CHAR(30) NOT NULL,
  age INT(11) NOT NULL,
  info VARCHAR(255),
  INDEX multi_idx(id,name,age)
);
```

  组合索引可起几个索引的作用，但是使用时并不是随便查询哪个字段都可以使用索引，而是遵从“最左前缀”。例如，索引可以搜索的字段组合为：（id，name，age）、（id，name）或者id。而（age）或者（name，age）组合不能使用索引查询

  在test3表中，查询id和name字段，使用EXPLAIN语句查看索引的使用情况

```mysql
EXPLAIN SELECT * FROM test3 WHERE id=1 AND name='songhongkang';
```

  可以看到，查询id和name字段时，使用了名称为Multildx的索引，如果查询（name，age）组合或者单独查询name
和age字段，会发现结果中possible_keys和key值为NULL，并没有使用在t3表中创建的索引进行查询。

**6. 创建全文索引**

  FULLTEXT全文索引可以用于全文搜索，并且只为CHAR、VARCHAR和TEXT列创建索引。索引总是对整个列进行，不支持局部（前缀）索引。

  举例1：创建表test4，在表中的info字段上建立全文索引，SQL语句如下：

```mysql
CREATE TABLE test4(
  id INT NOT NULL,
  name CHAR(30) NOT NULL,
  age INT NOT NULL,
  info VARCHAR(255),
  FULLTEXT INDEX futxt_idx_info(info)
) ENGINE=MyISAM;

CREATE TABLE test4(
  id INT NOT NULL,
  name CHAR(30) NOT NULL,
  age INT NOT NULL,
  info VARCHAR(255),
  # 加上50 表示只考虑前50个构成索引
  FULLTEXT INDEX futxt_idx_info(info(50))
) ENGINE=MyISAM;
```

> > 在MySQL5.7及之后版本中可以不指定最后的ENGINE了，因为在此版本中InnoDB支持全文索引。

  查看索引信息：

```mysql
SHOW INDEX FROM test4;
```

  由结果可以看到，info字段上已经成功建立了一个名为futxt_idx_info的FULLTEXT素引。

  举例2：创建了一个给title和body字段添加全文索引的表。

```mysql
CREATE TABLE articles (
  id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR (200),
  body TEXT,
  FULLTEXT index (title, body)
) ENGINE = INNODB ;
```

  举例3：

```mysql
CREATE TABLE `papers` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `title` varchar(200) DEFAULT NULL,
  `content` text,
  PRIMARY KEY (`id`),
  FULLTEXT KEY `title` (`title`,`content`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```

  不同于like方式的的查询：

```mysql
SELECT * FROM papers WHERE content LIKE ‘%查询字符串%’;
```

  全文索引用match+against方式查询：

```mysql
SELECT * FROM papers WHERE MATCH(title,content) AGAINST (‘查询字符串’);
```

> > 注意点 
> >
> > 1.使用全文索引前，搞清楚版本支持情况；
> >
> > 2.全文索引比 like + % 快 N 倍，但是可能存在精度问题； 
> >
> > 3.如果需要全文索引的是大量数据，建议先添加数据，再创建索引。

**7.  创建空间索引**

  空间索引创建中，要求空间类型的字段必须为 非空 。 

  举例：创建表test5，在空间类型为GEOMETRY的字段上创建空间索引，SQL语句如下：

```mysql
CREATE TABLE test5(
  geo GEOMETRY NOT NULL,
  SPATIAL INDEX spa_idx_geo(geo)
) ENGINE=MyISAM;
```

  注意创建时指定空间类型字段值和非空约束，并且表的存储引擎为MyISAM。

###### 在已经存在的表上创建索引

  在已经存在的表中创建索引可以使用ALTER TABLE语句或者CREATE INDEX语句。

  **1. 使用ALTER TABLE语句创建索引**

   ALTER TABLE语句创建索引的基本语法如下：

```mysql
ALTER TABLE table_name ADD [UNIQUE | FULLTEXT | SPATIAL] [INDEX | KEY]
[index_name] (col_name[length],...) [ASC | DESC]
```

  与创建表时创建索引的语法不同的是，在这里使用了`ALTER TABLE`和`ADD`关键字，`ADD`表示向表中添加素引。

  举例：

```mysql
# 首先创建表
CREATE TABLE book5(
  book_id INT ,
  book_name VARCHAR(100),
  authors VARCHAR(100),
  info VARCHAR(100) ,
  comment VARCHAR(100),
  year_publication YEAR,
);

# 创建索引
ALTER TABLE book5 ADD INDEX idx_com(comment);
ALTER TABLE book5 ADD UNIQUE INDEX idx_com_bname(book_name);
```

  **2. 使用CREATE INDEX创建索引** 

  CREATE INDEX语句可以在已经存在的表上添加索引，在MySQL中， CREATE INDEX被映射到一个ALTER TABLE语句上，基本语法结构为：

```mysql
CREATE [UNIQUE | FULLTEXT | SPATIAL] INDEX index_name
ON table_name (col_name[length],...) [ASC | DESC]
```

  举例：

```mysql
# 首先创建表
CREATE TABLE book(
  book_id INT ,
  book_name VARCHAR(100),
  authors VARCHAR(100),
  info VARCHAR(100) ,
  comment VARCHAR(100),
  year_publication YEAR,
);

# 创建索引
CREATE INDEX idx_com ON book6(comment);
CREATE UNIQUE INDEX idx_com_bname ON book6(book_name);
```

##### 删除索引

**1. 使用ALTER TABLE删除索引** 

  ALTER TABLE删除索引的基本语法格式如下：

```mysql
ALTER TABLE table_name DROP INDEX index_name;
```

  举例：

```mysql
ALTER TABLE book6 DROP INDEX idx_cmt;
```

> > 提示
> >
> > 添加AUTO_INCREMENT约束字段的唯一索引不能被删除。

  **2. 使用DROP INDEX语句删除索引** 

  DROP INDEX删除索引的基本语法格式如下：

```mysql
DROP INDEX index_name ON table_name;
```

  举例：

```mysql
DROP INDEX idx_com_bname ON book6;
```

  当删除字段时，如果该字段是联合索引，那么联合索引就不再使用该字段。

  举例：

```mysql
ALTER TABLE book5 DROP COLUMN book_name;
```

  此时的联合索引中，不再有 book_name 字段了。

> > 提示 
> >
> > 删除表中的列时，如果要删除的列为索引的组成部分，则该列也会从索引中删除。如果组成 索引的所有列都被删除，则整个索引将被删除。

#### MySQL8.0索引新特性

##### 支持降序索引

  降序索引以降序存储键值。虽然在语法上，从MySQL4版本开始就已经支持降序索引的语法了，但实际上该DESC
定义是被忽略的，直到MySQL8.x版本才开始真正支持降序索引（仅限于InnoDB存储引擎）。

  MySQL**在8.0版本之前创建的仍然是升序索引，使用时进行反向扫描，这大大降低了数据库的效率**。在某些场景下，降序索引意义重大。例如，如果一个查询，需要对多个列进行排序，且顺序要求不一致，那么使用降序索引将会避免数据库使用额外的文件排序操作，从而提高性能

  举例：分别在MySQL5.7版本和MySQL8.0版本中创建数据表ts1，结果如下：

```mysql
CREATE TABLE ts1(a int,b int,index idx_a_b(a,b desc));
```

  从结果可以看出，5.7版本索引仍然是默认的升序，8.0版本索引已经是降序了。

  分别在MySQL 5.7版本和MySQL 8.0版本的数据表ts1中插入800条随机数据，执行语句如下：

```mysql
DELIMITER //
CREATE PROCEDURE ts_insert()
BEGIN

    DECLARE i INT DEFAULT 1;
    
    WHILE i < 800
    DO
    
    	insert into ts1 select rand()*80000,rand()*80000;
    	SET i = i + 1;
    	
    END WHILE;
    commit;

END //
DELIMITER ;

# 调用
CALL ts_insert();
```

  在MySQL 5.7版本中查看数据表ts1的执行计划，结果如下：

```mysql
EXPLAIN SELECT * FROM ts1 ORDER BY a,b DESC LIMIT 5;
```

  从结果可以看出，执行计划中扫描数为799，而且使用了Using filesort。

> > 提示 
> >
> > Using filesort是MySQL中一种速度比较慢的外部排序，能避免是最好的。多数情况下，管理员可以通过优化索引来尽量避免出现Using filesort，从而提高数据库执行速度。

  在MySQL 8.0版本中查看数据表ts1的执行计划。从结果可以看出，执行计划中扫描数为5，而且没有使用 Using filesort。

> > 注意 
> >
> > 降序索引只对查询中特定的排序顺序有效，如果使用不当，反而查询效率更低。例如，上述查询排序条件改为order by a desc, b desc，MySQL 5.7的执行计划要明显好于MySQL 8.0。

  将排序条件修改为order by a desc, b desc后，下面来对比不同版本中执行计划的效果。 在MySQL 5.7版本 中查看数据表ts1的执行计划，结果如下：

```mysql
EXPLAIN SELECT * FROM ts1 ORDER BY a DESC,b DESC LIMIT 5;
```

  在MySQL 8.0版本中查看数据表ts1的执行计划。 

  从结果可以看出，修改后MySQL 5.7的执行计划要明显好于MySQL 8.0。

##### 隐藏索引

  在MySQL 5.7版本及之前，只能通过显式的方式删除索引。此时，如果发现删除索引后出现错误，又只能 通过显式创建索引的方式将删除的索引创建回来。如果数据表中的数据量非常大，或者数据表本身比较 大，这种操作就会消耗系统过多的资源，操作成本非常高。

  从MySQL 8.x开始支持 `隐藏索引（invisible indexes）` ，只需要将待删除的索引设置为隐藏索引，使查询优化器不再使用这个索引（即使使用force index（强制使用索引），优化器也不会使用该索引）， 确认将索引设置为隐藏索引后系统不受任何响应，就可以彻底删除索引。 `这种通过先将索引设置为隐藏索引，再删除索引的方式就是软删除` 。

  同时，如果你想验证某个索引删除之后的`查询性能影响`，就可以暂时先隐藏该索引。

> > 注意：
> >
> > 主键不能被设置为隐藏索引。当表中没有显式主键时，表中第一个唯一非空索引会成为隐式主键，也不能设置为隐藏索引。

  索引默认是可见的，在使用CREATE TABLE，CREATE INDEX或者ALTER TABLE等语句时可以通过`VISIBLE`或者`
INVISIBLE`关键词设置索引的可见性。

  **1. 创建表时直接创建** 

  在MySQL中创建隐藏索引通过SQL语句INVISIBLE来实现，其语法形式如下：

```mysql
CREATE TABLE tablename(
  propname1 type1[CONSTRAINT1],
  propname2 type2[CONSTRAINT2],
  ……
  propnamen typen,
  INDEX [indexname](propname1 [(length)]) INVISIBLE
);
```

  上述语句比普通索引多了一个关键字INVISIBLE，用来标记索引为不可见索引。

  **2. 在已经存在的表上创建** 

  可以为已经存在的表设置隐藏索引，其语法形式如下：

```mysql
CREATE INDEX indexname
ON tablename(propname[(length)]) INVISIBLE;
```

  举例：

```mysql
CREATE INDEX idx_com ON book6(comment) INVISIBLE; 
```

  **3. 通过ALTER TABLE语句创建**

  语法形式如下：

```mysql
ALTER TABLE tablename
ADD INDEX indexname (propname [(length)]) INVISIBLE
```

  举例：

```mysql
ALTER TABLE book6 ADD INDEX idx_cmt(comment) INVISIBLE;
```

  **4. 切换索引可见状态** 

  已存在的索引可通过如下语句切换可见状态：

```mysql
ALTER TABLE tablename ALTER INDEX index_name INVISIBLE; #切换成隐藏索引
ALTER TABLE tablename ALTER INDEX index_name VISIBLE; #切换成非隐藏索引
```

  如果将index_cname索引切换成可见状态，通过explain查看执行计划，发现优化器选择了index_cname索引。

> > 注意当索引被隐藏时，它的内容仍然是和正常索引一样实时更新的。如果一个索引需要长期被隐 藏，那么可以将其删除，因为索引的存在会影响插入、更新和删除的性能。

  通过设置隐藏索引的可见性可以查看索引对调优的帮助。

**5. 使隐藏索引对查询优化器可见**

  在MySQL 8.x版本中，为索引提供了一种新的测试方式，可以通过查询优化器的一个开关 （use_invisible_indexes）来打开某个设置，使隐藏索引对查询优化器可见。如果 use_invisible_indexes 设置为off(默认)，优化器会忽略隐藏索引。如果设置为on，即使隐藏索引不可见，优化器在生成执行计 划时仍会考虑使用隐藏索引。

  （1）在MySQL命令行执行如下命令查看查询优化器的开关设置。

```mysql
select @@optimizer_switch \G
```

  在输出的结果信息中找到如下属性配置。

```ini
use_invisible_indexes=off
```

  此属性配置值为off，说明隐藏索引默认对查询优化器不可见。

```mysql
set session optimizer_switch="use_invisible_indexes=on";
```

  SQL语句执行成功，再次查看查询优化器的开关设置。

```mysql
select @@optimizer_switch \G
```

  此时，在输出结果中可以看到如下属性配置。

```ini
use_invisible_indexes=on
```

  use_invisible_indexes属性的值为on，说明此时隐藏索引对查询优化器可见。

  （3）使用EXPLAIN查看以字段invisible_column作为查询条件时的索引使用情况。

```mysql
explain select * from classes where cname = '高一2班';
```

  查询优化器会使用隐藏索引来查询数据。

  （4）如果需要使隐藏索引对查询优化器不可见，则只需要执行如下命令即可。

```mysql
set session optimizer_switch="use_invisible_indexes=off";
```

  再次查看查询优化器的开关设置。

```mysql
select @@optimizer_switch \G
```

  此时，use_invisible_indexes属性的值已经被设置为“off”。

#### 索引的设计原则

  为了使索引的使用效率更高，在创建索引时，必须考虑在哪些字段上创建索引和创建什么类型的索引。**索引设计不合理或者缺少索引都会对数据库和应用程序的性能造成障碍**。高效的索引对于获得良好的性能非常重要。设计索引时，应该考虑相应准则。

##### 数据准备

**第1步：创建数据库、创建表**

```mysql
CREATE DATABASE atguigudb1;

USE atguigudb1;

#1.创建学生表和课程表
CREATE TABLE `student_info` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `student_id` INT NOT NULL ,
  `name` VARCHAR(20) DEFAULT NULL,
  `course_id` INT NOT NULL ,
  `class_id` INT(11) DEFAULT NULL,
  `create_time` DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=INNODB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

CREATE TABLE `course` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `course_id` INT NOT NULL ,
  `course_name` VARCHAR(40) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=INNODB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;
```

**第2步：创建模拟数据必需的存储函数**

```mysql
#函数1：创建随机产生字符串函数
DELIMITER //
CREATE FUNCTION rand_string(n INT)
RETURNS VARCHAR(255) #该函数会返回一个字符串

BEGIN

    DECLARE chars_str VARCHAR(100) DEFAUL 'abcdefghijklmnopqrstuvwxyzABCDEFJHIJKLMNOPQRSTUVWXYZ';
    DECLARE return_str VARCHAR(255) DEFAULT '';
    
    DECLARE i INT DEFAULT 0;
    WHILE i < n DO
    
      SET return_str =CONCAT(return_str,SUBSTRING(chars_str,FLOOR(1+RAND()*52),1));
      SET i = i + 1;
      
    END WHILE;
    RETURN return_str;

END //

DELIMITER ;
```

```mysql
#函数2：创建随机数函数
DELIMITER //
CREATE FUNCTION rand_num (from_num INT ,to_num INT) 
RETURNS INT(11)

BEGIN

    DECLARE i INT DEFAULT 0;
    
    SET i = FLOOR(from_num +RAND()*(to_num - from_num+1)) ;
    
    RETURN i;

END //

DELIMITER ;
```

  创建函数，假如报错：

```
This function has none of DETERMINISTIC......
```

  由于开启过慢查询日志bin-log, 我们就必须为我们的function指定一个参数。 

  主从复制，主机会将写操作记录在bin-log日志中。从机读取bin-log日志，执行语句来同步数据。如果使 用函数来操作数据，会导致从机和主键操作时间不一致。所以，默认情况下，mysql不开启创建函数设置。

* 查看mysql是否允许创建函数：

  ```mysql
  show variables like 'log_bin_trust_function_creators';
  ```

* 命令开启：允许创建函数设置：

  ```mysql
  set global log_bin_trust_function_creators=1; 
  ```

* mysqld重启，上述参数又会消失。永久方法：

  * windows下：my.ini[mysqld]加上：

    ```ini
    log_bin_trust_function_creators=1
    ```

  * linux下：/etc/my.cnf下my.cnf[mysqld]加上：

    ```ini
    log_bin_trust_function_creators=1
    ```

  **第3步：创建插入模拟数据的存储过程**

```mysql
# 存储过程1：创建插入课程表存储过程
DELIMITER //
CREATE PROCEDURE insert_course( max_num INT )

BEGIN

    DECLARE i INT DEFAULT 0;
    
    SET autocommit = 0; #设置手动提交事务
    
    REPEAT #循环
      SET i = i + 1; #赋值
      
      INSERT INTO course (course_id, course_name ) VALUES
      (rand_num(10000,10100),rand_string(6));
      UNTIL i = max_num

		END REPEAT;
		COMMIT; #提交事务
		
END //

DELIMITER ;
```

```mysql
# 存储过程2：创建插入学生信息表存储过程
DELIMITER //
CREATE PROCEDURE insert_stu( max_num INT )

BEGIN

    DECLARE i INT DEFAULT 0;
    
    SET autocommit = 0; #设置手动提交事务
    
    REPEAT #循环
    
      SET i = i + 1; #赋值

      INSERT INTO student_info (course_id, class_id ,student_id ,NAME ) VALUES
      (rand_num(10000,10100),rand_num(10000,10200),rand_num(1,200000),rand_string(6));
      UNTIL i = max_num
    
    END REPEAT;
    COMMIT; #提交事务

END //

DELIMITER ;
```

  **第4步：调用存储过程**

```mysql
CALL insert_course(100);

CALL insert_stu(1000000);
```

##### 哪些情况适合创建索引

###### 字段的数值有唯一性的限制

  索引本身可以起到约束的作用，比如唯一索引、主键索引都是可以起到唯一性约束的，因此在我们的数据表中
如果`某个字段是唯一性的`，就可以直接`创建唯一性索引`，或者`主键索引`。这样可以更快速地通过该索引来确定某条记录。

  例如，学生表中学号是具有唯一性的字段，为该字段建立唯一性索引可以很快确定某个学生的信息，如果使用姓名的话，可能存在同名现象，从而降低查询速度。

> > 业务上具有唯一特性的字段，即使是组合字段，也必须建成唯一索引。（来源：Alibaba） 
> >
> > 说明：不要以为唯一索引影响了 insert 速度，这个速度损耗可以忽略，但提高查找速度是明显的。

###### 频繁作为 WHERE 查询条件的字段

  某个字段在SELECT语句的 WHERE 条件中经常被使用到，那么就需要给这个字段创建索引了。尤其是在 数据量大的情况下，创建普通索引就可以大幅提升数据查询的效率。 

  比如student_info数据表（含100万条数据），假设我们想要查询 student_id=123110 的用户信息。

  如果我们没有对student_id字段创建索引，进行如下查询

```mysql
# 276ms
SELECT course_id，class-id，name，create-time，student-id
FROM student_info
NHERE student_id = 123110;
```

  给 student_id 字段添加索引

```mysql
ALTER TABLE student_info ADD INDEX idx_sid(student_id);
```

  再一次查询：

```mysql
# 43ms
SELECT course_id，class-id，name，create-time，student-id
FROM student_info
NHERE student_id = 123110;
```

###### 经常 GROUP BY 和 ORDER BY 的列

  索引就是让数据按照某种顺序进行存储或检索，因此当我们使用 GROUP BY 对数据进行分组查询，或者 使用 ORDER BY 对数据进行排序的时候，就需要` 对分组或者排序的字段进行索引 `。如果待排序的列有多 个，那么可以在这些列上建立 `组合索引` 。

  比如，按照student_id对学生选修的课程进行分组，显示不同的student_id和课程数量，显示100个即可。

  如果我们不对student_id创建索引，执行下面的SOL语句：

```mysql
 # 866ms
 SELECT student_id，count(*）as num FROM student-info group by student_id limit 100；
```

  如果我们对student_id创建索引，再执行SQL语句。结果如下：

```mysql
SELECT student_id，COUNT(） AS num
FROM student_infoGROUP 
BY student-id LIMIT 100；
```

  运行结果（100条记录，运行时间0.041s），效率提升很明显。而县得到的结果中student_id字段的数值也是`按照顺序展示`的。

  同样，如果是ORDER BY，也需要对字段创建索引。

  如果同时有GROUP BY和ORDER BY的情况：比如我们按照student_id进行分组，同时按照创建时间降序的方式进行排序，这时我们就需要同时进行GROUP BY和ORDER BY，那么是不是需要单独创建student_id的素引和
create_time的索引呢？

  当我们对student_id和create_time分别创建索引，执行下面的SOL查询。

  先添加单列索引：

```mysql
ALTER TABLE student_info
ADD INDEX idx_sid(student_id);

ALTER TABLE student_info
ADD INDEX idx_cre_time(create_time);
```

  再进行查询：

```mysql
# 5.212s
SELECT student_id, count(*) as num FROM student_info
GROUP BY student_id
ORDER BY create_time DESC
LIMIT 100;
```

  如果运行报错，修改一下sql_mode

```mysql
SET @@sql_mode = 
'STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION'
```

  结果使用GROUP BY索引进行查询，因为多个单列索引在多条件查询时`只会生效一个索引`，GROUP BY语句在ORDER BY之前被执行。

  说明：多个单列索引在多条件查询时`只会生效一个索引`（MySQL会选择其中一个限制最严格的作为索引），所以在多条件联合查询的时候`最好创建联合索引`。接着，我们创建联合索引（student_id，create_time），查询时间为
0.257s，效率提升了很多

```mysql
# 添加联合索引：
ALTER TABLE student_info
ADD INDEX idx_sid_cre_time(student_id,create_time DESC);

# 0.257s
SELECT student_id, COUNT(*) AS num FROM student_info 
GROUP BY student_id 
ORDER BY create_time DESC 
LIMIT 100; 
```

  如果我们创建联合索引的顺序为（create_time，student_id）呢？运行时间间为2.164s，因为在进行SELECT查询的时候，先进行GROUP BY，再对数据进行ORDER BY的操作，所以按照（student_id，create_time）这个联合索引的顺序效率是最高的。

  删除之前的索引：

```mysql
DROP INDEX idx_sid_cre_time ON student_info;
```

  创建新的索引：

```mysql
ALTER TABLE student_info
ADD INDEX idx_cre_time_sid(create_time DESC,student_id);
```

  再一次查询：

```mysql
SELECT student_id, COUNT(*) AS num FROM student_info 
GROUP BY student_id 
ORDER BY create_time DESC 
LIMIT 100;
```

  因为GROUP BY先执行，所以对于有`student_id`的索引优先考虑，而联合索引是`create_time`优先，所以不考虑，而单列索引`idx_sid`是`student_id`的索引，优先考虑。

###### UPDATE、DELETE 的 WHERE 条件列

  当我们对某条数据进行UPDATE或者DELETE操作的时候，是否也需要对WHERE的条件列创建索引呢？

  我们先看一下对数据进行UPDATE的情况：我们想要把name为462eed7ac6e791292a79对应的student_id修改为
10002，当我们没有对name进行索引的时候，执行SQL语句：

```mysql
UPDATE student_info SET student_id = 10002
WHERE name = 462eed7ac6e791292a79;
```

  运行结果为Affected rows:1，运行时间为0.578s

  你能看到效率不高，但如果我们对name字段创建了索引，然后执行类似的SQL语句

```mysql
UPDATE student_info SET student_id = 10002
WHERE name = 462eed7ac6e791292a79;
```

  运行结果为Affected rows:1，运行时间仅为0.001s。效率有了大幅的提升。

  如果我们对某条数据进行DELETE，效率如何呢？

  比如我们想删除name为462eed7ac6e791292a79的数据。当我们没有对name字段进行索引的时候，执行SQL语句：

```mysql
DELETE FROM student_info WHERE name=462eed7ac6e791292a79;
```

  运行结果为Affected rows:1，运行时间为0.627s，`效率不高`
如果我们对name创建了索引，再来执行这条SOL语句，运行时间为.03s，效率有了大幅的提升。

  对数据按照某个条件进行查询后再进行 UPDATE 或 DELETE 的操作，如果对 WHERE 字段创建了索引，就 能大幅提升效率。原理是因为我们需要先根据 WHERE 条件列检索出来这条记录，然后再对它进行更新或删除。**如果进行更新的时候，更新的字段是非索引字段，提升的效率会更明显，这是因为非索引字段更 新不需要对索引进行维护**。

###### DISTINCT 字段需要创建索引

  有时候我们需要对某个字段进行去重，使用 DISTINCT，那么对这个字段创建索引，也会提升查询效率。 

  比如，我们想要查询课程表中不同的 student_id 都有哪些，如果我们没有对 student_id 创建索引，执行 SQL 语句：

```mysql
SELECT DISTINCT(student_id) FROM `student_info`;
```

  运行结果（600637 条记录，运行时间 0.683s ）。

  如果我们对 student_id 创建索引，再执行 SQL 语句。

```mysql
SELECT DISTINCT(student_id) FROM `student_info`;
```

  运行结果（600637 条记录，运行时间 0.010s ）。

  你能看到 SQL 查询效率有了提升，同时显示出来的 student_id 还是按照 `递增的顺序` 进行展示的。这是因为索引会对数据按照某种顺序进行排序，所以在去重的时候也会快很多。

###### 多表 JOIN 连接操作时，创建索引注意事项

  首先， `连接表的数量尽量不要超过 3 张` ，因为每增加一张表就相当于增加了一次嵌套的循环，数量级增 长会非常快，严重影响查询的效率。

  其次，` 对 WHERE 条件创建索引` ，因为 WHERE 才是对数据条件的过滤。如果在数据量非常大的情况下， 没有 WHERE 条件过滤是非常可怕的。 

  最后，`对用于连接的字段创建索引` ，并且该字段在多张表中的`类型必须一致` 。比如 course_id 在 student_info 表和 course 表中都为 int(11) 类型，而不能一个为 int 另一个为 varchar 类型。

  举个例子，如果我们只对 student_id 创建索引，执行 SQL 语句：

```mysql
SELECT course_id, name, student_info.student_id, course_name
FROM student_info JOIN course
ON student_info.course_id = course.course_id
WHERE name = '462eed7ac6e791292a79';
```

  运行结果（1 条数据，运行时间 0.189s )。

  这里我们对 name 创建索引，再执行上面的 SQL 语句，运行时间为 0.002s 。

###### 使用列的类型小的创建索引

  我们这里所说的`类型大小`指的就是该类型表示的数据范围的大小。

  我们在定义表结构的时候要显式的指定列的类型，以整数类型为例，有TINYINT、MEDIUMINT、INT、
BIGINT等，它们占用的存储空间依次递增，能表示的整数范围当然也是依次递增。如果我们想要对某个整数列
建立素引的话，在表示的整数范围允许的情况下，尽量让索引列使用较小的类型，比如我们能使用INT就不要使
用BIGINT，能使用MEDIUMINT就不要使用INT。这是因为：

* 数据类型越小，在查询时进行的比较操作越快
* 数据类型越小，索引占用的存储空间就越少，在一个数据页内就可以`放下更多的记录`，从而减少磁盘I/0带来的性能损耗，也就意味着可以把更多的数据页缓存在内存中，从而加快读写效率

  这个建议对于表的`主键来说更加适用`，因为不仅是聚族索引中会存储主键值，其他所有的二级索引的节点处都会存储一份记录的主键值，如果主键使用更小的数据类型，也就意味着节省更多的存储空间和更高效的I/O。

###### 使用字符串前缀创建索引

  假设我们的字符串很长，那存储一个字符串就需要占用很大的存储空间。在我们需要为这个字符串列建立索引
时，那就意味着在对应的B+树中有这么两个问题：

* B+树索引中的记录需要把该列的完整字符串存储起来，更费时。而且字符串越长，在索引中占用的存储空间越大。
* 如果B+树索引中索引列存储的字符串很长，那在做字符串`比较时会占用更多的时间`。

  我们可以通过截取字段的前面一部分内容建立索引，这个就叫前缀索引。这样在查找记录时虽然不能精确的定位到记录的位置，但是能定位到相应前缀所在的位置，然后根据前缀相同的记录的主键值回表查询完整的字符串值。既`节约空间`，又`减少了字符串的比较时间`，还大体能解决排序的问题。

  例如，TEXT和BLOG类型的字段，进行全文检索会很浪费时间，如果只检索字段前面的若干字符，这样可以提高检索速度。

  创建一张商户表，因为地址字段比较长，在地址字段上建立前索引。

```mysql
create table shop(address varchar(120） not nul1);
alter table shop add index(address(12));
```

  可题是，截取多少呢？截取得多了，达不到节省索引存储空间的目的；截取得少了，重复内容太多，字段的散列
度（选择性）会降低。**怎么计算不同的长度的选择性呢？**

  先看一下字段在全部数据中的选择度；

```mysql
select count(distinct address） / count(*） from shop；
```

  通过不同长度去计算，与全表的选择性对比：

  公式：

```mysql
count（distinct left（列名，索引长度））/count（*）
```

  例如：

```mysql
select count(distinct left(address,10)) / count(*) as sub10, -- 截取前10个字符的选择度
count(distinct left(address,15)) / count(*) as sub11, -- 截取前15个字符的选择度
count(distinct left(address,20)) / count(*) as sub12, -- 截取前20个字符的选择度
count(distinct left(address,25)) / count(*) as sub13 -- 截取前25个字符的选择度
from shop;
```

> > PS：查询出来的值越接近于1越好一些。都接近于1那么截取的越少越好

  **引申另一个问题：索引列前缀对排序的影响**

  如果使用了索引列前缀，比方说前边只把address列的前`12个字符`放到了二级索引中，下边这个查询可能就有点儿尴尬了：

```mysql
SELECT ＊ FROM shop
ORDER BY address
LIMIT12；
```

  因为二级索引中不包含完整的address列信息，所以无法对`前12个字符`相同，后边的字符不同的记录进行排序，也就是使用索引列前缀的方式`无法支持使用索引排序`，只能使用文件排序。

**拓展：Alibaba《Java开发手册》** 

【 `强制` 】在 varchar 字段上建立索引时，必须指定索引长度，没必要对全字段建立索引，根据实际文本区分度决定索引长度。 

说明：索引的长度与区分度是一对矛盾体，一般对字符串类型数据，长度为 20 的索引，区分度会高达 90% 以上 ，可以使用 count(distinct left(列名, 索引长度))/count(*)的区分度来确定。

###### 区分度高(散列性高)的列适合作为索引

  `列的基数`指的是某一列中不重复数据的个数，比方说某个列包含值2，5，8，2，5，8，2，5，8，虽然有9
条记录，但该列的基数却是3。也就是说，**在记录行数一定的情况下，列的基数越大，该列中的值越分散；列的基数越小，该列中的值越集中**。这个列的基数指标非常重要，直接影响我们是否能有效的利用索引。最好为列的基数大的列建立索引，为基数太小列的建立索引效果可能不好。

  可以使用公式`select count（distincta）/count（*）from t1`计算区分度，越接近1越好，一般超过33%就算是比较高效的索引了

  拓展：联合索引把区分度高（散列性高）的列放在前面。

###### 使用最频繁的列放到联合索引的左侧

  这样也可以较少的建立一些索引。同时，由于"最左前缀原则"，可以增加联合索引的使用率。

###### 在多个字段都要创建索引的情况下，联合索引优于单值索引

##### 限制索引的数目

  在实际工作中，我们也需要注意平衡，索引的数目不是越多越好。我们需要限制每张表上的索引数量，建议单张表索引数量`不超过6个`。原因：

  ①每个索引都需要占用`磁盘空间`，索引越多，需要的磁盘空间就越大

  ②索引会影响`INSERT`、`DELETE`、`UPDATE`等语句的性能，因为表中的数据更改的同时，索引也会进行调整和更
新，会造成负担

  ③优化器在选择如何优化查询时，会根据统一信息，对每一个可以用到的`索引来进行评估`，以生成出一个最好的执行计划，如果同时有很多个索引都可以用于查询，会增加MySQL优化器生成执行计划时间，降低查询性能。

##### 哪些情况不适合创建索引

###### 在where中使用不到的字段，不要设置索引

  WHERE条件（包括GROUP BY、ORDER BY）里用不到的字段不需要创建索引，索引的价值是快速定位，如果起不到定位的字段通常是不需要创建索引的。举个例子;

```mysql
SELECT course_id, student_id, create_time
FROM student_info
WHERE student_id=41251;
```

  因为我们是按照student_id来进行检索的，所以不需要对其他字段创建索引，即使这些字段出现在SELECT字段中。

###### 数据量小的表最好不要使用索引

  如果表记录太少，比如少于1000个，那么是不需要创建索引的。表记录太少，是否创建索引`对查询效率的影响并不大`。甚至说，查询花费的时间可能比遍历索引的时间还要短，索引可能不会产生优化效果。

  举例：创建表1：

```mysql
CREATE TABLE t_without_index(
  a INT PRIMARY KEY AUTO_INCREMENT,
  b INT
);
```

  提供存储过程1：

```mysql
#创建存储过程
DELIMITER //
CREATE PROCEDURE t_wout_insert()

BEGIN

    DECLARE i INT DEFAULT 1;
    
    WHILE i <= 900
    DO
      INSERT INTO t_without_index(b) SELECT RAND()*10000;
      SET i = i + 1;
    END WHILE
    COMMIT;

END //

DELIMITER ;

#调用
CALL t_wout_insert();
```

  创建表2：

```mysql
CREATE TABLE t_with_index(
  a INT PRIMARY KEY AUTO_INCREMENT,
  b INT,
  INDEX idx_b(b)
);
```

  创建存储过程2：

```mysql
#创建存储过程
DELIMITER //
CREATE PROCEDURE t_with_insert()

BEGIN

    DECLARE i INT DEFAULT 1;
    
    WHILE i <= 900
    DO
      INSERT INTO t_with_index(b) SELECT RAND()*10000;
      SET i = i + 1;
    END WHILE
    COMMIT;

END //

DELIMITER ;

#调用
CALL t_with_insert();
```

  分别查询：

```mysql
select * from t_without_index where b = 9879;

select * from t_with_index where b = 9879;
```

  你能看到运行结果相同，但是在数据量不大的情况下，索引就发挥不出作用了。

> > 结论：在数据表中的数据行数比较少的情况下，比如不到 1000 行，是不需要创建索引的。

###### 有大量重复数据的列上不要建立索引

  在条件表达式中经常用到的不同值较多的列上建立索引，但字段中如果有大量重复数据，也不用创建索引。比如在学生表的“性别“字段上只有“男”与“女两个不同值，因此无须建立索引。如果建立索引，不但不会提高查询效
率，反而会`严重降低数据更新速度`。

  举例1：要在100万行数据中查找其中的50万行（比如性别为男的数据），一旦创建了索引，你需要先访问50
万次索引，然后再访问50万次数据表，这样加起来的开销比不使用素引可能还要大

  举例2：假设有一个学生表，学生总数为100万人，男性只有10个人，也就是占总人口的10万分之1。

```mysql
CREATE TABLE student_gender(
  student_id INT(11) NOT NULL,
  student_name VARCHAR(50) NOT NULL,
  student_gender TINYINT(1) NOT NULL,
  PRIMARY KEY(student_id)
)ENGINE = INNODB;
```

  如果我们要筛选出这个学生表中的男性，可以使用：

```mysql
SELECT * FROM student_gender WHERE student_gender = 1
```

  运行结果（10 条数据，运行时间 0.696s ）。

```mysql
SELECT ＊ FROM student_gender WHERE student_gender = 1;
```

  同样是10条数据，运行结果相同，时间却缩短到了0.052s，大幅提升了查询的效率。

  其实通过这两个实验你也能看出来，索引的价值是帮你快速定位。如果想要定位的教据有很多，那么索引就失去了它的使用价值，比如通常情况下的性别字段。

> > 结论：当数据重复度大，比如高于 10% 的时候，也不需要对这个字段使用索引。

###### 避免对经常更新的表创建过多的索引

  第一层含义：频繁更新的字段不一定要创建索引。因为更新数据的时候，也需要更新索引，如果索引太多，在更新索引的时候也会造成负担，从而影响效率

  第二层含义：避免对经常更新的表创建过多的索引，并且索引中的列尽可能少。此时，虽然提高了查询速度，同时却会降低更新表的速度。

##### 不建议用无序的值作为索引

  例如身份证、UUID(在索引比较时需要转为ASCII，并且插入时可能造成页分裂)、MD5、HASH、无序长字符串等。

###### 删除不再使用或者很少使用的索引

  表中的数据被大量更新，或者数据的使用方式被改变后，原有的一些索引可能不再需要。数据库管理员应当定期找出这些素引，将它们删除，从而减少索引对更新操作的影响。

###### 不要定义冗余或重复的索引

  **① 冗余索引**

  有时候有意或者无意的就对同一个列创建了多个索引，比如：index（a，b.c）相当于index（a）、index（a，b）、
index(a,b,c)。

  举例：建表语句如下：

```mysql
CREATE TABLE person_info(
    id INT UNSIGNED NOT NULL AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    birthday DATE NOT NULL,
    phone_number CHAR(11) NOT NULL,
    country varchar(100) NOT NULL,
    PRIMARY KEY (id),
    KEY idx_name_birthday_phone_number (name(10), birthday, phone_number),
    KEY idx_name (name(10))
);
```

  我们知道，通过 `idx_name_birthday_phone_number` 索引就可以对` name` 列进行快速搜索，再创建一 个专门针对` name `列的索引就算是一个` 冗余索引` ，维护这个索引只会增加维护的成本，并不会对搜索有什么好处。

   **② 重复索引** 

  另一种情况，我们可能会对某个列 重复建立索引 ，比方说这样：

```mysql
CREATE TABLE repeat_index_demo (
    col1 INT PRIMARY KEY,
    col2 INT,
    UNIQUE uk_idx_c1 (col1),
    INDEX idx_c1 (col1)
);
```

  我们看到，col1 既是主键、又给它定义为一个唯一索引，还给它定义了一个普通索引，可是主键本身就会生成聚簇索引，所以定义的唯一索引和普通索引是重复的，这种情况要避免。

##### 总结

   索引是一把`双刃剑`，可提高查询效率，但也会降低插入和更新的速度并占用磁盘空间

  选择索引的最终目的是为了使查询的速度变快，上面给出的原则是最基本的准则，但不能拘泥于上面的准则，大家要在以后的学习和工作中进行不断的实践，根据应用的实际情况进行分析和判断，选择最合适的索引方式。



### 性能分析工具的使用

  在数据库调优中，我们的目标就是`响应时间更快`，`吞吐量更大`。利用宏观的监控工具和微观的日志分析可以帮我们快速找到调优的思路和方式。

#### 数据库服务器的优化步骤

  当我们遇到数据库调优问题的时候，该如何思考呢？这里把思考的流程整理成下面这张图。 

  整个流程划分成了` 观察（Show status） `和 `行动（Action）` 两个部分。字母 S 的部分代表观察（会使 用相应的分析工具），字母 A 代表的部分是行动（对应分析可以采取的行动）。

![image-20220909173458589](D:/typora复制的图片/image-20220909173458589.png)

  我们可以通过观察了解数据库整体的运行状态，通过性能分析工具可以让我们了解执行慢的SQL都有哪些，查看具体的SQL执行计划，甚至是SQL执行中的每一步的成本代价，这样才能定位问题所在，找到了问题，再采取相应的行动。  

**详细解释一下这张图**

  首先在S1部分，我们需要观察服务器的状态是否存在周期性的波动。如果存在周期性波动，有可能是周期性节点
的原因，比如双十一、促销活动等。这样的话，我们可以通过A1这一步骤解决，也就是加缓存，或者更改缓存失效策略。

  如果缓存策略没有解决，或者不是周期性波动的原因，我们就需要进一步分析查询延迟和卡顿的原因。接下来进入
S2这一步，我们需要开启慢查询。慢查询可以帮我们定位执行慢的SQL语句。我们可以通过设置
long-query-time参数定义“慢”的阀值，如果SQL执行时间超过了long_query_time，则会认为是慢查询。当收
集上来这些慢查询之后，我们就可以通过分析工具对慢查询日志进行分析。

  在S3这一步骤中，我们就知道了执行慢的SQL，这样就可以针对性地用EXPLAIN查看对应SQL语句的执行计
划，或者使用`show profile`查看SQL中每一个步骤的时间成本。这样我们就可以了解SQL查询慢是因为执行时间长，还是等待时间长。

  如果是SOL等待时间长，我们进入A2步骤。在这一步骤中，我们可以调优`服务器的参数`，比如适当增加数据库缓冲池等。如果是SQL执行时间长，就进入A3步骤，这一步中我们需要考虑是索引设计的问题？还是查询关联
的数据表过多？还是因为数据表的字段设计问题导致了这一现象。然后在这些维度上进行对应的调整。

  如果A2和A3都不能解决问题，我们需要考虑数据库自身的SOL查询性能是否已经达到了瓶颈，如果确认没有达到`性能瓶颈`，就需要重新检查，重复以上的步骤。如果已经达到了性能瓶预，进入A4阶段，需要考虑`增加服务器`，采用`读写分离`的架构，或者考虑对数据库进行`分库分表`，比如`垂直分库`、`垂直分表`和`水平分表`等
以上就是数据库调优的流程思路。

  如果我们发现执行SQL时存在不规则延退或卡顿的时候，就可以采用分析工具
帮我们定位有问题的SOL，这三种分析工具你可以理解是SOL调优的三个步骤：`慢查询`、`EXPLAIN`和`SHOW
PROFILING`。

#### 查看系统性能参数

  在MySQL中，可以使用 `SHOW STATUS` 语句查询一些MySQL数据库服务器的性能参数 、 执行频率 。     

  SHOW STATUS语句语法如下：

```mysql
SHOW [GLOBAL|SESSION] STATUS LIKE '参数';
```

  一些常用的性能参数如下： 

* Connections：连接MySQL服务器的次数。 
* Uptime：MySQL服务器的上 线时间。 
* Slow_queries：慢查询的次数。 
* Innodb_rows_read：Select查询返回的行数 
* Innodb_rows_inserted：执行INSERT操作插入的行数 
* Innodb_rows_updated：执行UPDATE操作更新的 行数 
* Innodb_rows_deleted：执行DELETE操作删除的行数 
* Com_select：查询操作的次数。 
* Com_insert：插入操作的次数。对于批量插入的 INSERT 操作，只累加一次。 
* Com_update：更新操作 的次数。 
* Com_delete：删除操作的次数。

  若查询MYSOL服务器的连接次数，则可以执行如下语句：

```mysql
SHOW STATUS LIKE 'Connections';
```

  若查询服务器工作时间，则可以执行如下语句：

```mysql
SHOW STATUS LIKE 'Uptime';
```

  若查询MYSOL服务器的慢查询次数，则可以执行如下语句：

```mysql
SHOW STATUS LIKE 'Slow_queries';
```

  慢查询次数参数可以结合慢查询日志找出慢查询语句，然后针对慢查询语句进行`表结构优化`或者`查询语句优化`。
再比如，如下的指令可以查看相关的指令情况：

```mysql
SHOW STATUS LIKE 'Innodb_rows_%';
```

#### 统计SQL的查询成本：last_query_cost

  一条SQL查询语句在执行前需要确定查询执行计划，如果存在多种执行计划的话，MySQL会计算每个执行计划所需要的成本，从中选择`成本最小`的一个作为最终执行的执行计划。

  如果我们想要查看某条SQL语句的查询成本，可以在执行完这条SQL语句之后，通过查看当前会话中的
`last_query-cost`变量值来得到当前查询的成本。它通常也是我们`评价一个查询的执行效率`的一个常用指标。这个查询成本对应的是`SQL语句所需要读取的页的数量`。

  创建表：

```mysql
CREATE TABLE student_info(
  id INT(11）NOT NULL AUTO_INCREMENT,
  student_id INT NOT NULL,
  `name` VARCGAR(20）DEFAULT NULL,
  course_id INT NOT NULL,
  class_id INT(11）DEFAULT NULL
  create_time DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
  PRIMARY KEY(idi）
）ENGINE=INNODB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8:
```

 如果我们想要查询id=900001的记录，然后看下查询成本，我们可以直接在聚族索引上进行查找

```mysql
SELECT student_id, class_id, NAME, create_time FROM student_info
WHERE id= 900001;
```

  运行结果（1条记录，运行时间为0.042S)

  然后再看下查询优化器的成本，实际上我们只需要检索一个页即可：

```mysql
# 显示Value为1
SHOW STATUS LIKE 'last-query-cost＇
```

  如果我们想要查询id在900001到9000100之间的学生记录呢

```mysql
SELECT student_id, class_id, NAME, create_time FROM student_info
WHERE id BETWEEN 900001 AND 900100;
```

  运行结果（100条记录，运行时间为0.046s）；

  然后再看下查询优化器的成本，这时我们大概需要进行21个页的查询。

```mysql
# 查询 Value 为 21.134453
SHOW STATUS LIKE 'last_query_cost';
```

  你能看到页的数量是刚才的20倍，但是查询的效率并没有明显的变化，实际上这两个SQL查询的时间基本上一
样，就是因为采用了顺序读取的方式将页面一次性加载到缓冲池中，然后再进行查找。虽然`页数量
（last_query_cost）增加了不少`，但是通过缓冲池的机制，并`没有增加多少查询时间`。

  **使用场景**：它对于比较开销是非常有用的，特别是我们有好几种查询方式可选的时候。

> > SOL查询是一个动态的过程，从页加载的角度来看，我们可以得到以下两点结论：
> >
> > *  **位置决定效率**。如果页就在数据库`缓冲池`中，那么效率是最高的，否则还需要从内存或者磁盘中进行读取，当然针对单个页的读取来说，如果页存在于内存中，会比在磁盘中读取效率高很多。
> > * **批量决定效率**。如果我们从磁盘中对单一页进行随机读，那么效率是很低的（差不多10ms），而采用顺序读取的方式，批量对页进行读取，平均一页的读取效率就会提升很多，甚至要快于单个页面在内存中的随机读取。
> >
> > 所以说，遇到I/O并不用担心，方法找对了，效率还是很高的。我们首先要考虑数据存放的位置，如果是经常使用的数据就要尽量放到缓冲池中，其次我们可以充分利用磁盘的吞吐能力，一次性批量读取数据，这样单个页的读取效率也就得到了提升。

#### 定位执行慢的 SQL：慢查询日志

  MySQL的慢查询日志，用来记录在MySQL中`响应时间超过阀值`的语句，具体指运行时间超过`long_query_time`值的SOL，则会被记录到慢查询日志中。`long_query_time`的默认值为10，意思是运行10秒以上（不含10秒）的语句，认为是超出了我们的最大忍耐时间值。

  它的主要作用是，帮助我们发现那些执行时间特别长的SOL查询，并且有针对性地进行优化，从而提高系统的整体效率。当我们的数据库服务器发生阻塞、运行变慢的时候，检查一下慢查询日志，找到那些慢查询，对解决问题很有帮助。比如一条sql执行超过5秒钟，我们就算慢SQL，希望能收集超过5秒的sql，结合explain进行全面分析。

  默认情况下，MySQL数据库`没有开启慢查询日志`，需要我们手动来设置这个参数。**如果不是调优需要的话，一般不建议启动该参数**，因为开启慢查询日志会或多或少带来一定的性能影响

  慢查询日志支持将日志记录写入文件。

##### 开启慢查询日志参数

**1. 开启slow_query_log**

  默认MySQL不开启慢查询日志，需要手动开启。

```mysql
set global slow_query_log='ON';
```

  然后我们再来查看下慢查询日志是否开启，以及慢查询日志文件的位置：

```mysql
# ON 表示开启
SHOW VARIABLES LIKE '%slow_query_log%';
```

  你能看到这时慢查询分析已经开启，同时文件保存在` /var/lib/mysql/atguigu02-slow.log` 文件中。atguigu02是主机名。

**2. 修改long_query_time阈值**

  接下来我们来看下慢查询的时间阈值设置，使用如下命令：

```mysql
show variables like '%long_query_time%';
```

  这里如果我们想把时间缩短，比如设置为 1 秒，可以这样设置：

```mysql
#测试发现：设置global的方式对当前session的long_query_time失效。对新连接的客户端有效。所以可以一并
#执行下述语句
set global long_query_time = 1;
show global variables like '%long_query_time%';
set long_query_time=1;
show variables like '%long_query_time%'
```

  **补充：配置文件中一并设置参数**

  如下的方式相较于前面的命令行方式，可以看作是永久设置的方式。

  修改`my.cnf`文件，`[mysqld]`下增加或修改参数`long_query_time`、`slow_query_log`和
`slow_query__log_file`后，然后重启MySQL服务器。

```ini
[mysgd]
slow_query_log=ON  #开启慢查询日志的开关
slow_query_log_file=/var/lib/mysql/atguigu-slow.1og  #慢查询日志的目录和文件名信息
long-query-time=3  #设置慢查询的阀值为3秒，超出此设定值的SQL即被记录到慢查询日志
log_output=FILE
```

  如果不指定存储路径，慢查询日志将默认存储到MySOL数据库的数据文件夹下。如果不指定文件名，默认文件名为hostname-slow.log。

##### 查看慢查询数目

  查询当前系统中有多少条慢查询记录

```mysql
SHOW GLOBAL STATUS LIKE '%Slow_queries%';
```

##### 案例演示

**步骤1. 建表**

```mysql
CREATE TABLE `student` (
`id` INT(11) NOT NULL AUTO_INCREMENT,
`stuno` INT NOT NULL ,
`name` VARCHAR(20) DEFAULT NULL,
`age` INT(3) DEFAULT NULL,
`classId` INT(11) DEFAULT NULL,
PRIMARY KEY (`id`)
) ENGINE=INNODB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;
```

**步骤2：设置参数 log_bin_trust_function_creators**

  创建函数，假如报错：

```
This function has none of DETERMINISTIC......
```

  命令开启：允许创建函数设置：

```mysql
set global log_bin_trust_function_creators=1; # 不加global只是当前窗口有效。
```

**步骤3：创建函数**

  随机产生字符串：

```mysql
DELIMITER //
CREATE FUNCTION rand_string(n INT)
RETURNS VARCHAR(255) #该函数会返回一个字符串

BEGIN

    DECLARE chars_str VARCHAR(100) DEFAULT
    'abcdefghijklmnopqrstuvwxyzABCDEFJHIJKLMNOPQRSTUVWXYZ';
    DECLARE return_str VARCHAR(255) DEFAULT '';
    DECLARE i INT DEFAULT 0;
    
    WHILE i < n DO
    
      SET return_str =CONCAT(return_str,SUBSTRING(chars_str,FLOOR(1+RAND()*52),1));

      SET i = i + 1;
    
    END WHILE;
    
    RETURN return_str;

END //
DELIMITER ;

#测试
SELECT rand_string(10)
```

  产生随机数值：

```mysql
DELIMITER //
CREATE FUNCTION rand_num (from_num INT ,to_num INT) RETURNS INT(11)

BEGIN

    DECLARE i INT DEFAULT 0;
    
    SET i = FLOOR(from_num +RAND()*(to_num - from_num+1)) ;
    
    RETURN i;

END //

DELIMITER ;
#测试：
SELECT rand_num(10,100);
```

**步骤4：创建存储过程**

```mysql
DELIMITER //
CREATE PROCEDURE insert_stu1( START INT , max_num INT )

BEGIN

    DECLARE i INT DEFAULT 0;
    
    SET autocommit = 0; #设置手动提交事务
    
    REPEAT #循环
      SET i = i + 1; #赋值
      INSERT INTO student (stuno, NAME ,age ,classId ) VALUES
      ((START+i),rand_string(6),rand_num(10,100),rand_num(10,1000));
      UNTIL i = max_num
    END REPEAT;
    
    COMMIT; #提交事务

END //

DELIMITER ;
```

**步骤5：调用存储过程**

```mysql
#调用刚刚写好的函数, 4000000条记录,从100001号开始
CALL insert_stu1(100001,4000000);
```

##### 测试及分析

**1. 测试**

```mysql
SELECT * FROM student WHERE stuno = 3455655;

SELECT * FROM student WHERE name = 'oQmLUr';
```

  从上面的结果可以看出来，查询学生编号为“3455655”的学生信息花费时间为2.09秒。查询学生姓名为 “oQmLUr”的学生信息花费时间为2.39秒。已经达到了秒的数量级，说明目前查询效率是比较低的，下面分析一下原因。

**2. 分析**

```mysql
show status like 'slow_queries';
```

> > 补充说明：
> >
> > 除了上述变量，控制慢查询日志的还有一个系统变量：min_examined_row_limit。这个变量的意思是，查询
> > `扫描过的最少记录数`。这个变量和查询执行时间，共同组成了判别一个查询是否是慢查询的条件。如果查询
> > 扫描过的记录数大于等于这个变量的值，并且查询执行时间超过long_query_time的值，那么，这个查询就被记录到慢查询日志中；反之，则不被记录到慢查询日志中。
> >
> >   show variables like ‘min%’
> >
> > 这个值默认是0。与long_query_time=10合在一起，表示只要查询的执行时间超过10秒钟，哪怕一个记录也没有扫描过，都要被记录到慢查询日志中。你也可以根据需要，通过修改“my.ini文件，来修改查询时长，或者通过SET指令，用SQL语句修改“min_examined_row_limit”的值。

##### 慢查询日志分析工具：mysqldumpslow

  在生产环境中，如果要手工分析日志，查找、分析SQL，显然是个体力活，MySQL提供了日志分析工具 `mysqldumpslow` 。

  查看mysqldumpslow的帮助信息（这个工具不是在mysql程序下使用的）

```bash
mysqldumpslow --help
```

* mysqldumpslow 命令的具体参数如下： 
* -a: 不将数字抽象成N，字符串抽象成S 
* **-s: 是表示按照何种方式排序：**
  *  c: 访问次数
  *  l: 锁定时间 
  * r: 返回记录
  *  **t: 查询时间** 
  * al:平均锁定时间
  * ar:平均返回记录数
  * at:平均查询时间 （默认方式） 
  * ac:平均查询次数
* **-t: 即为返回前面多少条的数据；** 
* **-g: 后边搭配一个正则匹配模式，大小写不敏感的**

  举例：我们想要按照查询时间排序，查看前五条 SQL 语句，这样写即可：

```bash
mysqldumpslow -s t -t 5 /var/lib/mysql/atguigu01-slow.log
```

**工作常用参考：**

```bash
#得到返回记录集最多的10个SQL
mysqldumpslow -s r -t 10 /var/lib/mysql/atguigu-slow.log

#得到访问次数最多的10个SQL
mysqldumpslow -s c -t 10 /var/lib/mysql/atguigu-slow.log

#得到按照时间排序的前10条里面含有左连接的查询语句
mysqldumpslow -s t -t 10 -g "left join" /var/lib/mysql/atguigu-slow.log

#另外建议在使用这些命令时结合 | 和more 使用 ，否则有可能出现爆屏情况
mysqldumpslow -s r -t 10 /var/lib/mysql/atguigu-slow.log | more
```

##### 关闭慢查询日志

  MySQL服务器停止慢查询日志功能有两种方法：

  **方式1：永久性方式**

```ini
[mysqld]
slow_query_log=OFF
```

  或者，把slow_query_log一项注释掉 或 删除

```ini
[mysqld]
#slow_query_log =OFF
```

  重启MySQL服务，执行如下语句查询慢日志功能。

```mysql
SHOW VARIABLES LIKE '%slow%'; #查询慢查询日志所在目录
SHOW VARIABLES LIKE '%long_query_time%'; #查询超时时长
```

  **方式2：临时性方式**

  使用SET语句来设置。 

（1）停止MySQL慢查询日志功能，具体SQL语句如下。

```mysql
SET GLOBAL slow_query_log=off;
```

（2）**重启MySQL服务**，使用SHOW语句查询慢查询日志功能信息，具体SQL语句如下

```mysql
SHOW VARIABLES LIKE '%slow%';
#以及
SHOW VARIABLES LIKE '%long_query_time%';
```

##### 删除慢查询日志

  使用SHOW语句显示慢查询日志信息，具体SOL语句如下

```mysql
SHOW VARIABLES LIKE 'slow_query_log%';
```

  从执行结果可以看出，慢查询日志的目录默认为MySOL的数据目录，在该目录下`手动删除慢查询日志文件`即可。

  使用命令`mysqladmin flush-logs`来重新生成查询日志文件，具体命令如下，执行完毕会在数据目录下重新生成慢查询日志文件。

```bash
mysqladmin -uroot -p flush-logs slow;
```

> > 提示
> >
> > 慢查询日志都是使用`mysqladmin flush -logs`命令来删除重建的。使用时一定要注意，一旦执行了这个命令，慢
> > 查询日志都只存在新的日志文件中，如果需要旧的查询日志，就必须事先备份。

#### 查看 SQL 执行成本：SHOW PROFILE

  Show Profile是MySQL提供的可以用来分析当前会话中SQL都做了什么、执行的资源消耗情况的工具，可用于sql调优的测量。`默认情况下处于关闭状态`，并保存最近15次的运行结果。

  我们可以在会话级别开启这个功能。

  查看是否开启 PROFILE：

```mysql
show variables like 'profiling';
```

  通过设置 profiling='ON’ 来开启 show profile：

```mysql
set profiling = 'ON';
```

  然后执行相关的查询语句。接着看下当前会话都有哪些 profiles，使用下面这条命令：

```mysql
show profiles;
```

  你能看到当前会话一共有 2 个查询。如果我们想要查看最近一次查询的开销，可以使用：

```mysql
show profile;
```

  我们也可以查看指定的Query ID的开销，比如`show profile for query 2`查询结果是一样的。在SHOW
 PROFILE中我们可以查看不同部分的开销，比如cpu、block.io等：

```mysql
show profile cpu, block io for query2；
```

  通过上面的结果，我们可以弄清楚每一步骤的耗时，以及在不同部分，比如CPU、block.io的执行时间，这样我们就可以判断出来SQL到底慢在哪里。

**show profile的常用查询参数：** 

* ① ALL：显示所有的开销信息。 
* ② BLOCK IO：显示块IO开销。 
* ③ CONTEXT SWITCHES：上下文切换开销。 
* ④ CPU：显示CPU开销信息。 
* ⑤ IPC：显示发送和接收开销信息。 
* ⑥ MEMORY：显示内存开销信息。 
* ⑦ PAGE FAULTS：显示页面错误开销信息。 
* ⑧ SOURCE：显示和Source_function，Source_file， Source_line相关的开销信息。 
* ⑨ SWAPS：显示交换次数开销信息。

**日常开发需注意的结论：**

* `converting HEAP to MyISAM`：查询结果太大，内存不够，数据往磁盘上搬了。
* `Creating tmp table`：创建临时表。先拷贝数据到临时表，用完后再删除临时表。
* `Copying to tmp table on disk`：把内存中临时表复制到磁盘上，警惕！
* `locked.`

  如果在show profile诊断结果中出现了以上4条结果中的任何一条，则sql语句需要优化。

**注意：**

  不过SHOW PROFILE命令将被弃用，我们可以从information_schema中的profiling数据表进行查看。

#### 分析查询语句：EXPLAIN

##### 概述

  **定位了查询慢的SQL之后，我们就可以使用EXPLAIN或DESCRIBE工具做针对性的分析查询语句。**DESCRIBE语句的使用方法与EXPLAIN语句是一样的，并且分析结果也是一样的。

  MySQL中有专门负责优化SELECT语句的优化器模块，主要功能：通过计算分析系统中收集到的统计信息，为客户端请求的Query提供它认为最优的`执行计划`（他认为最优的数据检索方式，但不见得是DBA认为是最优的，这部分最耗费时间）。

  这个执行计划展示了接下来具体执行查询的方式，比如多表连接的顺序是什么，对于每个表采用什么访问方法来具体执行查询等等。MySQL为我们提供了EXPLAIN语句来帮助我们查看某个查询语句的具体执行计划，大家看懂
EXPLAIN语句的各个输出项，可以有针对性的提升我们查询语句的性能。

**1.能做什么？**

* 表的读取顺序
* 数据读取操作的操作类型
* 哪些索引可以使用
* **哪些索引被实际使用**
* 表之间的引用
* **每张表有多少行被优化器查询**

**2. 官网介绍**

- https://dev.mysql.com/doc/refman/5.7/en/explain-output.html
- https://dev.mysql.com/doc/refman/8.0/en/explain-output.html

**3. 版本情况**

* MySQL 5.6.3以前只能 `EXPLAIN SELECT` ；MYSQL 5.6.3以后就可以` EXPLAIN SELECT，UPDATE， DELETE`
* 在5.7以前的版本中，想要显示` partitions` 需要使用` explain partitions `命令；想要显示` filtered `需要使用 `explain extended` 命令。在5.7版本后，默认explain直接显示partitions和 filtered中的信息。

##### 基本语法

  EXPLAIN 或 DESCRIBE语句的语法形式如下：

```mysql
EXPLAIN SELECT select_options
或者
DESCRIBE SELECT select_options
```

  如果我们想看看某个查询的执行计划的话，可以在具体的查询语句前边加一个 EXPLAIN ，就像这样：

```mysql
EXPLAIN SELECT 1;
```

  输出的上述信息就是所谓的`执行计划`。在这个执行计划的辅助下，我们需要知道应该怎样改进自己的查询语句以使查询执行起来更高效。其实除了以`SELECT`开头的查询语句，其余的`DELETE、INSERT、REPLACE`以及
`UPDATE`语句等都可以加上`EXPLAIN`，用来查看这些语句的执行计划，只是平时我们对`SELECT`语句更感兴趣。

  注意：执行EXPLAIN时并没有真正的执行该后面的语句，因此可以安全的查看执行计划。

  EXPLAIN 语句输出的各个列的作用如下：

| 列名          | 描述                                                    |
| ------------- | ------------------------------------------------------- |
| id            | 在一个大的查询语句中每个SELECT关键字都对应一个 唯一的id |
| select_type   | SELECT关键字对应的那个查询的类型                        |
| table         | 表名                                                    |
| partitions    | 匹配的分区信息                                          |
| type          | 针对单表的访问方法                                      |
| possible_keys | 可能用到的索引                                          |
| key           | 实际上使用的索引                                        |
| key_len       | 实际使用到的索引长度                                    |
| ref           | 当使用索引列等值查询时，与索引列进行等值匹配的对象信息  |
| rows          | 预估的需要读取的记录条数                                |
| filtered      | 某个表经过搜索条件过滤后剩余记录条数的百分比            |
| Extra         | 一些额外的信息                                          |

- 执行 `EXPLAIN SELECT、EXPLAIN DELETE、EXPLAIN UPDATE` 语句并不会真正的执行SQL语句，只是查看执行计划而已。
- 更多关注的是 `EXPLAIN SELECT`

##### 数据准备

**1. 建表**

```mysql
CREATE TABLE s1 (
    id INT AUTO_INCREMENT,
    key1 VARCHAR(100),
    key2 INT,
    key3 VARCHAR(100),
    key_part1 VARCHAR(100),
    key_part2 VARCHAR(100),
    key_part3 VARCHAR(100),
    common_field VARCHAR(100),
    PRIMARY KEY (id),
    INDEX idx_key1 (key1),
    UNIQUE INDEX idx_key2 (key2),
    INDEX idx_key3 (key3),
    INDEX idx_key_part(key_part1, key_part2, key_part3)
) ENGINE=INNODB CHARSET=utf8;
```

```mysql
CREATE TABLE s2 (
    id INT AUTO_INCREMENT,
    key1 VARCHAR(100),
    key2 INT,
    key3 VARCHAR(100),
    key_part1 VARCHAR(100),
    key_part2 VARCHAR(100),
    key_part3 VARCHAR(100),
    common_field VARCHAR(100),
    PRIMARY KEY (id),
    INDEX idx_key1 (key1),
    UNIQUE INDEX idx_key2 (key2),
    INDEX idx_key3 (key3),
    INDEX idx_key_part(key_part1, key_part2, key_part3)
) ENGINE=INNODB CHARSET=utf8;
```

**2. 设置参数 log_bin_trust_function_creators**

创建函数，假如报错，需开启如下命令：允许创建函数设置：

```mysql
set global log_bin_trust_function_creators=1; # 不加global只是当前窗口有效。
```

**3. 创建函数**

```mysql
DELIMITER //

CREATE FUNCTION rand_string1(n INT)
RETURNS VARCHAR(255) #该函数会返回一个字符串

BEGIN

    DECLARE chars_str VARCHAR(100) DEFAULT
    'abcdefghijklmnopqrstuvwxyzABCDEFJHIJKLMNOPQRSTUVWXYZ';
    DECLARE return_str VARCHAR(255) DEFAULT '';
    DECLARE i INT DEFAULT 0;
    
    WHILE i < n DO
      SET return_str =CONCAT(return_str,SUBSTRING(chars_str,FLOOR(1+RAND()*52),1));
      SET i = i + 1;
    END WHILE;
    
    RETURN return_str;

END //

DELIMITER ;
```

**4. 创建存储过程**

  创建往s1表中插入数据的存储过程：

```mysql
DELIMITER //
CREATE PROCEDURE insert_s1 (IN min_num INT (10),IN max_num INT (10))

BEGIN

  DECLARE i INT DEFAULT 0;
  
  SET autocommit = 0;
  REPEAT
  SET i = i + 1;
  INSERT INTO s1 VALUES(
  (min_num + i),
  rand_string1(6),
  (min_num + 30 * i + 5),
  rand_string1(6),
  rand_string1(10),
  rand_string1(5),
  rand_string1(10),
  rand_string1(10));
  UNTIL i = max_num
  END REPEAT;
  COMMIT;

END //

DELIMITER ;
```

  创建往s2表中插入数据的存储过程：

```mysql
DELIMITER //
CREATE PROCEDURE insert_s2 (IN min_num INT (10),IN max_num INT (10))

BEGIN

  DECLARE i INT DEFAULT 0;
  
  SET autocommit = 0;
  REPEAT
  SET i = i + 1;
  INSERT INTO s2 VALUES(
  (min_num + i),
  rand_string1(6),
  (min_num + 30 * i + 5),
  rand_string1(6),
  rand_string1(10),
  rand_string1(5),
  rand_string1(10),
  rand_string1(10));
  UNTIL i = max_num
  END REPEAT;
  COMMIT;
  
END //

DELIMITER ;
```

**5. 调用存储过程**

  s1表数据的添加：加入1万条记录：

```mysql
CALL insert_s1(10001,10000);
```

  s2表数据的添加：加入1万条记录：

```mysql
CALL insert_s2(10001,10000);
```

##### EXPLAIN各列作用

###### 1. table

  不论我们的查询语句有多复杂，里边儿`包含了多少个表` ，到最后也是需要对每个表进行 `单表访问` 的，所 以MySQL规定**EXPLAIN语句输出的每条记录都对应着某个单表的访问方法**，该条记录的table列代表着该 表的表名（有时不是真实的表名字，可能是简称）。

```mysql
#1. table：表名
#查询的每一行记录都对应着一个单表
EXPLAIN SELECT * FROM s1;

#s1:驱动表  s2:被驱动表
EXPLAIN SELECT * FROM s1 INNER JOIN s2;
```

###### 2. id

  我们写的查询语句一般都以 SELECT 关键字开头，比较简单的查询语句里只有一个 SELECT 关键字，比 如下边这个查询语句：

```mysql
SELECT * FROM s1 WHERE key1 = 'a';
```

  稍微复杂一点的连接查询中也只有一个 SELECT 关键字，比如：

```mysql
SELECT * FROM s1 INNER JOIN s2
ON s1.key1 = s2.key1
WHERE s1.common_field = 'a';
```

**小结**

* id如果相同，可以认为是一组，从上往下顺序执行 
* 在所有组中，id值越大，优先级越高，越先执行 
* 关注点：id号每个号码，表示一趟独立的查询, 一个sql的查询趟数越少越好

###### 3. select_type

  一条大的查询语句里边可以包含若干个SELECT关键字，`每个SELECT关键字代表着一个小的查询语句`，而每个
SELECT关键字的FROM子句中都可以包含若干张表（这些表用来做连接查询），`每一张表都对应着执行计划输出中的一条记录`，对于在同一个SELECT关键字中的表来说，它们的id值是相同的。

  MySQL为每一个SELECT关键字代表的小查询都定义了一个称之为select_type的属性，意思是我们只要知道了
某个小查询的select-type属性，就知道了这个小查询在整个大查询中扮演了一个什么角色。

| 名称                 | 描述                                                         |
| -------------------- | ------------------------------------------------------------ |
| SIMPLE               | 简单的SELECT（不使用UNION或子查询）                          |
| PRIMARY              | 最外层的SELECT                                               |
| UNION                | UNION中的第二条或以后的SELECT语句                            |
| UNION RESULT         | UNION的结果                                                  |
| SUBQUERY             | 子查询中的第一个SELECT                                       |
| DEPENDENT SUBQUERY   | 子查询中的第一个SELECT，取决于外部查询                       |
| DEPENDENT UNION      | UNION中的第二条或以后的SELECT语句，取决于外部查询            |
| DERIVED              | 衍生表                                                       |
| MATERIALIZED         | 物化子查询                                                   |
| UNCACHEABLE SUBQUERY | 一个子查询，其结果不能被缓存，必须对外层查询的每一行进行重新评估，的每一行重新评估。 |
| UNCACHEABLE UNION    | UNION中的第二个或以后的选择，属于不可缓存的子查询(见不可缓存的子查询) |

  具体分析如下：

* SIMPLE

  ```mysql
   # 查询语句中不包含`UNION`或者子查询的查询都算作是`SIMPLE`类型
   EXPLAIN SELECT * FROM s1;
   
   
   #连接查询也算是`SIMPLE`类型
   EXPLAIN SELECT * FROM s1 INNER JOIN s2;
  ```

* PRIMARY

  ```mysql
   #对于包含`UNION`或者`UNION ALL`或者子查询的大查询来说，它是由几个小查询组成的，其中最左边的那个
   #查询的`select_type`值就是`PRIMARY`
   
   # s1 为 PAIMARY
   EXPLAIN SELECT * FROM s1 UNION SELECT * FROM s2;
    
   # s1 为 PAIMARY
   EXPLAIN SELECT * FROM s1 UNION ALL SELECT * FROM s2;
   
   # s1 为 PAIMARY
   EXPLAIN SELECT * FROM s1 WHERE key1 IN (SELECT key1 FROM s2) OR key3 = 'a';
  ```

* UNION

  ```mysql
   #对于包含`UNION`或者`UNION ALL`的大查询来说，它是由几个小查询组成的，其中除了最左边的那个小查询
   #以外，其余的小查询的`select_type`值就是`UNION`
   
   # s2 为UNION
   EXPLAIN SELECT * FROM s1 UNION SELECT * FROM s2;
   
   # s2 为UNION
   EXPLAIN SELECT * FROM s1 UNION ALL SELECT * FROM s2;
  ```

* UNION RESULT 

  ```mysql
   #`MySQL`选择使用临时表来完成`UNION`查询的去重工作，针对该临时表的查询的`select_type`就是
   #`UNION RESULT`
   # 有个临时表
   EXPLAIN SELECT * FROM s1 UNION SELECT * FROM s2;
   
   # 无临时表
   EXPLAIN SELECT * FROM s1 UNION ALL SELECT * FROM s2;
  ```

* SUBQUERY

  ```mysql
  #如果包含子查询的查询语句不能够转为对应的`semi-join`的形式，并且该子查询是不相关子查询。
  #该子查询的第一个`SELECT`关键字代表的那个查询的`select_type`就是`SUBQUERY`
  # s2 为 SUBQUERY
  EXPLAIN SELECT * FROM s1 WHERE key1 IN (SELECT key1 FROM s2) OR key3 = 'a';
  ```

* DEPENDENT SUBQUERY

  ```mysql
   #如果包含子查询的查询语句不能够转为对应的`semi-join`的形式，并且该子查询是相关子查询，
   #则该子查询的第一个`SELECT`关键字代表的那个查询的`select_type`就是`DEPENDENT SUBQUERY`
   
   # s2 为 DEPENDENT SUBQUERY
   EXPLAIN SELECT * FROM s1 
   WHERE key1 IN (SELECT key1 FROM s2 WHERE s1.key2 = s2.key2) OR key3 = 'a';
   #注意的是，select_type为`DEPENDENT SUBQUERY`的查询可能会被执行多次。
  ```

* DEPENDENT UNION

  ```mysql
   #在包含`UNION`或者`UNION ALL`的大查询中，如果各个小查询都依赖于外层查询的话，那除了
   #最左边的那个小查询之外，其余的小查询的`select_type`的值就是`DEPENDENT UNION`。
   # 子查询使用外部的表和UNION
   
   # 会有4条记录，其中第3条为 s1 是 DEPENDENT UNION
   EXPLAIN SELECT * FROM s1 
   WHERE key1 IN 
   (SELECT key1 FROM s2 WHERE key1 = 'a' UNION SELECT key1 FROM s1 WHERE key1 = 'b');
  ```

* DERIVED

  ```mysql
   #对于包含`派生表`的查询，该派生表对应的子查询的`select_type`就是`DERIVED`
   EXPLAIN SELECT * 
   FROM (SELECT key1, COUNT(*) AS c FROM s1 GROUP BY key1) AS derived_s1 WHERE c > 1;
  ```

* MATERIALIZED

  ```mysql
   #当查询优化器在执行包含子查询的语句时，选择将子查询物化之后与外层查询进行连接查询时，
   #该子查询对应的`select_type`属性就是`MATERIALIZED`
   
   EXPLAIN SELECT * FROM s1 WHERE key1 IN (SELECT key1 FROM s2); #子查询被转为了物化表
  ```

###### partitions

  代表分区表中的命中情况，非处区表，该项为NULL。一般情况下我们的查询语句的执行计划的partitions
列的值都是NULL。

  https://dev.mysql.com/doc/refman/5.7/en/alter-table-partition-operations.html

  如果想详细了解，可以如下方式测试。创建分区表：

```mysql
-- 创建分区表，
-- 按照id分区，id<100 p0分区，其他p1分区
CREATE TABLE user_partitions (id INT auto_increment,
  NAME VARCHAR(12),PRIMARY KEY(id))
  PARTITION BY RANGE(id)(
    PARTITION p0 VALUES less than(100),
    PARTITION p1 VALUES less than MAXVALUE
);
```

```mysql
DESC SELECT * FROM user_partitions WHERE id>200;
```

  查询id大于200（200>100，p1分区）的记录，查看执行计划，partitions是p1，符合我们的分区规则

###### type ☆

  执行计划的一条记录就代表着MySQL对某个表的`执行查询时的访间方法`，又称“访问类型”，其中的type列就表明
了这个访问方法是啥，是较为重要的一个指标。比如，看到type列的值是ref，表明MySQL即将使用ref访问
方法来执行对s1表的查询。

  完整的访问方法如下： system ， const ， eq_ref ， ref ， fulltext ， ref_or_null ， index_merge ， unique_subquery ， index_subquery ， range ， index ， ALL 。

* system

  ```mysql
   #当表中`只有一条记录`并且该表使用的存储引擎的统计数据是精确的，比如MyISAM、Memory，
   #那么对该表的访问方法就是`system`。
   CREATE TABLE t(i INT) ENGINE=MYISAM;
   INSERT INTO t VALUES(1);
   
   # 结果为 system
   # 如果有 2 条以上（包括 2条 的记录）则type为ALL
   EXPLAIN SELECT * FROM t;
   
   #换成InnoDB
   CREATE TABLE tt(i INT) ENGINE=INNODB;
   INSERT INTO tt VALUES(1);
   
   # 结果为 ALL
   EXPLAIN SELECT * FROM tt;
  ```

* const

  ```mysql
   #当我们根据主键或者唯一(UNION)二级索引列与常数进行等值匹配时，对单表的访问方法就是`const`
   EXPLAIN SELECT * FROM s1 WHERE id = 10005;
   
   EXPLAIN SELECT * FROM s1 WHERE key2 = 10066;
  ```

* eq_ref

  ```mysql
   #在连接查询时，如果被驱动表是通过主键或者唯一(UNION)二级索引列等值匹配的方式进行访问的
   #（如果该主键或者唯一二级索引是联合索引的话，所有的索引列都必须进行等值比较），则
   #对该被驱动表的访问方法就是`eq_ref`
   EXPLAIN SELECT * FROM s1 INNER JOIN s2 ON s1.id = s2.id;
  ```

* ref

  ```mysql
   #当通过普通的二级索引列与常量进行等值匹配时来查询某个表，那么对该表的访问方法就可能是`ref`
   EXPLAIN SELECT * FROM s1 WHERE key1 = 'a';
  ```

* ref_or_null

  ```mysql
   #当对普通二级索引进行等值匹配查询，该索引列的值也可以是`NULL`值时，那么对该表的访问方法
   #就可能是`ref_or_null`
   EXPLAIN SELECT * FROM s1 WHERE key1 = 'a' OR key1 IS NULL;
  ```

* index_merge

  ```mysql
   #单表访问方法时在某些场景下可以使用`Intersection`、`Union`、
   #`Sort-Union`这三种索引合并的方式来执行查询
   # key1 和 key3 都是单列索引，索引就将2个索引联合起来，作为一个组合索引
   EXPLAIN SELECT * FROM s1 WHERE key1 = 'a' OR key3 = 'a';
  ```

* unique_subquery

  ```mysql
   #`unique_subquery`是针对在一些包含`IN`子查询的查询语句中，如果查询优化器决定将`IN`子查询
   #转换为`EXISTS`子查询，而且子查询可以使用到主键进行等值匹配的话，那么该子查询执行计划的`type`
   #列的值就是`unique_subquery`
   EXPLAIN SELECT * FROM s1 
   WHERE key2 IN (SELECT id FROM s2 WHERE s1.key1 = s2.key1) OR key3 = 'a';
  ```

* range

  ```mysql
   #如果使用索引获取某些`范围区间`的记录，那么就可能使用到`range`访问方法
   EXPLAIN SELECT * FROM s1 WHERE key1 IN ('a', 'b', 'c');
   
   #同上
   EXPLAIN SELECT * FROM s1 WHERE key1 > 'a' AND key1 < 'b';
  ```

* index

  ```mysql
   #当我们可以使用索引覆盖，但需要扫描全部的索引记录时，该表的访问方法就是`index`
   # 由于key_part2和key_part3是联合索引的一部分，所以用到了联合索引
   EXPLAIN SELECT key_part2 FROM s1 WHERE key_part3 = 'a';
  ```

* ALL

  ```mysql
   #最熟悉的全表扫描
   EXPLAIN SELECT * FROM s1;
  ```

* fulltext

  全文索引

* index_subquery

  ```mysql
  EXPLAIN SELECT * FROM s1 WHERE common_field IN (SELECT key3 FROM s2 where
  s1.key1 = s2.key1) OR key3 = 'a';
  ```

**小结**： 结果值从最好到最坏依次是： **system > const > eq_ref > ref > fulltext > ref_or_null > index_merge > unique_subquery > index_subquery > range > index > ALL** 其中比较重要的几个提取出来（system 、 const 、 eq_ref 、ref 、 range 、 index 、 ALL）。SQL 性能优化的目标：至少要达到 range 级别，要求是 ref 级别，最好是 consts级别。（阿里巴巴 开发手册要求）。

###### possible_keys和key

  在EXPLAIN语句输出的执行计划中，possible_keys列表示在某个查询语句中，对某个表执行`单表查询时可能用到的索引`有哪些。一般查询涉及到的字段上若存在索引，则该索引将被列出，但不一定被查询使用。key列表示`实际用到的索引`有哪些，如果为NULL，则没有使用索引。比方说下边这个查询：

```mysql
 EXPLAIN SELECT * FROM s1 WHERE key1 > 'z' AND key3 = 'a';
```

  有时候possible_key为null，但key是有值的，这是因为你写的查询虽然没有用到索引，但是MySQL的优化器会将你的查询语句优化，优化之后的语句如果有用到索引，那么key是有值的。

###### key_len ☆

  实际使用到的索引长度(即：字节数)，主要针对于联合索引
帮你检查`是否充分的利用上了索引`，`值越大越好`，有一定的参考意义，主要针对于联合索引。

```mysql
 # 4字节，因为int类型占4字节
 EXPLAIN SELECT * FROM s1 WHERE id = 10005;
 
 # 5字节，int类型为4字节，null包含1字节，加起来5字节
 EXPLAIN SELECT * FROM s1 WHERE key2 = 10126;
 
 # 303字节，key1是VARCHAR(100)，一个字符占3字节，加上null占1字节，变长占2字节，加起来303字节
 EXPLAIN SELECT * FROM s1 WHERE key1 = 'a';
 
 # 303 字节
 EXPLAIN SELECT * FROM s1 WHERE key_part1 = 'a';

 # 606 字节
 EXPLAIN SELECT * FROM s1 WHERE key_part1 = 'a' AND key_part2 = 'b';
 
 # 909 字节
 EXPLAIN SELECT * FROM s1 WHERE key_part1 = 'a' AND key_part2 = 'b' AND key_part3 = 'c';
```

###### ref

  当使用索引列等值查询时，与索引列进行等值匹配的对象信息。

```mysql
# const，表示等值匹配为常量
EXPLAIN SELECT * FROM s1 WHERE key1 = 'a';
 
# 数据库名.表名.列名，表示等值匹配为 某张表的某个列值
EXPLAIN SELECT * FROM s1 INNER JOIN s2 ON s1.id = s2.id;
 
# func，表示等值匹配为 函数
EXPLAIN SELECT * FROM s1 INNER JOIN s2 ON s2.key1 = UPPER(s1.key1);
```

###### rows

  预估的需要读取的记录条数，值越小越好

```mysql
# 预估为 382 条记录
EXPLAIN SELECT * FROM s1 WHERE key1 > 'z';

# 实际为 382
SELECT * FROM s1 WHERE key1 > 'z';
```

###### filtered

  某个表经过搜索条件过滤后剩余记录条数的百分比，越高越好

```mysql
 #如果使用的是索引执行的单表扫描，那么计算时需要估计出满足除使用
 #到对应索引的搜索条件外的其他搜索条件的记录有多少条。
 EXPLAIN SELECT * FROM s1 WHERE key1 > 'z' AND common_field = 'a';
 
 
 #对于单表查询来说，这个filtered列的值没什么意义，我们`更关注在连接查询
 #中驱动表对应的执行计划记录的filtered值`，它决定了被驱动表要执行的次数(即：rows * filtered)
 EXPLAIN SELECT * FROM s1 INNER JOIN s2 ON s1.key1 = s2.key1 WHERE s1.common_field = 'a';
```

###### Extra

  一些额外的信息，更准确的理解MySQL到底将如何执行给定的查询语句。

```mysql
 #当查询语句的没有`FROM`子句时将会提示该额外信息
 EXPLAIN SELECT 1;
 
 #查询语句的`WHERE`子句永远为`FALSE`时将会提示该额外信息，Impossible WHERE
 EXPLAIN SELECT * FROM s1 WHERE 1 != 1;
 
 #当我们使用全表扫描来执行对某个表的查询，并且该语句的`WHERE`
 #子句中有针对该表的搜索条件时，在`Extra`列中会提示上述额外信息。
 # Using where
 EXPLAIN SELECT * FROM s1 WHERE common_field = 'a';
 
 #当使用索引访问来执行对某个表的查询，并且该语句的`WHERE`子句中
 #有除了该索引包含的列之外的其他搜索条件时，在`Extra`列中也会提示上述额外信息。
 # Using where
 EXPLAIN SELECT * FROM s1 WHERE key1 = 'a' AND common_field = 'a';
 
 #当查询列表处有`MIN`或者`MAX`聚合函数，但是并没有符合`WHERE`子句中
 #的搜索条件的记录时，将会提示该额外信息
 # No matching min/max row
 EXPLAIN SELECT MIN(key1) FROM s1 WHERE key1 = 'abcdefg';
 # Select table optimized way
 EXPLAIN SELECT MIN(key1) FROM s1 WHERE key1 = 'NlPros'; #NlPros 是 s1表中key1字段真实存在的数据
 
 #当我们的查询列表以及搜索条件中只包含属于某个索引的列，也就是在可以
 #使用覆盖索引的情况下，在`Extra`列将会提示该额外信息。比方说下边这个查询中只
 #需要用到`idx_key1`而不需要回表操作：
 # Using index
 EXPLAIN SELECT key1,id FROM s1 WHERE key1 = 'a';
 
 #有些搜索条件中虽然出现了索引列，但却不能使用到索引
 #Using index condition
 #索引条件下推
 EXPLAIN SELECT * FROM s1 WHERE key1 > 'z' AND key1 LIKE '%a';
 
 #在连接查询执行过程中，当被驱动表不能有效的利用索引加快访问速度，MySQL一般会为
 #其分配一块名叫`join buffer`的内存块来加快查询速度，也就是我们所讲的`基于块的嵌套循环算法`
 # Using where；Using join buffer（hash join）
 EXPLAIN SELECT * FROM s1 INNER JOIN s2 ON s1.common_field = s2.common_field;
 
 #当我们使用左（外）连接时，如果`WHERE`子句中包含要求被驱动表的某个列等于`NULL`值的搜索条件，
 #而且那个列又是不允许存储`NULL`值的，那么在该表的执行计划的Extra列就会提示`Not exists`额外信息
 #  Using where； NOT existe
 EXPLAIN SELECT * FROM s1 LEFT JOIN s2 ON s1.key1 = s2.key1 WHERE s2.id IS NULL;
 
 #如果执行计划的`Extra`列出现了`Using intersect(...)`提示，说明准备使用`Intersect`索引
 #合并的方式执行查询，括号中的`...`表示需要进行索引合并的索引名称；
 #如果出现了`Using union(...)`提示，说明准备使用`Union`索引合并的方式执行查询；
 #出现了`Using sort_union(...)`提示，说明准备使用`Sort-Union`索引合并的方式执行查询。
 # Using union(idx_key1, idx_key2); Using where
 EXPLAIN SELECT * FROM s1 WHERE key1 = 'a' OR key3 = 'a';
 
 #当我们的`LIMIT`子句的参数为`0`时，表示压根儿不打算从表中读出任何记录，将会提示该额外信息
 # Zero limit
 EXPLAIN SELECT * FROM s1 LIMIT 0;
 
 #有一些情况下对结果集中的记录进行排序是可以使用到索引的。
 #比如：
 # null
 EXPLAIN SELECT * FROM s1 ORDER BY key1 LIMIT 10;
 
 #很多情况下排序操作无法使用到索引，只能在内存中（记录较少的时候）或者磁盘中（记录较多的时候）
 #进行排序，MySQL把这种在内存中或者磁盘上进行排序的方式统称为文件排序（英文名：`filesort`）。
 #如果某个查询需要使用文件排序的方式执行查询，就会在执行计划的`Extra`列中显示`Using filesort`提示
 # Using filesort
 EXPLAIN SELECT * FROM s1 ORDER BY common_field LIMIT 10;
 
 #在许多查询的执行过程中，MySQL可能会借助临时表来完成一些功能，比如去重、排序之类的，比如我们
 #在执行许多包含`DISTINCT`、`GROUP BY`、`UNION`等子句的查询过程中，如果不能有效利用索引来完成
 #查询，MySQL很有可能寻求通过建立内部的临时表来执行查询。如果查询中使用到了内部的临时表，在执行
 #计划的`Extra`列将会显示`Using temporary`提示
 # Using temporary
 EXPLAIN SELECT DISTINCT common_field FROM s1;
 # Using temporary
 EXPLAIN SELECT common_field, COUNT(*) AS amount FROM s1 GROUP BY common_field;
 # Using index
 #EXPLAIN SELECT DISTINCT key1 FROM s1;
 
 #执行计划中出现`Using temporary`并不是一个好的征兆，因为建立与维护临时表要付出很大成本的，所以
 #我们`最好能使用索引来替代掉使用临时表`。比如：扫描指定的索引idx_key1即可
 # Using index
 EXPLAIN SELECT key1, COUNT(*) AS amount FROM s1 GROUP BY key1;
 
 #json格式的explain
EXPLAIN FORMAT=JSON SELECT * FROM s1 INNER JOIN s2 ON s1.key1 = s2.key2 
WHERE s1.common_field = 'a';
```

* Using index

  当我们的查询列表以及搜索条件中只包含属于某个索引的列，也就是在可以使用索引覆盖的情况下，在
  Extra列将会提示该额外信息。比方说下边这个查询中只需要用到idx_key1而不需要回表操作：

  ```mysql
  EXPLAIN SELECT key1,id FROM s1 WHERE key1 = 'a';
  ```

* Using index condition

  有些搜索条件中虽然出现了索引列，但却不能使用到索引，比如下边这个查询

  ```mysql
   EXPLAIN SELECT * FROM s1 WHERE key1 > 'z' AND key1 LIKE '%a';
  ```

  其中的key1>z可以使用到索引，但是key1 LIKE ‘%a’却无法使用到索引，在以前版本的MySQL中
  是按照下边步骤来执行这个查询的

  * 先根据key1>‘z’这个条件，从二级索引idx_key1中获取到对应的二级索引记录
  * 根据上一步骤得到的二级索引记录中的主键值进行回表，找到完整的用户记录再检测该记录是否符合
    key1 LIKE “%a”这个条件，将符合条件的记录加入到最后的结果集

  但是虽然key1 LIKE ‘%a’不能组成范围区间参与range访问方法的执行，但这个条件毕竟只涉及到了
  key1列，所以MySQL把上边的步骤改进了一下：

  * 先根据key1>‘z’这个条件，定位到二级索引idx_key1中对应的二级索引记录
  * 对于指定的二级索引记录，先不着急回表，而是先检测一下该记录是否满足key1 LIKE “%a”这个条件
    如果这个条件不满足，则该二级索引记录压根儿就没必要回表
  * 对于满足key1 LIKE ‘%a’这个条件的二级索引记录执行回表操作

  我们说回表操作其实是一个`随机I/O`，比较耗时，所以上述修改虽然只改进了一点点，但是可以省去好多回表操作的成本。MySQL把他们的这个改进称之为索引条件下推（英文名：Index Condition Push down）。

  如果在查询语句的执行过程中将要使用索引条件下推这个特性，在Extra列中将会显示Using index
  condition

###### 小结

* EXPLAIN不考虑各种Cache
* EXPLAIN不能显示MySQL在执行查询时所作的优化工作
* EXPLAIN不会告诉你关于触发器、存储过程的信息或用户自定义函数对查询的影响情况
* 部分统计信息是估算的，并非精确值

#### EXPLAIN的进一步使用

##### EXPLAIN四种输出格式

  这里谈谈EXPLAIN的输出格式。EXPLAIN可以输出四种格式： `传统格式` ， `JSON格式` ，` TREE格式` 以及 `可视化输出` 。用户可以根据需要选择适用于自己的格式。

###### 传统格式

  传统格式简单明了，输出是一个表格形式，概要说明查询计划。

```mysql
EXPLAIN SELECT s1.key1, s2.key1 FROM s1 LEFT JOIN s2 ON s1.key1 = s2.key1 WHERE
s2.common_field IS NOT NULL;
```

###### JSON格式

  第1种格式中介绍的EXPLAIN语句输出中缺少了一个衡量执行计划好坏的重要属性一一`成本`。而JSON格式是四种格式里面输出`信息最详尽`的格式，里面包含了执行的成本信息。

* JSON格式：在EXPLAIN单词和真正的查询语句中间加上`FORMAT=JSON`。

  ```mysql
  EXPLAIN FORMAT=JSON SELECT ...
  ```

* EXPLAIN的Column与JSON的对应关系：（来源于MySQL5.7文档）

  | Column       | JSON Name    | Meaning                                        |
  | ------------ | ------------ | ---------------------------------------------- |
  | id           | select_id    | The SELECT identifier                          |
  | select_type  | None         | The SELECT type                                |
  | table        | table_name   | The table for the output row                   |
  | partitions   | partitions   | The matching partitions                        |
  | type         | access_type  | The join type                                  |
  | possible_key | possible_key | The possible indexes to choose                 |
  | Key          | Key          | The index actually chosen                      |
  | key_len      | key_length   | The length of the chosen key                   |
  | ref          | ref          | The columns compared to the index              |
  | rows         | rows         | Estimate of rows to be examined                |
  | filtered     | filtered     | Percentage of rows filtered by table condition |
  | Extra        | None         | Additional information                         |

  ```json
  "cost_info": {
  "read_cost": "1840.84",
  "eval_cost": "193.76",
  "prefix_cost": "2034.60",
  "data_read_per_join": "1M"
  }
  ```

* read_cost 是由下边这两部分组成的：

  * IO 成本 
  * 检测 rows × (1 - filter) 条记录的 CPU 成本

  > > 小贴士： rows和filter都是我们前边介绍执行计划的输出列，在JSON格式的执行计划中，rows 相当于rows_examined_per_scan，filtered名称不变。

* eval_cost 是这样计算的： 

  检测 rows × filter 条记录的成本。 

* prefix_cost 就是单独查询 s1 表的成本，也就是： 

  read_cost + eval_cost 

* data_read_per_join 表示在此次查询中需要读取的数据量。

  由于 s2 表是被驱动表，所以可能被读取多次，这里的 read_cost 和 eval_cost 是访问多次 s2 表后累 加起来的值，大家主要关注里边儿的 prefix_cost 的值代表的是整个连接查询预计的成本，也就是单 次查询 s1 表和多次查询 s2 表后的成本的和，也就是：

```
968.80 + 193.76 + 2034.60 = 3197.16
```

###### TREE格式

  TREE格式是8.0.16版本之后引入的新格式，主要根据查询的 各个部分之间的关系 和 各部分的执行顺序 来描 述如何查询。

```mysql
EXPLAIN FORMAT=tree SELECT * FROM s1 INNER JOIN s2 ON s1.key1 = s2.key2 WHERE
s1.common_field = 'a'\G
```

###### 可视化输出

  可视化输出，可以通过MySQL Workbench可视化查看MySQL的执行计划。通过点击Workbench的放大镜图标，即
可生成可视化的查询计划。

  从左到右的连接顺序显示表。红色框表示 全表扫描 ，而绿色框表示使用 索引查找 。对于每个表， 显示使用的索引。还要注意的是，每个表格的框上方是每个表访问所发现的行数的估计值以及访问该表 的成本。

##### SHOW WARNINGS的使用

  在我们使用EXPLAIN语句查看了某个查询的执行计划后，紧接着还可以使用SHOW WARNINGS语句查看与这个查询的执行计划有关的一些扩展信息，比如

```mysql
EXPLAIN SELECT s1.key1，s2.key1 FROM s1 LEFT JOIN s2 ON s1.key1 = s2.key1 WHERE
s2.common_field IS NOT NULL:
```

```mysql
SHOW WARNINGS
```

  大家可以看到`SHOW WARNINGS`展示出来的信息有三个字段，分别是`Level`、`Code`、`Message`。我们最常见的就是Code为1003的信息，当Code值为1003时，`Message`字段展示的信息类似于查询优化器将我们的查询语句重写后的语句。比如我们上边的查询本来是一个左（外）连接查询，但是有一个s2.common_field IS NOT NULL的条件，这就会导致查询优化器把左（外）连接查询优化为内连接查询，从`SHOW WARNINGS`的`Message`字段也可以看出来，原本的LEFT JOIN已经变成了JOIN。

#### 分析优化器执行计划：trace

  `OPTIMIZER_TRACE`是MySQL5.6引入的一项跟踪功能，它可以跟踪优化器做出的各种决策（比如访问表的方法、
各种开销计算、各种转换等），并将跟踪结果记录到`INFORMATION_SCHEMA.OPTIMIZER_TRACE`表中。

  此功能默认关闭。开启trace，并设置格式为JSON，同时设置trace最大能够使用的内存大小，避免解析过程中因为默认内存过小而不能够完整展示。

```mysql
SET optimizer_trace="enabled=on"，end_markers_in_json=on;
set optimizer_trace_max_mem_size=1000000;
```

  开启后，可分析如下语句：

* SELECT 
* INSERT 
* REPLACE
* UPDATE 
* DELETE 
* EXPLAIN 
* SET 
* DECLARE 
* CASE 
* IF 
* RETURN 
* CALL

  测试：执行如下SQL语句

```mysql
select * from student where id < 10;
```

  最后， 查询 information_schema.optimizer_trace 就可以知道MySQL是如何执行SQL的 ：

```mysql
select * from information_schema.optimizer_trace\G
```

  结果如下：

```json
//第1部分：查询语句
QUERY: select * from student where id < 10
//第2部分：QUERY字段对应语句的跟踪信息
TRACE: {
"steps": [
{
"join_preparation": { //预备工作
"select#": 1,
"steps": [
{
"expanded_query": "/* select#1 */ select `student`.`id` AS
`id`,`student`.`stuno` AS `stuno`,`student`.`name` AS `name`,`student`.`age` AS
`age`,`student`.`classId` AS `classId` from `student` where (`student`.`id` < 10)"
}
] /* steps */
} /* join_preparation */
},
{
"join_optimization": { //进行优化
"select#": 1,
"steps": [
{
"condition_processing": { //条件处理
"condition": "WHERE",
"original_condition": "(`student`.`id` < 10)",
"steps": [
{
"transformation": "equality_propagation",
"resulting_condition": "(`student`.`id` < 10)"
},
{
"transformation": "constant_propagation",
"resulting_condition": "(`student`.`id` < 10)"
},
{
"transformation": "trivial_condition_removal",
"resulting_condition": "(`student`.`id` < 10)"
}
] /* steps */
} /* condition_processing */
},
{
"substitute_generated_columns": { //替换生成的列
} /* substitute_generated_columns */
},
{
"table_dependencies": [ //表的依赖关系
{
"table": "`student`",
"row_may_be_null": false,
"map_bit": 0,
"depends_on_map_bits": [
] /* depends_on_map_bits */
}
] /* table_dependencies */
},
{
"ref_optimizer_key_uses": [ //使用键
] /* ref_optimizer_key_uses */
},
{
"rows_estimation": [ //行判断
{
"table": "`student`",
"range_analysis": {
"table_scan": {
"rows": 3973767,
"cost": 408558
} /* table_scan */, //扫描表
"potential_range_indexes": [ //潜在的范围索引
{
"index": "PRIMARY",
"usable": true,
"key_parts": [
"id"
] /* key_parts */
}
] /* potential_range_indexes */,
"setup_range_conditions": [ //设置范围条件
] /* setup_range_conditions */,
"group_index_range": {
"chosen": false,
"cause": "not_group_by_or_distinct"
} /* group_index_range */,
"skip_scan_range": {
"potential_skip_scan_indexes": [
{
"index": "PRIMARY",
"usable": false,
"cause": "query_references_nonkey_column"
}
] /* potential_skip_scan_indexes */
} /* skip_scan_range */,
"analyzing_range_alternatives": { //分析范围选项
"range_scan_alternatives": [
{
"index": "PRIMARY",
"ranges": [
"id < 10"
] /* ranges */,
"index_dives_for_eq_ranges": true,
"rowid_ordered": true,
"using_mrr": false,
"index_only": false,
"rows": 9,
"cost": 1.91986,
"chosen": true
}
] /* range_scan_alternatives */,
"analyzing_roworder_intersect": {
"usable": false,
"cause": "too_few_roworder_scans"
} /* analyzing_roworder_intersect */
} /* analyzing_range_alternatives */,
"chosen_range_access_summary": { //选择范围访问摘要
"range_access_plan": {
"type": "range_scan",
"index": "PRIMARY",
"rows": 9,
"ranges": [
"id < 10"
] /* ranges */
} /* range_access_plan */,
"rows_for_plan": 9,
"cost_for_plan": 1.91986,
"chosen": true
} /* chosen_range_access_summary */
} /* range_analysis */
}
] /* rows_estimation */
},
{
"considered_execution_plans": [ //考虑执行计划
{
"plan_prefix": [
] /* plan_prefix */,
"table": "`student`",
"best_access_path": { //最佳访问路径
"considered_access_paths": [
{
"rows_to_scan": 9,
"access_type": "range",
"range_details": {
"used_index": "PRIMARY"
} /* range_details */,
"resulting_rows": 9,
"cost": 2.81986,
"chosen": true
}
] /* considered_access_paths */
} /* best_access_path */,
"condition_filtering_pct": 100, //行过滤百分比
"rows_for_plan": 9,
"cost_for_plan": 2.81986,
chosen": true
}
] /* considered_execution_plans */
},
{
"attaching_conditions_to_tables": { //将条件附加到表上
"original_condition": "(`student`.`id` < 10)",
"attached_conditions_computation": [
] /* attached_conditions_computation */,
"attached_conditions_summary": [ //附加条件概要
{
"table": "`student`",
"attached": "(`student`.`id` < 10)"
}
] /* attached_conditions_summary */
} /* attaching_conditions_to_tables */
},
{
"finalizing_table_conditions": [
{
"table": "`student`",
"original_table_condition": "(`student`.`id` < 10)",
"final_table_condition ": "(`student`.`id` < 10)"
}
] /* finalizing_table_conditions */
},
{
"refine_plan": [ //精简计划
{
"table": "`student`"
}
] /* refine_plan */
}
] /* steps */
} /* join_optimization */
},
{
"join_execution": { //执行
"select#": 1,
"steps": [
] /* steps */
} /* join_execution */
}
] /* steps */
}
//第3部分：跟踪信息过长时，被截断的跟踪信息的字节数。
MISSING_BYTES_BEYOND_MAX_MEM_SIZE: 0 //丢失的超出最大容量的字节
//第4部分：执行跟踪语句的用户是否有查看对象的权限。当不具有权限时，该列信息为1且TRACE字段为空，一般在
调用带有SQL SECURITY DEFINER的视图或者是存储过程的情况下，会出现此问题。
INSUFFICIENT_PRIVILEGES: 0 //缺失权限
```

#### MySQL监控分析视图-sys schema

  关于MySQL的性能监控和问题诊断，我们一般都从performance_schema中去获取想要的数据，在MySQL5.7.7版本中新增sys schema，它将performance_schema和information_schema中的数据以更容易理解的方式总结归纳为”视图”，其目的就是为了`降低查询performance_schema的复杂度`，让DBA能够快速的定位问题。下面看看这些库中都有哪些监控表和视图，掌握了这些，在我们开发和运维的过程中就起到了事半功倍的效果。

##### Sys schema视图摘要

**1. 主机相关**：以host_summary开头，主要汇总了IO延迟的信息。 

**2. Innodb相关**：以innodb开头，汇总了innodb buffer信息和事务等待innodb锁的信息。 

**3. I/o相关**：以io开头，汇总了等待I/O、I/O使用量情况。 

**4. 内存使用情况**：以memory开头，从主机、线程、事件等角度展示内存的使用情况 

**5. 连接与会话信息**：processlist和session相关视图，总结了会话相关信息。 

**6. 表相关**：以schema_table开头的视图，展示了表的统计信息。 

**7. 索引信息**：统计了索引的使用情况，包含冗余索引和未使用的索引情况。 

**8. 语句相关**：以statement开头，包含执行全表扫描、使用临时表、排序等的语句信息。 

**9. 用户相关**：以user开头的视图，统计了用户使用的文件I/O、执行语句统计信息。 

**10. 等待事件相关信息**：以wait开头，展示等待事件的延迟情况。

##### Sys schema视图使用场景

**索引情况**

```mysql
#1. 查询冗余索引
select * from sys.schema_redundant_indexes;
#2. 查询未使用过的索引
select * from sys.schema_unused_indexes;
#3. 查询索引的使用情况
select index_name,rows_selected,rows_inserted,rows_updated,rows_deleted
from sys.schema_index_statistics where table_schema='dbname' ;
```

**表相关**

```mysql
#1. 查询冗余索引
select * from sys.schema_redundant_indexes;
#2. 查询未使用过的索引
select * from sys.schema_unused_indexes;
#3. 查询索引的使用情况
select index_name,rows_selected,rows_inserted,rows_updated,rows_deleted
from sys.schema_index_statistics where table_schema='dbname' ;
```

**语句相关**

```mysql
#1. 监控SQL执行的频率
select db,exec_count,query from sys.statement_analysis
order by exec_count desc;
#2. 监控使用了排序的SQL
select db,exec_count,first_seen,last_seen,query
from sys.statements_with_sorting limit 1;
#3. 监控使用了临时表或者磁盘临时表的SQL
select db,exec_count,tmp_tables,tmp_disk_tables,query
from sys.statement_analysis where tmp_tables>0 or tmp_disk_tables >0
order by (tmp_tables+tmp_disk_tables) desc;
```

**IO相关**

```mysql
#1. 查看消耗磁盘IO的文件
select file,avg_read,avg_write,avg_read+avg_write as avg_io
from sys.io_global_by_file_by_bytes order by avg_read limit 10;
```

**Innodb 相关**

```mysql
#1. 行锁阻塞情况
select * from sys.innodb_lock_waits;
```

> > 风险提示：
> >
> > 通过sys库去查询时，MySQL会消耗大量资源去收集相关信息，严重的可能会导致业务请求被阻塞，从而引起故障。建议生产上不要频繁的去查询sys或者performance_schema、information_schema来完成监控、巡检等工作。



### 索引优化与查询优化

  都有哪些维度可以进行数据库调优？简言之

* 索引失效、没有充分利用到索引——索引建立
* 关联查询太多JOIN（设计缺陷或不得已的需求）——SQL优化
* 服务器调优及各个参数设置（缓冲、线程数等）——调整my.cnf
* 数据过多一一分库分表

  关于数据库调优的知识点非常分散。不同的DBMS，不同的公司，不同的职位，不同的项目遇到的问题都不尽相同。

  虽然SQL查询优化的技术有很多，但是大方向上完全可以分成`物理查询优化`和`逻辑查询优化`两大块

* 物理查询优化是通过`索引`和`表连接方式`等技术来进行优化，这里重点需要掌握索引的使用
* 逻辑查询优化就是通过SOL等价变换提升查询效率，直白一点就是说，换一种查询写法执行效率可能更高

#### 数据准备

  学员表 插 50万 条， 班级表 插 1万 条。

**步骤1：建表**

```mysql
CREATE TABLE `class` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `className` VARCHAR(30) DEFAULT NULL,
  `address` VARCHAR(40) DEFAULT NULL,
  `monitor` INT NULL ,
  PRIMARY KEY (`id`)
) ENGINE=INNODB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

CREATE TABLE `student` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `stuno` INT NOT NULL ,
  `name` VARCHAR(20) DEFAULT NULL,
  `age` INT(3) DEFAULT NULL,
  `classId` INT(11) DEFAULT NULL,
  PRIMARY KEY (`id`)
  #CONSTRAINT `fk_class_id` FOREIGN KEY (`classId`) REFERENCES `t_class` (`id`)
) ENGINE=INNODB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;
```

**步骤2：设置参数**

* 命令开启：允许创建函数设置：

```mysql
set global log_bin_trust_function_creators=1; # 不加global只是当前窗口有效。
```

**步骤3：创建函数**

  保证每条数据都不同。

```mysql
#随机产生字符串
DELIMITER //
CREATE FUNCTION rand_string(n INT) RETURNS VARCHAR(255)

BEGIN

    DECLARE chars_str VARCHAR(100) DEFAULT
    'abcdefghijklmnopqrstuvwxyzABCDEFJHIJKLMNOPQRSTUVWXYZ';
    DECLARE return_str VARCHAR(255) DEFAULT '';
    DECLARE i INT DEFAULT 0;
    
    WHILE i < n DO
      SET return_str =CONCAT(return_str,SUBSTRING(chars_str,FLOOR(1+RAND()*52),1));
      SET i = i + 1;
    END WHILE
    
    RETURN return_str;

END //

DELIMITER ;
#假如要删除
#drop function rand_string;
```

  随机产生班级编号

```mysql
#用于随机产生多少到多少的编号
DELIMITER //
CREATE FUNCTION rand_num (from_num INT ,to_num INT) RETURNS INT(11)

BEGIN

    DECLARE i INT DEFAULT 0;
    
    SET i = FLOOR(from_num +RAND()*(to_num - from_num+1)) ;
    RETURN i;

END //

DELIMITER ;
#假如要删除
#drop function rand_num;
```

**步骤4：创建存储过程**

```mysql
#创建往stu表中插入数据的存储过程
DELIMITER //
CREATE PROCEDURE insert_stu( START INT , max_num INT )

BEGIN

    DECLARE i INT DEFAULT 0;
    
    SET autocommit = 0; #设置手动提交事务
    REPEAT #循环
      SET i = i + 1; #赋值
      INSERT INTO student (stuno, name ,age ,classId ) VALUES
      ((START+i),rand_string(6),rand_num(1,50),rand_num(1,1000));
      UNTIL i = max_num
    END REPEAT;
    COMMIT; #提交事务

END //

DELIMITER ;
#假如要删除
#drop PROCEDURE insert_stu;

```

  创建往class表中插入数据的存储过程

```mysql
#执行存储过程，往class表添加随机数据
DELIMITER //
CREATE PROCEDURE `insert_class`( max_num INT )
BEGIN

    DECLARE i INT DEFAULT 0;
    SET autocommit = 0;
    REPEAT
    SET i = i + 1;
    INSERT INTO class ( classname,address,monitor ) VALUES
    (rand_string(8),rand_string(10),rand_num(1,100000));
    UNTIL i = max_num
    END REPEAT;
    COMMIT;

END //

DELIMITER ;
#假如要删除
#drop PROCEDURE insert_class;
```

**步骤5：调用存储过程**

```mysql
#执行存储过程，往class表添加1万条数据
CALL insert_class(10000);

#执行存储过程，往stu表添加50万条数据
CALL insert_stu(100000,500000);
```

**步骤6：删除某表上的索引**

  创建存储过程

```mysql
DELIMITER //
CREATE PROCEDURE `proc_drop_index`(dbname VARCHAR(200),tablename VARCHAR(200))
BEGIN
        DECLARE done INT DEFAULT 0;
        DECLARE ct INT DEFAULT 0;
        DECLARE _index VARCHAR(200) DEFAULT '';
        DECLARE _cur CURSOR FOR SELECT index_name FROM
information_schema.STATISTICS WHERE table_schema=dbname AND table_name=tablename AND
seq_in_index=1 AND index_name <>'PRIMARY' ;
#每个游标必须使用不同的declare continue handler for not found set done=1来控制游标的结束
		DECLARE CONTINUE HANDLER FOR NOT FOUND set done=2 ;
#若没有数据返回,程序继续,并将变量done设为2
        OPEN _cur;
        FETCH _cur INTO _index;
        WHILE _index<>'' DO
            SET @str = CONCAT("drop index " , _index , " on " , tablename );
            PREPARE sql_str FROM @str ;
            EXECUTE sql_str;
            DEALLOCATE PREPARE sql_str;
            SET _index='';
            FETCH _cur INTO _index;
        END WHILE;
    CLOSE _cur;
END //
DELIMITER ;
```

执行存储过程

```mysql
CALL proc_drop_index("dbname","tablename");
```

#### 索引失效案例

  MySQL中`提高性能`的一个最有效的方式是对数据表`设计合理的索引`。索引提供了高效访问数据的方法，并且加快查询的速度，因此索引对查询的速度有着至关重要的影响。

* 使用索引可以快速地定位表中的某条记录，从而提高数据库查询的速度，提高数据库的性能
* 如果查询时没有使用索引，查询语句就会`扫描表中的所有记录`。在数据量大的情况下，这样查询的速度会很慢。

  大多数情况下都（默认）采用`B+树`来构建索引。只是空间列类型的索引使用`R-树`，并且MEMORY表还支持`hash
索引`。

  其实，用不用索引，最终都是优化器说了算。优化器是基于什么的优化器？基于`cost开销
（CostBaseoptimizer）`，它不是基于`规则（Rule-Basedoptimizer）`，也不是基于`语义`。怎么样开销小就怎么
来。另外，**SQL语句是否使用索引，跟数据库版本、数据量、数据选择度都有关系**。·

##### 全值匹配

  系统中经常出现的sql语句如下：

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE age=30;
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE age=30 AND classId=4;
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE age=30 AND classId=4 AND name = 'abcd';
```

  建立索引前执行：（关注执行时间）

```mysql
SELECT SQL_NO_CACHE * FROM student WHERE age=30 AND classId=4 AND name = 'abcd';
```

  **建立索引**

```mysql
CREATE INDEX idx_age ON student(age);
CREATE INDEX idx_age_classid ON student(age,classId);
CREATE INDEX idx_age_classid_name ON student(age,classId,name);
```

  建立索引后执行：

```mysql
SELECT SQL_NO_CACHE * FROM student WHERE age=30 AND classId=4 AND name = 'abcd';
```

  可以看到，创建索引前的查询时间是0.28秒，创建索引后的查询时间是0.01秒，索引帮助我们极大的提高了查
询效率。

##### 最佳左前缀法则

  在MySQL建立联合索引时会遵守最佳左前缀原则，即最左优先，在检索数据时从联合索引的最左边开始匹配。

举例1：

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE student.age=30 AND student.name = 'abcd';
```

举例2：

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE student.classId=1 AND student.name = 'abcd';
```

举例3：**索引`idx_age_classid_name`还能否正常使用？**

```mysql
# 可以
EXPLAIN SELECT SQL_NO_CACHE * FROM student 
WHERE student.classId=4 AND student.age=30 AND student.name = 'abcd';
```

  如果索引了多列，要遵守最左前缀法则。指的是查询从索引的最左前列开始并且不跳过索引中的列。

  首先删除idx_age_classid和idx_age

```mysql
DROP INDEX idx_age ON student;
DROP INDEX idx_age_classid ON student;
```

  使用下面语句，发现key_len只有5，这是因为在B+树索引中id先进行排序，然后是class_id，最后是name，由于查询时没有查询name，那么MySQL使用索引时，只使用一部分

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE student.age=30 AND student.name = 'abcd';
```

  虽然可以正常使用，但是只有部分被使用到了。

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE student.classId=1 AND student.name = 'abcd';
```

  完全没有使用上索引。

  结论：MySQL可以为多个字段创建索引，一个索引可以包含16个字段。对于多列索引，**过滤条件要使用索引必须按照索引建立时的顺序，依次满足，一旦跳过某个字段，索引后面的字段都无法被使用**。如果查询条件中没有用这些字段中第一个字段时，多列（或联合）索引不会被使用。

> > 拓展：Alibaba《Java开发手册》
> >
> > 索引文件具有 B-Tree 的最左前缀匹配特性，如果左边的值未确定，那么无法使用此索引。

##### 主键插入顺序

  对于一个使用`InnoDB`存储引擎的表来说，在我们没有显式的创建索引时，表中的数据实际上都是存储在`聚族索引`的叶子节点的。而记录又是存储在数据页中的，数据页和记录又是按照记录`主键值从小到大`的顺序进行排序所以如果我们`插入`的记录的主键值是依次增大的话，那我们每插满一个数据页就换到下一个数据页继续插，而如
果我们插入的`主键值忽大忽小`的话，就比较麻烦了，假设某个数据页存储的记录已经满了，它存储的主键值在
1~100之间。

  如果此时再插入一条主键值为 9 的记录，那它插入的位置在1 ~ 100之间。

  可这个数据页已经满了，再插进来咋办呢？我们需要把当前 `页面分裂` 成两个页面，把本页中的一些记录移动到新创建的这个页中。页面分裂和记录移位意味着什么？意味着： `性能损耗` ！所以如果我们想尽量避免这样无谓的性能损耗，最好让插入的记录的 `主键值依次递增` ，这样就不会发生这样的性能损耗了。 所以我们建议：让主键具有 `AUTO_INCREMENT` ，让存储引擎自己为表生成主键，而不是我们手动插入 ， 比如： `person_info` 表：

```mysql
CREATE TABLE person_info(
    id INT UNSIGNED NOT NULL AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    birthday DATE NOT NULL,
    phone_number CHAR(11) NOT NULL,
    country varchar(100) NOT NULL,
    PRIMARY KEY (id),
    KEY idx_name_birthday_phone_number (name(10), birthday, phone_number)
);
```

  我们自定义的主键列 `id` 拥有 `AUTO_INCREMENT` 属性，在插入记录时存储引擎会自动为我们填入自增的主键值。这样的主键占用空间小，顺序写入，减少页分裂。

##### 计算、函数、类型转换(自动或手动)导致索引失效

  1、这两条sql哪种写法更好

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE student.name LIKE 'abc%';
```

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE LEFT(student.name,3) = 'abc';
```

  2、创建索引

```mysql
CREATE INDEX idx_name ON student(NAME);
```

  3、第一种：索引优化生效

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE student.name LIKE 'abc%';
```

```mysql
SELECT SQL_NO_CACHE * FROM student WHERE student.name LIKE 'abc%';
```

  type为“range，表示有使用到索引，查询时间仅为0.01秒。

  4、第二种：索引优化失效

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE LEFT(student.name,3) = 'abc';
```

```mysql
SELECT SQL_NO_CACHE * FROM student WHERE LEFT(student.name,3) = 'abc';
```

  type为“ALL”，表示没有使用到索引，查询时间为 3.62 秒，查询效率较之前低很多。

  第一个好，因为第一个语句可以使用索引。

**再举例：**

- student表的字段stuno上设置有索引

  ```mysql
  CREATE INDEX idx_sno ON student(stuno);
  ```

- 索引优化失效：（假设：student表的字段stuno上设置有索引）

  ```mysql
  EXPLAIN SELECT SQL_NO_CACHE id, stuno, NAME FROM student WHERE stuno+1 = 900001;
  ```

  你能看到如果对索引进行了表达式计算，索引就失效了。这是因为我们需要把索引字段的取值都取出来，然后依次进行表达式的计算来进行条件判断，因此采用的就是`全表扫描`的方式，运行时间也会慢很多，最终运行时间为
  2.538秒。

- 索引优化生效：

  ```mysql
  EXPLAIN SELECT SQL_NO_CACHE id, stuno, NAME FROM student WHERE stuno = 900000;
  ```

  运行时间为0.039秒

**再举例：**

- student表的字段name上设置有索引

  ```mysql
  CREATE INDEX idx_name ON student(NAME);
  ```

  ```mysql
  EXPLAIN SELECT id, stuno, name FROM student WHERE SUBSTRING(name, 1,3)='abc';
  ```

* 索引优化生效

  ```mysql
  EXPLAIN SELECT id, stuno, NAME FROM student WHERE NAME LIKE 'abc%';
  ```

  你能看到经过查询重写后，可以使用索引进行范围检索，从而提升查询效率

##### 类型转换导致索引失效

  下列哪个sql语句可以用到索引。（假设name字段上设置有索引）

```mysql
# 未使用到索引
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE name=123;
```

```mysql
# 使用到索引
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE name='123';
```

  name=123发生类型转换，索引失效。

##### 范围条件右边的列索引失效

  1、如果系统经常出现sql如下：

```mysql
ALTER TABLE student DROP INDEX idx_name;
ALTER TABLE student DROP INDEX idx_age;
ALTER TABLE student DROP INDEX idx_age_classid;

EXPLAIN SELECT SQL_NO_CACHE * FROM student
WHERE student.age=30 AND student.classId>20 AND student.name = 'abc' ;
```

  2、那么索引 idx_age_classId_name 这个索引还能正常使用么？

- 不能，范围右边的列不能使用。比如：(<) (<=) (>) (>=) 和 between 等
- 如果这种sql出现较多，应该建立：

```mysql
create index idx_age_name_classId on student(age,name,classId);
```

- 将范围查询条件放置语句最后：

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student 
WHERE student.age=30 AND student.name = 'abc' AND student.classId>20;
```

> > 应用开发中范围查询，例如：金额查询，日期查询往往都是范围查询。应将查询条件放置where语句最后。（创建的联合索引中，务必把范围涉及到的字段写在最后）

##### 不等于(!= 或者<>)索引失效

- 为name字段创建索引

```mysql
CREATE INDEX idx_name ON student(NAME);
```

- 查看索引是否失效

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE student.name <> 'abc';
```

  或者

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE student.name != 'abc';
```

  场景举例：用户提出需求，将财务数据，产品利润金额不等于0的都统计出来。

##### is null可以使用索引，is not null无法使用索引

- IS NULL: 可以触发索引

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE age IS NULL;
```

- IS NOT NULL: 无法触发索引

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE age IS NOT NULL;
```

> > 结论：最好在设计数据库的时候就将`字段设置为 NOT NULL 约束`，比如你可以将 INT 类型的字段，默认值设置为0。将字符类型的默认值设置为空字符串('')。
> >
> > 扩展：同理，在查询中使用`not like`也无法使用索引，导致全表扫描。

##### like以通配符%开头索引失效

  在使用LIKE关键字进行查询的查询语句中，如果匹配字符串的第一个字符为'%'，索引就不会起作用。只有'%'不在第一个位置，索引才会起作用。

- 使用到索引

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE name LIKE 'ab%';
```

- 未使用到索引

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE name LIKE '%ab%';
```

> > 拓展：Alibaba《Java开发手册》
> >
> > 【强制】页面搜索严禁左模糊或者全模糊，如果需要请走搜索引擎来解决。

##### OR 前后存在非索引的列，索引失效

  在WHERE子句中，如果在OR前的条件列进行了索引，而在OR后的条件列没有进行索引，那么索引会失效。也就是说，**OR前后的两个条件中的列都是索引时，查询中才使用索引。**

  因为OR的含义就是两个只要满足一个即可，因此`只有一个条件列进行了索引是没有意义的`，只要有条件列没有进行索引，就会进行`全表扫描`，因此索引的条件列也会失效。

  查询语句使用OR关键字的情况：

```mysql
# 未使用到索引
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE age = 10 OR classid = 100;
```

  因为classId字段上没有索引，所以上述查询语句没有使用索引。

```mysql
#使用到索引
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE age = 10 OR name = 'Abel';
```

  因为age字段和name字段上都有索引，所以查询中使用了索引。你能看到这里使用到了`index_merge`，简单来说index_merge就是对age和name分别进行了扫描，然后将这两个结果集进行了合并。这样做的好处就是`避免了全表扫描`。

##### 数据库和表的字符集统一使用utf8mb4 

  统一使用utf8mb4( 5.5.3版本以上支持)兼容性更好，统一字符集可以避免由于字符集转换产生的乱码。不同的 `字符集 `进行比较前需要进行` 转换` 会造成索引失效。

##### 练习及一般性建议

**练习：**假设：index(a,b,c)

![image-20220705145225852](D:/typora复制的图片/image-20220705145225852.png)

**一般性建议**

- 对于单列索引，尽量选择针对当前query过滤性更好的索引
- 在选择组合索引的时候，当前query中过滤性最好的字段在索引字段顺序中，位置越靠前越好。
- 在选择组合索引的时候，尽量选择能够当前query中where子句中更多的索引。
- 在选择组合索引的时候，如果某个字段可能出现范围查询时，尽量把这个字段放在索引次序的最后面。

**总之，书写SQL语句时，尽量避免造成索引失效的情况**

#### 关联查询优化

##### 数据准备

```mysql
# 分类
CREATE TABLE IF NOT EXISTS `type` (
`id` INT(10) UNSIGNED NOT NULL AUTO_INCREMENT,
`card` INT(10) UNSIGNED NOT NULL,
PRIMARY KEY (`id`)
);
#图书
CREATE TABLE IF NOT EXISTS `book` (
`bookid` INT(10) UNSIGNED NOT NULL AUTO_INCREMENT,
`card` INT(10) UNSIGNED NOT NULL,
PRIMARY KEY (`bookid`)
);

#向分类表中添加20条记录
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO `type`(card) VALUES(FLOOR(1 + (RAND() * 20)));

#向图书表中添加20条记录
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
INSERT INTO book(card) VALUES(FLOOR(1 + (RAND() * 20)));
```

##### 采用左外连接

  下面开始 EXPLAIN 分析

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM `type` LEFT JOIN book ON type.card = book.card;
```

  两张表中，每张表的type都是ALL，首先type表循环遍历拿出第一条数据，然后去跟book表的每一条数据对比，这又是一次遍历，所以type都是ALL，但是MySQL会对book表进行优化，会将book表的数据进行缓存。

  添加索引优化

```mysql
ALTER TABLE book ADD INDEX Y ( card); #【被驱动表】，可以避免全表扫描
EXPLAIN SELECT SQL_NO_CACHE * FROM `type` LEFT JOIN book ON type.card = book.card;
```

  可以看到第二行的 type 变为了 ref，rows 也变成了优化比较明显。这是由左连接特性决定的。LEFT JOIN 条件用于确定如何从右表搜索行，左边一定都有，所以 `右边是我们的关键点,一定需要建立索引` 。

  给type表添加索引

```mysql
ALTER TABLE `type` ADD INDEX X (card); #【驱动表】，无法避免全表扫描
EXPLAIN SELECT SQL_NO_CACHE * FROM `type` LEFT JOIN book ON type.card = book.card;
```

  此时type表的索引为index。index为索引覆盖，但是无法避免全表扫描。

##### 采用内连接

```mysql
drop index X on type;
drop index Y on book;（如果已经删除了可以不用再执行该操作）
```

  换成 inner join

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM type INNER JOIN book ON type.card=book.card;
```

  两张表type都是ALL，与左外连接一样。

  添加索引优化

```mysql
ALTER TABLE book ADD INDEX Y (card);
EXPLAIN SELECT SQL_NO_CACHE * FROM type INNER JOIN book ON type.card=book.card;
```

  book表的type为ref与左外连接一样。

  给type添加索引：

```mysql
ALTER TABLE type ADD INDEX X (card);
EXPLAIN SELECT SQL_NO_CACHE * FROM type INNER JOIN book ON type.card=book.card;
```

  对于内连接来说，查询优化器可以决定谁作为驱动表，谁作为被驱动表出现的。

  删掉book上的索引，再一次查询：

```mysql
DROP INDEX Y ON book;
EXPLAIN SELECT SQL_NO_CACHE * FROM type INNER JOIN book ON type.card=book.card;
```

  此时，作为驱动表的type表，现在成为了被驱动表，且type值为ref。对于内连接，MySQL优化器会自动选择执行成本低的计划。

  对于内连接来说，如果表的连接条件中只能有一个字段索引，则有索引所在字段的那个表作为被驱动表。

  先将book表索引先添加回来，向type表中添加数据之后，再进行查询：

```mysql
# 添加索引
CREATE INDEX Y ON book;
# 添加数据...
# 再次查询
EXPLAIN SELECT SQL_NO_CACHE * FROM type INNER JOIN book ON type.card=book.card;
```

  对于内连接来说，在两个连接表的连接条件都存在索引的情况下，会选择数据大的表作为被驱动表，小表作为驱动表（小表驱动大表）。

##### JOIN语句原理

  join方式连接多个表，本质就是各个表之间数据的循环匹配。MySQL5.5版本之前，MySQL只支持一种表间关联方式，就是嵌套循环(Nested Loop Join)。如果关联表的数据量很大，则join关联的执行时间会很长。在MySQL5.5以后的版本中，MySQL通过引入BNLJ算法来优化嵌套执行。

###### 驱动表和被驱动表

  驱动表就是主表，被驱动表就是从表、非驱动表。

- 对于内连接来说：

```mysql
SELECT * FROM A JOIN B ON ...
```

  A一定是驱动表吗？不一定，优化器会根据你查询语句做优化，决定先查哪张表。先查询的那张表就是驱动表，反之就是被驱动表。通过explain关键字可以查看。

- 对于外连接来说：

```mysql
SELECT * FROM A LEFT JOIN B ON ...
# 或
SELECT * FROM B RIGHT JOIN A ON ... 
```

  通常，大家会认为A就是驱动表，B就是被驱动表。但也未必。测试如下：

```mysql
CREATE TABLE a(f1 INT, f2 INT, INDEX(f1)) ENGINE=INNODB;
CREATE TABLE b(f1 INT, f2 INT) ENGINE=INNODB;

INSERT INTO a VALUES(1,1),(2,2),(3,3),(4,4),(5,5),(6,6);
INSERT INTO b VALUES(3,3),(4,4),(5,5),(6,6),(7,7),(8,8);

SELECT * FROM b;

# 测试1
EXPLAIN SELECT * FROM a LEFT JOIN b ON(a.f1=b.f1) WHERE (a.f2=b.f2);

# 测试2
EXPLAIN SELECT * FROM a LEFT JOIN b ON(a.f1=b.f1) AND (a.f2=b.f2);
```

#####  Simple Nested-Loop Join (简单嵌套循环连接)

  算法相当简单，从表A中取出一条数据1，遍历表B，将匹配到的数据放到result.. 以此类推，驱动表A中的每一条记录与被驱动表B的记录进行判断：

![image-20220911225751878](D:/typora复制的图片/image-20220911225751878.png)

  可以看到这种方式效率是非常低的，以上述表A数据100条，表B数据1000条计算，则A*B=10万次。开销统计如下:

| 开销统计         | SNLJ  |
| ---------------- | ----- |
| 外表扫描次数     | 1     |
| 内表扫描次数     | A     |
| 读取记录数       | A+B*A |
| JOIN比较次数     | B * A |
| 回表读取记录次数 | 0     |

  当然mysql肯定不会这么粗暴的去进行表的连接，所以就出现了后面的两种对Nested-Loop Join优化算法。

##### Index Nested-Loop Join （索引嵌套循环连接）

  Index Nested-Loop Join其优化的思路主要是为了`减少内层表数据的匹配次数`，所以要求被驱动表上必须`有索引`才行。通过外层表匹配条件直接与内层表索引进行匹配，避免和内层表的每条记录去进行比较，这样极大的减少了对内层表的匹配次数。

![image-20220911230500419](D:/typora复制的图片/image-20220911230500419.png)

  驱动表中的每条记录通过被驱动表的索引进行访问，因为索引查询的成本是比较固定的，故mysql优化器都倾向于使用记录数少的表作为驱动表（外表）。

| 开销统计         | SNLJ  | INLJ                  |
| ---------------- | ----- | --------------------- |
| 外表扫描次数     | 1     | 1                     |
| 内表扫描次数     | A     | 0                     |
| 读取记录数       | A+B*A | A + B(match)          |
| JOIN比较次数     | B * A | A * Index(Height)     |
| 回表读取记录次数 | 0     | B(match)(if possible) |

  如果被驱动表加索引，效率是非常高的，但如果索引不是主键索引，所以还得进行一次回表查询。相比，被驱动表的索引是主键索引，效率会更高。

> > 两个结论： 
> >
> > 1、 使用join语句，性能比强行拆成多个单表执行SQL语句的性能要好； 
> >
> > 2、 如果使用join语句的话，需要让小表做驱动表。

##### Block Nested-Loop Join（块嵌套循环连接）

  如果存在索引，那么会使用index的方式进行join，如果join的列没有索引，被驱动表要扫描的次数太多了。每次访问被驱动表，其表中的记录都会被加载到内存中，然后再从驱动表中取一条与其匹配，匹配结束后清除内存，然后再从驱动表中加载一条记录，然后把被驱动表的记录在加载到内存匹配，这样周而复始，大大增加了IO的次数。为了减少被驱动表的I0次数，就出现了Block Nested-Loop Join的方式。

  不再是逐条获取驱动表的数据，而是一块一块的获取，引入了`join buffer缓冲区`，将驱动表join相关的部分数据列（大小受join buffer的限制）缓存到join buffer中，然后全表扫描被驱动表，被驱动表的每一条记录一次性和join
buffer中的所有驱动表记录进行匹配（内存中操作），将简单嵌套循环中的多次比较合并成一次，降低了被驱动表的访问频率。

> > 注意：
> >
> > 这里缓存的不只是关联表的列，select后面的列也会缓存起来。
> >
> > 在一个有N个join关联的sql中会分配N-1个join buffer。所以查询的时候尽量减少不必要的字段，可以让join buffer中可以存放更多的列。

![image-20220912002932884](D:/typora复制的图片/image-20220912002932884.png)

| 开销统计         | SNLJ  | INLJ                  | BNLJ                                       |
| ---------------- | ----- | --------------------- | ------------------------------------------ |
| 外表扫描次数     | 1     | 1                     | 1                                          |
| 内表扫描次数     | A     | 0                     | A * used_column_size/join_buffer_size + 1  |
| 读取记录数       | A+B*A | A + B(match)          | A+B(A * used_column_size/join_buffer_size) |
| JOIN比较次数     | B * A | A * Index(Height)     | B * A                                      |
| 回表读取记录次数 | 0     | B(match)(if possible) | 0                                          |

  参数设置：

- block_nested_loop

  通过`show variables like '%optimizer_switch%` 查看 `block_nested_loop`状态。默认是开启的。

- join_buffer_size

  驱动表能不能一次加载完，要看join buffer能不能存储所有的数据，默认情况下`join_buffer_size=256k`。

```mysql
# 结果为 262144
show variables like '%join_buffer%';
```

  join_buffer_size的最大值在32位操作系统可以申请4G，而在64位操作系统下可以申请大于4G的Join Buffer空间（64位Windows除外，其大值会被截断为4GB并发出警告）。

##### Hash Join

  **从MySQL的8.0.20版本开始将废弃BNLJ，因为从MySQL8.0.18版本开始就加入了hash join默认都会使用hash join**

- Nested Loop:

  对于被连接的数据子集较小的情况，Nested Loop是个较好的选择。

- Hash Join是做`大数据集连接`时的常用方式，优化器使用两个表中较小（相对较小）的表利用Join Key在内存中建立`散列表`，然后扫描较大的表并探测散列表，找出与Hash表匹配的行。

  - 这种方式适用于较小的表完全可以放于内存中的情况，这样总成本就是访问两个表的成本之和。
  - 在表很大的情况下并不能完全放入内存，这时优化器会将它分割成`若干不同的分区`，不能放入内存的部分就把该分区写入磁盘的临时段，此时要求有较大的临时段从而尽量提高I/O的性能。
  - 它能够很好的工作于没有索引的大表和并行查询的环境中，并提供最好的性能。大多数人都说它是Join的重型升降机。Hash Join只能应用于等值连接（如WHERE A.COL1 = B.COL2），这是由Hash的特点决定的。

| 类别     | Nested Loop                                                  | Hash Join                                                    |
| -------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 使用条件 | 任何条件                                                     | 等值连接（=）                                                |
| 相关资源 | CPU、磁盘I/O                                                 | 内存、临时空间                                               |
| 特点     | 当有高选择性索引或进行限制性搜索时效率比较高，能够快速返回第一次的搜索结果 | 当缺乏索引或者索引条件模糊时，Hash Join比Nested Loop有效。在数据仓库环境下，如果表的记录数多，效率高 |
| 缺点     | 当索引丢失或者查询条件限制不够时，效率很低；当表的记录数多时，效率低 | 为建立hash表，需要大量内存。第一次的结果返回较慢             |

##### 小结

  1、**整体效率比较：INLJ > BNLJ > SNLJ**

  2、永远用小结果集驱动大结果集（其本质就是减少外层循环的数据数量）（小的度量单位指的是表行数 * 每行大小）

```mysql
select t1.b,t2.* from t1 straight_join t2 on (t1.b=t2.b) where t2.id<=100; # 推荐
select t1.b,t2.* from t2 straight_join t1 on (t1.b=t2.b) where t2.id<=100; # 不推荐
```

​    3、为被驱动表匹配的条件增加索引(减少内存表的循环匹配次数)

​    4、增大join buffer size的大小（一次缓存的数据越多，那么内层包的扫描次数就越少）

​    5、减少驱动表不必要的字段查询（字段越少，join buffer所缓存的数据就越多）

​    所以，在决定哪个表做驱动表的时候，应该是两个表按照各自的条件过滤，过滤完成之后，计算参与JOIN的各个字段的总数据量，数据量小的那个表，就是小表，应该作为驱动表。

- 保证被驱动表的JOIN字段已经创建了索引
- 需要JOIN 的字段，数据类型保持绝对一致。
- LEFT JOIN 时，选择小表作为驱动表， 大表作为被驱动表 。减少外层循环的次数。
- INNER JOIN 时，MySQL会自动将 小结果集的表选为驱动表 。选择相信MySQL优化策略。
- 能够直接多表关联的尽量直接关联，不用子查询。(减少查询的趟数)
- 不建议使用子查询，建议将子查询SQL拆开结合程序多次查询，或使用 JOIN 来代替子查询。
- 衍生表建不了索引

#### 子查询优化

  MySQL从4.1版本开始支持子查询，使用子查询可以进行SELECT语句的嵌套查询，即一个SELECT查询的结 果作为另一个SELECT语句的条件。 `子查询可以一次性完成很多逻辑上需要多个步骤才能完成的SQL操作` 。

  **子查询是 MySQL 的一项重要的功能，可以帮助我们通过一个 SQL 语句实现比较复杂的查询。但是，子 查询的执行效率不高。**原因：

  ① 执行子查询时，MySQL需要为内层查询语句的查询结果 建立一个临时表 ，然后外层查询语句从临时表中  查询记录。查询完毕后，再 撤销这些临时表 。这样会消耗过多的CPU和IO资源，产生大量的慢查询。

  ② 子查询的结果集存储的临时表，不论是内存临时表还是磁盘临时表都 不会存在索引 ，所以查询性能会 受到一定的影响。

  ③ 对于返回结果集比较大的子查询，其对查询性能的影响也就越大。

  **在MySQL中，可以使用连接（JOIN）查询来替代子查询。**连接查询 `不需要建立临时表` ，其 `速度比子查询` 要快 ，如果查询中使用索引的话，性能就会更好。

  举例1：查询学生表中是班长的学生信息

- 使用子查询

```mysql
# 创建班级表中班长的索引
CREATE INDEX idx_monitor ON class(monitor);

EXPLAIN SELECT * FROM student stu1
WHERE stu1.`stuno` IN (
  SELECT monitor
  FROM class c
  WHERE monitor IS NOT NULL
)
```

- 推荐使用多表查询

```mysql
EXPLAIN SELECT stu1.* FROM student stu1 JOIN class c
ON stu1.`stuno` = c.`monitor`
WHERE c.`monitor` is NOT NULL;
```

举例2：取所有不为班长的同学

- 不推荐

```mysql
EXPLAIN SELECT SQL_NO_CACHE a.*
FROM student a
WHERE a.stuno NOT IN (
	SELECT monitor FROM class b
  WHERE monitor IS NOT NULL
);
```

- 推荐：

```mysql
EXPLAIN SELECT SQL_NO_CACHE a.*
FROM student a LEFT OUTER JOIN class b
ON a.stuno = b.monitor
WHERE b.monitor IS NULL;
```

> > 结论：尽量不要使用NOT IN或者NOT EXISTS，用LEFT JOIN xxx ON xx WHERE xx IS NULL替代

#### 排序优化

###### 排序优化

**问题**：在 WHERE 条件字段上加索引，但是为什么在 ORDER BY 字段上还要加索引呢？

**回答：**

在MySQL中，支持两种排序方式，分别是 `FileSort` 和 `Index` 排序。

- Index 排序中，索引可以保证数据的有序性，不需要再进行排序，`效率更高`。
- FileSort 排序则一般在 `内存中` 进行排序，占用`CPU较多`。如果待排结果较大，会产生临时文件 I/O 到磁盘进行排序的情况，效率较低。

**优化建议：**

  1、SQL 中，可以在 WHERE 子句和 ORDER BY 子句中使用索引，目的是在 WHERE 子句中 `避免全表扫描` ，在 ORDER BY 子句 `避免使用 FileSort 排序` 。当然，某些情况下全表扫描，或者 FileSort 排序不一定比索引慢。但总的来说，我们还是要避免，以提高查询效率。

  2、尽量使用 Index 完成 ORDER BY 排序。如果 WHERE 和 ORDER BY 后面是相同的列就使用单索引列； 如果不同就使用联合索引。

  3、无法使用 Index 时，需要对 FileSort 方式进行调优。

##### 测试

  删除student表和class表中已创建的索引。

```mysql
# 方式1
DROP INDEX idx_monitor ON class;
DROP INDEX idx_cid ON student;
DROP INDEX idx_age ON student;
DROP INDEX idx_name ON student;
DROP INDEX idx_age_name_classId ON student;
DROP INDEX idx_age_classId_name ON student;

# 方式2
call proc_drop_index('atguigudb2','student';)
```

  以下是否能使用到索引，`能否去掉using filesort`

**过程一：**

```mysql
# type 为 ALL
EXPLAIN SELECT SQL_NO_CACHE * FROM student ORDER BY age,classid; 
# type 为 ALL
EXPLAIN SELECT SQL_NO_CACHE * FROM student ORDER BY age,classid LIMIT 10;
```

  没有任何索引使用，所以遍历全表。

**过程二： order by 时不limit,索引失效**

```mysql
#创建索引  
CREATE  INDEX idx_age_classid_name ON student (age,classid,NAME);
#不限制,索引失效
EXPLAIN  SELECT SQL_NO_CACHE * FROM student ORDER BY age,classid; 
#使用到索引
EXPLAIN  SELECT SQL_NO_CACHE age,classid FROM student ORDER BY age,classid; 
#增加limit过滤条件，使用上索引了。
EXPLAIN  SELECT SQL_NO_CACHE * FROM student ORDER BY age,classid LIMIT 10; 
```

  第一个查询没有使用到索引，这是因为该查询如果使用到索引，查到数据之后还要回表找到所有数据，所以MySQL就没有使用索引，而是把所有数据加载到内存中，再进行排序。

  第二个查询语句使用到了组合索引的字段，所以不需要回表，自然使用了联合索引。

  第三个查询使用到了LIMIT 10结果就是使用了索引查询，这是因为查询时，虽然有回表操作，但是回表的数据量少，可以先查询排序部分，然后再进行回表。

**过程三：order by 时顺序错误，索引失效**

```mysql
#创建索引age,classid,stuno
CREATE  INDEX idx_age_classid_stuno ON student (age,classid,stuno); 

#以下哪些索引失效?
# 失效，因为组合索引最左原则，第一位是age
EXPLAIN  SELECT * FROM student ORDER BY classid LIMIT 10;

# 失效，因为组合索引最左原则，第一位是age
EXPLAIN  SELECT * FROM student ORDER BY classid,NAME LIMIT 10;  

# 有效
EXPLAIN  SELECT * FROM student ORDER BY age,classid,stuno LIMIT 10; 

# 有效
EXPLAIN  SELECT * FROM student ORDER BY age,classid LIMIT 10;

# 有效
EXPLAIN  SELECT * FROM student ORDER BY age LIMIT 10;
```

**过程四：order by 时规则不一致，索引失效（顺序错，不索引；方向反，不索引）**

```mysql
# 失效 组合索引是升序，而age是降序，classid是升序，所以失效
EXPLAIN  SELECT * FROM student ORDER BY age DESC, classid ASC LIMIT 10;

# 失效 没有age，最左原则
EXPLAIN  SELECT * FROM student ORDER BY classid DESC, NAME DESC LIMIT 10;

# 失效 组合索引是升序，而age是升序，classid是降序，所以失效
EXPLAIN  SELECT * FROM student ORDER BY age ASC,classid DESC LIMIT 10; 

# 生效 同序不管是升序还是降序，都可以使用索引
EXPLAIN  SELECT * FROM student ORDER BY age DESC, classid DESC LIMIT 10;
```

**过程五：无过滤，无索引**

```mysql
# 有用索引，联合索引只考虑使用age
EXPLAIN  SELECT * FROM student WHERE age=45 ORDER BY classid;

# 有用索引，联合索引只考虑使用age
EXPLAIN  SELECT * FROM student WHERE  age=45 ORDER BY classid,NAME; 

# 没有用到索引
EXPLAIN  SELECT * FROM student WHERE  classid=45 ORDER BY age;

# 有用到索引
EXPLAIN  SELECT * FROM student WHERE  classid=45 ORDER BY age LIMIT 10;

# 有用到索引
CREATE INDEX idx_cid ON student(classid);
EXPLAIN  SELECT * FROM student WHERE  classid=45 ORDER BY age;
```

**小结**

```mysql
INDEX a_b_c(a,b,c)
order by 能使用索引最左前缀
- ORDER BY a
- ORDER BY a,b
- ORDER BY a,b,c
- ORDER BY a DESC,b DESC,c DESC

如果WHERE使用索引的最左前缀定义为常量，则order by 能使用索引
- WHERE a = const ORDER BY b,c
- WHERE a = const AND b = const ORDER BY c
- WHERE a = const ORDER BY b,c
- WHERE a = const AND b > const ORDER BY b,c

不能使用索引进行排序
- ORDER BY a ASC,b DESC,c DESC /* 排序不一致 */
- WHERE g = const ORDER BY b,c /*丢失a索引*/
- WHERE a = const ORDER BY c /*丢失b索引*/
- WHERE a = const ORDER BY a,d /*d不是索引的一部分*/
- WHERE a in (...) ORDER BY b,c /*对于排序来说，多个相等条件也是范围查询*/
```

##### 案例实战

  ORDER BY子句，尽量使用index方式示例，避免使用FileSort方式排序。

  执行案例前先清除student上的索引，只留主键：

```mysql
DROP INDEX idx_age ON student;
DROP INDEX idx_age_classid_stuno ON student;
DROP INDEX idx_age_classid_name ON student;

#或者
call proc_drop_index('atguigudb2','student');
```

**场景:查询年龄为30岁的，且学生编号小于101000的学生，按用户名称排序**

```mysql
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE age = 30 AND stuno <101000 ORDER BY NAME ;
```

> > 结论：type 是 ALL，即最坏的情况。Extra 里还出现了 Using filesort,也是最坏的情况。优化是必须 的。

优化思路：

**方案一: 为了去掉filesort我们可以把索引建成**

```mysql
#创建新索引
CREATE INDEX idx_age_name ON student(age,NAME);
EXPLAIN SELECT SQL_NO_CACHE * FROM student WHERE age = 30 AND stuno <101000 ORDER BY NAME;
```

  虽然创建了联合索引，但是MySQL只使用了联合索引中的age字段。

**方案二：尽量让where的过滤条件和排序使用上索引**

  建一个三个字段的组合索引：

```mysql
CREATE INDEX idx_age_stuno_name ON student (age,stuno,NAME);

EXPLAIN SELECT SQL_NO_CACHE * FROM student 
WHERE age = 30 AND stuno <101000 ORDER BY NAME ;
```

  使用联合索引中的age和stuno字段，没有使用name字段，但出现了Using filesort，然而并没有降低查询速度，反而查询速度增加了，这是为什么？

  因为过滤之后查询到的数据就非常少了，MySQL就认为不需要索引了，在内存中进行排序，就使用到了Using filesort。

  所有的排序都是在条件过滤之后才执行的。所以，如果条件过滤掉大部分数据的话，剩下几百几干条数据进行排序其实并不是很消耗性能，即使索引优化了排序，但实际提升性能很有限。相对的stuno<101000这个条件，如果没有用到索引的话，要对几万条的数据进行扫描，这是非常消耗性能的，所以索引放在这个字段上性价比最高，是最优选择。

> > 结论：
> >
> > 1、两个索引同时存在，mysql自动选择最优的方案。（对于这个例子，mysql选择 idx_age_stuno_name）。但是， `随着数据量的变化，选择的索引也会随之变化的` 。 
> >
> > 2、**当【范围条件】和【group by 或者 order by】的字段出现二选一时，优先观察条件字段的过 滤数量，如果过滤的数据足够多，而需要排序的数据并不多时，优先把索引放在范围字段 上。反之，亦然**。

  思考：这里我们使用如下索引，是否可行？

```mysql
DROP INDEX idx_age_stuno_name ON student;

CREATE INDEX idx_age_stuno ON student(age,stuno);
```

  当然可以。

##### filesort算法：双路排序和单路排序

  排序的字段若不在索引列上，则filesort会有两种算法：双路排序和单路排序

**双路排序 （慢）**

- MySQL 4.1之前是使用双路排序 ，字面意思就是两次扫描磁盘，最终得到数据， 读取行指针和 order by列 ，对他们进行排序，然后扫描已经排序好的列表，按照列表中的值重新从列表中读取对应的数据输出
- 从磁盘取排序字段，在buffer进行排序，再从磁盘取其他字段 。

  取一批数据，要对磁盘进行两次扫描，众所周知，IO是很耗时的，所以在mysql4.1之后，出现了第二种改进的算法，就是单路排序。

**单路排序 （快）**

  从磁盘读取查询需要的所有列 ，按照order by列在buffer对它们进行排序，然后扫描排序后的列表进行输出， 它的效率更快一些，避免了第二次读取数据。并且把随机IO变成了顺序IO，但是它会使用更多的空间， 因为它把每一行都保存在内存中了。

**结论及引申出的问题**

- 由于单路是后出的，总体而言好过双路
- 但是用单路有问题
  - 在sort_buffer中，单路要比多路多占用很多空间，因为单路是把所有字段都取出，所以有可能取出的数据的总大小超出了`sort_buffer`的容量，导致每次只能取`sort_buffer`容量大小的数据，进行排序（创建tmp文件，多路合并），排完再取sort_buffer容量大小，再排...从而多次I/O。
  - 单路本来想省一次I/O操作，反而导致了大量的I/O操作，反而得不偿失。

**优化策略**

**1. 尝试提高 sort_buffer_size**

* 不管用哪种算法，提高这个参数都会提高效率，要根据系统的能力去提高，因为这个参数是针对每个进程（connection）的1M-8M之间调整。MySQL5.7，InnoDB存储引擎默认值是1048576字节，1MB。

```mysql
SHOW VARIABLES LIKE '%sort_buffer_size%';
```

**2. 尝试提高 max_length_for_sort_data**

* 提高这个参数，会增加用改进算法的概率。

```mysql
SHOW VARIABLES LIKE '%max_length_for_sort_data%';  #默认1024字节
```

* 但是如果设的太高，数据总容量超出sort_buffer_size的概率就增大，明显症状是高的磁盘I/O活动和低的处理器使用率。如果需要返回的列的总长度大于max_length_for_sort_data，使用双路算法，否则使用单路算法
  1024-8192字节之间调整。

**3. Order by 时select * 是一个大忌。最好只Query需要的字段。**

* 当Query的字段大小总和小于max_length_for_sort_data，而且排序字段不是TEXT | BLOB类型时，会用改
  进后的算法一一单路排序，否则用老算法一一多路排序。
* 两种算法的数据都有可能超出sort_buffer_size的容量，超出之后，会创建tmp文件进行合并排序，导致多次
  I/O，但是用单路排序算法的风险会更大一些，所以要`提高sort_buffer_size`。

#### GROUP BY优化

- group by 使用索引的原则几乎跟order by一致 ，group by 即使没有过滤条件用到索引，也可以直接使用索引。
- group by 先排序再分组，遵照索引建的最佳左前缀法则
- 当无法使用索引列，增大 max_length_for_sort_data 和 sort_buffer_size 参数的设置
- where效率高于having，能写在where限定的条件就不要写在having中了
- 减少使用order by，和业务沟通能不排序就不排序，或将排序放到程序端去做。Order by、group by、distinct这些语句较为耗费CPU，数据库的CPU资源是极其宝贵的。
- 包含了order by、group by、distinct这些查询的语句，where条件过滤出来的结果集请保持在1000行 以内，否则SQL会很慢。

#### 优化分页查询

  一般分页查询时，通过创建覆盖索引能够比较好地提高性能。一个常见又非常头疼的问题就是limit 2000000，10
，此时需要MySQL排序前2000010记录，仅仅返回2000000-2000010的记录，其他记录丢弃，查询排序的代价非常大。

```mysql
# type 为 ALL
EXPLAIN SELECT * FROM student LIMIT 2000000,10；
```

**优化思路一**

  在索引上完成排序分页操作，最后根据主键关联回原表查询所需要的其他列内容。

```mysql
EXPLAIN SELECT * FROM student t,(SELECT id FROM student ORDER BY id LIMIT 2000000,10) a 
WHERE t.id = a.id;
```

  先通过主键id进行排序，查询2000000的数据，然后再分页。查询到的数据（如果需要回表操作就先进行回表操作）再进行等值匹配就可以了。

**优化思路二**

  该方案适用于主键自增的表，可以把Limit 查询转换成某个位置的查询 。

```mysql
EXPLAIN SELECT * FROM student WHERE id > 2000000 LIMIT 10;
```

  先查询id>2000000的数据，再取10条数据。

#### 优先考虑覆盖索引

##### 什么是覆盖索引？

**理解方式一**：索引是高效找到行的一个方法，但是一般数据库也能使用索引找到一个列的数据，因此它不必读取整个行。毕竟索引叶子节点存储了它们索引的数据；当能通过读取索引就可以得到想要的数据，那就不需要读取行了。**一个索引包含了满足查询结果的数据就叫做覆盖索引**。

**理解方式二**：非聚簇复合索引的一种形式，它包括在查询里的SELECT、JOIN和WHERE子句用到的所有列 （即建索引的字段正好是覆盖查询条件中所涉及的字段）。

简单说就是， `索引列+主键` 包含 `SELECT 到 FROM之间查询的列` 。

**举例一：**

```mysql
# 删除之前的索引
DROP INDEX idx_age_stuno ON student;
# 创建索引
CREATE INDEX idx_age_name ON student(age, NAME);

# 索引失效
EXPLAIN SELECT * FROM student WHERE age <> 20;
# 索引生效
EXPLAIN SELECT age, name FROM student WHERE age <> 20;
```

  并不是只要出现不等于就会索引失效，优化器是需要考虑成本来看是否需要索引。

  首先，对于第一句查询，MySQL需要进行一次回表操作，MySQL认为回表操作不如全表扫描，所以就没有使用索引。对于第二句查询，因为不需要回表，MySQL就使用到了索引。

**举例二：**

```mysql
EXPLAIN SELECT * FROM student WHERE NAME LIKE '%abc';
```

```mysql
CREATE INDEX idx_age_name ON student(age, NAME);
EXPLAIN SELECT id,age,NAME FROM student WHERE NAME LIKE '%abc';
```

  并不是只要出现开头模糊查询就会索引失效，优化器是需要考虑成本来看是否需要索引。

  首先，对于第一句查询，MySQL需要进行一次回表操作，MySQL认为回表操作不如全表扫描，所以就没有使用索引。对于第二句查询，因为不需要回表，MySQL就使用到了索引。  

  上述都使用到了声明的索引，下面的情况则不然，查询列依然多了classId,结果是未使用到索引：

```mysql
EXPLAIN SELECT id,age,NAME,classId FROM student WHERE NAME LIKE '%abc';
```

##### 覆盖索引的利弊

**好处：**

**1.避免Innodb表进行素引的二次查询（回表）**

  Innodb是以聚集索引的顺序来存储的，对于Innodb来说，二级索引在叶子节点中所保存的是行的主键信息，如果是用二级索引查询数据，在查找到相应的键值后，还需通过主键进行二次查询才能获取我们真实所需要的数据

  在覆盖索引中，二级素引的键值中可以获取所要的数据，避免了对主键的二次查询，减少了IO操作，提升了查询效率。

**2.可以把随机IO变成顺序IO加快查询效率**

  由于覆盖索引是按键值的顺序存储的，对于IO密集型的范围查找来说，对比随机从磁盘读取每一行的数据IO要少得多，因此利用覆盖索引在访问时也可以把磁盘的随机读取的IO转变成索引查找的顺序IO。

**由于覆盖索引可以减少树的搜索次数，显著提升查询性能，所以使用覆盖索引是一个常用的性能优化手段。**

**弊端：**

  索引字段的维护总是有代价的。因此，在建立冗余索引来支持覆盖索引时就需要权衡考虑了。这是业务DBA，或者称为业务数据架构师的工作。

#### 如何给字符串添加索引

  有一张教师表，表定义如下：

```mysql
create table teacher(
ID bigint unsigned primary key,
email varchar(64),
...
)engine=innodb;
```

  讲师要使用邮箱登录，所以业务代码中一定会出现类似于这样的语句：

```mysql
select col1, col2 from teacher where email='xxx';
```

  如果email这个字段上没有索引，那么这个语句就只能做 `全表扫描` 。

##### 前缀索引

  MySQL是支持前缀索引的。默认地，如果你创建索引的语句不指定前缀长度，那么索引就会包含整个字符串。

```mysql
alter table teacher add index index1(email);
#或
alter table teacher add index index2(email(6));
```

  这两种不同的定义在数据结构和存储上有什么区别呢？下图就是这两个索引的示意图。

![image-20220912184714660](D:/typora复制的图片/image-20220912184714660.png)

  以及

![image-20220912185419701](D:/typora复制的图片/image-20220912185419701.png)

**如果使用的是index1**（即email整个字符串的索引结构），执行顺序是这样的：

  1、index1索引树满足索引是' [zhangssxxxx.com](mailto:zhangssxyz@xxx.com) '从价值记录@的值记录，取得ID2的；

  2、到主键上查到主键值是ID2的行，判断email的值是正确的，将这行记录加入结果集；

  3、取index1个索引树上刚刚查到的位置的下一条记录，发现已经不满足[email='zhangssxyz@xxx.com](mailto:zhangssxyz@xxx.com) '的条件了，循环结束。

  这个过程中，只需要回主索引取一次数据，所以系统认为只扫描一行键。

**如果使用的是index2**（即email(6)索引结构），执行顺序是这样的：

  1、index2索引树找到从索引值是'zhangs'的记录，找到的第一个是ID1；

  2、到主键上查到主键值是ID1的行，判断出email的值不是' [zhangssxyz@xxx.com](mailto:zhangssxyz@xxx.com) '，这行记录丢弃；

  3、取index2上的第一条结果查到的下一条记录，仍然发现是'zhangs'，获取ID2，再到索引ID上取整行然后判断，这次对了，将这行记录加入集；

  4、重复上一步，直到在idxe2上取到的值不是'张'时，循环结束。

  也就是说**使用前缀索引，定义好长度，就可以做到既节省空间，又不用额外增加太多的查询成本**。前面 已经讲过区分度，区分度越高越好。因为区分度越高，意味着重复的键值越少。

##### 索引索引对覆盖索引的影响

> > 结论：使用索引查询就用不上索引对性能的优化了，这也是你在选择是否使用索引查询时需要考虑的因素。

#### 索引下推

##### 使用前后对比

  Index Condition Pushdown(ICP)是MySQL 5.6中新特性，是一种在存储引擎层使用索引过滤数据的一种优化方式。

* 如果没有ICP，存储引擎会遍历索引以定位基表中的行，并将它们返回给MySQL服务器，由MySQL服务器评估WHERE后面的条件是否保留行。
* 启用ICP后，如果部分WHERE条件可以仅使用索引中的列进行筛选，则MySQL服务器会把这部分WHERE条件放到存储引擎筛选。然后，存储引擎通过使用索引条目来筛选数据，并且只有在满足这一条件时才从表中读取行。
  * 好处：ICP可以减少存储引擎必须访问基表的次数和MySQL服务器必须访问存储引擎的次数
  * 但是，ICP的加速效果取决于在存储引擎内通过ICP筛选掉的数据的比例

**举例**

```mysql
EXPLAIN SELECT * FROM s1 WHERE key1 > 'z' AND key1 LIKE '%a';
```

  首先key1 > ‘z’，MySQL会先进行筛选过滤，假设过滤出100条数据，然后通过索引进行回表拿到100条真实数据，再对100条数据进行模糊查询，然而这只是我们的想法。当MySQL查到100条索引数据时，并没有先进行回表，而是将索引往下推，也就是先进行模糊匹配，然后再进行回表操作。

#####  ICP的开启/关闭

- 默认情况下启用索引条件下推。可以通过设置系统变量`optimizer_switch`控制`index_condition_pushdown`

```mysql
# 打开索引下推
SET optimizer_switch = 'index_condition_pushdown=on';

# 关闭索引下推
SET optimizer_switch = 'index_condition_pushdown=off';
```

- 当使用输出索引条件下推是，`EXPLAIN`语句结果中`Extra`列内容显示为`Using index condition`。

##### ICP使用案例

```mysql
，CREATE TABLE `people` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `zipcode` VARCHAR(20) COLLATE utf8_bin DEFAULT NULL,
  `firstname` VARCHAR(20) COLLATE utf8_bin DEFAULT NULL,
  `lastname` VARCHAR(20) COLLATE utf8_bin DEFAULT NULL,
  `address` VARCHAR(50) COLLATE utf8_bin DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `zip_last_first` (`zipcode`,`lastname`,`firstname`)
) ENGINE=INNODB AUTO_INCREMENT=5 DEFAULT CHARSET=utf8mb3 COLLATE=utf8_bin;


INSERT INTO `people` VALUES 
('1', '000001', '三', '张', '北京市'), 
('2', '000002', '四', '李', '南京市'), 
('3', '000003', '五', '王', '上海市'), 
('4', '000001', '六', '赵', '天津市');
```

  为该表定义联合索引zip_last_first(zipcode,lastname,firstname)。如果我们知道一个人的邮编，但是不确定这个人的姓氏我们可以进行如下检索：

```mysql
EXPLAIN SELECT * FROM people
WHERE zipcode='000001'
AND lastname LIKE '%张%'
AND address LIKE '%北京市%';
```

  执行查看SQL的查询计划，Extra中显示了Using index condition，这表示使用了素引下推。另外，Using where表示条件中包含需要过滤的非索引列的数据，即address LIKE %北京币% 这个条件并不是索引列，需要在服务端过滤掉。

  因为lastname字段是联合索引中紧挨着zipcode字段的，虽然上面的模糊查询会使lastname字段索引失效，但是会使用到索引下推。也就是WHERE之后，先进行模糊查询，然后在回表把真实数据取出。

  如果不想出现Using where，把 address LIKE “%北京市%” 去掉即可。

```mysql
EXPLAIN SELECT * FROM people
WHERE zipcode='000001'
AND lastname LIKE '张%'
AND firstname LIKE '三%';
```

  使用了索引下推。

##### 开启和关闭ICP的性能对比

  创建存储过程，主要目的就是插入很多000001的数据，这样查询的时候为了在存储引擎层做过滤，减少IO，也为了减少缓冲池（缓存数据页，没有IO）的作用。

```mysql
#创建存储过程，向people表中添加1000000条数据，测试ICP开启和关闭状态下的性能
DELIMITER //
CREATE PROCEDURE  insert_people( max_num INT )
BEGIN  
DECLARE i INT DEFAULT 0;   
 SET autocommit = 0;    
 REPEAT  
 SET i = i + 1;  
 INSERT INTO people ( zipcode,firstname,lastname,address ) 
 VALUES ('000001', '六', '赵', '天津市');  
 UNTIL i = max_num  
 END REPEAT;  
 COMMIT; 
END //

DELIMITER ;
```

  调用存储过程

```mysql
CALL insert_people(1000000);
```

  首先打开`porfiling`。

```mysql
set poriling = 1;
```

  执行SQL语句，此时默认打开索引下推。

```mysql
SELECT * FROM people WHERE zipcode='000001' AND lastname LIKE '%张%';
```

  再次执行SQL语句，不使用索引下推。

```mysql
SELECT /*+ no_icp (people) */ * FROM people WHERE zipcode='000001' AND lastname LIKE '%张%';
```

  no_icp表示不使用ICP。

  查看所有的porfiles

```mysql
SHOW porfiles\G
```

  多次测试效率对比来看，使用ICP优化的查询效率会好一些这里建议多存储一些数据效果更明显。

##### 使用前后的扫描过程

  **在不使用ICP索引扫描的过程：** 

  storage层：只将满足index key条件的索引记录对应的整行记录取出，返回给server层 

  server 层：对返回的数据，使用后面的where条件过滤，直至返回最后一行。

  **使用ICP扫描的过程：** 

  storage层： 首先将index key条件满足的索引记录区间确定，然后在索引上使用index filter进行过滤。将满足的index filter条件的索引记录才去回表取出整行记录返回server层。不满足index filter条件的索引记录丢弃，不回 表、也不会返回server层。

  server 层： 对返回的数据，使用table filter条件做最后的过滤。

  **使用前后的成本差别** 

  使用前，存储层多返回了需要被index filter过滤掉的整行记录 

  使用ICP后，直接就去掉了不满足index filter条件的记录，省去了他们回表和传递到server层的成本。 ICP的 加速效果 取决于在存储引擎内通过 ICP筛选掉的数据的比例。

##### ICP的使用条件

  1、如果表的访问类型为 range 、 ref 、 eq_ref 或者 ref_or_null 可以使用ICP。

  2、ICP可以使用`InnoDB`和`MyISAM`表，包括分区表`InnoDB`和`MyISAM`表

  3、对于`InnoDB`表，ICP仅用于`二级索引`。ICP的目标是减少全行读取次数，从而减少I/O操作。

  4、当SQL使用索引覆盖时，不支持ICP。因为这种情况下使用ICP不会减少I/O。

  5、相关子查询的条件不能使用ICP。

#### 普通索引 vs 唯一索引

  **从性能的角度考虑，你选择唯一索引还是普通索引呢？选择的依据是什么呢？** 

  假设，我们有一个主键列为ID的表，表中有字段k，并且在k上有索引，假设字段 k 上的值都不重复。 

  这个表的建表语句是：

```mysql
create table test(
id int primary key,
k int not null,
name varchar(16),
index (k)
)engine=InnoDB;
```

  表中R1~R5的(ID,k)值分别为(100,1)、(200,2)、(300,3)、(500,5)和(600,6)。

##### 查询过程

  假设，执行查询的语句是 select id from test where k=5。 

* 对于普通索引来说，查找到满足条件的第一个记录(5,500)后，需要查找下一个记录，直到碰到第一 个不满足k=5条件的记录。 
* 对于唯一索引来说，由于索引定义了唯一性，查找到第一个满足条件的记录后，就会停止继续检索。 

  那么，这个不同带来的性能差距会有多少呢？答案是， 微乎其微 。

##### 更新过程 

  为了说明普通索引和唯一索引对更新语句性能的影响这个问题，介绍一下change buffer。 

  当需要更新一个数据页时，如果数据页在内存中就直接更新，而如果这个数据页还没有在内存中的话， 在不影响数据一致性的前提下， InooDB会将这些更新操作缓存在change buffer中 ，这样就不需要从磁 盘中读入这个数据页了。在下次查询需要访问这个数据页的时候，将数据页读入内存，然后执行change buffer中与这个页有关的操作。通过这种方式就能保证这个数据逻辑的正确性。 

  将change buffer中的操作应用到原数据页，得到最新结果的过程称为 merge 。除了访问这个数据页会触发merge外，系统有 后台线程会定期 merge。在 数据库正常关闭（shutdown） 的过程中，也会执行merge 操作。 

  如果能够将更新操作先记录在change buffer， 减少读磁盘 ，语句的执行速度会得到明显的提升。而且， 数据读入内存是需要占用 buffer pool 的，所以这种方式还能够避免占用内存 ，提高内存利用率。 

  唯一索引的更新就不能使用change buffer ，实际上也只有普通索引可以使用。 

  如果要在这张表中插入一个新记录(4,400)的话，InnoDB的处理流程是怎样的？

#####  change buffer的使用场景 

  1、普通索引和唯一索引应该怎么选择？其实，这两类索引在查询能力上是没差别的，主要考虑的是对更新性能的影响。所以，建议你尽量选择普通索引 。 

  2、在实际使用中会发现， 普通索引 和 change buffer 的配合使用，对于 数据量大 的表的更新优化 还是很明显的。 

  3、如果所有的更新后面，都马上 伴随着对这个记录的查询 ，那么你应该关闭change buffer 。而在 其他情况下，change buffer都能提升更新性能。 

  4、由于唯一索引用不上change buffer的优化机制，因此如果业务可以接受 ，从性能角度出发建议优先考虑非唯一索引。但是如果"业务可能无法确保"的情况下，怎么处理呢？ 

* 首先， 业务正确性优先 。我们的前提是“业务代码已经保证不会写入重复数据”的情况下，讨论性能 问题。如果业务不能保证，或者业务就是要求数据库来做约束，那么没得选，必须创建唯一索引。 这种情况下，本节的意义在于，如果碰上了大量插入数据慢、内存命中率低的时候，给你多提供一 个排查思路。 
* 然后，在一些“ 归档库 ”的场景，你是可以考虑使用唯一索引的。比如，线上数据只需要保留半年， 然后历史数据保存在归档库。这时候，归档数据已经是确保没有唯一键冲突了。要提高归档效率， 可以考虑把表里面的唯一索引改成普通索引。

#### 其他查询优化策略

##### EXISTS 和 IN 的区分

**问题**：

  不太理解哪种情况下应该使用EXISTS，哪种情况应该用IN。选择的标准是看能否使用表的索引吗？

**回答**：

  索引是个前提，其实选择与否还是要看表的大小。你可以将选择的标准理解为小表驱动大表。在这种方式下效率是最高的。

  比如这样：

```mysql
SELECT * FROM A WHERE cc IN (SELECT cc FROM B);

SELECT * FROM A WHERE EXISTS (SELECT cc FROM BWHERE B.cc = A.cc);
```

  当A小于B时，用EXISTS。因为EXISTS的实现，相当于外表循环，实现的逻辑类似于：

```java
for i in A
	for j in B
    if j.cc == i.cc then
```

  当B小于A时用IN，因为实现的逻辑类似于：

```java
for i in B
	for j in A
 		if j.cc==i.cc then
```

  哪个表小就用哪个表来驱动，A表小就用EXISTS，B表小就用IN。

##### COUNT(*)与COUNT(具体字段)效率

  问：在MySQL中统计数据表的行数，可以使用三种方式： `SELECT COUNT(*)` 、 `SELECT COUNT(1)` 和 `SELECT COUNT(具体字段)` ，使用这三者之间的查询效率是怎样的？

  答：

  前提：如果你要统计的是某个字段的非空数据行数，则另当别论，毕竟比较执行效率的前提是结果一样才可以。

  **环节1**：`COUNT（*）`和`COUNT（1)`都是对所有结果进行`COUNT`，`COUNT（*）`和`COUNT(1）`本质上并没有区别（二者
执行时间可能略有差别，不过你还是可以把它俩的执行效率看成是相等的）。如果有WHERE子句，则是对所有符合筛选条件的数据行进行统计；如果没有WHERE子句，则是对数据表的数据行数进行统计。

  **环节2**：如果是MyISAM存储引擎，统计数据表的行数只需要O（1）的复杂度，这是因为每张MyISAM的数据表都有一个meta信息存储了`row_count`值，而一致性则由表级锁来保证。

  如果是InnoDB存储引擎，因为InnoDB支持事务，采用行级锁和MVCC机制，所以无法像MyISAM一样，维护一个row_count变量，因此需要采用`扫描全表`，是`O(n)`的复杂度，进行循环+计数的方式来完成统计。

  环节3： 在InnoDB引擎中，如果采用`COUNT（具体字段）`来统计数据行数，要尽量采用二级索引。因为主键采用的索引是聚族索引，聚族索引包含的信息多，明显会大于二级索引（非聚族索引）。对于`COUNT（*）`和`COUNT（1）`
来说，它们不需要查找具体的行，只是统计行数，系统会`自动`采用占用空间更小的二级索引来进行统计。 

  如果有多个二级索引，会使用key_len小的二级索引进行扫描。当没有二级索引的时候，才会采用主键索引来进行统计。

##### 关于SELECT(*)

  在表查询中，建议明确字段，不要使用`*`作为查询的字段列表，推荐使用SELECT<字段列表>查询。原因： 

  1、MySQL在解析的过程中，会通过`查询数据字典`将`*`按序转换成所有列名，这会大大的耗费资源和时间

  2、无法使用覆盖索引

##### LIMIT 1 对优化的影响

  针对的是会扫描全表的 SQL 语句，如果你可以确定结果集只有一条，那么加上 `LIMIT 1 `的时候，当找到一条结果的时候就不会继续扫描了，这样会加快查询速度。 

  如果数据表已经对字段建立了唯一索引，那么可以通过索引进行查询，不会全表扫描的话，就不需要加上 `LIMIT 1` 了。

##### 多使用COMMIT

  只要有可能，在程序中尽量多使用 COMMIT，这样程序的性能得到提高，需求也会因为 COMMIT 所释放 的资源而减少。 

  COMMIT 所释放的资源： 

* 回滚段上用于恢复数据的信息 
* 被程序语句获得的锁 
* redo / undo log buffer 中的空间 
* 管理上述 3 种资源中的内部花费

#### 淘宝数据库，主键如何设计的？

  聊一个实际问题：淘宝的数据库，主键是如何设计的？

  某些错的离谱的答案还在网上年复一年的流传着，甚至还成为了所谓的MySQL军规。其中，一个最明显的错误就是关于MySQL的主键设计。

  大部分人的回答如此自信：用8字节的 BIGINT 做主键，而不要用INT。 `错 `！

  这样的回答，只站在了数据库这一层，而没有 `从业务的角度` 思考主键。主键就是一个自增ID吗？站在 2022年的新年档口，用自增做主键，架构设计上可能 `连及格都拿不到` 。

##### 自增ID的问题

  自增ID做主键，简单易懂，几乎所有数据库都支持自增类型，只是实现上各自有所不同而已。自增ID除了简单，其他都是缺点，总体来看存在以下几方面的问题： 

**1. 可靠性不高** 

  存在自增ID回溯的问题，这个问题直到最新版本的MySQL 8.0才修复。 

**2. 安全性不高** 

  对外暴露的接口可以非常容易猜测对应的信息。比如：/User/1/这样的接口，可以非常容易猜测用户ID的 值为多少，总用户数量有多少，也可以非常容易地通过接口进行数据的爬取。 

**3. 性能差** 

  自增ID的性能较差，需要在数据库服务器端生成。 

**4. 交互多** 

  业务还需要额外执行一次类似 last_insert_id() 的函数才能知道刚才插入的自增值，这需要多一次的 网络交互。在海量并发的系统中，多1条SQL，就多一次性能上的开销。 

**5. 局部唯一性** 

  最重要的一点，自增ID是局部唯一，只在当前数据库实例中唯一，而不是全局唯一，在任意服务器间都是唯一的。对于目前分布式系统来说，这简直就是噩梦。

##### 业务字段做主键

  为了能够唯一地标识一个会员的信息，需要为 会员信息表 设置一个主键。那么，怎么为这个表设置主 键，才能达到我们理想的目标呢？ 这里我们考虑业务字段做主键。 

  表数据如下：

![image-20220913112535002](D:/typora复制的图片/image-20220913112535002.png)

  在这个表里，哪个字段比较合适呢？

  **选择卡号（cardno）**

  会员卡号（cardno）看起来比较合适，因为会员卡号不能为空，而且有唯一性，可以用来 标识一条会员 记录。

  不同的会员卡号对应不同的会员，字段“cardno”唯一地标识某一个会员。如果都是这样，会员卡号与会 员一一对应，系统是可以正常运行的。 

  但实际情况是， 会员卡号可能存在重复使用 的情况。比如，张三因为工作变动搬离了原来的地址，不再 到商家的门店消费了 （退还了会员卡），于是张三就不再是这个商家门店的会员了。但是，商家不想让 这个会 员卡空着，就把卡号是“10000001”的会员卡发给了王五。 

  从系统设计的角度看，这个变化只是修改了会员信息表中的卡号是“10000001”这个会员 信息，并不会影 响到数据一致性。也就是说，修改会员卡号是“10000001”的会员信息， 系统的各个模块，都会获取到修 改后的会员信息，不会出现“有的模块获取到修改之前的会员信息，有的模块获取到修改后的会员信息， 而导致系统内部数据不一致”的情况。因此，从 信息系统层面 上看是没问题的。 

  但是从使用 系统的业务层面 来看，就有很大的问题 了，会对商家造成影响。 

  比如，我们有一个销售流水表（trans），记录了所有的销售流水明细。2020 年 12 月 01 日，张三在门店 购买了一本书，消费了 89 元。那么，系统中就有了张三买书的流水记录，

  接着，我们查询一下 2020 年 12 月 01 日的会员销售记录：

```mysql
SELECT b.membername,c.goodsname,a.quantity,a.salesvalue,a.transdate
FROM demo.trans AS a
JOIN demo.membermaster AS b
JOIN demo.goodsmaster AS c
ON (a.cardno = b.cardno AND a.itemnumber=c.itemnumber);
```

  如果会员卡“10000001”又发给了王五，我们会更改会员信息表。导致查询时：

```mysql
SELECT b.membername,c.goodsname,a.quantity,a.salesvalue,a.transdate
FROM demo.trans AS a
JOIN demo.membermaster AS b
JOIN demo.goodsmaster AS c
ON (a.cardno = b.cardno AND a.itemnumber=c.itemnumber);
```

  这次得到的结果是：王五在 2020 年 12 月 01 日，买了一本书，消费 89 元。显然是错误的！结论：千万 不能把会员卡号当做主键。

  **选择会员电话 或 身份证号**

  会员电话可以做主键吗？不行的。在实际操作中，手机号也存在 被运营商收回 ，重新发给别人用的情况。 

  那身份证号行不行呢？好像可以。因为身份证决不会重复，身份证号与一个人存在一一对 应的关系。可 问题是，身份证号属于 个人隐私 ，顾客不一定愿意给你。要是强制要求会员必须登记身份证号，会把很 多客人赶跑的。其实，客户电话也有这个问题，这也是我们在设计会员信息表的时候，允许身份证号和 电话都为空的原因。

  **所以，建议尽量不要用跟业务有关的字段做主键。毕竟，作为项目设计的技术人员，我们谁也无法预测 在项目的整个生命周期中，哪个业务字段会因为项目的业务需求而有重复，或者重用之类的情况出现。**

> > 经验： 
> >
> > 刚开始使用 MySQL 时，很多人都很容易犯的错误是喜欢用业务字段做主键，想当然地认为了解业 务需求，但实际情况往往出乎意料，而更改主键设置的成本非常高。

##### 淘宝的主键设计

  在淘宝的电商业务中，订单服务是一个核心业务。请问， 订单表的主键 淘宝是如何设计的呢？是自增ID 吗？ 打开淘宝，看一下订单信息

  订单号不是自增ID！我们详细看下上述4个订单号：

```
1550672064762308113
1481195847180308113
1431156171142308113
1431146631521308113
```

  订单号是19位的长度，且订单的最后5位都是一样的，都是08113。且订单号的前面14位部分是单调递增 的。 大胆猜测，淘宝的订单ID设计应该是：

```
订单ID = 时间 + 去重字段 + 用户ID后6位尾号
```

  这样的设计能做到全局唯一，且对分布式系统查询及其友好。

##### 推荐的主键设计

  `非核心业务` ：对应表的主键自增ID，如告警、日志、监控等信息。 

  `核心业务` ：**主键设计至少应该是全局唯一且是单调递增**。全局唯一保证在各系统之间都是唯一的，单调 递增是希望插入时不影响数据库性能。 

  这里推荐最简单的一种主键设计：UUID。

  **UUID的特点：** 

  全局唯一，占用36字节，数据无序，插入性能差。

  **认识UUID**： 

* 为什么UUID是全局唯一的？ 
* 为什么UUID占用36个字节？ 
* 为什么UUID是无序的？

  MySQL数据库的UUID组成如下所示：

```mysql
UUID = 时间+UUID版本（16字节）- 时钟序列（4字节） - MAC地址（12字节）
```

  我们以UUID值e0ea12d4-6473-11eb-943c-00155dbaa39d举例：

![image-20220913121358581](D:/typora复制的图片/image-20220913121358581.png)

  `为什么UUID是全局唯一的？` 

在UUID中时间部分占用60位，存储的类似TIMESTAMP的时间戳，但表示的是从1582-10-15 00：00：00.00 到现在的100ns的计数。可以看到UUID存储的时间精度比TIMESTAMPE更高，时间维度发生重复的概率降 低到1/100ns。

时钟序列是为了避免时钟被回拨导致产生时间重复的可能性。MAC地址用于全局唯一。 

  `为什么UUID占用36个字节？` 

  UUID根据字符串进行存储，设计时还带有无用"-"字符串，因此总共需要36个字节。 

  `为什么UUID是随机无序的呢？` 

  因为UUID的设计中，将时间低位放在最前面，而这部分的数据是一直在变化的，并且是无序。

**改造UUID** 

  若将时间高低位互换，则时间就是单调递增的了，也就变得单调递增了。MySQL 8.0可以更换时间低位和 时间高位的存储方式，这样UUID就是有序的UUID了。 

  MySQL 8.0还解决了UUID存在的空间占用的问题，除去了UUID字符串中无意义的"-"字符串，并且将字符 串用二进制类型保存，这样存储空间降低为了16字节。 

  可以通过MySQL8.0提供的uuid_to_bin函数实现上述功能，同样的，MySQL也提供了bin_to_uuid函数进行 转化：

```mysql
SET @uuid = UUID();
SELECT @uuid,uuid_to_bin(@uuid),uuid_to_bin(@uuid,TRUE);
```

  **通过函数uuid_to_bin(@uuid,true)将UUID转化为有序UUID了**。全局唯一 + 单调递增，这不就是我们想要的主键！

**有序UUID性能测试**

  16字节的有序UUID，相比之前8字节的自增ID，性能和存储空间对比究竟如何呢？ 

  我们来做一个测试，插入1亿条数据，每条数据占用500字节，含有3个二级索引，最终的结果如下所示： 

![image-20220913122531254](D:/typora复制的图片/image-20220913122531254.png)

  从上图可以看到插入1亿条数据有序UUID是最快的，而且在实际业务使用中有序UUID在 业务端就可以生 成 。还可以进一步减少SQL的交互次数。 

  另外，虽然有序UUID相比自增ID多了8个字节，但实际只增大了3G的存储空间，还可以接受。

> > 在当今的互联网环境中，非常不推荐自增ID作为主键的数据库设计。更推荐类似有序UUID的全局唯一的实现。 
> >
> > 另外在真实的业务系统中，主键还可以加入业务和系统属性，如用户的尾号，机房的信息等。这样 的主键设计就更为考验架构师的水平了。

**如果不是MySQL8.0 怎么办？**

  手动赋值字段做主键！ 

  比如，设计各个分店的会员表的主键，因为如果每台机器各自产生的数据需要合并，就可能会出现主键 重复的问题。 

  可以在总部 MySQL 数据库中，有一个管理信息表，在这个表中添加一个字段，专门用来记录当前会员编 号的最大值。 

  门店在添加会员的时候，先到总部 MySQL 数据库中获取这个最大值，在这个基础上加 1，然后用这个值 作为新会员的“id”，同时，更新总部 MySQL 数据库管理信息表中的当 前会员编号的最大值。 

  这样一来，各个门店添加会员的时候，都对同一个总部 MySQL 数据库中的数据表字段进 行操作，就解 决了各门店添加会员时会员编号冲突的问题。



### 数据库的设计规范

#### 为什么需要数据库设计

  **我们在设计数据表的时候，要考虑很多问题。**比如

* 用户都需要什么数据？需要在数据表中保存哪些数据？
* 如何保证数据表中数据的正确性，当插入、删除、更新的时候该进行怎样的约束检查？
* 如何降低数据表的数据冗余度，保证数据表不会因为用户量的增长而迅速扩张
* 如何让负责数据库维护的人员更方便地使用数据库？
* 使用数据库的应用场景也各不相同，可以说针对不同的情况，设计出来的数据表可能千差万别

  **现实情况中，面临的场景：**

  当数据库运行了一段时间之后，我们才发现数据表设计的有问题。重新调整数据表的结构，就需要做迁移，还有可能影响程序的业务逻辑，以及网站正常的访问

  **如果是糟糕的数据库设计可能会造成以下问题**

* 数据冗余、信息重复，存储空间浪费
* 数据更新、插入、删除的异常
* 无法正确表示信息
* 丢失有效信息
  ，程序性能差

  **良好的数据库设计则有以下优点**

* 节省数据的存储空间
* 能够保证数据的完整性
* 方便进行数据库应用系统的开发

  总之，开始设置数据库的时候，我们就需要重视数据表的设计。为了建立`冗余较小`、`结构合理`的数据库，设计数据库时必须遵循一定的规则。

#### 范 式

##### 范式简介

  **在关系型数据库中，关于数据表设计的基本原则、规则就称为范式。**可以理解为，一张数据表的设计结构需要满足的某种设计标准的`级别`。要想设计一个结构合理的关系型数据库，必须满足一定的范式。

  范式的英文名称是Normal Form，简称NF。它是英国人E.F.Codd在上个世纪70年代提出关系数据库模型后总
结出来的，范式是关系数据库理论的基础，也是我们在设计数据库结构过程中所要遵循的`规则`和`指导方法`。

##### 范式都包括哪些

  目前关系型数据库有六种常见范式，按照范式级别，从低到高分别是：**第一范式（1NF）**、**第二范式 （2NF）**、**第三范式（3NF）**、**巴斯-科德范式（BCNF）**、第四范式(4NF）和**第五范式（5NF，又称完美范式）**。

  数据库的范式设计越高阶，冗余度就越低，同时高阶的范式一定符合低阶范式的要求，满足最低要求的范式是第
一范式（1NF）。在第一范式的基础上进一步满足更多规范要求的称为第二范式（2NF），其余范式以次类推。

  一般来说，在关系型数据库设计中，最高也就遵循到BCNF，普遍还是3NF。但也不绝对，有时候为了提高某
些查询性能，我们还需要破坏范式规则，也就是`反规范化`。

##### 键和相关属性的概念

  范式的定义会使用到主键和候选键，数据库中的键（Key）由一个或者多个属性组成。数据表中常用的几种键和属性的定义：

* 超键：能唯一标识元组的属性集叫做超键
* 候选键：如果超键不包括多余的属性，那么这个超键就是候选键
* 主键：用户可以从候选键中选择一个作为主键
* 外键：如果数据表R1中的某属性集不是R1的主键，而是另一个数据表R2的主键，那么这个属性集就是数
  据表R1的外键。
* 主属性：包含在任一候选键中的属性称为主属性。 
* 非主属性：与主属性相对，指的是不包含在任何一个候选键中的属性

  通常，我们也将候选键称之为“码”，把主键也称为“主码”。因为键可能是由多个属性组成的，针对单个属性，我
们还可以用主属性和非主属性来进行区分。 

  **举例：**

  这里有两个表
球员表（player）：球员编号姓名|身份证号|年龄|球队编号

  球队表（team）：球队编号|主教练|球队所在地

* 超键：对于球员表来说，超键就是包括球员编号或者身份证号的任意组合，比如（球员编号）（球员编号
  姓名）（身份证号，年龄）等。
* 候选键：就是最小的超键，对于球员表来说，候选键就是（球员编号）或者（身份证号）。
* 主键：我们自己选定，也就是从候选键中选择一个，比如（球员编号）。 
* 外键：球员表中的球队编号。
* 主属性、非主属性：在球员表中，主属性是（球员编号）（身份证号），其他的属性（姓名）（年龄）（球
  队编号）都是非主属性。

##### 第一范式(1st NF)

  第一范式主要是确保数据表中每个字段的值必须具有`原子性`，也就是说数据表中每个字段的值为`不可再次拆分`的最小数据单元。

  我们在设计某个字段的时候，对于字段×来说，不能把字段X拆分成字段×-1和字段X-2。事实上，任何的DBMS
都会满足第一范式的要求，不会将字段进行拆分。

  **举例1：**
假设一家公司要存储员工的姓名和联系方式。它创建一个如下表

![image-20220913134931148](D:/typora复制的图片/image-20220913134931148.png)

  该表不符合1NF，因为规则说“表的每个属性必须具有原子（单个）值”，lisi和zhaoliu员工的emp_mobile值违反
了该规则。为了使表符合1NF，我们应该有如下表数据

![image-20220913135936919](D:/typora复制的图片/image-20220913135936919.png)

  **举例2：** user 表的设计不符合第一范式

| 字段名称  | 字段类型     | 是否是主键 | 说明                                 |
| --------- | ------------ | ---------- | ------------------------------------ |
| id        | INT          | 是         | 主键id                               |
| username  | VARCHAR(30)  | 否         | 用户名                               |
| password  | VARCHAR(50)  | 否         | 密码                                 |
| user_info | VARCHAR(255) | 否         | 用户信息（包含真实姓名、电话、住址） |

  其中，user_info字段为用户信息，可以进一步拆分成更小粒度的字段，不符合数据库设计对第一范式的 要求。将user_info拆分后如下：

| 字段名称  | 字段类型     | 是否是主键 | 说明     |
| --------- | ------------ | ---------- | -------- |
| id        | INT          | 是         | 主键id   |
| username  | VARCHAR(30)  | 否         | 用户名   |
| password  | VARCHAR(50)  | 否         | 密码     |
| user_info | VARCHAR(255) | 否         | 真实姓名 |
| phone     | VARCHAR(100) | 否         | 电话     |
| address   | VARCHAR(100) | 否         | 住址     |

​    **举例3**： 属性的原子性是 主观的 。例如，Employees关系中雇员姓名应当使用1个（fullname）、2个（firstname 和lastname）还是3个（firstname、middlename和lastname）属性表示呢？答案取决于应用程序。如果应 用程序需要分别处理雇员的姓名部分（如：用于搜索目的），则有必要把它们分开。否则，不需要。 

  表1：

| 姓名 | 年龄 | 地址                   |
| ---- | ---- | ---------------------- |
| 张三 | 20   | 广东省广州市三元里78号 |
| 李四 | 24   | 广东省深圳市龙华新区   |

  表2：

| 姓名 | 年龄 | 省     | 市     | 地址       |
| ---- | ---- | ------ | ------ | ---------- |
| 张三 | 20   | 广东省 | 广州市 | 三元里78号 |
| 李四 | 24   | 广东省 | 深圳市 | 龙华新区   |

##### 第二范式(2nd NF)

  第二范式要求，在满足第一范式的基础上，还要**满足数据表里的每一条数据记录，都是可唯一标识的。而且所有非主键字段，都必须完全依赖主键，不能只依赖主键的一部分。**如果知道主键的所有属性的值，就可以检索到任何元组（行）的任何属性的任何值。（要求中的主键，其实可以拓展替换为候选键）。

**举例1：** 

  成绩表 （学号，课程号，成绩）关系中，（学号，课程号）可以决定成绩，但是学号不能决定成绩，课 程号也不能决定成绩，所以“（学号，课程号）→成绩”就是 完全依赖关系 。 

**举例2：** 

  比赛表 player_game ，里面包含球员编号、姓名、年龄、比赛编号、比赛时间和比赛场地等属性，这 里候选键和主键都为（球员编号，比赛编号），我们可以通过候选键（或主键）来决定如下的关系：

```
(球员编号, 比赛编号) → (姓名, 年龄, 比赛时间, 比赛场地，得分)
```

  但是这个数据表不满足第二范式，因为数据表中的字段之间还存在着如下的对应关系：

```
(球员编号) → (姓名，年龄)
(比赛编号) → (比赛时间, 比赛场地)
```

  对于非主属性来说，并非完全依赖候选键。这样会产生怎样的问题呢？

  1、数据冗余 ：如果一个球员可以参加 m 场比赛，那么球员的姓名和年龄就重复了 m-1 次。一个比赛 也可能会有 n 个球员参加，比赛的时间和地点就重复了 n-1 次。 

  2、插入异常 ：如果我们想要添加一场新的比赛，但是这时还没有确定参加的球员都有谁，那么就没 法插入。 

  3、删除异常 ：如果我要删除某个球员编号，如果没有单独保存比赛表的话，就会同时把比赛信息删 除掉。  

  4、更新异常 ：如果我们调整了某个比赛的时间，那么数据表中所有这个比赛的时间都需要进行调 整，否则就会出现一场比赛时间不同的情况。

  为了避免出现上述的情况，我们可以把球员比赛表设计为下面的三张表。

| 表名                        | 属性（字段）                       |
| --------------------------- | ---------------------------------- |
| 球员 player 表              | 球员编号、姓名和年龄等属性         |
| 比赛 game 表                | 比赛编号、比赛时间和比赛场地等属性 |
| 球员比赛关系 player_game 表 | 球员编号、比赛编号和得分等属性     |

  这样的话，每张数据表都符合第二范式，也就避免了异常情况的发生。

> > 1NF 告诉我们字段属性需要是原子性的，而 2NF 告诉我们一张表就是一个独立的对象，一张表只 表达一个意思。

  举例3： 定义了一个名为 Orders 的关系，表示订单和订单行的信息：

![image-20220913151151711](D:/typora复制的图片/image-20220913151151711.png)

  违反了第二范式，因为有非主键属性仅依赖于候选键（或主键）的一部分。例如，可以仅通过orderid找 到订单的 orderdate，以及 customerid 和 companyname，而没有必要再去使用productid。

  修改： Orders表和OrderDetails表如下，此时符合第二范式。

![image-20220913151301496](D:/typora复制的图片/image-20220913151301496.png)

> > 小结：第二范式（2NF）要求实体的属性完全依赖主关键字。如果存在不完全依赖，那么这个属性和主关键字的这一部分应该分离出来形成一个新的实体，新实体与元实体之间是一对多的关系。

##### 第三范式(3rd NF)

  第三范式是在第二范式的基础上，确保数据表中的每一个非主键字段都和主键字段直接相关，也就是说，**要求数据表中的所有非主键字段不能依赖于其他非主键字段**（即，不能存在非主属性A依赖于非主属性B，非主属性
B依赖于主键C的情况，即存在“A→B→C的决定关系）通俗地讲，该规则的意思是所有非主键属性之间不能有依赖关系，必须相互独立。

  这里的主键可以拓展为候选键

**举例1：**

 ` 部门信息表` ：每个部门有部门编号（dept_id）、部门名称、部门简介等信息。 

  `员工信息表 `：每个员工有员工编号、姓名、部门编号。列出部门编号后就不能再将部门名称、部门简介 等与部门有关的信息再加入员工信息表中。 

  如果不存在部门信息表，则根据第三范式（3NF）也应该构建它，否则就会有大量的数据冗余。

**举例2**

| 字段名称      | 字段类型      | 是否是主键 | 说明                |
| ------------- | ------------- | ---------- | ------------------- |
| id            | INT           | 是         | 商品主键id （主键） |
| category_id   | INT           | 否         | 商品类别id          |
| category_name | VARCHAR(30)   | 否         | 商品类别名称        |
| goods_name    | VARCHAR(30)   | 否         | 商品名称            |
| price         | DECIMAL(10,2) | 否         | 商品价格            |

  商品类别名称依赖于商品类别编号，不符合第三范式。

  修改： 

  表1：符合第三范式的 商品类别表 的设计

| 字段名称      | 字段类型    | 是否是主键 | 说明                |
| ------------- | ----------- | ---------- | ------------------- |
| id            | INT         | 是         | 商品主键id （主键） |
| category_name | VARCHAR(30) | 否         | 商品类别名称        |

  表2：符合第三范式的 商品表 的设计

| 字段名称    | 字段类型      | 是否是主键 | 说明                |
| ----------- | ------------- | ---------- | ------------------- |
| id          | INT           | 是         | 商品主键id （主键） |
| category_id | INT           | 否         | 商品类别id          |
| goods_name  | VARCHAR(30)   | 否         | 商品名称            |
| price       | DECIMAL(10,2) | 否         | 商品价格            |

 商品表goods通过商品类别id字段（category_id）与商品类别表goods_category进行关联。

**举例3：** 

  球员player表 ：球员编号、姓名、球队名称和球队主教练。现在，我们把属性之间的依赖关系画出 来，如下图所示：

![image-20220913165229953](D:/typora复制的图片/image-20220913165229953.png)

  你能看到球员编号决定了球队名称，同时球队名称决定了球队主教练，非主属性球队主教练就会传递依 赖于球员编号，因此不符合 3NF 的要求。 

  如果要达到 3NF 的要求，需要把数据表拆成下面这样：

| 表名   | 属性（字段）             |
| ------ | ------------------------ |
| 球员表 | 球员编号、姓名和球队名称 |
| 球队表 | 球队表                   |

**举例4：** 

  修改第二范式中的举例3。 

  此时的Orders关系包含 orderid、orderdate、customerid 和 companyname 属性，主键定义为 orderid。 customerid 和companyname均依赖于主键——orderid。例如，你需要通过orderid主键来查找代表订单中 客户的customerid，同样，你需要通过 orderid 主键查找订单中客户的公司名称（companyname）。然 而， customerid和companyname也是互相依靠的。为满足第三范式，可以改写如下：

![image-20220913165716488](D:/typora复制的图片/image-20220913165716488.png)

> > 符合3NF后的数据模型通俗地讲，2NF和3NF通常以这句话概括：“每个非键属性依赖于主键，依赖于整个主键，并且除了主键别无他物”。

##### 小结

  关于数据表的设计，有三个范式要遵循

（1）第一范式（1NF），确保每列保持原子性

  数据库的每一列都是不可分割的原子数据项，不可再分的最小数据单元，而不能是集合、数组、记录等非原子数据项。

（2）第二范式（2NF），确保每列都和主键`完全依赖`

  尤其在复合主键的情况下，非主键部分不应该依赖于部分主键。

（3）第三范式（3NF）确保每列都和主键列`直接相关`，而不是间接相关

  **范式的优点：**数据的标准化有助于消除数据库中的`数据冗余`，第三范式（3NF）通常被认为在性能、扩展性和数据完整性方面达到了最好的平衡。 

  **范式的缺点：**范式的使用，可能`降低查询的效率`。因为范式等级越高，设计出来的数据表就越多、越精细，数据的冗余度就越低，进行数据查询的时候就可能需要`关联多张表`，这不但代价昂贵，也可能使一些`索引策略无效`。

  范式只是提出了设计的标准，实际上设计数据表时，未必一定要符合这些标准。开发中，我们会出现为了性能和读取效率违反范式化的原则，通过`增加少量的元余`或重复的数据来提高数据库的`读性能`，减少关联查询，join表的次数，实现`空间换取时间`的目的。因此在实际的设计过程中要理论结合实际，灵活运用。

> > 范式本身没有优劣之分，只有适用场景不同。没有完美的设计，只有合适的设计，我们在数据表的设计中，还需要根据需求将范式和反范式混合使用。

#### 反范式化

##### 概述

  有的时候不能简单按照规范要求设计数据表，因为有的数据看似冗余，其实对业务来说十分重要。这个时候，我们就要遵循`业务优先`的原则，首先满足业务需求，再尽量减少冗余。

  如果数据库中的数据量比较大，系统的UV和PV访问频次比较高，则完全按照MySQL的三大范式设计数据表，读数据时会产生大量的关联查询，在一定程度上会影响数据库的读性能。如果我们想对查询效率进行优化，`反范式优化`也是一种优化思路。此时，可以通过在数据表中`增加冗余字段`来提高数据库的读性能。

**规范化 vs 性能**

> > 1、为满足某种商业目标 , 数据库性能比规范化数据库更重要 
> >
> > 2、在数据规范化的同时 , 要综合考虑数据库的性能 
> >
> > 3、通过在给定的表中添加额外的字段，以大量减少需要从中搜索信息所需的时间 
> >
> > 4、通过在给定的表中插入计算列，以方便查询

##### 应用举例

**举例1：** 

  员工的信息存储在 employees 表 中，部门信息存储在 departments 表 中。通过 employees 表中的 department_id字段与 departments 表建立关联关系。如果要查询一个员工所在部门的名称：

```mysql
select employee_id,department_name
from employees e join departments d
on e.department_id = d.department_id;
```

  如果经常需要进行这个操作，连接查询就会浪费很多时间。可以在 employees 表中增加一个冗余字段 department_name，这样就不用每次都进行连接操作了。 

**举例2：** 

  反范式化的 goods商品信息表 设计如下：

| 字段名称      | 字段类型      | 是否是主键 | 说明                |
| ------------- | ------------- | ---------- | ------------------- |
| id            | INT           | 是         | 商品主键id （主键） |
| category_id   | INT           | 否         | 商品类别id          |
| category_name | VARCHAR(30)   | 否         | 商品类别名称        |
| goods_name    | VARCHAR(30)   | 否         | 商品名称            |
| price         | DECIMAL(10,2) | 否         | 商品价格            |

**举例3：** 

  我们有 2 个表，分别是 商品流水表（atguigu.trans ）和 商品信息表 （atguigu.goodsinfo） 。商品流水表里有 400 万条流水记录，商品信息表里有 2000 条商品记录。 

  商品流水表：

![image-20220913171936061](D:/typora复制的图片/image-20220913171936061.png)

  商品信息表：

![image-20220913172004778](D:/typora复制的图片/image-20220913172004778.png)

  两个表是符合第三范式要求的。但是，在我们项目的实施过程中，对流水的查询频率很高，而且为了获取商品名称，基本都会用到与商品信息表的连接查询

  为了减少连接，我们可以直接把商品名称字段加到流水表里面。这样一来，我们就可以直接从流水表中获取商品名称字段了。虽然增加了冗余字段，但是避免了关联查询，提升了查询的效率。 

  新的商品流水表如下所示：

![image-20220913172450464](D:/typora复制的图片/image-20220913172450464.png)

**举例4：** 

  课程评论表 class_comment ，对应的字段名称及含义如下：

![image-20220913172107128](D:/typora复制的图片/image-20220913172107128.png)

  学生表 student ，对应的字段名称及含义如下：

![image-20220913172137303](D:/typora复制的图片/image-20220913172137303.png)

  在实际应用中，我们在显示课程评论的时候，通常会显示这个学生的昵称，而不是学生 ID，因此当我们想要查询某个课程的前 1000 条评论时，需要关联 class_comment 和 student这两张表来进行查询。 

  **实验数据：模拟两张百万量级的数据表** 

  为了更好地进行 SQL 优化实验，我们需要给学生表和课程评论表随机模拟出百万量级的数据。我们可以 通过存储过程来实现模拟数据。

 数据准备：

```mysql
#学生表
CREATE TABLE student(
stu_id INT PRIMARY KEY AUTO_INCREMENT,
stu_name VARCHAR(25),
create_time DATETIME
);

#课程评论表
CREATE TABLE class_comment(
comment_id INT PRIMARY KEY AUTO_INCREMENT,
class_id INT,
comment_text VARCHAR(35),
comment_time DATETIME,
stu_id INT
);

###创建向学生表中添加数据的存储过程
DELIMITER //

CREATE PROCEDURE batch_insert_student(IN START INT(10), IN max_num INT(10))
BEGIN
DECLARE i INT DEFAULT 0;
DECLARE date_start DATETIME DEFAULT ('2017-01-01 00:00:00');
DECLARE date_temp DATETIME;
SET date_temp = date_start;
SET autocommit=0;
REPEAT
SET i=i+1;
SET date_temp = DATE_ADD(date_temp, INTERVAL RAND()*60 SECOND);
INSERT INTO student(stu_id, stu_name, create_time)
VALUES((START+i), CONCAT('stu_',i), date_temp);
UNTIL i = max_num
END REPEAT;
COMMIT;
END //

DELIMITER ;

#调用存储过程，学生id从10001开始，添加1000000数据
CALL batch_insert_student(10000,1000000);
```

  查询学生在课程下的评论：

```mysql
SELECT p.comment_text, p.comment_time, stu.stu_name 
FROM class_comment AS p LEFT JOIN student AS stu 
ON p.stu_id = stu.stu_id 
WHERE p.class_id = 10001 
ORDER BY p.comment_id DESC 
LIMIT 10000;
```

  进行反范式化：

```mysql
#表的复制
CREATE TABLE class_comment1
AS
SELECT * FROM class_comment;

#添加主键，保证class_comment1 与class_comment的结构相同
ALTER TABLE class_comment1
ADD PRIMARY KEY (comment_id);

#查看主键是否添加成功
SHOW INDEX FROM class_comment1;
```

  增加字段并更新数据：

```mysql
#向课程评论表中增加stu_name字段
ALTER TABLE class_comment1
ADD stu_name VARCHAR(25);

#给新添加的字段赋值
UPDATE class_comment1 c
SET stu_name = (
SELECT stu_name
FROM student s
WHERE c.stu_id = s.stu_id
);
```

  再次查询数据：

```mysql
#查询同样的需求
SELECT comment_text, comment_time, stu_name 
FROM class_comment1 
WHERE class_id = 10001 
ORDER BY comment_id DESC 
LIMIT 10000;
```

  优化之后只需要扫描一次聚簇索引即可，运行时间为0.039秒，查询时间是之前的1/10。你能看到，在数据量
大的情况下，查询效率会有显著的提升。

##### 反范式的新问题

* 存储` 空间变大` 了 
* 一个表中字段做了修改，另一个表中冗余的字段也需要做同步修改，否则` 数据不一致` 
* 若采用存储过程来支持数据的更新、删除等额外操作，如果更新频繁，会非常 `消耗系统资源` 
* 在 `数据量小` 的情况下，反范式不能体现性能的优势，可能还会让数据库的设计更加 `复杂`

##### 反范式的适用场景

  当冗余信息有价值或者能` 大幅度提高查询效率` 的时候，我们才会采取反范式的优化。

###### 增加冗余字段的建议

  增加冗余字段一定要符合如下两个条件。只有满足这两个条件，才可以考虑增加冗余字段。 

  1）这个冗余字段`不需要经常进行修改`。 

  2）这个冗余字段`查询的时候不可或缺`。

###### 历史快照、历史数据的需要

  在现实生活中，我们经常需要一些冗余信息，比如订单中的收货人信息，包括姓名、电话和地址等。每 次发生的 订单收货信息 都属于 历史快照 ，需要进行保存，但用户可以随时修改自己的信息，这时保存这 些冗余信息是非常有必要的。 

  反范式优化也常用在 数据仓库 的设计中，因为数据仓库通常 存储历史数据 ，对增删改的实时性要求不 强，对历史数据的分析需求强。这时适当允许数据的冗余度，更方便进行数据分析。

  1、数据库设计的目的在于`捕获数据`，而数据仓库设计的目的在于分析数据；

  2、数据库对数据的`增删改实时性`要求强，需要存储在线的用户数据，而数据仓库存储的一股是历史数据；

  3、数据库设计需要`尽量避免冗余`，但为了提高查询效率也允许一定的`冗余度`，而数据仓库在设计上更偏向采用反范式设计。

#### BCNF(巴斯范式)

  人们在3NF的基础上进行了改进，提出了**巴斯范式（BCNF），也叫做巴斯-科德范式（Boyce-Codd Normal Form）**。BCNF被认为没有新的设计规范加入，只是对第三范式中设计规范要求更强，使得数据库冗余度更小。所以，称为是`修正的第三范式`，或`扩充的第三范式`，BCNF不被称为第四范式。

  若一个关系达到了第三范式，并且它只有一个候选键，或者它的每个候选键都是单属性，则该关系自然达到BC范式。

  一般来说，一个数据库设计符合3NF或BCNF就可以了。

**1. 案例** 

  我们分析如下表的范式情况：

![image-20220913174330060](D:/typora复制的图片/image-20220913174330060.png)

  在这个表中，一个仓库只有一个管理员，同时一个管理员也只管理一个仓库。我们先来梳理下这些属性 之间的依赖关系。 

  仓库名决定了管理员，管理员也决定了仓库名，同时（仓库名，物品名）的属性集合可以决定数量这个 属性。这样，我们就可以找到数据表的候选键。 

  候选键 ：是（管理员，物品名）和（仓库名，物品名），然后我们从候选键中选择一个作为 主键 ，比 如（仓库名，物品名）。 

  主属性 ：包含在任一候选键中的属性，也就是仓库名，管理员和物品名。 

  非主属性 ：数量这个属性。

**2. 是否符合三范式**

  如何判断一张表的范式呢？我们需要根据范式的等级，从低到高来进行判断。 

  首先，数据表每个属性都是原子性的，符合 1NF 的要求； 

  其次，数据表中非主属性”数量“都与候选键全部依赖，（仓库名，物品名）决定数量，（管理员，物品 名）决定数量。因此，数据表符合 2NF 的要求； 

  最后，数据表中的非主属性，不传递依赖于候选键。因此符合 3NF 的要求。

**3. 存在的问题** 

  既然数据表已经符合了 3NF 的要求，是不是就不存在问题了呢？我们来看下面的情况： 

   1、增加一个仓库，但是还没有存放任何物品。根据数据表实体完整性的要求，主键不能有空值，因此会出现`插入异常` ； 

  2、如果仓库更换了管理员，我们就可能会 `修改数据表中的多条记录` ； 

  3、如果仓库里的商品都卖空了，那么此时仓库名称和相应的管理员名称也会随之被删除。 

  你能看到，即便数据表符合 3NF 的要求，同样可能存在插入，更新和删除数据的异常情况。

**4. 问题解决** 

  首先我们需要确认造成异常的原因：主属性仓库名对于候选键（管理员，物品名）是部分依赖的关系， 这样就有可能导致上面的异常情况。因此引入BCNF，**它在 3NF 的基础上消除了主属性对候选键的部分依 赖或者传递依赖关系。** 

* 如果在关系R中，U为主键，A属性是主键的一个属性，若存在A->Y，Y为主属性，则该关系不属于 BCNF。 

  根据 BCNF 的要求，我们需要把仓库管理关系 warehouse_keeper 表拆分成下面这样： 

  `仓库表 `：（仓库名，管理员） 

  `库存表` ：（仓库名，物品名，数量） 

  这样就不存在主属性对于候选键的部分依赖或传递依赖，上面数据表的设计就符合 BCNF。 

  再举例：

  有一个 学生导师表 ，其中包含字段：学生ID，专业，导师，专业GPA，这其中学生ID和专业是联合主键。

| StudentId | Major    | Advisor | MajGPA |
| --------- | -------- | ------- | ------ |
| 1         | 人工智能 | Edward  | 4.0    |
| 2         | 大数据   | William | 3.8    |
| 1         | 大数据   | William | 3.7    |
| 3         | 大数据   | Joseph  | 4.0    |

  这个表的设计满足三范式，但是这里存在另一个依赖关系，“专业”依赖于“导师”，也就是说每个导师只 做一个专业方面的导师，只要知道了是哪个导师，我们自然就知道是哪个专业的了。 

  所以这个表的部分主键Major依赖于非主键属性Advisor，那么我们可以进行以下的调整，拆分成2个表：

  学生导师表：

| StudentId | Advisor | MajGPA |
| --------- | ------- | ------ |
| 1         | Edward  | 4.0    |
| 2         | William | 3.8    |
| 1         | William | 3.7    |
| 3         | Joseph  | 4.0    |

  导师表：

| Major    | Advisor |
| -------- | ------- |
| 人工智能 | Edward  |
| 大数据   | William |
| 大数据   | William |
| 大数据   | Joseph  |

#### 第四范式

  多值依赖的概念：

* `多值依赖`即属性之间的一对多关系，记为K→→A。 
* `函数依赖`事实上是单值依赖，所以不能表达属性值之间的一对多关系。
* `平凡的多值依赖`：全集U=K+A，一个K可以对应于多个A，即K→→A。此时整个表就是一组一对多关系。
* `非平凡的多值依赖`：全集U=K+A+B，一个K可以对应于多个A，也可以对应于多个B，A与B互相独立，即
  K→→A，K→→B。整个表有多组一对多关系，且有：“一”部分是相同的属性集合，“多”部分是互相独立的属
  性集合。

  第四范式即在满足巴斯-科德范式（BCNF）的基础上，消除非平凡且非函数依赖的多值依赖（即把同一表内的多对多关系删除）。

**举例1：**

  职工表(职工编号，职工孩子姓名，职工选修课程)。 

  在这个表中，同一个职工可能会有多个职工孩子姓名。同样，同一个职工也可能会有多个职工选修课 程，即这里存在着多值事实，不符合第四范式。 

  如果要符合第四范式，只需要将上表分为两个表，使它们只有一个多值事实，例如： `职工表一` (职工编 号，职工孩子姓名)，` 职工表二` (职工编号，职工选修课程)，两个表都只有一个多值事实，所以符合第四范式。

**举例2：** 

  比如我们建立课程、教师、教材的模型。我们规定，每门课程有对应的一组教师，每门课程也有对应的 一组教材，一门课程使用的教材和教师没有关系。我们建立的关系表如下： 

  课程ID，教师ID，教材ID；这三列作为联合主键。 

  为了表述方便，我们用Name代替ID，这样更容易看懂：

| Course | Teacher | Book       |
| ------ | ------- | ---------- |
| 英语   | Bili    | 人教版英语 |
| 英语   | Bill    | 美版英语   |
| 英语   | Jay     | 美版英语   |
| 高数   | William | 人教版高数 |
| 高数   | Dave    | 美版高数   |

  这个表除了主键，就没有其他字段了，所以肯定满足BC范式，但是却存在` 多值依赖` 导致的异常。

  假如我们下学期想采用一本新的英版高数教材，但是还没确定具体哪个老师来教，那么我们就无法在这 个表中维护Course高数和Book英版高数教材的的关系。

  解决办法是我们把这个多值依赖的表拆解成2个表，分别建立关系。这是我们拆分后的表：

| Course | Teacher |
| ------ | ------- |
| 英语   | Bili    |
| 英语   | Bill    |
| 英语   | Jay     |
| 高数   | William |
| 高数   | Dave    |

  以及：

| Course | Book       |
| ------ | ---------- |
| 英语   | 人教版英语 |
| 英语   | 美版英语   |
| 英语   | 美版英语   |
| 高数   | 人教版高数 |
| 高数   | 美版高数   |

#### 第五范式、域键范式

  除了第四范式外，我们还有更高级的第五范式（又称完美范式）和域键范式（DKNF）。 

  在满足第四范式（4NF）的基础上，消除不是由候选键所蕴含的连接依赖。**如果关系模式R中的每一个连 接依赖均由R的候选键所隐含，**则称此关系模式符合第五范式。 

  函数依赖是多值依赖的一种特殊的情况，而多值依赖实际上是连接依赖的一种特殊情况。但连接依赖不 像函数依赖和多值依赖可以由 `语义直接导出` ，而是在 `关系连接运算` 时才反映出来。存在连接依赖的关系 模式仍可能遇到数据冗余及插入、修改、删除异常等问题。 

  第五范式处理的是 `无损连接问题` ，这个范式基本` 没有实际意义` ，因为无损连接很少出现，而且难以察 觉。而域键范式试图定义一个` 终极范式` ，该范式考虑所有的依赖和约束类型，但是实用价值也是最小 的，只存在理论研究中。

#### 实战案例

  商超进货系统中的进货单表进行部析：

  进货单表：

![image-20220913204049392](D:/typora复制的图片/image-20220913204049392.png)

  这个表中的字段很多，表里的数据量也很惊人。大量重复导致表变得庞大，效率极低。如何改造

> > 在实际工作场景中，这种由于数据表结构设计不合理，而导致的数据重复的现象并不少见。往往是系统星然
> > 能够运行，承载能力却很差，稍微有点流量，就会出现内存不足、CUP使用率规升的情况，甚至会导致整个
> > 项目失败。

##### 迭代1次：考虑1 NF

  第一范式要求：**所有的字段都是基本数据字段，不可进一步拆分**。这里需要确认，所有的列中，每个字段只包含
一种数据。

  这张表里，我们把“property”这一字段，拆分成“specification（规格）”和“unit（单位）”，这2个字段如下：

![image-20220913212853517](D:/typora复制的图片/image-20220913212853517.png)

##### 迭代2次：考虑2NF

  第二范式要求，在满足第一范式的基础上，**还要满足数据表里的每一条数据记录，都是可唯一标识的。而且所有字段，都必须完全依赖主键，不能只依赖主键的一部分**

  第1步，就是要确定这个表的主键。通过观察发现，字段“listnumber（单号）+“barcode（条码）可以唯一标识每一条记录，可以作为主键

  第2步，确定好了主键以后，判断哪些字段完全依赖主键，哪些字段只依赖于主键的一部分。把只依赖于主键一部分的字段拆分出去，形成新的数据表

  首先，进货单明细表里面的“goodsname名称”“specification(规格）””unit（单位）”这些信息是商品的属性，只依赖于“barcode(条码）”，不完全依赖主键，可以拆分出去。我们把这3个学段加上它们所依赖的字段“barcode（条
码）”，拆分形成一个新的数据表“商品信息表”

  这样一来，原来的数据表就被拆分成了两个表

  商品信息表：

![image-20220913214257753](D:/typora复制的图片/image-20220913214257753.png)

  进货单表：

![image-20220913214325849](D:/typora复制的图片/image-20220913214325849.png)

  此外，字段“supplierid（供应商编号）”“suppliername（供应商名称）”“stock（仓库）”只依赖于“listnumber（单号）”，不完全依赖于主键，所以，我们可以把“supplierid””suppliername”“stock”这3个字段拆出去，再加上它们依赖的字段“listnumber（单号）”，就形成了一个新的表进货单头表。剩下的字段，会组成新的表，我们叫它“进货单明细表”。

  原来的数据表就拆分成了3个表

  进货单表：

![image-20220913214712292](D:/typora复制的图片/image-20220913214712292.png)

  进货单明细表：

![image-20220913214741102](D:/typora复制的图片/image-20220913214741102.png)

  商品信息表：

![image-20220913214810089](D:/typora复制的图片/image-20220913214810089.png)

  第3步，在“商品信息表”中，字段“barcode”是有可能存在重复的，比如，用户门店可能有散装称重商品和自产商品，会存在条码共用的情况。所以，所有的字段都不能唯一标识表里的记录。这个时候，我们必须给这个表加上一个主键，比如说是直增字段“itemnumber”。

  现在，我们就可以把进货单明细表里面的字段“barcode”都替换成字段“itemnumber”，这就得到了新的如下表

  进货单明细表

![image-20220913215112298](D:/typora复制的图片/image-20220913215112298.png)

  商品信息表：

![image-20220913215149070](D:/typora复制的图片/image-20220913215149070.png)

  拆分后的3个数据表就全部满足了第二范式的要求。

##### 迭代3次：考虑3NF

  我们的进货单头表，还有数据冗余的可能。因为“suppliername”依赖“supplierid”，那么，这个时候，就可以按照第三范式的原则进行拆分了。我们就进一步拆分下进货单头表，把它解析成供货商表和进货单头表。

  供货商表：

![image-20220913215731860](D:/typora复制的图片/image-20220913215731860.png)

  进货单头表：

![image-20220913215822992](D:/typora复制的图片/image-20220913215822992.png)

  这两个表都满足第三范式要求了。

##### 反范式化：业务优先的原则

  在进货单明细表中，quantity * importprice = importvalue，“importprice”“quantity”和“importvalue”这3个字段，
可以通过任意两个计算出第三个来，这就存在几余字段。如果严格按照第三范式的要求，现在我们应该进行进一步优化。优化的办法是删除其中一个字段，只保留另外2个，这样就没有元余数据了。

  可是，真的可以这样做吗？要回答这个问题，我们就要先了解下实际工作中的业务优先原则。

  听请的业务优先原则，就是指一切以业务需求为主，技术服务于业务。**完全按照理论的设计不一定就是最优，还**
**要根据实际情况来决定。**这里我们就来分析一下不同选择的利与弊。

  对于quantity * importprice= importvalue，看起来“importvalue”似乎是冗余字段，但并不会导致数据不一致。可
是，如果我们把这个字段取消，是会影响业务的。 

  因为有的时候，供货商会经常进行一些促销活动，按金额促销，那他们拿来的进货单只有金额，没有价格
而“importprice”反而是通过“importvalue” + “quantity”计算出来的，经过四舍五入，会产生较大的误差。这样日积
月累，最终会导致查询结果出现较大偏差，影响系统的可靠性。

  举例：进货金额（importvalue）是25.5元，数量（quantity）是34，那么进货价格（importprice）就等于25.5-34=0.74
元，但是如果用这个计算出来的进货价格（importprice）来计算进货金额，那么，进货金额（importvalue）就等于
0.74×34=25.16元，其中相差了25.5-25.16=0.34元。

  所以最终被拆分为4个表

  供货商表：

![image-20220913224956108](D:/typora复制的图片/image-20220913224956108.png)



  进货商表

![image-20220913225032614](D:/typora复制的图片/image-20220913225032614.png)

  进货单明细表

![image-20220913225114524](D:/typora复制的图片/image-20220913225114524.png)

  商品信息表：

![image-20220913230744346](D:/typora复制的图片/image-20220913230744346.png)

#### ER模型

  数据库设计是牵一发而动全身的。那有没有什么办法提前看到数据库的全貌呢？比如需要哪些数据表、数据表中应该有哪些字段，数据表与数据表之间有什么关系、通过什么字段进行连接，等等。这样我们才能进行整体的梳理和设计。

  其实，ER模型就是一个这样的工具。ER模型也叫作`实体关系模型`，是用来描述现实生活中客观存在的事物、事物的属性，以及事物之间关系的一种数据模型。**在开发基于数据库的信息系统的设计阶段，通常使用ER模型来描述信息需求和信息特性，帮助我们理清业务逻辑，从而设计出优秀的数据库**。

##### ER模型包括哪些要素？

**ER 模型中有三个要素，分别是实体、属性和关系。** 

 ` 实体` ，可以看做是数据对象，往往对应于现实生活中的真实存在的个体。在 ER 模型中，用 矩形 来表 示。实体分为两类，分别是 强实体 和 弱实体 。强实体是指不依赖于其他实体的实体；弱实体是指对另 一个实体有很强的依赖关系的实体。 

  `属性` ，则是指实体的特性。比如超市的地址、联系电话、员工数等。在 ER 模型中用 椭圆形 来表示。 

  `关系` ，则是指实体之间的联系。比如超市把商品卖给顾客，就是一种超市与顾客之间的联系。在 ER 模 型中用 菱形 来表示。 

  注意：实体和属性不容易区分。这里提供一个原则：我们要从系统整体的角度出发去看，可**以独立存在的是实体，不可再分的是属性**。也就是说，属性不能包含其他属性。

##### 关系的类型

  在 ER 模型的 3 个要素中，关系又可以分为 3 种类型，分别是 一对一、一对多、多对多。 

  `一对一` ：指实体之间的关系是一一对应的，比如个人与身份证信息之间的关系就是一对一的关系。一个 人只能有一个身份证信息，一个身份证信息也只属于一个人。 

  `一对多` ：指一边的实体通过关系，可以对应多个另外一边的实体。相反，另外一边的实体通过这个关 系，则只能对应唯一的一边的实体。比如说，我们新建一个班级表，而每个班级都有多个学生，每个学 生则对应一个班级，班级对学生就是一对多的关系。 

  `多对多` ：指关系两边的实体都可以通过关系对应多个对方的实体。比如在进货模块中，供货商与超市之 间的关系就是多对多的关系，一个供货商可以给多个超市供货，一个超市也可以从多个供货商那里采购 商品。再比如一个选课表，有许多科目，每个科目有很多学生选，而每个学生又可以选择多个科目，这 就是多对多的关系。

##### 建模分析

  ER 模型看起来比较麻烦，但是对我们把控项目整体非常重要。如果你只是开发一个小应用，或许简单设 计几个表够用了，一旦要设计有一定规模的应用，在项目的初始阶段，建立完整的 ER 模型就非常关键 了。开发应用项目的实质，其实就是`建模`。 

  我们设计的案例是`电商业务`，由于电商业务太过庞大且复杂，所以我们做了业务简化，比如针对 SKU（StockKeepingUnit，库存量单位）和SPU（Standard Product Unit，标准化产品单元）的含义上，我 们直接使用了SKU，并没有提及SPU的概念。本次电商业务设计总共有8个实体，如下所示。

* 地址实体 
* 用户实体 
* 购物车实体 
* 评论实体 
* 商品实体 
* 商品分类实体 
* 订单实体 
* 订单详情实体

  其中， `用户`和`商品分类`是强实体，因为它们不需要依赖其他任何实体。而其他属于弱实体，因为它们 虽然都可以独立存在，但是它们都依赖用户这个实体，因此都是弱实体。知道了这些要素，我们就可以 给电商业务创建 ER 模型了，如图：

![image-20220913235254116](D:/typora复制的图片/image-20220913235254116.png)

  在这个图中，地址和用户之间的添加关系，是一对多的关系，而商品和商品详情示一对1的关系，商品和 订单是多对多的关系。 这个 ER 模型，包括了 8个实体之间的 8种关系。

（1）用户可以在电商平台添加多个地址；

（2）用户只能拥有一辆购物车；

（3）用户可以生成多个订单；

（4）用户可以发表多条评论；

（5）一件商品可以有多条评论；

（6）每一个商品分类包含多种商品；

（7）一个订单可以包含多个商品，一个商品可以在多个订单里。

（8）订单中又包含多个订单详情，因为一个订单中可能包含不同种类的商品。

##### ER 模型的细化

  有了这个 ER 模型，我们就可以从整体上 理解 电商的业务了。刚刚的 ER 模型展示了电商业务的框架， 但是只包括了订单，地址，用户，购物车，评论，商品，商品分类和订单详情这八个实体，以及它们之 间的关系，还不能对应到具体的表，以及表与表之间的关联。我们需要把 属性加上 ，用 椭圆 来表示， 这样我们得到的 ER 模型就更加完整了。 

  因此，我们需要进一步去设计一下这个 ER 模型的各个局部，也就是细化下电商的具体业务流程，然后把 它们综合到一起，形成一个完整的 ER 模型。这样可以帮助我们理清数据库的设计思路。 

  接下来，我们再分析一下各个实体都有哪些属性，如下所示。 

  （1） 地址实体 包括用户编号、省、市、地区、收件人、联系电话、是否是默认地址。 

  （2） 用户实体 包括用户编号、用户名称、昵称、用户密码、手机号、邮箱、头像、用户级别。 

  （3） 购物车实体 包括购物车编号、用户编号、商品编号、商品数量、图片文件url。 

  （4） 订单实体 包括订单编号、收货人、收件人电话、总金额、用户编号、付款方式、送货地址、下单 时间。 

  （5） 订单详情实体 包括订单详情编号、订单编号、商品名称、商品编号、商品数量。 

  （6） 商品实体 包括商品编号、价格、商品名称、分类编号、是否销售，规格、颜色。

  （7） 评论实体 包括评论id、评论内容、评论时间、用户编号、商品编号 

  （8） 商品分类实体 包括类别编号、类别名称、父类别编号 这样细分之后，我们就可以重新设计电商业务了，ER 模型如图：

![image-20220914000217075](D:/typora复制的图片/image-20220914000217075.png)

##### ER 模型图转换成数据表

  通过绘制 ER 模型，我们已经理清了业务逻辑，现在，我们就要进行非常重要的一步了：把绘制好的 ER 模型，转换成具体的数据表，下面介绍下转换的原则：

  （1）一个 实体 通常转换成一个 数据表 ； 

  （2）一个 多对多的关系 ，通常也转换成一个 数据表 ；

  （3）一个 1 对 1 ，或者 1 对多 的关系，往往通过表的 外键 来表达，而不是设计一个新的数据表； 

  （4） 属性 转换成表的 字段 。 

  下面结合前面的ER模型，具体讲解一下怎么运用这些转换的原则，把 ER 模型转换成具体的数据表，从 而把抽象出来的数据模型，落实到具体的数据库设计当中。

###### 一个实体转换成一个数据库

**先来看一下强实体转换成数据表：**

  `用户实体`转换成用户表(user_info)的代码如下所示。COMMENT是提示信息。

```mysql
CREATE TABLE user_info(
id bigint(20) NOT NULL AUTO_INCREMENT COMMENT '编号',
user_name varchar(200) DEFAULT NULL COMMENT '用户名称',
nick_name varchar(200) DEFAULT NULL COMMENT '用户昵称'
passwd varchar(200) DEFAULT NULL COMMENT '用户密码',
phone_num varchar(200) DEFAULT NULL COMMENT '手机号',
email：varchar(200) DEFAULT NULL COMMENT '邮箱',
head_img varchar(200) DEFAULT NULL COMMENT '头像',
user_level varchar(200) DEFAULT NULL COMMENT '用户级别',
PRIMARY KEY (`id`）
)ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8 COMMENT='用户表';
```

  商品分类实体转换成商品分类表（base_category），由于商品分类可以有一级分类和二级分类，比如一级分类有家居、手机等等分类，二级分类可以根据手机的一级分类分为手机配件，运营商等，这里我们把商品分类实体规
划为两张表，分别是一级分类表和二级分类表，之所以这么规划是因为一级分类和二级分类都是有限的，存储为
两张表业务结构更加清晰。

```mysql
# 一级分类表
CREATE TABLE base_category1(
id bigint(20) NOT NULL AUTO_INCREMENT COMMENT '编号',
name varchar(10) DEFAULT NULL COMMENT '分类名称',
PRIMARY KEY (`id`) USING BTREE
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='一级分类表';

# 二级分类表
CREATE TABLE base_category2(
  id bigint(20) NOT NULL AUTO_INCREMENT COMMENT '编号',
  name varchar(10) DEFAULT NULL COMMENT '分类名称',
  category1_id bigint(20) DEFAULT NULL COMMENT '一级分类表',
	PRIMARY KEY (`id`) USING BTREE
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='一级分类表';
```

```mysql
CREATE TABLE base_category(
  id bigint(20) NOT NULL AUTO_INCREMENT COMMENT '编号',
  name varchar(200) DEFAULT NULL COMMENT '分类名称',
  category_parent_id bigint(20) DEFAULT NULL COMMENT '父分类编号',	
	PRIMARY KEY (`id`) USING BTREE
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='分类表';
```

  如果这样分类的话，那么查询一级分类时候，就需要判断父分类编号是否为空，但是如果插入二级分类的时候也是空，就容易造成业务数据混乱。而且查询二级分类的时候IS NOT NULL条件是无法使用到索引的。同时，这样的设计也不符合第二范式（因为父分类编号并不依赖分类编号ID，因为父分类编号可以有很多数据为NULL），所以需要进行表的拆分。因此无论是业务需求还是数据库表的规范来看都应该拆分为两张表。

**下面我们再把弱实体转换成数据表：**

  地址实体转换成地址表（user_address），如下所示。

```mysql
CREATE TABLE user_address(
  id bigint(20）NOT NULL AUTO_INCREMENT COMMENT '编号',
  province varchar(500) DEFAULT NULL COMMENT '省',
  city varchar(500) DEFAULT NULL COMMENT '市',
  user_address varchar(500) DEFAULT NULL COMMENT '具体地址',
  user_id bigint(20) DEFAULT NULL COMMENT '用户id',
  consignee varchar(40) DEFAULT NULL COMMENT '收件人',
  phone_num varchar(40) DEFAULT NULL COMMENT '联系方式',
  is_default varchar(1) DEFAUL TNULL COMMENT '是否是默认',
  PRIMARY KEY（`id`)
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 COMMENT='用户地址表';
```

  以此类推创建其他弱实体表。

###### 一个多对多的关系转换成一个数据表

  这个ER模型中的多对多的关系有1个，即商品和订单之间的关系，同品类的商品可以出现在不同的订单中，不
同的订单也可以包含同一类型的商品，所以它们之间的关系是多对多。针对这种情况需要设计一个独立的表来表示，这种表一般称为中间表。

  我们可以设计一个独立的订单详情表，来代表商品和订单之间的包含关系。这个表关联到2个实体，分别是订
单、商品。所以，表中必须要包括这2个实体转换成的表的主键。除此之外，我们还要包括该关系自有的属性：
商品数量，商品下单价格以及商品名称。

```mysql
#订单详情表
CREATE TABLE order_detail (
id bigint(20) NOT NULL AUTO_INCREMENT COMMENT '订单详情编号',
order_id bigint(20) DEFAULT NULL COMMENT'订单编号',
sku_id bigint(20) DEFAULT NULL COMMENT 'sku-id',
sku_name varchar(200) DEFAULT NULL COMMENT 'sku名称',
sku_num varchar(200) DEFAULT NULL COMMENT '购买个数',
create_time datetime DEFAULT NULL COMMENT '操作时间',
PRIMARY KEY (id) USING BTREE
)ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8 ROW_FORMAT=DYNAMIC COMMENT=订单明细表”；
```

###### 通过外键来表达1对多的关系

  在上面的表的设计中，我们可以用外键来表达1对多的关系。比如在商品评论表sku_comments中，我们分别把
user_id、sku_id定义成外键，以使用下面的语句设置外键。

```mysql
CONSTRAINT fk_comment_user FOREIGN KEY (user_id)  REFERENCES user_info (id),
CONSTRAINT fk_comment_sku FOREIGN KEY (sku_id) REFERENCES sku_info (sku_id)
```

  外键约束主要是在数据库层面上保证数据的一致性，但是因为插入和更新数据需要检查外键，理论上性能会有所下降，对性能是负面的影响。

  实际的项目，不建议使用外键，一方面是`降低开发的复杂度`（有外键的话主从表类的操作必须先操作主表），另外是有外键在`处理数据的时候非常麻烦`。在电商平台，由于`并发业务量比较大`，所以一般不设置外键，以免影响数据库性能。

  在应用层面做数据的一致性检查，本来就是一个正常的功能需求。如学生选课的场景，课程肯定不是输入的，而是通过下拉或查找等方式从系统中进行选取，就能够保证是合法的课程ID，因此就不需要靠数据库的外键来检查了。

###### 把属性转换成表格的字段

  在刚刚的设计中，我们也完成了把属性都转换成了表的字段，比如把商品属性转换成了商品信息表中的字段

```mysql
CREATE TABLE sku_info(
sku_id bigint(2) NOT NULL AUTO_INCREMENT COMMENT '商品编号（itemID）',
price decimal(10, 0) DEFAULT NULL COMMENT '价格',
sku_name varchar(200) DEFAULT NULL COMMENT 'sku名称',
sku_des cvarchar(2000) DEFAULT NULL COMMENT '商品规格描述',
category3_id bigint(20) DEFAULT NULL COMMENT '三级分类id（元余）',
color varchar(2000) DEFAULT NULL COMMENT '颜色',
is_sale tinyint(3) NOT NULL DEFAUL TCOMMENT '是否销售（1:是：否)',
PRIMARY KEY (id) USING BTREE
)ENGINE=InnoDB AUTO_INCREMENT=45 DEFAULT CHARSET=utf8 ROW_FORMAT=DYNAMIC COMMENT='商品表';
```

  到这里，我们通过创建电商项目业务流程的ER模型，再把ER模型转换成具体的数据表的过程，完成了利用ER
模型设计电商项目数据库的工作。

  其实，任何一个基于数据库的应用项目，都可以通过这种先建立ER模型，再转换成数据表的方式，完成数据库的设计工作。创建ER模型不是目的，目的是把业务逻辑梳理清楚，设计出优秀的数据库。我建议你不是为了建模而建模，要利用创建ER模型的过程来整理思路，这样创建ER模型才有意义。

![image-20220914135032716](D:/typora复制的图片/image-20220914135032716.png)

#### 数据表的设计原则

  综合以上内容，总结出数据表设计的一般原则：“三少一多”

**1.数据表的个数越少越好**

  RDBMS的核心在于对实体和联系的定义，也就是E-R图（Entity Relationship Diagram），数据表越少，证明实体和联系设计得越简洁，既方便理解又方便操作。

**2.数据表中的字段个数越少越好**

  字段个数越多，数据冗余的可能性越大。设置字段个数少的前提是各个字段相互独立，而不是某个字段的取值可以由其他字段计算出来。当然字段个数少是相对的，我们通常会在数据冗余和检索效率中进行平衡。

**3.数据表中联合主键的字段个数越少越好**

  设置主键是为了确定唯一性，当一个字段无法确定唯一性的时候，就需要采用联合主键的方式（也就是用多个字段来定义一个主键）。联合主键中的字段越多，占用的索引空间越大，不仅会加大理解难度，还会增加运行时间和索引空间，因此联合主键的字段个数越少越好。

**4.使用主键和外键越多越好**

  数据库的设计实际上就是定义各种表，以及各种字段之间的关系。这些关系越多，证明这些实体之间的冗余度越低，利用度越高。这样做的好处在于不仅保证了数据表之间的独立性，还能提升相互之间的关联使用率。

  “三少一多”原则的核心就是简单可复用。简单指的是用更少的表、更少的字段、更少的联合主键字段来完成数据表的设计。可复用则是通过主键、外键的使用来增强数据表之间的复用率。因为一个主键可以理解是一张表的代表。键设计得越多，证明它们之间的利用率越高。

> > 注意：这个原则并不是绝对的，有时候我们需要牺牲数据的冗余度来换取数据处理的效率。

#### 数据库对象编写建议

##### 关于库

1、【强制】库的名称必须控制在32个字符以内，只能使用英文字母、数字和下划线，建议以英文字 母开头。

2、【强制】库名中英文 一律小写 ，不同单词采用 下划线 分割。须见名知意。 

3、【强制】库的名称格式：业务系统名称\_子系统名。 

4、【强制】库名禁止使用关键字（如type,order等）。 

5、【强制】创建数据库时必须 显式指定字符集 ，并且字符集只能是utf8或者utf8mb4。 创建数据库SQL举例：CREATE DATABASE crm_fund DEFAULT CHARACTER SET 'utf8' ; 

6、【建议】对于程序连接数据库账号，遵循 权限最小原则 使用数据库账号只能在一个DB下使用，不准跨库。程序使用的账号 原则上不准有drop权限 。 

7、【建议】临时库以 tmp_ 为前缀，并以日期为后缀； 备份库以 bak_ 为前缀，并以日期为后缀。

##### 关于表、列

1、【强制】表和列的名称必须控制在32个字符以内，表名只能使用英文字母、数字和下划线，建议 以 英文字母开头 。 

2、【强制】 表名、列名一律小写 ，不同单词采用下划线分割。须见名知意。 

3、【强制】表名要求有模块名强相关，同一模块的表名尽量使用 统一前缀 。比如：crm_fund_item 

4、【强制】创建表时必须 显式指定字符集 为utf8或utf8mb4。 

5、【强制】表名、列名禁止使用关键字（如type,order等）。 

6、【强制】创建表时必须 显式指定表存储引擎 类型。如无特殊需求，一律为InnoDB。 

7、【强制】建表必须有comment。 

8、【强制】字段命名应尽可能使用表达实际含义的英文单词或 缩写 。如：公司 ID，不要使用 corporation_id, 而用corp_id 即可。 

9、【强制】布尔值类型的字段命名为 is\_描述 。如member表上表示是否为enabled的会员的字段命 名为 is_enabled。 

10、【强制】禁止在数据库中存储图片、文件等大的二进制数据 通常文件很大，短时间内造成数据量快速增长，数据库进行数据库读取时，通常会进行大量的随 机IO操作，文件很大时，IO操作很耗时。通常存储于文件服务器，数据库只存储文件地址信息。 

11、【建议】建表时关于主键： 表必须有主键 (1)强制要求主键为id，类型为int或bigint，且为 auto_increment 建议使用unsigned无符号型。 (2)标识表里每一行主体的字段不要设为主键，建议 设为其他字段如user_id，order_id等，并建立unique key索引。因为如果设为主键且主键值为随机 插入，则会导致innodb内部页分裂和大量随机I/O，性能下降。 

12、【建议】核心表（如用户表）必须有行数据的 创建时间字段 （create_time）和 最后更新时间字段 （update_time），便于查问题。 

13、【建议】表中所有字段尽量都是 NOT NULL 属性，业务可以根据需要定义 DEFAULT值 。 因为使用 NULL值会存在每一行都会占用额外存储空间、数据迁移容易出错、聚合函数计算结果偏差等问 题。 

14、【建议】所有存储相同数据的 列名和列类型必须一致 （一般作为关联列，如果查询时关联列类型 不一致会自动进行数据类型隐式转换，会造成列上的索引失效，导致查询效率降低）。 

15、【建议】中间表（或临时表）用于保留中间结果集，名称以 tmp_ 开头。 备份表用于备份或抓取源表快照，名称以 bak_ 开头。中间表和备份表定期清理。 

16、【示范】一个较为规范的建表语句：

```mysql
CREATE TABLE user_info (
`id` int unsigned NOT NULL AUTO_INCREMENT COMMENT '自增主键',
`user_id` bigint(11) NOT NULL COMMENT '用户id',
`username` varchar(45) NOT NULL COMMENT '真实姓名',
`email` varchar(30) NOT NULL COMMENT '用户邮箱',
`nickname` varchar(45) NOT NULL COMMENT '昵称',
`birthday` date NOT NULL COMMENT '生日',
`sex` tinyint(4) DEFAULT '0' COMMENT '性别',
`short_introduce` varchar(150) DEFAULT NULL COMMENT '一句话介绍自己，最多50个汉字',
`user_resume` varchar(300) NOT NULL COMMENT '用户提交的简历存放地址',
`user_register_ip` int NOT NULL COMMENT '用户注册时的源ip',
`create_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
`update_time` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE
CURRENT_TIMESTAMP COMMENT '修改时间',
`user_review_status` tinyint NOT NULL COMMENT '用户资料审核状态，1为通过，2为审核中，3为未
通过，4为还未提交审核',
PRIMARY KEY (`id`),
UNIQUE KEY `uniq_user_id` (`user_id`),
KEY `idx_username`(`username`),
KEY `idx_create_time_status`(`create_time`,`user_review_status`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='网站用户基本信息
```

17、【建议】创建表时，可以使用可视化工具。这样可以确保表、字段相关的约定都能设置上。

  实际上，我们通常很少自己写 DDL 语句，可以使用一些可视化工具来创建和操作数据库和数据表。 

  可视化工具除了方便，还能直接帮我们将数据库的结构定义转化成 SQL 语言，方便数据库和数据表结构 的导出和导入。

##### 关于索引

1、【强制】InnoDB表必须主键为id int/bigint auto_increment，且主键值 禁止被更新 。

2、【强制】InnoDB和MyISAM存储引擎表，索引类型必须为 BTREE 。

3、【建议】主键的名称以 pk_ 开头，唯一键以 uni_ 或 uk_ 开头，普通索引以 idx_ 开头，一律 使用小写格式，以字段的名称或缩写作为后缀。

4、【建议】多单词组成的columnname，取前几个单词首字母，加末单词组成column_name。如: sample 表 member_id 上的索引：idx_sample_mid。

5、【建议】单个表上的索引个数 不能超过6个 。

6、【建议】在建立索引时，多考虑建立 联合索引 ，并把区分度最高的字段放在最前面。

7、【建议】在多表 JOIN 的SQL里，保证被驱动表的连接列上有索引，这样JOIN 执行效率最高。

8、【建议】建表或加索引时，保证表里互相不存在 冗余索引 。 比如：如果表里已经存在key(a,b)， 则key(a)为冗余索引，需要删除。

##### SQL编写

1、【强制】程序端SELECT语句必须指定具体字段名称，禁止写成 *。 

2、【建议】程序端insert语句指定具体字段名称，不要写成INSERT INTO t1 VALUES(…)。 

3、【建议】除静态表或小表（100行以内），DML语句必须有WHERE条件，且使用索引查找。 

4、【建议】INSERT INTO…VALUES(XX),(XX),(XX).. 这里XX的值不要超过5000个。 值过多虽然上线很快，但会引起主从同步延迟。 

5、【建议】SELECT语句不要使用UNION，推荐使用UNION ALL，并且UNION子句个数限制在5个以内。

6、【建议】线上环境，多表 JOIN 不要超过5个表。

7、【建议】减少使用ORDER BY，和业务沟通能不排序就不排序，或将排序放到程序端去做。ORDER BY、GROUP BY、DISTINCT 这些语句较为耗费CPU，数据库的CPU资源是极其宝贵的。 

8、【建议】包含了ORDER BY、GROUP BY、DISTINCT 这些查询的语句，WHERE 条件过滤出来的结果 集请保持在1000行以内，否则SQL会很慢。 

9、【建议】对单表的多次alter操作必须合并为一次 对于超过100W行的大表进行alter table，必须经过DBA审核，并在业务低峰期执行，多个alter需整 合在一起。 因为alter table会产生 表锁 ，期间阻塞对于该表的所有写入，对于业务可能会产生极 大影响。 

10、【建议】批量操作数据时，需要控制事务处理间隔时间，进行必要的sleep。 

11、【建议】事务里包含SQL不超过5个。 因为过长的事务会导致锁数据较久，MySQL内部缓存、连接消耗过多等问题。 

12、【建议】事务里更新语句尽量基于主键或UNIQUE KEY，如UPDATE… WHERE id=XX; 否则会产生间隙锁，内部扩大锁定范围，导致系统性能下降，产生死锁。

#### PowerDesigner的使用

  PowerDesigner是一款开发人员常用的数据库建模工具，用户利用该软件可以方便地制作 数据流程图 、 概念数据模型 、 物理数据模型 ，它几乎包括了数据库模型设计的全过程，是Sybase公司为企业建模和设 计提供的一套完整的集成化企业级建模解决方案。

##### 开始界面

  当前使用的PowerDesigner版本是16.5的。打开软件即是此页面，可选择Create Model,也可以选择Do Not Show page Again,自行在打开软件后创建也可以！完全看个人的喜好，在此我在后面的学习中不在显示此 页面。

![image-20220914153040801](D:/typora复制的图片/image-20220914153040801.png)

  “Create Model”的作用类似于普通的一个文件，该文件可以单独存放也可以归类存放。 

  “Create Project”的作用类似于文件夹，负责把有关联关系的文件集中归类存放。

##### 概念数据模型

  常用的模型有4种，分别是` 概念模型(CDM Conceptual Data Model)` ， `物理模型（PDM,Physical Data Model） `，` 面向对象的模型（OOM Objcet Oriented Model）` 和 `业务模型（BPM Business Process Model）`，我们先创建概念数据模型。

![image-20220914155803767](D:/typora复制的图片/image-20220914155803767.png)

  点击上面的ok，即可出现下图左边的概念模型1，可以自定义概念模型的名字，在概念模型中使用最多的 就是如图所示的Entity(实体),Relationship(关系)。

![image-20220914155859090](D:/typora复制的图片/image-20220914155859090.png)

##### Entity实体

  选中右边框中Entity这个功能，即可出现下面这个方框，需要注意的是书写name的时候，code自行补 全，name可以是英文的也可以是中文的，但是code必须是英文的。

![image-20220914160051763](D:/typora复制的图片/image-20220914160051763.png)

##### 填充实体字段

  General中的name和code填好后，就可以点击Attributes（属性）来设置name（名字），code(在数据库中 的字段名)，Data Type(数据类型) ，length(数据类型的长度)。

* Name: 实体名字一般为中文，如论坛用户 
* Code: 实体代号，一般用英文，如XXXUser 
* Comment:注释，对此实体详细说明 
* Code属性：代号，一般用英文UID DataType 
* Domain域，表示属性取值范围如可以创建10个字符的地址域 
* M:Mandatory强制属性，表示该属性必填。不能为空 
* P:Primary Identifer是否是主标识符，表示实体唯一标识符 
* D:Displayed显示出来，默认全部勾选

![image-20220914162059748](D:/typora复制的图片/image-20220914162059748.png)

  在此上图说明name和code的起名方法

![image-20220914162207580](D:/typora复制的图片/image-20220914162207580.png)

##### 设置主标识符

  如果不希望系统自动生成标识符而是手动设置的话，那么切换到Identifiers选项卡，添加一行Identifier， 然后单击左上角的“属性”按钮，然后弹出的标识属性设置对话框中单击“添加行”按钮，选择该标识中使 用的属性。例如将学号设置为学生实体的标识。

![image-20220914162240328](D:/typora复制的图片/image-20220914162240328.png)

##### 放大模型

  创建好概念数据模型如图所示，但是创建好的字体很小，读者可以按着ctrl键同时滑动鼠标的可滑动按钮 即可放大缩写字体，同时也可以看到主标识符有一个*号的标志，同时也显示出来了，name,Data type和 length这些可见的属性。

![image-20220914162318233](D:/typora复制的图片/image-20220914162318233.png)

##### 实体关系

  同理创建一个班级的实体（需要特别注意的是，点击完右边功能的按钮后需要点击鼠标指针状态的按钮 或者右击鼠标即可，不然很容易乱操作，这点注意一下就可以了），然后使用Relationship（关系）这个 按钮可以连接学生和班级之间的关系，发生一对多（班级对学生）或者多对一（学生对班级）的关系。 如图所示

![image-20220914162359695](D:/typora复制的图片/image-20220914162359695.png)

  需要注意的是点击Relationship这个按钮，就把班级和学生联系起来了，就是一条线，然后双击这条线进 行编辑，在General这块起name和code。

![image-20220914162439762](D:/typora复制的图片/image-20220914162439762.png)

  上面的name和code起好后就可以在Cardinalities这块查看班级和学生的关系，可以看到班级的一端是一 条线，学生的一端是三条，代表班级对学生是一对多的关系即one对many的关系，点击应用，然后确定即可。

![image-20220914162514030](D:/typora复制的图片/image-20220914162514030.png)

  一对多和多对一练习完还有多对多的练习，如下图操作所示，老师实体和上面介绍的一样，自己将 name，data type等等修改成自己需要的即可，满足项目开发需求即可。（comment是解释说明，自己可 以写相关的介绍和说明）。

![image-20220914162547011](D:/typora复制的图片/image-20220914162547011.png)

  多对多需要注意的是自己可以手动点击按钮将关系调整称为多对多的关系many对many的关系，然后点 击应用和确定即可。

![image-20220914162619888](D:/typora复制的图片/image-20220914162619888.png)

  综上即可完成最简单的学生，班级，教师这种概念数据模型的设计，需要考虑数据的类型和主标识码， 是否为空。关系是一对一还是一对多还是多对多的关系，自己需要先规划好再设计，然后就ok了。

![image-20220914162652818](D:/typora复制的图片/image-20220914162652818.png)

##### 物理数据模型

  上面是概念数据模型，下面介绍一下物理数据模型，以后 经常使用 的就是物理数据模型。打开 PowerDesigner，然后点击File-->New Model然后选择如下图所示的物理数据模型，物理数据模型的名字 自己起，然后选择自己所使用的数据库即可。

![image-20220914162754693](D:/typora复制的图片/image-20220914162754693.png)

  创建好主页面如图所示，但是右边的按钮和概念模型略有差别，物理模型最常用的三个是 table(表) ， view(视图) ， reference(关系) ；

![image-20220914162826955](D:/typora复制的图片/image-20220914162826955.png)

  鼠标先点击右边table这个按钮然后在新建的物理模型点一下，即可新建一个表，然后双击新建如下图所 示，在General的name和code填上自己需要的，点击应用即可），如下图：

![image-20220914162853777](D:/typora复制的图片/image-20220914162853777.png)

  然后点击Columns,如下图设置，非常简单，需要注意的就是P（primary主键） , F （foreign key外键） , M（mandatory强制性的，代表不可为空） 这三个。

![image-20220914162937601](D:/typora复制的图片/image-20220914162937601.png)

  在此设置学号的自增（MYSQL里面的自增是这个AUTO_INCREMENT），班级编号同理，不多赘述！

![image-20220914163013378](D:/typora复制的图片/image-20220914163013378.png)

  在下面的这个点上对号即可，就设置好了自增。

![image-20220914163101501](D:/typora复制的图片/image-20220914163101501.png)

  全部完成后如下图所示。

![image-20220914163156498](D:/typora复制的图片/image-20220914163156498.png)

  班级物理模型同理如下图所示创建即可

![image-20220914163227417](D:/typora复制的图片/image-20220914163227417.png)

![image-20220914163256315](D:/typora复制的图片/image-20220914163256315.png)

  完成后如下图所示

![image-20220914163343881](D:/typora复制的图片/image-20220914163343881.png)

  上面的设置好如上图所示，然后下面是关键的地方，点击右边按钮Reference这个按钮，因为是班级对学 生是一对多的，所以鼠标从学生拉到班级如下图所示，学生表将发生变化，学生表里面增加了一行，这 行是班级表的主键作为学生表的外键，将班级表和学生表联系起来。（仔细观察即可看到区别。）



![image-20220914163430888](D:/typora复制的图片/image-20220914163430888.png)

  做完上面的操作，就可以双击中间的一条线，显示如下图，修改name和code即可

![image-20220914163502916](D:/typora复制的图片/image-20220914163502916.png)

  但是需要注意的是，修改完毕后显示的结果却如下图所示，并没有办法直接像概念模型那样，修改过后 显示在中间的那条线上面，自己明白即可。

![image-20220914163528732](D:/typora复制的图片/image-20220914163528732.png)

  学习了多对一或者一对多的关系，接下来学习多对对的关系，同理自己建好老师表，这里不在叙述，记 得老师编号自增，建好如下图所示

![image-20220914163606985](D:/typora复制的图片/image-20220914163606985.png)

  下面是多对多关系的关键，由于物理模型多对多的关系需要一个中间表来连接，如下图，只设置一个字 段，主键，自增

![image-20220914163657437](D:/typora复制的图片/image-20220914163657437.png)

  点击应用，然后设置Columns，只添加一个字段

![image-20220914163732037](D:/typora复制的图片/image-20220914163732037.png)

  这是设置字段递增，前面已经叙述过好几次

![image-20220914163825192](D:/typora复制的图片/image-20220914163825192.png)

  设置好后如下图所示，需要注意的是有箭头的一方是一，无箭头的一方是多，即一对多的多对一的关系 需要搞清楚，学生也可以有很多老师，老师也可以有很多学生，所以学生和老师都可以是主体；

![image-20220914163905940](D:/typora复制的图片/image-20220914163905940.png)

  可以看到添加关系以后学生和教师的关系表前后发生的变化

![image-20220914163940195](D:/typora复制的图片/image-20220914163940195.png)

##### 概念模型转为物理模型

  如下图所示先打开概念模型图，然后点击Tool,如下图所示。

![image-20220914164127904](D:/typora复制的图片/image-20220914164127904.png)

  点开的页面如下所示，name和code已经从概念模型1改成物理模型1了

![image-20220914164216597](D:/typora复制的图片/image-20220914164216597.png)

  完成后如下图所示，将自行打开修改的物理模型，需要注意的是这些表的数据类型已经自行改变了，而 且中间表出现两个主键，即双主键，

![image-20220914164250313](D:/typora复制的图片/image-20220914164250313.png)

##### 物理模型转为概念模型

  上面介绍了概念模型转物理模型，下面介绍一下物理模型转概念模型（如下图点击操作即可）

![image-20220914164423132](D:/typora复制的图片/image-20220914164423132-166314507103415.png)

  然后出现如下图所示界面，然后将物理修改为概念 ，点击应用确认即可

![image-20220914164554983](D:/typora复制的图片/image-20220914164554983.png)

  点击确认后将自行打开如下图所示的页面，自己观察有何变化，如果转换为oracle的，数据类型会发生变 化，比如Varchar2等等）；

![image-20220914164628418](D:/typora复制的图片/image-20220914164628418.png)

##### 物理模型导出SQL语句

  下面介绍一下物理模型导出SQL语句（点击Database按钮的Generate Database或者按ctrl+G）

![image-20220914164708379](D:/typora复制的图片/image-20220914164708379.png)

  打开之后如图所示，修改好存在sql语句的位置和生成文件的名称即可。

![image-20220914164739513](D:/typora复制的图片/image-20220914164739513.png)

  在Selection中选择需要导出的表，然后点击应用和确认即可

![image-20220914164947936](D:/typora复制的图片/image-20220914164947936-166314539658517.png)

  完成以后出现如下图所示，可以点击Edit或者close按钮。

![image-20220914165028878](D:/typora复制的图片/image-20220914165028878.png)

  自此，就完成了导出sql语句，就可以到自己指定的位置查看导出的sql语句了；PowerDesigner在以后在 项目开发过程中用来做需求分析和数据库的设计非常的方便和快捷。



### 数据库其它调优策略

#### 数据库调优的措施

##### 调优的目标

* 尽可能 节省系统资源 ，以便系统可以提供更大负荷的服务。（吞吐量更大） 
* 合理的结构设计和参数调整，以提高用户操作 响应的速度 。（响应速度更快） 
* 减少系统的瓶颈，提高MySQL数据库整体的性能。

##### 如何定位调优问题

  不过随着用户量的不断增加，以及应用程序复杂度的提升，我们很难用“更快”去定义数据库调优的目标，因为用
户在不同时间段访问服务器遇到的瓶颈不同，比如双十一促销的时候会带来大规模的并发访问；还有用户在进行
不同业务操作的时候，数据库的事务处理和SQL查询都会有所不同。因此我们还需要更加精细的定位，去确定调
优的目标

  如何确定呢？一般情况下，有如下几种方式：

**用户的反馈（主要）**

  用户是我们的服务对象，因此他们的反馈是最直接的。虽然他们不会直接提出技术建议，但是有些问题往往是用户第一时间发现的。我们要重视用户的反馈，找到和数据相关的问题

**日志分析（主要）**

  我们可以通过查看数据库日志和操作系统日志等方式找出异常情况，通过它们来定位遇到的问题。

**服务器资源使用监控**

  通过监控服务器的CPU、内存、I/O等使用情况，可以实时了解服务器的性能使用，与历史情况进行对比。

**数据库内部状况监控**

  在数据库的监控中，活动会话（Active Session）监控是一个重要的指标。通过它，你可以清楚地了解数据库
当前是否处于非常繁忙的状态，是否存在SQL堆积等
·

**其它**

  除了活动会话监控以外，我们也可以对事务、锁等待等进行监控，这些都可以帮助我们对数据库的运行状态有更全面的认识。

##### 调优的维度和步骤

  我们需要调优的对象是整个数据库管理系统，它不仅包括 SQL 查询，还包括数据库的部署配置、架构 等。从这个角度来说，我们思考的维度就不仅仅局限在 SQL 优化上了。通过如下的步骤我们进行梳理：

###### 第1步：选择适合的 DBMS

  如果对事务性处理以及安全性要求高的话，可以选择商业的数据库产品。这些数据库在事务处理和查询性能上都比较强，比如采用SQL Server、Oracle，那么单表存储上亿条数据是没有问题的。如果数据表设计得好，即使不采用分库分表的方式，查询效率也不差。 

  除此以外，你也可以采用开源的MySQL进行存储，它有很多存储引擎可以选择，如果进行事务处理的话可以选择
InnoDB，非事务处理可以选择MyISAM。

  NOSOL阵营包括键值型数据库、文档型数据库、搜索引擎、列式存储和图形数据库。这些数据库的优缺点和使用场景各有不同，比如列式存储数据库可以大幅度降低系统I/O，适合于分布式文件系统，但如果数据需要频
地增删改，那么列式存储就不太适用了。

  DBMS的选择关系到了后面的整个设计过程，所以第一步就是要选择适合的DBMS。如果已经确定好了DBMS，那么这步可以跳过。

###### 第2步：优化表设计

  选择了DBMS之后，我们就需要进行表设计了。而数据表的设计方式也直接影响了后续的SOL查询语句。RDBMS
中，每个对象都可以定义为一张表，表与表之间的关系代表了对象之间的关系。如果用的是MySQL，我们还可以根据不同表的使用需求，选择不同的存储引擎。除此以外，还有一些优化的原则可以参考：

  1、表结构要尽量遵循三范式的原则。这样可以让数据结构更加清晰规范，减少冗余字段，同时也减少了在更
新，插入和删除数据时等异常情况的发生。 

  2、如果查询应用比较多，尤其是需要进行多表联查的时候，可以采用反范式进行优化。反范式采用空间换时
间的方式，通过增加冗余字段提高查询的效率。 

  3、表字段的数据类型选择，关系到了查询效率的高低以及存储空间的大小。一般来说，如果字段可以采用数值类型就不要采用字符类型；字符长度要尽可能设计得短一些。针对字符类型来说，当确定字符长度固定时，
就可以采用CHAR类型；当长度不固定时，通常采用VARCHAR类型。

  数据表的结构设计很基础，也很关键。**好的表结构可以在业务发展和用户量增加的情况下依然发挥作用，不好的表结构设计会让数据表变得非常臃肿，查询效率也会降低**。

###### 第3步：优化逻辑查询

  当我们建立好数据表之后，就可以对数据表进行增删改查的操作了。这时我们首先需要考虑的是逻辑查询优化。

  SQL查询优化，可以分为逻辑查询优化和物理查询优化。逻辑查询优化就是通过改变SQL语句的内容让SQL执行效率更高效，采用的方式是对SOL语句进行等价变换，对查询进行重写。

  **SOL的查询重写包括了子查询优化、等价谓词重写、视图重写、条件简化、连接消除和嵌套连接消除等**

  比如我们在讲解EXISTS子查询和IN子查询的时候，会根据小表驱动大表的原则选择适合的子查询。在WHERE子句中会尽量避免对字段进行函数运算，它们会让字段的索引失效。

  举例：查询评论内容开头为abc的内容都有哪些，如果在WHERE子句中使用了函数，语句就会写成下面这样：

```mysql
SELECT comment_id，comment_text，comment_time FROM product_comment WHERE
SUBSTRING(comment_text，1,3）='abc';
```

  采用查询重写的方式进行等价替换

```mysql
SELECT comment_id，comment_text，comment_time FROM product_comment WHERE comment_text LIKE
'abc%';
```

###### 第4步：优化物理查询

  物理查询优化是在确定了逻辑查询优化之后，采用物理优化技术（比如索引等），通过计算代价模型对 各种可能的访问路径进行估算，从而找到执行方式中代价最小的作为执行计划。在这个部分中，**我们需要掌握的重点是对索引的创建和使用。**

  但索引不是万能的，我们需要根据实际情况来创建索引。那么都有哪些情况需要考虑呢？我们在前面已经进行了细致的部析。

  SQL查询时需要对不同的数据表进行查询，因此在物理查询优化阶段也需要确定这些查询所采用的路径，具体的情况包括：

  1.单表扫描：对于单表扫描来说，我们可以全表扫描所有的数据，也可以局部扫描

  2.两张表的连接：常用的连接方式包括了嵌套循环连接、HASH连接和合并连接

  3.多张表的连接：多张数据表进行连接的时候，顺序很重要，因为不同的连接路径查询的效率不同，搜索空间
也会不同。我们在进行多表连接的时候，搜索空间可能会达到很高的数据量级，巨大的搜索空间显然会占用更多的资源，因此我们需要通过调整连接顺序，将搜索空间调整在一个可接受的范围内。

###### 第5步：使用 Redis 或 Memcached 作为缓存

  除了可以对SQL本身进行优化以外，我们还可以请外援提升查询的效率。

  因为数据都是存放到数据库中，我们需要从数据库层中取出数据放到内存中进行业务逻辑的操作，当用户量增大的时候，如果频繁地进行数据查询，会消耗数据库的很多资源。如果我们将常用的数据直接放到内存中，就会大幅提升查询的效率。

  建值存储数据库可以帮我们解决这个问题。

  常用的键值存储数据库有Redis和Memcached，它们都可以将数据存放到内存中。

  从可靠性来说，`Redis支持持久化`，可以让我们的数据保存在硬盘上，不过这样一来性能消耗也会比较大。而
Memcached仅仅是内存存储，不支持持久化。

  从支持的数据类型来说，Redis比Memcached要多，它不仅支持key-value类型的数据，还支持List，Set，Hash
等数据结构。当我们有持久化需求或者是更高级的数据处理需求的时候，就可以使用Redis。如果是简单的key-
value存储，则可以使用Memcached。

  **通常我们对于查询响应要求高的场景（响应时间短，吞吐量大），可以考虑内存数据库，毕竟术业有专攻**。传统的RDBMS都是将数据存储在硬盘上，而内存数据库则存放在内存中，查询起来要快得多。不过使用不同的工具，也增加了开发人员的使用成本。

###### 第6步：库级优化

  库级优化是站在数据库的维度上进行的优化策略，比如控制一个库中的数据表数量。另外，单一的数据库总会遇到各种限制，不如取长补短，利用“外援"的方式。通过`主从架构`优化我们的读写策略，通过对数据库进行垂直或者水平切分，突破单一数据库或数据表的访问限制，提升查询的性能。

**1. 读写分离**

  如果读和写的业务量都很大，并且它们都在同一个数据库服务器中进行操作，那么数据库的性能就会出现瓶颈
这时为了提升系统的性能，优化用户体验，我们可以采用读写分离的方式降低主数据库的负载，比如用主数据库
（master）完成写操作，用从数据库（slave）完成读操作。

![image-20220914220435708](D:/typora复制的图片/image-20220914220435708.png)

![image-20220914220458867](D:/typora复制的图片/image-20220914220458867.png)

**2. 数据分片**

  对`数据库分库分表`。当数据量级达到干万级以上时，有时候我们需要把一个数据库切成多份，放到不同的数据库服务器上，减少对单一数据库服务器的访问压力。如果你使用的是MySQL，就可以使用MySQL自带的分区表功能，当然你也可以考虑自己做`垂直拆分（分库）`、`水平拆分（分表）`、`垂直+水平拆分（分库分表）`。

![image-20220914220736479](D:/typora复制的图片/image-20220914220736479.png)

![image-20220914220849980](D:/typora复制的图片/image-20220914220849980.png)

> > 但需要注意的是，分拆在提升数据库性能的同时，也会增加维护和使用成本。

#### 优化MySQL服务器

  优化MySQL服务器主要从两个方面来优化，一方面是对硬件进行优化；另一方面是对MySQL服务的参数进行优化。这部分的内容需要较全面的知识，一般只有专业的数据库管理员才能进行这一类的优化。对于可以定制参数的操作系统，也可以针对MySQL进行操作系统优化。

##### 优化服务器硬件

  **服务器的硬件性能直接决定着MySQL数据库的性能**。硬件的性能瓶颈直接决定MySQL数据库的运行速度和效率。针对性能瓶颈提高硬件配置，可以提高MySQL数据库查询、更新的速度
。

  （1）`配置较大的内存`。足够大的内存是提高MySQL数据库性能的方法之一。内存的速度比磁盘I/O快得多，可以通过增加系统的`缓冲区容量`使数据在内存中停留的时间更长，以减少磁盘I/O。

  （2）`配置高速磁盘系统`，以减少读盘的等待时间，提高响应速度。磁盘的I/O能力，也就是它的寻道能力，目前的SCSI高速旋转的是7200转/分钟，这样的速度，一旦访问的用户量上去，磁盘的压力就会过大，如果是每天的网站pv（page view）在150W，这样的一般的配置就无法满足这样的需求了。现在SSD盛行，在SSD上随机访问和顺序访问性能几乎差不多，使用SSD可以减少随机IO带来的性能损耗
。

  （3）`合理分布磁盘I/O`，把磁盘I/O分散在多个设备上，以减少资源竞争，提高并行操作能力。

  （4）`配置多处理器`，MySQL是多线程的数据库，多处理器可同时执行多个线程。

##### 优化MySQL的参数

  通过优化MySQL的参数可以提高资源利用率，从而达到提高MySQL服务器性能的目的。

  MySQL服务的配置参数都在my.cnf或者my.ini文件的[mysqld组中。配置完参数以后，需要重新启动MySQL服
务才会生效。

  下面对几个对性能影响比较大的参数进行详细介绍。

* `innodb_buffer_pool_size` ：这个参数是Mysql数据库最重要的参数之一，表示InnoDB类型的` 表 和索引的最大缓存 `。它不仅仅缓存`索引数据` ，还会缓存`表的数据` 。这个值越大，查询的速度就会越快。但是这个值太大会影响操作系统的性能。

* `key_buffer_size` ：表示 `索引缓冲区的大小` 。索引缓冲区是所有的`线程共享` 。增加索引缓冲区可以得到更好处理的索引（对所有读和多重写）。当然，这个值不是越大越好，它的大小取决于内存的大小。如果这个值太大，就会导致操作系统频繁换页，也会降低系统性能。对于内存在 `4GB` 左右的服务器该参数可设置为 256M 或 384M 。

* `table_cache`：表示 `同时打开的表的个数` 。这个值越大，能够同时打开的表的个数越多。物理内存越大，设置就越大。默认为2402，调到512-1024最佳。这个值不是越大越好，因为同时打开的表太多会影响操作系统的性能。 

* `query_cache_size`：表示查询缓冲区的大小 。可以通过在MySQL控制台观察，如果 `Qcache_lowmem_prunes`的值非常大，则表明经常出现缓冲不够的情况，就要增加`Query_cache_size `的值；如果`Qcache_hits`的值非常大，则表明查询缓冲使用非常频繁，如果该值较小反而会影响效率，那么可以考虑不用查询缓存；`Qcache_free_blocks`，如果该值非常大，则表明缓冲区中碎片很多。MySQL8.0之后失效。该参数需要和`query_cache_type`配合使用。 

* `query_cache_type `的值是0时，所有的查询都不使用查询缓存区。但是`query_cache_type=0`并不会导致MySQL释放`query_cache_size`所配置的缓存区内存。 

  * 当`query_cache_type=1`时，所有的查询都将使用查询缓存区，除非在查询语句中指定 `SQL_NO_CACHE` ，如`SELECT SQL_NO_CACHE * FROM tbl_name`。 
  * 当`query_cache_type=2`时，只有在查询语句中使用 `SQL_CACHE` 关键字，查询才会使用查询缓 存区。使用查询缓存区可以提高查询的速度，这种方式只适用于修改操作少且经常执行相同的 查询操作的情况。 

* `sort_buffer_size` ：表示每个 `需要进行排序的线程分配的缓冲区的大小` 。增加这个参数的值可以 提高 `ORDER BY` 或 `GROUP BY` 操作的速度。默认数值是2 097 144字节（约2MB）。对于内存在4GB 左右的服务器推荐设置为6-8M，如果有100个连接，那么实际分配的总共排序缓冲区大小为100 × 6 ＝ 600MB。

* `join_buffer_size = 8M` ：表示 `联合查询操作所能使用的缓冲区大小` ，和sort_buffer_size一样， 该参数对应的分配内存也是每个连接独享。 

* `read_buffer_size` ：表示`每个线程连续扫描时为扫描的每个表分配的缓冲区的大小（字节）` 。当线 程从表中连续读取记录时需要用到这个缓冲区。`SET SESSION read_buffer_size=n`可以临时设置该参 数的值。默认为64K，可以设置为4M。 

* `innodb_flush_log_at_trx_commit` ：表示` 何时将缓冲区的数据写入日志文件` ，并且将日志文件写入磁盘中。该参数对于innoDB引擎非常重要。该参数有3个值，分别为0、1和2。该参数的默认值 为1。 

  * 值为 0 时，表示 `每秒1次` 的频率将数据写入日志文件并将日志文件写入磁盘。每个事务的 commit并不会触发前面的任何操作。该模式速度最快，但不太安全，mysqld进程的崩溃会导致上一秒钟所有事务数据的丢失。 
  * 值为 1 时，表示`每次提交事务时`将数据写入日志文件并将日志文件写入磁盘进行同步。该模式是最安全的，但也是最慢的一种方式。因为每次事务提交或事务外的指令都需要把日志写入 （flush）硬盘。 
  * 值为 2 时，表示`每次提交事务时`将数据写入日志文件， 每隔1秒 将日志文件写入磁盘。该模式速度较快，也比0安全，只有在操作系统崩溃或者系统断电的情况下，上一秒钟所有事务数 据才可能丢失。

* `innodb_log_buffer_size` ：这是 InnoDB 存储引擎的 `事务日志所使用的缓冲区` 。为了提高性能， 也是先将信息写入 Innodb Log Buffer 中，当满足 innodb_flush_log_trx_commit 参数所设置的相应条 件（或者日志缓冲区写满）之后，才会将日志写到文件（或者同步到磁盘）中。 

* `max_connections` ：表示 `允许连接到MySQL数据库的最大数量` ，默认值是 `151` 。如果状态变量 `connection_errors_max_connections `不为零，并且一直增长，则说明不断有连接请求因数据库连接 数已达到允许最大值而失败，这是可以考虑增大`max_connections` 的值。在Linux 平台下，性能好的服务器，支持 500-1000 个连接不是难事，需要根据服务器性能进行评估设定。这个连接数 `不是越大越好` ，因为这些连接会浪费内存的资源。过多的连接可能会导致MySQL服务器僵死。 

* `back_log` ：用于`控制MySQL监听TCP端口时设置的积压请求栈大小` 。如果MySql的连接数达到 `max_connections`时，新来的请求将会被存在堆栈中，以等待某一连接释放资源，该堆栈的数量即 `back_log`，如果等待连接的数量超过`back_log`，将不被授予连接资源，将会报错。5.6.6 版本之前默认值为 50 ， 之后的版本默认为 50 + （max_connections / 5）， 对于Linux系统推荐设置为小于512 的整数，但最大不超过900。 如果需要数据库在较短的时间内处理大量连接请求， 可以考虑适当增大back_log 的值。

* `thread_cache_size `： `线程池缓存线程数量的大小` ，当客户端断开连接后将当前线程缓存起来， 当在接到新的连接请求时快速响应无需创建新的线程 。这尤其对那些使用短连接的应用程序来说可以极大的提高创建连接的效率。那么为了提高性能可以增大该参数的值。默认为60，可以设置为 120。

  可以通过如下几个MySQL状态值来适当调整线程池的大小：

  ```mysql
  show global status like 'Thread%';
  ```

  当 Threads_cached 越来越少，但 Threads_connected 始终不降，且 Threads_created 持续升高，可 适当增加 thread_cache_size 的大小。

* `wait_timeout` ：指定 一个请求的最大连接时间 ，对于4GB左右内存的服务器可以设置为5-10。

* interactive_timeout ：表示服务器在关闭连接前等待行动的秒数。

  这里给出一份my.cnf的参考配置：

> > [mysqld] 
> >
> > port = 3306 
> >
> > serverid = 1 
> >
> > socket = /tmp/mysql.sock 
> >
> > skip-locking 
> >
> > \#避免MySQL的外部锁定，减少出错几率增强稳定性。 
> >
> > skip-name-resolve 
> >
> > \#禁止MySQL对外部连接进行DNS解析，使用这一选 项可以消除MySQL进行DNS解析的时间。但需要注意，如果开启该选项，则所有远程主机连接授权 都要使用IP地址方式，否则MySQL将无法正常处理连接请求！ 
> >
> > back_log = 384 
> >
> > key_buffer_size = 256M 
> >
> > max_allowed_packet = 4M 
> >
> > thread_stack = 256K 
> >
> > table_cache = 128K 
> >
> > sort_buffer_size = 6M 
> >
> > read_buffer_size = 4M 
> >
> > read_rnd_buffer_size=16M 
> >
> > join_buffer_size = 8M 
> >
> > myisam_sort_buffer_size = 64M 
> >
> > table_cache = 512 
> >
> > thread_cache_size = 64 
> >
> > query_cache_size = 64M 
> >
> > tmp_table_size = 256M 
> >
> > max_connections = 768 
> >
> > max_connect_errors = 10000000 
> >
> > wait_timeout = 10 
> >
> > thread_concurrency = 8 
> >
> > \#该参数取值为服务器逻辑CPU数量\*2，在本 例中，服务器有2颗物理CPU，而每颗物理CPU又支持H.T超线程，所以实际取值为4*2=8 
> >
> > skip_networking 
> >
> > \#开启该选项可以彻底关闭MySQL的TCP/IP连接方式，如果WEB服务器是以远程连接 的方式访问MySQL数据库服务器则不要开启该选项！否则将无法正常连接！ 
> >
> > table_cache=1024 
> >
> > innodb_additional_mem_pool_size=4M 
> >
> > \#默认为2M 
> >
> > innodb_flush_log_at_trx_commit=1 
> >
> > innodb_log_buffer_size=2M 
> >
> > \#默认为1M 
> >
> > innodb_thread_concurrency=8 
> >
> > \#你的服务器CPU 有几个就设置为几。建议用默认一般为8 
> >
> > tmp_table_size=64M 
> >
> > \#默认为16M，调到64-256最佳
> >
> > thread_cache_size=120
> >
> > query_cache_size=32M

  很多情况还需要具体情况具体分析！

**举例**

  下面是一个电商平台，类似京东或天猫这样的平台。商家购买服务，入住平台，开通之后，商家可以在系统中上架各种商品，客户通过手机App、微信小程序等渠道购买商品，商家接到订单以后安排快递送货。

  刚刚上线的时候，系统运行状态良好。但是，随着入住的商家不断增多，使用系统的用户量越来越多，每天的订单数据达到了5万条以上。这个时候，系统开始出现问题，CPU使用率不断升。终于，双十一或者618活动高峰的时候，CPU使用率达到99%，这实际上就意味着，系统的计算资源已经耗尽，再也无法处理任何新的订单了。
换句话说，系统已经崩溃了。

  这个时候，我们想到了对系统参数进行调整，因为参数的值决定了资源配置的方式和投放的程度为了解决这个题，一共调整3个系统参数，分别是

* InnoDB_flush_log_at_trx_commit
* InnoDB_buffer_pool_size
* InnoDB_buffer_pool_instances

  下面我们就说一说调整这三个参数的原因是什么

**（1）调整系统参数InnoDB_flush_log_at_trx_commit**

  这个参数适用于InnoDB存储引擎，电商平台系统中的表用的存储引擎都是InnoDB。默认的值是1，意思是每次
提交事务的时候，都把数据写入日志，并把日志写入磁盘。这样做的好处是数据`安全性最佳`，不足之处在于每次提交事务，都要进行磁盘写入的操作。在`大并发的场景下`，过于频繁的磁盘读写会导致CPU资源浪费，系统效率变低。

  这个参数的值还有2个可能的选项，分别是0和2。我们把这个参数的值改成了2。这样就不用每次提交事务的
时候都启动磁盘读写了，在大并发的场景下，可以改善系统效率，降低CPU使用率。即便出现故障，损失的数据也比较小。

**（2）调整系统参数InnoDB_buffer_pool_size**

  这个参数的意思是，InnoDB存储引擎使用`缓存来存储索引和数据`。这个值越大，可以加载到缓存区的索引和数据量就越多，需要的磁盘读写就越少。

  因为我们的MySQL服务器是数据库`专属服务器`，只用来运行MySQL数据库服务，没有其他应用了，而我们的计算机是64位机器，内存也有128G。于是我们把这个参数的值调整为64G。这样一来，磁盘读写次数可以大幅降低，我们就可以充分利用内存，释放出一些CPU的资源。

**（3）调整系统参数InnoDB_buffer_pool_instances**

  这个参数可以将InnoDB的缓存区分成几个部分，这样可以提高系统的`并行处理能力`，因为可以允许多个进程同
时处理不同部分的缓存区。

  我们把InnoDB_buffer_pool_instances的值修改为64，意思就是把InnoDB的缓存区分成64个分区，这样就可以
同时有`多个进程`进行数据操作，CPU的效率就高多了。修改好了系统参数的值，要重启MySQL数据库服务器。

> > 总结一下就是遇到CPU资源不足的问题，可以从下面2个思路去解决
> >
> > * 疏通拥堵路段，消除瓶颈，让等待的时间更短
> > * 开拓新的通道，增加并行处理能力

#### 优化数据库结构

  一个好的`数据库设计方案`对于数据库的性能常常会起到`事半功倍`的效果。合理的数据库结构不仅可以使数据库占用更小的磁盘空间，而且能够使查询速度更快。数据库结构的设计需要考虑`数据冗余`、`查询和更新的速度`、`字段
的数据类型`是否合理等多方面的内容。

##### 拆分表：冷热数据分离

  拆分表的思路是，把1个包含很多字段的表拆分成2个或者多个相对较小的表。这样做的原因是，这些表中某些
字段的操作频率很高（热数据），经常要进行查询或者更新操作，而另外一些字段的使用频率却很低（冷数
据），`冷热数据分离`，可以减小表的宽度。如果放在一个表里面，每次查询都要读取大记录，会消耗较多的资
源。

  MySQL限制每个表最多存储`4096`列，并且每一行数据的大小不能超过`65535字节`。表越宽，把表装载进内存缓冲池时所占用的内存也就越大，也会消耗更多的IO。`冷热数据分离的目的`是：①减少磁盘IO，保证热数据的内存缓存命中率。②更有效的利用缓存，避免读入无用的冷数据。

**举例1：**

   会员members表 存储会员登录认证信息，该表中有很多字段，如id、姓名、密码、地址、电 话、个人描述字段。其中地址、电话、个人描述等字段并不常用，可以将这些不常用的字段分解出另一 个表。将这个表取名叫members_detail，表中有member_id、address、telephone、description等字段。 这样就把会员表分成了两个表，分别为 members表 和 members_detail表 。 

  创建这两个表的SQL语句如下：

```mysql
CREATE TABLE members (
  id int(11) NOT NULL AUTO_INCREMENT,
  username varchar(50) DEFAULT NULL,
  password varchar(50) DEFAULT NULL,
  last_login_time datetime DEFAULT NULL,
  last_login_ip varchar(100) DEFAULT NULL,
  PRIMARY KEY(Id)
);

CREATE TABLE members_detail (
  Member_id int(11) NOT NULL DEFAULT 0,
  address varchar(255) DEFAULT NULL,
  telephone varchar(255) DEFAULT NULL,
  description text
);
```

  如果需要查询会员的基本信息或详细信息，那么可以用会员的id来查询。如果需要将会员的基本信息和 详细信息同时显示，那么可以将members表和members_detail表进行联合查询，查询语句如下：

```mysql
SELECT * FROM members LEFT JOIN members_detail on members.id =
members_detail.member_id;
```

  通过这种分解可以提高表的查询效率。对于字段很多且有些字段使用不频繁的表，可以通过这种分解的 方式来优化数据库的性能。

##### 增加中间表

  对于需要经常联合查询的表，可以建立中间表以提高查询效率。通过建立中间表，**把需要经常联合查询的数据插入中间表中，然后将原来的联合查询改为对中间表的查询**，以此来提高查询效率。

  首先，分析经常联合查询表中的字段；然后，使用这些字段建立一个中间表，并将原来联合查询的表的数据插入中间表中；最后，使用中间表来进行查询。

  举例1：学生信息表和班级表的SQL语句如下：

```mysql
CREATE TABLE `class` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `className` VARCHAR(30) DEFAULT NULL,
  `address` VARCHAR(40) DEFAULT NULL,
  `monitor` INT NULL ,
  PRIMARY KEY (`id`)
) ENGINE=INNODB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

CREATE TABLE `student` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `stuno` INT NOT NULL 
   `name` VARCHAR(20) DEFAULT NULL,
  `age` INT(3) DEFAULT NULL,
  `classId` INT(11) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=INNODB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;
```

  现在有一个模块需要经常查询带有学生名称（name）、学生所在班级名称（className）、学生班级班 长（monitor）的学生信息。根据这种情况可以创建一个 temp_student 表。temp_student表中存储学生 名称（stu_name）、学生所在班级名称（className）和学生班级班长（monitor）信息。创建表的语句 如下：

```mysql
CREATE TABLE `temp_student` (
`id` INT(11) NOT NULL AUTO_INCREMENT,
`stu_name` INT NOT NULL ,
`className` VARCHAR(20) DEFAULT NULL,
`monitor` INT(3) DEFAULT NULL,
PRIMARY KEY (`id`)
) ENGINE=INNODB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;
```

  接下来，从学生信息表和班级表中查询相关信息存储到临时表中：

```mysql
insert into temp_student(stu_name,className,monitor)
select s.name,c.className,c.monitor
from student as s,class as c
where s.classId = c.id
```

  以后，可以直接从temp_student表中查询学生名称、班级名称和班级班长，而不用每次都进行联合查 询。这样可以提高数据库的查询速度。

> > 如果用户信息修改了，是不是会导致temp_vip中的数据不一致的问题呢？如何同步数据呢？
> >
> > 方式1：清空数据->重新添加数据
> >
> > 方式2：使用视图

##### 增加冗余字段

  设计数据库表时应尽量遵循范式理论的规约，尽可能减少冗余字段，让数据库设计看起来精致、优雅。 但是，合理地加入冗余字段可以提高查询速度。 

  表的规范化程度越高，表与表之间的关系就越多，需要连接查询的情况也就越多。尤其在数据量大，而 且需要频繁进行连接的时候，为了提升效率，我们也可以考虑增加冗余字段来减少连接。

##### 优化数据类型

  改进表的设计时，可以考虑优化字段的数据类型。这个问题在大家刚从事开发时基本不算是问题。但是，随着你的经验越来越丰富，参与的项目越来越大，数据量也越来越多的时候，你就不能只从系统稳定性的角度来思考问题了，还要考虑到系统整体的稳定性和效率，此时，**优先选择符合存储需要的最小的数据类型**。

  列的字段越大，建立索引时所需要的空间也就越大，这样一页中所能存储的索引节点的数量也就越少，在遍历时所需要的IO次数也就越多，索引的性能也就越差。

**情况1：对整数类型数据进行优化。**

  遇到整数类型的字段可以用 INT 型 。这样做的理由是，INT 型数据有足够大的取值范围，不用担心数 据超出取值范围的问题。刚开始做项目的时候，首先要保证系统的稳定性，这样设计字段类型是可以 的。但在数据量很大的时候，数据类型的定义，在很大程度上会影响到系统整体的执行效率。 

  对于 非负型 的数据（如自增ID、整型IP）来说，要优先使用无符号整型 UNSIGNED 来存储。因为无符号 相对于有符号，同样的字节数，存储的数值范围更大。如tinyint有符号为-128-127，无符号为0-255，多 出一倍的存储空间。

**情况2：既可以使用文本类型也可以使用整数类型的字段，要选择使用整数类型。**

  跟文本类型数据相比，大整数往往占用 更少的存储空间 ，因此，在存取和比对的时候，可以占用更少的 内存空间。所以，在二者皆可用的情况下，尽量使用整数类型，这样可以提高查询的效率。如：将IP地 址转换成整型数据。

**情况3：避免使用TEXT、BLOB数据类型**

  MySQL`内存临时表`不支持TEXT、BLOB这样的大数据类型，如果查询中包含这样的数据，在排序等操作时，就不能使用内存临时表，必须使用`磁盘临时表`进行。并且对于这种数据，MySQL还是要进行二次查询，会使SQL性能变得很差，但是不是说一定不能使用这样的数据类型。

  如果一定要使用，建议把BLOB或是TEXT列`分离到单独的扩展表`中，查询时一定不要使用select*，而只需要取出必要的列，不需要TEXT列的数据时不要对该列进行查询。

**情况4：避免使用ENUM类型**

  修改ENUM值需要使用ALTER语句。

  ENUM类型的ORDER BY操作效率低，需要额外操作。使用TINYINT来代替ENUM类型。

**情况5：使用TIMESTAMP存储时间**

  TIMESTAMP存储的时间范围1970-01-0100:00:01～2038-01-19-03:14:07。TIMESTAMP使用4字节，DATETIME使用8个
字节，同时TIMESTAMP具有自动赋值以及自动更新的特性。

**情况6：用DECIMAL代替FLOAT和DOUBLE存储精确浮点数**

  1）非精准浮点：float.double

  2）精准浮点：decimal

  Decimal类型为精准浮点数，在计算时不会丢失精度，尤其是财务相关的金融类数据。占用空间由定义的宽度决定，每4个字节可以存储9位数字，并且小数点要占用一个字节。可用于存储比bigint更大的整型数据。

  **总之，遇到数据量大的项目时，一定要在充分了解业务需求的前提下，合理优化数据类型这样才能充分发挥资源的效率，使系统达到最优**

##### 优化插入记录的速度

  插入记录时，影响插入速度的主要是索引、唯一性校验、一次插入记录条数等。根据这些情况可以分别进行优化。这里我们分为MyISAM引擎和InnoDB存储引擎来讲。

**1.MyISAM引擎的表**：

**①禁用索引**

  对于非空表，插入记录时，MySQL会根据表的索引对插入的记录建立索引。如果插入大量数据，建立索引就会降低插入记录的速度。为了解决这种情况，可以在插入记录之前禁用索引，数据插入完毕后再开启索引。

  禁用索引的语句如下：

```mysql
ALTER TABLE table_name DISABLE KEYS;
```

  重新开启索引的语句如下：

```mysql
ALTER TABLE table_name ENABLE KEYS;
```

**②禁用唯一性检查**

  插入数据时，MySQL会对插入的记录进行唯一性校验。这种唯一性校验会降低插入记录的速度。为了降低这种情况对查询速度的影响，可以在插入记录之前禁用唯一性检查，等到记录插入完毕后再开启。

  禁用唯一性检查的语句如下：

```mysql
SET UNIQUE_CHECKS=0;
```

  开启唯一性检查的语句如下：

```mysql
SET UNIQUE_CHECKS=1;
```

**③ 使用批量插入**

  插入多条记录时，可以使用一条INSERT语句插入一条记录，也可以使用一条INSERT语句插入多条记录。

  插入一条记录的INSERT语句情形如下：

```mysql
insert into student values(1,'zhangsan',18,1);
insert into student values(2,'lisi',17,1);
insert into student values(3,'wangwu',17,1);
insert into student values(4,'zhaoliu',19,1);
```

  使用一条INSERT语句插入多条记录的情形如下：

```mysql
insert into student values
(1,'zhangsan',18,1),
(2,'lisi',17,1),
(3,'wangwu',17,1),
(4,'zhaoliu',19,1);
```

  第2种情形的插入速度要比第1种情形快。

**④ 使用LOAD DATA INFILE 批量导入**

  当需要批量导入数据时，如果能用LOAD DATA IN FILE语句，就尽量使用。因为LOAD DATA IN FILE语句导入数据的速度比INSERT语句快。

**2. InnoDB引擎的表：**

**① 禁用唯一性检查**

  插入数据之前执行`set unique_checks=0`来禁止对唯一索引的检查，数据导入完成之后再运行`set
unique_checks=1`。这个和MyISAM引擎的使用方法一样。

**②禁用外键检查**

  插入数据之前执行禁止对外键的查，数据插入完成之后再恢复对外键的检查。

  禁用外键检查的语句如下：

```mysql
SET foreign_key_checks=0；
```

  恢复对外键的检查语句如下：

```mysql
SET foreign_key_checks=1;
```

**③ 禁止自动提交**

  插入数据之前禁止事务的自动提交，数据导入完成之后，执行恢复自动提交操作。

  禁止自动提交的语句如下：

```mysql
set autocommit=0;
```

  恢复自动提交的语句如下：

```mysql
set autocommit=1；
```

##### 使用非空约束

  **在设计字段的时候，如果业务允许，建议尽量使用非空约束**。

  ①进行比较和计算时，省去要对NULL值的字段判断是否为空的开销，提高存储效率
。

  ②非空字段也容易创建索引。因为索引NULL列需要额外的空间来保存，所以要占用更多的空间。使用非空约束，就可以节省存储空间（每个字段1个bit）。

##### 分析表、检查表与优化表

  MySQL提供了分析表、检查表和优化表的语句。分析表主要是分析关键字的分布，检查表主要是检查表是否存在错误，优化表主要是消除删除或者更新造成的空间浪费。

###### 分析表

  MySQL中提供了ANALYZE TABLE语句分析表，ANALYZE TABLE语句的基本语法如下：

```mysql
ANALYZE [LOCAL | NO_WRITE_TO_BINLOG] TABLE tbl_name[,tbl_name]…
```

  默认的，MySQL服务会将 ANALYZE TABLE语句写到binlog中，以便在主从架构中，从服务能够同步数据。 可以添加参数LOCAL 或者 NO_WRITE_TO_BINLOG取消将语句写到binlog中。 

  使用 `ANALYZE TABLE` 分析表的过程中，数据库系统会自动对表加一个只读锁 。在分析期间，只能读取表中的记录，不能更新和插入记录。ANALYZE TABLE语句能够分析InnoDB和MyISAM类型的表，但是不能作用于视图。

  ANALYZE TABLE分析后的统计结果会反应到 `cardinality` 的值，该值统计了表中某一键所在的列不重复的值的个数。**该值越接近表中的总行数，则在表连接查询或者索引查询时，就越优先被优化器选择使用**。也就是索引列的cardinality的值与表中数据的总条数差距越大，即使查询的时候使用了该索引作为查 询条件，存储引擎实际查询的时候使用的概率就越小。下面通过例子来验证下。cardinality可以通过 SHOW INDEX FROM 表名查看。

###### 检查表

  MySQL中可以使用 CHECK TABLE 语句来检查表。CHECK TABLE语句能够检查InnoDB和MyISAM类型的表是否存在错误。CHECK TABLE语句在执行过程中也会给表加上 只读锁 。

  对于MyISAM类型的表，CHECK TABLE语句还会更新关键字统计数据。而且，CHECK TABLE也可以检查视图是否有错误，比如在视图定义中被引用的表已不存在。

  该语句的基本语法如下：

```mysql
CHECK TABLE tbl_name [, tbl_name] ... [option] ...
option = {QUICK | FAST | MEDIUM | EXTENDED | CHANGED}
```

  其中，tbl_name是表名；option参数有5个取值，分别是QUICK、FAST、MEDIUM、EXTENDED和 CHANGED。各个选项的意义分别是：

* QUICK ：不扫描行，不检查错误的连接。 
* FAST ：只检查没有被正确关闭的表。 
* CHANGED ：只检查上次检查后被更改的表和没有被正确关闭的表。 
* MEDIUM ：扫描行，以验证被删除的连接是有效的。也可以计算各行的关键字校验和，并使用计算 出的校验和验证这一点。 
* EXTENDED ：对每行的所有关键字进行一个全面的关键字查找。这可以确保表是100%一致的，但 是花的时间较长。

  option只对MyISAM类型的表有效，对InnoDB类型的表无效。比如：

```mysql
check table student;
```

  该语句对于检查的表可能会产生多行信息。最后一行有一个状态的 Msg_type 值，Msg_text 通常为 OK。 如果得到的不是 OK，通常要对其进行修复；是 OK 说明表已经是最新的了。表已经是最新的，意味着存储引擎对这张表不必进行检查。

###### 优化表

**方式1：OPTIMIZE TABLE**

  MySQL中使用 OPTIMIZE TABLE 语句来优化表。但是，OPTILMIZE TABLE语句只能优化表中的 VARCHAR 、 BLOB 或 TEXT 类型的字段。一个表使用了这些字段的数据类型，若已经 删除 了表的一大部 分数据，或者已经对含有可变长度行的表（含有VARCHAR、BLOB或TEXT列的表）进行了很多 更新 ，则 应使用OPTIMIZE TABLE来重新利用未使用的空间，并整理数据文件的 碎片 。

  OPTIMIZE TABLE 语句对InnoDB和MyISAM类型的表都有效。该语句在执行过程中也会给表加上 只读锁 。

  OPTILMIZE TABLE语句的基本语法如下：

```mysql
OPTIMIZE [LOCAL | NO_WRITE_TO_BINLOG] TABLE tbl_name [, tbl_name] ...
```

  LOCAL | NO_WRITE_TO_BINLOG关键字的意义和分析表相同，都是指定不写入二进制日志。

![image-20220915124154596](D:/typora复制的图片/image-20220915124154596.png)

  执行完毕，Msg_text显示

> > ‘numysql.SYS_APP_USER’, ‘optimize’, ‘note’, ‘Table does not support optimize, doing recreate + analyze instead’

  原因是我服务器上的MySQL是InnoDB存储引擎。

  到底优化了没有呢？看官网！ https://dev.mysql.com/doc/refman/8.0/en/optimize-table.html 

  在MyISAM中，是先分析这张表，然后会整理相关的MySQL datafile，之后回收未使用的空间；在InnoDB 中，回收空间是简单通过Alter table进行整理空间。在优化期间，MySQL会创建一个临时表，优化完成之 后会删除原始表，然后会将临时表rename成为原始表。

> > 说明： 在多数的设置中，根本不需要运行OPTIMIZE TABLE。即使对可变长度的行进行了大量的更 新，也不需要经常运行， 每周一次 或 每月一次 即可，并且只需要对 特定的表 运行。

**举例**

```
1.新建一张表，使用存储过程往里面放入100W数据，或者更多一些，争取能够以兆的单位显示
2.查看服务器上数据文件的大小，文件目录是/var/1ib/mysgl/所在的数据库
3.删除二分之一的数据，然后再查看当前数据文件的大小，会发现此时大小是不变的
4.使用OPTIMIZE table 表名; 命令优化表
5.再查看当前数据文件的大小，会发现此时大小已经变化了，做了空间的回收
```

  优化前：

![image-20220915124658756](D:/typora复制的图片/image-20220915124658756.png)

  优化后：

![image-20220915124726723](D:/typora复制的图片/image-20220915124726723.png)

**方式2：使用mysqlcheck命令**

```mysql
mysqlcheck -0 DatabaseName TableName -u root -p******;
```

  mysqlcheck是Linux中的rompt，-o是代表Optimize。

**举例：优化所有的表**

```mysql
mysqlcheck -0 DatabaseName -u root -p*****
#或
mysqlcheck -0 --all-databases -u root -p****
```

##### 小结

  上述这些方法都是有利有弊的。比如： 

* 修改数据类型，节省存储空间的同时，你要考虑到数据不能超过取值范围； 
* 增加冗余字段的时候，不要忘了确保数据一致性； 
* 把大表拆分，也意味着你的查询会增加新的连接，从而增加额外的开销和运维的成本。 

  因此，你一定要结合实际的业务需求进行权衡。

#### 大表优化

  当MySQL单表记录数过大时，数据库的CRUD性能会明显下降，一些常见的优化措施如下：

##### 限定查询的范围

  **禁止不带任何限制数据范围条件的查询语句。**比如：我们当用户在查询订单历史的时候，我们可以控制 在一个月的范围内；

##### 读/写分离

  经典的数据库拆分方案，主库负责写，从库负责读。

* 一主一从模式：

  ![image-20220915125539347](D:/typora复制的图片/image-20220915125539347.png)

* 双主双从模式：

  ![image-20220915125617556](D:/typora复制的图片/image-20220915125617556.png)

##### 垂直拆分

  当数据量级达到 `千万级` 以上时，有时候我们需要把一个数据库切成多份，放到不同的数据库服务器上， 减少对单一数据库服务器的访问压力。

![image-20220915125730192](D:/typora复制的图片/image-20220915125730192.png)

* 如果数据库中的数据表过多，可以采用`垂直分库`的方式，将关联的数据表部署在同一个数据库上
* 如果数据表中的列过多，可以采用`垂直分表`的方式，将一张数据表分拆成多张数据表，把经常一起使用的列放到同一张表里。

  **垂直拆分的优点：**可以使得列数据变小，在查询时减少读取的Block数，减少I/O次数。此外，垂直分区可以简化表的结构，易于维护。

  **垂直拆分的缺点：**主键会出现冗余，需要管理冗余列，并会引起JOIN操作。此外，垂直拆分会让事务变得更加复杂。

##### 水平拆分

* 尽量控制单表数据量的大小，建议控制在1000万以内。1000万并不是MySQL数据库的限制，过大会造成修改表结构、备份、恢复都会有很大的问题。此时可以用`历史数据归档`（应用于日志数据），`水平分表`（应用于业务数据）等手段来控制数据量大小。
* 这里我们主要考虑业务数据的水平分表策略。将大的数据表按照`某个属性维度`分拆成不同的小表，每张小表
  保持相同的表结构。比如你可以按照年份来划分，把不同年份的数据放到不同的数据表中。2017年、2018年和2019年的数据就可以分别放到三张数据表中。
* 水平分表仅是解决了单一表数据过大的问题，但由于表的数据还是在同一台机器上，其实对于提升MySQL并发能力没有什么意义，所以水平拆分最好分库，从而达到分布式的目的。

![image-20220915130629973](D:/typora复制的图片/image-20220915130629973.png)

  水平拆分能够支持非常大的数据量存储，应用端改造也少，但`分片事务难以解决`，`跨节点Join性能较差`，逻辑复杂。《Java工程师修炼之道》的作者推荐**尽量不要对数据进行分片，因为拆分会带来逻辑、部署、运维的各种复杂度**，一般的数据表在优化得当的情况下支撑干万以下的数据量是没有太大问题的。如果实在要分片，尽量选择客户端分片架构，这样可以减少一次和中间件的网络I/O。

  下面补充一下数据库分片的两种常见方案：

* **客户端代理：分片逻辑在应用端，封装在jar包中，通过修改或者封装JDBC层采实现。**当当网的Sharding-
  JDBC、阿里的TDDL是两种比较常用的实现。
* **中间件代理：在应用和数据中间加了一个代理层。分片逻辑统一维护在中间件服务中。**我们现在谈的Mycat、360的Atlas、网易的DDB等等都是这种架构的实现。

#### 其它调优策略

##### 服务器语句超时处理

  在MySQL 8.0中可以设置 服务器语句超时的限制 ，单位可以达到 毫秒级别 。当中断的执行语句超过设置的毫秒数后，服务器将终止查询影响不大的事务或连接，然后将错误报给客户端。 

  设置服务器语句超时的限制，可以通过设置系统变量`MAX_EXECUTION_TIME`来实现。默认情况下， `MAX_EXECUTION_TIME`的值为0，代表没有时间限制。 例如：

```mysql
SET GLOBAL MAX_EXECUTION_TIME=2000;
SET SESSION MAX_EXECUTION_TIME=2000; #指定该会话中SELECT语句的超时时间
```

##### 创建全局通用表空间

  MySQL8.0使用`CREATE TABLESPACE`语句来创建一个`全局通用表空间`。全局表空间可以被所有的数据库的表共
享，而且相比于独享表空间，**使用手动创建共享表空间可以节约元数据方面的内存**。可以在创建表的时候，指定属于哪个表空间，也可以对已有表进行表空间修改等。

  下面创建名为atguigu1的共享表空间，SQL语句如下：

```mysql
CREATE TABLESPACE atguigu1 ADD datafile `atguigu1.ibd` file_block_size=16k;
```

  指定表空间，SOL语句如下

```mysql
CREATE TABLE test(id int，name varchar(10)) engine=innodb default charset utf8mb4
tablespace atguigu1;
```

  也可以通过ALTERTABLE语句指定表空间，SOL语句如下：

```mysql
alter table test tablespace atguigu1;
```

  如何删除创建的共享表空间？因为是共享表空间，所以不能直接通过drop table tbname删除，这样操作并不能回
收空间。当确定共享表空间的数据都没用，并且依赖该表空间的表均已经删除时，可以通过`drop tablespace`
删除共享表空间来释放空间，如果依赖该共享表空间的表存在，就会删除失败。如下所示

```mysql
# Tablespace `atguigu1` is not empty.
DROP TABLESPACE atguigu1;
```

  所以应该首先删除依赖该表空间的数据表，SOL语句如下；

```mysql
DROP TABLE test;
```

  最后即可删除表空间，SOL语句如下：

```mysql
DROP TABLESPACE atguigu1;
```

##### MySQL 8.0新特性：隐藏索引对调优的帮助

  不可见索引的特性对于性能调试非常有用。在MySQL8.0中，索引可以被“隐藏”和“显示”。**当一个索引被隐藏时，它不会被查询优化器所使用**。也就是说，管理员可以隐藏一个索引，然后观察对数据库的影响。如果数据库性能
有所下降，就说明这个索引是有用的，于是将其“恢复显示”即可；如果数据库性能看不出变化，就说明这个索引是多余的，可以删掉了。

  需要注意的是当索引被隐藏时，它的内容仍然是和正常索引一样实时更新的。如果一个索引需要长期被隐藏，那么可以将其删除，因为索引的存在会影响插入、更新和删除的性能。

  数据表中的主键不能被设置invisible。



### 事务基础知识

#### 数据库事务概述

  事务是数据库区别于文件系统的重要特性之一，当我们有了事务就会让数据库始终保持一致性，同时我们还能通过事务的机制恢复到某个时间点，这样可以保证已提交到数据库的修改不会因为系统前溃而去失。

##### 存储引擎支持情况

 ` SHOW ENGINES` 命令来查看当前 MySQL 支持的存储引擎都有哪些，以及这些存储引擎是否支持事务。

```mysql
SHOW ENGINES;
```

![image-20220915140359653](D:/typora复制的图片/image-20220915140359653.png)

  能看出在 MySQL 中，只有InnoDB 是支持事务的。

##### 基本概念

  **事务：**一组逻辑操作单元，使数据从一种状态变换到另一种状态。 

  **事务处理的原则：**保证所有事务都作为 一个工作单元 来执行，即使出现了故障，都不能改变这种执行方 式。当在一个事务中执行多个操作时，要么所有的事务都被提交( commit )，那么这些修改就 永久 地保 存下来；要么数据库管理系统将 放弃 所作的所有 修改 ，整个事务回滚( rollback )到最初状态。

```mysql
#案例：AA用户给BB用户转账100
update account set moneymoney100 where name ='AA';
#服务器容机
update account set moneymoney + 188 where name ='BB'：;
```

##### 事务的ACID特性

* **原子性（atomicity）：**

    原子性是指事务是一个不可分割的工作单位，要么全部提交，要么全部失败回滚。即要么转账成功，要么转账失
  败，是不存在中间的状态。如果无法保证原子性会怎么样？就会出现数据不一致的情形，A账户减去100元，
  账户增加100元操作失败，系统将无故丢失100元。

* **一致性（consistency）：**

    （国内很多网站上对一致性的阐述有误，具体你可以参考 Wikipedia 对[Consistency](https://en.wikipedia.org/wiki/ACID)的阐述）。

    根据定义，一致性是指事务执行前后，数据从一个 `合法性状态` 变换到另外一个 `合法性状态` 。这种状态是 `语义上` 的而不是语法上的，跟具体的业务有关。 

    那什么是合法的数据状态呢？满足 `预定的约束` 的状态就叫做合法的状态。通俗一点，这状态是由你自己 来定义的（比如满足现实世界中的约束）。满足这个状态，数据就是一致的，不满足这个状态，数据就 是不一致的！如果事务中的某个操作失败了，系统就会自动撤销当前正在执行的事务，返回到事务操作之前的状态。

  **举例1：**

    A账户有200元，转账300元出去，此时A账户余额为-100元。你自然就发现了此时数据是不一致的，为什
  么呢？因为你定义了一个状态，余额这列必须>=0。

  **举例2：**

    A账户200元，转账50元给B账户，A账户的钱扣了，但是B账户因为各种意外，余额并没有增加。你也知道此时数据是不一致的，为什么呢？因为你定义了一个状态，要求A+B的总余额必须不变。

  **举例3：**

    在数据表中我们将姓名字段设置为唯一性约束，这时当事务进行提交或者事务发生回滚的时候，如果数据表中的姓名不唯一，就破坏了事务的一致性要求。

* **隔离性（isolation）：**

    事务的隔离性是指一个事务的执行` 不能被其他事务干扰 `，即一个事务内部的操作及使用的数据对 `并发` 的其他事务是隔离的，并发执行的各个事务之间不能互相干扰。 

    如果无法保证隔离性会怎么样？假设A账户有200元，B账户0元。A账户往B账户转账两次，每次金额为50 元，分别在两个事务中执行。如果无法保证隔离性，会出现下面的情形：

  ```mysql
  UPDATE accounts SET money = money - 50 WHERE NAME = 'AA';
  
  UPDATE accounts SET money = money + 50 WHERE NAME = 'BB';
  ```

  ![image-20220915141825843](D:/typora复制的图片/image-20220915141825843.png)

* **持久性（durability）：**

    持久性是指一个事务一旦被提交，它对数据库中数据的改变就是 永久性的 ，接下来的其他操作和数据库 故障不应该对其有任何影响。 

    持久性是通过 事务日志 来保证的。日志包括了 重做日志 和 回滚日志 。当我们通过事务对数据进行修改 的时候，首先会将数据库的变化信息记录到重做日志中，然后再对数据库中对应的行进行修改。这样做 的好处是，即使数据库系统崩溃，数据库重启后也能找到没有更新到数据库系统中的重做日志，重新执 行，从而使事务具有持久性。

> > 总结
> >
> >   ACID是事务的四大特性，在这四个特性中，原子性是基础，隔离性是手段，一致性是约束条件，而持久性是
> > 我们的目的。
> >
> >   数据库事务，其实就是数据库设计者为了方便起见，把需要保证原子性、隔离性、一致性和持久性的一或多个数据库操作称为一个事务。

##### 事务的状态

  我们现在知道 `事务` 是一个抽象的概念，它其实对应着一个或多个数据库操作，MySQL根据这些操作所执 行的不同阶段把 `事务` 大致划分成几个状态：+

* **活动的（active）**

    事务对应的数据库操作正在执行过程中时，我们就说该事务处在 活动的 状态。

* **部分提交的（partially committed）**

    当事务中的最后一个操作执行完成，但由于操作都在内存中执行，所造成的影响并 没有刷新到磁盘 时，我们就说该事务处在 部分提交的 状态。

* **失败的（failed）**

    当事务处在 活动的 或者 部分提交的 状态时，可能遇到了某些错误（数据库自身的错误、操作系统 错误或者直接断电等）而无法继续执行，或者人为的停止当前事务的执行，我们就说该事务处在 失 败的 状态。

* **中止的（aborted）**

    如果事务执行了一部分而变为`失败的`状态，那么就需要把已经修改的事务中的操作还原到事务执 行前的状态。换句话说，就是要撤销失败事务对当前数据库造成的影响。我们把这个撤销的过程称 之为` 回滚` 。当` 回滚` 操作执行完毕时，也就是数据库恢复到了执行事务之前的状态，我们就说该事 务处在了 `中止的` 状态。

  **举例：**

  ```mysql
  UPDATE accounts SET money = money - 50 WHERE NAME = 'AA';
  
  UPDATE accounts SET money = money + 50 WHERE NAME = 'BB';
  ```

* **提交的（committed）** 

    当一个处在 `部分提交的` 状态的事务将修改过的数据都 `同步到磁盘` 上之后，我们就可以说该事务处在了 `提交的` 状态。

  一个基本的状态转换图如下所示：

![image-20220915143110473](D:/typora复制的图片/image-20220915143110473.png)

  图中可见，只有当事务处于`提交的`或者`中止的`状态时，一个事务的生命周期才算是结束了。对于已经提交的事务来说，该事务对数据库所做的修改将永久生效，对于处于中止状态的事务，该事务对数据库所做的所有修改都会被回滚到没执行该事务之前的状态。

#### 如何使用事务

  使用事务有两种方式，分别为 `显式事务` 和` 隐式事务` 。

##### 显式事务

**步骤1：** 

  `START TRANSACTION` 或者 `BEGIN` ，作用是显式开启一个事务。

```mysql
BEGIN;
#或者
START TRANSACTION;
```

 ` START TRANSACTION` 语句相较于` BEGIN` 特别之处在于，后边能跟随几个 `修饰符` ：

  ①` READ ONLY` ：标识当前事务是一个 `只读事务` ，也就是属于该事务的数据库操作只能读取数据，而不 能修改数据。

> > 补充：只读事务中只是不允许修改那些其他事务也能访问到的表中的数据，对于临时表来说（我们使用
> > CREATE TMEPORARY TABLE创建的表），由于它们只能在当前会话中可见，所以只读事务其实也是可以对临时表进行增、删、改操作的。

  ② `READ WRITE （默认）` ：标识当前事务是一个 `读写事务` ，也就是属于该事务的数据库操作既可以读取数据， 也可以修改数据。

  ③` WITH CONSISTENT SNAPSHOT` ：启动一致性读。

  比如：

```mysql
START TRANSACTION READ ONLY;#开启一个只读事务
```

```mysql
START TRANSACTION READ ONLY, WITH CONSISTENT SNAPSHOT：#开启只读事务和一致性读
```

```mysql
START TRANSACTION READ WRITE, WITH CONSISTENT SNAPSHOT#开启读写事务和一致性读
```

  注意：

* `READ ONLY`和`READ WRITE`是用来设置所谓的事务`访问模式`的，就是以只读还是读写的方式来访问数据库中的数据，一个事务的访问模式不能同时既设置为`只读`的也设置为`读写`的，所以不能同时把`READ ONLY`和`
  READ WRITE`放到`START TRANSACTION`语句后边。
* 如果我们不显式指定事务的访问模式，那么该事务的访问模式就是`读写`模式。

**步骤2：**

  一系列事务中的操作（主要是DML，不含DDL）

**步骤3：**

  提交事务或中止事务（即回滚事务)

```mysql
#提交事务。当提交事务后，对数据库的修改是永久性的
COMMIT;
```

```mysql
#回滚事务。即撤销正在进行的所有没有提交的修改
ROLLBACK;
```

```mysql
#将事务回滚到某个保存点
ROLLBACK TO [ISAVEPOINT];
```

  其中关于SAVEPOINT相关操作有

```mysql
#在事务中创建保存点，方便后续针对保存点进行回滚。一个事务中可以存在多个保存点
SAVEPOINT 保存点名称;
```

```mysql
#删除某个保存点
RELEASE SAVEPOINT 保存点名称;
```

##### 隐式事务

  MySQL中有一个系统变量 autocommit ：

```mysql
SHOW VARIABLES LIKE 'autocommit';
```

  默认情况下，如果我们不显式的使用`START TRANSACTION`或者`BEGIN`语句开启一个事务，那么每一条语句都算
是一个独立的事务，这种特性称之为事务的自动提交。也就是说，不以START TRANSACTION或者BEGIN语句显式的开启一个事务，那么下边这两条语句就相当于放到两个独立的事务中去执行

```mysql
UPDATE account SET balance = balance - 10 WHERE id = 1; # 此时这条DML操作是一个独立的事务

UPDATE account SET balance = balance + 10 WHERE id = 2; # 此时这条DML操作是一个独立的事务
```

  当然，如果我们想关闭这种 自动提交 的功能，可以使用下边两种方法之一：

* 显式的的使用 `START TRANSACTION` 或者 `BEGIN` 语句开启一个事务。这样在本次事务提交或者回 滚前会暂时关闭掉自动提交的功能。 

* 把系统变量 `autocommit` 的值设置为 `OFF` ，就像这样：

  ```mysql
  # 关闭提交，针对于DML操作是有效的，对DDL操作是无效的。
  SET autocommit = false;
  #或
  SET autocommit = 0;
  ```

  这样的话，我们写入的多条语句就算是属于同一个事务了，直到我们显式的写出`COMMIT`语句来把这个事务提交掉，或者显式的写出ROLLBACK语句来把这个事务回滚。

> > 补充：Oracle默认不自动提交，需要手写COMMIT命令，而MySQL默认自动提交。

##### 隐式提交数据的情况

* **数据定义语言（Data definition language，缩写为：DDL）**

  数据库对象，指的就是数据库、表、视图、存储过程等结构。当我们使用CREATE、ALTER、DROP等语句
  去修改数据库对象时，就会隐式的提交前边语句所属于的事务。即：

  ```mysql
  BEGIN；
  SELECT... #事务中的一条语句
  UPDATE..，#事务中的一条语句
  ...#事务中的其它语句
  CREATE TABLE...#此语句会隐式的提交前边语句所属于的事务
  ```

* **隐式使用或修改mysql数据库中的表**

  当我们使用ALTER USER、CREATE USER、DROP USER、GRANT、RENAME USER、REVOKE、SET 
  PASSWORD等语句时也会隐式的提交前边语句所属于的事务。

* **事务控制或关于锁定的语句**

  ① 当我们在一个事务还没提交或者回滚时就又使用 START TRANSACTION 或者 BEGIN 语句开启了 另一个事务时，会 隐式的提交 上一个事务。即：

  ```mysql
  BEGIN;
  SELECT..#事务中的一条语句
  UPDATE..#事务中的一条语句
  ...#事务中的其它语句
  BEGIN;#此语句会隐式的提交前边语句所属于的事务
  ```

  ② 当前的 autocommit 系统变量的值为 OFF ，我们手动把它调为 ON 时，也会 隐式的提交 前边语 句所属的事务。

  ③ 使用 LOCK TABLES 、 UNLOCK TABLES 等关于锁定的语句也会 隐式的提交 前边语句所属的事 务。

* **加载数据的语句**

  使用LOAD DATA语句来批量往数据库中导入数据时，也会隐式的提交前边语句所属的事务。

* **关于MySQL复制的一些语句**

  使用START SLAVE、STOP SLAVE、RESET SLAVE、CHANGE MASTER TO等语句时会隐式的提交前边语句
  所属的事务。

* **其它的一些语句**

  使用ANALYZE TABLE、CACHE INDEX、CHECK TABLE、FLUSH、LOAD INDEX INTO CACHE、
  OPTIMIZE TABLE、REPAIR TABLE、RESET等语句也会隐式的提交前边语句所属的事务。

##### 使用举例1：提交与回滚

**情况一**

  我们看下在 MySQL 的默认状态下，下面这个事务最后的处理结果是什么。

```mysql
CREATE TABLE user(name varchar(20), PRIMARY KEY (name)) ENGINE=InnoDB;

BEGIN;
INSERT INTO user SELECT '张三';  #此时不会自动提交数据
COMMIT;

BEGIN;  #开启一个新的事务
INSERT INTO user SELECT '李四';  #此时不会自动提交数据
INSERT INTO user SELECT '李四';  #受主键的影响，不能添加成功
ROLLBACK;

# 查询结果只有 张三
SELECT * FROM user;
```

  使用ROLLBACK 会将数据回滚到最近一次COMMIT上。

**情况二**

  重新创建一张表，或者把上面创建的表清空。

```mysql
# 重新创建
CREATE TABLE user (name varchar(20), PRIMARY KEY (name)) ENGINE=InnoDB;
# 或清空上述表
# DDL操作会自动提交数据，不受autocommit变量的影响
TRUNCATE TABLE user;

BEGIN; # 开启事务
INSERT INTO user SELECT '张三'; #此时不会自动提交数据
COMMIT;

INSERT INTO user SELECT '李四';   # 默认情况下(即autocommit为true)，DML操作也会自动提交数据。
INSERT INTO user SELECT '李四';   # 事务的失败的状态
ROLLBACK;

# 查询结果有 张三、李四
SELECT * FROM user;
```

**情况3：**

```mysql
# 重新创建
CREATE TABLE user (name varchar(20), PRIMARY KEY (name)) ENGINE=InnoDB;
# 或清空上述表
# DDL操作会自动提交数据，不受autocommit变量的影响
TRUNCATE TABLE user;

SELECT @@completion_type; # 查看默认值为 NO_CHAIN

SET @@completion_type = 1;

BEGIN; # 开启事务
INSERT INTO user SELECT '张三'; #此时不会自动提交数据
COMMIT;

INSERT INTO user3 VALUES('李四');
INSERT INTO user3 VALUES('李四'); 

ROLLBACK;

# 查询结果只有 张三
SELECT * FROM user3;
```

  你能看到相同的SQL代码，只是在事务开始之前设置了`SET @@completion_type=1;`，结果就和我们第一次处理的一样，只有一个“张三”。这是为什么呢？

  MySQL中completion_type参数的作用，实际上这个参数有3种可能：

* `completion=0`，这是默认情况。当我们执行COMMIT的时候会提交事务，在执行下一个事务时，还需要使用`START TRANSACTION`或者`BEGIN`来开启。
* `completion=1`，这种情况下，当我们提交事务后，相当于执行了`COMMIT AND CHAIN`，也就是开启一个链式事务，即当我们提交事务之后会开启一个相同隔离级别的事务。
* `completion=2`，这种情况下`COMMIT=COMMIT AND RELEASE`，也就是当我们提交后，会自动与服务器断开连接。

> > 当我们设置 autocommit=0 时，不论是否采用 START TRANSACTION 或者 BEGIN 的方式来开启事 务，都需要用 COMMIT 进行提交，让事务生效，使用 ROLLBACK 对事务进行回滚。 当我们设置 autocommit=1 时，每条 SQL 语句都会自动进行提交。 不过这时，如果你采用 START TRANSACTION 或者 BEGIN 的方式来显式地开启事务，那么这个事务只有在 COMMIT 时才会生效， 在 ROLLBACK 时才会回滚。

##### 使用举例2：测试不支持事务的engine

```mysql
#举例2：体会INNODB 和 MyISAM

CREATE TABLE test1(i INT) ENGINE = INNODB;

CREATE TABLE test2(i INT) ENGINE = MYISAM;

#针对于innodb表
BEGIN
INSERT INTO test1 VALUES (1);
ROLLBACK;

# 此时表里没有数据
SELECT * FROM test1;


#针对于myisam表:不支持事务
BEGIN
INSERT INTO test2 VALUES (1);
ROLLBACK;

# 有数据
SELECT * FROM test2;
```

##### 使用举例3：SAVEPOINT

```mysql
#举例3：体会savepoint

CREATE TABLE user3(NAME VARCHAR(15),balance DECIMAL(10,2));

BEGIN
INSERT INTO user3(NAME,balance) VALUES('张三',1000);
COMMIT;

SELECT * FROM user3;


BEGIN; # 开启新事务
UPDATE user3 SET balance = balance - 100 WHERE NAME = '张三';

UPDATE user3 SET balance = balance - 100 WHERE NAME = '张三';

SAVEPOINT s1;#设置保存点

UPDATE user3 SET balance = balance + 1 WHERE NAME = '张三';

ROLLBACK TO s1; #回滚到保存点

# 800
SELECT * FROM user3;

ROLLBACK; #回滚操作

# 1000
SELECT * FROM user3;
```

#### 事务隔离级别

  MySQL是一个 `客户端／服务器` 架构的软件，对于同一个服务器来说，可以有若干个客户端与之连接，每 个客户端与服务器连接上之后，就可以称为一个会话（ `Session` ）。每个客户端都可以在自己的会话中 向服务器发出请求语句，一个请求语句可能是某个事务的一部分，也就是对于服务器来说可能同时处理 多个事务。事务有` 隔离性` 的特性，理论上在某个事务 对某个数据进行访问 时，其他事务应该进行 排 队 ，当该事务提交之后，其他事务才可以继续访问这个数据。但是这样对 性能影响太大 ，我们既想保持 事务的隔离性，又想让服务器在处理访问同一数据的多个事务时 性能尽量高些 ，那就看二者如何权衡取舍了。

##### 数据准备

  我们需要创建一个表：

```mysql
CREATE TABLE student (
    studentno INT,
    name VARCHAR(20),
    class varchar(20),
    PRIMARY KEY (studentno)
) Engine=InnoDB CHARSET=utf8;
```

  然后向这个表里插入一条数据：

```mysql
INSERT INTO student VALUES(1, '小谷', '1班');
```

  现在表里的数据就是这样的：

```mysql
 # 1, '小谷', '1班'
 select * from student;
```

##### 数据并发问题

  针对事务的隔离性和并发性，我们怎么做取舍呢？先看一下访问相同数据的事务在 不保证串行执行 （也 就是执行完一个再执行另一个）的情况下可能会出现哪些问题：

**1. 脏写（ Dirty Write ）**

  对于两个事务 Session A、Session B，如果事务Session A `修改了` 另一个` 未提交` 事务Session B `修改过` 的数 据，那就意味着发生了`脏写`。

![image-20220915173217367](D:/typora复制的图片/image-20220915173217367.png)

  Session A和Session B各开启了一个事务，Session B中的事务先将studentno列为1的记录的name列更新为“李四”
然后Session A中的事务接着又把这条studentno列为1的记录的name列更新为‘张三’。如果之后Session B中的事务进行了回滚，那么Session A中的更新也将不复存在，这种现象就称之为脏写。这时Session A中的事务就没有效果了，明明把数据更新了，最后也提交事务了，最后看到的数据什么变化也没有。这里大家对事务的隔离级比较了解的话，会发现默认隔离级别下，上面Session A中的更新语句会处于等待状态，这里只是跟大家说明一下会出现这样现象。

**2. 脏读（ Dirty Read ）**

  对于两个事务 Session A、Session B，Session A `读取`了已经被 Session B `更新` 但还` 没有被提交` 的字段。 之后若 Session B `回滚` ，Session A `读取` 的内容就是 `临时且无效的`。 

![image-20220915173554120](D:/typora复制的图片/image-20220915173554120.png)

  Session A和Session B各开启了一个事务，Session B中的事务先将studentno列为1的记录的name列更新 为'张三'，然后Session A中的事务再去查询这条studentno为1的记录，如果读到列name的值为'张三'，而 Session B中的事务稍后进行了回滚，那么Session A中的事务相当于读到了一个不存在的数据，这种现象 就称之为 脏读 。

**3. 不可重复读（ Non-Repeatable Read ）**

  对于两个事务Session A、Session B，Session A `读取` 了一个字段，然后 Session B `更新` 了该字段。 之后 Session A `再次读取` 同一个字段， `值就不同 `了。那就意味着发生了不可重复读。 

![image-20220915173722766](D:/typora复制的图片/image-20220915173722766.png)

  我们在Session B中提交了几个` 隐式事务` （注意是隐式事务，意味着语句结束事务就提交了），这些事务 都修改了studentno列为1的记录的列name的值，每次事务提交之后，如果Session A中的事务都可以查看 到最新的值，这种现象也被称之为 `不可重复读 `。

**4. 幻读（ Phantom ）**

  对于两个事务Session A、Session B, Session A 从一个表中 `读取` 了一个字段, 然后 Session B 在该表中` 插入` 了一些新的行。 之后, 如果 Session A` 再次读取` 同一个表, 就会多出几行。那就意味着发生了幻读。 

![image-20220915173839350](D:/typora复制的图片/image-20220915173839350.png)

  Session A中的事务先根据条件 studentno > 0这个条件查询表student，得到了name列值为'张三'的记录； 之后Session B中提交了一个` 隐式事务` ，该事务向表student中插入了一条新记录；之后Session A中的事务 再根据相同的条件 studentno > 0查询表student，得到的结果集中包含Session B中的事务新插入的那条记 录，这种现象也被称之为 `幻读` 。我们把新插入的那些记录称之为 `幻影记录` 。

**注意1：**

  有人会有疑问，那如果Session B中删除了一些符合studentno > 0的记录而不是插入新记录，那Session A
之后再根据studentno > 0的条件读取的记录变少了，这种现象算不算幻读呢？这种现象`不属于幻读`，幻读强调的是一个事务按照某个相同条件多次读取记录时，后读取时读到了之前没有读到的记录。

**注意2：**

  那对于先前已经读到的记录，之后又读取不到这种情况，算啥呢？这相当于对每一条记录都发生了不可重复读的现象。幻读只是重点强调了读取到了之前读取没有获取到的记录。

##### SQL中的四种隔离级别

  上面介绍了几种并发事务执行过程中可能遇到的一些问题，这些问题有轻重缓急之分，我们给这些问题 按照严重性来排一下序：

```
脏写 > 脏读 > 不可重复读 > 幻读：
```

  我们愿意舍弃一部分隔离性来换取一部分性能在这里就体现在：设立一些隔离级别，隔离级别越低，并 发问题发生的就越多。 SQL标准 中设立了4个 隔离级别 ：

* `READ UNCOMMITTED` ：读未提交，在该隔离级别，所有事务都可以看到其他未提交事务的执行结 果。不能避免脏读、不可重复读、幻读。 
* `READ COMMITTED` ：读已提交，它满足了隔离的简单定义：一个事务只能看见已经提交事务所做 的改变。这是大多数数据库系统的默认隔离级别（但不是MySQL默认的）。可以避免脏读，但不可 重复读、幻读问题仍然存在。 
* `REPEATABLE READ` ：可重复读，事务A在读到一条数据之后，此时事务B对该数据进行了修改并提 交，那么事务A再读该数据，读到的还是原来的内容。可以避免脏读、不可重复读，但幻读问题仍 然存在。这是MySQL的默认隔离级别。 
* `SERIALIZABLE` ：可串行化，确保事务可以从一个表中读取相同的行。在这个事务持续期间，禁止 其他事务对该表执行插入、更新和删除操作。所有的并发问题都可以避免，但性能十分低下。能避 免脏读、不可重复读和幻读。

  SQL标准 中规定，针对不同的隔离级别，并发事务可以发生不同严重程度的问题（YES， 表示解决不了），具体情况如下：

![image-20220915181136920](D:/typora复制的图片/image-20220915181136920.png)

  脏写怎么没涉及到？因为脏写这个问题太严重了，不论是哪种隔离级别，都不允许脏写的情况发生。

  不同的隔离级别有不同的现象，并有不同的锁和并发机制，隔离级别越高，数据库的并发性能就越差，4 种事务隔离级别与并发性能的关系如下：



![image-20220915181210488](D:/typora复制的图片/image-20220915181210488.png)

##### MySQL支持的四种隔离级别

  不同的数据库厂商对SOL标准中规定的四种隔离级别支持不一样。比如，oracle就只支持READ COMMITTED（默
认隔离级别）和SERIALIZABLE隔离级别。MySQL星然支持4种隔离级别，但与SQL标准中所规定的各级隔离级别允许发生的问题却有些出入，MySQL在REPEATABLE READ隔离级别下，是可以禁止幻读问题的发生的。

  MySQL的默认隔离级别为REPEATABLE READ，我们可以手动修改一下事务的隔离级别。

```mysql
# 查看隔离级别，MySQL 5.7.20的版本之前：
# value 为 # 查看隔离级别，MySQL 5.7.20的版本之前：
mysql> SHOW VARIABLES LIKE 'tx_isolation';
SHOW VARIABLES LIKE 'tx_isolation';

# MySQL 5.7.20版本之后，引入transaction_isolation来替换tx_isolation

# 查看隔离级别，MySQL 5.7.20的版本及之后：
# value 为 REPEATABLE-READ
SHOW VARIABLES LIKE 'transaction_isolation';

#或者不同MySQL版本中都可以使用的：
SELECT @@transaction_isolation;
```

##### 如何设置事务的隔离级别

**通过下面的语句修改事务的隔离级别：**

```mysql
SET [GLOBAL|SESSION] TRANSACTION ISOLATION LEVEL 隔离级别;
#其中，隔离级别格式：
> READ UNCOMMITTED
> READ COMMITTED
> REPEATABLE READ
> SERIALIZABLE
```

  或者：

```mysql
SET [GLOBAL|SESSION] TRANSACTION_ISOLATION = '隔离级别'
#其中，隔离级别格式：
> READ-UNCOMMITTED
> READ-COMMITTED
> REPEATABLE-READ
> SERIALIZABLE
```

**关于设置时使用GLOBAL或SESSION的影响：**

* 使用 GLOBAL 关键字（在全局范围影响）：

  ```mysql
  SET GLOBAL TRANSACTION ISOLATION LEVEL SERIALIZABLE;
  #或
  SET GLOBAL TRANSACTION_ISOLATION = 'SERIALIZABLE';
  ```

  则： 

  * 当前已经存在的会话无效 
  * 只对执行完该语句之后产生的会话起作用

* 使用 SESSION 关键字（在会话范围影响）：

  ```mysql
  SET SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;
  #或
  SET SESSION TRANSACTION_ISOLATION = 'SERIALIZABLE';
  ```

  则：

  *  对当前会话的所有后续的事务有效 
  * 如果在事务之间执行，则对后续的事务有效 
  * 该语句可以在已经开启的事务中间执行，但不会影响当前正在执行的事务

  如果在服务器启动时想改变事务的默认隔离级别，可以修改启动参数transaction_isolation的值。比如，在启动服务器时指定了`transaction_isolation=SERIALIZABLE`，那么事务的默认隔离级别就从原采的
`REPEATABLE-READ`变成了`SERIALIZABLE`。

> > 小结： 
> >
> > 数据库规定了多种事务隔离级别，不同隔离级别对应不同的干扰程度，隔离级别越高，数据一致性 就越好，但并发性越弱。

##### 不同隔离级别举例

  初始化数据：

```mysql
# 创建表
CREATE TABLE account(
  id INT PRIMARY KEY AUTO_INCREMENT,
  NAME VARCHAR(15),
  balance DECIMAL(10,2)
);
#如果已经有表，则清空
TRUNCATE TABLE account;

INSERT INTO account VALUES (1,'张三',100), (2,'李四',0);
```

**演示1. 读未提交之脏读**

  设置隔离级别为未提交读：

![image-20220915192116262](D:/typora复制的图片/image-20220915192116262.png)

```mysql
# Session A
set session transaction_isolation = 'read-uncommitted';

# Session B
set session transaction_isolation = 'read-uncommitted';
```

```mysql
# Session A
BEGIN;
update account set balance = balance + 100
WHERE id = 1;
```

```mysql
# Session B
# id 为 1 的 balance 为200（脏读）
select * FROM account;
```

  此时Session A还没有提交，可以使用rollback进行回滚，回滚之后的数据是100。而Session B，读取到Session A未提交的数据，这就是脏读。

```mysql
# Session A
ROLLBACK;
# id 为 1 的 balance 为100
select * FROM account;
```

**演示2：读已提交**

![image-20220915221146260](D:/typora复制的图片/image-20220915221146260.png)

  清空account表，再添加数据。

```mysql
truncate table account;
INSERT INTO account VALUES (1,'张三',100), (2,'李四',0);
```

  修改隔离级别：

```mysql
# Session A
set session transaction_isolation = 'read-committed';

# Session B
set session transaction_isolation = 'read-committed';
```

  开启事务：

```mysql
# Session A
BEGIN;

update account set balance = balance - 100
WHERE id = 1;
```

  事务2开启：

```mysql
# Session B
BEGIN;

# 查到的数据 id 为 1的balance为100，避免脏读
SELECT * FROM account;
```

  事务1提交：

```mysql
# Session A
COMMIT;
```

  事务2再次查询：

```mysql
# 查到的数据 id 为 1的balance为50
# 避免了脏读，但是出现了不可重复读取
SELECT * FROM account;
```

**演示3：可重复读**

![image-20220915225317152](D:/typora复制的图片/image-20220915225317152.png)

  修改隔离级别：

```mysql
# Session A
set session transaction_isolation = 'repeatable-read';

# Session B
set session transaction_isolation = 'repeatable-read';
```

  开启事务：

```mysql
# Session A
BEGIN;

update account set balance = balance - 10
WHERE id = 1;
```

  事务2开启：

```mysql
# Session B
BEGIN;

# 查到的数据 id 为 1的balance为50，避免脏读
SELECT * FROM account;
```

  事务1提交：

```mysql
COMMIT;
```

  事务2再次查询：

```mysql
# 查到的数据 id 为 1的balance为50，避免了不可重复读
SELECT * FROM account;
```

**演示4：幻读**

![image-20220915225252763](D:/typora复制的图片/image-20220915225252763.png)

  如果隔离级别是repeatable read就不用修改，如果不是，就改为repeatable read。

  事务1开启：

```mysql
# Session A
BEGIN;

INSERT INTO account VALUES (3,'王五',100);    

COMMIT;
```

  事务2开启：

```mysql
# Session B
BEGIN;

# 2条
SELECT * FROM account;
```

  虽然查不出来，但是我们可以通过另一种方式去验证，比如，再一次添加相同数据：

```mysql
# Error
INSERT INTO account VALUES (3,'王五',100);  
```

  关闭事务：

```mysql
ROLLBACK;
```

  这里要灵活的`理解读取`的意思，第一次select是读取，第二次的insert其实也属于隐式的读取，只不过是在mysql
的机制中读取的，插入数据也是要先读取一下有没有主键冲突才能决定是否执行插入。

  幻读，并不是说两次读取获取的结果集不同，幻读侧重的方面是某一次的select操作得到的结果所表征的数据状态无法支撑后续的业务操作。更为具体一些：select某记录是否存在，不存在，准备插入此记录，但执行insert
时发现此记录已存在，无法插入，此时就发生了幻读。

  在RR隔离级别下，step1、step2是会正常执行的，step3则会报错主键冲突，对于事务1的业务来说是执行失败的，这里事务1就是发生了幻读，因为事务1在step1中读取的数据状态并不能支撑后续的业务操作，事务1：“见鬼了，我刚才读到的结果应该可以支持我这样操作才对啊，为什么现在不可以”。事务1不敢相信的又执行了
step4，发现和setp1读取的结果是一样的（RR下的MVCC机制）。此时，幻读无疑已经发生，事务1无论读取多少次，都查不到id=3的记录，但它的确无法插入这条他通过读取来认定不存在的记录（此数据已被事务2插
入），对于事务1来说，它幻读了。

  其实RR也是可以避免幻读的，通过对select操作手动加`行X锁（独占锁）`（SELECT...FOR  UPDATE这也正是
SERIALIZABLE隔离级别下会隐式为你做的事情）。同时，即便当前记录不存在，比如id=3是不存在的，当前事务也会获得一把记录锁（因为InnoDB的行锁锁定的是索引，故记录实体存在与否没关系，存在就加行×额，不存
在就加间隙锁），其他事务则无法插入此索引的记录，故杜绝了幻读。

   在`SERIALIZABLE隔离级别`下，step1执行时是会隐式的添加`行（X）锁/gap（x）锁`的，从而step2会被阻塞
step3会正常执行，待事务1提交后，事务2才能继续执行（主键冲突执行失败），对于事务1来说业务是正确
的，成功的阻塞拒杀了扰乱业务的事务2，对于事务1来说他前期读取的结果是可以支撑其后续业务的。

  所以MySQL的幻读并非什么读取两次返回结果集不同，而是事务在插入事先检测不存在的记录时，惊奇的发现这些数据已经存在了，之前的检测读获取到的数据如同鬼影一般。

#### 事务的常见分类

  从事务理论的角度来看，可以把事务分为以下几种类型： 

* 扁平事务（Flat Transactions） 
* 带有保存点的扁平事务（Flat Transactions with Savepoints） 
* 链事务（Chained Transactions） 
* 嵌套事务（Nested Transactions） 
* 分布式事务（Distributed Transactions）

  下面分别介绍几种类型：

  1）`扁平事务`是事务类型中最简单的一种，但是在实际生产环境中，这可能是使用最频繁的事务，在扁平事务
中，所有操作都处于同一层次，其由BEGIN WORK开始，由COMMIT WORK或ROLLBACK WORK结束，其间的操作是原子的，要么都执行，要么都回滚，因此，扁平事务是应用程序成为原子操作的基本组成模块。扁平事务虽然简单，但是在实际环境中使用最为频繁，也正因为其简单，使用频繁，故每个数据库系统都实现了对扁平事务的支持。扁平事务的主要限制是不能提交或者回滚事务的某一部分，或分几个步骤提交。

  扁平事务一般有三种不同的结果：①事务成功完成。在平常应用中约占所有事务的96%。②应用程序要求停止事
务。比如应用程序在捕获到异常时会回滚事务，约占事务的3%。③外界因素强制终止事务。如连接超时或连接断开，约占所有事务的1%。

  2）`带有保存点的扁平事务`除了支持扁平事务支持的操作外，还允许在事务执行过程中回滚到同一事务中较早的一个状态。这是因为某些事务可能在执行过程中出现的错误并不会导致所有的操作都无效，放弃整个事务不合乎要求，开销太大。

  `保存点（Savepoint）`用来通知事务系统应该记住事务当前的状态，以便当之后发生错误时，事务能回到保存点
当时的状态。对于扁平的事务来说，隐式的设置了一个保存点，然而在整个事务中，只有这一个保存点，因此，
回滚只能会滚到事务开始时的状态。

  3）`链事务`是指一个事务由多个子事务链式组成，它可以被视为保存点模式的一个变种。带有保存点的扁平事
务，当发生系统崩溃时，所有的保存点都将消失，这意味着当进行恢复时，事务需要从开始处重新执行，而不能从最近的一个保存点继续执行。`链事务的思想`是：在提交一个事务时，释放不需要的数据对象，将必要的处理上下文隐式地传给下一个要开始的事务，前一个子事务的提交操作和下一个子事务的开始操作合并成一个原子操作，这意味着下一个事务将看到上一个事务的结果，就好像在一个事务中进行一样。这样，**在提交子事务时就可以释放不需要的数据对象，而不必等到整个事务完成后才释放。**其工作方式如下：

![image-20220916010225198](D:/typora复制的图片/image-20220916010225198.png)

  链事务与带有保存点的扁平事务的不同之处体现在：

  ①带有保存点的扁平事务能回滚到任意正确的保存点，而链事务中的回滚仅限于当前事务，即只能恢复到最近的一个保存点。

  ②对于锁的处理，两者也不相同，链事务在执行COMMIT后即释放了当前所持有的锁，而带有保存点的扁平事务不影响迄今为止所持有的锁。

  4）`嵌套事务`是一个层次结构框架，由一个顶层事务（Top-Level Transaction）控制看各个层次的事务，顶层事务之下嵌套的事务被称为子事务（Subtransaction），其控制着每一个局部的变换，子事务本身也可以是嵌套事务。因此，嵌套事务的层次结构可以看成是一棵树。

5）`分布式事务`通常是在一个分布式环境下运行的扁平事务，因此，需要根据数据所在位置访问网络中不同节点的数据库资源。例如，一个银行用户从招商银行的账户向工商银行的账户转账1000元，这里需要用到分布式事务，因为不能仅调用某一家银行的数据库就完成任务。



### MySQL事务日志

  事务有4种特性：原子性、一致性、隔离性和持久性。那么事务的四种特性到底是基于什么机制实现呢？ 

* 事务的隔离性由 `锁机制` 实现。 
* 而事务的原子性、一致性和持久性由事务的 redo 日志和undo 日志来保证。
  * `REDO LOG` 称为` 重做日志` ，提供再写入操作，恢复提交事务修改的页操作，用来保证事务的持久性。 
  * `UNDO LOG` 称为` 回滚日志` ，回滚行记录到某个特定版本，用来保证事务的原子性、一致性。 

  有的DBA或许会认为 UNDO 是 REDO 的逆过程，其实不然。

* redo log：是存储引擎层（innodb）生成的日志，记录的是”`物理级别`“上的页修改操作，比如页号xxx、偏移量yyy
  写入了'zzz数据。主要为了保证数据的可靠性；
* undo log：是存储引擎层（innodb）生成的日志，记录的是`逻辑操作`日志，比如对某一行数据进行了INSERT语句操作，那么undo log就记录一条与之相反的DELETE操作。主要用于`事务的回滚`（undo log记录的是每个修改操
  作的`逆操作`）和`一致性非锁定读`（undo log回滚行记录到某种特定的版本---MVCC，即多版本并发控制）。

#### redo 日志

  InnoDB存储引擎是以`页为单位`来管理存储空间的。在真正访问页面之前，需要把在`磁盘上`的页缓存到内存中的
`Buffer Pool`之后才可以访问。所有的变更都必须`先更新缓冲池`中的数据，然后缓冲池中的`脏页`会以一定的频率被刷入磁盘（`checkPoint机制`），通过缓冲池来优化CPU和磁盘之间的鸿沟，这样就可以保证整体的性能不会下降太快。

##### 为什么需要REDO日志

  一方面，缓冲池可以帮助我们消除CPU和磁盘之间的鸿沟，checkpoint机制可以保证数据的最终落盘，然而由于
checkpoint`并不是每次变更的时候就触`发的，而是master线程隔一段时间去处理的。所以最坏的情况就是事务提交
后，刚写完缓冲池，数据库岩机了，那么这段数据就是丢失的，无法恢复。

  另一方面，事务包含持久性的特性，就是说对于一个已经提交的事务，在事务提交后即使系统发生了崩溃，这个事务对数据库中所做的更改也不能丢失。

  那么如何保证这个持久性呢？`一个简单的做法`：在事务提交完成之前把该事务所修改的所有页面都刷新到磁盘但是这个简单粗暴的做法有些问题：

* **修改量与刷新磁盘工作量严重不成比例**

  有时候我们仅仅修改了某个页面中的一个字节，但是我们知道在InnoDB中是以页为单位来进行磁盘IO的，也
  就是说我们在该事务提交时不得不将一个完整的页面从内存中刷新到磁盘，我们又知道一个页面默认是16KE
  大小，只修改一个字节就要刷新16KB的数据到磁盘上显然是太小题大做了。

* **随机IO刷新较慢**

  一个事务可能包含很多语句，即使是一条语句也可能修改许多页面，假如该事务修改的这些页面可能并不相邻，这就意味着在将某个事务修改的Buffer Pool中的页面`刷新到磁盘`时，需要进行很多的`随机IO`，随机IO比顺序IO要慢，尤其对于传统的机械硬盘来说。

  `另一个解决的思路`：我们只是想让已经提交了的事务对数据库中数据所做的修改永久生效，即使后来系统前溃在重启后也能把这种修改恢复出来。所以我们其实没有必要在每次事务提交时就把该事务在内存中修改过的全部页面刷新到磁盘，只需要把`修改`了哪些东西`记录一下`就好。比如，某个事务将系统表空间中第10号页面中偏移量为100处的那个字节的值1改成2。我们只需要记录一下：将第0号表空间的10号页面的偏移量为100处的值更新为2。

  InnoDB引擎的事务采用了WAL技术（`Write-Ahead Logging`），这种技术的思想就是先写日志，再写磁盘，只
有日志写入成功，才算事务提交成功，这里的日志就是redo log。当发生宕机且数据未刷到磁盘的时候，可以通过redo log来恢复，保证ACID中的D，这就是redo log的作用。

![image-20220916120628316](D:/typora复制的图片/image-20220916120628316.png)

##### REDO日志的好处、特点

###### 好处

* **redo日志降低了刷盘频率**
* **redo日志占用的空间非常小**

  存储表空间ID、页号、偏移量以及需要更新的值，所需的存储空间是很小的，刷盘快。

###### 特点

* **redo日志是顺序写入磁盘的**

  在执行事务的过程中，每执行一条语句，就可能产生若干条redo日志，这些日志是按照`产生的顺序写入磁盘的`，
也就是使用顺序IO，效率比随机IO快。

* **事务执行过程中，redo log不断记录**

  redo log跟bin log的区别，redo log是`存储引擎层`产生的，而bin log是`数据库层`产生的。假设一个事务，对表做
10万行的记录插入，在这个过程中，一直不断的往redo log顺序记录，而bin log不会记录，直到这个事务提交，才会一次写入到bin log文件中。

##### redo的组成

  Redo log可以简单分为以下两个部分：

* `重做日志的缓冲（redo log buffer）`，保存在内存中，是易失的。

  在服务器启动时就向操作系统申请了一大片称之为redo log buffer的`连续内存`空间，翻译成中文就是redo日志缓冲区。这片内存空间被划分成若干个连续的`redo log block`。一个`redo log block`占用512字节大小。

![image-20220916121935204](D:/typora复制的图片/image-20220916121935204.png)

  **参数设置：innodb_log_buffer_size;**

  redo log buffer大小，默认是16M，最大值是4096M，最小值为1M。

```mysql
# value 为 16777216 
show variables like '%innodb_log_buffer_size%';
```

* `重做日志文件（redo log file）`，保存在硬盘中，是持久的。

   其中`ib_logfile0`和`ib_logfile1`即为REDO日志。

##### redo的整体流程

  以一个更新事务为例，redo log 流转过程，如下图所示：

![image-20220916122706196](D:/typora复制的图片/image-20220916122706196.png)

```
第1步：先将原始数据从磁盘中读入内存中来，修改数据的内存拷贝
第2步：生成一条重做日志并写入redo log buffer，记录的是数据被修改后的值
第3步：当事务commit时，将redo log buffer中的内容刷新到 redo log file，对 redo log file采用追加
写的方式
第4步：定期将内存中修改的数据刷新到磁盘中
```

> > 体会： 
> >
> > Write-Ahead Log(预先日志持久化)：在持久化一个数据页之前，先将内存中相应的日志页持久化。

##### redo log的刷盘策略

  redo log的写入并不是直接写入磁盘的，InnoDB引擎会在写redo log的时候先写redo log buffer，之后以`一定的频率`刷入到真正的redo log file 中。这里的一定频率怎么看待呢？这就是我们要说的刷盘策略。

![image-20220916122941829](D:/typora复制的图片/image-20220916122941829.png)

  注意，redo log buffer刷盘到redo log file的过程并不是真正的刷到磁盘中去，只是刷入到`文件系统缓存`（page cache）中去（这是现代操作系统为了提高文件写入效率做的一个优化），真正的写入会交给系 统自己来决定（比如page cache足够大了）。那么对于InnoDB来说就存在一个问题，如果交给系统来同 步，同样如果系统宕机，那么数据也丢失了（虽然整个系统宕机的概率还是比较小的）。

  针对这种情况，InnoDB给出`innodb_flush_log_at_trx_commit`参数，该参数控制 commit提交事务 时，如何将 redo log buffer 中的日志刷新到 redo log file 中。它支持三种策略：

* `设置为0` ：表示每次事务提交时不进行刷盘操作。（系统默认master thread每隔1s进行一次重做日 志的同步）
* `设置为1` ：表示每次事务提交时都将进行同步，刷盘操作（` 默认值` ）
* `设置为2` ：表示每次事务提交时都只把 redo log buffer 内容写入 page cache，不进行同步。由os自 己决定什么时候同步到磁盘文件。

```mysql
# value 为 1
show variables like '%innodb_flush_log_at_trx_commit';
```

  另外，InnoDB存储引擎有一个后台线程，每隔`1秒`，就会把`redo log buffer`中的内容写到文件系统缓存(`page cache`)，然后调用刷盘操作。

![image-20220916124020882](D:/typora复制的图片/image-20220916124020882.png)

  也就是说，一个没有提交事务的`redo log`记录，也可能会刷盘。因为在事务执行过程 redo log 记录是会写入 `redo log buffer`中，这些redo log 记录会被`后台线程`刷盘。

![image-20220916124305159](D:/typora复制的图片/image-20220916124305159.png)

  除了后台线程每秒`1次`的轮询操作，还有一种情况，当`redo log buffer`占用的空间即将达到`innodb_log_buffer_size`（这个参数默认是16M）的一半的时候，后台线程会主动刷盘。

##### 不同刷盘策略演示

###### 流程图

![image-20220916124519782](D:/typora复制的图片/image-20220916124519782.png)

> > 小结：innodb_flush_log_at_trx_commit=1
> >
> > 为1时，只要事务提交成功，redo log记录就一定在硬盘里，不会有任何数据丢失。
> >
> > 如果事务执行期间MySQL挂了或岩机，这部分日志丢了，但是事务并没有提交，所以日志丢了也不会有损失。可以保证ACID的D，数据绝对不会丢失，但是效率最差的。
> >
> > 建议使用默认值，虽然操作系统岩机的概率理论小于数据库岩机的概率，但是一般既然使用了事务，那么数据的安全相对来说更重要些。

![image-20220916130427839](D:/typora复制的图片/image-20220916130427839.png)

> > 小结innodb_flush_log_at_trx_commit=2
> >
> > 为2时，只要事务提交成功，`redo log buffer`中的内容只写入文件系统缓存（`page cache`）
> > 如果仅仅只是MySQL挂了不会有任何数据丢失，但是操作系统岩机可能会有1秒数据的丢失，这种情况下无
> > 法满足ACID中的D。但是数值2肯定是效率最高的。

![image-20220916131338806](D:/typora复制的图片/image-20220916131338806.png)

> > 小结：innodb_flush_log_at_trx_commit=0
> >
> > 为0时，master thread中每1秒进行一次重做日志的fsync操作，因此实例crash最多丢失1秒钟内的事务。
> > （master thread是负责将缓冲池中的数据异步刷新到磁盘，保证数据的一致性）
> >
> > 数值0的话，是一种折中的做法，它的IO效率理论是高于1的，低于2的，这种策略也有丢失数据的风险，也无法保证D。

###### 举例

  比较innodb_flush_log_at_trx_commit对事务的影响。

```mysql
USE testDB;

CREATE TABLE test_load(
  a INT,
  b CHAR(80)
)ENGINE=INNODB;
```

```mysql
DELIMITER//

CREATE PROCEDURE p_load(COUNT INT UNSIGNED
BEGIN

    DECLARE s INT UNSIGNED DEFAULT 1;
    DECLARE c CHAR(80) DEFAULT REPEAT('a',80);
                        
    WHILE s <= COUNT DO
      INSERT INTO test_load SELECT NULL, c;
      COMMIT;
      SET s=s+1;
    END WHILE

END //

DELIMITER;
```

  存储过程代码中，每插入一条数据就进行一次显式的COMMIT操作。在默认的设置下，即参数
innodb_flush_log_at_trx_commit为1的情况下，InnoDB存储引擎会将重做日志缓冲中的日志写入文件，并调用一
次fsync操作。

  执行命令CALL p_load（30000），向表中插入3万行的记录，并执行3万次的fsync操作。在默认情况下所需的时间：

```mysql
CALL p_load(30000);
```

  `1 min 23 sec`的时间显然是不能接受的。而造成时间比较长的原因就在于fsync操作所需要的时间。

  修改参数innodb_flush_log_at_trx_commit，设置为0：

```mysql
set global innodb_flush_log_at_trx_commit = 0;
```

  再次调用：

```mysql
TRUNCATE test_load;

CALL p_load(30000);
```

  花费时间为37.945sec。

  修改参数innodb_flush_log_at_trx_commit，设置为2：

```mysql
set global innodb_flush_log_at_trx_commit = 2;
```

  再次调用：

```mysql
TRUNCATE test_load;

CALL p_load(30000);
```

  花费时间为45.173sec。

  而形成这个现象的主要原因是：后者大大减少了fsync的次数，从而提高了数据库执行的性能。

  下表显示了在innodb_flush_log_at_trx_commit的不同设置下，调用存储过程p_load插入3万行记录所需的时间

| innodb_flush_log_at_trx_commit | 执行所用的时间 |
| ------------------------------ | -------------- |
| 0                              | 37.945秒       |
| 1                              | 1分23秒        |
| 2                              | 45.173秒       |

  而针对上述存储过程，为了提高事务的提交性能，应该在将3万行记录插入表后进行一次的COMMIT操作，而不是每插入一条记录后进行一次COMMIT操作。这样做的好处是可以使事务方法在rollback时回滚到事务最开始的确定状态。

> > 虽然用户可以通过设置参数innodb_flush_log_at_trx_commit为0或2来提高事务提交的性能，但需清楚，这种
> > 设置方法丧失了事务的ACID特性

##### 写入redo log buffer 过程

###### 补充概念：Mini-Transaction

  MySQL把对底层页面中的一次原子访问的过程称之为一个`Mini-Transaction`，简称`mtr`，比如，向某个索引对应的B+树中插入一条记录的过程就是一个`Mini-Transaction`。一个所谓的`mtr`可以包含一组redo日志，在进行崩溃恢复时这一组`redo`日志作为一个不可分割的整体。

  一个事务可以包含若干条语句，每一条语句其实是由若干个 mtr 组成，每一个 mtr 又可以包含若干条 redo日志，画个图表示它们的关系就是这样：

![image-20220916133910446](D:/typora复制的图片/image-20220916133910446.png)

###### redo 日志写入log buffer

  向`log buffer`中写入redo日志的过程是顺序的，也就是先往前边的block中写，当该block的空闲空间用完之后
再往下一个block中写。当我们想往`log buffer`中写入redo日志时，第一个遇到的问题就是应该写在哪个block
的哪个偏移量处，所以InnoDB的设计者特意提供了一个称之为`buf_free`的全局变量，该变量指明后续写入的
redo日志应该写入到`log buffer`中的哪个位置，如图所示：

![image-20220916134734338](D:/typora复制的图片/image-20220916134734338.png)

  一个mtr执行过程中可能产生若干条redo日志，`这些redo日志是一个不可分割的组`，所以其实并不是每生成一条
redo日志，就将其插入到log buffer中，而是每个mtr运行过程中产生的日志先暂时存到一个地方，当该mtr结束的时候，将过程中产生的一组redo日志再全部复制到log buffer中。我们现在假设有两个名为`T1`、`T2`的事务，每个事务都包含2个mtr，我们给这几个mtr命名一下：

* 事务`T1`的两个`mtr`分别称为`mtr_T1_1`和`mtr_T1_2`。
* 事务`T2`的两个`mtr`分别称为`mtr_T2_1`和`mtr_T2_2`。

  每个mtr都会产生一组redo日志，用示意图来描述一下这些mtr产生的日志情况：

![image-20220916135118339](D:/typora复制的图片/image-20220916135118339.png)

​    不同的事务可能是 `并发` 执行的，所以 T1 、 T2 之间的 `mtr `可能是 `交替执行` 的。每当一个mtr执行完成时，伴随该mtr生成的一组redo日志就需要被复制到log buffer中，也就是说不同事务的mtr可能是交替写入log buffer的，我们画个示意图（为了美观，我们把一个mtr中产生的所有redo日志当做一个整体来画）：

![image-20220916135356884](D:/typora复制的图片/image-20220916135356884.png)

  有的mtr产生的redo日志量非常大，比如`mtr_t1_2`产生的redo日志占用空间比较大，占用了3个block来存储。

######  redo log block的结构图

  一个redo log block是由`日志头、日志体、日志尾`组成。日志头占用12字节，日志尾占用8字节，所以一个block真正能存储的数据是512-12-8=492字节。

> > **为什么一个block设计成512字节？**
> >
> > 这个和磁盘的扇区有关，机械磁盘默认的扇区就是512字节，如果你要写入的数据大于512字节，那么要写入
> > 的扇区肯定不止一个，这时就要涉及到盘片的转动，找到下一个扇区，假设现在需要写入两个扇区A和B，如果扇区A写入成功，而扇区B写入失败，那么就会出现非原子性的写入，而如果每次只写入和扇区的大小一样的512字节，那么每次的写入都是原子性的。

![image-20220916140010013](D:/typora复制的图片/image-20220916140010013.png)

  真正的redo日志都是存储到占用`496`字节大小的`log block body`中，图中的`log block header`和`log block trailer`存储的是一些管理信息。我们来看看这些所谓的`管理信息`都有什么。

![image-20220916140138701](D:/typora复制的图片/image-20220916140138701.png)

* `log block header`的属分别如下：
  * `LOG_BLOCK_HDR_NO`：log buffer是由log block组成，在内部log buffer就好似一个数组，因此
    LOG_BLOCK_HDR_NO用来标记这个数组中的位置。其是递增并且循环使用的，占用4个字节，但是由于第
    一位用来判断是否是flush bit，所以最大的值为2G。
  * `LOG_BLOCK_HDR_DATA_LEN`：表示block中已经使用了多少字节，初始值为12（因为`log block body`
    从第12个字节处开始）。随着往block中写入的redo日志越来也多，本属性值也跟着增长。如果log
    block body已经被全部写满，那么本属性的值被设置为512。
  * `LOG_BLOCK_FIRST_REC_GROUP`：一条redo日志也可以称之为一条redo日志记录（redo log record）
    一个mtr会生产多条redo日志记录，这些redo日志记录被称之为一个redo日志记录组（redo log record
    group）。LOG_BLOCK_FIRST_REC_GROUP就代表该block中第一个mtr生成的redo日志记录组的偏移量（其实也就是这个block里第一个mtr生成的第一条redo日志的偏移量）。如果该值的大小和
    LOG_BLOCK_HDR_DATA_LEN相同，则表示当前logblock不包含新的日志。
  * `LOG_BLOCK_CHECKPOINT_NO`：占用4字节，表示该log block最后被写入时的`checkpoint`。
* `log block trailer`中属性的意思如下：
  * `LOG_BLOCK_CHECKSUM`：表示block的校验值，用于正确性校验（其值和LOG_BLOCK_HDR_NO相同），我们暂时不关心它。

##### redo log file

###### 相关参数设置

* `innodb_log_group_home_dir` ：指定 redo log 文件组所在的路径，默认值为` ./` ，表示在数据库 的数据目录下。MySQL的默认数据目录（ `var/lib/mysql` ）下默认有两个名为 `ib_logfile0` 和` ib_logfile1` 的文件，`log buffer`中的日志默认情况下就是刷新到这两个磁盘文件中。此redo日志 文件位置还可以修改。 

* `innodb_log_files_in_group`：指明redo log file的个数，命名方式如：ib_logfile0，iblogfile1... iblogfilen。默认2个，最大100个。

  ```mysql
  # value 为 2
  #ib_logfile0
  #ib_logfile1
  show variables like 'innodb_log_files_in_group';
  ```

* `innodb_flush_log_at_trx_commit`：控制 redo log 刷新到磁盘的策略，默认为1。 

* `innodb_log_file_size`：单个 redo log 文件设置大小，默认值为 48M 。最大值为512G，注意最大值 指的是整个 redo log 系列文件之和，即（innodb_log_files_in_group * innodb_log_file_size ）不能大 于最大值512G。

  ```mysql
   # value 为 50331648 
   show variables like 'innodb_log_file_size';
  ```

  根据业务修改其大小，以便容纳较大的事务。编辑my.cnf文件并重启数据库生效，如下所示

```
[root@localhost ~]# vim /etc/my.cnf
innodb_log_file_size=200M
```

> > 在数据库实例更新比较频繁的情况下，可以适当加大 redo log 组数和大小。但也不推荐 redo log 设置过大，在MySQL崩溃时会重新执行REDO日志中的记录。

###### 日志文件组

  从上边的描述中可以看到，磁盘上的`redo`日志文件不只一个，而是以一个`日志文件组`的形式出现的。这些文件
以`ib_1ogfile[数字]`（数字可以是0、1、2.）的形式进行命名，每个的redo日志文件大小都是一样的。

  在将redo日志写入日志文件组时，是从`ib_logfile0`开始写，如果`ib_logfile0`写满了，就接着`ib_logfile1`
写。同理，`ib_logfile1`写满了就去写`ib_logfile2`，依此类推。如果写到最后一个文件该咋办？那就重新转到`ib_logfile0`继续写，所以整个过程如下图所示：

![image-20220916163933987](D:/typora复制的图片/image-20220916163933987.png)

  总共的redo日志文件大小其实就是： `innodb_log_file_size × innodb_log_files_in_group` 。

  采用循环使用的方式向redo日志文件组里写数据的话，会导致后写入的redo日志覆盖掉前边写的redo日志？当然！所以InnoDB的设计者提出了checkpoint的概念。

###### checkpoint

  在整个日志文件组中还有两个重要的属性，分别是 write pos、checkpoint

- `write pos`是当前记录的位置，一边写一边后移
- `checkpoint`是当前要擦除的位置，也是往后推移

  每次刷盘 redo log 记录到日志文件组中，write pos 位置就会后移更新。每次MySQL加载日志文件组恢复数据时，会清空加载过的 redo log 记录，并把checkpoint后移更新。write pos 和 checkpoint 之间的还空着的部分可以用来写入新的 redo log 记录。

![image-20220916164255729](D:/typora复制的图片/image-20220916164255729.png)

  如果 write pos 追上 checkpoint ，表示日志文件组满了，这时候不能再写入新的 redo log记录，MySQL 得 停下来，清空一些记录，把 checkpoint 推进一下。

![image-20220916164537582](D:/typora复制的图片/image-20220916164537582.png)

##### redo log 小结

  相信大家都知道redo log的作用和它的刷盘时机、存储形式：

  **InnoDB的更新操作采用的是 Write Ahead Log（预先日志持久化）策略，即先写日志，再写入磁盘。**

![image-20220916164818342](D:/typora复制的图片/image-20220916164818342.png)

#### Undo日志

  redo log是事务持久性的保证，undo log是事务原子性的保证。在事务中 `更新数据` 的 `前置操作` 其实是要 先写入一个` undo log` 。

##### 如何理解Undo日志

  事务需要保证`原子性`，也就是事务中的操作要么全部完成，要么什么也不做。但有时候事务执行到一半会出现一些情况，比如： 

* 情况一：事务执行过程中可能遇到各种错误，比如`服务器本身的错误`，` 操作系统错误`，甚至是突然`断电`导致的错误。 
* 情况二：程序员可以在事务执行过程中手动输入` ROLLBACK` 语句结束当前事务的执行。 

  以上情况出现，我们需要把数据改回原先的样子，这个过程称之为 `回滚` ，这样就可以造成一个假象：这 个事务看起来什么都没做，所以符合 `原子性` 要求。

  每当我们要对一条记录做改动时（这里的`改动`可以指`INSERT`、`DELETE`、`UPDATE`），都需要"留一手”一一把回
滚时所需的东西记下来。比如：

* 你`插入一条记录`时，至少要把这条记录的主键值记下来，之后回滚的时候只需要把这个主键值对应的`记录删掉`就好了。（对于每个INSERT，InnoDB存储引擎会完成一个DELETE）。
* 你`删除了一条记录`，至少要把这条记录中的内容都记下来，这样之后回滚时再把由这些内容组成的记录`插入`
  到表中就好了。（对于每个DELETE，InnoDB存储引擎会执行一个INSERT）。
* 你`修改了一条记录`，至少要把修改这条记录前的旧值都记录下来，这样之后回滚时再把这条记录`更新为旧值`就
  好了。（对于每个UPDATE，InnoDB存储引整会执行一个相反的UPDATE，将修改前的行放回去）。

  MySQL把这些为了回滚而记录的这些内容称之为`撤销日志`或者`回滚日志`（即undo log）。注意，由于查询操作
  （SELECT）并不会修改任何用户记录，所以在查询操作执行时，并`不需要记录`相应的undo日志。

  此外，undo log会产生redo log，也就是undo log的产生会伴随着redo log的产生，这是因为undo log也需要持久性的保护。

##### Undo日志的作用

* **作用1：回滚数据**

  用户对undo日志可能有误解：undo用于将数据库物理地恢复到执行语句或事务之前的样子。但事实并非如此undo是`逻辑日志`，因此只是将数据库逻辑地恢复到原来的样子。所有修改都被逻辑地取消了，但是数据结构和页本身在回滚之后可能大不相同。

  这是因为在多用户并发系统中，可能会有数十、数百甚至数千个并发事务。数据库的主要任务就是协调对数据记录的并发访问。比如，一个事务在修改当前一个页中某几条记录，同时还有别的事务在对同一个页中另几条记录进行修改。因此，不能将一个页回滚到事务开始的样子，因为这样会影响其他事务正在进行的工作。

* **作用2：MVCC**

  undo的另一个作用是MVCC，即在InnoDB存储引擎中MVCC的实现是通过undo来完成。当用户读取一行记录时，若该记录以及被其他事务占用，当前事务可以通过undo读取之前的行版本信息，以此实现非锁定读取。

##### undo的存储结构

###### 回滚段与undo页

  InnoDB对undo log的管理采用段的方式，也就是` 回滚段（rollback segment）` 。每个回滚段记录了 `1024` 个 `undo log segment` ，而在每个undo log segment段中进行 `undo页` 的申请。 

* 在` InnoDB1.1版本之前 `（不包括1.1版本），只有一个rollback segment，因此支持同时在线的事务 限制为 1024 。虽然对绝大多数的应用来说都已经够用。

* 从1.1版本开始InnoDB支持最大 `128个rollback segment` ，故其支持同时在线的事务限制提高到 了 `128*1024` 。

  ```mysql
  # value 为 128
  show variables like 'innodb_undo_logs';
  ```

  虽然InnoDB1.1版本支持了128个rollback segment，但是这些rollback segment都存储于共享表空间ibdata中。从
InnoDB1.2版本开始，可通过参数对rollback segment做进一步的设置。这些参数包括：

* `innodb_undo_directory`：设置rollback segment文件所在的路径。这意味着rollback segment可以存放在共享表空间以外的位置，即可以设置为独立表空间。该参数的默认值为“./”，表示当前InnoDB存储引擎的目录。
* `innodb_undo_logs`：设置rollback segment的个数，默认值为128。在InnoDB1.2版本中，该参数用来替换之前版本的参数innodb_rollback_segments。
* `innodb_undo_tablespaces`：设置构成rollback segment文件的数量，这样rollback segment可以较为平均地分布在多个文件中。设置该参数后，会在路径innodb_undo_directory看到undo为前缀的文件，该文件就代表
  rollback segment文件。

  undo log相关参数一般很少改动。

**undo页的重用**

  当我们开启一个事务需要写undo log的时候，就得先去undo log segment中去找到一个空闲的位置，当有空位的时
候，就去申请undo页，在这个申请到的undo页中进行undo log的写入。我们知道mysq默认一页的大小是16k。

  为每一个事务分配一个页，是非常浪费的（除非你的事务非常长），假设你的应用的TPS（每秒处理的事务数目）为1000，那么1s就需要1000个页，大概需要16M的存储，1分钟大概需要1G的存储。如果照这样下去除非
MySQL清理的非常勤快，否则随着时间的推移，磁盘空间会增长的非常快，而且很多空间都是浪费的。

  于是undo页就被设计的可以重用了，当事务提交时，并不会立刻删除undo页。因为重用，所以这个undo页可能
混杂着其他事务的undo log。undo log在commit后，会被放到一个`链表`中，然后判断undo页的使用空间是否小于
3/4，如果小于3/4的话，则表示当前的undo页可以被重用，那么它就不会被回收，其他事务的undo log可以记录在当前undo页的后面。由于undo log是离散的，所以清理对应的磁盘空间时，效率不高。

######  回滚段与事务

  1、每个事务只会使用一个回滚段，一个回滚段在同一时刻可能会服务于多个事务。

  2、当一个事务开始的时候，会制定一个回滚段，在事务进行的过程中，当数据被修改时，原始的数据会被复制到回滚段。

  3、在回滚段中，事务会不断填充盘区，直到事务结束或所有的空间被用完。如果当前的盘区不够用，事务会在段中请求扩展下一个盘区，如果所有已分配的盘区都被用完，事务会覆盖最初的盘区或者在回滚段允许的情况下扩展新的盘区来使用

  4、回滚段存在于undo表空间中，在数据库中可以存在多个undo表空间，但同一时刻只能使用一个undo表空间。

```mysql
show variables like 'innodb_undo_tablespaces';
# undo log的数量，最少为2. undo log的truncate操作有purge协调线程发起。在truncate某个undo log表空间的过程中，保证有一个可用的undo log可用。
```

  5、当事务提交时，InnoDB存储引擎会做以下两件事情：

* 将undo log放入列表中，以供之后的purge操作
* 判断undo log所在的页是否可以重用，若可以分配给下个事务使用

###### 回滚段中的数据分类

  1、`未提交的回滚数据(uncommitted undo information)`：该数据所关联的事务并未提交，用于实现读一致性，所以该数据不能被其他事务的数据覆盖。

  2、`已经提交但未过期的回滚数据(committed undo information)`：该数据关联的事务已经提交，但是仍受到undo retention参数的保持时间的影响。

  3、`事务已经提交并过期的数据(expired undo information)`：事务已经提交，而且数据保存时间已经超过 undo retention参数指定的时间，属于已经过期的数据。当回滚段满了之后，就优先覆盖“事务已经提交并过期的数据"。

  事务提交后不能马上删除undo log及undo log所在的页。这是因为可能还有其他事务需要通过undo log来得到行记录之前的版本。故事务提交时将undo log放入一个链表中，是否可以最终删除undo log以undo log所在页由purge线程来判断。

##### undo的类型

  在InnoDB存储引擎中，undo log分为：

- insert undo log

  insert undo log是指insert操作中产生的undo log。因为insert操作的记录，只对事务本身可见，对其他事务不可见（这是事务隔离性的要求），故该undo log可以在事务提交后直接删除。不需要进行purge操作。

- update undo log

  update undo log记录的是对delete和update操作产生的undo log。该undo log可能需要提供MVCC机制，因此不能在事务提交时就进行删除。提交时放入undo log链表，等待purge线程进行最后的删除。

##### undo log的生命周期

###### 简要生成过程

  以下是undo+redo事务的简化过程

  假设有两个数值，分别为A=1和B=2，然后将A修改为3，B修改为4

```
1. start transaction；
2. 记录A=1到undo log；
3. update A= 3；
4. 记录A=3到redo log；
5. 记录B=2到undo log；
6. update B= 4:
7. 记录B=4到redo log
8. 将redo log刷新到磁盘
9. commit
```

* 在1-8步骤的任意一步系统岩机，事务未提交，该事务就不会对磁盘上的数据做任何影响。
* 如果在8-9之间宕机，恢复之后可以选择回滚，也可以选择继续完成事务提交，因为此时redo log已经持久化。
* 若在9之后系统岩机，内存映射中变更的数据还来不及刷回磁盘，那么系统恢复之后，可以根据redo log把数据刷回磁盘。

**只有Buffer Pool的流程：**

![image-20220917133032878](D:/typora复制的图片/image-20220917133032878.png)

**有了Redo Log和Undo Log之后：**

![image-20220917133105700](D:/typora复制的图片/image-20220917133105700.png)

  在更新Buffer Pool中的数据之前，我们需要先将该数据事务开始之前的状态写入Undo Log中。假设更新到一半出错了，我们就可以通过Undo Log来回滚到事务开始前。

###### 详细生成过程

  对于InnoDB引整来说，每个行记录除了记录本身的数据之外，还有几个隐藏的列：

* `DB_ROW_ID`：如果没有为表显式的定义主键，并且表中也没有定义唯一索引，那么InnoDB会自动为表添加一
  个row_id的隐藏列作为主键。
* `DB-TRX-ID`：每个事务都会分配一个事务ID，当对某条记录发生变更时，就会将这个事务的事务ID写入trx_id
  中。
* `DB_ROLL_PTR`：回滚指针，本质上就是指向undo log的指针。

![image-20220917133549255](D:/typora复制的图片/image-20220917133549255.png)

**当我们执行INSERT时：**

```mysql
begin;
INSERT INTO user (name) VALUES ("tom");
```

  插入的数据都会生成一条insert undo log，并且数据的回滚指针会指向它。undo log会记录undo log的序号、插入主键的列和值...，那么在进行rollback的时候，通过主键直接把对应的数据删除即可。

![image-20220917133908193](D:/typora复制的图片/image-20220917133908193.png)

**当我们执行UPDATE时：**

  对于更新的操作会产生update undo log，并且会分更新主键和不更新主键的，假设现在执行：

```mysql
UPDATE user SET name="Sun" WHERE id=1;
```

![image-20220917134055305](D:/typora复制的图片/image-20220917134055305.png)

  这时会把旧的记录写入新的undo log，让回滚指针指向新的undo log，它的undo no是1，并且新的undo log会指向旧的undo log（undo no=0）。

  假设现在执行：

```mysql
UPDATE user SET id=2 WHERE id=1;
```

![image-20220917134416130](D:/typora复制的图片/image-20220917134416130.png)

  对于更新主键的操作，会先把原来的数据deletemark标识打开，这时并没有真正的删除数据，真正的删除会交给清理线程去判断，然后在后面插入一条新的数据，新的数据也会产生undo log，并且undo log的序号会递增。

  可以发现每次对数据的变更都会产生一个undo log，当一条记录被变更多次时，那么就会产生多条undo log，undo log记录的是变更前的日志，并且每个undo log的序号是递增的，那么当要回滚的时候，按照序号`依次向前推`，就可以找到我们的原始数据了。

###### undo log是如何回滚的

  以上面的例子来说，假设执行rollback，那么对应的流程应该是这样： 

  1、通过undo no=3的日志把id=2的数据删除 

  2、通过undo no=2的日志把id=1的数据的deletemark还原成0 

  3、通过undo no=1的日志把id=1的数据的name还原成Tom 

  4、通过undo no=0的日志把id=1的数据删除

###### undo log的删除

* 针对于insert undo log 

  因为insert操作的记录，只对事务本身可见，对其他事务不可见。故该undo log可以在事务提交后直接删 除，不需要进行purge操作。 

* 针对于update undo log 

  该undo log可能需要提供MVCC机制，因此不能在事务提交时就进行删除。提交时放入undo log链表，等 待purge线程进行最后的删除。

> > 补充：
> >
> > purge线程两个主要作用是：`清理undo页`和`清理page里面带有Delete_Bit标识的数据行`。在InnoDB中，事务中的Delete操作实际上并不是真正的删除掉数据行，而是一种Delete Mark操作，在记录上标识Delete_Bit，而不删除记录。是一种“假删除”，只是做了个标记，真正的删除工作需要后台purge线程去完成。

##### 小结

![image-20220917135336613](D:/typora复制的图片/image-20220917135336613.png)

  undo log是逻辑日志，对事务回滚时，只是将数据库逻辑地恢复到原来的样子。

  redo log是物理日志，记录的是数据页的物理变化，undo log不是redo log的逆过程。



### 锁

#### 概述

  `锁`是计算机协调多个进程或线程`并发访问某一资源`的机制。在程序开发中会存在多线程同步的问题，当多个线程
并发访问某个数据的时候，尤其是针对一些敏感的数据（比如订单、金额等），我们就需要保证这个数据在任何时刻`最多只有一个线程`在访问，保证数据的`完整性`和`一致性`。在开发过程中加锁是为了保证数据的一致性，这个
思想在数据库领域中同样很重要

  在数据库中，除传统的计算资源（如CPU、RAM、I/O等）的争用以外，数据也是一种供许多用户共享的 资源。为保证数据的一致性，需要对 `并发操作进行控制` ，因此产生了` 锁` 。同时 `锁机制` 也为实现MySQL 的各个隔离级别提供了保证。 `锁冲突` 也是影响数据库 `并发访问性能` 的一个重要因素。所以锁对数据库而 言显得尤其重要，也更加复杂。

#### MySQL并发事务访问相同记录

  并发事务访问相同记录的情况大致可以划分为3种：

##### 读-读情况

  `读-读` 情况，即并发事务相继`读取相同的记录`。读取操作本身不会对记录有任何影响，并不会引起什么 问题，所以允许这种情况的发生。

##### 写-写情况

  写-写 情况，即并发事务相继对相同的记录做出改动。 

  在这种情况下会发生` 脏写` 的问题，任何一种隔离级别都不允许这种问题的发生。所以在多个未提交事务 相继对一条记录做改动时，需要让它们 排队执行 ，这个排队的过程其实是通过 锁 来实现的。这个所谓 的锁其实是一个 `内存中的结构` ，在事务执行前本来是没有锁的，也就是说一开始是没有 锁结构 和记录进 行关联的，如图所示：

![image-20220917142613387](D:/typora复制的图片/image-20220917142613387.png)

  当一个事务想对这条记录做改动时，首先会看看内存中有没有与这条记录关联的 锁结构 ，当没有的时候 就会在内存中生成一个 锁结构 与之关联。比如，事务 T1 要对这条记录做改动，就需要生成一个 锁结构 与之关联

![image-20220917142713894](D:/typora复制的图片/image-20220917142713894.png)

  在`锁结构`里有很多信息，为了简化理解，只把两个比较重要的属性拿了出来：

- `trx信息`：代表这个锁结构是哪个事务生成的。
- `is_waiting`：代表当前事务是否在等待。

  当事务`T1`改动了这条记录后，就生成了一个`锁结构`与该记录关联，因为之前没有别的事务为这条记录加锁，所以`is_waiting`属性就是`false`，我们把这个场景就称值为`获取锁成功`，或者`加锁成功`，然后就可以继续执行操作了。

  在事务`T1`提交之前，另一个事务`T2`也想对该记录做改动，那么先看看有没有`锁结构`与这条记录关联，发现有一个`锁结构`与之关联后，然后也生成了一个锁结构与这条记录关联，不过锁结构的`is_waiting`属性值为`true`，表示当前事务需要等待，我们把这个场景就称之为`获取锁失败`，或者`加锁失败`，图示：

![image-20220917143051126](D:/typora复制的图片/image-20220917143051126.png)

  在事务T1提交之后，就会把该事务生成的`锁结构释放`掉，然后看看还有没有别的事务在等待获取锁，发现了事务T2还在等待获取锁，所以把事务T2对应的锁结构的`is_waiting`属性设置为`false`，然后把该事务对应的线程唤醒，让它继续执行，此时事务T2就算获取到锁了。效果就是这样。

![image-20220917143234507](D:/typora复制的图片/image-20220917143234507.png)

  小结几种说法： 

* 不加锁 

  意思就是不需要在内存中生成对应的 锁结构 ，可以直接执行操作。 

* 获取锁成功，或者加锁成功 

  意思就是在内存中生成了对应的 锁结构 ，而且锁结构的 is_waiting 属性为 false ，也就是事务 可以继续执行操作。 

* 获取锁失败，或者加锁失败，或者没有获取到锁

  意思就是在内存中生成了对应的 锁结构 ，不过锁结构的 is_waiting 属性为 true ，也就是事务 需要等待，不可以继续执行操作。

##### 读-写或写-读情况

 ` 读-写` 或` 写-读` ，即一个事务进行读取操作，另一个进行改动操作。这种情况下可能发生 `脏读` 、 `不可重复读` 、 `幻读` 的问题。 

  各个数据库厂商对 `SQL标准` 的支持都可能不一样。比如MySQL在 `REPEATABLE READ` 隔离级别上就已经解决了`幻读`问题。

##### 并发问题的解决方案

  怎么解决 脏读 、 不可重复读 、 幻读 这些问题呢？其实有两种可选的解决方案：

* 方案一：读操作利用多版本并发控制（ MVCC ），写操作进行 `加锁` 。

  所谓的MVCC，就是生成一个`ReadView`，通过ReadView找到符合条件的记录版本（历史版本由undo日志构建）。查询语句只能读到在生成ReadView之前`已提交事务所做的更改`，在生成ReadView之前未提交的事务或者之后才开启的事务所做的更改是看不到的。而`写操作`肯定针对的是最新版本的记录，读记录的历史版本和改动记录的最新版本本身并不冲突，也就是采用MVCC时，`读-写`操作并不冲突。

> > 普通的SELECT语句在READ COMMITTED和REPEATABLE READ隔离级别下会使用到MVCC读取记录。 
> >
> > * 在 READ COMMITTED 隔离级别下，一个事务在执行过程中每次执行SELECT操作时都会生成一 个ReadView，ReadView的存在本身就保证了 事务不可以读取到未提交的事务所做的更改 ，也就 是避免了脏读现象； 
> > * 在 REPEATABLE READ 隔离级别下，一个事务在执行过程中只有 第一次执行SELECT操作 才会 生成一个ReadView，之后的SELECT操作都 复用 这个ReadView，这样也就避免了不可重复读 和幻读的问题。

* 方案二：读、写操作都采用 `加锁` 的方式。

  如果我们的一些业务场景不允许读取记录的旧版本，而是每次都必须去`读取记录的最新版本`。比如，在银行存款
的事务中，你需要先把账户的余额读出来，然后将其加上本次存款的数额，最后再写到数据库中。在将账户余额读取出来后，就不想让别的事务再访问该余额，直到本次存款事务执行完成，其他事务才可以访问账户的余额。
这样在读取记录的时候就需要对其进行`加锁`操作，这样也就意味着读操作和写操作也像写-写操作那样排队执行。

  脏读的产生是因为当前事务读取了另一个未提交事务写的一条记录，如果另一个事务在写记录的时候就给这条记录加锁，那么当前事务就无法继续读取该记录了，所以也就不会有脏读问题的产生了。

  不可重复读的产生是因为当前事务先读取一条记录，另外一个事务对该记录做了改动之后并提交之后，当前事务再次读取时会获得不同的值，如果在当前事务读取记录时就给该记录加锁，那么另一个事务就无法法修改该记录自然也不会发生不可重复读了。

  幻读问题的产生是因为当前事务读取了一个范围的记录，然后另外的事务向该范围内插入了新记录，当前事务再
次读取该范围的记录时发现了新插入的新记录。采用加锁的方式解决幻读问题就有一些麻烦，因为当前事务在第
一次读取记录时幻影记录并不存在，所以读取的时候加锁就有点尴尬（因为你并不知道给谁加锁）。

* 小结对比发现：

  * 采用 MVCC 方式的话， 读-写 操作彼此并不冲突， 性能更高 。
  * 采用 加锁 方式的话， 读-写 操作彼此需要 排队执行 ，影响性能。

  一般情况下我们当然愿意采用 MVCC 来解决 读-写 操作并发执行的问题，但是业务在某些特殊情况 下，要求必须采用 加锁 的方式执行。下面就讲解下MySQL中不同类别的锁。

#### 锁的不同角度分类

  锁的分类图，如下：

![image-20220711203519162](D:/typora复制的图片/image-20220711203519162.png)

##### 从数据操作的类型划分：读锁、写锁

  对于数据库中并发事务的`读-读`情况并不会引起什么问题。对于`写-写`、`读-写`或`写-读`这些情况可能会引起一些
问题，需要使用`MVCC`或者`加锁`的方式来解决它们。在使用加锁的方式解决问题时，由于既要允许读-读情况不受影响，又要使写-写、读-写或写-读情况中的操作相互阻塞，所以MySQL实现一个由两种类型的锁组成的锁系统来解决。这两种类型的锁通常被称为**共享锁（SharedLock，SLock）**和**排他锁（ExclusiveLock，XLock）**
也叫**读锁（readlock）**和**写锁（writelock）**。

* `读锁` ：也称为 `共享锁` 、英文用 S 表示。针对同一份数据，多个事务的读操作可以同时进行而不会 互相影响，相互不阻塞的。
* `写锁` ：也称为` 排他锁` 、英文用 X 表示。当前写操作没有完成前，它会阻断其他写锁和读锁。这样 就能确保在给定的时间里，只有一个事务能执行写入，并防止其他用户读取正在写入的同一资源。

  **需要注意的是对于 InnoDB 引擎来说，读锁和写锁可以加在表上，也可以加在行上。**

**举例（行级读写锁）：**

  如果一个事务T1已经获得了某个行r的读锁，那么此时另外的一个事务T2是可以去获得这个行r的读锁的，因为读取操作并没有改变行r的数据；但是，如果某个事务T3想获得行r的写锁，则它必须等待事务T1、T2释放掉行r上的读锁才行。

  总结：这里的兼容是指对同一张表或记录的锁的兼容性情况。

|          | X 锁   | S 锁     |
| -------- | ------ | -------- |
| **X 锁** | 不兼容 | 不兼容   |
| **S 锁** | 不兼容 | **兼容** |

###### 锁定读

  在采用`加锁`方式解决`脏读`、`不可重复读`、`幻读`这些问题时，读取一条记录时需要获取该记录的`S锁`，其实是不
严谨的，有时候需要在读取记录时就获取记录的`X锁`，来禁止别的事务读写该记录，为此MySQL提出了两种比较特殊的SELECT语句格式：

* 对读取的记录加S锁：

  ```mysql
  SELECT ... LOCK IN SHARE MODE;
  #或
  SELECT ... FOR SHARE;#（8.0新增语法）
  ```

  在普通的SELECT语句后边加`LOCK IN SHARE MODE`，如果当前事务执行了该语句，那么它会为读取到的记录
  加`S锁`，这样允许别的事务继续获取这些记录的`S锁`（比方说别的事务也使用`SELECT ... LOCK IN SHARE
  MODE`语句来读取这些记录），但是不能获取这些记录的`X锁`（比如使用`SELECT ... FOR UPDATE`语句来读取这些记录，或者直接修改这些记录）。如果别的事务想要获取这些记录的`X锁`，那么它们会阻塞，直到当前事务提交之后将这些记录上的`S锁`释放掉。

* 对读取的记录加`X锁`：

  ```mysql
  SELECT ... FOR UPDATE
  ```

  在普通的SELECT语句后边加`FOR UPDATE`，如果当前事务执行了该语句，那么它会为读取到的记录加`X锁`，这样既不允许别的事务获取这些记录的`S锁`（比方说别的事务使用``SELECT ... LOCK IN SHARE
  MODE`语
  来读取这些记录），也不允许获取这些记录的X锁（比如使用`SELECT ... FOR UPDATE`语句来读取这些记录，或者直接修改这些记录）。如果别的事务想要获取这些记录的`S锁`或者`X锁`，那么它们会阻塞，直到当前事务提交之后将这些记录上的`X锁`释放掉。

  **MySQL8.0新特性：**

  在5.7及前的版本，SELECT ... FOR UPDATE，如果获取不到锁，会一直等待，直到`
innodb_lock_wait_timeout`超时。在8.0版本中，SELECT ... FOR UPDATE，SELECT ... FOR SHARE 添加
`NOWAIT`、`SKIP LOCKED`语法，跳过锁等待，或者跳过锁定。

* 通过添加NOWAIT、SKIP LOCKED语法，能够立即返回。如果查询的行已经加锁

  * 那么NOWAIT会立即报错返回
  * 而SKIP LOCKED也会立即返回只是返回的结果中不包含被锁定的行

  ```mysql
  # Session1
  begin;
  select * from t1 where c1 = 2 for update;
  ```

  ```mysql
  # Error
  select * from t1 where c1 = 2 for update nowait;
  # Empty set
  select * from t1 where c1 = 2 for update skip locked;
  ```

###### 写操作

  平常所用到的`写操作`无非是`DELETE`、`UPDATE`、`INSERT`这三种：

* `DELETE
  `：

  对一条记录做DELETE操作的过程其实是先在B+树中定位到这条记录的位置，然后获取这条记录的X锁，再执行delete mark操作。我们也可以把这个定位待删除记录在B+树中位置的过程看成是一个获取X锁的锁定读。

* `UPDATE`：在对一条记录做UPDATE操作时分为三种情况：

  * 情况1：未修改该记录的键值，并且被更新的列占用的存储空间在修改前后未发生变化。

    则先在B+树中定位到这条记录的位置，然后再获取一下记录的X锁，最后在原记录的位置进行修改操作。我们也可以把这个定位待修改记录在B+树中位置的过程看成是一个获取X锁的锁定读。

  * 情况2：未修改该记录的键值，并且至少有一个被更新的列占用的存储空间在修改前后发生变化。

    则先在B+树中定位到这条记录的位置，然后获取一下记录的X锁，将该记录彻底删除掉（就是把记录彻底移入垃圾链表），最后再插入一条新记录。这个定位待修改记录在B+树中位置的过程看成是一个获取X锁的锁定读，新插入的记录由INSERT操作提供的`隐式锁`进行保护。

  * 情况3：修改了该记录的键值，则相当于在原记录上做`DELETE`操作之后再来一次`INSERT`操作，加锁操作
    就需要按照DELETE和INSERT的规则进行了。

* `INSERT`：
  一般情况下，新插入一条记录的操作并不加锁，通过一种称之为`隐式锁`的结构来保护这条新插入的记录在本事务提交前不被别的事务访问。

##### 从数据操作的粒度划分：表级锁、页级锁、行锁

  为了尽可能提高数据库的并发度，每次锁定的数据范围越小越好，理论上每次只锁定当前操作的数据的方案会得到最大的并发度，但是管理锁是很`耗资源`的事情（涉及获取、检查、释放锁等动作）。因此数据库系统需要在`高并发响应`和`系统性能`两方面进行平衡，这样就产生了“`锁粒度（Lock granularity）`”的概念。

  对一条记录加锁影响的也只是这条记录而已，我们就说这个锁的粒度比较细；其实一个事务也可以在`表级别`进行加锁，自然就被称之为`表级锁`或者`表锁`，对一个表加锁影响整个表中的记录，我们就说这个锁的粒度比较粗。锁的粒度主要分为表级锁、页级锁和行锁。

###### 表锁（Table Lock）

  该锁会锁定整张表，它是MySQL中最基本的锁策略，并不依赖于存储引擎（不管你是MySQL的什么存储引擎
对于表锁的策略都是一样的），并且表锁是开销最小的策略（因为粒度比较大）。由于表级锁一次会将整个表锁
定，所以可以很好的避免死锁问题。当然，锁的粒度大所带来最大的负面影响就是出现锁资源争用的概率也会最
高，导致并发率大打折扣。

**① 表级别的S锁、X锁**

  在对某个表执行SELECT、INSERT、DELETE、UPDATE语句时，InnoDB存储引擎是不会为这个表添加表级别的 `S锁` 或者 `X锁` 的。在对某个表执行一些诸如 `ALTER TABLE` 、 `DROP TABLE` 这类的 DDL 语句时，其他事务对这个表并发执行诸如SELECT、INSERT、DELETE、UPDATE的语句会发生阻塞。同理，某个事务中对某个表执行SELECT、INSERT、DELETE、UPDATE语句时，在其他会话中对这个表执行 DDL 语句也会 发生阻塞。这个过程其实是通过在 `server层` 使用一种称之为 `元数据锁` （英文名： `Metadata Locks` ， 简称 `MDL` ）结构来实现的。

  一般情况下，不会使用InnoDB存储引擎提供的表级别的 `S锁` 和` X锁` 。只会在一些特殊情况下，比方说 崩 溃恢复 过程中用到。比如，在系统变量 `autocommit=0，innodb_table_locks = 1` 时， `手动` 获取 InnoDB存储引擎提供的表t 的 `S锁` 或者` X锁` 可以这么写：

* `LOCK TABLES t READ` ：InnoDB存储引擎会对表 t 加表级别的 S锁 。 
* `LOCK TABLES t WRITE` ：InnoDB存储引擎会对表 t 加表级别的 X锁 。

  不过尽量避免在使用InnoDB存储引擎的表上使用` LOCK TABLES` 这样的手动锁表语句，它们并不会提供 什么额外的保护，只是会降低并发能力而已。InnoDB的厉害之处还是实现了更细粒度的 `行锁` ，关于 InnoDB表级别的 S锁 和 X锁 大家了解一下就可以了。

**举例：**

  下面我们讲解MyISAM引擎下的表锁。

  步骤1：创建表并添加数据

```mysql
CREATE TABLE mylock(
  id INT NOT NULL PRIMARY KEY auto_increment,
  NAME VARCHAR(20)
)ENGINE myisam; # InnoDB也可以使用表级锁，但是不建议

# 插入一条数据
INSERT INTO mylock(NAME) VALUES('a');

# 查询表中所有数据
SELECT * FROM mylock;
```

  步骤二：查看表上加过的锁

```mysql
SHOW OPEN TABLES; # 主要关注In_use字段的值
或者
SHOW OPEN TABLES where In_use > 0;
```

  如果` where In_use > 0;`返回空，表示该数据库没有被加锁的表。

  步骤3：手动增加表锁命令

```mysql
LOCK TABLES t READ; # 存储引擎会对表t加表级别的共享锁。共享锁也叫读锁或S锁（Share的缩写）
LOCK TABLES t WRITE; # 存储引擎会对表t加表级别的排他锁。排他锁也叫独占锁、写锁或X锁（exclusive的缩写）
```

  如：

```mysql
lock tables mylock read;
```

  步骤4：释放表锁

```mysql
UNLOCK TABLES; # 使用此命令解锁当前加锁的表
```

  如：

```mysql
unlock tables;
```

**演示验证**

**读锁**

```mysql
# Session1
begin;
lock tables mylock read;

# 查询出结果
select * from mylock;

# 报错（包括insert、update、delete）
update mylock set name = 'a1' where id = 1;

# 查询其他表，报错
select * from test;
```

```mysql
# Session2
# 可以查询
select * from mylock;

# 阻塞
update mylock set name = 'a1' where id = 1;
```

  得等待session1把表的锁定释放，session2才可以更新数据。

**写锁**

```mysql
# Session1
UNLOCK TABLES;
begin;
lock tables mylock write;

# 查询出结果
select * from mylock;

# 更新成功
update mylock set name = 'a1' where id = 1;

# 查询其他表，报错
select * from test;
```

```mysql
# Session2
# 阻塞
select * from mylock;
# Ctrl + c 退出等待

# 阻塞
update mylock set name = 'a1' where id = 1;
```

**总结：**

  MyISAM在执行查询语句（SELECT）前，会给涉及的所有表加读锁，在执行增删改操作前，会给涉及的表加写锁。InnoDB存储引擎是不会为这个表添加表级别的读锁和写锁的。

  MySQL的表级锁有两种模式：（以MyISAM表进行操作的演示）

- 表共享读锁（Table Read Lock）
- 表独占写锁（Table Write Lock）

| 锁类型 | 自己可读 | 自己可写 | 自己可操作其他表 | 他人可读 | 他人可写 |
| ------ | -------- | -------- | ---------------- | -------- | -------- |
| 读锁   | 是       | 否       | 否               | 是       | 否，等待 |
| 写锁   | 是       | 是       | 否               | 否，等待 | 否，等待 |

**② 意向锁 （intention lock）**

  InnoDB 支持 `多粒度锁（multiple granularity locking）` ，它允许 `行级锁` 与 `表级锁` 共存，而**意向锁**就是其中的一种表锁 。

  1、意向锁的存在是为了协调行锁和表锁的关系，支持多粒度（表锁和行锁）的锁并存。

  2、意向锁是一种`不与行级锁冲突表级锁`，这一点非常重要。

  3、表明“某个事务正在某些行持有了锁或该事务准备去持有锁”

  意向锁分为两种：

- **意向共享锁**（intention shared lock, IS）：事务有意向对表中的某些行加**共享锁**（S锁）

  ```mysql
  -- 事务要获取某些行的 S 锁，必须先获得表的 IS 锁。
  SELECT column FROM table ... LOCK IN SHARE MODE;
  ```

- **意向排他锁**（intention exclusive lock, IX）：事务有意向对表中的某些行加**排他锁**（X锁）

  ```mysql
  -- 事务要获取某些行的 X 锁，必须先获得表的 IX 锁。
  SELECT column FROM table ... FOR UPDATE;
  ```

  即：意向锁是由存储引擎 `自己维护的` ，用户无法手动操作意向锁，在为数据行加共享 / 排他锁之前， InooDB 会先获取该数据行 `所在数据表的对应意向锁` 。

**1. 意向锁要解决的问题**

  现在有两个事务，分别是T1和T2，其中T2试图在该表级别上应用共享或排它锁，如果没有意向锁存在，那么T2就需要去检查各个页或行是否存在锁；如果存在意向锁，那么此时就会受到由T1控制的`表级别意向锁的阻塞`。T2在锁定该表前不必检查各个页或行锁，而只需检查表上的意向锁。简单来说就是给更大一级别的空间示意里面是否已经上过锁。

  在数据表的场景中，**如果我们给某一行数据加上了排它锁，数据库会自动给更大一级的空间，比如数据页或数据表加上意向锁，告诉其他人这个数据页或数据表已经有人上过排它锁了**，这样当其他人想要获取数据表排它锁的
时候，只需要了解是否有人已经获取了这个数据表的意向排他锁即可。

* 如果事务想要获得数据表中某些记录的共享锁，就需要在数据表上`添加意向共享锁`。
* 如果事务想要获得数据表中某些记录的排他锁，就需要在数据表上`添加意向排他锁`。

  这时，意向锁会告诉其他事务已经有人锁定了表中的某些记录。

**举例：**

  创建表teacher,插入6条数据，事务的隔离级别默认为`Repeatable-Read`，如下所示。

```mysql
CREATE TABLE `teacher` (
	  `id` int NOT NULL,
    `name` varchar(255) NOT NULL,
    PRIMARY KEY (`id`)
)ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

INSERT INTO `teacher` VALUES
('1', 'zhangsan'),
('2', 'lisi'),
('3', 'wangwu'),
('4', 'zhaoliu'),
('5', 'songhongkang'),
('6', 'leifengyang');
```

  查看当前隔离级别：

```mysql
# 结果为 REPEATABLE-READ
SELECT @@transaction_isolation;
```

```mysql
# Session1
begin;
# 给表id为6的这一行加上了行级锁（X)，会自动的给表加上表级锁（IX)，表级锁被称为意向锁
select * from teacher where id = 6 for update;
```

```mysql
# Session2
# 阻塞
lock table teacher read;
```

  因为共享锁与排他锁互斥，所以事务B在试图对teacher表加共享锁的时候，必须保证两个条件。

  （1）当前没有其他事务持有teacher表的排他锁

  （2）当前没有其他事务持有teacher表中任意一行的排他锁。

  为了检测是否满足第二个条件，事务B必须在确保teacher表不存在任何排他锁的前提下，去检测表中的每一行是否存在排他锁。很明显这是一个效率很差的做法，但是有了意向锁之后，情况就不一样了。

  意向锁是怎么解决这个问题的呢？首先，我们需要知道意向锁之间的兼容互斤性，如下所示。

|                      | 意向共享锁（IS） | 意向排他锁（IX） |
| -------------------- | ---------------- | ---------------- |
| **意向共享锁（IS）** | 兼容             | 兼容             |
| **意向排他锁（IX）** | 兼容             | 兼容             |

  即意向锁之间是互相兼容的，虽然意向锁和自家兄弟互相兼容，但是它会与普通的排他/共享锁互斥。

|                 | 意向共享锁 | 意向排他锁 |
| --------------- | ---------- | ---------- |
| **共享锁（S)**  | 兼容       | 互斥       |
| **排他锁（X）** | 互斥       | 互斥       |

  注意这里的排他/共享锁指的都是表锁，意向锁不会与行级的共享/排他锁互斤。回到刚才teacher表的例子
事务A获取了某一行的排他锁，并未提交

```mysql
BEGIN;

SELECT * FROM teacher WHERE id = 6 FOR UPDATE;
```

  时teacher表存在两把锁：teacher表上的意向排他锁与id未6的数据行上的排他锁。事务B想要获取teacher表的共享锁。

```mysql
BEGIN;

LOCK TABLES teacher READ;
```

  此时事务B检测事务A持有teacher表的意向排他锁，就可以得知事务A必须持有该表中某些数据行的排他锁，那么事务B对teacher表的加锁请求就会被排斥（阻塞），而无需去检测表中的每一行数据是否存在排他锁。

**意向锁的并发性**

  意向锁不会与行级的共享 / 排他锁互斥！正因为如此，意向锁并不会影响到多个事务对不同数据行加排他锁时的并发性。（不然我们直接用普通的表锁就行了）。

  我们扩展一下上面 teacher表的例子来概括一下意向锁的作用（一条数据从被锁定到被释放的过程中，可 能存在多种不同锁，但是这里我们只着重表现意向锁）。

  事务A先获得了某一行的排他锁，并未提交：

```
BEGIN;

SELECT * FROM teacher WHERE id = 6 FOR UPDATE;
```

  事务A获取了teacher表上的意向排他锁。事务A获取了id为6的数据行上的排他锁。之后事务B想要获取teacher表上的共享锁。

```mysql
BEGIN;

LOCK TABLES teacher READ;
```

  事务B检测到事务A持有teacher表的意向排他锁。事务B对teacher表的加锁请求被阻塞（排斥）。最后事务C也想获取teacher表中某一行的排他锁。

```mysql
BEGIN;

SELECT * FROM teacher WHERE id = 5 FOR UPDATE;
```

  事务C申请teacher表的意向排他锁。事务C检测到事务A持有teacher表的意向排他锁。因为意向锁之间并不互斥，所以事务C获取到了teacher表的意向排他锁。因为id为5的数据行上不存在任何排他锁，最终事务C成功获取到了该数据行上的排他锁。

**从上面的案例可以得到如下结论：**

* InnoDB 支持 `多粒度锁` ，特定场景下，行级锁可以与表级锁共存。

* 意向锁之间互不排斥，但除了 IS 与 S 兼容外， `意向锁会与 共享锁 / 排他锁 互斥` 。

* IX，IS是表级锁，不会和行级的X，S锁发生冲突。只会和表级的X，S发生冲突。

* 意向锁在保证并发性的前提下，实现了 `行锁和表锁共存` 且 `满足事务隔离性` 的要求。

**③ 自增锁（AUTO-INC锁）**

在使用MySQL过程中，我们可以为表的某个列添加 `AUTO_INCREMENT` 属性。举例：

```mysql
CREATE TABLE `teacher` (
  `id` int NOT NULL AUTO_INCREMENT,
  `name` varchar(255) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

  由于这个表的id字段声明了AUTO_INCREMENT，意味着在书写插入语句时不需要为其赋值，SQL语句修改如下所示。

```mysql
INSERT INTO `teacher` (name) VALUES ('zhangsan'), ('lisi');
```

  上边的插入语句并没有为id列显式赋值，所以系统会自动为它赋上递增的值，结果如下所示。

```mysql
select * from teacher;
```

  现在我们看到的上面插入数据只是一种简单的插入模式，所有插入数据的方式总共分为三类，分别是 “ `Simple inserts` ”，“ `Bulk inserts` ”和“ `Mixed-mode inserts `”。

**1. “Simple inserts” （简单插入）**

  可以 `预先确定要插入的行数` （当语句被初始处理时）的语句。包括没有嵌套子查询的单行和多行`INSERT...VALUES()`和 `REPLACE` 语句。比如我们上面举的例子就属于该类插入，已经确定要插入的行 数。

**2. “Bulk inserts” （批量插入）**

  `事先不知道要插入的行数` （和所需自动递增值的数量）的语句。比如 `INSERT ... SELECT` ， `REPLACE ... SELECT` 和 `LOAD DATA` 语句，但不包括纯INSERT。 InnoDB在每处理一行，为AUTO_INCREMENT列

**3. “Mixed-mode inserts” （混合模式插入）**

  这些是“Simple inserts”语句但是指定部分新行的自动递增值。例如 `INSERT INTO teacher (id,name) VALUES (1,'a'), (NULL,'b'), (5,'c'), (NULL,'d');` 只是指定了部分id的值。另一种类型的“混合模式插入”是 `INSERT ... ON DUPLICATE KEY UPDATE` 。

  对于上面数据插入的案例，MySQL中采用了`自增锁`的方式来实现，**AUTO-INC锁是当向使用含有AUTO_INCREMENT列的表中插入数据时需要获取的一种特殊的表级锁**，在执行插入语句时就在表级别加一个AUTO-INC锁，然后为每条待插入记录的AUTO_INCREMENT修饰的列分配递增的值，在该语句执行结束后，再把AUTO-INC锁释放掉。**一个事务在持有AUTO-INC锁的过程中，其他事务的插入语句都要被阻塞**，可以保证一个语句中分配的递增值是连续的。也正因为此，其并发性显然并不高，**当我们向一个有AUTO_INCREMENT关键字的主键插入值的时候，每条语句都要对这个表锁进行竞争**，这样的并发潜力其实是很低下的，所以innodb通过`innodb_autoinc_lock_mode`
的不同取值来提供不同的锁定机制，来显著提高SQL语句的可伸缩性和性能。

  innodb_autoinc_lock_mode有三种取值，分别对应与不同锁定模式：

**（1）innodb_autoinc_lock_mode = 0(“传统”锁定模式)** 

  在此锁定模式下，所有类型的insert语句都会获得一个特殊的表级AUTO-INC锁，用于插入具有 AUTO_INCREMENT列的表。这种模式其实就如我们上面的例子，即每当执行insert的时候，都会得到一个 表级锁(AUTO-INC锁)，使得语句中生成的auto_increment为顺序，且在binlog中重放的时候，可以保证 master与slave中数据的auto_increment是相同的。因为是表级锁，当在同一时间多个事务中执行insert的 时候，对于AUTO-INC锁的争夺会`限制并发`能力。 

**（2）innodb_autoinc_lock_mode = 1(“连续”锁定模式)** 

  在 MySQL 8.0 之前，连续锁定模式是 默认 的。 在这个模式下，“bulk inserts”仍然使用AUTO-INC表级锁，并保持到语句结束。这适用于所有INSERT ... SELECT，REPLACE ... SELECT和LOAD DATA语句。同一时刻只有一个语句可以持有AUTO-INC锁。 对于“Simple inserts”（要插入的行数事先已知），则通过在 mutex（轻量锁） 的控制下获得所需数量的 自动递增值来避免表级AUTO-INC锁， 它只在分配过程的持续时间内保持，而不是直到语句完成。不使用 表级AUTO-INC锁，除非AUTO-INC锁由另一个事务保持。如果另一个事务保持AUTO-INC锁，则“Simple inserts”等待AUTO-INC锁，如同它是一个“bulk inserts”。 

**（3）innodb_autoinc_lock_mode = 2(“交错”锁定模式)** 

  从 MySQL 8.0 开始，交错锁模式是 默认 设置。 在此锁定模式下，自动递增值 保证 在所有并发执行的所有类型的insert语句中是 唯一 且 单调递增 的。但 是，由于多个语句可以同时生成数字（即，跨语句交叉编号），为任何给定语句插入的行生成的值可能 不是连续的。

**④ 元数据锁（MDL锁）**

  MySQL5.5引入了meta data lock，简称MDL锁，属于表锁范畴。MDL 的作用是，保证读写的正确性。比 如，如果一个查询正在遍历一个表中的数据，而执行期间另一个线程对这个 `表结构做变更` ，增加了一 列，那么查询线程拿到的结果跟表结构对不上，肯定是不行的。

  因此，**当对一个表做增删改查操作的时候，加 MDL读锁；当要对表做结构变更操作的时候，加 MDL 写锁**。

  读锁之间不互斥，因此你可以有多个线程同时对一张表增删查改。读写锁之间、写锁之间都是互斥的，用来保证变更表结构操作的安全性，解决了DML和DDL操作之间的一致性问题。`不需要显式使用`，在访问一个表的时候会被自动加上。

**举例：元数据锁的使用场景模拟**

**会话A：**从表中查询数据

```mysql
BEGIN;

SELECT COUNT(1) FROM teacher;
```

**会话B：**修改表结构，增加新列

```mysql
BEGIN;
alter table teacher add age int not null;
```

**会话C：**查看当前MySQL的进程

```mysql
show processlist;
```

  通过会话C可以看出会话B被阻塞，这是由于会话A拿到了teacher表的元数据读锁，会话B想申请teacher表的元数据写锁，由于读写锁互斥，会话B需要等待会话A释放元数据锁才能执行。

**元数据锁可能带来的问题**

| SessionA                    | SessionB                         | SessionC               |
| --------------------------- | -------------------------------- | ---------------------- |
| begin;select *from teacher; |                                  |                        |
|                             | alter table teacher add ageint； |                        |
|                             |                                  | select *from teacher； |

  我们可以看到sessionA会对表teacher加一个MDL读锁，之后sessionB要加MDL写锁会被blocked，因为sessionA
的MDL读锁还没有释放，而sessionC要在表teacher上新申请MDL读锁的请求也会被sessionB阻塞。前面我们说了，所有对表的增删改查操作都需要先申请MDL读锁，就都被阻塞，等于这个表现在完全不可读写了。

###### InnoDB中的行锁

  行锁（Row Lock）也称为记录锁，顾名思义，就是锁住某一行（某条记录 row）。需要注意的是，MySQL服务器层并没有实现行锁机制，**行级锁只在存储引擎层实现**。

  **优点：**锁定力度小，发生`锁冲突概率低`，可以实现的`并发度高`。

  **缺点：**对于`锁的开销比较大`，加锁会比较慢，容易出现`死锁`情况。

  InnoDB与MyISAM的最大不同有两点：一是支持事务（TRANSACTION）；二是采用了行级锁。

  首先我们创建表如下：

```mysql
CREATE TABLE student (
		id INT,
    name VARCHAR(20),
    class VARCHAR(10),
    PRIMARY KEY (id)
) ENGINE=InnoDB CHARSET=utf8;
```

  向这个表里插入几条记录：

```mysql
INSERT INTO student VALUES
(1, '张三', '一班'),
(3, '李四', '一班'),
(8, '王五', '二班'),
(15, '赵六', '二班'),
(20, '钱七', '三班');
```

  查看数据是否添加成功：

```mysql
SELECT * FROM student;
```

  student表中的聚簇索引的简图如下所示。

![image-20220918160233183](D:/typora复制的图片/image-20220918160233183.png)

  这里把B+树的索引结构做了超级简化，只把索引中的记录给拿了出来，下面看看都有哪些常用的行锁类型。

**① 记录锁（Record Locks）**

  记录锁也就是仅仅把一条记录锁上，官方的类型名称为：` LOCK_REC_NOT_GAP` 。比如我们把id值为8的 那条记录加一个记录锁的示意图如图所示。仅仅是锁住了id值为8的记录，对周围的数据没有影响。

![image-20220918160353698](D:/typora复制的图片/image-20220918160353698.png)

**举例如下**

![image-20220918160436142](D:/typora复制的图片/image-20220918160436142.png)

  记录锁是有S锁和X锁之分的，称之为 `S型记录锁` 和 `X型记录锁` 。 

* 当一个事务获取了一条记录的S型记录锁后，其他事务也可以继续获取该记录的S型记录锁，但不可 以继续获取X型记录锁；
* 当一个事务获取了一条记录的X型记录锁后，其他事务既不可以继续获取该记录的S型记录锁，也不 可以继续获取X型记录锁。

**② 间隙锁（Gap Locks）**

  MySQL 在 `REPEATABLE READ` 隔离级别下是可以解决幻读问题的，解决方案有两种，可以使用 MVCC 方 案解决，也可以采用 加锁 方案解决。但是在使用加锁方案解决时有个大问题，就是事务在第一次执行读 取操作时，那些幻影记录尚不存在，我们无法给这些 `幻影记录` 加上 `记录锁` 。InnoDB提出了一种称之为` Gap Locks `的锁，官方的类型名称为： `LOCK_GAP` ，我们可以简称为 `gap锁` 。比如，把id值为8的那条 记录加一个gap锁的示意图如下。

![image-20220918161326474](D:/typora复制的图片/image-20220918161326474.png)

  图中id值为8的记录加了gap锁，意味着 `不允许别的事务在id值为8的记录前边的间隙插入新记录` ，其实就是 id列的值(3, 8)这个区间的新记录是不允许立即插入的。比如，有另外一个事务再想插入一条id值为4的新 记录，它定位到该条新记录的下一条记录的id值为8，而这条记录上又有一个gap锁，所以就会阻塞插入 操作，直到拥有这个gap锁的事务提交了之后，id列的值在区间(3, 8)中的新记录才可以被插入。

  **gap锁的提出仅仅是为了防止插入幻影记录而提出的。**虽然有`共享gap锁`和`独占gap锁`这样的说法，但是它们起到的作用是相同的。而且如果对一条记录加了gap锁（不论是共享gap锁还是独占gap锁），并不会限制其他事务对这条记录加记录锁或者继续加gap锁。

**举例**

| Session1                                             | Session2                                     |
| ---------------------------------------------------- | -------------------------------------------- |
| select * from student where id=5 lock in share mode; |                                              |
|                                                      | select * from student where id=5 for update; |

  这里session2并不会被堵住。因为表里并没有id=5这个记录，因此session1加的是间隙锁(3,8)。而session2也是在这个间隙加的间隙锁。它们有共同的目标，即：保护这个间隙锁，不允许插入值。但，它们之间是不冲突的。

  注意，给一条记录加了`gap锁`只是`不允许`其他事务往这条记录前边的间隙`插入新记录`，那对于最后一条记录之后
的间隙，也就是student表中id值为20的记录之后的间隙该咋办呢？也就是说给哪条记录加gap锁才能阻止其他事务插入id值在（20，正无穷）这个区间的新记录呢？这时候我们在讲数据页时介绍的两条伪记录派上用场了：

- `Infimum`记录，表示该页面中最小的记录。
- `Supremun`记录，表示该页面中最大的记录。

  为了实现阻止其他事务插入id值再(20,正无穷)这个区间的新纪录，我们可以给索引中的最后一条记录，也就是id值为20的那条记录所在页面的Supremun记录加上一个gap锁，如图所示。

![image-20220918163952098](D:/typora复制的图片/image-20220918163952098.png)

```mysql
select * from student where id > 20 lock in share mode;
```

  检测：

```mysql
SELECT * FROM performance_schema.data_locks\G
```

  这样就可以阻止其他事务插入id值在（20，+o）这个区间的新记录

  间隙锁的引入，可能会导致同样的语句锁住更大的范围，这其实是影响了并发度的。下面的例子会产生`死锁`。

| Session1                                                     | Session2                                            |
| ------------------------------------------------------------ | --------------------------------------------------- |
| begin; select * from student where id=5 for update;          | begin; select * from student where id =5 for update |
|                                                              | INSERT INTO student VALUES(5，jerry，二班); 阻塞    |
| INSERT INTO student VALUES(5，tom，二班);<br/><br/>（ERROR 1213 （40001）: Deadlock found when trying to get lock; try restarting transaction） |                                                     |

  （1）session1执行select ... for update语句，由于id=5这一行并不存在，因此会加上间隙锁（3，8）；

  （2）session2执行select ... for update语句，同样会加上间隙锁（3，8），间隙锁之间不会冲突，因此这个语句可以执行成功

  （3）session2试图插入一行(5，jerry，二班)，被session1的间隙锁挡住了，只好进入等待

  （4）session1试图插入一行（5，tom，二班)，被session2的间隙锁挡住了。至此，两个session进入互相等待状态，形成死锁。当然，InnoDB的死锁检测马上就发现了这对死锁关系，让session1的insert语句报错返。

**③ 临键锁（Next-Key Locks）**

  有时候我们既想 `锁住某条记录` ，又想 `阻止` 其他事务在该记录前边的` 间隙插入新记录` ，所以InnoDB就提出了一种称之为 `Next-Key Locks` 的锁，官方的类型名称为： `LOCK_ORDINARY` ，我们也可以简称为 `next-key锁` 。Next-Key Locks是在存储引擎` innodb` 、事务级别在 `可重复读` 的情况下使用的数据库锁， innodb默认的锁就是Next-Key locks。比如，我们把id值为8的那条记录加一个next-key锁的示意图如下：

![image-20220919182029342](D:/typora复制的图片/image-20220919182029342.png)

  `next-key锁`的本质就是一个`记录锁`和一个`gap锁`的合体，它既能保护该条记录，又能阻止别的事务将新记录插入被保护记录前边的`间隙`。

```mysql
begin;
select * from student where id <=8 and id > 3 for update;
```

**④ 插入意向锁（Insert Intention Locks）**

  我们说一个事务在`插入`一条记录时需要判断一下插入位置是不是被别的事务加了`gap锁`（`next-key锁`也包含`gap锁`），如果有的话，插入操作需要等待，直到拥有`gap锁`的那个事务提交。但是**InnoDB规定事务在等待的时候也需要在内存中生成一个锁结构**，表明有事务想在某个`间隙`中`插入`新记录，但是现在在等待。InnoDB就把这种类型的锁命名为`Insert Intention Locks`，官方的类型名称为：`LOCK_INSERT-INTENTION`，我们称为`插入意向锁`。插入意向锁是一种`Gap锁`，不是意向锁，在insert操作时产生。

  插入意向锁是在插入一条记录行前，由`INSERT操作产生的一种间隙锁`。该锁用以表示插入意向，当多个事务在同一区间（gap）插入位置不同的多条数据时，事务之间不需要互相等待。假设存在两条值分别为4和7的记录，两个不同的事务分别试图插入值为5和6的两条记录，每个事务在获取插入行上独占的（排他）锁前，都会
获取（4，7）之间的间隙锁，但是因为数据行之间并`不冲突`，所以两个事务之间并不会产生冲突（阻塞等待）。
总结来说，插入意向锁的特性可以分成两部分

  （1）插入意向锁是一种`特殊的间隙锁`一一间障锁可以锁定开区间内的部分记录

  （2）插入意向锁之间`互不排斤`，所以即使多个事务在同一区间插入多条记录，只要记录本身（主键、唯一索
引）不冲突，那么事务之间就不会出现冲突等待

  注意，虽然插入意向锁中含有意向锁三个字，但是它并不属于意向锁而属于间隙锁，因为意向锁是表锁而插入意向锁是`行锁`。

  比如，把id值为8的那条记录加一个插入意向锁的示意图如下：

![image-20220919215308752](D:/typora复制的图片/image-20220919215308752.png)

  比如，现在T1为id值为8的记录加了一个gap锁，然后T2和T3分别想向student表中插入id值分别为4、5的两条记录，所以现在为id值为8的记录加的锁的示意图就如下所示：

![image-20220919221001389](D:/typora复制的图片/image-20220919221001389.png)

  从图中可以看到，由于T1持有gap锁，所以T2和T3需要生成一个插入意向锁的锁结构并且处于等待状态。当T1提交后会把它获取到的锁都释放掉，这样T2和T3就能获取到对应的插入意向锁了（本质上就是把插入意向锁对应锁结构的is_waiting属性改为false），T2和T3之间也并不会相互阻塞，它们可以同时获取到id值为8的插入意向锁然后执行插入操作。事实上**插入意向锁并不会阻止别的事务继续获取该记录上任何类型的锁**。

###### 页锁

   页锁就是在 `页的粒度` 上进行锁定，锁定的数据资源比行锁要多，因为一个页中可以有多个行记录。当我 们使用页锁的时候，会出现数据浪费的现象，但这样的浪费最多也就是一个页上的数据行。**页锁的开销介于表锁和行锁之间，会出现死锁。锁定粒度介于表锁和行锁之间，并发度一般**。 

  每个层级的锁数量是有限制的，因为锁会占用内存空间， `锁空间的大小是有限的` 。当某个层级的锁数量 超过了这个层级的阈值时，就会进行 `锁升级` 。锁升级就是用更大粒度的锁替代多个更小粒度的锁，比如 InnoDB 中行锁升级为表锁，这样做的好处是占用的锁空间降低了，但同时数据的并发度也下降了。

##### 从对待锁的态度划分:乐观锁、悲观锁

  从对待锁的态度来看锁的话，可以将锁分成乐观锁和悲观锁，从名字中也可以看出这两种锁是两种看待 `数据并发的思维方式` 。需要注意的是，乐观锁和悲观锁并不是锁，而是锁的 `设计思想` 。

###### 悲观锁（Pessimistic Locking）

  悲观锁是一种思想，顾名思义，就是很悲观，对数据被其他事务的修改持保守态度，会通过数据库自身 的锁机制来实现，从而保证数据操作的排它性。 

  悲观锁总是假设最坏的情况，每次去拿数据的时候都认为别人会修改，所以每次在拿数据的时候都会上 锁，这样别人想拿这个数据就会 `阻塞` 直到它拿到锁（**共享资源每次只给一个线程使用，其它线程阻塞， 用完后再把资源转让给其它线程**）。比如行锁，表锁等，读锁，写锁等，都是在做操作之前先上锁，当 其他线程想要访问数据时，都需要阻塞挂起。Java中 synchronized 和 ReentrantLock 等独占锁就是悲观锁思想的实现。

**秒杀案例1：**

  商品秒杀过程中，库存数量的减少，避免出现超卖的情况。比如，商品表中有一个字段为quantity表示当前该商品的库存量。假设商品为华为mate40，id为1001，quantity=100个。如果不使用锁的情况下，操作方法如下所示

```mysql
#第1步：查出商品库存
select quantity from items where id = 1001;
#第2步：如果库存大于，则根据商品信息生产订单
insert into orders(item_id) values(1001);
#第3步：修改商品的库存，num表示购买数量
update items set quantity = quantity - num where id =1001;
```

  这样写的话，在并发量小的公司没有大的问题，但是如果在高并发环境下可能出现以下问题。

| 线程A                      | 线程B                      |
| -------------------------- | -------------------------- |
| step1（查询还有100部手机） | step1（查询还有100部手机） |
|                            | step2（生成订单）          |
| step2（生成订单）          |                            |
|                            | step3（减库存1）           |
| step3（减库存1）           |                            |

  其中线程B此时已经下单并且减完库存，这个时候线程A依然去执行step3，就造成了超卖。

  我们使用悲观锁可以解决这个问题，商品信息从查询出来到修改，中间有一个生成订单的过程，使用悲观锁的原理就是，当我们在查询items信息后就把当前的数据锁定，直到我们修改完毕后再解锁。那么整个过程中，因为数据被锁定了，就不会出现有第三者来对其进行修改了。而这样做的前提是**需要将要执行的SOL语句放在同一个事务中，否则达不到锁定数据行的目的**。

  修改如下：

```mysql
#第1步：查出商品库存
select quantity from items where id = 1001 for update;
#第2步：如果库存大于，则根据商品信息生产订单
insert into orders(item_id) values(1001）；
#第3步：修改商品的库存，num表示购买数量
update items set quantity = quantity-num where id = 1001;
```

  `select .... for update`是MySQL中悲观锁。此时在items表中，id为1001的那条数据就被我们锁定了，其他
的要执行select quantity from items where id=1001 for update；语句的事务必须等本次事务提交之后才能执行。这样我们可以保证当前的数据不会被其它事务修改。

  注意，当执行select quantity from items where id=1001 for update；语句之后，如果在其他事务中执行select 
quantity from items where id=1001；语句，并不会受第一个事务的影响，仍然可以正常查询出数据。

  注意：**select ... for update语句执行过程中所有扫描的行都会被锁上，因此在MySQL中用悲观锁必须确定使用了**
**索引，而不是全表扫描，否则将会把整个表锁住**。

  悲观锁不适用的场景较多，它存在一些不足，因为悲观锁大多数情况下依靠数据库的锁机制来实现，以保证程序的并发访问性，同时这样对数据库性能开销影响也很大，特别是`长事务`而言，这样的`开销往往无法承受`，这时就需要乐观锁。

###### 乐观锁（Optimistic Locking）

  乐观锁认为对同一数据的并发操作不会总发生，属于小概率事件，不用每次都对数据上锁，但是在更新 的时候会判断一下在此期间别人有没有去更新这个数据，也就是**不采用数据库自身的锁机制，而是通过程序来实现**。在程序上，我们可以采用 `版本号机制` 或者 `CAS机制` 实现。**乐观锁适用于多读的应用类型， 这样可以提高吞吐量**。在Java中 java.util.concurrent.atomic 包下的原子变量类就是使用了乐观锁的一种实现方式：CAS实现的。

**1. 乐观锁的版本号机制**

  在表中设计一个 `版本字段 version` ，第一次读的时候，会获取 version 字段的取值。然后对数据进行更新或删除操作时，会执行 `UPDATE ... SET version=version+1 WHERE version=version` 。此时 如果已经有事务对这条数据进行了更改，修改就不会成功。

  这种方式类似我们熟悉的SVN、CVS版本管理系统，当我们修改了代码进行提交时，首先会检查当前版本号与服务器上的版本号是否一致，如果一致就可以直接提交，如果不一致就需要更新服务器上的最新代码，然后再进行提交。

**2. 乐观锁的时间戳机制**

  时间戳和版本号机制一样，也是在更新提交的时候，将当前数据的时间戳和更新之前取得的时间戳进行 比较，如果两者一致则更新成功，否则就是版本冲突。 

  你能看到乐观锁就是程序员自己控制数据并发操作的权限，基本是通过给数据行增加一个戳（版本号或 者时间戳），从而证明当前拿到的数据是否最新。

**秒杀案例2**

  依然使用上面秒杀的案例，执行流程如下：

```mysql
#第1步：查出商品库存
select quantity from items where id = 1001;
#第2步：如果库存大于0，则根据商品信息生产订单
insert into orders(item_id) values(1001);
#第3步：修改商品的库存，num表示购买数量
update items set quantity = quantity-num, version = version+1 where id = 1001 and version =
# {version}；
```

  注意，如果数据表是`读写分离`的表，当matser表中写入的数据没有及时同步到slave表中时，会造成更新一直失败
的问题。此时需要`强制读取master表`中的数据（即将select语句放到事务中即可，这时候查询的就是master主库了）。

  如果我们对同一条数据进行`频繁的修改`的话，那么就会出现这么一种场景，每次修改都只有一个事务能更新成
功，在业务感知上面就有大量的失败操作。我们把代码修改如下：

```mysql
#第1步：查出商品库存
select quantity from items where id = 1001;
#第2步：如果库存大于0，则根据商品信息生产订单
insert into orders(item_id) values(1001);
#第3步：修改商品的库存，num表示购买数量
update items set guantity=quantity-num where id = 1001 and guantity-num>0;
```

  这样就会使每次修改都能成功，而且不会出现超卖的现象。

**两种锁的适用场景**

  从这两种锁的设计思想中，我们总结一下乐观锁和悲观锁的适用场景：

1. `乐观锁` 适合 `读操作多` 的场景，相对来说写的操作比较少。它的优点在于 `程序实现` ， `不存在死锁` 问题，不过适用场景也会相对乐观，因为它阻止不了除了程序以外的数据库操作。
2. `悲观锁` 适合 `写操作多` 的场景，因为写的操作具有 `排它性` 。采用悲观锁的方式，可以在数据库层 面阻止其他事务对该数据的操作权限，防止 `读 - 写` 和 `写 - 写` 的冲突。

  我们把乐观锁和悲观锁总结如下图所示：

![image-20220920150941258](D:/typora复制的图片/image-20220920150941258.png)

##### 按加锁的方式划分：显式锁、隐式锁

###### 隐式锁

  事务在执行`INSERT`操作时，如果即将插入的`间隙`已经被其他事务加了`gap锁`，那么本次`INSERT`操作会阻塞，并且当前事务会在该间隙上加一个`插入意向锁`，否则一般情况下`INSERT`操作是不加锁的。那如果一个事务首先插入了一条记录（此时并没有在内存生产与该记录关联的锁结构），然后另一个事务：

* 立即使用`SELECT ... LOCK IN SHARE MODE`语句读取这条记录，也就是要获取这条记录的`S锁`，或者使用
  `SELECT ... FOR UPDATE`语句读取这条记录，也就是要获取这条记录的`X锁`，怎么办？

  如果允许这种情况的发生，那么可能产生脏读问题

* 如果允许这种情况的发生，那么可能产生脏读问题
  立即修改这条记录，也就是要获取这条记录的`X锁`，怎么办？

  如果允许这种情况的发生，那么可能产生脏写问题

  这时候我们前边提过的事务id又要起作用了。我们把聚族索引和二级索引中的记录分开看一下

























