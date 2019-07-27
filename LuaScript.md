`lua` 脚本任务是一种常驻任务，通过内置的 `newcron` 方法也可以支持定时执行。

## 快速试用

1. 登录 [PWD](https://labs.play-with-docker.com/) 并创建实例；
2. 复制如下脚本在命令行执行：
```shell
bash -c '
set -x
repodir=appdaemon
versiontag=$(curl -s https://api.github.com/repos/kimkit/appdaemon/tags | grep "\"name\"" | awk -F"\"" "{print \$4}" | head -n 1)
rm -rf $repodir
git clone https://github.com/kimkit/appdaemon.git $repodir
cd $repodir
mkdir bin
wget -O bin/appdaemon.linux https://github.com/kimkit/appdaemon/releases/download/$versiontag/appdaemon.linux.$versiontag
chmod +x bin/appdaemon.linux
docker build -t appdaemon .
docker-compose rm -f
docker-compose up
'
```
3. 访问 `7982` 端口，输入账号密码 `admin:abc123` 。

## 启动 `lua` 脚本任务支持

默认 `appdaemon` 并未开起 `lua` 脚本任务支持。如需开起操作如下：

1. 导入 `scripts/db.sql` 到数据库；
2. 配置文件中添加 `lua` 脚本任务相关配置，具体参考 `config.yaml.inc.luascript.yaml` 配置文件，下面会详细说明配置字段含义；
3. 启动命令添加 `-enable-lua-script` 参数，具体如下：

```shell
appdaemom -enable-lua-script
```

下面说明下配置字段的含义：

- `dbconfig`：数据库连接配置；
  - `dsn`：数据库连接相关参数，具体请查看 [这里](https://github.com/go-sql-driver/mysql#dsn-data-source-name)；
- `idname`：自增字段名称，用于遍历所有任务，默认为 `id`；
- `idinit`：自增字段起始值，默认为 `0`；
- `filterpefix`：自动启动的脚本过滤前缀；
- `libs`：自定义的 `lua` 脚本，可以定义一些常用函数；
- `bootstrap`：启动任务脚本。

## 可视化管理界面

`appdaemon` 已集成一个简单的管理界面。请确保已配置好 `config.yaml.inc.luascript.yaml` 及 `config.yaml.inc.ui.yaml` 中涉及的选项，然后执行如下命令启动管理界面：

```shell
appdaemon -ui
```

然后在浏览器打开 `http://localhost:7982` 访问。

管理界面相关的参数说明如下：

- `addr`：管理界面监听地址；
- `salt`：用于登录 `token` 加密的 `key` ；
- `user`：登录账号和密码。

## `lua` 扩展

### 全局变量

- `jobname`：系统任务名称；
- `scriptname`：脚本名称；
- `scriptmd5sum`：脚本 `MD5` 值；
- `scripttag`：脚本标签；
- `scriptargs`：脚本参数；
- `outputhook`：输出钩子函数。

输出钩子函数请参考 `config.yaml.inc.luascript.yaml` 中配置，管理页面查看的日志是从数据库中读取，所以该函数请配置成向数据库写入。

如需脚本带参数执行，请使用 `redis` 客户端调用如下命令：

```
luascript.runner <scriptname> <scripttag> [scriptargs...]
```

### 扩展方法

如下是内置的方法，此外可以通过 `libs` 配置添加自定义的变量和方法。

```lua
-- 打印到日志文件(logs/luascript_*.output),格式同Go
-- 请使用此方法代替原生的`print`方法
printf("%v: %v", jobname, scriptname)
-- 休眠一段时间 (单位:毫秒)
sleep(500)
-- 生成UUID
str = uuid()
-- 生成MD5
str = md5("hello")
-- 去除前后字符
str = trim(" hello ") -- 去除前后空白
str = trim(" hello ", "", "left") -- 去除前面空白
str = trim(" hello ", "", "right") -- 去除后面空白
str = trim("*hello*", "*") -- 去除前后星号
str = trim("*hello*", "*", "left") -- 去除前面星号
str = trim("*hello*", "*", "right") -- 去除前后星号
-- 字符串分割
arr = split("a|b|c", "|")
-- 构造url查询字符串
str = querybuild({a = 1, b = 2})
-- 解析url查询字符串
map = queryparse("a=1&b=2")
-- json序列化
str = jsonencode({a = 1, b = 2})
-- json反序列化
map = jsondecode('{"a":1,"b":2}')
-- 创建定时任务对象
-- 语法参考: https://github.com/gorhill/cronexpr#implementation
cron = newcron("*/10 * * * * * *")
nexttime = cron:next() -- 获取下一次定时任务的时间
-- 打印日志
log.info("%v: %v", jobname, scriptname)
log.error("%v: %v", jobname, scriptname)
log.warning("%v: %v", jobname, scriptname)
log.debug("%v: %v", jobname, scriptname)
-- http客户端
-- name是http实例名称 (默认会有一个: #)
res, err = http.get(name, url, datamap, headermap)
printf("%v %v %v %v", res.statuscode, res.header, res.body)
res, err = http.post(name, url, datamap, headermap)
printf("%v %v %v %v", res.statuscode, res.header, res.body)
-- redis客户端
-- name是http实例名称 (默认会有一个: #, 连到本地实例)
res, err = redis.call(name, "get", "a")
res, err = redis.pipeline(name, {
    {"get", "a"},
    {"get", "b"},
})
-- db客户端
-- name是db实例名称 (默认会有一个: #, 连到lua脚本配置的数据库)
res, err = db.query(name, sql, args...)
ret, err = db.exec(name, sql, args...)
id, err = db.insert(name, sql, args...)
tx, err = db.begin(name) -- 事务
res, err = tx:query(sql, args...)
ret, err = tx:exec(sql, args...)
id, err = tx:insert(sql, args...)
err = tx:commit()
err = tx:rollback()
-- 获取服务器IP列表
arr = getserveriplist()
-- 根据网卡名称获取服务器IP列表
arr = getserveriplistbyname("eth1")
-- 获取服务端端口
num = getserverport()
-- 创建redis代理对象 (用于appdameon命令代理)
proxy = newredisproxy()
res, err = proxy:call("job.list")
res, err = proxy:pipeline({
    {"job.list"}
})
```

如下是一个定时任务的示例：

```lua
if cron == nil then cron = newcron("*/10 * * * * * *") end
if nexttime == nil then nexttime = cron:next() end

now = os.time()
if now >= nexttime then
    log.debug("%v: ...", jobname)
    nexttime = cron:next()
else
    sleep(200)
end
```

__注意__：`lua` 脚本是在一个循环体中重复执行的，所以在赋值时需要判断变量是否已经赋过值。