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
### Extra