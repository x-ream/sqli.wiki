v1.0.0的特征:
1. 流式语法构建SQL, 包括单表查询, 连表查询, 以及clickhouse风格的连"虚表"查询
2. 对null值的条件，不透明的默认过滤，满足绝大多少应用场景
3. 支持连表查询优化，满足应用场景: 查询条件在多表中，需要连表;返回主表ID
4. 轻量插件, 可与任何JDBC框架整合, [io.xream.x7](http://x7.xream.io)提供了Spring JdbcTemplate的整合
5. 最大支持mysql,有限支持clickhouse,最小支持oracle
6. 不支持union构建
7. 不支持in(SQL)
8. 不支持复杂的SQL一行代码构建, 避免代码的不可读，以及API太多而混眩

v1.1.0
优化类名属性和表名字段名的映射

v1.2.0 计划
增强方言