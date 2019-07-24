Welcome to the RDBMS wiki!
庞老师
静静
   panglj@tedu.cn

tmooc  PPT   案例1 



++++++RDBMS1-DAY01
1 数据库相关概念？ 
2 搭建MySQL数据库服务器？ 装包 修改配置文件 启动服务 登陆
3 数据库服务的基本使用？ 库 表 记录 select delete update insert
4 mysql数据库类型


++++++RDBMS1-DAY02
连接数据库服务器 
创建db2库

在db2库 
里创建 myself 表  有3个字段 分别是
name 姓名
age 年龄
sex 性别

把自己的信息记录到表里
				时间10分钟 到 09：18 
mysql> create database db2;
mysql> use db2;
mysql> create table myself(name char(20), age tinyint unsigned,sex  enum("boy","girl") );

mysql> insert into  myself values("yaya",19,"girl");
mysql> select * from  myself;


一、表结构
	1.1 字段约束条件  (控制字段赋值) Null | Key | Default | Extra


	1.2 修改表结构
		alter  table  表名  执行动作；
		add(after/first) modify  change  drop  rename

二、mysql键值
	普通索引 index   *** 使用规则 使用（创建查看删除）
	唯一索引 unique
	主键 primary key ***使用规则 使用（创建查看删除）
	外键 foreign key ***使用规则 使用（创建查看删除）
	全文索引 fulltext	

PRI   PRI
姓名  班级  	缴费状态
name class   	status
bob   nsd1904   no
员工信息表yginfo
  员工编号     姓名
    yg_id      name
	1      bob
	2      alice
	3      tom
create table  yginfo(
yg_id int primary key auto_increment,
name  char(20)
)engine=innodb;

insert into  yginfo(name)values("bob");
insert into  yginfo(name)values("alice");
insert into  yginfo(name)values("tom");

select  * from yginfo;

工资表 gzb
      gz_id  pay
     员工编号  工资 
	
create table gzb(
gz_id int,
pay  float(7,2),
foreign key(gz_id) references yginfo(yg_id) on update cascade 
on delete cascade
)engine=innodb;

show create table gzb\G;

+++++++++++RDBMS1_DAY03
1、数据导入导出
	检索目录
		查看默认检索目录
		mysql> show variables like  "secure_file_priv";
		修改检索目录
			]# mkdir  /myload  
			]# chown  mysql  /myload
			]# vim  /etc/my.cnf
     			[mysqld]
     			secure_file_priv="/myload“
			:wq
			]# systemctl  restart mysqld
		mysql> show variables like  "secure_file_priv";

	数据导入:把系统文件的内容存储到表里

		 命令：mysql>  load  data  infile   "目录名/文件名" 
into   table  库名.表名 fields terminated   by   "分隔符" lines  terminated  by   "\n";

		例子：把/etc/passwd 文件的内容存储到db3库下的user表里。

mysql> create database db3;
Query OK, 1 row affected (0.00 sec)

mysql> use db3;

			mysql> create table  user(
    -> name char(50),
    -> password char(1),
    -> uid int,
    -> gid int,
    -> comment char(150),
    -> homedir  char(100),
    -> shell  char(100)
    -> );

mysql> system  cp /etc/passwd  /myload/

mysql> load data infile "/myload/passwd" into table db3.user  fields terminated by  ":" lines terminated by  "\n";

mysql> alter table db3.user add  id int primary key  auto_increment first;

mysql> select  * from db3.user where  id=1;
mysql> select  * from db3.user where  id<=5;
		10:10 上课。

	数据导出: 把表记录保存到系统文件里。
	
	命令1 mysql>  SQL查询命令 into  outfile  "目录/文件名" ；

	命令2 mysql>  SQL查询命令 into  outfile  "目录/文件名" fields terminated by "分隔符"；

	命令3 mysql>  SQL查询命令 into  outfile  "目录/文件名" fields terminated by "分隔符"   lines   terminated   by   “\n” ；


mysql> select  * from db3.user where  id<=5 into outfile  "/myload/user.txt" ;

mysql> select  * from db3.user where  id<=5 into outfile  "/myload/user.txt" 
    -> fields terminated by "###"\c

mysql> select  name,shell,uid  from db3.user where id<=3  into outfile  "/myload/user3.txt" fields terminated by "###" lines  terminated by "?";

mysql>system  cat /myload/user.txt;
mysql>system  cat /myload/user1.txt;
mysql>system  cat /myload/user2.txt;
					练习到10：30 
2、管理表记录
	插入表记录 insert into 库.表 values(值列表);

mysql> 
insert into db3.user 
values(22,"bob","x",2000,2000,"test user","/home/bob","/bin/bash");

insert into db3.user 
values
(25,"tom","x",2001,2001,"test user","/home/tom","/bin/bash"),
(26,"lucy","x",2002,2002,"test user","/home/lucy","/bin/bash");

mysql> insert into db3.user(name)values("alice");

mysql> insert into db3.user(name)values("jerry"),("mack"),("rose");


	查询表记录 select * from  库.表;

		select   字段1, .. .., 字段N  from  库名.表名;

		mysql> select name,shell from db3.user;
		mysql> select * from db3.user;

select  字段1, .. , 字段N  from  库名.表名  where   条件表达式;
		
		mysql> select name,shell from db3.user where id <= 2 ;
		mysql> select * from db3.user where id <= 2 ;


	更新表记录 update  库.表 set 字段名=值；
		
mysql> select password,comment from db3.user;
mysql> update db3.user  set    password="a" , comment="student" ;
mysql> select password,comment from db3.user;

mysql> update db3.user set password="x" , comment="root" where name="root";
mysql> select password,comment from db3.user;
mysql> select  * from db3.user where name="root";

	练习时间 5分钟 到 11：33 

	删除表记录 delete from 库.表；
			mysql> select  * from db3.user;
			mysql> delete from db3.user where id >=25;
			mysql> delete from db3.user where id =23;

3、匹配条件
	3.1 基本匹配条件 （select  、update 、delete）
		数值比较: =  !=  >  >=  <  <=  

mysql> select name from db3.user where uid=20;
mysql> select name from db3.user where uid=0;
mysql> select name,uid from db3.user where uid<=10;

		字符比较: =  !=
mysql> select name from db3.user where  shell = "/bin/bash";
mysql> select name , shell from db3.user where  shell != "/bin/bash";


mysql> select name,comment from db3.user where name = comment;
mysql> select name,uid,gid from db3.user where uid = gid;
		is    null  空
		is not  null  非空
mysql> insert into  db3.user(name) values(null),(NULL),(""),("null");
mysql> select id, name  from db3.user  where name is not null;
mysql> select id, name  from db3.user  where name is  null;
		逻辑匹配(多个判断条件)
		逻辑与 and  或 &&    多个条件必须同时成立
		逻辑或 or  或  ||    多个条件某1个条件成立即可
		逻辑非 ！ not        取反
mysql> select name,uid from db3.user where name="root"  and  uid=3;
mysql> select name,uid from db3.user where name="root"  or  uid=3;
		范围内匹配
mysql> select name from db3.user where  name in ("adm","sync","mysql","bin");
mysql> select name,uid from db3.user where  uid in (12,70,23);
mysql> select name,shell from db3.user where shell not in ("/bin/bash","/sbin/nologin");
mysql> select  * from db3.user where uid between 10 and 20 ;
	去重显示		
mysql> select  distinct shell  from db3.user;
						练习15分钟到 14：35

	3.2 高级匹配条件
		模糊查询 like
		where 字段名 like  '表达式' ;
			_ 表示1个字符

			% 表示零个或多个字符

mysql> select name from db3.user where  name  like  '___';
mysql> select name from db3.user where  name  like  '____';
mysql> select name from db3.user where  name  like  '%a%';
mysql> select name from db3.user where  name  like  '__%__';

		正则表达式 regexp
		where 字段名  regexp   '正则表达式'
		^  $  .  *  []  |

mysql> select name from db3.user  where name  regexp '^a';
mysql> select name from db3.user  where name  regexp 't$';
mysql> select name from db3.user  where name  regexp '^a|t$';
mysql> select name from db3.user  where name  regexp '^r.*t$';
mysql> insert into  db3.user(name)values("yaya9"),("y8aya"),("ya6ya");
mysql> select name from  db3.user where name regexp '[0-9]';

		四则运算 + - * / %

mysql> alter table db3.user 
    -> add   system  int  default 80 ,
    -> add   mysql   int  default 80 ;

mysql> alter table db3.user 
    -> add  age  tinyint default 19 after name;

mysql> select  * from db3.user where name="root";

mysql> select name,age, 2019 - age  csyf  from db3.user ;

mysql> select name ,uid  from  db3.user where uid%2  =  0 ;
mysql> select name ,uid  from  db3.user where uid%2  !=  0 ;

mysql> select name,uid from db3.user where  uid  <=10;
mysql> update db3.user set  uid=uid+1 where uid  <=10;
		
		() 提高优先级
mysql> select name,system,mysql, system+mysql zfs , (system+mysql)/2 pzf  from db3.user where name="root";
		

	3.3  操作查询结果
		 1 聚集函数 (mysql服务内置对数据做统计的命令)
		avg() min() max() sum() count()

			mysql> select max(uid) from db3.user;
			mysql> select min(uid) from db3.user;
			mysql> select avg(uid) from db3.user;
			mysql> select sum(uid) from db3.user;
			
mysql> select name from  db3.user 
	   where shell not in ("/bin/bash","/sbin/nologin");

mysql> select count(name) from  db3.user 
           where shell not in ("/bin/bash","/sbin/nologin");

mysql> select  * from db3.user;
mysql> select  count(*) from db3.user;

		2 查询结果排序 order by  字段名  asc|desc

mysql> select name , uid  from  db3.user where  uid >= 10  and  uid <= 1000 ;


mysql> select name , uid  from  db3.user 
                where  uid >= 10  and  uid <= 1000  order by  uid;

mysql> select name , uid  from  db3.user
                where  uid >= 10  and  uid <= 1000  order by  uid desc ;

	     3  查询结果分组 group  by 字段名；
mysql> select   shell  from  db3.user;
mysql> select   shell  from  db3.user  group by shell;

mysql> select   shell  from  db3.user where  uid <= 500;
mysql> select   shell  from  db3.user where  uid <= 500 group by shell;

	    4 查询结果过滤 having 条件

mysql> select name  from  db3.user where  shell != "/bin/bash"

mysql> select name  from  db3.user where  shell != "/bin/bash"
	having  name="mysql";

	   5 限制查询结果显示行数 limit

mysql> select  id,name,shell,homedir  from  db3.user where uid <= 15;

mysql> select  id,name,shell,homedir  from  db3.user 
		where uid <= 15 limit 3;

mysql> select  id,name,shell,homedir  from  db3.user 
		where uid <= 15 limit 1;

mysql> select  id,name,shell,homedir  from  db3.user
		where uid <=15  limit 0,3;

mysql> select  id,name,shell,homedir  from  db3.user 
		where uid <=15  limit 3,3;

4、MySQL管理工具
	4.1 安装图形工具phpmyadmin

++++++RDBMS1_day04
	192.168.4.50   192.168.4.51
1、用户授权
	1.1 授权： 添加用户并设置权限
	1.2 命令格式 mysql> grant 
    grant  权限列表  on   库名  to  用户名@”客户端地址” 
    identified  by  “密码” //授权用户密码
    with  grant  option ;    //有授权权限 ,可选项

        1.3  授权库 mysql (授权信息)
		user表    记录已有的授权用户及权限

select host , user from  mysql.user;
show grants for  "mysql.sys"@"localhost";
mysql> show  grants  for  admin2@"localhost";


		db表       记录已有授权用户对数据库的访问权限
mysql> update mysql.db set Delete_priv="N"  where db="db3" and user="admin2" and host="localhost"\G;

mysql> flush privileges;

mysql> show  grants  for  admin2@"localhost"; 

mysql> select  * from  mysql.db  where db="db3" and user="admin2" and host="localhost"\G; 


		tables_priv表       记录已有授权用户对表的访问权限

mysql> select host , db  , user  ,table_name from  mysql.tables_priv;
		
mysql> select  * from  mysql.tables_priv where user="admin"\G;

mysql> show grants for  admin@"192.168.4.%";

		columns_priv表   记录已有授权用户对字段的访问权限
mysql> grant select,update(name , uid ) on  db3.user  to yaya99@"%"
    -> identified by "123qqq...A";

mysql> show grants for  yaya99@"%";

mysql> select  * from  mysql.columns_priv \G;
		
		1.4 删除授权用户
			mysql> drop user yaya99@"%" ;
			mysql> select user ,host from mysql.user;

		1.5 撤销权限 （删除用户的访问权限）
			命令格式：
			mysql> revoke  权限列表  on  库名.表   from    
             用户名@"客户端地址";

		mysql> revoke grant option on  *.* from mydba@"%" ;
		mysql> show  grants  for  mydba@"%" ;
		mysql> revoke  drop ,delete  on *.*  from  mydba@"%" ;
		mysql> show  grants  for  mydba@"%" ;
		mysql> revoke  all  on *.*  from  mydba@"%" ;
		mysql> show  grants  for  mydba@"%" ;

		1.4  恢复root密码   练习时间10分钟到 14：28
]# vim /etc/my.cnf
   [mysqld]
    skip-grant-tables
   :wq
]# systemctl restart mysqld

]# mysql
mysql> select user,host , authentication_string from mysql.user;
mysql> update  mysql.user set  authentication_string=password("aaa123...A")
       where user="root" and host="localhost";

mysql> flush privileges;
mysql> exit

]# vim /etc/my.cnf
    [mysqld]
      #skip-grant-tables
   :wq
]# systemctl restart mysqld
]# mysql -uroot -paaa123...A
mysql> show databases;
		1.5 修改数据库管理员root 用户本机登陆密码
		
[root@host50 ~]# mysqladmin  -uroot -p  password "123456"
Enter password: 	输入旧密码

	     ]# mysql  -uroot -p123456   //使用修改的密码登陆


