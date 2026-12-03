
# mySQL 课程重点

## 1.数据库基础

### 1.1概念

数据:数据是对客观事物的属性，状态，行为的描述
数据库是长期存储在计算机内有组织，可共享的数据集合（DB，database）
数据库管理系统是一种操作和管理数据库的大型软件，（DBMS，database managerment system）
最后，一个完整包含软硬件的完整系统叫做数据库系统（DBS, database system）

数据库管理系统的功能

 数据定义 | 数据操纵 | 数据库运行管理
 --- | --- | ---

数据模型三要素

数据结构|数据操作|数据完整性约束
---|---|---

数据模型分类

概念模型|逻辑模型|物理模型
---|---|---

逻辑模型分类

层次模型|网状模型|关系模型
---|---|---

>> 概念模型必须转换成逻辑模型，才能存储在数据库管理系统中

E-R图中

矩形|椭圆|菱形
---|---|---
实体|属性|联系

将E-R图转换为关系模型实际就是**将实体及实体之间的联系转换为关系模式**
> 1:1,可转换成独立关系模式，也可与其中一端实体对应关系模式合并
> 1:n,可转换成独立关系模式，也可与n端实体对应关系模式合并·
> n:n,转换成独立关系模式

第一范式:
> ==数据库表==的每列都是不可分割的基本数据项，一个单元格里只能有一个值

函数依赖=>通过一个或一组属性唯一确定另一个属性
函数依赖分为:
> 完全函数依赖
> 部分函数依赖
> 传递函数依赖

## 2.mySQL基础

  mySQL的优势:

开源|跨平台|高性能|易拓展|安全|生态成熟|低成本
---|---|---|---|---|---|---

可视化工具虽然为数据库提供了便捷的图形化操作方式，但底层仍然依赖结构化查询语言(SQL)实现

SQL语句分类:

数据定义语句|数据操作语句|数据控制语句|事物处理语句
:---:|:---:|:---:|:---:
create|insert|grant|begin transaction
alter|update|revoke|commit
drop|delete|无|rollback

### 3.管理数据库

sql创建数据库命令为 `CREATE DATABASE database_name`(数据库名称)
mysql数据库的参数设置中，比较重要的设置两个就是`character set`和`collect`，分别是字符集和字符排序规则

字符集常用的有`utf8mb4`，`utf8mb3`,`latin1`，
其中的默认的是`utf8mb4`，默认时，一个字符占用==1~4个字节==存储，其中，英文占==1个字节==，中文汉字占==3个字节==，emoji表情字符占==4个字节==，
Collation：排序规则的名称，一般以其所属字符集开始，后接"_ai"(不区分重音),"_as"(区分重音),"_ci"(不区分大小写),"_cs"(区分大小写)

查看所有数据库：`SHOW DATABASES`
查看数据库定义语句：`SHOW CREATE DATABASE database_name`(想查看的数据库名称)
选择数据库：`USE database_name`
修改数据库：`ALTER DATABASE database_name`
删除数据库：`DROP DATABASE database_name`

实践题一
创建数据库 books_manager ：`CREATE DATABASE books_manager;`
查看数据库定义语句 ： `SHOW CREATE DATABASE books_manager;`
修改数据库 books_manager 的排序规则为 utf8mb4_general_ci ：

```mysql
ALTER DATABASE books_manager
CHARACTER SET utf8mb4
COLLATE utf8mb4_general_ci;
```

删除数据库 books_manager : `DROP DATABASE books_manager;`

### 4.管理数据表

创建==数据表==命令 : `CREATE TABLE table_name`(数据表名称)
数据类型 包含 **数值类型**,**字符串类型**，**日期与时间类型**以及**JSON类型**。
其中，数值类型包含==整数类型==和==小数类型==，
小数类型 : 浮点型类型 和 定点数类型(==decimal==，DECIMAL(M,D))，其中，M为数据总长度，D为小数位长度
字符类型 : 固定长度 CHAR(M)和 可变长度VARCHAR(N)，BINARY(M)，VARBINARY(N)，==较大存储使用 BLOB 和 TEXT==
日期和时间类型 : YEAR 年份，DATE 日期，TIME 时间，==DATETIME 日期时间，同时存储日期和时间==

数据的完整性约束
主键约束 : 每个数据表只能有一个主键，并且主键值不能为空 ，`col_name data_type PRIMARY KEY`
(其中col_name是数据字段)
自增约束 : 设置语法格式为`col_name data_type AUTO_INCREMENT`，
自增约束一般只能给数据表一个字段，并且是主键才可
唯一约束 ：设置唯一约束关键字是`UNIQUE`，设置了唯一约束的字段值可以为NULL
`col_name data_type UNIQUE`
查看数据表 : `DESCRIBE table_name；`(table_name为数据表名，可简写为`DESC table_name`)
查看数据表定义 : `SHOW CREATE table_name；`
重命名数据表名 :

