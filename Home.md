# 使用手册

`appdaemon` 是一个比 `crontab` 更易于管理的任务管理系统。

## 安装

1. 直接下载最新的可执行文件。
2. 编译安装请执行 `make` ，编译后的可执行文件在 `bin/` 目录。<br/>因为使用了 `Go` 的 `module` 来管理依赖包，请确保 `Go` 版本 `>=1.11`，建议使用最新版本。

## 启动服务端

所有的启动参数都有默认值，详细的说明见下面的 [参数配置](#参数配置) 章节，这里只需要注意默认的端口是 `6380`，请保证端口没有被占用，默认的日志会存放在当前路径的 `logs/` 目录下。

启动请执行 `appdaemon`，成功后会打印如下日志：

```
2019/07/17 18:53:54 ERROR jobext.JobManager.LoadJobs: open logs/jobs.json: no such file or directory (logs/jobs.json)
2019/07/17 18:53:54 INFO server started (listening on :6380)
```

__注意__：其中第一行的错误请忽略，无需在意，如需查看支持的参数请执行 `appdaemon -h`。

## 创建一个定时任务

首先，需要了解下如何和服务端交互，这里服务端使用的是 `redis` 协议，所以可以使用所有的 `redis` 客户端进行交互操作。

我这里使用 `redis-cli` 来和服务端交互。请输入如下命令来连接到服务端：

```shell
redis-cli -h 127.0.0.1 -p 6380
``` 

连接成功后，我们使用 `task.add` 命令来创建一个任务，这个任务每隔 `10` 秒打印出一行 `hello`。

```
127.0.0.1:6380> task.add hello "*/10 * * * * * *" echo hello
OK
```

解释下各参数的意思：
1. 第一个参数是任务的名称；
2. 第二个参数是定时任务的执行规则；
3. 后面的参数是具体的执行命令。

__注意__：定时任务的规则和 `crontab` 的规则类似，但能精确到秒，具体请参考 [这里](https://github.com/gorhill/cronexpr#implementation) 的说明。

上面命令打印的内容会输出到 `logs/task_hello.output` 文件中，内容如下：

```
hello
hello
hello
.....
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

__注意__：最后一个参数是最长等待任务退出的时间（单位：秒），不传或者传 `0` 表示立即返回（任务可能几秒钟后才实际退出），如果需要同步判断任务状态，请传入合适的等待时间。

## 常驻任务

常驻任务的添加方法如下，和定时任务的唯一区别是第二个参数：创建进程的数量，传空（`""`）代表创建 `1` 个进程。

```
127.0.0.1:6380> task.add getipinfoloop 2 php scripts/getipinfoloop.php
OK
127.0.0.1:6380> task.list
1) "2019-07-17 20:21:02 | getipinfoloop_000 |  | php scripts/getipinfoloop.php"
2) "2019-07-17 20:21:02 | getipinfoloop_001 |  | php scripts/getipinfoloop.php"
```

__注意__：这里的时间是常驻任务 __上报__ 时间，任务规则始终为空。

如果需要平滑退出，常驻任务的命令需要处理 `SIGTERM` 信号，因为在任务退出时，`appdaemon` 进程会向任务进程发送此信号。如下是 `scripts/getipinfoloop.php` 中的示例：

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
pcntl_signal(SIGTERM, $signalhandler); // 注册信号处理方法
```

此外，任务进程需要每隔一段时间向 `appdaemon` 进程上报消息表明当前运行正常，如果超过配置的最大上报时间，`appdameon` 会发送 `SIGKILL` 信号，立即杀死任务进程，并创建一个新的任务进程。

上报的方式是将当前的时间戳写入指定文件，该文件的路径可以通过环境变量 `TASK_STATUS_FILE` 获得，示例代码如下：

```php
if ($statusfile = getenv("TASK_STATUS_FILE")) {
    file_put_contents($statusfile, $now);
}
```

## 自启动任务

所谓自启动任务就是随 `appdaemon` 启动的任务，任务信息保存在配置文件中，可以理解为 `task.add` 的参数保存在配置文件中。`config.yaml.inc.tasks.yaml` 是一个示例配置：

```yaml
tasks:
  - name: getipinfo
    rule: "*/10 * * * * * *"
    args: [php, scripts/getipinfo.php]
  - name: getipinfoloop
    rule: 2
    args: [php, scripts/getipinfoloop.php]
```

其中字段的意思同 `task.add` 参数：

- `name`：任务名称；
- `rule`：定时任务规则或者常驻任务进程数；
- `args`：任务命令。

__注意__：默认自启动任务是没有开启的，开启请使用 `appdaemon -enable-predefined-tasks` 。

## 参数配置

首先说下，配置文件默认是当前目录下的 `config.yaml`，可以通过 `-c` 参数指定其他文件。

此外，配置文件支持多文件，所有满足 `<file>.inc.*` 规则的文件都会被加载。 例如：`config.yaml.inc.tasks.yaml`。 

自启动任务和 `lua` 脚本任务的配置如上章节已说明，这里只说明下基础配置：

```yaml
daemon: false
addr: 0.0.0.0:6380
passwords:
  - admin:abc123
logsdir: logs
reportinterval: 10
stoptimeout: 10
```

具体参数说明如下：

- `daemon`：是否后台执行（可以使用参数 `-disable-dameon` 强制不在后台执行）；
- `addr`：服务端监听地址；
- `passwords`：授权密码列表（格式：`账号:密码`）；
- `logsdir`：日志目录；
- `reportinterval`：常驻任务最大上报间隔；
- `stoptimeout`：停止任务最大等待时间（超过时间未退出则会强杀）。

## 其他重要文件

- `logs/appdaemon.pid`：`appdaemon` 进程PID文件；
- `logs/appdaemon.log`：`appdaemon` 日志文件；
- `logs/jobs.json`：`appdaemon` 退出时保存运行中任务的文件；
- `logs/task_<name>.status`：任务上报文件；
- `logs/task_<name>.output`：任务标准输出文件；
- `logs/luascript_<name>.output`：`lua` 脚本输出文件（使用 `printf` 方法）。
