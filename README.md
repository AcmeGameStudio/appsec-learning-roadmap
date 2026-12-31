# 应用安全与渗透测试学习路径（C# 开发者 · 每天 1 小时版）

[![Learning Path](https://img.shields.io/badge/Learning-AppSec%20%26%20Pentest-2563eb)](#)
[![Target](https://img.shields.io/badge/Background-C%23%20%2F%20.NET%20Developer-7c3aed)](#)
[![Schedule](https://img.shields.io/badge/Pace-1%20Hour%20%2F%20Day%20%C3%97%2030%20Days-059669)](#)
[![Compliance](https://img.shields.io/badge/Rule-Authorized%20Labs%20Only-dc2626)](#)

> **适用人群**：熟悉 C# / .NET 后端开发、具备 Linux 基础、每天能稳定投入 1 小时的工程师。  
> **核心节奏**：**15 分钟原理理解 + 35 分钟本地/官方靶场实操 + 10 分钟复盘与代码防御沉淀**。  
> **合规声明**：本文档所有实验仅限本地搭建的开源靶场（OWASP Juice Shop、DVWA、Vulhub）、官方合法学习平台（PortSwigger Web Security Academy、TryHackMe）或持有明确书面授权的安全评估项目，严禁用于任何未经授权的系统。

---

## 目录导航

- [一、总体成长路线（阶段 0 → 阶段 3）](#一总体成长路线阶段-0--阶段-3)
  - [阶段 0：安全地基（决定上限）](#阶段-0安全地基决定上限)
  - [阶段 1：Web 安全核心机制](#阶段-1web-安全核心机制)
  - [阶段 2：从单点认知到完整评估闭环](#阶段-2从单点认知到完整评估闭环)
  - [阶段 3：进阶方向分叉（发挥 C# 技术优势）](#阶段-3进阶方向分叉发挥-c-技术优势)
- [二、30 天执行打卡计划（按周与天细化）](#二30-天执行打卡计划按周与天细化)
  - [第 1 周：HTTP 流量分析 + Linux 高频排查命令（7h）](#第-1-周http-流量分析--linux-高频排查命令7h)
    - [Day 1–2：Burp 代理与 HTTPS 调试环境搭建](#day-12burp-代理与-https-调试环境搭建)
    - [Day 3–5：HTTP 全链路报文观察与状态分析](#day-35http-全链路报文观察与状态分析)
    - [Day 6–7：渗透与安全排查高频 Linux 命令实战](#day-67渗透与安全排查高频-linux-命令实战)
  - [第 2 周：吃透最高频 3 类 Web 安全缺陷（7h）](#第-2-周吃透最高频-3-类-web-安全缺陷7h)
    - [Day 8–9：SQL 注入机制与参数化防御](#day-89sql-注入机制与参数化防御)
    - [Day 10–11：越权与访问控制（IDOR / 水平与垂直越权）](#day-1011越权与访问控制idor--水平与垂直越权)
    - [Day 12–13：身份认证与 JWT 安全机制](#day-1213身份认证与-jwt-安全机制)
    - [Day 14：第 2 周复盘与审计清单沉淀](#day-14第-2-周复盘与审计清单沉淀)
  - [第 3 周：前端与服务端常见缺陷 + 本地 ARTEX 对比学习（7h）](#第-3-周前端与服务端常见缺陷--本地-artex-对比学习7h)
    - [Day 15–16：XSS 与 CSRF 原理与浏览器防线](#day-1516xss-与-csrf-原理与浏览器防线)
    - [Day 17–18：SSRF 与文件类安全缺陷（路径穿越 / 文件上传）](#day-1718ssrf-与文件类安全缺陷路径穿越--文件上传)
    - [Day 19–21：本地 Juice Shop + ARTEX 陪练对比实战](#day-1921本地-juice-shop--artex-陪练对比实战)
  - [第 4 周：完整评估闭环 + C# 安全辅助工具实战（7h）](#第-4-周完整评估闭环--c-安全辅助工具实战7h)
    - [Day 22–24：信息收集与资产梳理基础](#day-2224信息收集与资产梳理基础)
    - [Day 25–27：TryHackMe 整机引导实战（2 台 Easy Linux 靶机）](#day-2527tryhackme-整机引导实战2-台-easy-linux-靶机)
    - [Day 28–30：用 C# 编写安全辅助小工具与 30 天总复盘](#day-2830用-c-编写安全辅助小工具与-30-天总复盘)
- [三、安全工程师成长习惯与复盘模板](#三安全工程师成长习惯与复盘模板)
- [四、本地与 GitHub 网页在线浏览方式](#四本地与-github-网页在线浏览方式)

---

## 一、总体成长路线（阶段 0 → 阶段 3）

```mermaid
flowchart LR
    S0["阶段 0：安全地基<br/>HTTP/HTTPS · Linux · 后端视角"] --> S1["阶段 1：Web 安全核心<br/>高频漏洞原理 + 官方靶场"]
    S1 --> S2["阶段 2：完整评估闭环<br/>信息梳理 -> 验证 -> 复盘报告"]
    S2 --> S3A["方向 A：Web 深度 + .NET 代码审计"]
    S2 --> S3B["方向 B：Windows / AD 内网安全"]
    S2 --> S3C["方向 C：底层与二进制安全研究"]
```

### 阶段 0：安全地基（决定上限）
- **计划**：用第 1 周建立协议直觉与 Linux 终端效率，并在后续 3 周反复强化。
- **原理**：
  - **网络与协议**：HTTP/HTTPS 报文结构、常见 Header（`Host`、`Origin`、`Referer`、`Authorization`、`Set-Cookie`、`Content-Type`）、Cookie/Session/JWT 状态维持、同源策略（SOP）与跨域（CORS）、TCP/IP、DNS、正向代理与反向代理。
  - **Linux 与脚本**：文件/权限/进程/网络排查；优先用 C# 编写自动化辅助工具，后续顺手补基础 Python 用于阅读公开分析脚本。
  - **开发视角**：结合 ASP.NET Core 请求管线（Middleware → Routing → Model Binding → Controller → EF Core → Response）反向推导每一层的信任边界。
- **过程**：搭建本地 Docker 靶场 → 浏览器 DevTools 与本地代理对照看包 → 总结协议与命令速查卡。

### 阶段 1：Web 安全核心机制
- **计划**：第 2~3 周系统过一遍最高频的 Web 安全缺陷，以「懂原理 + 会手工验证 + 能写修复代码」为标准。
- **原理**：大多数 Web 漏洞本质上源于两类根因——**不可信输入被误解析为指令/代码**，或**服务端缺失资源级权限与信任边界校验**。

| 缺陷类别 | 代表类型 | 根本成因 | 核心防御原则 |
| :--- | :--- | :--- | :--- |
| **注入类** | SQL 注入、命令注入、SSTI、XXE | 字符串拼接混淆了「代码结构」与「用户输入数据」 | 参数化查询、禁用危险解析特性、严格白名单 |
| **认证与授权** | IDOR、水平/垂直越权、认证与 JWT 缺陷 | 仅校验「是否已登录」，未校验「是否有权操作目标对象」 | 资源归属强校验、RBAC/ABAC、强签名算法校验 |
| **服务端交互** | SSRF、路径穿越、文件上传绕过、反序列化 | 服务端直接使用外部输入访问文件系统、内网或还原对象 | 路径规范化与目录隔离、白名单校验、禁止反序列化不可信数据 |
| **浏览器与客户端** | XSS、CSRF、CORS 配置错误 | 输出缺少上下文编码；依赖自动携带的 Cookie 却未验证来源 | 上下文敏感转义、CSP、Anti-CSRF Token、`SameSite` |

- **过程**：以 [PortSwigger Web Security Academy](https://portswigger.net/web-security) 为主线，配合本地 [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) 与 [DVWA](https://github.com/digininja/DVWA)，坚持手工观察与验证。

### 阶段 2：从单点认知到完整评估闭环
- **计划**：第 4 周从「做单题」过渡到「面向完整靶机的系统化评估」。
- **原理**：评估是一个收敛过程，核心在于通过信息梳理建立准确的攻击面模型，而不是盲目发包。

```mermaid
flowchart TD
    A["1. 信息梳理<br/>开放端口 / 服务版本 / 接口目录"] --> B["2. 攻击面分析<br/>输入点 / 认证边界 / 核心业务流"]
    B --> C["3. 定向验证<br/>手工核验假设，排除误报"]
    C --> D["4. 影响面评估<br/>配置核查与最小权限边界分析"]
    D --> E["5. 复盘与报告<br/>复现步骤 + 根因 + 修复代码"]
```

- **过程**：[TryHackMe](https://tryhackme.com/)（引导过渡）→ Hack The Box（独立整机实战）→ Vulhub（历史 CVE 原理复现）。

### 阶段 3：进阶方向分叉（发挥 C# 技术优势）
1. **Web 深度 + .NET 代码审计 / 合规 SRC**：专注 ASP.NET Core 鉴权中间件、业务逻辑、反序列化组件（`System.Text.Json` / `Newtonsoft.Json` 等）白盒审计，以及合规 SRC 漏洞提交。
2. **Windows / AD 企业内网安全架构**：系统学习 Kerberos、NTLM、ACL、GPO 与域内日志审计（Event Log / Sysmon）。Windows 安全生态中大量经典工具（如 SharpHound、Seatbelt 等）均为 C# 编写，C# 开发者具备天然源码阅读与防御建模优势。
3. **底层安全研究（二进制与内存安全）**：补充 C/C++ 内存布局、汇编、逆向分析（Ghidra / IDA）与 Fuzzing（libFuzzer / ASan）。

---

## 二、30 天执行打卡计划（按周与天细化）

> **每日 60 分钟标准模板**：
> - `00–15 min`：**原理阶段**（读官方文档/原理解析，明确机制与边界）
> - `15–50 min`：**实操阶段**（在本地靶场或官方平台动手验证，记录关键 HTTP 报文）
> - `50–60 min`：**复盘阶段**（写 3 句话总结：观察到的现象 + 底层原因 + C# 防御写法）

---

### 第 1 周：HTTP 流量分析 + Linux 高频排查命令（7h）

> **本周目标**：打通「浏览器 ↔ 代理 ↔ 本地靶场」调试链路，看懂任意 HTTP 报文，并用 Linux 命令高效排查进程、端口与文件。

#### Day 1–2：Burp 代理与 HTTPS 调试环境搭建

- [ ] **Day 1**：安装 Burp Suite Community 与浏览器代理切换插件，本地 Docker 启动 OWASP Juice Shop（`http://localhost:3000`）。
- [ ] **Day 2**：导入 Burp 本地 CA 证书到独立测试浏览器配置中，确认能够正常查看 HTTPS 与本地 HTTP 流量，并熟悉 Proxy / HTTP history 过滤器。

**核心原理**
- **本地中间人代理机制（调试用）**：HTTPS 默认端到端加密。在本地调试时，测试浏览器主动将流量指向 `127.0.0.1:8080`，并仅在该测试浏览器中信任 Burp 生成的本地 CA 证书；代理负责与本地浏览器和目标服务分别建立 TLS 会话，从而呈现明文 HTTP 报文供分析。

```mermaid
sequenceDiagram
    participant B as 独立测试浏览器
    participant P as Burp Proxy (127.0.0.1:8080)
    participant S as 本地 Juice Shop (localhost:3000)
    B->>P: 发起请求（已配置代理）
    Note over P: Intercept / HTTP History 记录完整报文
    P->>S: 转发请求至本地靶场
    S-->>P: 返回响应头与响应体
    P-->>B: 回传给浏览器渲染
```

**实操过程**
1. 启动本地隔离靶场：
   ```bash
   docker run --rm -p 3000:3000 bkimminich/juice-shop
   ```
2. 启动 Burp Suite Community → 确认 `Proxy → Proxy settings` 监听在 `127.0.0.1:8080`。
3. 使用独立的测试浏览器（避免污染日常工作浏览器），将代理指向 `127.0.0.1:8080`，访问 `http://burpsuite` 下载并导入本地证书。
4. 在 `Target → Scope` 中仅添加 `http://localhost:3000`，勾选 `Show only in-scope items`，保持流量列表干净。

**验证标准**
- 浏览器正常打开 Juice Shop，且 `Proxy → HTTP history` 中只显示 `localhost:3000` 的清晰请求记录。

---

#### Day 3–5：HTTP 全链路报文观察与状态分析

- [ ] **Day 3**：完整走一遍 Juice Shop 的「注册 → 登录」流程，在 `HTTP history` 中定位登录 API，分析请求体与响应中的身份凭证。
- [ ] **Day 4**：练习使用 **Repeater** 重放「商品搜索、加入购物车、查看个人资料」接口，尝试修改普通业务参数（如分页大小、排序字段、商品 ID）并观察状态码与返回体变化。
- [ ] **Day 5**：使用 **Decoder** 对 URL 编码、Base64、JWT（Header 与 Payload）进行编解码对照，整理一份常见 HTTP Header 与状态码速查表。

**核心原理**
- **无状态协议与状态维持**：HTTP 本身无状态，服务端依赖请求头中的 `Cookie` 或 `Authorization: Bearer <token>` 识别身份。
- **前端校验 ≠ 安全校验**：浏览器页面上隐藏的字段、禁用的按钮或前端 JS 校验，在进入 Proxy/Repeater 后都是可自由构造的纯文本报文；真正的安全边界永远在服务端。

**实操过程**
1. 在 `HTTP history` 中右键点击登录或查询接口 → `Send to Repeater`。
2. 对照观察：
   - 去掉 `Authorization` / `Cookie` 头后，接口是否返回 `401 Unauthorized`？
   - 修改 `Content-Type`（例如 `application/json` 改为错误格式），服务端是否暴露详细堆栈信息？
3. 将登录返回的 JWT 按 `.` 拆分为三段，在 Decoder 中对前两段执行 Base64Url 解码，确认「JWT Payload 默认明文可见，绝不能存放密码等敏感机密」。

**C# 开发者视角**
- 在 ASP.NET Core 中，切勿在生产环境开启 `UseDeveloperExceptionPage()`，避免异常响应泄露内部路径、框架版本与 SQL 细节。

---

#### Day 6–7：渗透与安全排查高频 Linux 命令实战

- [ ] **Day 6**：练习文件、权限与文本检索：`ls -la`、`find`、`grep -rn`、`chmod`、`stat`、管道 `|` 与重定向 `>` / `2>/dev/null`。
- [ ] **Day 7**：练习网络与进程排查：`curl -v`、`ss -tulpn`、`ps aux`、`lsof -i`、`ssh`，尝试不打开浏览器，仅用 `curl` 完成一次对本地靶场的 API 请求。

**核心原理**
- **最小权限与可观测性**：Linux 中一切皆文件，文件权限位（Owner / Group / Others 的 `rwx`）与进程所属用户决定了单一服务被突破后的影响半径；网络套接字（`ss`）与进程树（`ps`）则是排查异常服务的第一现场。

**实操过程**
```bash
# 1. 查看本地监听端口与对应进程
ss -tulpn | grep 3000

# 2. 用 curl 查看完整请求/响应头（替代浏览器做最小化验证）
curl -v http://localhost:3000/rest/admin/application-version

# 3. 结合 find 与 grep 快速定位配置中的关键字（忽略无权限报错）
find /etc -maxdepth 2 -name "*.conf" 2>/dev/null | head -n 10

# 4. 查看当前运行的容器或 web 进程归属用户
ps aux | grep -E "node|dotnet|docker"
```

**本周自检清单**
- [ ] 能独立搭建本地靶场并用 Burp 过滤出干净的目标流量。
- [ ] 看到一条 HTTP 请求，能立刻指出方法、路径、查询参数、认证凭据和响应状态含义。
- [ ] 能用 `curl -v`、`ss`、`ps`、`grep` 完成基础接口与主机状态诊断。

---

### 第 2 周：吃透最高频 3 类 Web 安全缺陷（7h）

> **本周目标**：在 [PortSwigger Web Security Academy](https://portswigger.net/web-security) 完成最高频 3 类服务端缺陷的 Apprentice/Practitioner 实验，并形成 C# 视角的防御肌肉记忆。

#### Day 8–9：SQL 注入机制与参数化防御

- [ ] **Day 8**：阅读 PortSwigger SQL Injection 官方原理，完成 2 道基础查询类实验（理解输入如何改变 WHERE 子句逻辑与列数对齐）。
- [ ] **Day 9**：理解报错回显与布尔差异（Blind）判定的原理，完成 1~2 道进阶实验，并对比 EF Core / ADO.NET 的参数化查询机制。

**核心原理**
- **根因**：应用程序通过字符串拼接构造 SQL，导致数据库解析器将用户输入中的语法符号当作 SQL 关键字或逻辑运算符执行。
- **防御本质**：参数化查询（Prepared Statements）将「SQL 语句结构」与「参数值」分开发送给数据库引擎；结构先编译为执行计划，参数仅作为字面量绑定，彻底阻断语法逃逸。

**实操过程**
1. 在 PortSwigger Lab 中定位包含查询参数（如 `category`、`id`）的请求，发送到 Repeater。
2. 观察单引号、逻辑条件或异常输入是否引起状态码变更（`200` vs `500`）或返回条目数变化。
3. 通关后，对照写出安全与不安全的 C# 代码：

```csharp
// 安全写法 1：EF Core LINQ（自动生成参数化查询）
var products = await dbContext.Products
    .Where(p => p.Category == categoryInput && p.IsReleased)
    .ToListAsync();

// 安全写法 2：原始 SQL 必须使用参数化占位符（SqlParameter / FromSqlInterpolated）
var items = await dbContext.Products
    .FromSqlInterpolated($"SELECT * FROM Products WHERE Category = {categoryInput}")
    .ToListAsync();
```

---

#### Day 10–11：越权与访问控制（IDOR / 水平与垂直越权）

- [ ] **Day 10**：完成 PortSwigger Access Control 中关于「未受保护的管理路径」与「垂直越权」的 2 道实验。
- [ ] **Day 11**：完成「IDOR（不安全的直接对象引用）」与「水平越权」的 2 道实验，重点观察多账号交叉验证流程。

**核心原理**
- **认证（Authentication）≠ 授权（Authorization）**：
  - 认证回答「你是谁」；
  - 授权回答「你是否有权对目标资源执行该操作」。
- **常见开发盲区**：
  - 仅在前端菜单隐藏管理员按钮，后端控制器却未加 `[Authorize(Roles = "Admin")]`；
  - 后端接口只校验了 `[Authorize]`，直接根据请求参数 `orderId` 查库返回，未核对 `order.OwnerId == currentUserId`。

**实操过程**
1. 在靶场准备两个普通测试账号（User A 与 User B）。
2. 用 User A 访问个人订单/资料接口，在 Burp 中记录请求报文与资源 ID。
3. 将请求发送到 Repeater，把 User A 的 Cookie/Token 替换为 User B 的凭据，保持资源 ID 不变，观察服务端是否正确返回 `403 Forbidden` 或 `404 Not Found`。

**C# 防御对照**
```csharp
[Authorize]
[HttpGet("orders/{orderId:int}")]
public async Task<IActionResult> GetOrder(int orderId)
{
    var currentUserId = User.FindFirstValue(ClaimTypes.NameIdentifier);
    // 强制在数据查询层绑定资源归属，杜绝 IDOR
    var order = await _db.Orders
        .FirstOrDefaultAsync(o => o.Id == orderId && o.OwnerId == currentUserId);

    if (order is null) return Forbid();
    return Ok(order);
}
```

---

#### Day 12–13：身份认证与 JWT 安全机制

- [ ] **Day 12**：完成 PortSwigger Authentication 中关于「用户名枚举 / 响应差异」与「密码重置逻辑缺陷」的 2 道实验。
- [ ] **Day 13**：完成 PortSwigger JWT Attacks 中关于「未校验签名」与「弱密钥 / 算法校验缺陷」的 2 道基础实验。

**核心原理**
- **认证流程薄弱点**：登录失败提示过于具体（如区分「用户不存在」与「密码错误」）、缺少登录频率限制（Rate Limiting）、重置链接的 Token 可预测或未与目标账号强绑定。
- **JWT 校验核心原则**：
  - 服务端必须显式指定允许的签名算法白名单（禁止接受未签名状态）；
  - 使用高熵随机密钥（HS256）或非对称密钥（RS256/ES256），并严格校验 `iss`、`aud`、`exp`。

**实操过程**
1. 在 Repeater 中对比「正确用户名+错误密码」与「错误用户名+错误密码」的响应文案、响应长度和响应耗时。
2. 观察 JWT 鉴权接口：检查服务端是否真正校验了第三段 Signature，以及 `exp` 过期时间是否生效。

**C# 防御对照**
```csharp
// ASP.NET Core JwtBearer 严格校验关键参数
options.TokenValidationParameters = new TokenValidationParameters
{
    ValidateIssuerSigningKey = true,
    ValidateIssuer = true,
    ValidateAudience = true,
    ValidateLifetime = true,
    ValidAlgorithms = new[] { SecurityAlgorithms.HmacSha256 },
    ClockSkew = TimeSpan.FromMinutes(1)
};
```

---

#### Day 14：第 2 周复盘与审计清单沉淀

- [ ] 整理本周 3 类缺陷的「HTTP 报文线索 + 根因 + C# 修复模板」对比表。
- [ ] 不看提示，回顾本周做错或卡壳的 2 道 Lab，口述其底层原因与修复方式。

**本周复盘检查表**

| 缺陷类型 | HTTP 报文常见线索 | 最容易漏掉的场景 | C# 核心防线 |
| :--- | :--- | :--- | :--- |
| **SQL 注入** | 搜索词、`sort/orderBy`、筛选字段 | 动态排序列名（需白名单映射） | EF Core LINQ / 参数化查询 |
| **越权 / IDOR** | 递增数字 ID、GUID、导出/删除接口 | 批量操作接口、文件下载接口 | Resource-based Authorization + `OwnerId` 绑定 |
| **认证 / JWT** | 登录、重置密码、Token 刷新接口 | 多步状态机跳过、算法校验宽松 | 统一错误提示 + 限流 + 严格 `TokenValidationParameters` |

---

### 第 3 周：前端与服务端常见缺陷 + 本地 ARTEX 对比学习（7h）

> **本周目标**：掌握浏览器侧与服务端交互类高频缺陷，并通过「手工评估 vs 本地 ARTEX」对比实战，理解人工分析与自动化工具的各自边界。

#### Day 15–16：XSS 与 CSRF 原理与浏览器防线

- [ ] **Day 15**：完成 PortSwigger XSS 中反射型、存储型与 DOM 型各 1 道入门实验，理解不同输出上下文（HTML 正文、标签属性、JS 字符串）的编码差异。
- [ ] **Day 16**：完成 PortSwigger CSRF 1~2 道入门实验，理解同源策略（SOP）、`SameSite` Cookie 属性与 Anti-CSRF Token 的协作关系。

**核心原理**
- **XSS（跨站脚本）**：本质是「前端渲染层的注入」。当不可信输入未经上下文转义就进入 HTML/DOM 时，浏览器无法区分正常文本与可执行脚本。
- **CSRF（跨站请求伪造）**：浏览器在向目标站发起跨站请求时，会自动附带目标站的 Cookie（若未配置 `SameSite`）。服务端若仅凭 Cookie 判定操作意图，就可能被第三方页面诱导发起非预期状态变更。

**实操过程**
1. 在 DevTools 的 Elements / Network 面板观察输入回显的位置（是在 `<div>` 中、`<input value="...">` 中，还是 `<script>` 变量中？）。
2. 检查登录接口下发的 `Set-Cookie` 响应头，确认是否具备 `HttpOnly`、`Secure`、`SameSite=Lax/Strict`。
3. 检查状态变更接口（POST/PUT/DELETE）是否要求校验自定义防伪 Token（如 ASP.NET Core 的 `[ValidateAntiForgeryToken]`）。

---

#### Day 17–18：SSRF 与文件类安全缺陷（路径穿越 / 文件上传）

- [ ] **Day 17**：完成 PortSwigger Path Traversal（路径穿越）与 File Upload（文件上传校验缺陷）各 1~2 道入门实验。
- [ ] **Day 18**：完成 PortSwigger SSRF（服务端请求伪造）1~2 道入门实验，理解服务端作为代理发起外连时的内网暴露风险。

**核心原理**
- **路径穿越**：将用户输入的文件名直接拼接到服务器目录路径（如 `Path.Combine(baseDir, userFile)`），未校验规范化后的绝对路径是否仍处于允许的根目录内。
- **文件上传风险**：仅靠前端 JS 校验、或仅校验请求头 `Content-Type`（客户端可控），未在服务端核查文件扩展名白名单、文件魔数（Magic Bytes）与存储隔离。
- **SSRF**：应用提供「从 URL 导入头像/预览网页/Webhook 回调」功能时，若未对目标域名和解析后的 IP 做白名单与私网段拦截，服务端可能被用来访问本机回环地址或内网管理服务。

**C# 防御对照**
```csharp
// 路径穿越防御：规范化完整路径并强校验根目录前缀
var baseDir = Path.GetFullPath("/var/app/uploads") + Path.DirectorySeparatorChar;
var targetPath = Path.GetFullPath(Path.Combine(baseDir, Path.GetFileName(userFileName)));
if (!targetPath.StartsWith(baseDir, StringComparison.Ordinal))
{
    return BadRequest("非法文件路径");
}
```

---

#### Day 19–21：本地 Juice Shop + ARTEX 陪练对比实战

- [ ] **Day 19**：纯手工使用 Burp + DevTools，在本地 OWASP Juice Shop 中独立发现并记录 5~8 个安全问题（覆盖认证、越权、信息泄露、输入校验等）。
- [ ] **Day 20**：在本地 ARTEX 中新建评估任务，目标填写 `http://host.docker.internal:3000`，完整运行一轮自动化探索。
- [ ] **Day 21**：深度复盘对比——对照 ARTEX 的「探索链路」和「流量记录」，逐一手工复现它发现的问题，并总结人工与自动化的差异。

**核心原理**
- **自动化 vs 人工审计的互补性**：
  - 自动化引擎擅长高覆盖率的资产爬取、已知模式探测与高频回归验证；
  - 人类安全工程师（尤其是有开发经验的工程师）擅长理解业务状态机、跨接口逻辑关联（如优惠券叠加、价格篡改、审批流绕过）。

**实操对比记录表（Day 21 填写）**

| 序号 | 发现的问题 | 手工发现 | ARTEX 发现 | 关键 HTTP 流量特征 | 差异原因分析 |
| :--- | :--- | :---: | :---: | :--- | :--- |
| 1 | 例：某接口未校验资源归属 | ✅ | ❌ | 更换用户 Token 仍返回 200 | 需要双账号上下文对比 |
| 2 | 例：敏感配置/调试信息暴露 | ❌ | ✅ | 自动化目录遍历发现隐藏路径 | 手工未覆盖该静态路径 |

---

### 第 4 周：完整评估闭环 + C# 安全辅助工具实战（7h）

> **本周目标**：打通从资产梳理到整机评估的完整流程，并用自己最擅长的 C# 落地第一个合规安全小工具。

#### Day 22–24：信息收集与资产梳理基础

- [ ] **Day 22**：在本地靶场练习 `nmap` 基础端口与服务识别，理解开放端口、协议指纹与服务版本对后续分析的指引意义。
- [ ] **Day 23**：学习目录与接口发现的基本原理（状态码、响应长度基线过滤），在本地靶场观察常见字典发现机制与误报识别。
- [ ] **Day 24**：练习通过浏览器 DevTools → Sources 面板阅读前端 JS/SourceMap，梳理隐藏的 REST API 端点、路由结构与参数定义。

**核心原理**
- **为什么前端代码是金矿**：现代 SPA（Angular/React/Vue）会把路由表、API 路径、角色枚举和字段名打包在前端 Bundle 中。即使某些管理菜单对普通用户隐藏，其接口定义往往仍在前端代码中清晰可见。

**实操过程**
1. 对本地靶机执行基础服务版本识别（仅限本机或授权靶场）：
   ```bash
   nmap -sV -p 3000 localhost
   ```
2. 打开本地 Juice Shop 的 DevTools → Network → 筛选 `JS`，搜索 `/api/`、`/rest/`、`admin`，整理出一份完整的后端接口清单。

---

#### Day 25–27：TryHackMe 整机引导实战（2 台 Easy Linux 靶机）

- [ ] **Day 25**：完成第 1 台 TryHackMe Easy Linux 靶机的信息梳理与 Web 入口分析，记录每一步的思路。
- [ ] **Day 26**：完成第 1 台靶机的收尾复盘（总结配置薄弱点与系统加固措施），并启动第 2 台 Easy Linux 靶机。
- [ ] **Day 27**：完成第 2 台靶机，并按标准格式输出 2 份简洁的评估复盘报告。

**实操过程（标准化整机评估清单）**
1. **信息梳理**：记录开放端口、Web 服务类型、目录结构与公开组件版本。
2. **入口分析**：分析 Web 应用的输入点、认证机制与配置文件暴露情况。
3. **系统边界核查**：检查服务运行账户权限、敏感文件权限配置、计划任务与环境变量安全。
4. **蓝队加固复盘**：针对每个发现的问题，写出「如果这是我负责维护的服务器，应该如何配置加固」。

---

#### Day 28–30：用 C# 编写安全辅助小工具与 30 天总复盘

- [ ] **Day 28**：创建 .NET 8 控制台项目，设计并实现一个合规的 **HTTP 安全响应头审计工具（HeaderAuditor）**。
- [ ] **Day 29**：为工具增加批量 URL 读取、`SemaphoreSlim` 并发限速、超时控制与 Markdown 报告输出功能，并在本地 Juice Shop 上完成测试验证。
- [ ] **Day 30**：整理 30 天全部学习笔记、漏洞原理卡片与复盘报告，推送到 GitHub 仓库，制定下个月的进阶方向（.NET 代码审计 / 进阶靶场 / 内网安全）。

**C# 安全头审计工具核心设计思路**
- **检查目标**：自动化核查本地靶场或自家测试环境的 HTTP 响应是否缺失关键安全头：
  - `Content-Security-Policy`（缓解 XSS）
  - `X-Content-Type-Options: nosniff`（防止 MIME 类型嗅探）
  - `Strict-Transport-Security`（强制 HTTPS）
  - `X-Frame-Options` / `frame-ancestors`（缓解点击劫持）
  - `Referrer-Policy`（减少敏感 URL 泄露）
  - `Set-Cookie` 是否包含 `HttpOnly`、`Secure`、`SameSite`

```csharp
using System.Net.Http;

var target = args.Length > 0 ? args[0] : "http://localhost:3000";
using var http = new HttpClient { Timeout = TimeSpan.FromSeconds(5) };
using var response = await http.GetAsync(target);

string[] recommendedHeaders =
[
    "Content-Security-Policy",
    "X-Content-Type-Options",
    "Strict-Transport-Security",
    "Referrer-Policy",
    "X-Frame-Options"
];

Console.WriteLine($"# 安全响应头审计报告: {target}");
Console.WriteLine($"- 状态码: {(int)response.StatusCode} {response.StatusCode}\n");

foreach (var header in recommendedHeaders)
{
    var exists = response.Headers.Contains(header) || response.Content.Headers.Contains(header);
    Console.WriteLine($"- [{(exists ? "x" : " ")}] `{header}`: {(exists ? "已配置" : "缺失")}");
}
```

---

## 三、安全工程师成长习惯与复盘模板

### 三条长期坚持的习惯
1. **先懂原理再跑工具**：工具给出的任何结果，都要能手看原始 HTTP 报文并复现验证，拒绝盲目扫描。
2. **每次复盘必问三个问题**：
   - **代码根因**：架构或代码中究竟哪一行打破了信任边界？
   - **彻底修复**：在 C# / ASP.NET Core 中，最规范的修复写法是什么？
   - **纵深防御**：如果单一防线失效，下一层（如数据库权限、容器隔离、CSP、日志告警）如何兜底？
3. **严守法律与职业红线**：仅在本地靶场、官方在线平台、CTF 或持有明确书面授权的项目中测试。

### 单次实验复盘模板（直接复制记录）

```markdown
### [YYYY-MM-DD] 实验名称（如：PortSwigger - IDOR Lab）
- **所属分类**：注入 / 访问控制 / 认证与会话 / 客户端安全 / 服务端交互
- **实验平台**：PortSwigger / Juice Shop / TryHackMe
- **观察到的现象**：简述请求与响应的异常表现
- **底层原理**：从协议或服务端代码逻辑解释为什么会发生
- **C# 修复方案**：给出对应的安全代码片段或配置项
- **同类排查延伸**：在真实项目中，还有哪些关联接口容易出现相同问题？
```

---

## 四、本地与 GitHub 网页在线浏览方式

本仓库已同时适配 **GitHub 直接仓库阅读** 与 **GitHub Pages 网页文档站**：

1. **直接推送到 GitHub 在线阅读（推荐，零配置）**
   - 在 GitHub 新建一个空仓库（例如 `appsec-learning-roadmap`）。
   - 在本仓库目录执行推送命令后，直接打开 GitHub 仓库主页即可完整浏览目录、任务勾选框、表格、代码块与 Mermaid 图表。
2. **一键开启 GitHub Pages（带左侧目录与全文搜索）**
   - 本仓库根目录已包含零构建的 `index.html`（Docsify）与 `.nojekyll`。
   - 推送后进入 GitHub 仓库 **Settings → Pages → Build and deployment**，选择 `Deploy from a branch` → `main` → `/ (root)` 保存即可生成在线网页文档。
