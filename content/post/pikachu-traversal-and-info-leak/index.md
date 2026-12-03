---
title: "Pikachu 靶场实战：目录遍历与敏感信息泄露"
date: 2026-12-03
slug: pikachu-traversal-and-info-leak
description: "两关都是「读」：一关用 ../ 把文件名读出目录，读到站点外的 Apache 配置；一关什么工具都不用，靠 HTML 注释、错误提示和 Cookie 把账号和哈希一点点捡回来。"
categories:
    - 网络安全
tags:
    - 目录遍历
    - 敏感信息泄露
    - 账号枚举
    - Pikachu
---

这两关没有代码执行，也不写文件，本质都是**信息外流**：目录遍历是把不该给的文件读出来，敏感信息泄露是该藏的细节没藏住。一个靠构造路径，一个靠多看一眼。

<!--more-->

## 一、目录遍历

### 1.1 关卡逻辑

页面是两个链接，点进去读两篇小短文：

```html
<a href="dir_list.php?title=jarheads.php">we're jarheads!</a>
<a href="dir_list.php?title=truman.php">Truman's word!</a>
```

后端只有三行关键代码：

```php
if(isset($_GET['title'])){
    $filename=$_GET['title'];
    //这里直接把传进来的内容进行了require(),造成问题
    require "soup/$filename";
}
```

`soup/` 是固定前缀，`$filename` 原样拼接，中间没有过滤。

<!-- 截图位置：目录遍历页面的两个正常链接（读取 soup 目录下的小短文） -->
![目录遍历页面的正常功能](dir-list.png)

### 1.2 往上跳，先把层数数对

`soup/..` 就回到 `vul\dir\`，于是能读到同目录的兄弟文件：

```
dir_list.php?title=../dir.php
```

结果是"目录遍历 > 概述"那个介绍页——`dir.php` 本身就是概述页。能跳出 `soup`，这关就成立了。

**层数要从 `soup/` 算，不是从 `dir/` 算**，这是最容易数错的地方：

```
soup → dir → vul → pikachu → WWW → phpstudy_pro → D:\
       1     2      3        4         5            6
```

| 目标 | payload |
| --- | --- |
| `vul\dir\dir.php` | `../dir.php` |
| `pikachu\index.php` | `../../../index.php` |
| `pikachu\assets\css\...` | `../../../assets/css/...` |
| `phpstudy_pro\Extensions\...` | `../../../../../Extensions/...` |

### 1.3 读站点外的文本文件

`require` 有个容易忽略的行为：**它不按扩展名判断，任何文件都当 PHP 代码解析**，没有 `<?php` 标签的部分就原样输出成页面正文。

所以读一个 CSS 文件，就能让它整段源码显示在页面上：

```
dir_list.php?title=../../../assets/css/fonts.googleapis.com.css
```

<!-- 截图位置：穿越 3 层读取站点 CSS 文件，@font-face 原文输出在面包屑上方 -->
![穿越读取 CSS 文件源码](dir-css.png)

再往上跳两级，越过 `pikachu` 和 `WWW`，读 Apache 主配置：

```
dir_list.php?title=../../../../../Extensions/Apache2.4.39/conf/httpd.conf
```

<!-- 截图位置：穿越 5 层读取 Apache 主配置文件 httpd.conf 全文 -->
![穿越读取 Apache 主配置文件](dir-httpdconf.png)

回显里最值钱的是这段：

```
Define SRVROOT "D:/phpstudy_pro/Extensions/Apache2.4.39"
ServerRoot "${SRVROOT}"
```

服务器真实安装路径、模块清单、`Listen` 端口、`DocumentRoot` 站点根，全在里面。拿到之后找上传目录、找日志、判断中间件版本都有依据。

### 1.4 win.ini 的"假跨盘"

网上很多教程写这一关用 `../../../../../../Windows/win.ini` 能读到系统文件。实测确实读出了内容：

```
; for 16-bit app support
[fonts]
[extensions]
[mci extensions] [files] [Mail] MAPI=1
```

但**这不是跨盘穿越成功**，别把它当证据。我做了两组验证：

1. 靶场在 `D:` 盘，`../` 数到 6 层正好停在 `D:\`。而 `D:\Windows` 存在（是 IDA 的目录），里面**没有** `win.ini`；直接让 PHP 解析 `D:\...\soup\..×6\Windows\win.ini`，`realpath()` 返回 `false`。
2. `php.ini` 里 `include_path = .;C:\php\pear`。PHP 找不到相对路径时，会把 include_path 每一项拼到前面再试：

```php
realpath("C:/php/pear/soup/../../../../../../Windows/win.ini")
// => C:\Windows\win.ini
```

`C:\php\pear` 拼上去后，后面一串 `../` 一路归一化到 `C:\`，多余部分被盘根吃掉，最后落在 `C:\Windows\win.ini`。

所以 **4 层、5 层、6 层、7 层响应长度完全一致**（都是 33404 字节）——不管多写几层，最终都指向同一个文件。跨盘本身不成立，这是 include_path 兜底的意外命中，换台机器就复现不了。

## 二、敏感信息泄露

这一关没有漏洞可打，考的是"信息从哪漏出来的"。页面只有一个登录框：

<!-- 截图位置：敏感信息泄露关卡登录页（findabc.php） -->
![信息泄露关卡的登录页](infoleak-login.png)

三处泄露，性质各不相同。

### 2.1 模板注释里的测试账号

`Ctrl+U` 查看源代码，搜"测试账号"，在表单结束位置能找到：

```html
</div><!-- 测试账号:lili/123456-->
```

对应 `findabc.php` 的结构：

```html
<div class="form_main">
    ...
    </form>
    <?php echo $html;?>
