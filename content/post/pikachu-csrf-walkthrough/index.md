---
title: "Pikachu 靶场 CSRF 三关：GET、POST 与 Token 的攻防对照"
date: 2026-11-23
slug: pikachu-csrf-walkthrough
description: "在本地 Pikachu 靶场上把 CSRF 的三个关卡挨个打了一遍：GET 一条链接就够，POST 得靠同站攻击页，Token 直接把这条路堵死，中间踩的坑都记在这里。"
categories:
    - 网络安全
tags:
    - CSRF
    - Pikachu
    - 靶场复现
    - SameSite
---

上一篇是 Wireshark 抓手机 QQ 流量的动手记录，这次回到 Web 方向，专门把 Pikachu 的 CSRF 三个关卡挨个手工打了一遍。

之所以单独写一篇，是因为这三关最好地展示了同一类漏洞的三种形态：**从"一条链接就能改数据"，到"必须把恶意页放进站点"，再到"彻底打不动"**。

<!--more-->

> 免责声明：本文所有操作都在本地搭建的 Pikachu 靶场（`localhost`）中完成，仅用于学习与防御研究。任何未授权的渗透测试都属于违法行为，请不要把文中方法用在真实业务系统上。

## 环境

| 项目 | 配置 |
| --- | --- |
| 操作系统 | Windows 11 |
| 集成环境 | phpstudy_pro（Apache 2.4 + PHP 7.3.4 + MySQL 5.7） |
| 靶场路径 | `D:\phpstudy_pro\WWW\pikachu` |
| 访问地址 | `http://localhost/pikachu/` |
| 测试账号 | `vince / 123456` |

## 先弄明白 CSRF 靠的是什么

CSRF 能成立，靠的是一条浏览器行为：**只要请求发往目标站点，浏览器就会自动带上该站点的 Cookie**。

服务端看到合法的 session，就默认"这是用户本人操作"，根本不去分辨这个请求是谁发起的。所以 CSRF 的攻防焦点只有一件事：**请求能不能被伪造**。

三个关卡正好对应三道防线：

1. 只校验登录态 → 伪造请求直接生效；
2. 参数挪到 POST 请求体 → 伪造成本上升，但攻击者搭个页面照样能打；
3. 加上 Token → 攻击者拿不到凭证，这条路堵死。

## 关卡 1：CSRF(get) —— 一条链接就够

用 `vince / 123456` 登录，进入个人中心，点"修改个人信息"，正常提交一次，再看地址栏：所有参数都拼在 URL 上，说明这关是 GET 提交。

于是攻击根本不需要页面，直接构造链接：

```text
http://localhost/pikachu/vul/csrf/csrf_get_edit.php?sex=boy&phonenum=18626545453&add=hacker&email=hacker@test.com&submit=submit
```

在登录状态下访问这条链接，个人中心的住址和邮箱就被改了，全程没有任何按钮可点。

![GET 型 CSRF 修改成功后的个人中心](01-csrf-get-success.png)

看源码就明白为什么这么轻松——服务端只做了一件事：

```php
if(!check_csrf_login($link)){          // 只判断 session 里有没有登录信息
    header("location:csrf_get_login.php");
}
```

判断通过就执行 update，没有任何来源校验。**只校验"你登录了没"，等于没防。**

## 关卡 2：CSRF(post) —— 必须搭个页面

这关的修改请求换成了 POST，参数在请求体里，一条 URL 已经不够用，得构造一个自动提交的表单页：

```html
<form action="http://localhost/pikachu/vul/csrf/csrfpost/csrf_post_edit.php" method="POST" id="attack">
    <input type="hidden" name="sex" value="boy">
    <input type="hidden" name="phonenum" value="13800000000">
    <input type="hidden" name="add" value="CSRF_ATTACK_OK">
    <input type="hidden" name="email" value="hacker@csrf.com">
    <input type="hidden" name="submit" value="submit">
</form>
<script>
window.onload = function () {
    document.getElementById('attack').submit();
};
</script>
```

