order by:用于根据指定的列对结果集进行排序，默认是按照升序排序；若需要对记录按照降序排序，可以使用desc关键字
select 列1，列2 from 表名 order by 列1

select 列1，列2 from 表名 order by 列1，列2   ——先以列1排序，如果一样的前提下，再以列2排序

select 列1，列2 from 表名 order by 列1 desc  ——以列1倒序排序

select 列1，列2 from 表名 order by 列1 desc，列2 asc ——以列1倒序排列，以列2正序排序

insert into 语句：用于向表格中插入新的行
insert into 表名称 values（值1，值2，。。。）
insert into 表名称 （列1，列2，。。。）values （值1，值2，。。）

sql update语句：用于修改表中的数据
update 表名称 set 列2名称=新值 where 列1名称=某值 ——更改列1=某值的那一行的列2改成自己要输入的新值
update 表名称 set 列2名称=新值1，列3名称=新值2 where 列1名称=某值  ——更改两列的值

sql delete语句：用于删除表中的行
delete from 表名称 where 列的名称=某值
delete from 表名称   / delete * from 表名称  ——可以在不删除表的情况下删除表下的所有的行

top：规定要返回的记录的数目，对于拥有数千条记录的大型表来说，top子句是非常有用
select top 2* from 表名称  ——返回表的前两行
select top 50 percent * from 表名称—— 返回表的百分之五十的记录

like操作符：用于在where子句中搜索列中的指定模式



