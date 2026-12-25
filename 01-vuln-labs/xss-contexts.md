# XSS 上下文绕过实战

**测试平台**：PortSwigger Web Security Academy
**测试时间**：2026年12月
**测试工具**：浏览器、Burp Suite

---

## 实验 1：HTML 属性上下文 XSS（尖括号被编码）

### 1.1 漏洞描述

搜索参数被输出到 HTML 属性中，服务端对 `<`、`>` 进行了 HTML 实体编码，无法直接闭合标签；但属性值本身可用引号闭合，并注入事件处理器。

### 1.2 复现步骤

1. 在搜索框输入 `test`，查看源码，确认输出点为类似：`<input value="test">` 或某个属性中。
2. 尝试 `<script>alert(1)</script>`，发现尖括号被编码，不能闭合标签。
3. 使用双引号闭合属性值，并注入 `autofocus` + `onfocus` 事件。
4. 提交后弹窗 `alert(1)`，靶场提示 Solved。

### 1.3 Payload 与原理

- **Payload**：`" autofocus onfocus="alert(1)`
- **原理解析**：
  - `"` 闭合当前属性值；
  - `autofocus` 使元素自动获得焦点；
  - `onfocus="alert(1)"` 在获得焦点时执行脚本。

### 1.4 修复建议

- 属性上下文必须做属性编码（如 `"`、`'` 转义）；
- 不要仅编码尖括号；
- 使用安全模板引擎/前端框架默认转义。

### 1.5 通关截图

![属性上下文 XSS](../images/lab-xss-attribute.png)

![属性上下文 XSS通关](../images/lab-xss-attribute-solved.png)



---

## 实验 2：JavaScript 字符串上下文 XSS（单引号、反斜杠被转义）

### 2.1 漏洞描述

用户输入被拼接到 `<script>` 块内的 JavaScript 字符串中，服务端转义了单引号和反斜杠，防止闭合 JS 字符串；但未对 `</script>` 标签闭合做防护，攻击者可提前结束脚本块并注入 HTML。

### 2.2 复现步骤

1. 输入 `test`，查看源码，确认类似：`var searchTerms = 'test';`
2. 尝试输入单引号，发现被转义为 `\'`，无法直接闭合字符串。
3. 使用 `</script>` 提前结束 script 标签，再插入 HTML 标签。
4. 提交后弹窗 `alert(1)`，靶场 Solved。

### 2.3 Payload 与原理

- **Payload**：`</script><img src=1 onerror=alert(1)>`
- **原理解析**：
  - `</script>` 让浏览器提前结束原脚本块；
  - `<img src=1 onerror=alert(1)>` 作为新的 HTML 标签被解析，加载失败触发 `onerror`。

### 2.4 修复建议

- 输出到 JS 上下文时使用 JSON 序列化/JS 转义；
- 对 `</script>` 或尖括号做编码；
- 避免把不可信输入直接拼到 `<script>` 内。

### 2.5 通关截图

![JS 字符串上下文 XSS](../images/lab-xss-js-string.png)

![JS 字符串上下文 XSS通关](../images/lab-xss-js-string-solved.png)

---

## 实验 3：HTML 标签/属性黑名单绕过

### 3.1 漏洞描述

应用对常见 XSS 标签和属性做了黑名单过滤，但黑名单不完整，允许某些标签/事件通过，可结合 Burp Intruder 枚举可用标签和事件。

### 3.2 复现步骤

1. 用 Burp Suite 抓取搜索请求，发送到 Intruder。
2. 使用 XSS Cheat Sheet 中的标签/事件列表作为字典，测试哪些标签和属性未被过滤。
3. 找到可用组合后构造 Payload，并按靶场要求触发（如 `body onresize` + exploit server iframe）。
4. 触发弹窗/完成 Lab。

### 3.3 Payload 与原理

- **可用标签/事件**：`<body onresize=print()>`
- **触发方式**：通过 iframe 改变大小触发 `onresize`。
- **原理解析**：黑名单未覆盖该标签/事件，浏览器正常解析并执行。

### 3.4 修复建议

- 黑名单不能作为核心防御；
- 白名单 + 输出编码 + CSP；
- 对危险标签/事件统一过滤。

### 3.5 通关截图

![ XSS Cheat Sheet 中的标签/事件列表](../images/XSSCheatSheet.png)

![未被过滤标签](../images/lab-xss-Filter-tags.png)

![未被过滤标签结果](../images/lab-xss-Filter-tags-result.png)

![未被过滤属性](../images/lab-xsll-Filter-properties.png)

![未被过滤属性结果](../images/lab-xsll-Filter-properties-result.png)

![黑名单绕过 XSS](../images/lab-xss-blacklist.png)



---

## 总结：输出上下文与 Payload 对照表

| 输出上下文    | 典型位置                    | 过滤/编码      | 绕过思路               | 典型 Payload                              |
|:-------- |:----------------------- |:---------- |:------------------ |:--------------------------------------- |
| HTML 正文  | `<div>INPUT</div>`      | 无          | 直接注入标签             | `<script>alert(1)</script>`             |
| HTML 属性  | `<input value="INPUT">` | 尖括号编码      | 闭合属性 + 事件          | `" autofocus onfocus="alert(1)`         |
| JS 字符串   | `var x = 'INPUT';`      | 单引号/反斜杠转义  | `</script>` 闭合脚本块  | `</script><img src=1 onerror=alert(1)>` |
| DOM sink | `innerHTML`             | 不执行 script | 使用事件标签             | `<img src=1 onerror=alert(1)>`          |
| 黑名单      | `<script>` 被拦截          | 标签/属性黑名单   | Intruder 枚举可用标签/事件 | `<body onresize=print()>`               |

## 开发者防御要点

1. 按上下文输出编码：HTML 正文、属性、JS、URL 分别处理。
2. 前端避免 `document.write`、`innerHTML` 等危险 sink。
3. 使用 CSP、HttpOnly Cookie 作为兜底。