**这是今天踩得最深的一个坑。**

第一版我把它存成本地 `csrf_post.html`，用 `file://` 双击打开。页面确实自动提交了，但个人中心的数据一点没变。排查分三步走：

1. 先核对接口和参数——用 `Ctrl+Shift+I` 打开开发者工具，在网络面板里对照正常提交的那条请求，路径、参数名都和 payload 完全一致；
2. 再核对服务端逻辑——`csrf_post_edit.php` 执行 update 的条件是 `isset($_POST['submit'])`，参数也没问题；
3. 最后把整个请求用命令行重放一遍，带着登录 session 直接 POST，数据库立刻被改。

结论：**代码没问题，是浏览器没带 Cookie。**

`file://` 打开的页面发出去属于跨站请求，而这里的 session cookie 没有任何 `SameSite` 属性（`php.ini` 里 `session.cookie_samesite =` 是空的），Chrome / Edge 会把没有该属性的 Cookie 按 `Lax` 处理。而 **Lax 策略下，跨站的 POST 请求不带 Cookie**。服务端拿不到 session，`check_csrf_login()` 直接把人踢回登录页，update 压根没执行。

处理办法很直接：把攻击页放进站点目录，让它和靶场同站。

```text
D:\phpstudy_pro\WWW\csrf_attack.html     →     http://localhost/csrf_attack.html
```

同一站点下再打开，自动提交就成功了。这也是我第一次真切体会到：**现代环境里做 POST 型 CSRF，攻击者必须先拿到一个"同站载体"**，纯外链攻击会被浏览器自己拦掉。

另外那个"自动提交后页面停在'正在模拟攻击'不动"的问题，把提交时机从 `window.onload` 改成 `setTimeout(..., 300)`，再额外放一个可见的提交按钮兜底，就稳定了。

最后一个可靠做法：不只看页面，直接查数据库确认。

```text
"D:\phpstudy_pro\Extensions\MySQL5.7.26\bin\mysql.exe" --host=127.0.0.1 --port=3306 --user=root --password=root --database=pikachu --execute="select username,address,email from member where username='vince';"
```

数据变了，才算真的打成功。

![攻击页自动提交成功，住址被改写](02-csrf-post-success.png)

## 关卡 3：CSRF Token —— 这次真的打不动

最后一关加了 Token 校验：

```php
if($_GET['sex']!=null && $_GET['phonenum']!=null && $_GET['add']!=null
   && $_GET['email']!=null && $_GET['token']==$_SESSION['token']){
    // 才执行 update
}
set_token();   // 每次渲染页面都重新生成
```

token 的生成方式：

```php
$_SESSION['token'] = str_replace('.', '', uniqid(mt_rand(10000, 99999), true));
```

它存在服务端 session 里，每次打开修改页都会换一个新的，页面上只以隐藏字段的形式输出：

```html
<input type="hidden" name="token" value="553656b044402ef702634248890" />
```

**这里又踩了一个坑：搜错页面。**

我一开始在个人中心页按 `Ctrl+U` 看源码，搜 `token` 出来 8 处，全是 `token_get_edit.php` 这种链接文字和"CSRF Token"面包屑，根本不是 token 值。原因很简单：`set_token()` 和隐藏字段都只写在**修改页**（`token_get_edit.php`）里，个人中心页（`token_get.php`）没有。必须点进"修改个人信息"再看源码。

拿到 token 后做两次对比。

带正确 token 的请求（成功，注意 token 每刷新一次就换，必须用当前页面上的值）：

```text
http://localhost/pikachu/vul/csrf/csrftoken/token_get_edit.php?sex=boy&phonenum=13800000000&add=TOKEN_OK&email=token@ok.com&token=<当前修改页取到的值>&submit=submit
```

带假 token 的请求（失败）：

```text
http://localhost/pikachu/vul/csrf/csrftoken/token_get_edit.php?sex=boy&phonenum=13800000000&add=TOKEN_FAIL&email=fail@csrf.com&token=123456&submit=submit
```

