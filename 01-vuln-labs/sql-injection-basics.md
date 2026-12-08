# **SQL 注入基础：数据获取与登录绕过**



**测试平台**：PortSwigger Web Security Academy

**靶场难度**：APPRENTICE (初级)

**测试时间**：2026年12月

**测试工具**：Burp Suite 



## 实验 1：WHERE 子句中的 SQL 注入漏洞（获取隐藏数据）

### 1.1 漏洞描述

电商网站的商品分类过滤功能（`/filter?category=`）存在 SQL 注入漏洞。后端未对用户输入的 `category` 参数进行过滤，直接拼接到 SQL 查询语句中，导致攻击者可篡改查询逻辑，获取数据库中的隐藏数据（如未上架的商品）。

### 1.2 复现步骤

1. 访问靶场，点击任意分类（如 `Gifts`），观察 URL 变为 `category=Gifts`。
2. 在参数后添加单引号 `Gifts'`，页面返回 `500 Internal Server Error`，确认存在注入点。
3. 构造恒真条件 Payload 并发送。
4. 页面成功返回所有分类下的商品（包含原本未上架的商品），靶场提示通关。

### 1.3 Payload 与原理分析

- **Payload**: `category=Gifts' OR 1=1--`
- **原理解析**：
  - `'`：闭合了原本 SQL 语句中的单引号。
  - `OR 1=1`：使得 WHERE 子句的条件永远为真（True），从而突破了原本 `WHERE released = 1` 的限制。
  - `--` （后跟一个空格）：将原本 SQL 语句的剩余部分注释掉，防止语法报错。

### 1.4 通关截图

![结果图片](../images/lab1-test1.png)

![结果图片](../images/lab1-test2.png)

## 实验 2：允许绕过登录的 SQL 注入漏洞

### 2.1 漏洞描述

网站的登录验证接口存在 SQL 注入漏洞。后端直接将用户输入的 `username` 和 `password` 拼接到查询语句中验证身份。攻击者可以通过注入恶意字符，绕过密码验证，以任意用户（如管理员 administrator）身份登录。

### 2.2 复现步骤

1. 访问靶场，点击右上角 `My account` 进入登录页面。
2. 在 `Username` 输入框输入 Payload，`Password` 输入框随便输入（如 `123456`）。
3. 点击登录，成功进入 `administrator` 的管理员后台，靶场提示通关。

### 2.3 Payload 与原理分析

- **Payload**:

  - Username: `administrator'--`
  - Password: `123`

- **原理解析**：

  - 后端原本的 SQL 逻辑为：`SELECT * FROM users WHERE username = 'administrator' AND password = '123'`。
  - 输入 `administrator'--` 后，SQL 语句变为：`SELECT * FROM users WHERE username = 'administrator'--' AND password = '123'`。
  - `--` 将后面的密码校验部分彻底注释掉。数据库只校验了用户名存在，就直接返回了登录成功的结果。

### 2.4 通关截图

![结果图片](../images/lab2-test1.png)



![结果图片](../images/lab2-test2.png)

![结果图片](../images/lab2-test3.png)

---

## 🛡️ 开发者视角：修复建议

作为有开发经验的测试人员，针对以上两个漏洞，提出以下修复方案：

1. **使用参数化查询（预编译语句 / PreparedStatement）**：
   这是最根本的防御手段。无论用户输入什么，都只将其视为数据，而不是 SQL 指令，从而彻底阻断 SQL 注入。
2. **输入验证（白名单校验）**：
   对于像 `category` 这样的参数，如果在业务上只允许特定的几个值，应使用白名单机制进行严格校验。
3. **统一错误处理**：
   避免将数据库的原始报错信息（如 500 Internal Server Error）直接暴露给前端用户，防止攻击者利用报错信息进行“报错注入”。



---

*声明：本记录仅供安全学习与交流使用。*
