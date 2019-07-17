# 使用手册

## 安装

1. 直接下载最新的可执行文件。
2. 编译安装请执行 `make` ，编译后的可执行文件在 `bin/` 目录。<br/>因为使用了 `Go` 的 `module` 来管理依赖包，请确保 `Go` 版本 `>1.11`，建议使用最新版本。

## 启动

所有的启动参数都有默认值，详细的说明见下面的参数配置章节，这里只需要注意默认的端口是 `6380`，请保证端口没有被占用，默认的日志会存放在当前路径的 `logs/` 目录下。启动请执行 `appdaemon`，成功后会打印如下日志：

```
2019/07/17 18:53:54 ERROR jobext.JobManager.LoadJobs: open logs/jobs.json: no such file or directory (logs/jobs.json)
2019/07/17 18:53:54 INFO server started (listening on :6380)
```

__注意__：其中第一行的错误请忽略，无需在意。