2、完全备份
	2.1 相关概念
	
	2.2 物理备份与恢复  练习时间6分钟 到 15：01 
	           物理备份 192.168.4.50
]# mkdir /dbbak
]# cp  -r /var/lib/mysql  /dbbak/mysql.bak
]# ls /dbbak/mysql.bak/
]# scp -r /dbbak/mysql.bak  root@192.168.4.51:/root/

	           物理恢复 192.168.4.51
]# systemctl  stop mysqld
]# rm -rf /var/lib/mysql
]# cp -r /root/mysql.bak/  /var/lib/mysql
]# chown  -R mysql:mysql /var/lib/mysql
]# systemctl  start mysqld
]#mysql -uroot -p123qqq...A
mysql> show databases;	


	完全备份 mysqldump 
	]# mysqldump -uroot -p123qqq...A  --all-databases > /dbbak/all.sql
	]# mysqldump -uroot -p123qqq...A  db3 > /dbbak/db3.sql
	]# mysqldump -uroot -p123qqq...A  db3 user > /dbbak/db3_user.sql
	]# mysqldump -uroot -p123qqq...A  -B db3 db4 > /dbbak/twodb.sql

	]# ls /dbbak/*.sql

	]# cat /dbbak/db3.sql
	
	]# scp  /dbbak/twodb.sql  root@192.168.4.51:/root/
	完全恢复 192.168.4.51
	]# mysql -uroot -p123qqq...A
	mysql> drop  database  db3;
	mysql> drop  database  db4;
	mysql> show  databases;
	mysql> exit

	]# mysql -uroot -p123qqq...A <  /root/twodb.sql
	]# mysql -uroot -p123qqq...A
	mysql> show  databases;
	mysql> use db3;
	mysql> show  tables;
	mysql> select count(*) from user;

3、增量备份 (启用mysql服务的binlog日志文件)

	3.1 binlog日志的使用
		1、binlog日志介绍

		2、启用日志
	]# vim /etc/my.cnf
		[mysqld]
		server_id=50
		log-bin
	:wq

	]# systemctl  restart mysqld
	]# cd /var/lib/mysql
	]# ls  *-bin.*
host50-bin.000001  host50-bin.index

		3、手动创建新的日志文件
   ]# systemctl  restart mysqld
   ]# systemctl  restart mysqld

   ]# mysql -uroot -p123qqq...A  -e "show databases"
   ]# mysql -uroot -p123qqq...A  -e "flush logs"

   ]# mysql -uroot -p123qqq...A 
      mysql> flush  logs;
      mysql> flush  logs;

   ]# mysqldump -uroot -p123qqq...A  --flush-logs  db3 > /dbbak/db3.sql

		删除已有的日志文件
mysql> purge  master  logs  to  "host50-bin.000003";

mysql> reset  master ;
		
mysql> show  master status;
	

		4、修改日志记录格式
]# vim /etc/my.cnf
 [mysqld]
  binlog_format="mixed"
:wq

]# systemctl restart  mysqld
]# mysql  -uroot -p123qqq...A
mysql> 
mysql> show  variables like  "binlog_format";
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| binlog_format | MIXED |
+---------------+-------+
1 row in set (0.00 sec)

mysql> reset master;
mysql> show  master status;


		5、查看日志内容		
  108  mysqlbinlog /var/lib/mysql/host50-bin.000001 | grep -i create
  109  mysqlbinlog /var/lib/mysql/host50-bin.000001 | grep -i insert
  110  mysqlbinlog /var/lib/mysql/host50-bin.000001 | grep -i select
  111  mysqlbinlog /var/lib/mysql/host50-bin.000001 | grep -i update
  112  mysqlbinlog /var/lib/mysql/host50-bin.000001 | grep -i delete
  113  mysqlbinlog /var/lib/mysql/host50-bin.000001 | grep -i desc

	3.2 修改日志文件的存储位置及文件命令 练习时间6分钟到 09：14
  115  mkdir /mylog
  116  chown  mysql /mylog
  117  ls -ld /mylog/

  118  vim /etc/my.cnf
	  [mysqld]
		binlog_format="mixed"
		server_id=50
		log-bin=/mylog/db50
	:wq

  119  systemctl  restart mysqld
  120  ls /mylog/db50.*
[root@host50 ~]# mysql -uroot  -p123qqq...A
mysql> show  master status;
mysql> select count(*) from db3.user;
mysql>exit

]# mysqldump  -uroot  -p123qqq...A  db3  > /dbbak/db3.sql
]# scp /dbbak/db3.sql  root@192.168.4.51:/root/

192.168.4.51:
	 ]# mysql  -uroot  -p123qqq...A
	 mysql> show databases;
	 mysql> create database db3; (没有库时创建)
	 mysql> exit;
	 ]# mysql  -uroot  -p123qqq...A  db3 < /root/db3.sql
	 ]# mysql  -uroot  -p123qqq...A
	 mysql> select count(*) from db3.user;

192.168.4.50:
	]# mysql  -uroot  -p123qqq...A
	mysql> show  master status;
insert into db3.user(name,uid)values("dc",201)
insert into db3.user(name,uid)values("dc2",201)
insert into db3.user(name,uid)values("dc3",201)
insert into db3.user(name,uid)values("dc4",201)
insert into db3.user(name,uid)values("dc5",201)
	mysql> show master status;
	mysql> select count(*) from db3.user;

		3.3 日志文件如何区分记录的多条SQL命令
			偏移量
			时间点
[root@host50 ~]# scp  /mylog/db50.000001   root@192.168.4.51:/root/

	3.2 使用binlog日志恢复数据
	     命令格式
	     ]# mysqlbinlog  日志文件名   | mysql -uroot -p密码
	     ]# mysqlbinlog 选项  日志文件名 | mysql -uroot -p密码
		选项 
		--start-position=数字 --stop-position=数字 
--start-datetime=“yyyy-mm-dd hh:mm:ss” --stop-datetime="yyyy-mm-dd hh:mm:ss"
[root@mysql51 ~]# mysqlbinlog  /root/db50.000001 | mysql -uroot -p123qqq...A

[root@mysql51 ~]# mysql -uroot -p123qqq...A
mysql> select  count(*) from  db3.user;
mysql> select name from db3.user where name like  'dc%";

		休息到10：15；
192.168.4.50:
mysql> show master status;
mysql> insert into db3.user(name,uid)values("aa",301);
mysql> insert into db3.user(name,uid)values("aaa",301);
mysql> insert into db3.user(name,uid)values("aaaa",301);
mysql> insert into db3.user(name,uid)values("aaaaa",301);
mysql> insert into db3.user(name,uid)values("aaaaaa",301);
mysql> delete  from  db3.user where  name regexp '^aa.*';
mysql> show master status;

[root@host50 ~]# scp /mylog/db50.000001  root@192.168.4.51:/tmp/


192.168.4.51:
[root@mysql51 ~]# mysqlbinlog --start-position=2232 --stop-position=3656  /tmp/db50.000001  |  mysql -uroot  -p123qqq...A

]# mysql -uroot  -p123qqq...A
mysql> select name from  db3.user where name  regexp   '^aa.*';

		练习到 10：46 

192.168.4.50：
[root@mysql50 ~]# mysqlbinlog --start-position=2232 --stop-position=3656  /tmp/db50.000001  |  mysql -uroot  -p123qqq...A

]# mysql -uroot  -p123qqq...A
mysql> select name  from  db3.user where name  regexp   '^aa.*';

+++++RDBMS1_DAY05 -----数据备份与恢复（percona）
1.percona软件介绍

2 在192.168.4.50 主机安装percona软件

]# scp /linux-soft/03/mysql/libev-4.15-1.el6.rf.x86_64.rpm \
> root@192.168.4.50:/root/

]# scp /linux-soft/03/mysql/percona-xtrabackup-24-2.4.7-1.el7.x86_64.rpm  root@192.168.4.50:/root/

]# rpm -ivh libev-4.15-1.el6.rf.x86_64.rpm 
]# yum -y  install percona-xtrabackup-24-2.4.7-1.el7.x86_64.rpm 
]# rpm -qa  | grep  -i percona
]# rpm -ql percona-xtrabackup-24
]# innobackupex --help
]# man innobackupex

3 使用innobackupex 对数做备份和恢复
	3.1 命令格式
			]# innobackupex  <选项>
	3.2 常用选项
		--user  --password  --no-timestamp --apply-log 
		--copy-back 

	3.3 完全备份与恢复
50 ]#innobackupex  --user root --password 123qqq...A   /allbak --no-timestamp
50 ]# ls  /allbak
50 ]# scp -r  /allbak  root@192.168.4.51:/root/


51 ]# rpm -ivh libev-4.15-1.el6.rf.x86_64.rpm 
51 ]# yum -y  install percona-xtrabackup-24-2.4.7-1.el7.x86_64.rpm 

[root@host51 ~]# systemctl  stop mysqld
[root@host51 ~]# rm -rf /var/lib/mysql/*
[root@host51 ~]# ls /var/lib/mysql


[root@host51 ~]# innobackupex  --apply-log  /root/allbak/
]# cat /root/allbak/xtrabackup_checkpoints 
]# innobackupex  --copy-back  /root/allbak/
]# ls /var/lib/mysql -l
]# chown  -R mysql:mysql /var/lib/mysql

]# systemctl  start mysqld
]# mysql -uroot -p123qqq...A
mysql> show databases ;  select  * from db5.a ; select  * from db5.b;

		时间10分钟 到 15：40 

	3.2 恢复完全备份中的单张表

50]# mysql  -uroot  -p123qqq...A
mysql> use db5;
mysql> show tables;
mysql> select  * from a;
mysql> select  * from b;
mysql> delete from b;
mysql> select  * from b; select  * from a;
mysql> show  tables;

	使用备份文件恢复b表的数据

mysql> alter  table db5.b discard  tablespace; 		
mysql> system ls /var/lib/mysql/db5/b.*
mysql> desc b;
mysql> select  * from  b;


]# innobackupex --apply-log --export  /allbak
]# ls /allbak/db5/


]# cp /allbak/db5/b.{cfg,exp,ibd} /var/lib/mysql/db5/
]# chown mysql:mysql /var/lib/mysql/db5/b.*
]# ls -l /var/lib/mysql/db5/b.*

mysql>  alter  table  db5.b  import  tablespace;

mysql> system rm -rf  /var/lib/mysql/db5/b.cfg 
mysql> system rm -rf  /var/lib/mysql/db5/b.exp

mysql> system ls /var/lib/mysql/db5/b.*
/var/lib/mysql/db5/b.frm  /var/lib/mysql/db5/b.ibd
mysql> 
mysql> desc db5.b;
mysql> select  * from  db5.b;

	3.2 增量备份与恢复
	
	增量备份:备份上次备份后，所有新产生的数据。
		
	首备份数据（完全备份）
[root@host50 ~]# innobackupex --user root --password 123qqq...A  /datafull --no-timestamp

[root@host50 ~]# ls /datafull
[root@host50 ~]# cat /datafull/xtrabackup_checkpoints
	第2次备份  （增量备份）
		select  count(*) from db5.a;
		insert into db5.a values(999);//插入多条
		select  count(*) from db5.a;
[root@host50 ~]# innobackupex --user root --password 123qqq...A \
   --incremental /new2dir  --incremental-basedir=/datafull --no-timestamp

[root@host50 ~]# ls /new2dir
[root@host50 ~]# cat /new2dir/xtrabackup_checkpoints
	第3次备份  （增量备份）  
			mysql> select count(*) from db5.a;
			insert into db5.a values(7777);//插入多条	
			mysql> select count(*) from db5.a;

[root@host50 ~]# innobackupex --user root --password 123qqq...A \
--incremental /new3dir  --incremental-basedir=/new2dir --no-timestamp

[root@host50 ~]# ls /new3dir	
[root@host50 ~]# cat /new3dir/xtrabackup_checkpoints
		5分钟 到16:57

[root@host50 ~]# scp -r /datafull  root@192.168.4.51:/root/
[root@host50 ~]# scp -r /new2dir/  root@192.168.4.51:/root
[root@host50 ~]# scp -r /new3dir/  root@192.168.4.51:/root/

	在192.168.4.51 恢复数据
		步骤如下：
	清空数据库目录
[root@host51 ~]# systemctl  stop  mysqld
[root@host51 ~]# rm  -rf /var/lib/mysql/*
[root@host51 ~]# ls /var/lib/mysql/

	准备恢复数据
[root@host51 ~]# innobackupex  --apply-log  --redo-only  /root/datafull

	合并数据
[root@host51 ~]# innobackupex  --apply-log  --redo-only  /root/datafull \
--incremental-dir=/root/new2dir

[root@host51 ~]# innobackupex  --apply-log  --redo-only  /root/datafull \
--incremental-dir=/root/new3dir

	拷贝数据

[root@host51 ~]# innobackupex  --copy-back /root/datafull/
[root@host51 ~]# chown  -R  mysql:mysql  /var/lib/mysql
       启动服务
[root@host51 ~]# systemctl  start mysqld
[root@host51 ~]# 
[root@host51 ~]# mysql -uroot -p123qqq...A
mysql> show  databases;


[root@host51 ~]# rm  -rf  /root/new2dir/
[root@host51 ~]# rm  -rf  /root/new3dir/

RDBMS1知识点总结：
	数据库服务介绍
	搭建数mysql据库服务器
	数据库服务器的基本使用： 登陆  断开  建表 建库 记录管理
	mysql数据类型：
	修改表结构  mysql键值（index  primary key   复合主键 外键）
	对数据做操作： 数据导入导出 记录的增删改查 匹配条件
	用户授权  root密码  图形工具phpmyadmin
        数据的备份与恢复： 
        物理备份(cp  tar  innobackupex)  逻辑备份(mysqldump   binlog)
实验课程 上午 复习
         下午 练习题 day3-test.txt / grant-test.txt


######################RDBMS2 (day01)###############

++++++RDBMS2_DAY01  
一、MySQL 主从同步
	1.1. 相关概念 ？
	1.2  部署mysql主从同步，配置步骤如下：
		1.2.1 配置主服务器192.168.4.51 （ 时间10分钟到 09：32） 
			]# vim /etc/my.cnf
			   [mysqld]
				server_id=51
				log-bin=master51
			:wq
			]# systemctl restart mysqld
			]# ls /var/lib/mysql/master51*

			]# mysql -uroot -p123qqq...A	
mysql> grant replication slave on  *.* to  repluser@"%" 
       identified  by "123qqq...A";
mysql> show master status;

