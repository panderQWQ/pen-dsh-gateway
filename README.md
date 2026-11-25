# pen-dsh-gateway

把 **有道词典笔** 接到 **DeepSeek Harness (DSH)** 上的桥接插件。

DSH 的 web API（`/api/*`）是给浏览器用的：一次会话历史读返回的事件流动辄几百 KB，
小屏设备（词典笔、手表、ESP32 之类）既解析不动也显示不下。本插件在宿主里注册一组
`/api/pen/*` 轻量接口，**在服务端把事件流折叠成一条条「角色 + 纯文本」消息**，
笔端拿到的是可以直接往屏幕上画的数据。

> 配套的笔端小程序（`笔上DSH`）目前尚未开源。

---

## 特性

- **进程内 RPC，自动适配版本**：DSH 0.1.7+ 直接调用宿主进程内的 `typertGateway`；
  0.2.2+ 起 gateway 强制要求 `peer`，插件借用宿主连接服务的 owner `browserPeer`，
  绕开 `remoteAccess` 授权，无需浏览器登录
  （绕开新版 `/api` 的浏览器鉴权栅栏，非浏览器的 HTTP 回环 RPC 会被 401 拒绝）；
  DSH ≤0.1.1 自动回退 HTTP loopback（老的 `session.history` API）。
  首次调用探测一次通道，之后记住
- **折叠会话**：`assistant/chunk`、`reasoning`、`tool` 事件全部丢掉，
  只保留 `user/message` 与 `assistant/message` 的文本块
- **过滤系统注入**：DSH 会把 `runtime-context`（几 KB 英文 runtime 快照）、`tool-jobs`、
  `compact-checkpoint`、`model-selection`、`user-approval` 等塞成 `user/message`。
  只显示 `source.kind === 'user'` 的真人消息，跟官方 UI 一致——英文不再占满对话
- **长度截断**：单条消息默认截到 6000 字符（可配），避免糊满小屏
- **标题/上下文百分比**：标题取 `projections.values.title`；
  上下文占用取 `projections.values.contextPressure`，换算成 `pct`
- **归档过滤**：读宿主 `workspaceRegistry.archivedSessionIds`（0.1.7 删的是 `workspace.list` 这个 RPC，
  服务本身还在），归档会话不再出现在列表里
- **工作区分组**：`/sessions` 带 `groups[]` 与每条会话的 `group`/`groupName`，读宿主
  `workspaceRegistry.list()`；没登记工作区的会话按 `cwd` 兜底匹配，再不行归「其他」
- **长轮询**：`/watch` 挂起最多 25 秒，会话一有动静立刻返回（近似「服务器主动推送」）
- **运行时审批**：DSH 的 `approval/request` 是瀑布事件，浏览器桥在没开网页时会把请求挂死。
  插件用 `prepend` 抢在最前，判据是「有没有 `/watch` 长轮询挂着」——只有笔端真的在盯着时才接管，
  然后先压住浏览器桥 **5 秒**让笔上的人有机会点，窗口一过无论笔端答没答都放给浏览器
  （所以「笔开着但人不在旁边」绝不会把请求挂死）。浏览器的 `unavailable`（没有 UI 在听）
  不算结论，不会抢掉笔端的应答。笔端没在盯着则完全不插手
- **权限管理**：`/perm` 读取/切换 DSH 权限预设（审批策略 + 沙箱档位），走宿主的 `permissionPresets` 服务
- **指令系统**：`/commands` 列出该会话可用的 DSH 斜杠指令（走宿主 `commands` 服务，
  agent-scoped，按会话缓存 30s）；`/run` 执行 `/指令 参数`，返回指令回执或错误
  （`execute` 返回 undefined 视为未知指令）
- **沙盒档位单改**：`/sandbox` 只切换文件读写范围（只读 / 工作区可写 / 完全访问），
  写的是 DSH 官方 `sandbox/mode` 事件，不连带改审批策略
- **纯路径式缓存接口**：`/s/<id>`、`/h/<hex>`。
  有些嵌入式运行时（如有道词典笔的 falcon）**用 `downloadFile` 下载时会丢掉 URL 的 query**，
  所以缓存类接口必须无 query，插件为此专门提供了路径式版本
- **信任边界**：只接受 loopback 或本机网卡地址（自动信任 `本机IPv4:port`），可用 `trustedHosts` 追加