</div><!-- 测试账号:lili/123456-->
```

开发者写模板时顺手把调试账号记在注释里，以为用户看不见。但注释是随 HTML 一起发到浏览器的，`Ctrl+U` 就是原样还原。

用它登录 `lili / 123456`：

<!-- 截图位置：用注释里的测试账号 lili/123456 登录成功后的 abc.php 页面 -->
![用注释里的测试账号登录成功](infoleak-abc.png)

登录成功即证明凭证有效。`abc.php` 里是王小波《黄金时代》的选段，本身没有敏感数据，但"凭证被注释泄露"已经发生。

### 2.2 错误提示成了账号枚举探针

登录失败分了两个分支：

```php
if(mysqli_num_rows($res_user) == 1){
    $html.="<p class='notice'>您输入的密码错误</p>";   // 账号存在
}else{
    $html.="<p class='notice'>您输入的账号错误</p>";   // 账号不存在
}
```

存在的账号配错密码：

<!-- 截图位置：username=lucy 配错密码，提示"您输入的密码错误"说明账号存在 -->
![存在的账号配错密码：密码错误](infoleak-pass-wrong.png)

不存在的账号：

<!-- 截图位置：username=admin 不存在于 member 表，提示"您输入的账号错误" -->
![不存在的账号：账号错误](infoleak-account-wrong.png)

```
findabc.php?username=lucy&password=1&submit=1    → 您输入的密码错误
findabc.php?username=admin&password=1&submit=1   → 您输入的账号错误
```

两种提示分开，等于送了一个"账号是否存在"的探测器。拿字典跑一遍能筛出全部有效账号，再针对性爆破，命中率比盲爆高一个数量级。

**注意**：`admin` 报"账号错误"是正常的——这关查的是 `member` 表，`admin` 在 `users` 表里（越权那关用的）。所以枚举结果只说明"在 member 表里有没有"。

### 2.3 Cookie 里塞了密码 md5

登录成功后，服务端写了两个 Cookie：

```php
setcookie('abc[uname]',$_GET['username'],time()+36000);
setcookie('abc[pw]',md5($_GET['password']),time()+36000);
//登录时，生成cookie,10个小时有效期，供其他页面判断
```

F12 打开控制台，输入 `document.cookie`：

```javascript
> document.cookie
'abc[uname]=lili; abc[pw]=e10adc3949ba59abbe56e057f20f883e'
```

`abc[pw]` 就是 `md5('123456')`：

```
e10adc3949ba59abbe56e057f20f883e
```

在线 md5 反查或本地 `echo -n 123456 | md5sum`，一秒还原明文。哈希下发客户端等于把口令交出去：md5 无盐、不加迭代，字典一撞就穿；这串值还要在浏览器里躺 10 个小时，任何能读到 Cookie 的东西都能拿走。

顺带一提，`abc[uname]` / `abc[pw]` 是数组写法，PHP 会解析成 `$_COOKIE['abc']['uname']`。如果后续页面只靠这两个值判断是否登录，还能直接伪造。

## 三、把两关串起来看

| 泄露点 | 位置 | 拿到什么 | 怎么用 |
| --- | --- | --- | --- |
| 任意文件读取 | `require "soup/$filename"` | 站点外配置文件 | 摸清路径、端口、模块，规划后续攻击 |
| HTML 注释 | `findabc.php` 模板末尾 | 可用账号 `lili/123456` | 直接登录 |
| 错误提示差异 | 登录失败分支 | 账号存在性 | 枚举用户名，缩小爆破范围 |
| Cookie | `setcookie('abc[pw]', md5(...))` | 密码哈希 | 离线撞字典还原明文 |

单独看每一处都不致命。串起来就是：**读配置摸清环境 → 枚举出用户名 → 撞出密码 → 登录拿更多数据**。信息泄露的价值从来不在单点，而在于它能把别的漏洞的门槛降下来。

## 四、防御

**针对文件读取**

1. 文件名走白名单映射，`title=jarheads` 对应固定文件，不接受路径。
2. 必须动态拼路径时，`basename()` 剥掉目录部分，再用 `realpath()` 校验结果落在允许目录内。
3. `include_path` 只留 `.`，不要放全局目录，避免"歪打正着"式兜底。
4. 用 `open_basedir` 把脚本限制在站点目录，跨目录直接报错。
5. 别依赖扩展名做安全判断——`require` 不认扩展名，配置、样式、日志都能被当代码读。

**针对信息泄露**

1. 发布前清理模板注释里的调试账号、内网地址，把"检查 `<!-- -->`"放进上线清单。
2. 登录失败统一提示"用户名或密码错误"，不区分哪一项错了；同时对同一 IP/账号做失败次数限制。
3. Cookie 只放随机会话 ID，凭证、哈希、权限级别留在服务端；加 `HttpOnly`、`Secure`、`SameSite`。
4. 口令存储用 `password_hash()`（bcrypt/argon2），即使哈希泄露也不该被秒破。