[root@host51 ~]# mysqldump -uroot  -p123qqq...A  --master-data  db5  > /root/db5.sql
[root@host51 ~]# scp  /root/db5.sql root@192.168.4.52:/tmp/
		1.2.2 配置从服务器192.168.4.52
			1 指定server_id 
				]# vim /etc/my.cnf
   				   [mysqld]
				   server_id=52
				:wq
				]# systemctl  restart mysqld
			2 确保与主服务器数据一致。
]# mysql -uroot -p123qqq...A  -e  "create database db5"
]# mysql -uroot -p123qqq...A  db5 < /tmp/db5.sql 
]# mysql -uroot -p123qqq...A  -e  "select  * from db5.a"
]# mysql -uroot -p123qqq...A  -e  "select  * from db5.b"

		 	3 指定主服务器信息 (时间 15 分钟到 10：45)

[root@host52 ~]# grep  master51 /tmp/db5.sql 
CHANGE MASTER TO MASTER_LOG_FILE='master51.000001', MASTER_LOG_POS=688;
[root@host52 ~]# 

[root@host52 ~]# mysql -uroot -p123qqq...A 
mysql> show  slave status;

mysql> change master to  master_host="192.168.4.51" ,  master_user="repluser" , 
       master_password="123qqq...A" , master_log_file="master51.000001" , 
       master_log_pos=688;

mysql> start  slave  ;

mysql> show  slave status\G;
		Master_Host: 192.168.4.51
		Slave_IO_Running: Yes
            	Slave_SQL_Running: Yes	
	
	相关文件 
		master.info  relay-log.info   
                主机名-relay-bin.000001
		主机名-relay-bin.index

	把从服务器恢复为独立的数据库服器
	52]# cd /var/lib/mysql/
	52]# rm  -rf  master.info  relay-log.info
	52]# rm -rf  *-relay-bin*
        52]# systemctl restart mysqld

	重新配置为51的从服务器
	51]# mysql> show master status;

	52 mysql> change master to  .....  ;
	52 mysql> start slave;
	52 mysql> show slave status\G;

	时间10分钟 到 11：53 	

	1.3 测试主从同步配置
		1.3.1 在主服务器51 添加连接用户
		mysql> grant  all on  db5.*  to yaya99@"%" identified by "123qqq...A";

		1.3.2 在客户端50主机，连接主服务器访问数据
[root@host50 ~]# mysql -h192.168.4.51 -uyaya99  -p123qqq...A
mysql> create table db5.c ( id int);
mysql> insert into  db5.c values(999);
mysql> insert into  db5.c values(999);
mysql> update db5.a set id=1001;

52]# mysql -uroot -p123qqq...A -e "select  * from  db5.c;"
52]# mysql -uroot -p123qqq...A -e "select  * from  db5.a;"

二、主从同步模式
	2.1 主从同步结构类型
		一主一从
		一主多从
		主从从
		主主结构

	2.2 配置一主多从结构 
		要求：把数据库服务器53 也配置为51的从服务器。

		53]# vim /etc/my.cnf
		     [mysqld]
			server_id=53
		  :wq
		53]# systemctl restart mysqld

	51]#mysqldump -uroot -p123qqq...A --master-data  db5  > /root/db5.sql
	51]# scp  /root/db5.sql   root@192.168.4.53:/tmp/


		53]# mysql -uroot -p123qqq...A -e  "create database db5"
  		53]# mysql -uroot -p123qqq...A db5 < /tmp/db5.sql

[root@host53 ~]# grep master51  /tmp/db5.sql 
CHANGE MASTER TO MASTER_LOG_FILE='master51.000001', MASTER_LOG_POS=2257;


[root@host53 ~]# mysql  -h192.168.4.51 -urepluser -p123qqq...A
mysql> exit

[root@host53 ~]# mysql -uroot -p123qqq...A
mysql> show slave status;
Empty set (0.00 sec)

mysql> change  master to master_host="192.168.4.51" , master_user="repluser" , master_password="123qqq...A" , master_log_file="master51.000001" , master_log_pos=2257 ;

mysql> start slave ;
	    Master_Host: 192.168.4.51
	    Slave_IO_Running: Yes
            Slave_SQL_Running: Yes

	测试配置
		客户端50 连接主服务器51 访问数据
[root@host50 ~]# mysql -h192.168.4.51 -uyaya99  -p123qqq...A
insert into  db5.c values(3232);
insert into  db5.c values(3232);
insert into  db5.c values(3232);
select * from  db5.c where id=3232;

		在从服务器53本机查看数据（能够看到同样的操作）

[root@host53 ~]# mysql -uroot -p123qqq...A -e "select * from  db5.c where id=3232;"
		时间到 15：03 
		休息到 15：20 














 
	2.3 配置主从从结构
192.168.4.53
  	]# systemctl  stop mysqld
  	]# cd /var/lib/mysql
  	]# rm -rf master.info 
  	]# rm -rf relay-log.info 
  	]#  rm -rf  *-relay-bin*
  	]# vim /etc/my.cnf
		#server_id
           :wq

  	]# systemctl  start mysqld
            mysql -uroot -p123qqq...A
            mysql> drop database db5;
	    mysql> exit ;

	   配置主服务器53             时间7分钟 到 15：42 
		]# vim /etc/my.cnf
		    [mysqld]
			server_id=53
			log-bin=db53
		:wq
		]# systemctl restart  mysqld
		]# ls /var/lib/mysql/db53*

		]# mysql -uroot -p123qqq...A
		mysql> grant replication slave  on  *.*  to repluser@"%" identified by "123qqq...A";

		mysql> show master status;
+-------------+----------+--------------+------------------+-------------------+
| File        | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set |
+-------------+----------+--------------+------------------+-------------------+
| db53.000001 |      441 |              |                  |                   |
+-------------+----------+--------------+------------------+-------------------+
1 row in set (0.00 sec)

mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.00 sec)
	配置从服务器54
		]# vim /etc/my.cnf
			[mysqld]
			server_id=54
			log-bin=db54
			log_slave_updates
		:wq
		]# systemctl  restart mysqld

		[root@host54 ~]# ls /var/lib/mysql/db54*
		/var/lib/mysql/db54.000001  /var/lib/mysql/db54.index

		[root@host54 ~]# mysql -uroot -p123qqq...A
		mysql> 
mysql> grant replication slave  on  *.*  to  repluser@"%" identified by "123qqq...A";

mysql> show master status;
+-------------+----------+--------------+------------------+-------------------+
| File        | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set |
+-------------+----------+--------------+------------------+-------------------+
| db54.000001 |      441 |              |                  |                   |
+-------------+----------+--------------+------------------+-------------------+
			时间 5 分钟 到 16：08 

		mysql>  change master to  master_host="192.168.4.53" , 
                     master_user="repluser" , master_password="123qqq...A" , 
		master_log_file="db53.000001" , master_log_pos=441 ;

		mysql> start slave;
		mysql> show slave status\G;
			 Master_Host: 192.168.4.53
 			Slave_IO_Running: Yes
                	Slave_SQL_Running: Yes

	配置从服务器55
		]# vim /etc/my.cnf
			[mysqld]
			server_id=55
		:wq
		]# systemctl restart mysqld

		]# mysql -uroot -p123qqq...A
mysql> change master to  master_host="192.168.4.54" ,master_user="repluser" ,
     master_password="123qqq...A" , master_log_file="db54.000001" , 
    master_log_pos=441;

mysql> start slave;
Query OK, 0 rows affected (0.00 sec)

mysql> 
mysql> exit
Bye
[root@host55 ~]# mysql -uroot -p123qqq...A -e  "show slave status\G" | grep 192.168.4.54
mysql: [Warning] Using a password on the command line interface can be insecure.
                  Master_Host: 192.168.4.54
[root@host55 ~]# 
[root@host55 ~]# mysql -uroot -p123qqq...A -e  "show slave status\G" | grep -i yes
mysql: [Warning] Using a password on the command line interface can be insecure.
             Slave_IO_Running: Yes
            Slave_SQL_Running: Yes
[root@host55 ~]# 
		
		测试配置
			在主服务器53 本机创建新库 、 表  、记录
[root@host53 mysql]# mysql -uroot -p123qqq...A -e "create database db6"
mysql: [Warning] Using a password on the command line interface can be insecure.
[root@host53 mysql]# 
[root@host53 mysql]# mysql -uroot -p123qqq...A -e "create table db6.a(id int)"
mysql: [Warning] Using a password on the command line interface can be insecure.
[root@host53 mysql]# 
[root@host53 mysql]# 
[root@host53 mysql]# mysql -uroot -p123qqq...A -e "insert into db6.a values (99)"
mysql: [Warning] Using a password on the command line interface can be insecure.
[root@host53 mysql]# 
[root@host53 mysql]# 
[root@host53 mysql]# mysql -uroot -p123qqq...A -e "select  * from db6.a"
mysql: [Warning] Using a password on the command line interface can be insecure.
+------+
| id   |
+------+
|   99 |
+------+
[root@host53 mysql]# 

			在从服务器54 和 55 主机可以查看到同样的数据。
[root@host54 mysql]# mysql -uroot -p123qqq...A -e "select  * from db6.a"
mysql: [Warning] Using a password on the command line interface can be insecure.
+------+
| id   |
+------+
|   99 |
+------+

[root@host54 mysql]# mysql -uroot -p123qqq...A -e "select  * from db6.a"
mysql: [Warning] Using a password on the command line interface can be insecure.
+------+
| id   |
+------+
|   99 |
+------+
[root@host54 mysql]# mysql -uroot -p123qqq...A -e "select  * from db6.a"
mysql: [Warning] Using a password on the command line interface can be insecure.
+------+
| id   |
+------+
|   99 |
+------+

	2.4 主从同步复制模式
		2.4.1 主从同步复制模式介绍
			1 异步复制模式 （默认）
			2 全同步复制模式
			3 半同步复制模式

		2.4.2 配置半同步复制模式
			命令行配置立即生效

1 查看是否允许动态加载模块(默认允许)
mysql> show  variables  like  'have_dynamic_loading';
+----------------------+-------+
| Variable_name        | Value |
+----------------------+-------+
| have_dynamic_loading | YES   |
+----------------------+-------+
2 安装模块
mysql>  install  plugin  rpl_semi_sync_master   SONAME   "semisync_master.so";
mysql>  install  plugin  rpl_semi_sync_slave    SONAME   "semisync_slave.so";
3 查看模块安装状态  
 mysql> select  PLUGIN_NAME , PLUGIN_STATUS from  information_schema.plugins 
        where PLUGIN_NAME  like '%semi%'; 
+----------------------+---------------+
| PLUGIN_NAME          | PLUGIN_STATUS |
+----------------------+---------------+
| rpl_semi_sync_master | ACTIVE        |
| rpl_semi_sync_slave  | ACTIVE        |
+----------------------+---------------+
4 启用模块
mysql> set  global rpl_semi_sync_master_enabled=1;
mysql> set  global rpl_semi_sync_slave_enabled=1;  
5 查看模块启用状态
mysql> show  variables  like  "rpl_semi_sync_%_enabled";
+------------------------------+-------+
| Variable_name                | Value |
+------------------------------+-------+
| rpl_semi_sync_master_enabled | ON    |
| rpl_semi_sync_slave_enabled  | ON    |
+------------------------------+-------+

			永久配置vim /etc/my.cnf
		]# vim /etc/my.cnf
			[mysqld]
plugin-load="rpl_semi_sync_master=semisync_master.so;rpl_semi_sync_slave=semisync_slave.so"

rpl_semi_sync_master_enabled=1
rpl_semi_sync_slave_enabled=1
:wq
	       ]# systemctl restart mysqld
	     
[root@host54 ~]# mysql -uroot  -p123qqq...A
mysql> 
mysql>  select  PLUGIN_NAME , PLUGIN_STATUS from  information_schema.plugins
    ->  where PLUGIN_NAME  like '%semi%';
+----------------------+---------------+
| PLUGIN_NAME          | PLUGIN_STATUS |
+----------------------+---------------+
| rpl_semi_sync_master | ACTIVE        |
| rpl_semi_sync_slave  | ACTIVE        |
+----------------------+---------------+
2 rows in set (0.00 sec)

mysql> show  variables  like  "rpl_semi_sync_%_enabled";
+------------------------------+-------+
| Variable_name                | Value |
+------------------------------+-------+
| rpl_semi_sync_master_enabled | ON    |
| rpl_semi_sync_slave_enabled  | ON    |
+------------------------------+-------+
2 rows in set (0.00 sec)

mysql>

#####################RDBMS2_DAY02###############
一、数据读写分离
	1.1  相关概念
	1.2  配置读写分离服务
		1.2.1 配置 mysql 主从同步结构
		1.2.2 配置读写分离开服务57
			1 安装软件maxscale
			   
			2 编辑主配置文件
			]# cp /etc/maxscale.cnf  /tmp/

ot@host57 ~]# cat /etc/maxscale.cnf


[maxscale]
threads=auto


[server1]
type=server
address=192.168.4.51
port=3306
protocol=MySQLBackend

[server2]
type=server
address=192.168.4.52
port=3306
protocol=MySQLBackend

[MySQL Monitor]
type=monitor
module=mysqlmon
servers=server1, server2
user=maxscalemon
passwd=123qqq...A
monitor_interval=10000





[Read-Write Service]
type=service
router=readwritesplit
servers=server1, server2
user=maxscaleroute
passwd=123qqq...A
max_slave_connections=100%


[MaxAdmin Service]
type=service
router=cli



[Read-Write Listener]
type=listener
service=Read-Write Service
protocol=MySQLClient
port=4006

[MaxAdmin Listener]
type=listener
service=MaxAdmin Service
protocol=maxscaled
socket=default
port=4016
[root@host57 ~]# 

		1.3 配置数据库服务器 （ 时间5分钟 到 10：31 ）
			1.3.1 添加监控用户maxscalemon   123qqq...A
			1.3.2 添加路由用户maxscaleroute 123qqq...A

		 主服务器添加
mysql> grant   replication slave, replication client on  *.*  to 
    -> maxscalemon@"%" identified  by  "123qqq...A";

mysql> grant  select  on  mysql.* to  maxscaleroute@"%"
    -> identified  by  "123qqq...A";

	  	 从服务器查看
