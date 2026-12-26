# XSS 基础实战：反射型、存储型与 DOM 型

**测试平台**：PortSwigger Web Security Academy

**靶场难度**：APPRENTICE (初级)

**测试时间**：2026年12月

## 实验 1：反射型 XSS（HTML 上下文无编码）

- 注入点：搜索参数 `search`
- 上下文：HTML 正文
- Payload：`<script>alert(1)</script>`
- 结果：服务端原样返回，浏览器执行脚本
- 截图：

![反射型 XSS1](../images/Reflected-XSS-1.png)
![反射型 XSS2](../images/Reflected-XSS-2.png)
![反射型 XSS通过](../images/Reflected-XSS-3.png)

## 实验 2：存储型 XSS（HTML 上下文无编码）

- 注入点：评论 `comment` 字段
- 存储位置：数据库
- 触发位置：文章详情页评论区
- Payload：`<script>alert(1)</script>`
- 危害：所有访问该页面的用户都会触发
- 截图：

![存储型 XSS1](../images/Stored-XSS-1.png)![存储型 XSS2](../images/Stored-XSS-2.png)![存储型 XSS通过](../images/Stored-XSS-3.png)



## 实验 3：DOM 型 XSS（document.write sink）

- Source：`location.search`
- Sink：`document.write`
- 上下文：`<img src="...">` 属性内
- Payload：`"><svg onload=alert(1)>`
- 原理：闭合 img 属性并注入 SVG onload 事件
- 截图：
  ![DOM 型 XSS1](../images/DOM-XSS-1.png)

![DOM型 XSS2](../images/DOM-XSS-2.png)

![DOM型 XSS通过](../images/DOM-XSS-3.png)

## 4. DOM 型 XSS（innerHTML sink）

- Source：`location.search`

- Sink：`innerHTML`

- Payload：`<img src=1 onerror=alert(1)>`

- 原理：innerHTML 不执行 script，但会解析 HTML 标签，利用 img onerror 触发

- 截图：

![DOM 型 XSS1](../images/DOM-XSS-innerHTML.png)

![DOM 型 XSS1](../images/DOM-XSS-innerHTML-solved.png)

![DOM 型 XSS1](../images/DOM-XSS-innerHTML-result.png)



## 5. 上下文与防御对比

| 类型    | 数据流               | 典型上下文        | 防御重点                                    |
| ----- | ----------------- | ------------ | --------------------------------------- |
| 反射型   | URL → 服务端 → HTML  | HTML 正文/属性   | 服务端按上下文输出编码                             |
| 存储型   | 表单 → 数据库 → HTML   | 评论/文章正文      | 输出编码 + 输入校验                             |
| DOM 型 | URL → 前端 JS → DOM | 属性/innerHTML | 避免危险 sink，用 textContent / createElement |

## 三类 XSS 对比

| 类型    | 数据是否进服务器 | 是否存数据库 | 典型触发          | 防御重点                 |
| ----- | -------- | ------ | ------------- | -------------------- |
| 反射型   | 是        | 否      | 诱导点击恶意链接      | 服务端输出编码              |
| 存储型   | 是        | 是      | 访问被污染页面       | 输出编码 + 输入校验 + 存储侧处理  |
| DOM 型 | 取决于代码    | 否      | 客户端 JS 处理 URL | 安全 DOM API、避免危险 sink |

## 开发者视角：修复建议

1. **输出编码按上下文处理**：HTML 正文、属性、JS、URL 的编码方式不同，不能一套 `htmlspecialchars` 走天下。
2. **DOM 型 XSS**：优先使用 `textContent`、`createElement` 等安全 API；避免 `innerHTML`、`document.write`、`eval` 等危险 sink。
3. **防御兜底**：
   - 敏感 Cookie 设置 `HttpOnly`；
   - 配置 CSP `Content-Security-Policy`；
   - 对用户输入做长度限制和白名单校验。