```mysql
ALETER TABLE old_table_name
REMAME new_table_name
```

修改数据表字段类型的关键字为 `MODIFY`，

```mysql
ALTER TABLE table_name
MODIFY col_name data_type [constraints] [COMMENT note];
```

修改数据表字段名的关键字为 `CHANGE`，
删除数据表字段的关键字 `DROP`，
为数据表添加约束的关键字为 `ADD`，

实践题二
修改数据表操作 (ALTER TABLE)
操作分别为
1.添加检查约束(价格 >= 0)
2.添加字符(联系方式字段(phone,VARCHAR(20),默认值NULL))
3.查看修改后的数据表结构，
4.修改字段名称(类型为DATETIME)

```mysql 操作一
ALTER TABLE book ADD CONSTRAINT price
CHECK(price >= 0);
```

```mysql 操作二
ALTER TABLE book ADD CONSTRAINT phone
VARCHAR(20) DEFAULT NULL;
```

```mysql 操作三
DESC book;
```

```mysql 操作四
ALTER TABLE book CHANGE change_before
change_after DATETIME;
```

### 5.查询语句

查询数据的关键字 : `SELECT`  (==`AS`，定义别名，可省略==)

```mysql
SELECT [ALL | DISTINCT] * | col_name [[AS] new_col_name][,…]
FROM table_name
[WHERE condition]
[GROUP BY col_name1[,…] [HAVING condition]]
[ORDER BY col_name2 [ASC | DESC][,…]]
[LIMIT [offset, ] row_count];
```

基本查询是指，==只包含`SELECT`和`FROM`的关键字==
条件查询是指，==包含`WHERE`子句的查询==
其中，`ORDER BY`用来排序，`GROUP BY`用于**按某字段分组**(==用了后==加筛选条件时，不再使用`WHERE`,而是使用`HAVING`)
查询条件常用运算符

sql常用查询条件运算符(condition)

比较|逻辑|范围|集合|字符匹配|空值判断
---|---|---|---|---|---
`>/>=`等|`AND/&&`等|`[not]BETWEEN...AND`|`[not]IN`|`[NOT]LIKE`|`IS[NOT]NULL`

匹配查询是指==使用字符匹配运算符的查询==

```mysql
SELECT * | col_list FROM table_name
WHERE col_name [NOT] LIKE value;
```

其中，value是用于匹配的字符串，通常包含通配符`%`和`_`，`%`表示匹配0个，1个或多个字符，`_`表示匹配单个字符，
通配符可以放在字符前，也可以放在字符后，当不使用通配符时，`LIKE`相当于`=`，
`IS[NOT]NULL`是空置匹配，其里面的`IS`不能用`=`或者`LIKE`替代,因为`NULL`不能用于比较和匹配
`ORDER BY`子句里的参数`ASC`表示字段按升序排列，`DESC`表示字段降序排列，默认升序

消除重复结果 : `DISTINCT` ，限制查询结果数量 : `LIMIT`

聚合查询常见函数(常搭配`GROUP BY`使用)：
`COUNT()`统计符合个数,`COUNT(*)`统计总个数,`SUM()`统计总和,`AVG()`算均值,`MAX()`求最大,`MIN()`求最小,

实践题三
查询价格(price)大于40且库存量(num)大于20的图书信息，显示图书名称(book_name)，价格(price)，库存量(num)，并按价格降序排列
查询所有未归还图书借阅记录(return_date为NULL)，并显示读者编号(read_id)，图书编号(book_id)和借阅时间(borrowdate)信号，
查询各出版社的图书数量(按出版社分组)，并按图书数量降序排列
查询借阅图书的读者总人数(去重，排除未借阅的读者)

```mysql 操作三
SELECT book_name,price,num FROM book
WHERE price >= 40 AND num < 20 
ORDER BY price DESC;
```

```mysql
SELECT read_id,book_id,borrowdate FROM borrow
WHERE return_date IS NULL;
```

```mysql
SELECT pblish， COUNT(*) AS 图书数量 FROM book
GROUP BY publish ORDER BY 图书数量 DESC;
```

```mysql
SELECT COUNT(DISTINCT read_id) AS 借阅读者总人数
FROM borrow;
```

### 6.连接查询

查询不同实体的关联数据，可借助JOIN关键字连接多个数据表进行查询