mysql> select  user from mysql.user where user like 'maxscale%';
	
	    1.4 启动maxscale服务
[root@host57 ~]# maxscale  -f /etc/maxscale.cnf
[root@host57 ~]# killall  -9  maxscale  停止服务的命令


	   1.5 查看服务信息
[root@host57 ~]# ps -C  maxscale
  PID TTY          TIME CMD
 1111 ?        00:00:00 maxscale
[root@host57 ~]# 
[root@host57 ~]# netstat -utnlp  | grep maxscale
tcp6       0      0 :::4006                 :::*                    LISTEN      1111/maxscale       
tcp6       0      0 :::4016                 :::*                    LISTEN      1111/maxscale       
[root@host57 ~]# 

	1.6 日志文件 (记录服务启动和报错信息)
[root@host57 ~]# ls /var/log/maxscale/
maxscale.log
[root@host57 ~]# 	
		
		排错时间10分钟 到 11：00
	1.7  访问管理服务查看监控信息
[root@host57 ~]# maxadmin  -uadmin  -pmariadb -P4016

MaxScale> list servers
Servers.
-------------------+-----------------+-------+-------------+--------------------
Server             | Address         | Port  | Connections | Status              
-------------------+-----------------+-------+-------------+--------------------
server1            | 192.168.4.51    |  3306 |           0 | Master, Running
server2            | 192.168.4.52    |  3306 |           0 | Slave, Running
-------------------+-----------------+-------+-------------+--------------------
MaxScale> 

MaxScale> exit 

		1.8 测试配置
			1.8.1 在主服务器添加访问数据的连接用户
[root@host51 ~]# mysql -uroot -p123qqq...A
mysql> create database db7;
mysql> grant all  on  db7.*  to yaya66@"%" identified by "123qqq...A";
mysql> 

[root@host52 ~]# mysql -uroot -p123qqq...A -e "select user from mysql.user"
[root@host52 ~]# mysql -uroot -p123qqq...A -e "show databases"

			1.8.2 客户端50连接读写分离服务器57 ，访问数据
[root@host50 ~]# ping  -c  2  192.168.4.57
[root@host50 ~]# which  mysql
[root@host50 ~]# mysql -h192.168.4.57 -P4006  -uyaya66  -p123qqq...A
mysql> show  grants;
mysql> use db7;
mysql> show tables;
mysql> create table db7.a(id int);
mysql> insert into db7.a values(101);
mysql> select  * from db7.a;
		      1.8.3 验证57服务器的功能
				1  在从服务器本机向db7.a 表插入记录
[root@host52 ~]# mysql -uroot -p123qqq...A  -e  "insert into db7.a values(52)"
[root@host52 ~]# mysql -uroot -p123qqq...A  -e  "select  * from db7.a"
+------+
| id   |
+------+
|  101 |
|   52 |
+------+
				2  在主服务器本机查看db7.a表记录
[root@host51 ~]# mysql -uroot -p123qqq...A  -e  "select  * from db7.a"
+------+
| id   |
+------+
|  101 |
+------+
				3 客户端50 连接57 查看数据
[root@host50 ~]# mysql -h192.168.4.57 -P4006  -uyaya66  -p123qqq...A
mysql> select  * from db7.a;
+------+
| id   |
+------+
|  101 |
|   52 |
+------+
2 rows in set (0.00 sec)

mysql> 

二、mysql多实例
	2.1  相关概念 ？
	2.2 配置mysql多实例
]# scp /linux-soft/03/mysql/mysql-5.7.20-linux-glibc2.12-x86_64.tar.gz   root@192.168.4.57:/root/
	
		安装软件 (3分钟到 14：15)
[root@host57 ~]# tar -zxvf  mysql-5.7.20-linux-glibc2.12-x86_64.tar.gz

[root@host57 ~]# mv mysql-5.7.20-linux-glibc2.12-x86_64  /usr/local/mysql
[root@host57 ~]# 
[root@host57 ~]# cd /usr/local/mysql/

[root@host57 mysql]# ls
bin  COPYING  docs  include  lib  man  README  share  support-files
[root@host57 mysql]# 

		修改配置文件
		]# mv /etc/my.cnf /root/
		]# vim  /etc/my.cnf
			[mysqld_multi]
			mysqld = /usr/local/mysql/bin/mysqld_safe 
			mysqladmin = /usr/local/mysql/bin/mysqladmin 
			user = root 	
		
			[mysqld1]
			datadir=/dir1
			port=3307
			log-error=/dir1/mysql1.log
			pid-file=/dir1/mysql1.pid
			socket=/dir1/mysql1.sock
		
			[mysqld2]
			datadir=/dir2
			port=3308
			log-error=/dir2/mysql2.log
			pid-file=/dir2/mysql2.pid
			socket=/dir2/mysql2.sock
	:wq

	创建数据库目录
	]# mkdir /dir1
	]# mkdir /dir2

	启动服务
	
	[root@host57 ~]# vim /etc/profile
		export  PATH=/usr/local/mysql/bin:$PATH
	:wq

	[root@host57 ~]#  source  /etc/profile

	[root@host57 ~]#  echo $PATH
/usr/local/mysql/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin

	 [root@host57 ~]# useradd   mysql

	 [root@mysql57 ~]# mysqld_multi  start  1
Installing new database in /dir1

2019-07-13T07:24:49.137075Z 0 [Warning] TIMESTAMP with implicit DEFAULT value is deprecated. Please use --explicit_defaults_for_timestamp server option (see documentation for more details).
2019-07-13T07:24:50.710158Z 0 [Warning] InnoDB: New log files created, LSN=45790
2019-07-13T07:24:51.107656Z 0 [Warning] InnoDB: Creating foreign key constraint system tables.
2019-07-13T07:24:51.227532Z 0 [Warning] No existing UUID has been found, so we assume that this is the first time that this server has been started. Generating a new UUID: 4d70db2c-a53f-11e9-94d7-525400044256.
2019-07-13T07:24:51.251404Z 0 [Warning] Gtid table is not ready to be used. Table 'mysql.gtid_executed' cannot be opened.
2019-07-13T07:24:51.251959Z 1 [Note] A temporary password is generated for root@localhost: NyiDw,U=x8=7
[root@mysql57 ~]# 

[root@mysql57 ~]# ls /dir1
auto.cnf        ib_logfile0  mysql       mysql1.sock         sys
ib_buffer_pool  ib_logfile1  mysql1.log  mysql1.sock.lock
ibdata1         ibtmp1       mysql1.pid  performance_schema
[root@mysql57 ~]#

[root@mysql57 ~]# netstat  -utnlp  | grep  :3307
tcp6       0      0 :::3307                 :::*                    LISTEN      1602/mysqld         
[root@mysql57 ~]# 

	使用初始密码登陆实例1 服务
[root@mysql57 ~]# mysql -uroot -p'NyiDw,U=x8=7' -S /dir1/mysql1.sock

mysql> alter  user  root@"localhost" identified by "123456";
mysql> exit

[root@mysql57 ~]# mysql -uroot -p123456 -S /dir1/mysql1.sock

mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
mysql> exit

		[root@mysql57 ~]# mysqld_multi  start  2
		[root@mysql57 ~]# ls /dir2
		[root@mysql57 ~]# mysql -uroot -p‘密码’ -S /dir2/mysql2.sock
		mysql> alter user  root@"localhost" identified by "123456";
		mysql> exit ;

		[root@mysql57 ~]# mysql -uroot -p123456 -S /dir2/mysql2.sock
		mysql> show databases;
		mysql> exit ;
		
		
[root@mysql57 ~]# netstat -utnlp  | grep -i mysqld
tcp6       0      0 :::3307                 :::*                    LISTEN      1602/mysqld         
tcp6       0      0 :::3308                 :::*                    LISTEN      1826/mysqld         
[root@mysql57 ~]#

[root@mysql57 ~]# mysql -uroot -p123456 -S /dir2/mysql2.sock
mysql> create database gamedb;
mysql> create table gamedb.a(id int);
mysql> insert into gamedb.a values(8888);
mysql> select  * from gamedb.a;
+------+
| id   |
+------+
| 8888 |
+------+
mysql> exit
[root@mysql57 ~]# ls /dir2
[root@mysql57 ~]# ls /dir2/gamedb/

	停止服务
	
[root@mysql57 ~]# netstat -utnlp  | grep  mysqld
tcp6       0      0 :::3307                 :::*                    LISTEN      1602/mysqld         
tcp6       0      0 :::3308                 :::*                    LISTEN      1826/mysqld         
[root@mysql57 ~]# 
[root@mysql57 ~]# mysqld_multi  --user=root --password=123456  stop 2
[root@mysql57 ~]# 
[root@mysql57 ~]# netstat -utnlp  | grep  mysqld
tcp6       0      0 :::3307                 :::*                    LISTEN      1602/mysqld         
[root@mysql57 ~]# ls /dir2
auto.cnf  ib_buffer_pool  ib_logfile0  mysql       performance_schema
gamedb    ibdata1         ib_logfile1  mysql2.log  sys
[root@mysql57 ~]#

	休息到 16：15 


[root@mysql57 ~]# mysqld_multi start 2
[root@mysql57 ~]# 
[root@mysql57 ~]# netstat -utnlp  | grep  mysqld
tcp6       0      0 :::3308                 :::*   LISTEN      2120/mysqld         
[root@mysql57 ~]# 
[root@mysql57 ~]# mysql -uroot -p123456 -S /dir2/mysql2.sock

mysql> grant all on db6.* to  yaya66@"%"  identified by "123456";
mysql> exit

[root@mysql50 ~]# mysql -h192.168.4.57 -P3308 -uyaya66 -p123456
mysql> create database db6;
mysql> create table db6.a(id int);
mysql> insert into db6.a values(777);
mysql> select  * from db6.a;
mysql> 

	启用多实例服务2 的binlog日志
		]# vim /etc/my.cnf
			[mysqld2]
			server_id=2
			log-bin=mysqld2
		:wq
	
[root@mysql57 ~]# mysqld_multi  --user=root --password=123456 stop 2
[root@mysql57 ~]# netstat -utnlp  | grep  :3308
		
[root@mysql57 ~]# mysqld_multi  start 2
[root@mysql57 ~]# 
[root@mysql57 ~]# netstat -utnlp  | grep  :3308
tcp6       0      0 :::3308       :::*         LISTEN      2547/mysqld         
[root@mysql57 ~]# ls /dir2/mysqld2*
/dir2/mysqld2.000001  /dir2/mysqld2.index
[root@mysql57 ~]# 
[root@mysql57 ~]# mysql -uroot -p123456 -S /dir2/mysql2.sock
mysql> show master status;
+----------------+----------+--------------+------------------+-------------------+
| File           | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set |
+----------------+----------+--------------+------------------+-------------------+
| mysqld2.000001 |      154 |              |                  |                   |
+----------------+----------+--------------+------------------+-------------------+

		在主机57上添加多实例服务编号3 ，具体配置如下： 20分钟到 17：20 
			1 修改配置文件

			2 启动实例3服务
			
			3 使用初始密码登陆，并修改登陆密码

			4 配置允许客户端50 使用yaya666 用户 密码 654321 连接实例3 服务，对bbsdb库有完全权限

			5 客户端50 连接实例3 服务，访问数据 

			6 停止实例3 服务

##############RDBMS2_day03_数据分片
1 相关概念？
		休息到 10：00

2 配置mycat服务器

	2.1 部署服务运行环境JDK
[root@mycat56 ~]# yum  -y  install java-1.8.0-openjdk
[root@mycat56 ~]# which  java
/usr/bin/java
[root@mycat56 ~]# 

[root@mycat56 ~]# java -version
openjdk version "1.8.0_161"
OpenJDK Runtime Environment (build 1.8.0_161-b14)
OpenJDK 64-Bit Server VM (build 25.161-b14, mixed mode)
[root@mycat56 ~]# 

	2.2 安装mycat软件
[root@mycat56 ~]# tar -zxvf Mycat-server-1.6-RELEASE-20161028204710-linux.tar.gz 
[root@mycat56 ~]# mv mycat /usr/local/
[root@mycat56 ~]# 
[root@mycat56 ~]# ls /usr/local/mycat/
bin  catlet  conf  lib  logs  version.txt
[root@mycat56 ~]#
 
       2.3 配置文件解析


       2.4 配置mycat服务
		2.4.1 创建连接用户
			
[root@mycat56 mycat]# vim /usr/local/mycat/conf/server.xml (使用默认配置)


	        2.4.2 配置数据分片
[root@mycat56 mycat]# cp /usr/local/mycat/conf/schema.xml  /root/
[root@mycat56 conf]# wc -l schema.xml 
77 schema.xml
[root@mycat56 conf]# 

[root@mycat56 conf]# sed -i  '56,77d' schema.xml
[root@mycat56 conf]# sed -i  '16,18d' schema.xml 
[root@mycat56 conf]# sed -i  '36,39d' schema.xml 

	[root@mycat56 conf]# vim schema.xml
		配置文件分为3部分
		<schema> …… </schema> 定义数据分片存储的表

		<dataNode 选项=值,…… /> 定义数据库服务器的主机名

		<datahost 选项=值,…>……</datahost> 定义主机名的ip地址

	2.4.3 配置数据库服务器
		1 创建存储数据的库
[root@host53 ~]# mysql -uroot -p123qqq...A -e  "create database db1";
[root@host54 ~]# mysql -uroot -p123qqq...A -e  "create database db2";
[root@host55 ~]# mysql -uroot -p123qqq...A -e  "create database db3";

		2 授权mycat服务连接用户admin

[root@host53 ~]#mysql -uroot -p123qqq...A -e  'grant all on  *.* to admin@"%" identified by "123qqq...A"';

[root@host54 ~]# mysql -uroot -p123qqq...A -e  'grant all on  *.* to admin@"%" identified by "123qqq...A"';

[root@host55 ~]# mysql -uroot -p123qqq...A -e  'grant all on  *.* to admin@"%" identified by "123qqq...A"';
		
		2.4.4 启动mycat服务
			1 测试数据库服务器的授权用户admin
			
   60  which  mysql
   61  yum -y  install mariadb
   62  mysql -h192.168.4.53 -uadmin -p123qqq...A
   63  mysql -h192.168.4.54 -uadmin -p123qqq...A
   64  mysql -h192.168.4.55 -uadmin -p123qqq...A

			2 启动mycat服务

