# 使用手册

## 安装

1. 直接下载最新的可执行文件。
2. 编译安装请执行 `make` ，编译后的可执行文件在 `bin/` 目录。<br/>因为使用了 `Go` 的 `module` 来管理依赖包，请确保 `Go` 版本 `>1.11`，建议使用最新版本。

## 启动服务端

所有的启动参数都有默认值，详细的说明见下面的参数配置章节，这里只需要注意默认的端口是 `6380`，请保证端口没有被占用，默认的日志会存放在当前路径的 `logs/` 目录下。启动请执行 `appdaemon`，成功后会打印如下日志：

```
2019/07/17 18:53:54 ERROR jobext.JobManager.LoadJobs: open logs/jobs.json: no such file or directory (logs/jobs.json)
2019/07/17 18:53:54 INFO server started (listening on :6380)
```

__注意__：其中第一行的错误请忽略，无需在意。

## 创建第一个任务

首先，需要了解下如何和服务端交互，这里使用的是 `redis` 协议，所以可以使用所有的 `redis` 客户端进行交互操作。

我这里使用 `redis-cli` 来和服务端交互。请输入如下命令来连接到服务端：

```shell
redis-cli -h 127.0.0.1 -p 6380
``` 

连接成功后，我们使用 `task.add` 命令创建一个任务，这个任务每隔 `10` 秒打印出一行 `hello`。

```
127.0.0.1:6380> task.add hello "*/10 * * * * * *" echo hello
```

解释下各参数的意思：
1. 第一个参数是任务的名称；
2. 第二个参数是定时任务的执行规则；
3. 后面的参数是具体执行命令。

__注意__：定时任务的规则和 `crontab` 的规则类似，但支持的粒度是秒级，具体请参考 [这里](https://github.com/gorhill/cronexpr#implementation) 的说明。

创建成功会返回 `OK`，我们可以使用 `task.list` 查看所有的任务列表：
