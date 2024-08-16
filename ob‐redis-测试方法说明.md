# 推荐测试工具
推荐使用[memtier_benchmark](https://github.com/RedisLabs/memtier_benchmark)v2.1.0 进行测试
## 工具安装方法：
```
sudo yum install autoconf automake make gcc-c++ \
    pcre-devel zlib-devel libmemcached-devel libevent-devel openssl-devel
git clone https://github.com/RedisLabs/memtier_benchmark.git
cd memtier_benchmark
autoreconf -ivf
./configure
make
sudo make install
```
## 示例：

连接到本地modis，并执行简单Set/Get测试：
```
memtier_benchmark -h 127.0.0.1 -s 8085 -t 3 -c 50 -n 10000 --ratio=1:8
```
-h和-s指定了modis运行的服务器地址和端口号，-t 3 -c 50指定memtier_benchmark启动3个线程，每个线程启动50个redis client，而-n指定每个redis client将一共执行多少次操作，--ratio=1:8指定了10000次操作中Set和Get的操作比例为1:8。

>通过指定--ratio=0:1或--ratio=1:0单独测试Get/Set操作，还可通过--comand自定义执行其他操作，其他更多测试参数，见memtier_benchmark -h
# 测试环境
**observer、modis、压测客户端需要部署在不同的机器**
## observer基础配置

observer 所在机器磁盘容量大于写入的数据容量，**数据盘data_dir和日志盘redo_dir尽量在不同的磁盘**
```
ALTER system set enable_sql_audit = false;
ALTER system set enable_perf_event = false;
ALTER system set syslog_level = 'WARN';

ALTER SYSTEM SET system_memory = '5G' # 系统租户内存
ALTER SYSTEM SET memory_limit = '55G' # 集群使用最大内存（小于机器内存）
```
## 租户规格 16c32g
```
CREATE RESOURCE UNIT 16c32g
MEMORY_SIZE = '32g',
MAX_CPU = 16, MIN_CPU = 16,
LOG_DISK_SIZE = '64g'; -- default 3x memory size

CREATE RESOURCE POOL test_modis_pool
UNIT = '16c32g',
UNIT_NUM = 1,
ZONE_LIST = ('zone1');

CREATE TENANT test_modis
PRIMARY_ZONE = 'zone1',
RESOURCE_POOL_LIST = ('test_modis_pool')
set OB_TCP_INVITED_NODES='%';
```
## modis 配置

日志级别 log/level 需要配置 info或者warn，

```
{
  "server": {
    "listen": ":8085",
    "max-connection": 1000, # limit 10000
    "password": "", # used for authentication
    "databases": 256,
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
    "level": "warn"
  },
  "storage": {
    "backend": "obkv",
    "obkv": {
      "config-server-url": "http://127.0.0.1:8080/services?Action=ObRootServiceInfo&ObCluster=obcluster&database=modis",
      "full-user-name": "root@test_modis#obcluster",
      "password": "",
      "sys-user-name": "root@sys",
      "sys-password": "",
      "connection-pool-size": 500
    }
  }
}
```
# 测试命令参考
- 测试各命令的 value 大小固定为 1024 字节
- 推荐测试并发压力为 -t 6 -c 50
- 以下均为读取或写入 10GB 大小数据为基准，给出测试命令参考，可根据实际数据大小调整key-maximum范围
## SET
```
memtier_benchmark
         -s xx.xx.xx.xx
         -p 8085
         -t 6
         -c 50
         -n 34952
         --pipeline=1
         --distinct-client-seed
         --random-data
         --data-size=1024
         --key-prefix=kv_
         --key-maximum=10485760
         --key-minimum=1
         --json-out-file=modis_memtier.json
         --command=set __key__ __data__
         --command-key-pattern=P
```
## Get
```
memtier_benchmark
         -s xx.xx.xx.xx
         -p 8085
         -t 6
         -c 50
         -n 34952
         --pipeline=1
         --distinct-client-seed
         --random-data
         --data-size=1024
         --key-prefix=kv_
         --key-maximum=10485760
         --key-minimum=1
         --json-out-file=modis_memtier.json
         --command=get __key__
         --command-key-pattern=P
```
## INCR
```
memtier_benchmark
         -s xx.xx.xx.xx
         -p 8085
         -t 6
         -c 50
         -n 34952
         --pipeline=1
         --distinct-client-seed
         --random-data
         --data-size=1024
         --key-prefix=kv_
         --key-maximum=10485760
         --key-minimum=1
         --json-out-file=modis_memtier.json
         --command=incr __key__
         --command-key-pattern=P
```
## LPUSH
```
memtier_benchmark
         -s xx.xx.xx.xx
         -p 8085
         -t 6
         -c 50
         -n 34952
         --pipeline=1
         --distinct-client-seed
         --random-data
         --data-size=1024
         --key-prefix=kv_
         --key-maximum=10485760
         --key-minimum=1
         --json-out-file=modis_memtier.json
         --command=lpush __key__ __data__
         --command-key-pattern=P
```
## LPOP
```
memtier_benchmark
         -s xx.xx.xx.xx
         -p 8085
         -t 6
         -c 50
         -n 34952
         --pipeline=1
         --distinct-client-seed
         --random-data
         --data-size=1024
         --key-prefix=kv_
         --key-maximum=10485760
         --key-minimum=1
         --json-out-file=modis_memtier.json
         --command=lpop __key__
         --command-key-pattern=P
```
## SADD
```
memtier_benchmark
         -s xx.xx.xx.xx
         -p 8085
         -t 6
         -c 50
         -n 34952
         --pipeline=1
         --distinct-client-seed
         --random-data
         --data-size=1024
         --key-prefix=kv_
         --key-maximum=10485760
         --key-minimum=1
         --json-out-file=modis_memtier.json
         --command=sadd __key__ __data__
         --command-key-pattern=P
```
## SPOP
```
memtier_benchmark
         -s xx.xx.xx.xx
         -p 8085
         -t 6
         -c 50
         -n 34952
         --pipeline=1
         --distinct-client-seed
         --random-data
         --data-size=1024
         --key-prefix=kv_
         --key-maximum=10485760
         --key-minimum=1
         --json-out-file=modis_memtier.json
         --command=spop __key__
         --command-key-pattern=P
```
## HSET
```
memtier_benchmark
         -s xx.xx.xx.xx
         -p 8085
         -t 6
         -c 50
         -n 34952
         --pipeline=1
         --distinct-client-seed
         --random-data
         --data-size=1024
         --key-prefix=kv_
         --key-maximum=10485760
         --key-minimum=1
         --json-out-file=modis_memtier.json
         --command=hset __key__ constkey __data__
         --command-key-pattern=P
```
## HGET
```
memtier_benchmark
         -s xx.xx.xx.xx
         -p 8085
         -t 6
         -c 50
         -n 34952
         --pipeline=1
         --distinct-client-seed
         --random-data
         --data-size=1024
         --key-prefix=kv_
         --key-maximum=10485760
         --key-minimum=1
         --json-out-file=modis_memtier.json
         --command=hget __key__ constkey
         --command-key-pattern=P
```
## ZADD
```
memtier_benchmark
         -s xx.xx.xx.xx
         -p 8085
         -t 6
         -c 50
         -n 34952
         --pipeline=1
         --distinct-client-seed
         --random-data
         --data-size=1024
         --key-prefix=
         --key-maximum=10485760
         --key-minimum=1
         --json-out-file=modis_memtier.json
         --command=zadd __key__ __key__ constkey
         --command-key-pattern=P
```