[root@mycat56 ~]# netstat  -utnlp   | grep  :8066
[root@mycat56 ~]# 

init_zk_data.sh  rehash.sh  wrapper-linux-ppc-64  wrapper-linux-x86-64
[root@mycat56 ~]# 

[root@mycat56 ~]# /usr/local/mycat/bin/mycat  --help
Usage: /usr/local/mycat/bin/mycat { console | start | stop | restart | status | dump }
[root@mycat56 ~]# 

[root@mycat56 ~]# 
[root@mycat56 ~]# /usr/local/mycat/bin/mycat  start
Starting Mycat-server...
[root@mycat56 ~]# 
[root@mycat56 ~]# netstat  -utnlp   | grep  :8066
tcp6       0      0 :::8066                 :::*                    LISTEN      23588/java          
[root@mycat56 ~]# ls /usr/local/mycat/logs/
mycat.log  mycat.pid  wrapper.log
[root@mycat56 ~]# 

	2.4.5 在客户端测试mycat 服务

[root@client50 ~]# mysql -h192.168.4.56  -P8066  -uroot -p123456
mysql> show databases;
+----------+
| DATABASE |
+----------+
| TESTDB   |
+----------+
1 row in set (0.01 sec)
mysql> 
mysql> use TESTDB;
mysql> show tables;
+------------------+
| Tables in TESTDB |
+------------------+
| company          |
| customer         |
| customer_addr    |
| employee         |
| goods            |
| hotnews          |
| orders           |
| order_items      |
| travelrecord     |
+------------------+
9 rows in set (0.00 sec)
ql> desc hotnews;
ERROR 1146 (42S02): Table 'db1.hotnews' doesn't exist
mysql>

	2.4.6 分片规则 sharding-by-intfile （枚举法）

]# vim schema.xml
<table name="employee" primaryKey="ID" dataNode="dn1,dn2,dn3"
                           rule="sharding-by-intfile" />

]# vim rule.xml

	<tableRule name="sharding-by-intfile">
                <rule>
                        <columns>sharding_id</columns>
                        <algorithm>hash-int</algorithm>
                </rule>
        </tableRule>

	<function name="hash-int"
                class="io.mycat.route.function.PartitionByFileMap">
                <property name="mapFile">partition-hash-int.txt</property>
	</function>

]# vim  /usr/local/mycat/conf/partition-hash-int.txt
	10000=0
	10010=1
	10020=2
:wq


]# /usr/local/mycat/bin/mycat  stop
]# /usr/local/mycat/bin/mycat  start

		成都中心 掉线了  休息到 15：05 



	2.4.7 根据sharding-by-intfile 规则建表
]# mysql -h192.168.4.56  -P8066 -uroot  -p123456
use TESTDB
create  table employee (
	ID int  primary key  auto_increment,
	sharding_id int,
	name  char(15) , tel char(11)
 );

mysql> desc employee;
+-------------+----------+------+-----+---------+----------------+
| Field       | Type     | Null | Key | Default | Extra          |
+-------------+----------+------+-----+---------+----------------+
| ID          | int(11)  | NO   | PRI | NULL    | auto_increment |
| sharding_id | int(11)  | YES  |     | NULL    |                |
| name        | char(15) | YES  |     | NULL    |                |
| tel         | char(11) | YES  |     | NULL    |                |
+-------------+----------+------+-----+---------+----------------+
4 rows in set (0.02 sec)

	在分片服务器查看创建的表
[root@host53 ~]# mysql -uroot -p123qqq...A -e  "desc db1.employee"
[root@host54 ~]# mysql -uroot -p123qqq...A -e  "desc db2.employee"
[root@host55 ~]# mysql -uroot -p123qqq...A -e  "desc db3.employee"
		连接分片服务器 插入记录   练习到 15:35 
[root@client50 ~]# mysql -h192.168.4.56  -P8066  -uroot -p123456
mysql> use TESTDB;
mysql> insert into employee(sharding_id, name, tel) values(10000,"bob","8866");
mysql> insert into employee(sharding_id, name, tel) values(10010,"tom","7766");
mysql> insert into employee(sharding_id, name, tel) values(10020,"jim","5566");
mysql> insert into employee(sharding_id, name, tel) values(10020,"jim2","5566");
mysql> insert into employee(sharding_id, name, tel) values(10020,"jim3","5566");
mysql> insert into employee(sharding_id, name, tel) values(10020,"jim4","5566");
mysql> select  * from employee;
+----+-------------+------+------+
| ID | sharding_id | name | tel  |
+----+-------------+------+------+
|  1 |       10010 | tom  | 7766 |
|  1 |       10000 | bob  | 8866 |
|  1 |       10020 | jim  | 5566 |
|  2 |       10020 | jim2 | 5566 |
|  3 |       10020 | jim3 | 5566 |
|  4 |       10020 | jim4 | 5566 |
+----+-------------+------+------+
6 rows in set (0.08 sec)
		在分片服务器本机查看数据
[root@host53 ~]# mysql -uroot -p123qqq...A -e  "select  * from db1.employee"
[root@host54 ~]# mysql -uroot -p123qqq...A -e  "select  * from db2.employee"
[root@host55 ~]# mysql -uroot -p123qqq...A -e  "select  * from db3.employee"


	2.4.7 分片规则 mod-long （求模法）

]# vim schema.xml
 <table name="hotnews"  dataNode="dn1,dn2,dn3" rule="mod-long" /> 删除主键和自增长
:wq

]# vim rule.xml
	  <tableRule name="mod-long">
                <rule>
                        <columns>id</columns>    求模字段名
                        <algorithm>mod-long</algorithm>
                </rule>
           </tableRule>


  	<function name="mod-long" class="io.mycat.route.function.PartitionByMod">
                <!-- how many data nodes -->
                <property name="count">3</property> 求模数字
        </function>
:wq

]# /usr/local/mycat/bin/mycat  stop
]# /usr/local/mycat/bin/mycat  start

	客户端连接分片服务器，建表 、存储数据
]# mysql  -h192.168.4.56 -P8066  -uroot -p123456
mysql> use  TESTDB;
mysql> create table hotnews(
    -> id  int ,
    -> title  char(50),
    -> comment char(200),
    -> worker char(10)
    -> );
Query OK, 0 rows affected (0.52 sec)
mysql> insert into hotnews(id,title,comment,worker)
    -> values
    -> (7,"linux","linux web","nb"),
    -> (3,"shell","linux script","wk"),
    -> (11,"ope","vpn","dmy");
mysql> select  * from hotnews;
+------+-------+--------------+--------+
| id   | title | comment      | worker |
+------+-------+--------------+--------+
|    3 | shell | linux script | wk     |
|   11 | ope   | vpn          | dmy    |
|    7 | linux | linux web    | nb     |
+------+-------+--------------+--------+
3 rows in set (0.06 sec)
mysql> insert into hotnews(id,title,comment,worker)
values
(6,"a","a","a"),
(9,"b"，"b","b");
 

	在数据库服务器本机查看表记录
[root@host53 ~]# mysql -uroot -p123qqq...A -e  "select  * from db1.hotnews"
[root@host54 ~]# mysql -uroot -p123qqq...A -e  "select  * from db2.hotnews"
[root@host55 ~]# mysql -uroot -p123qqq...A -e  "select  * from db3.hotnews"


	对表数据不做分片存储
]# vim schema.xml
<table name="company" primaryKey="ID" type="global" dataNode="dn1,dn2,dn3" />

:wq

[root@client50 ~]# mysql -h192.168.4.56  -P8066  -uroot -p123456
mysql> use TESTDB;
mysql> create table company(
    -> id int primary key,
    -> cname  char(15), addr  char(20), epnum int );

mysql> insert into company(id ,cname,addr,epnum)values(1,"tarena","bj",15000);
mysql> insert into company(id ,cname,addr,epnum) values (2,"sina","bj",25000);
mysql> insert into company(id ,cname,addr,epnum) values (3,"babab","hz",30000);
mysql> select  * from company;
+----+--------+------+-------+
| id | cname  | addr | epnum |
+----+--------+------+-------+
|  1 | tarena | bj   | 15000 |
|  2 | sina   | bj   | 25000 |
|  3 | babab  | hz   | 30000 |
+----+--------+------+-------+

[root@host53 ~]# mysql -uroot -p123qqq...A -e  "select  * from db1.company"
[root@host53 ~]# mysql -uroot -p123qqq...A -e  "select  * from db2.company"
[root@host53 ~]# mysql -uroot -p123qqq...A -e  "select  * from db3.company"

	2.4.8 、在mycat服务器上，添加新库、新表
		1 添加新库
[root@mycat56 conf]# vim server.xml 
<user name="root">
                <property name="password">123456</property>
                <property name="schemas">TESTDB,GAMEDB</property>

:wq

		2 添加新表
[root@mycat56 conf]# vim schema.xml
<mycat:schema xmlns:mycat="http://io.mycat/">
        <schema name="GAMEDB" checkSQLschema="false" sqlMaxLimit="100">
                <table name="user" dataNode="dn1,dn2,dn3" rule="mod-long"  />
                <table name="stuinfo" dataNode="dn1,dn2,dn3" rule="sharding-by-intfile" />
        </schema>
:wq
		3 重启mycat服务

[root@mycat56 conf]# /usr/local/mycat/bin/mycat  stop
Stopping Mycat-server...
Stopped Mycat-server.
[root@mycat56 conf]# 
[root@mycat56 conf]# /usr/local/mycat/bin/mycat  start
Starting Mycat-server...
[root@mycat56 conf]# 

[root@mycat56 conf]# netstat -utnlp  | grep  :8066
tcp6       0      0 :::8066                 :::*                    LISTEN      24409/java          
[root@mycat56 conf]# 

		4 客户端测试配置

[root@client50 ~]# mysql -h192.168.4.56  -P8066  -uroot -p123456
mysql> show databases;
+----------+
| DATABASE |
+----------+
| GAMEDB   |
| TESTDB   |
+----------+
2 rows in set (0.00 sec)

mysql>use GAMEDB
mysql> show tables;
+------------------+
| Tables in GAMEDB |
+------------------+
| stuinfo          |
| user             |
+------------------+
2 rows in set (0.00 sec)

mysql> desc user;
ERROR 1146 (42S02): Table 'db3.user' doesn't exist
mysql> 
mysql> create table  user (
    -> id int, name char(10) , class  char(9) ) ;

mysql> insert into user (id , name , class )values(10,"bob","nsd1904");
mysql> insert into user (id , name , class )values(20,"tom","nsd1905");
mysql> insert into user (id , name , class )values(30,"lucy","nsd1903");
mysql> select  * from  user;
+------+------+---------+
| id   | name | class   |
+------+------+---------+
|   30 | lucy | nsd1903 |
|   20 | tom  | nsd1905 |
|   10 | bob  | nsd1904 |
+------+------+---------+
		
[root@host53 ~]# mysql -uroot -p123qqq...A -e  "select  * from  db1.user"
[root@host54 ~]# mysql -uroot -p123qqq...A -e  "select  * from  db2.user"
[root@host55 ~]# mysql -uroot -p123qqq...A -e  "select  * from  db3.user"

#####RDBMS2_day04_MHA集群(MHA软件 + mysql一主多从 )
1 MHA介绍
2 环境准备
	2.1 在所有主机上,安装系统光盘里的perl软件包
		]# yum -y  install perl-*

	2.2 在所有主机上,安装共享目录里的perl软件包
	]# cd mha-soft-student
	]# yum -y  install perl-*  
		

	2.3 配置ssh无密码连接
		2.3.1 所有数据库服务器之间彼此无密码登陆
51]# ssh-keygen 
51]# ssh-copy-id  root@192.168.4.52
51]# ssh-copy-id  root@192.168.4.53
51]# ssh root@192.168.4.52
51]# ssh root@192.168.4.53

52]# ssh-keygen 
52]# ssh-copy-id  root@192.168.4.51
52]# ssh-copy-id  root@192.168.4.53
52]# ssh root@192.168.4.51
52]# ssh root@192.168.4.53


53]# ssh-keygen 
53]# ssh-copy-id  root@192.168.4.51
53]# ssh-copy-id  root@192.168.4.52
53]# ssh root@192.168.4.51
53]# ssh root@192.168.4.52

		2.3.2 管理主机57 无密码ssh所有数据库服务器
57]#ssh-keygen 
57]#ssh-copy-id  root@192.168.4.51
57]#ssh-copy-id  root@192.168.4.52
57]#ssh-copy-id  root@192.168.4.53
57]#ssh  root@192.168.4.51
57]#ssh  root@192.168.4.52
57]#ssh  root@192.168.4.53



3 配置管理主机 192.168.4.57
	3.1 安装软件
  110  rpm -ivh mha4mysql-node-0.56-0.el6.noarch.rpm 
  111  ls
  112  tar -zxvf mha4mysql-manager-0.56.tar.gz 
  113  ls
  114  cd mha4mysql-manager-0.56/
  115  ls
  116  which perl
  117  perl Makefile.PL 
  118  make
  119  make install

	3.2 编辑主配置文件
[root@host57 mha4mysql-manager-0.56]# mkdir  /etc/mha
[root@host57 mha4mysql-manager-0.56]# cp samples/conf/app1.cnf  /etc/mha/
[root@host57 mha4mysql-manager-0.56]# ls /etc/mha/
app1.cnf
[root@host57 mha4mysql-manager-0.56]# vim /etc/mha/app1.cnf 
[server default]
manager_workdir=/etc/mha
manager_log=/etc/mha/manager.log
master_ip_failover_script=/etc/mha/master_ip_failover
ssh_user=root
ssh_port=22
repl_user=repluser
repl_password=123qqq...A
user=root 		          
password=123qqq...A 	  
[server1]
hostname=192.168.4.51
candidate_master=1
[server2]
hostname=192.168.4.52
candidate_master=1
[server3]
hostname=192.168.4.53
candidate_master=1
:wq

[root@host57 mha4mysql-manager-0.56]#

	3.3 创建故障切换脚本
[root@host57 mha-soft-student]# cp master_ip_failover  /etc/mha/
[root@host57 mha-soft-student]# chmod +x /etc/mha/master_ip_failover
 