FROM 子句中的子查询会生成一张临时表，作为父查询的数据来源
WHERE 子句当中的子查询通常返回单个值或者单列数据
ANY 和 SOME 为同义词，系统会使用比较运算符将字段值，与子查询返回的每一个值进行比较，只要存在一个比较结果为True，则整个表达式的值为TRUE，并返回父查询的结果；与之相似的是`ALL`，其是所有比较为True时，才输出TRUE.

合并查询的关键字 : `UNIQUE`

### 7.索引/视图

索引是数据库中用于加速数据检索并优化查询性能的一种数据库对象
其创建方式为 ： `CREATE [UNIQUE | FULLTEXT] INDEX index_name`
`UNIQUE | FULLTEXT`是可选项，用于指明索引的类型，其中，UNIQUE表示唯一索引，FULLTEXT表示全文索引，省略则表示创建普通索引

索引的优缺点

优点|缺点
:---:|:---:
可以快速查询|额外时间需求
加速表间连接|额外空间占用
提高执行效率|降低维护效率
保证有唯一性|无

索引分类

单列索引|普通索引|唯一索引
:---:|:---:|:---:
组合索引|主键索引|全文索引

视图概念
视图是从一张或多张数据表(或视图)中导出的虚拟表

简单|安全|逻辑独立
---|---|---

创建视图的命令 : `CREATE VIEW view_name;`
视图是虚拟表，不包含真实主键，也没有完整性约束
修改视图的命令 : `CREATE OR REPLACE VIEW view_name;`
删除视图的命令 : `DROP VIEW view_name;`

实践题四
为图书信息表book的图书名称(book_name)、出版社(publish)和作者(author)三个字段创建组合唯一索引 index_book,并查看图书信息表book中的索引。
修改视图view_reader，增加读者姓名(read_name)字段，并将该字段命名为"读者姓名"
修改视图view_book，要求视图中只显示出版社(publish)为"江苏大学"的图书信息

```mysql 实践题四
CREATE UNIQUE INDEX index_book ON book(book_name,publish,author);
SHOW INDEX FROM book;
```

```mysql
CREATE OR REPLACE VIEW view_reader AS
SELECT read_id, read_name AS '读者姓名'
FROM reader;
```

```mysql
CREATE OR REPLACE VIEW view_book AS
SELECT *
FROM book
WHERE publish = '江苏大学';
```

### 8.触发器/函数/存储过程

数值函数
`ABS(x)`,绝对值 ，`MOD(x,y),取模，返回值为x%y ，CEIL(x)，向上取整 ,FLOOR(x) ，向下取整
字符串函数
`LENGTH(x)`, 获取字符串的字节长度 ，CONCAT(str1,str2...,stn)，用于多个字符串拼接

存储函数
存储函数与存储过程，区别如下:
> 存储函数必须包含`RETURN`语句，存储过程通常不包含`RETURN`语句
> 存储函数没有输出参数，存储过程可以有输出参数
> 存储函数可以使用`SELECT`直接调用，存储过程需要使用`CALL`调用

创建存储过程 :

```mysql
CREATE PROCEDURE [IF NOT EXISTS] proc_name([IN | OUT | INPUT]
parameter_name data_type [,…])
[CONTAINS SQL | NO SQL | READS SQL DATA | MODIFIFS SQL DATA]
[SQL SECURITY DEFINER | INVOKER]
[COMMENT note]
BEGIN
  rountine_body
END;
```

查看存储过程状态 ： `SHOW PROCEDURE STATUS [LIKE 'proc_name']`
调用存储过程 : `CALL proc_name([parameter[,…]]);

调用存储函数 : `SELECT func_name([parameter[,…]]);

触发器类型
`INSERT`,插入数据 ，`UPDATE`,更新数据表 ，`DELETE`,删除数据
其分为BEFORE和AFTER两种时间，在操作之前执行或者在操作之后执行

创建触发器 :

```mysql
CREATE TRIGGER [IF NOT EXISTS] trigger_name BEFORE | AFTER 
INSERT |UPDATE | DELETE ON table_name
FOR EACH ROW
BEGIN
  trigger_body
END;
```

授予用户权限，语法:

```mysql
GRANT ALL PRIVILEGES | priv_type[,…] ON object
TO user_name@host [,…]
[WITH GRANT OPITION];
```

收回用户权限，语法:

```mysql
REVOKE ALL PRIVILEGES, GRANT OPTION
FROM user_name@host[,…];
```

数据备份类型
按备份方式分类，==物理备份，逻辑备份==
按数据范围分类，==全量备份，增量备份==

使用mysqldump命令备份，语法;

```mysql
  mysqldump -u user_name -p --all-databases | --datebases
database_name […] > [path\]file_name.sql
```
