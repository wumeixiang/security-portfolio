# DVWA 漏洞手工测试记录

**测试人员**：[wumeixiang]
**测试时间**：2026年12月
**测试环境**：DVWA / PHP 7.3 / MySQL 5.7 / Burp Suite
**测试工具**：Burp Suite, 浏览器 F12

## 1. SQL 注入 (SQL Injection) - Low 级别

### 1.1 漏洞描述

在 `SQL Injection` 模块中，`id` 参数未经过滤直接拼接到 SQL 查询语句中，导致攻击者可执行任意 SQL 命令，获取敏感数据。

### 1.2 复现步骤

1. 在输入框输入 `1' OR '1'='1`，点击 Submit。
2. 页面返回了数据库中所有用户的 First name 和 Surname。

### 1.3 进阶利用（UNION 注入）

- Payload：`1' UNION SELECT user, password FROM users -- `
- 结果：成功脱库，页面回显了所有用户的账号及 MD5 加密的密码。
  ![结果图片](../images/sql-low.png)

### 1.4 修复建议

使用预编译语句（PreparedStatement），实现代码与数据分离。

---

## 2. SQL 注入 (SQL Injection) - Medium 级别绕过

### 2.1 漏洞描述

Medium 级别下，前端使用了下拉框限制输入，后端使用了 `mysqli_real_escape_string` 转义单引号。但未对数字型参数做强类型转换，依然存在注入。

### 2.2 复现步骤

1. 开启 Burp 拦截，在下拉框选择 `1` 并提交。
2. 在 Burp 中将 `id=1` 修改为 `id=1 OR 1=1`，放行。
3. 页面成功爆出所有用户数据。

![Burp改包](../images/sql1-medium.png)

![浏览器回显](../images/sql2-medium.png)

### 2.3 修复建议

前端校验不可信；后端需强制将参数转换为整型 `(int)$id`。

---

## 3. 存储型 XSS (Stored XSS) - Low 级别

### 3.1 漏洞描述

留言板功能未对用户输入的 `Message` 字段进行 HTML 实体编码，导致恶意脚本被永久存入数据库，并在此后每次页面加载时执行。

### 3.2 复现步骤

1. 在 Message 框中输入 `<script>alert('Stored XSS')</script>`。
2. 提交后，页面弹出警告框。刷新页面后，警告框再次弹出。

![留言板输入](../images/XSS1-low.png)

![结果图片](../images/XSS2-low.png)

### 3.3 修复建议

在输出到前端页面前，使用 `htmlspecialchars()` 进行实体编码；同时建议为敏感 Cookie 添加 `HttpOnly` 属性。

---

## 4. 跨站脚本攻击 (XSS) - Medium 级别绕过

### 4.1 漏洞描述

后端使用了黑名单机制（如 `str_replace`）删除了 `<script>` 标签。攻击者可以使用嵌套标签绕过。

### 4.2 复现步骤

1. 在 Name 框输入 `<scr<script>ipt>alert(1)</script>`。
2. 后端删除了中间的 `<script>`，剩余字符拼接为 `<script>alert(1)</script>` 并被浏览器执行。

![结果截图](../images/xss-medium.png)

### 4.3 修复建议

黑名单不可靠；采用白名单机制，或直接进行 HTML 实体编码。