[root@host57 mha-soft-student]# vim  +35 /etc/mha/master_ip_failover
my $vip = '192.168.4.100/24';  # Virtual IP 
my $key = "1";
my $ssh_start_vip = "/sbin/ifconfig eth0:$key $vip";
my $ssh_stop_vip = "/sbin/ifconfig eth0:$key down";

:wq

4 配置数据库服务器
	4.1 配置mysql 一主多从
		配置主数据库服务器51
			]# vim /etc/my.cnf
				[mysqld]
     				server_id=51
     				log-bin=master51
			:wq
			]# systemctl  restart  mysqld
			]# mysql -uroot  -p123qqq...A
			mysql> grant  replication slave  on  *.*  
				to repluser@"%"  identified by “123qqq…A";

			Mysql> show  master  status;

		配置从数据库服务器52
			]# vim /etc/my.cnf
				[mysqld]
     				server_id=52
			:wq
			]# systemctl  restart  mysqld
			]# mysql -uroot -p123qqq...A
			mysql> change master  to  master_host="192.168.4.51",
				master_user="repluser",
				master_password="123qqq...A" ,
				master_log_file="master51.000001", 
				master_log_pos=441; 
			mysql> start slave;

		配置从数据库服务器53
			]# vim /etc/my.cnf
			[mysqld]
     			server_id=53
			:wq
			]# systemctl  restart  mysqld

			]# mysql -uroot -p123qqq...A
			mysql> change master  to  master_host="192.168.4.51",
				master_user="repluser",
				master_password="123qqq...A" ,
				master_log_file="master51.000001", master_log_pos=441;

			mysql> start slave;


	4.2 根据管理主机的定义, 配置数据库服务器.
		1、在2台从服务器上添加repluser用户
mysql> grant  replication  slave  on  *.*   to  repluser@"%" identified  by  "123qqq...A";
mysql> show grants for repluser@"%";
		2、在2台从服务器上启用binlog日志文件,要重启mysql服务
			log-bin=日志名
		3、在3台数据库服务器上开启半同步复制模式,要重启mysql服务
plugin-load="rpl_semi_sync_master=semisync_master.so;rpl_semi_sync_slave=semisync_slave.so"
rpl-semi-sync-master-enabled = 1
rpl-semi-sync-slave-enabled = 1
		4、在3台数据库服务器上，禁止删除中继续日志文件,要重启mysql服务
			relay_log_purge=0
		5、把vip地址部署的当前的主服务器51上
[root@host51 ~]# ifconfig  eth0:1  192.168.4.100
[root@host51 ~]# 
[root@host51 ~]# ifconfig  eth0:1
eth0:1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.4.100  netmask 255.255.255.0  broadcast 192.168.4.255
        ether 52:54:00:0c:a4:19  txqueuelen 1000  (Ethernet)

		6、在3台数据库服务器上，管理主机使用的root监控用户
mysql> grant  all  on  *.*  to  root@"%"  identified  by "123qqq...A";     
mysql> show grants for  root@"%";

		7、在3台数据库服务器上，安装MHA_node软件
		]# cd mha-soft-student/
  		]# rpm -ivh mha4mysql-node-0.56-0.el6.noarch.rpm 
5 测试配置
	5.1 测试ssh配置
		[root@host57 ~]# masterha_check_ssh --conf=/etc/mha/app1.cnf

	5.2 测试主从同步
		[root@host57 ~]# masterha_check_repl --conf=/etc/mha/app1.cnf

6 启动管理服务 192.168.4.57
		6.1 启动管理服务
[root@host57 ~]# masterha_check_status --conf=/etc/mha/app1.cnf
app1 is stopped(2:NOT_RUNNING).
[root@host57 ~]# 

[root@host57 ~]# masterha_manager --conf=/etc/mha/app1.cnf --remove_dead_master_conf  
                 --ignore_last_failover


[root@host57 ~]# masterha_check_status --conf=/etc/mha/app1.cnf
app1 (pid:26718) is running(0:PING_OK), master:192.168.4.51
[root@host57 ~]# 

		6.2 连接vip地址 访问数据库服务
			6.2.1 在主服务器添加授权用户

[root@host51 ~]# mysql -uroot -p123qqq...A -e  "create database db9"
[root@host51 ~]# mysql -uroot -p123qqq...A -e  "create table db9.a(id int)"
[root@host51 ~]# mysql -uroot -p123qqq...A -e  'grant select , insert on db9.* to yaya55@"%" identified by "123qqq...A"'
	
			6.2.2 客户端连接vip地址访问数据
[root@client50 ~]# mysql -h192.168.4.100 -uyaya55  -p123qqq...A
mysql> select  * from db9.a;
mysql> insert into db9.a values(100);
mysql> select  * from db9.a;
+------+
| id   |
+------+
|  100 |
+------+
1 row in set (0.00 sec)

mysql>

7 测试高可用集群
	7.1 停止主服务器51 的数据库服务  
          	51]# systemctl   stop    mysqld
	7.2 在2台从服务器上查看vip地址 （查看到vip 地址的是新选举的主服务器）
		]# ifconfig  eth0:1
        7.3 客户端连接vip地址访问数据
[root@client50 ~]# mysql -h192.168.4.100 -uyaya55  -p123qqq...A
mysql> insert into db9.a values(200);
mysql> insert into db9.a values(300);
mysql> select  * from db9.a;
+------+
| id   |
+------+
|  100 |
|  200 |
|  300 |
+------+
3 rows in set (0.00 sec)

	7.4 启动管理服务，并查看服务状态
		[root@host57 ~]# masterha_manager --conf=/etc/mha/app1.cnf --remove_dead_master_conf  --ignore_last_failover

		[root@host57 ~]# masterha_check_status --conf=/etc/mha/app1.cnf
app1 (pid:27397) is running(0:PING_OK), master:192.168.4.52

	8 修复故障服务器
		8.1 配置数据库服务器
启动mysql服务
与主服务器数据一致
指定主服务器信息
启动slave进程
查看状态信息


[root@host52 ~]# mysqldump -uroot -p123qqq...A --master-data db9  > /root/db9.sql
[root@host52 ~]# scp /root/db9.sql  192.168.4.51:/root/

[root@host51 ~]# systemctl  start mysqld
[root@host51 ~]# mysql -uroot -p123qqq...A  db9 < /root/db9.sql 
[root@host51 ~]# grep db52 /root/db9.sql 
CHANGE MASTER TO MASTER_LOG_FILE='db52.000001', MASTER_LOG_POS=648;

ot@host51 ~]# mysql -uroot -p123qqq...A
mysql> change master to master_host="192.168.4.52",master_user="repluser",master_password="123qqq...A",master_log_file="db52.000001",master_log_pos=648;
Query OK, 0 rows affected, 2 warnings (0.14 sec)

mysql> start slave;
Query OK, 0 rows affected (0.01 sec)

mysql> show slave status\G;

		8.2 配置管理服务器 
修改主配置文件
测试集群环境
重启管理服务
查看服务状态

[root@host57 ~]# vim /etc/mha/app1.cnf 
[server1]
candidate_master=1
hostname=192.168.4.51

:wq

[root@host57 ~]# masterha_stop --conf=/etc/mha/app1.cnf
Stopped app1 successfully.
[root@host57 ~]# 

[root@host57 ~]# masterha_check_ssh --conf=/etc/mha/app1.cnf
[root@host57 ~]# masterha_check_repl --conf=/etc/mha/app1.cnf

[root@host57 ~]# masterha_manager --conf=/etc/mha/app1.cnf --remove_dead_master_conf  --ignore_last_failover


[root@host57 ~]# masterha_check_status --conf=/etc/mha/app1.cnf
app1 (pid:27926) is running(0:PING_OK), master:192.168.4.52
[root@host57 ~]# 

#################RDBMS2_DAY05
1、PXC
	1.1.PXC介绍 ?
	1.2 配置pxc集群
		1 主机名绑定(3台数据库服务器都要配置)


		2 安装软件 (3台 都需要安装)
]# rpm -ivh libev-4.15-1.el6.rf.x86_64.rpm 
]# yum -y install percona-xtrabackup-24-2.4.13-1.el7.x86_64.rpm 
]# rpm -ivh qpress-1.1-14.11.x86_64.rpm 
]# tar -xvf Percona-XtraDB-Cluster-5.7.25-31.35-r463-el7-x86_64-bundle.tar 
]# yum -y install Percona-XtraDB-Cluster-*.rpm

		3 修改配置文件
			3.1 修改数据库服务运行参数配置文件   (3台 都需要安装)
			]# cd /etc/percona-xtradb-cluster.conf.d/
			]# vim mysqld.cnf 
		   		server-id=71  (3台服务器不允许重复)
			:wq

			3.2 修改 Percona Server 5.7 配置文件 (3台 都需要安装)
			]# vim mysqld_safe.cnf 不需要修改使用默认配置

			3.3  修改PXC集群配置文件  (3台 都需要安装)
]# vim  wsrep.cnf
wsrep_cluster_address=gcomm://192.168.4.71,192.168.4.72,192.168.4.73  //集群成员列表
wsrep_node_address=192.168.4.71  	//本机ip地址
wsrep_cluster_name=pxc-cluster 		//集群名称,3台必须相同
wsrep_node_name=pxcnode71		//本机主机名
wsrep_sst_auth=“sstuser:123qqq…A”	//SST数据同步授权用户			
:wq


			4 启动集群服务(192.168.4.71)
]# systemctl  start mysql@bootstrap.service
]# ls /var/lib/mysql
]# netstat -utnlp  | grep  :3306
]# netstat -utnlp  | grep  :4567

]# grep pass /var/log/mysqld.log 
]# mysql -uroot  -p'sfd7hdksjT;v'
mysql> alter user  root@"localhost" identified by "123qqq...A";
mysql> 
mysql> grant  reload , lock tables , replication client , process
    -> on  *.* to sstuser@"localhost" identified by "123qqq...A" ;

		      5 启动mysql服务（192.168.4.72 / 192.168.4.73）
		
]# systemctl  start mysql
]# ls /var/lib/mysql
]#  netstat -utnlp  | grep  :3306
]#  netstat -utnlp  | grep  :4567
]# mysql -uroot -p123qqq...A
mysql> show grants for sstuser@"localhost";

		6、测试配置 
			6.1 查看主机在集群中的状态  
				mysql> show status lik  "%wsrep%";
	;
			6.2 客户端连接集群种的主机，访问数据。
				6.2.1 在任意1台数据库服务器上添加访问数据的连接用户
[root@pxcnode72 ~]# mysql -uroot -p123qqq...A
mysql> grant  all on db10.*  to yaya10@"%" identified by "123qqq...A";

				6.2.2 在其他2台数据库服务器上查看授权用户权限
[root@pxcnode71 ~]# mysql -uroot  -p123qqq...A -e 'show grants for yaya10@"%"'
[root@pxcnode73 ~]# mysql -uroot  -p123qqq...A -e 'show grants for yaya10@"%"'
			
				6.2.3 客户端50连接集群中任意1台数据库服务器，访问数据
[root@client50 ~]# mysql -h192.168.4.73 -uyaya10  -p123qqq...A
mysql> show grants;
mysql> show databases;
mysql> create  database db10;
mysql> create table db10.b(id int primary key auto_increment,name char(10));
mysql> insert into db10.b(name) values("bob");
mysql> insert into db10.b(name) values("bob2");
mysql> insert into db10.b(name) values("bob3");
mysql> select  * from db10.b;

[root@client50 ~]# mysql -h192.168.4.72 -uyaya10  -p123qqq...A
mysql> select  * from db10.b;

[root@client50 ~]# mysql -h192.168.4.71 -uyaya10  -p123qqq...A
mysql> select  * from db10.b;

				6.2.3 测试故障自动恢复
					任何1台服务器宕机都不影响用户存取数据
					服务器运行后 自动同步宕机期间的数据

			休息到 15：15

2、MySQL存储引擎
	2.1 存储引擎介绍
	2.2 列出可用的存储引擎类型
	    mysql> show  engines;

	2.3 查看表使用的存储引擎

	2.4 创建表时指定表使用的存储引擎

	2.5 修改服务存储引擎   default-storage-engine=myisam


	2.6 存储引擎特点
		2.6.1 myisam 引擎特点
		2.6.2 innodb 引擎特点
		2.6.3 锁粒度
		2.6.4 锁类型
		2.6.7 事务的特点 ACID

关闭第1个连接的自动提交功能
mysql> set autocommit=off ;
Query OK, 0 rows affected (0.00 sec)

mysql>  show variables  like "autocommit";
+---------------+-------+
| Variable_name | Value |
+---------------+-------+
| autocommit    | OFF   |
+---------------+-------+
1 row in set (0.00 sec)


	mysql> create  table  db10.t1( name char(15) )engine=innodb;

	mysql> select  * from  db10.t1;

在第2个连接，查看新表及表记录
	 mysql> select  * from  db10.t1;

在第1个连接,向表里插入新记录
	mysql> insert into db10.t1 values("xdd");
	mysql> select  * from db10.t1;


在第2个连接,查看表记录 mysql> select  * from db10.t1; 看不到记录

在第1个连接,执行提交命令mysql> commit ;


在第2个连接,查看表记录 mysql> select  * from db10.t1; 看到记录
	
		数据回滚操作  练习到 17：50 
			
在第1个连接,执行如下操作：
	mysql> select  * from  db10.t1;
	mysql> delete from  t1;
	mysql> insert into  db10.t1 values("pmm"),("pmm");
	mysql> update  db10.t1 set name="pmv";
	mysql>  select  * from  db10.t1;


在第2个连接,执行如下操作： mysql>  select  * from  db10.t1; 看不到数据


在第1个连接,执行如下操作： mysql> rollback ; 回滚
			   mysql> select  * from db10.t1;


在第2个连接,执行如下操作： mysql>  select  * from  db10.t1; 查看数据


############### NoSQL_DAY01
1 部署redis服务
	1.相关概念
	2 安装redis软件
	3 初始化配置
	4 服务管理
	5 连接服务，存取数据
	6 常用命令的使用
	7 配置文件解析
	8 修改redis服务使用的ip地址 、端口、密码
]# vim /etc/redis/6379.conf 
          requirepass 123456
          bind 192.168.4.50
          port 6350
