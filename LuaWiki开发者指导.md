LuaWiki是由Alexander Misel推动的一个Wiki引擎开发计划。LuaWiki的目标是实现一个能够独立运行的Wiki软件，而它目前只实现了一个核心（即Wikitext解析器）。

在LuaWiki的GitHub repo中有两个project：MediaWiki parser和LuaWiki editing。前者主要由Alexander Misel维护，当然也欢迎真的感兴趣的朋友参与；后者欢迎广泛的开发者参与实现。

LuaWiki整体的技术栈就是Nginx+Lua，基本等同于OpenResty的应用。OpenResty、Lua、Nginx的相关知识都对LuaWiki是有帮助的。

开发LuaWiki首先需要确保能够顺利运行LuaWiki并查看一些示例条目。Readme文件给出了成功运行LuaWiki的方法。如果有任何疑问，可以直接联系Alexander Misel解决。

下面我将以简单的注册功能为例介绍Nginx+Lua中后台API常见的写法。这个功能的实现分为两部分：

1. 在nginx.conf建立路由
2. 在register.lua中编写相关业务逻辑

首先来看nginx.conf里写了什么

```nginx
location /register {
    lua_code_cache off;
    default_type 'application/json;charset=utf-8';
    content_by_lua_file luawiki/register.lua;
}
```

第一句`lua_code_cache off`的作用是禁用Lua缓存的操作。这样写对调试程序有帮助，如果是生产环境要关掉。第二句是设置默认的内容编码，不必多说。第三句则是核心，指明了这个路由用哪个Lua文件进行处理。这里就是luawiki文件夹里的register.lua文件。

下面就来看register.lua。

---

在Lua中，使用require语法来引入其他的库。这里引入了cjson这个库，它是一个非常快的JSON编解码库

```lua
local cjson = require('cjson')
```

然后是判断请求的类型，这是一个POST接口，所以我们把其他请求类型的排出掉，返回错误信息。

```lua
if ngx.var.request_method ~= 'POST' then
  ngx.status = ngx.HTTP_NOT_ALLOWED
  ngx.say(cjson.encode({
    error = 'Only POST method is allowed!'
  }))
  return
end
```

只要在全局环境return，那么这个Lua就算结束了。不需要像标准Lua那样`os.exit()`。在Lua中可以直接使用众多Nginx变量，其中`request_method`就是Nginx变量。Nginx提供了什么变量可以从Nginx的[官方文档](http://nginx.org/en/docs/varindex.html)查到，当然各位也可以在需要的时候直接Google，像各种连接相关的变量基本上都是有的。

接下来我们引入MySQL的连接库，以及防止注入的`quote_sql_str`函数

```lua
local mysql = require('resty.mysql')
local inspect = require('inspect')
local db, err = mysql:new()
local wrap = ngx.quote_sql_str
```

---

接下来正式开始处理请求了。首先需要读取请求body

```lua
ngx.req.read_body()
```

只有写了这句话，我们才能用上请求body里的内容。否则默认情况下，我们是不会把body读取出来的。

我们的register接口就是在body里面POST两个参数，username和password。所以需要把参数取出来

```lua
local post_args = ngx.req.get_post_args()

if not post_args.username or post_args.username == '' or
    not post_args.password or post_args.password == '' then
  ngx.status = ngx.HTTP_BAD_REQUEST
  ngx.say(cjson.encode({
    error = 'Username or password is empty!'
  }))
  return
end
```

这里判断了如果username或password为空就异常退出，并在body里写明原因。

下面一段比较长。我会在注释里解释代码做了什么。

```lua
-- Lua中的pcall就像其他语言的try...catch。
-- 虽然如果不pcall的话，错误也会被全局捕获，但我们希望自己处理错误
local flag, content = pcall(function()
  local err, errcode, sqlstate = '', '', ''
  local ok, res
  
  -- 处理SQL错误的通用函数
  local function sql_error(msg)
    error(msg .. ': ' .. err .. ': ' .. errcode .. ' ' .. sqlstate)
  end

  -- 创建数据库连接
  ok, err, errcode, sqlstate = db:connect{
    host = "127.0.0.1",
    port = 3306,
    database = "zhwiki",
    user = "root",
    password = "123456",
    charset = "utf8mb4",
    max_packet_size = 1024 * 1024,
  }
  -- 如果连接不上，就报错跳出
  if not ok then sql_error('failed to connect') end
  
  -- 检查是否有重复的用户名
  res, err, errcode, sqlstate = -- get user_id whose user_name is the same as new username
    db:query("SELECT user_id FROM user WHERE user_name = " .. wrap(post_args.username), 1)
  -- 如果查询出问题，就报错跳出
  if not res then sql_error('bad result') end
  
  -- 如果查询正常，那么我们拿出第一条结果
  local res = res[1]
  -- 有结果的话，那就是重复用户名，返回错误跳出
  if res then error('Username duplicate!') end
 
  -- 创建帐号，用wrap函数包裹来自用户的参数
  -- 这是为了避免SQL注入
  res, err, errcode, sqlstate = -- get user_id whose user_name is the same as new username
    db:query("INSERT INTO user (user_name, user_password, user_newpassword, user_email, user_touched) VALUES (" ..
      wrap(post_args.username) .. "," .. wrap(post_args.password) .. ",'',''," ..
      wrap(os.date('%Y%m%d%H%M%S', os.time())) .. ")")
  -- 如果查询出问题，就报错跳出
  if not res then sql_error('bad result') end
end)
```

在用完数据库之后，记着把连接关掉

```lua
db:close()
```

最后几行其实是pcall中error的处理

```lua
if not flag then
  ngx.status = ngx.HTTP_INTERNAL_SERVER_ERROR
  ngx.say(cjson.encode({
    error = content
  }))
  return
end
```

事实上如果正常注册帐号也可以返回一个成功的信息，但没有写。总而言之，LuaWiki是一个欢迎大家共同完成的项目。