结果很干净：前者改了数据，后者页面停在修改页、什么都没变。

![源码里的隐藏 token 字段](03-csrf-token-source.png)

还有个细节值得记：**失败是静默的**。假 token 提交后页面没有任何提示，连"修改失败"都不显示——因为源码里那句提示只在 update 执行、且影响行数异常时才输出；token 校验不通过时代码直接跳过整个 `if`。所以判断成败只能看"有没有跳转"和"数据有没有变"。

为什么 Token 能防住：攻击者不知道受害者会话里的 token 值，也跨域读不到目标站点的页面内容（同源策略），伪造请求里的 token 必然是错的。

但 Token 不是绝对安全——如果站点同时存在 XSS，攻击者可以先在受害者浏览器里读出 `input[name=token]` 的值，再拼进伪造请求，Token 就被绕过了。这也是为什么 XSS 和 CSRF 必须一起防。

## 三关对照

| 关卡 | 提交方式 | 服务端校验 | 攻击结果 | 关键点 |
| --- | --- | --- | --- | --- |
| CSRF(get) | GET，参数拼在 URL | 只校验登录态 | 成功 | 一条链接就能改数据 |
| CSRF(post) | POST，参数在请求体 | 只校验登录态 | 成功（需同站载体） | 浏览器 `SameSite` 默认策略是额外门槛 |
| CSRF Token | GET / POST 均可 | 登录态 + token | 失败 | 凭证存在服务端，攻击者拿不到 |

## 踩坑清单

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `file://` 打开的攻击页提交了，数据没变 | SameSite 默认 Lax，跨站 POST 不带 Cookie，服务端拿不到 session | 攻击页放进站点目录，改用 `http://localhost/...` 打开 |
| 攻击页停在"正在模拟攻击"一动不动 | 自动提交时机不稳，页面停在中转状态 | 改 `setTimeout` 延迟提交，并加手动按钮兜底 |
| 以为攻击失败，其实已经成功 | 看的是攻击前就加载的旧标签页 | 回主站标签页 `Ctrl+Shift+R` 强制刷新再判断 |
| 页面没变化，无法判断是成功还是失败 | 修改成功后立即 `header` 跳转，地址栏被覆盖 | 用开发者工具看请求状态，或直接查数据库 |
| 源码里搜 `token` 只搜到链接文字 | 在个人中心页搜的，token 只在修改页输出 | 进 `token_get_edit.php` 再搜 |
| 拿到 token 后提交仍失败 | `set_token()` 每次渲染都重新生成，旧值立刻失效 | 同一页面取到 token 后立即使用，中间不刷新 |
| 假 token 提交后没有任何报错 | 校验不通过直接跳过 update，静默失败 | 用"是否跳转"或查数据库判断结果 |
| `F12` / `F5` 按了没反应 | 笔记本 F 区默认被媒体 / 亮度功能占用 | 用 `Ctrl+Shift+I` 开工具，`Ctrl+R` / `Ctrl+Shift+R` 刷新 |

## 小结

三关打完，最大的收获不是"会造 CSRF 了"，而是三次想当然被打脸之后留下的三条经验：

1. **只校验登录态等于没防。** CSRF 的判定标准不是"你有没有登录"，而是"这个请求是不是本站页面上正常产生的"。前两关缺的就是后半句。
2. **Token 之所以有效，是因为它把凭证挪到了攻击者够不到的地方。** 从"浏览器自动携带的 Cookie"换成"服务端 session 里的随机值"，伪造请求里必然缺这一环。
3. **浏览器策略本身也是防线。** 这次 `SameSite=Lax` 默认策略直接拦掉了 `file://` 打开的攻击页，说明"同站载体"已经是现代环境下 POST 型 CSRF 的必要条件——这一点在做防御评估时同样重要：别以为没上 Token 就一定可打。

再提醒一次：以上全部在本地靶场完成，仅用于学习与防御研究。真实系统上没有书面授权就去测，性质完全不同。
