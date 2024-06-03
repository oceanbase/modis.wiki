# 前置说明
modis 是利用 oceanbase 数据库作为基座的兼容 redis 协议的持久化数据库，旨在解决传统Redis+关系数据库服务（RDS, Relational Database Service）无法保证数据一致性、架构管理复杂、可扩展性差、缺乏事务能力和运维成本高等问题。OB-Redis实现缓存数据库一体化，热数据放在内存中，冷数据放在磁盘中，并且提供事务能力，保证数据的一致性，满足用户80%场景的RT和吞吐，让业务可以将OB-Redis当做一个数据库使用。

目前我们已经发布了开源版本的modis，modis将redis协议转为obkv的table协议，依托obkv的客户端的路由能力实现了分布式数据库的存取。

# 第 0 步部署 oceanbase 集群
可参考 [oceanbase](https://www.oceanbase.com/docs/common-oceanbase-database-cn-1000000000818407) 官网教程。
# 编译Modis
```
# 注意可能不是最新代码，存在一些没有推上去的bugfix
git clone -b cmd_dev https://github.com/oceanbase/modis.git
bash build_modis.sh
```
# 运行Modis
## 配置
在modis同级目录中新增文件config.yaml，内容如下
```
{
  # modis相关配置
  "server": {
    "listen": ":8085", # modis端口
    "max-connection": 1000, # 最大连接数，上限10000
    "password": "", # 密码，用于Auth命令
    "databases": 256, # database数量，index范围[0, databases)
    "supervised": "no", 
    "TLS": {
      "ssl-cert-file": "",
      "ssl-key-file": ""
    }
  },
  # 日志相关配置
  "log": {
    "filepath": "./", # 日志文件目录，日志名固定 modis.log
    "single-file-max-size": 256, # MB
    "max-backup-file-size": 10, # 0 is not delete
    "max-age-file-rem": 30, # 30 day
    "compress": false,
    "level": "debug"
  },
  # 存储(obkv)相关配置
  "storage": {
    "backend": "obkv",
    "obkv": {
      "config-server-url": "",
      "full-user-name": "",
      "password": "",
      "sys-user-name": "root",
      "sys-password": "",
      "connection-pool-size": 500
    }
  }
}
```
以下字段为必填项
- config-server-url：填写你的 config url，并在后面加上 &database={database_name}
- full-user-name：格式为user_name@tenant_name#cluster_name
- password：user_name对应的密码
- sys-user-name：系统租户下的用户名
- sys-password：系统租户下用户的密码

# 拉起进程
```
./modis -c config.yaml
```
# 建立模型表
modis底层是OBKV，是基于关系型数据库OceanBase的redis持久化缓存代理。底层映射的是关系表，因此需要建立下面5个基本类型的关系表。

需要在上述config.yaml访问的租户下建表。
- modis_string_table: 
```
create table modis_string_table(
  db bigint not null,
  rkey varbinary(1024) not null,
  value varbinary(1024) not null, 
  expire_ts timestamp(6) default null,
  primary key(db, rkey)) TTL(expire_ts + INTERVAL 0 SECOND) partition by key(db, rkey) partitions 3;
```
- modis_hash_table
```
create table modis_hash_table(
  db bigint not null,
  rkey varbinary(1024) not null,
  field varbinary(1024) not null,
  value varbinary(1024) not null,
  expire_ts timestamp(6) default null,
  primary key(db, rkey, field)) TTL(expire_ts + INTERVAL 0 SECOND) partition by key(db, rkey) partitions 3;
```
- modis_set_table
```
create table modis_set_table(
  db bigint not null,
  rkey varbinary(1024) not null,
  member varbinary(1024) not null,
  expire_ts timestamp(6) default null,
  primary key(db, rkey, member)) TTL(expire_ts + INTERVAL 0 SECOND) partition by key(db, rkey) partitions 3;
```
- modis_list_table
```
CREATE TABLE modis_list_table(
  db BIGINT NOT NULL,
  rkey VARBINARY(1024) NOT NULL,
  `index` BIGINT NOT NULL,             
  value VARBINARY(1024) DEFAULT NULL,
  expire_ts TIMESTAMP(6) DEFAULT NULL, 
  PRIMARY KEY(db, rkey, `index`)       
) 
PARTITION BY KEY(db, rkey)            
PARTITIONS 3;
```
- modis_zset_table
```
create table modis_zset_table(
      db bigint not null,
      rkey varbinary(1024) not null,
      member varbinary(1024) not null,
      score double not null,
      expire_ts timestamp(6) default null,
      index index_score(score) local,
      primary key(db, rkey, member)) TTL(expire_ts + INTERVAL 0 SECOND)
      partition by key(db, rkey) partitions 3;
```
# 运行redis命令
使用redis client，根据config.yaml调整对应ip与端口即可。
```
./redis-cli -h 127.0.0.1 -p 8085
```