## 安装

**前置条件**

- 能跑 `dsh web` 的 DSH（本文在 DSH `0.1.7-rc.2` 上验证，向后兼容到 `0.1.1-rc.2`）
- Node.js **18+**（插件用了全局 `fetch` 与 `AbortSignal.timeout`）
- 笔和 PC 在**同一个局域网**

`dsh plugin --profile web ...` 内部就是 pnpm，所以下面三种写法都行。

### 方式 1：clone 源码（推荐，改起来方便）

```bash
# macOS / Linux
git clone https://github.com/panderQWQ/pen-dsh-gateway.git ~/pen-dsh-gateway
dsh plugin --profile web add link:$HOME/pen-dsh-gateway

# Windows (PowerShell)
git clone https://github.com/panderQWQ/pen-dsh-gateway.git $HOME\pen-dsh-gateway
dsh plugin --profile web add link:$HOME\pen-dsh-gateway
```

### 方式 2：让 dsh 直接拉 git 仓库

```bash
dsh plugin --profile web add github:panderQWQ/pen-dsh-gateway
```

### 方式 3：tarball

```bash
dsh plugin --profile web add https://github.com/panderQWQ/pen-dsh-gateway/archive/refs/heads/main.tar.gz
```

> 三种方式装完都要 **重启一次 `dsh web`**：插件是在启动时注册路由的。

### 装完确认

```bash
curl -s http://127.0.0.1:3080/api/pen/health
# {"ok":true,"plugin":"pen-gateway","version":"1.7.0"}
```

### 让笔连得上（网络与防火墙）

- DSH web 默认监听 `0.0.0.0:3080`；笔端填的地址是 **PC 的局域网 IP : 3080**，例如 `192.168.1.119:3080`
- **Windows**：首次启动会弹防火墙窗，勾选「专用网络」；或在「高级安全 Windows Defender 防火墙 → 入站规则」放行 TCP 3080
- **macOS**：系统设置 → 网络 → 防火墙 → 选项 → 允许 Node 接受传入连接
- **Linux**：`sudo ufw allow 3080/tcp`（或 `firewall-cmd --add-port=3080/tcp`）
- 插件自带信任边界：只接受 loopback 与**本机网卡地址**；如果你用了端口转发/反向代理，把外部 Host 加进 `trustedHosts`

### 平台适配

插件是**纯 JS（ESM）、零原生依赖**，跑在 DSH 自己的 Node 进程里，因此 **Windows / macOS / Linux（x64、arm64 均可）** 都一样。

| 项 | 说明 |
|---|---|
| 依赖 | 只有 `@deepseek-ai/schemastery`（DSH 自带）+ `node:os`；网络用全局 `fetch` |
| 平台差异 | 只有三处：`link:` 路径写法、系统防火墙、DSH 版本（需要 web profile） |
| 笔端要求 | 能发 HTTP GET 的小程序运行时即可（本项目笔端是「笔上DSH」） |
| 未适配 | 非 Node 环境（如纯浏览器/Deno）没测；需要 `ctx.webServer.register` 这个宿主能力 |


```bash
git clone https://github.com/panderQWQ/pen-dsh-gateway.git
dsh plugin --profile web add link:$PWD/pen-dsh-gateway
# 重启一次 dsh web（插件是加载时注册路由，重启后生效）
```

自测：

```bash
curl -s http://127.0.0.1:3080/api/pen/health
curl -s http://127.0.0.1:3080/api/pen/sessions | head -c 300
```

## 接口