:wq
]# /etc/init.d/redis_6379 stop 
]# /etc/init.d/redis_6379 start

]# redis-cli  -h192.168.4.50 -p6350    //连接服务
192.168.4.50:6350> ping
(error) NOAUTH Authentication required.
192.168.4.50:6350> auth 123456   //输入密码
OK
192.168.4.50:6350> ping
PONG
]# redis-cli -h 192.168.4.50 -p 6350 -a 123456   //连接时加密码
]# redis-cli -h 192.168.4.64 -p 6364 -a 123456 shutdown //停止服务

]#vim  +43  /etc/init.d/redis_6379
	$CLIEXEC -h 192.168.4.50 -p 6350 -a 123456 shutdown
:wq
]# /etc/init.d/redis_6379 start
]# /etc/init.d/redis_6379 stop


3 在52主机部署LNMP环境,配置LNMP+redis
	3.1 部署LNMP环境
	3.2 配置PHP支持redis
		1  安装提供redis模块的软件包
]# rpm -q php  php-devel  automake  autoconf
]# tar -zxvf php-redis-2.2.4.tar.gz 
]# cd phpredis-2.2.4/
[root@mysql52 phpredis-2.2.4]# phpize 
Configuring for:
PHP Api Version:         20100412
Zend Module Api No:      20100525
Zend Extension Api No:   220100525
[root@mysql52 phpredis-2.2.4]#

[root@mysql52 phpredis-2.2.4]# ./configure --with-php-config=/usr/bin/php-config

[root@mysql52 phpredis-2.2.4]# make
[root@mysql52 phpredis-2.2.4]# make  install

		修改配置文件
]# [root@mysql52 html]# vim  /etc/php.ini 
extension_dir = "/usr/lib64/php/modules/"
extension = "redis.so"
[root@mysql52 html]# 


		重启php-fpm服务
[root@mysql52 html]# systemctl  restart php-fpm

		查看支持的模块
[root@mysql52 html]# php -m  | grep -i redis
redis

休息到17：27 
		连接服务，存储数据
]# cd lnmp
]# cp linkredis.php /usr/local/nginx/html/save.php
]# vim save.php
]# vim get.php
<?php
$redis = new redis();
$redis->connect('192.168.4.50',6350);
$redis->auth("123456");
$redis->set('linux','redhat');
?>
:wq

		连接服务，获取数据
]# cd /usr/local/nginx/html
]# cp save.php  get.php
]# vim get.php
<?php
$redis = new redis();
$redis->connect('192.168.4.50',6350);
$redis->auth("123456");
echo $redis->get('linux');
?>
:wq

		连接服务,存取数据
]# cd lnmp
]# cp linkredis.php /usr/local/nginx/html
]# vim linkredis.php
<?php
$redis = new redis();
$redis->connect('192.168.4.50',6350);
$redis->auth('123456');
$redis->set('x','666888');
echo $redis->get('x');
?>
:wq
		访问脚本，验证配置
[root@mysql52 html]# curl  http://localhost/save.php
[root@mysql52 html]# cat save.php 
<?php
$redis = new redis();
$redis->connect('192.168.4.50',6350);
$redis->auth("123456");
$redis->set('linux','redhat');
?>
[root@mysql52 html]# 
[root@mysql52 html]# which redis-cli
/usr/local/bin/redis-cli
[root@mysql52 html]# 
[root@mysql52 html]# redis-cli  -h 192.168.4.50 -p 6350 -a 123456
192.168.4.50:6350> keys *
1) "linux"
2) "name"
192.168.4.50:6350> get linux
"redhat"
192.168.4.50:6350> exit

[root@mysql52 html]# curl  http://192.168.4.52/get.php
redhat[root@mysql52 html]# 

[root@mysql52 html]# curl  http://192.168.4.52/linkredis.php
666888[root@mysql52 html]# 
[root@mysql52 html]# 
[root@mysql52 html]# redis-cli  -h 192.168.4.50 -p 6350 -a 123456
192.168.4.50:6350> keys *
1) "x"
2) "linux"
3) "name"
192.168.4.50:6350> get x
"666888"
192.168.4.50:6350> 
192.168.4.50:6350> exit
[root@mysql52 html]# 







2 在主机51～58 上部署 redis服务。

集群环境准备
[root@host51 ~]# /etc/init.d/redis_6379  stop
		
[root@host51 ~]# sed -n  '70p;93p;815p;823p;829p;501p' /etc/redis/6379.conf 
bind 192.168.4.51
port 6351
# requirepass foobared
cluster-enabled yes
cluster-config-file nodes-6379.conf
cluster-node-timeout 5000
[root@host51 ~]# 

[root@host51 ~]# rm -rf /var/lib/redis/6379/*
[root@host51 ~]# vim +43 /etc/init.d/redis_6379
$CLIEXEC -h 192.168.4.51 -p 6351 shutdown
:wq

[root@host51 ~]# /etc/init.d/redis_6379  start

[root@mysql51 ~]# netstat -utnlp  | grep  redis-server
tcp        0      0 192.168.4.51:16351      0.0.0.0:*               LISTEN      914/redis-server 19 
tcp        0      0 192.168.4.51:6351       0.0.0.0:*               LISTEN      914/redis-server 19 
[root@mysql51 ~]# 

[root@host51 ~]# redis-cli  -h 192.168.4.51 -p 6351
192.168.4.51:6351> keys *
(empty list or set)
192.168.4.51:6351> exit

	2、部署管理主机
		2.1 部署ruby脚本运行环境

		2.2 创建管理集群脚本


		2.3 创建集群
[root@mysql51 ~]# redis-trib.rb  create --replicas 1  192.168.4.51:6351 192.168.4.52:6352  192.168.4.53:6353  192.168.4.54:6354  192.168.4.55:6355 192.168.4.56:6356 


[root@mysql51 ~]# redis-trib.rb  info  192.168.4.53:6353  查看集群信息
  
[root@mysql51 ~]# redis-trib.rb check  192.168.4.53:6353  查看详细信息


	集群创建失败 ，解决办法  10分钟 到 10：40 
6台服务器分别执行如下操作
]# /etc/init.d/redis_6379 stop
]# rm -rf /var/lib/redis/6379/*
]# /etc/init.d/redis_6379 start

在51 主机执创建集群命令
[root@mysql51 ~]# redis-trib.rb  create --replicas 1  192.168.4.51:6351 192.168.4.52:6352  192.168.4.53:6353  192.168.4.54:6354  192.168.4.55:6355 192.168.4.56:6356

	      2.4 在客户端50 访问 集群 
[root@mysql50 ~]# redis-cli  -c  -h 192.168.4.56  -p 6356
192.168.4.56:6356> 
192.168.4.56:6356> keys *
(empty list or set)
192.168.4.56:6356> 
192.168.4.56:6356> set x 99
-> Redirected to slot [16287] located at 192.168.4.53:6353
OK
192.168.4.53:6353> 
192.168.4.53:6353> keys *
1) "x"
192.168.4.53:6353> 
192.168.4.53:6353> set y 88
OK
192.168.4.53:6353> keys *
1) "y"
2) "x"
192.168.4.53:6353> set z 77
-> Redirected to slot [8157] located at 192.168.4.52:6352
OK
192.168.4.52:6352> keys *
1) "z"
192.168.4.52:6352> get x
-> Redirected to slot [16287] located at 192.168.4.53:6353
"99"
192.168.4.53:6353>exit


[root@mysql50 ~]# redis-cli  -c  -h 192.168.4.53  -p 6353
192.168.4.53:6353> 
192.168.4.53:6353> keys *
1) "y"
2) "x"
192.168.4.53:6353> get z
-> Redirected to slot [8157] located at 192.168.4.52:6352
"77"
192.168.4.52:6352> 
192.168.4.52:6352> get x
-> Redirected to slot [16287] located at 192.168.4.53:6353
"99"
192.168.4.53:6353> 

	集群存取数据的工作原理？
		变量名 和 crc16算法做hash计算 后得到一个  数字%16384 取余 根据余数的值 找对应的redis服务器存储数据.


二、管理集群：
	2.1 测试集群的高可用功能
		把主服务器的redis服务停止，对应的从服务器会自动升级为主服务器。
		宕机的主服务器的redis服务运行后，自动做当前主服务器的从库，并自动同步宕机
		期间产生的新数据。

	        测试时间10分钟 到 11：30 

	2.2 向集群中添加新主机
		2.2.1 添加master角色主机 （192.168.4.57 运行redis服务且启用了集群功能）
[root@mysql51 ~]# redis-trib.rb  add-node 192.168.4.57:6357  192.168.4.52:6352

[root@mysql51 ~]# redis-trib.rb  reshard 192.168.4.51:6351
[root@mysql51 ~]# redis-trib.rb  info 192.168.4.51:6351


		2.2.2 添加slave角色主机 （192.168.4.58 运行redis服务且启用了集群功能）
[root@mysql51 ~]# redis-trib.rb  add-node --slave  192.168.4.58:6358  192.168.4.51:6351

[root@mysql51 ~]# redis-trib.rb  info 192.168.4.51:6351
[root@mysql51 ~]# redis-trib.rb  check 192.168.4.51:6351

[root@mysql51 ~]# redis-cli  -c  -h 192.168.4.58 -p 6358
192.168.4.58:6358> keys *
1) "y"
192.168.4.58:6358> get y
-> Redirected to slot [12222] located at 192.168.4.57:6357
"88"
192.168.4.57:6357> 

	2.2 从集群中移除主机
                2.2.1 移除slave角色主机
[root@musql51 ~]# redis-trib.rb  del-node 192.168.4.51:6351 edcd458ae969cc0cd408ab318dbee19a4f582977
>>> Removing node edcd458ae969cc0cd408ab318dbee19a4f582977 from cluster 192.168.4.51:6351
>>> Sending CLUSTER FORGET messages to the cluster...
>>> SHUTDOWN the node.
[root@musql51 ~]# 
[root@musql51 ~]# redis-trib.rb  info 192.168.4.51:6351192.168.4.51:6351 (7b449982...) -> 2 keys | 5461 slots | 1 slaves.
192.168.4.57:6357 (75d17de0...) -> 0 keys | 0 slots | 1 slaves.
192.168.4.52:6352 (a5f2f423...) -> 1 keys | 5462 slots | 1 slaves.
192.168.4.53:6353 (f42b1473...) -> 0 keys | 5461 slots | 0 slaves.
[OK] 3 keys in 4 masters.
0.00 keys per slot on average.
[root@musql51 ~]# 

                2.2.1 移除master角色主机
			释放占用的hash 槽
[root@musql51 ~]# redis-trib.rb  reshard 192.168.4.51:6351

			移除主机
[root@musql51 ~]# redis-trib.rb  del-node 192.168.4.51:6351 f42b147397c215e83efbad6345b8949bb71cce8f

>>> Removing node f42b147397c215e83efbad6345b8949bb71cce8f from cluster 192.168.4.51:6351
>>> Sending CLUSTER FORGET messages to the cluster...
>>> SHUTDOWN the node.
[root@musql51 ~]# 
			查看集群信息
[root@musql51 ~]# redis-trib.rb  info 192.168.4.51:6351


	把移除的redis服务器再次添加到集群里
		1 启动redis服务		
		[root@mysql53 6379]# /etc/init.d/redis_6379 start

		2 重置集群信息
		[root@mysql53 6379]# redis-cli  -h 192.168.4.53 -p 6353
		192.168.4.53:6353> CLUSTER RESET
		OK
		192.168.4.53:6353> exit

		3 添加主机到集群
[root@mysql51 ~]# redis-trib.rb  add-node 192.168.4.53:6353 192.168.4.51:6351

		4 查看集群信息
[root@mysql51 ~]# redis-trib.rb  info  192.168.4.51:6351
		
#####################################################
[root@mysql53 6379]# /etc/init.d/redis_6379  stop
[root@mysql53 6379]# rm -rf /var/lib/redis/6379/*

[root@mysql53 6379]# sed -n '815p;823p;829p' /etc/redis/6379.conf 
cluster-enabled yes
cluster-config-file nodes-6379.conf
cluster-node-timeout 5000
[root@mysql53 6379]# 
[root@mysql53 6379]# 
[root@mysql53 6379]# vim  /etc/redis/6379.conf 
[root@mysql53 6379]# 
[root@mysql53 6379]# /etc/init.d/redis_6379  start
Starting Redis server...
[root@mysql53 6379]# 

[root@mysql53 6379]# netstat -utnlp  | grep redis-server
tcp        0      0 192.168.4.53:6353       0.0.0.0:*               LISTEN      4924/redis-server 1 

[root@mysql53 6379]# redis-cli  -h 192.168.4.53 -p 6353
192.168.4.53:6353> CLUSTER info
ERR This instance has cluster support disabled
192.168.4.53:6353> exit 

+++++++++++++++++++NoSQL_day03
一、redis主从复制
	主服务器:接收客户端访问
	从服务器:自动同步主服务器数据到本机

	> info replication  查看复制信息，默认都是主服务器


	++++把52主机配置为51的从服务器

	52> slaveof  192.168.4.51  6351  临时配置

	52]# vim /etc/redis/6379.conf    永久配置
	        slaveof  192.168.4.51  6351
	    :wq

	客户端50 连接 51 存储数据  > set  x1  99

	客户端50 连接 52 查看数据  >  keys *

	在51主机查看复制信息 > info replication 


	++++把主机53 也配置为51 的从服务器
	53> slaveof  192.168.4.51  6351

	在51主机查看复制信息 > info replication  （从库个数是2个）

	客户端50 连接 51 存储数据  > set  x2  88 

	客户端50 分别 连接 从服务器 查看数据  >  keys *

       ++++把主机54 配置为 53的从服务器
       54> slaveof  192.168.4.53  6353
       54> info replication

       53> info replication  (即是主服务器 又是从服务器)

       客户端50 连接 51 存储数据  > set  x3  77  

       客户端50 分别连接52/53/54 查看数据 > keys *  

 	
      把从服务器恢复为独立的数据库服务器。
	 临时恢复 54 > slaveof  no  one
		  54 > info  replication

	 永久恢复 54]#vim /etc/redis/6379.conf
		     #slaveof  192.168.4.53 6353 
	          :wq
		  54]# /etc/init.d/redis_6379 stop
		  54]# /etc/init.d/redis_6379 start


    ++++++配置带验证（主服务器有连接密码）的主从复制
		给主服务器51 设置连接密码
		51]# vim /etc/redis/6379.conf
			501 requirepass  123456
		    :wq

		51]# vim +43 /etc/init.d/redis_6379
			$CLIEXEC -h 192.168.4.51 -p 6351  -a 123456  shutdown			:wq

		51]# /etc/init.d/redis_6379 start

		50]# redis-cli  -h 192.168.4.51 -p 6351  -a 123456
		> keys *
		> exit

		配在从服务器，指定主服务器的连接密码
		52]# vim +289 /etc/redis/6379.conf
			masterauth  123456
		   :wq
		52]# /etc/init.d/redis_6379 stop
		52]# /etc/init.d/redis_6379 start
		52]# redis-cli  -h 192.168.4.52 -p 6352
		52> info replication 
		
		53]# vim +289 /etc/redis/6379.conf
                        masterauth  123456
                   :wq
                53]# /etc/init.d/redis_6379 stop
                53]# /etc/init.d/redis_6379 start
                53]# redis-cli  -h 192.168.4.53 -p 6353
                53> info replication
	
	哨兵服务:监视主服务器，主服务器宕机后把对应的从服务器自动升级为主主服务器。

		1 部署一主一从复制结构    其他中心休息10 分钟  等上海中心
								到14：48
		    1.1  配置主服务器 51 
