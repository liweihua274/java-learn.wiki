# 功能
## InnoDB
InnoDB是mysql5.1版本之后的默认存储引擎，是默认事务性引擎，也是最重要，使用最广泛的引擎
InnoDB性能高，具有自动奔溃恢复的特性
InnoDB采用MVCC来支持高并发，并且实现了四个标准的隔离级别（read uncommitted(未提交读), read committed（提交读）, repeatable read（可重复读）, serializable(可串行化)），参考mysql隔离级别
InnoDB是基于聚簇索引建立的，聚簇索引对主键查询有很高的性能，不过它的二级索引（非主键索引）中必须包含主键列，所以主键列很大的话，其他所有的索引都很大，如果表上索引较多，主键应尽可能小
InnoDB的count语句会每次扫描整个表

## Myisam
Myisam是mysql5.1之前默认的存储引擎
Myisam不支持事务和行级锁
Myisam不支持事务奔溃后的恢复，但支持表损坏的恢复，如Check table mytable检查表是否损坏
Myisam会将表存储在两个文件中，数据文件和索引文件，以.MYD和.MYI为扩展名

## Myisam加锁与并发
Myisam对整张表加锁，不是针对行，读取时会对需要读到的所有表加共享锁，写入时对表加排它锁，但是在表有读取查询的同时，也可以往表插入新的记录（并发插入）
对于Myisam表，即使是BLOB和TEXT等长字段，也可以基于其前500个字符创建索引，Myisam也支持全文索引
Myisam典型性能问题是表锁的问题，单次select语句而言，Myisam的速度比InnoDB更快
Myisam的count语句 select出来之后会保存起来，下次调用不用扫描整个表

# 使用场景
## 事务
如果应用要事务支持，InnoDB是最稳定的，如果不需要事务，并且主要是select和insert操作，Myisam是不错的选择，比如一般日志型的应用可以考虑用Myisam

## 备份
备份也会影响存储引擎的选择，如果需要在线热备份，只能使用InnoDB

## 奔溃恢复
数据量比较大的时候，系统奔溃后如何快速恢复是一个需要考虑的问题，相对而言，Myisam奔溃后发生损坏的概率比InnoDB要高很多，而且恢复速度也要慢

## 特有的特性
Myisam支持地理空间搜索
MyISAM适合查询以及插入为主的应用，InnoDB适合频繁修改以及涉及到安全性较高的应用
InnoDB支持外键，MyISAM不支持
InnoDB不支持FULLTEXT类型的索引
清空整个表时，InnoDB是一行一行的删除，效率非常慢。MyISAM则会重建表

# 其他的存储引擎
MERGE、MEMORY(HEAP)、BDB(BerkeleyDB)、EXAMPLE、FEDERATED、ARCHIVE、CSV、BLACKHOLE。