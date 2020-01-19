# 命令介绍
```
mysql> explain select * from servers;  
+----+-------------+---------+------+---------------+------+---------+------+------+-------+  
| id | select_type | table   | type | possible_keys | key  | key_len | ref  | rows | Extra |  
+----+-------------+---------+------+---------------+------+---------+------+------+-------+  
|  1 | SIMPLE      | servers | ALL  | NULL          | NULL | NULL    | NULL |    1 | NULL  |  
+----+-------------+---------+------+---------------+------+---------+------+------+-------+  
1 row in set (0.03 sec)
```


| 列名 | 描述 | 备注 |
| ------ | ------ | ------ |
| id | 序号 | 一般包含union和子查询的语句才会有多个 |
| select_type | 查询中每个select子句的类型 | [详解](#select_type)  |
| table| 该行查询对应的表，也可能是中间结果 |  |
| type| 表示MySQL在表中找到所需行的方式，又称“访问类型” | [详解](#type) |
| prossible_keys| 可能用到的索引 | 不一定被查询使用 |
| key| 实际决定使用的索引|  |
| key_len| 索引使用的字节数 | 根据表定义计算的估算值，总之越短越好 |
| ref| 不太明白，欢迎补充 |  |
| rows| mysql估算的查找行数 | 越少越好 |
| Extra| 解决查询的详细信息 | [详解](#Extra) |

## 重要字段详细介绍
### select_type
1. SIMPLE(简单SELECT,不使用UNION或子查询等)

2. PRIMARY(查询中若包含任何复杂的子部分,最外层的select被标记为PRIMARY)

3. UNION(UNION中的第二个或后面的SELECT语句)

4. DEPENDENT UNION(UNION中的第二个或后面的SELECT语句，取决于外面的查询)

5. UNION RESULT(UNION的结果)

6. SUBQUERY(子查询中的第一个SELECT)

7. DEPENDENT SUBQUERY(子查询中的第一个SELECT，取决于外面的查询)

8. DERIVED(派生表的SELECT, FROM子句的子查询)

9. UNCACHEABLE SUBQUERY(一个子查询的结果不能被缓存，必须重新评估外链接的第一行)
### type
性能又上到下，从差到好
1. ALL：Full Table Scan， MySQL将遍历全表以找到匹配的行

2. index: Full Index Scan，index与ALL区别为index类型只遍历索引树

3. range:只检索给定范围的行，使用一个索引来选择行

4. ref: 表示上述表的连接匹配条件，即哪些列或常量被用于查找索引列上的值

5. eq_ref: 类似ref，区别就在使用的索引是唯一索引，对于每个索引键值，表中只有一条记录匹配，简单来说，就是多表连接中使用primary key或者 unique key作为关联条件

6. const、system: 当MySQL对查询某部分进行优化，并转换为一个常量时，使用这些类型访问。如将主键置于where列表中，MySQL就能将该查询转换为一个常量,system是const类型的特例，当查询的表只有一行的情况下，使用system

7. NULL: MySQL在优化过程中分解语句，执行时甚至不用访问表或索引，例如从一个索引列里选取最小值可以通过单独索引查找完成。
### Extra
1. Using where:列数据是从仅仅使用了索引中的信息而没有读取实际的行动的表返回的，这发生在对表的全部的请求列都是同一个索引的部分的时候，表示mysql服务器将在存储引擎检索行后再进行过滤

2. Using index: 使用覆盖索引，就是说直接从索引中就能获得数据，不需要回表获取数据。

3. Using index condition: 

4. Using temporary：表示MySQL需要使用临时表来存储结果集，常见于排序和分组查询

5. Using filesort：MySQL中无法利用索引完成的排序操作称为“文件排序”

6. Using join buffer：改值强调了在获取连接条件时没有使用索引，并且需要连接缓冲区来存储中间结果。如果出现了这个值，那应该注意，根据查询的具体情况可能需要添加索引来改进能。

7. Impossible where：这个值强调了where语句会导致没有符合条件的行。

8. Select tables optimized away：这个值意味着仅通过使用索引，优化器可能仅从聚合函数结果中返回一行