[root@mysql51 ~]# vim  +501 /etc/redis/6379.conf
requirepass 123456   //定义连接密码
:wq

[root@mysql51 ~]# vim  +43 /etc/init.d/redis_6379
 $CLIEXEC -h 192.168.4.51 -p 6351 -a 123456 shutdown	
:wq

[root@mysql51 ~]# /etc/init.d/redis_6379 stop 
[root@mysql51 ~]# /etc/init.d/redis_6379 start

		 1.2 配置主服务器 52
[root@mysql52 ~]# vim  /etc/redis/6379.conf
slaveof 192.168.4.51 6351    指定主服务器ip 端口
masterauth 123456  指定主服务器密码
:wq

[root@mysql51 ~]# /etc/init.d/redis_6379 stop
[root@mysql51 ~]# /etc/init.d/redis_6379 start

[root@mysql52 ~]# redis-cli  -h 192.168.4.52 -p 6352
192.168.4.52:6352> info replication  查看复制信息 
# Replication
role:slave  角色
master_host:192.168.4.51 主服务器ip 
master_port:6351  主服务器端口
master_link_status:up  连接状态 正常

[root@mysql52 ~]# redis-cli  -h 192.168.4.51 -p 6351 -a 123456
192.168.4.51:6351> info replication   查看复制信息
# Replication
role:master   角色
connected_slaves:1  从服务器个数


		2 编写哨兵服务的主配置文件
[root@host52 ~]# vim /etc/sentinel.conf
bind 0.0.0.0
port 26379
sentinel monitor  server51  192.168.4.51  6351  1
sentinel auth-pass  server51 123456
:wq

		3 启动哨兵服务
[root@mysql52 ~]# redis-sentinel   /etc/sentinel.conf

		4 测试
		停止主服务器51的redis服务
	
		5 在从服务器上查看复制信息
		> info  replication

ot@mysql52 ~]# redis-cli  -h  192.168.4.52  -p 6352
192.168.4.52:6352> info replication
# Replication
role:master

		6 查看哨兵服务的配置文件，自动监视当前的主服务器
		cat /etc/sentinel.conf 
		
二、持久化：（redis服务把内存里的数据 保存到硬盘的方式）
	2.1 RDB 介绍

	2.2 使用rdb文件恢复数据
192.168.4.50:6350> keys *
1) "i"
2) "j"
3) "y"
4) "z"
5) "x"
192.168.4.50:6350> save
OK
192.168.4.50:6350> exit
[root@client50 ~]# 
[root@client50 ~]# ls /var/lib/redis/6379/
dump.rdb
[root@client50 ~]# scp /var/lib/redis/6379/dump.rdb  root@192.168.4.53:/root/

192.168.4.53 主机使用dump.rdb文件恢复数据
  484  /etc/init.d/redis_6379  stop
  485  rm -rf /var/lib/redis/6379/*
  486  cp /root/dump.rdb  /var/lib/redis/6379/
  487  ls /var/lib/redis/6379/
  488  /etc/init.d/redis_6379  start
  489  redis-cli  -h 192.168.4.53 -p 6353


	2.2 AOF  介绍
	2.3 使用aof文件恢复数据
	
192.168.4.50:6350> keys *
 1) "d1"
 2) "d"
 3) "x"
 4) "d8"
 5) "d2"
 6) "d11"
 7) "d3"
 8) "b"
 9) "d10"
10) "d13"
11) "x2"
192.168.4.50:6350> config set  appendonly  yes
OK
192.168.4.50:6350> CONFIG REWRITE
OK
192.168.4.50:6350> save
OK
192.168.4.50:6350> exit
[root@client50 6379]# ls /var/lib/redis/6379/
appendonly.aof  dump.rdb

[root@client50 6379]#  scp appendonly.aof  root@192.168.4.53:/root/ 拷贝文件给目标主机53

	53主机使用aof文件恢复数据
[root@host53 ~]# /etc/init.d/redis_6379 stop

[root@host53 ~]# vim /etc/redis/6379.conf 
appendonly yes  修改配置文件启用aof
:wq

[root@host53 ~]# rm -rf /var/lib/redis/6379/*
[root@host53 ~]# 
[root@host53 ~]# cp /root/appendonly.aof  /var/lib/redis/6379/
[root@host53 ~]# 
[root@host53 ~]# ls /var/lib/redis/6379/
appendonly.aof
[root@host53 ~]# /etc/init.d/redis_6379 start
Starting Redis server...
[root@host53 ~]# redis-cli  -h 192.168.4.53 -p 6353
192.168.4.53:6353> keys *


ot@client50 6379]# redis-check-aof  --fix  appendonly.aof  修复aof文件
0x             1bc: Expected prefix '*', got: 'd'
AOF analyzed: size=469, ok_up_to=444, diff=25
This will shrink the AOF from 469 bytes, with 25 bytes, to 444 bytes
Continue? [y/N]: y
Successfully truncated AOF
[root@client50 6379]# 


string字符串
练习命令的使用，具体命令如下：
set  getrange   strlen   append  setbit   bitcount 
decr   decrby  incr   incrby    incrbyfloat


setbit 位存储

1G=1024M
1M=1024K
1K=1024B
1字节=8位
	 0或1

01100110

List列表简介 : 一个变量 存储多个值 是一个字符队列，先进后出
练习命令使用，具体如下：
	lpush   llen      lrange   lpop
	lindex  lset   rpush     rpop


Hash表简介: 一个变量有多个列 每列有不同值 。
	是一个string类型的field和value的映射表
	一个key可对应多个field，一个field对应一个value
	将一个对象存储为hash类型，较于每个字段都存储成string类型更能节省内存

练习命令使用，具体如下：
hset  hmset  hgetall hkeys  hvals
hget  hmget  hdel

+++++++++++++2019/07/24_安全与监控（6天）
监控2天（Zabbix） 
安全4天 系统常规加固 服务安全  数据安全  网络安全

security_day01
1、Zabbix基础
	1.1 基本概念
	1.2 zabbix介绍
	1.3 部署zabbix监控服务器
		1.3.1  部署运行环境lnmp
			]#cd Zabbix/
			]#rm -rf php-*.rpm 
		]#yum -y install gcc pcre-devel zlib-devel openssl-devel
			]#tar -zxvf nginx-1.12.2.tar.gz 
			]#cd nginx-1.12.2/
			]#./configure --with-http_ssl_module
			]#make  && make install
			]#yum -y  install php  php-mysql
			]#yum -y install mariadb-server mariadb-devel mariadb
			]#yum -y  install php-fpm
		
]# vim  +65  /usr/local/nginx/conf/nginx.conf  休息到 10：15 	
location ~ \.php$ {
            root           html;
            fastcgi_pass   127.0.0.1:9000;
            fastcgi_index  index.php;
            include        fastcgi.conf;
        }
:wq
]# systemctl  start mariadb
]# systemctl  enable mariadb
]# systemctl  start php-fpm
]# systemctl  enable php-fpm
]# /usr/local/nginx/sbin/nginx
]# netstat -utnlp  | grep  :3306
]# netstat -utnlp  | grep  :80
]# netstat -utnlp  | grep  :9000

]# vim /usr/local/nginx/html/test.php
<?php
$i=33;
echo $i;
?>
:wq

]# curl  http://192.168.2.5/test.php
	33

		1.3.2 安装源码Zabbix
			]# rm -rf libevent-devel-2.0.21-4.el7.x86_64.rpm 

			]# yum -y install net-snmp-devel  curl-devel  libevent-devel

			]# tar -zxvf zabbix-3.4.4.tar.gz 

			]# cd zabbix-3.4.4/

			]# ./configure  --enable-server --enable-proxy --enable-agent  --with-mysql=/usr/bin/mysql_config --with-net-snmp --with-libcurl

			]# make install

			]# ls /usr/local/etc/  配置文件目录
			]# ls /usr/local/bin/  普通命令目录
			]# ls /usr/local/sbin/  启动服务命令目录

			1.3.3 初始化准备
				1 准备存储数据使用的库 、表、及连接用户
				[root@zabbixserver ~]# mysql
				> create database zabbix character set utf8;
		> grant all on zabbix.* to zabbix@'localhost' identified by 'zabbix';
		> exit

				]# cd Zabbix/zabbix-3.4.4/database/mysql/
				[root@zabbixserver mysql]# ls
					data.sql  images.sql  schema.sql
				]# mysql -uzabbix -pzabbix  zabbix < schema.sql 
				]# mysql -uzabbix -pzabbix  zabbix < images.sql 
				]# mysql -uzabbix -pzabbix  zabbix < data.sql 
				
		10：50 成都中心断网 休息10分钟 到 11：00
				2 上线zabbix页面
					]# cd Zabbix/zabbix-3.4.4/frontends/php/
					]# cp -a  *  /usr/local/nginx/html/
					]# ls /usr/local/nginx/html/
					]# ls /usr/local/nginx/html/index.*
					]# chmod -R 777 /usr/local/nginx/html/*

			1.3.4 初始化
			      1 解决依赖
]# vim /usr/local/nginx/conf/nginx.conf				 
http {
        fastcgi_buffers 8 16k;
        fastcgi_buffer_size 32k;
        fastcgi_connect_timeout 300;
        fastcgi_send_timeout 300;
        fastcgi_read_timeout 300;
:wq

]# yum -y  install php-gd  php-xml  php-ldap  php-bcmath   php-mbstring


]#vim  /etc/php.ini 
 672 post_max_size = 16M
 384 max_execution_time = 300
 394 max_input_time = 300
 878 date.timezone = Asia/Shanghai
:wq

]# systemctl  restart php-fpm
]# /usr/local/nginx/sbin/nginx  -s stop
]# /usr/local/nginx/sbin/nginx



			      2 打开真机浏览器输入网址 http://192.168.2.5/index.php
			
			      cat /usr/local/nginx/html/conf/zabbix.conf.php 查看安装信息


			1.3.5 登陆管理页面
				管理员 admin
				初始密码  zabbix

				把语言修改为中文
				修改管理登陆密码
	

			1.3.6 启动zabbix监控服务
				1 修改服务主配置文件
[root@zabbixserver ~]# vim /usr/local/etc/zabbix_server.conf
 	38 LogFile=/tmp/zabbix_server.log
	85 DBHost=localhost
	95 DBName=zabbix
	111 DBUser=zabbix
	119 DBPassword=zabbix
:wq

				2 启动服务
[root@zabbixserver ~]# useradd  zabbix
[root@zabbixserver ~]# zabbix_server 
 
				3 查看服务信息
[root@zabbixserver ~]# netstat -utnlp  | grep  :10051
tcp        0      0 0.0.0.0:10051           0.0.0.0:*     LISTEN      3886/zabbix_server  
[root@zabbixserver ~]# 

2、Zabbix监控服务
	2.1 基础监控
		2.1.1 配置被监控端（客户端 192.168.2.100）
			 安装zabbix软件,提供zabbix_agentd服务
				]# yum  -y  install gcc  pcre-devel
				]# tar -zxvf zabbix-3.4.4.tar.gz 
				]# cd zabbix-3.4.4/
				]# ./configure  --enable-agent
				]# make install
				]# ls /usr/local/etc/
				]# ls /usr/local/bin
				]# ls /usr/local/sbin/
		时间到16：50

			 修改服务的主配置文件
				]# vim /usr/local/etc/zabbix_agentd.conf
					93 Server=127.0.0.1, 192.168.2.5
					134 ServerActive=192.168.2.5:10051
					30 LogFile=/tmp/zabbix_agentd.log
				:wq

			 启动服务
				]# useradd  zabbix
				]# zabbix_agentd 

			 查看服务信息
   				]# netstat -utnlp  | grep  :10050
   				]# ls /tmp/zabbix_agentd.log 

		2.1.2 配置监控服务器,管理员登陆管理页面做如下操作：
			1 添加监控主机
			2 选择监控模板
			3 查看监控数据
			 
	2.2 自定义监控:(客户端定义监控命令给监控服务器使用)
			2.2.1 配置客户端 192.168.2.100
				
				1 启用自定义监控
]# vim /usr/local/etc/zabbix_agentd.conf
265 Include=/usr/local/etc/zabbix_agentd.conf.d/*.conf
280 UnsafeUserParameters=1
:wq

				2 定义监控命令
]# vim  /usr/local/etc/zabbix_agentd.conf.d/count.line.passwd.conf
UserParameter=count.line.passwd,wc -l /etc/passwd | awk ' {print $1} '
:wq

				3 重启服务
]# killall  -9 zabbix_agentd
]# zabbix_agentd 
]# netstat -utnlp  |grep  :10050

				4 测试配置
[root@web100 ~]# zabbix_get  -s 127.0.0.1  -p 10050 -k count.line.passwd
23
[root@web100 ~]# useradd yaya12
[root@web100 ~]# zabbix_get  -s 127.0.0.1  -p 10050 -k count.line.passwd
24
			


			2.2.2 配置监控 服务器