| 方法 | 路径 | 说明 |
|---|---|---|
| GET/POST | `/api/pen/health` | 探活 |
| GET/POST | `/api/pen/sessions` | 会话列表 `{id,title,running,blank,updatedAt,group,groupName}` + `groups[]`、`grouped`（最多 40 条） |
| GET/POST | `/api/pen/tail?sessionId=&n=` | 尾部 n 条消息 + `running` + `ctx` |
| GET/POST | `/api/pen/snapshot?sessionId=&n=` | 完整快照（最多 400 条，返回 `savedAt`） |
| **GET** | `/api/pen/s/<sessionId>` | 路径式快照（缓存用，默认 120 条，无 query） |
| **GET** | `/api/pen/h/<hex>` | 回显 hex 编码的文本（笔端写配置文件用，无 query） |
| GET/POST | `/api/pen/before?sessionId=&seq=&n=` | `seq` 之前的 n 条（往上翻页） |
| GET/POST | `/api/pen/watch?sessionId=&since=&sinceSeq=&timeout=` | 长轮询；`since(updatedAt)` **或** 日志 seq 推进都算变化，返回带 `maxSeq` |
| GET/POST | `/api/pen/prompt?sessionId=&text=&mode=queue\|steer` | 发消息 |
| GET/POST | `/api/pen/new?cwd=` | 新建会话 |
| GET/POST | `/api/pen/models?sessionId=` | 模型列表（含 `current`） |
| GET/POST | `/api/pen/setmodel?sessionId=&provider=&model=` | 切换模型 |
| GET/POST | `/api/pen/cancel?sessionId=` | 停止当前轮 |
| GET/POST | `/api/pen/approvals?sessionId=` | 待审批的外部权限请求 |
| GET/POST | `/api/pen/approve?id=&allow=` | 批准/拒绝（`allow=0` 为拒绝） |
| GET/POST | `/api/pen/perm?sessionId=` | 权限预设目录 + 当前值 |
| GET/POST | `/api/pen/perm?sessionId=&preset=` | 切换权限预设 |
| GET/POST | `/api/pen/sandbox?sessionId=` | 读沙盒档位 + 三个可选档位 |
| GET/POST | `/api/pen/sandbox?sessionId=&mode=` | 单改沙盒档位（`read-only`/`workspace-write`/`danger-full-access`） |
| GET/POST | `/api/pen/search?q=` | 搜会话（宿主索引可用时内容级，禁用时退化为标题扫描，返回 `mode`） |
| GET/POST | `/api/pen/commands?sessionId=` | 该会话可用的 `/指令` 列表（`refresh=1` 强刷） |
| GET/POST | `/api/pen/run?sessionId=&line=` | 执行指令（`line` 以 `/` 开头的完整行） |
| GET/POST | `/api/pen/cfg?text=` | 回显文本（query 版，桌面调试用） |

返回体一律 `{ok:true, ...}` / `{ok:false, error:"..."}`，HTTP 状态码保持 200，方便嵌入式端解析。

原始事件 → 折叠后：

```json
{ "role": "user",      "text": "把渲染换成画布", "seq": 41 }
{ "role": "assistant", "text": "改好了，v0.5.0", "seq": 42 }
```

## 配置

在 profile 的插件配置里（`Config` schema，`@deepseek-ai/schemastery`）：

| 键 | 默认 | 说明 |
|---|---|---|
| `port` | `3080` | DSH web 端口（仅旧版 HTTP 回退通道用） |
| `trustedHosts` | `[]` | 额外放行的 Host，形如 `192.168.8.7:3080` |
| `newSessionCwd` | `''` | `/new` 新建会话的工作目录 |
| `maxMsgChars` | `20000` | 单条消息最大字符数（`0` = 不截断） |
| `approvals` | `true` | 笔端在线时把 DSH 审批请求转给笔端弹窗 |

## 工作原理

```
笔端小程序 ──HTTP(JSON)──▶ pen-gateway(本插件) ──▶ DSH web 内核
                              │
                              └─ DSH 0.1.7+：进程内 typertGateway.invoke（不经 HTTP，不受鉴权栅栏限制）
                                   session/list / session/page / session/projections / session/prompt …
                                 DSH ≤0.1.1：HTTP loopback POST /api/<method>（老方法名 + 老信封）
                                 折叠事件流、算标题与上下文百分比
```

新版宿主的 `/api/*` 有浏览器鉴权栅栏：非浏览器的 HTTP 回环 RPC 一律 401，插件因此改为
进程内直调宿主的 `typertGateway` 服务（`invoke({namespace:'session', method, args})`，
args 按 wire 字段精确匹配：多数方法是 `{request:{…}}`，`session/list` 是 `{_request:{…}}`，
`session/modelCatalog` 是 `{}`）。历史读用 `session.page`：尾部 seq 先从
`session.projections` 的 `asOfSeq` 取（它是日志最后一条事件的 seq；`throughSeq:-1` 是空页不是「最新」），
向上翻页传 `beforeSeq`。老版 DSH 没有这些 API，插件首启探测一次
（`session/modelCatalog` 只有新版有），失败就走老的 HTTP loopback + `session.history`。

## License

MIT
