# 前置说明
modis 是利用 oceanbase 数据库作为基座的兼容 redis 协议的持久化数据库，旨在解决传统Redis+关系数据库服务（RDS, Relational Database Service）无法保证数据一致性、架构管理复杂、可扩展性差、缺乏事务能力和运维成本高等问题。OB-Redis实现缓存数据库一体化，热数据放在内存中，冷数据放在磁盘中，并且提供事务能力，保证数据的一致性，满足用户80%场景的RT和吞吐，让业务可以将OB-Redis当做一个数据库使用。

目前我们已经发布了开源版本的modis，modis将redis协议转为obkv的table协议，依托obkv的客户端的路由能力实现了分布式数据库的存取。

# 第 0 步部署 oceanbase 集群
可参考 [[oceanbase](https://www.oceanbase.com/docs/common-oceanbase-database-cn-1000000000818407)](https://www.oceanbase.com/docs/common-oceanbase-database-cn-1000000000821384) 官网教程。

* 注意需要部署 config_server 组件
# 部署 Modis
modis 版本 | observer 版本
[v0.1.0](https://github.com/oceanbase/modis/releases) | [v4.2.4](https://www.oceanbase.com/softwarecenter)
# 运行Modis
## 配置
在modis同级目录中新增文件config.yaml，内容如下
```
{
  "server": {
    "listen": ":8085",
    "max-connection": 1000, # limit 10000
    "password": "",
    "databases": 256, # databases idx range [0, databases)
    "channel-size": 10,
    "supervised": "no",
    "TLS": {
      "ssl-cert-file": "",
      "ssl-key-file": ""
    }
  },
  "log": {
    "filepath": "./", # filename is fixed as modis.log
    "single-file-max-size": 256, # MB
    "max-backup-file-size": 10, # 0 is not delete
    "max-age-file-rem": 30, # 30 day
    "compress": false,
    "level": "info" # info/error/warn/debug
  },
  "storage": {
    "backend": "obkv",
    "obkv": {
      "config-server-url": "",
      "full-user-name": "",
      "password": "",
      "sys-user-name": "root",
      "sys-password": "",
      "connection-pool-size": 64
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
  rkey varbinary(16384) not null, # 16K
  value varbinary(1048576) not null, # 1M
  expire_ts timestamp(6) default null,
  primary key(db, rkey)) 
  TTL(expire_ts + INTERVAL 0 SECOND) 
  partition by key(db, rkey) partitions 3;

```
- modis_hash_table
```
CREATE TABLE modis_hash_table(
  db bigint not null,
  rkey varbinary(8192) not null, # 8K
  is_data tinyint(1) default 1,
  insert_ts timestamp(6) DEFAULT NULL,
  expire_ts timestamp(6) default null,
  field varbinary(8192) not null, # 8K
  value varbinary(1048576) default null, # 1M
  PRIMARY KEY(db, rkey, is_data, field))
  KV_ATTRIBUTES ='{"Redis": {"isTTL": true, "model": "hash"}}'
  PARTITION BY KEY(db, rkey) PARTITIONS 3;
```
- modis_set_table
```
CREATE TABLE modis_set_table(
  db bigint not null,
  rkey varbinary(1024) not null, # 1K
  is_data tinyint(1) default 1,
  insert_ts timestamp(6) DEFAULT NULL,
  expire_ts timestamp(6) default null,
  member varbinary(15360) not null, # 15K
  PRIMARY KEY(db, rkey, is_data, member))
  KV_ATTRIBUTES ='{"Redis": {"isTTL": true, "model": "zset"}}'
  PARTITION BY KEY(db, rkey) PARTITIONS 3;
```
- modis_list_table
```
CREATE TABLE modis_list_table(
  db BIGINT NOT NULL,
  rkey VARBINARY(16384) NOT NULL, # 16K
  is_data tinyint(1) default 1,
  insert_ts TIMESTAMP(6) DEFAULT NULL, 
  expire_ts timestamp(6) default null,
  value VARBINARY(1048576) DEFAULT NULL, # 1M
  `index` BIGINT NOT NULL,             
  PRIMARY KEY(db, rkey, is_data, `index`)
)
KV_ATTRIBUTES ='{"Redis": {"isTTL": true, "model": "list"}}'
PARTITION BY KEY(db, rkey)            
PARTITIONS 3;
```
- modis_zset_table
```
CREATE TABLE modis_zset_table(
  db bigint not null,
  rkey varbinary(1024) not null, # 1K 
  is_data tinyint(1) default 1,
  insert_ts timestamp(6) DEFAULT NULL,
  expire_ts timestamp(6) default null,
  member varbinary(15360) not null, # 15k
  score double default null,
  index index_score(db, rkey, score) local,
  PRIMARY KEY(db, rkey, is_data, member))
  KV_ATTRIBUTES ='{"Redis": {"isTTL": true, "model": "zset"}}'
  PARTITION BY KEY(db, rkey) PARTITIONS 3;
```
# 运行redis命令
使用redis client，根据config.yaml调整对应ip与端口即可。
```
./redis-cli -h 127.0.0.1 -p 8085
```