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

## 创建一个定时任务

首先，需要了解下如何和服务端交互，这里使用的是 `redis` 协议，所以可以使用所有的 `redis` 客户端进行交互操作。

我这里使用 `redis-cli` 来和服务端交互。请输入如下命令来连接到服务端：

```shell
redis-cli -h 127.0.0.1 -p 6380
``` 

连接成功后，我们使用 `task.add` 命令创建一个任务，这个任务每隔 `10` 秒打印出一行 `hello`。

```
127.0.0.1:6380> task.add hello "*/10 * * * * * *" echo hello
OK
```

解释下各参数的意思：
1. 第一个参数是任务的名称；
2. 第二个参数是定时任务的执行规则；
3. 后面的参数是具体执行命令。

__注意__：定时任务的规则和 `crontab` 的规则类似，但支持的粒度是秒级，具体请参考 [这里](https://github.com/gorhill/cronexpr#implementation) 的说明。

上面命令打印的内容会输出到：`logs/task_hello.output` 文件中，内容如下：

```
hello
hello
hello
 ...
```

创建成功后，我们使用 `task.list` 命令可以查看所有的任务列表：

```
127.0.0.1:6380> task.list
1) "2019-07-17 19:18:20 | hello | */10 * * * * * * | echo hello"
```

使用 `|` 分割开的数据分别是：
1. 最后一次任务执行时间；
2. 任务名称；
3. 任务规则；
4. 任务命令。

最后，我们可以使用 `task.delete` 命令删除一个任务：

```
127.0.0.1:6380> task.delete hello 10
OK
```

__注意__：最后一个参数是最长等待任务退出的时间（单位：秒），不传或者传 `0` 表示立即返回，任务可能几秒钟后才实际退出，如果需要同步判断任务状态，请传入合适的等待时间。

## 常驻任务

常驻任务的添加方法如下，和定时任务的唯一区别是第二个参数，要么传空（`""`），要么传需要创建的进程数量。

```
127.0.0.1:6380> task.add getipinfoloop 2 php scripts/getipinfoloop.php
OK
127.0.0.1:6380> task.list
1) "2019-07-17 20:21:02 | getipinfoloop_000 |  | php scripts/getipinfoloop.php"
2) "2019-07-17 20:21:02 | getipinfoloop_001 |  | php scripts/getipinfoloop.php"
```

__注意__：这里的时间是常驻任务 __上报__ 时间。

如果需要平滑退出，常驻任务的命令需要处理 `SIGTERM` 信号，因为在任务退出时，`appdaemon` 进程会向任务经常发送此信号。如下是 `scripts/getipinfoloop.php` 中的示例：

```php
$signalhandler = function ($signo) {
    if ($signo == SIGINT) {
        printf("\n");
    }
    printf(
        "[%s] recv signal: %d\n",
        date('Y-m-d H:i:s'),
        $signo
    );
    exit(0);
};

pcntl_signal(SIGINT, $signalhandler);
pcntl_signal(SIGHUP, $signalhandler);
pcntl_signal(SIGTERM, $signalhandler);
```

此外，任务经常需要每隔一段时间向 `appdaemon` 进程上报消息表明当前运行正常，如果超过配置的上报时间，`appdameon` 会发送 `SIGKILL` 信号，立即杀死任务进程，并创建一个新的任务进程。

上报的方式是将当前的时间戳写入指定文件，该文件的路径可以通过环境变量 `TASK_STATUS_FILE` 获得，示例代码如下：

```php
if ($statusfile = getenv("TASK_STATUS_FILE")) {
    file_put_contents($statusfile, $now);
}
```

## 自启动任务

所谓自启动任务就是随 `appdaemon` 启动的任务，任务信息保存在配置文件中，可以理解为 `task.add` 的参数保存在配置文件中。`config.yaml.inc.tasks.yaml` 中是一个示例配置：

```yaml
tasks:
  - name: getipinfo
    rule: "*/10 * * * * * *"
    args: [php, scripts/getipinfo.php]
  - name: getipinfoloop
    rule: 2
    args: [php, scripts/getipinfoloop.php]
```

其中字段意思同 `task.add` 参数：

- `name`：任务名称；
- `rule`：定时任务规则或者常驻任务进程数；
- `args`：任务命令。

__注意__：默认自启动任务是没有开启的，开启需要使用 `appdaemon -enable-predefined-tasks` 。

## `lua` 脚本任务



## 配置详解

## 其他重要文件

