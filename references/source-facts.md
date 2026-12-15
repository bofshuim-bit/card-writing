# 魅魔岛（MMD）源码级事实 · 2026-12-14

> 来源：`sexyai.ai` 线上产物（99 个 chunk，10MB）+ 沙箱分站 `c{roleId}.sbx.sexyai.ai`。
> 本文件为亲自扒的源码事实，不是转述。

## 1. 域名与分站

| 域名 | 用途 | 状态 |
|---|---|---|
| `sexyai.ai` / `www.sexyai.ai` | 主站（uni-app 壳） | 可访问 |
| `sexyai.top` | 旧域名 | DNS 已挂 |
| `meimoai3.com` | 永久地址发布页 | 可访问 |
| `meimoai14.com` | 备用（移动用户推荐） | 发布页列出 |
| `meimoai15.com` | 免翻 | 发布页列出 |
| `admin.aitchat.org` | 管理后台 | 可访问 |
| `h5.aitchat.org` | H5 分站 | 当前打不开 |
| `c{roleId}.sbx.sexyai.ai` | **沙箱分站**（每个角色一个源） | 可访问 |
| `c{roleId}.sbx.aitchat.org` | 旧沙箱子域 | 打不开 |

沙箱地址模板（`main.js` 的 `Ej()` 函数）：
```js
function Ej({protocol, hostname}){
  // 本地 localhost/127.0.0.1 → 本地沙箱
  // 否则 → protocol + "//c{roleId}.sbx." + topDomain
}
```
即线上 `https://c{roleId}.sbx.sexyai.ai/`。

## 2. 沙箱 iframe（源码 `pages-chat-host.CJo7U3Bp.js`）

```html
<iframe id="sbx" class="chat-iframe"
  sandbox="allow-scripts allow-same-origin allow-forms allow-modals
           allow-downloads allow-popups allow-popups-to-escape-sandbox"
  allow="clipboard-read"
  referrerpolicy="no-referrer"
  frameborder="0">
```

**与绮梦社沙箱的差别**：MMD 给了 `allow-same-origin`、`allow-popups`、`allow-popups-to-escape-sandbox`，还给了 `clipboard-read`。→ 沙箱里能读剪贴板、能弹窗。

## 3. 沙箱壳 CSP（`c{id}.sbx.sexyai.ai/` 的 meta，原文）

```
script-src 'self' 'unsafe-inline' 'unsafe-eval' https:;
style-src 'self' 'unsafe-inline';
img-src 'self' data: blob: https:;
media-src 'self' data: blob: https:;
font-src 'self' data: https:;
worker-src 'self';
frame-src 'none';
form-action 'none';
base-uri 'none';
object-src 'none';
```

- `frame-src 'none'` → **沙箱里不能嵌 iframe**。
- `worker-src 'self'` → 不能起 blob worker。
- `connect-src` 不写在 meta 里（注释说：meta 写了会和响应头取交集，掐掉按 Host 推的 r2.）。
- `script-src` 放行 `https:` 外链。

## 4. SDK 实现（`mmd-sbx.js` 里的 `globalThis.sdk`）

**文档没写的**（`pages-docs-ChatVersionGuide` 只列了 30 来个）：
- `sdk.loadScript(url, {timeoutMs})` — 动态加载外链脚本
- `sdk.loadScripts([url...], {timeoutMs})` — 批量加载
- `sdk.whenReady()` — 返回 Promise（等 SDK 就绪）
- `sdk.debug.log(...)` — 写调试面板
- `sdk.version` — `'1'`

**完整成员**：

```js
sdk.input      get / set / add / insert / clear / focus / blur / getCursor / setCursor
sdk.composer   show / hide / visible
sdk.message    send / edit
sdk.cache      get / set / remove
sdk.save       get / set / remove / keys
sdk.stage      open(kind) / close / el / visible
sdk.chrome     favorite / share / comments / back
sdk.role       get() → {name, avatarUrl}
sdk.user       get() → {nickname, avatarUrl}
sdk.on(name, fn)
sdk.loadScript / loadScripts
sdk.whenReady()
sdk.debug.log
sdk.version
```

**事件（源码 `cg(...)` 调用名）**：
`ready`、`message:new`、`message:done`、`message:stream`、`message:mount`、`message:unmount`、`input:change`、`conversation:switch`、`theme:change`、`back`、`stage:close`、`dispose`、**`script:error`**（文档没列）。

**错误码（源码出现）**：`INVALID_ARGS`、`HOST_DENIED`、`NOT_SUPPORTED`、`BUSY`、`UNAUTHORIZED`、`RATE_LIMITED`、`NETWORK`、`HO…`（存档未预载）。

**限频**：`message.send` / `message.edit` 有令牌桶（`RATE_LIMITED`）。

## 5. 硬上限（源码常量，`create.CZTB0d2d.js`）

| 字段 | 上限 | 出处 |
|---|---|---|
| 第一句话 `beginning` | **4000** | `wordCountTotal1:4e3` |
| 消息示例 `example` | **1000** | `wordCountTotal2:1e3` |
| 角色人设 `personality` | **10000** | `wordCountTotal3:1e4` |
| 功能栏 `statusbar` | **200** | `wordCountTotal4:200` |
| 角色描述 | **500 字** | `roleDesc.length>500` |
| 正则规则条数 | **500** | `regex.list.length>=500` |
| 正则名称 | **20** | `wordCount1>20` |
| 正则匹配式 | **1000** | `wordCount2>1e3` |
| 正则替换内容 | **20000** | `wordCount3>2e4` |
| 世界书条目标题 | **20 字** | 提示文案 |
| 世界书 Token 总预算 | **15000** | 提示文案 |

**注意**：旧资料写的「130 条正则」在当前编辑页已改成 **500**。

## 6. 导入 / 导出格式（源码 `validateRegexImportFormat` / `exportRegex`）

**导入校验（必填）**：
```js
// 顶层 4 键
["pageDepth", "beginning", "statusbar", "regex_scripts"]
// 每条规则 4 键
["id", "replaceString", "scriptName", "findRegex"]
```

**导入逻辑（`importRegex`）**：
```js
pageDepth = d.pageDepth === 1 ? 1 : 2;
chatVersion = (d.chatVersion != null && !(roleId > 0))
                ? (Number(d.chatVersion) >= 1 ? 1 : 0)
                : ...;
beginning = d.beginning;
statusbar = d.statusbar;
regex_scripts → parseRegexByPng
```
- 只接受 `.json` 文件。
- `chatVersion` 可选：在新建卡（roleId ≤ 0）导入时才生效——写 `1` 即新页/沙箱。

**导出格式（`exportRegex`）**：
```js
{
  pageDepth: 1 | 2,
  statusbar: "...",
  beginning: "...",
  regex_scripts: [{ id:-1, replaceString, scriptName, findRegex }]
}
```
**导出不含 chatVersion**。

## 7. 沙箱加载流程

```
pages-chat-host.CJo7U3Bp.js
  → <iframe id="sbx" sandbox="...allow-same-origin allow-popups...">
  → Ee({ iframe, roleId, sandboxOrigin: template.replace("{roleId}", roleId),
         userScope, theme, 回调一堆（openRecharge/openConversations/...） })
  → 宿主 ↔ 沙箱 postMessage 桥接
  → 沙箱壳里 globalThis.sdk = {...}; 卡片脚本用 sdk.*
```

## 8. 沙箱壳的 HTML 净化配置（DOMPurify，`mmd-sbx.js`）

源码里的 `th` 对象：

```js
ALLOWED_TAGS: [
  p,b,a,div,span,h1-h6,ul,li,ol,strong,em,br,img,pre,font,i,
  button,table,th,tr,td,input,textarea,label,select,option,
  video,script,user,summary,details,code,blockquote,hr,del,
  thead,tbody,s,
  svg,g,path,circle,ellipse,rect,line,polyline,polygon,text,tspan,
  defs,use,linearGradient,radialGradient,stop,clipPath,title
]
ALLOWED_ATTR: [
  href,src,alt,title,class,style,id,width,height,target,rel,
  colspan,rowspan,align,color,type,value,placeholder,checked,
  disabled,readonly,controls,poster,loop,muted,preload,open,
  datetime,lang,viewBox,xmlns,fill,stroke,stroke-width,
  stroke-linecap,stroke-linejoin,d,cx,cy,r,rx,ry,x,y,x1,y1,x2,y2,
  points,transform,offset,stop-color,stop-opacity,opacity,
  gradientUnits,clip-path,text-anchor,font-size,font-family
]
ALLOW_DATA_ATTR: false        // ← 自己写的 data-* 会被删
ALLOW_ARIA_ATTR: false
ALLOW_UNKNOWN_PROTOCOLS: false
FORBID_TAGS: [style, iframe, object, embed, link, meta, base, form]
KEEP_CONTENT: true
FORCE_BODY: true
```

要点：
- `data-*` 全部会被删（`ALLOW_DATA_ATTR:false`）→ 用 class / id。
- `<style>` / `<iframe>` / `<form>` 等不在白名单。
- `script` 在白名单里（但会被单独抽出来执行，不直接跑在消息节点里）。
- SVG 标签和属性单独放开一批（配色/绘图可用）。

## 9. 宿主 ↔ 沙箱的桥接配置（`sandbox-security-config`）

- API 路径白名单（部分）：`/api/message2/history`、`/api/message/history/page/any`、`/api/message/regenerate`、`/api/message2/regenerate`、`/api/message/edit`、`/api/chat2/completions/stream`、`/api/role/regexp/list`、`/api/regexp/list`、`/api/instruction/list`、`/api/user/info`、`/api/user/global/info`、`/api/user/model/usage/log/record`、`/api/summary/anchor/delete` 等。
- 消息类型：`IFRAME_READY`、`STREAM_REQUEST`、`DOWNLOAD_FILE`、`TOGGLE_ANDROID_KEYBOARD_FIX` 等。
- storage key 白名单（几十个前缀/精确名）。
- 禁止透传：`cookie`、`set-cookie` 等。

## 10. 平台主题变量（`--chat-*`）

- `--chat-modal-bg` `--chat-modal-surface` `--chat-modal-text` `--chat-modal-muted` `--chat-modal-accent` `--chat-modal-input-bg` `--chat-modal-input-text` `--chat-modal-cancel-bg` `--chat-modal-btn-bg` `--chat-modal-btn-border`
- 文档里还有：`--chat-bg` `--chat-text` `--chat-accent` `--chat-bubble-ai-bg` `--chat-bubble-user-bg` `--chat-bubble-text` `--chat-composer-*` `--chat-input-*` `--chat-shortcut-*`

## 11. 真机探测（2026-12-14 用户实测，新页 + 旧页）

### 新页（沙箱）· `c320285.sbx.sexyai.ai`
```
UA: Chrome/158 Android, 视口 394x734
节点 116 | script 1 | iframe 0 | sdk: object
sdk keys: input, composer, message, cache, save, stage, chrome, role, user,
          on, loadScript, loadScripts, whenReady, debug, version
sdk.version: 1
role.get(): {"name":"万里方程","avatarUrl":"https://r2.sexyai.ai/..."}
user.get(): {"nickname":"黑白琴键","avatarUrl":"..."}
```
`data-chat` 实测：
```
root, header, header-back, header-title, header-actions, messages, list,
list-spacer×2, message-frame, author-stage, composer, shortcut,
instruction-bar, instruction-back, instruction-chip×31, assistant,
input, model-chip, send, author-css
```
`data-slot` 实测：`header-extra, left, right, toolbar`
关键节点：`.item 0` / `.mes_text 0` / `[data-chat="message"] 0`（没发消息时）/ `textarea 1` / `[data-chat="input"] 1` / `[data-chat="send"] 1` / `.lt-send 0`

### 旧页 · `www.sexyai.ai/#/pages/chat/...`
```
节点 1097 | script 8 | iframe 1 | sdk: undefined
data-chat 统计: 空
```
class 频次（前 25 实测）：
```
u-popup ×39, u-popup__trigger ×39, instruction-chip ×31,
vditor-tooltipped ×28, vditor-toolbar__item ×25, vditor-reset ×4,
option-item ×8, shortcut-btn ×6, sb-icon ×6, sb-text ×6,
header-meun ×4, btn-icon ×4, icon-box ×4
```
data-* 实测：`data-type ×46, data-value ×14, data-key ×8, data-tag ×6, data-mode ×3, data-page ×1`（其余是 Vue 的 `data-v-*`）
关键节点：`.item 3` / `.mes_text 0` / `textarea 2` / `.chatMsgTextarea 2` / `.lt-send 0`
→ **旧页也改版了，`.mes_text` 不再存在；消息容器仍是 `.item`，渲染用 vditor。**

### 两代对照（实测）
| 项 | 新页（沙箱） | 旧页 |
|---|---|---|
| 源 | `c{roleId}.sbx.sexyai.ai` | `www.sexyai.ai` |
| SDK | ✅ `window.sdk` | ❌ undefined |
| 选择器体系 | `[data-chat]` / `[data-slot]` | 普通 class（`.item` 等） |
| 消息 | `[data-chat="message-frame"]` + assistant | `.item` |
| 输入 | `[data-chat="input"]` | `.chatMsgTextarea` / `textarea` |
| 发送 | `[data-chat="send"]` | 待细查 |
| 渲染 | 未知 | vditor-reset |
| 节点量 | 116 | 1097 |

## 12. 真机 DOM 结构（2026-12-14 第二轮实测）

### 新页（沙箱，有 sdk）

```
[data-chat="root"] (div)
 ├─ header[data-chat="header"]
 │    header-back / header-title(img+span名) / header-actions(4 button)
 │    + [data-slot="header-extra"]
 ├─ main[data-chat="messages"]
 │    └─ div[data-chat="list"]
 │         ├─ div > div "角色名"
 │         ├─ div[data-chat="list-spacer"]
 │         ├─ div[data-chat="message-frame"]
 │         │    └─ article[data-chat="message"][data-from="ai"][data-state="done"]
 │         │         ├─ div[data-chat="message-avatar"]
 │         │         ├─ div[data-chat="message-name"]
 │         │         ├─ div[data-chat="message-body"]  ← 卡片 HTML 在这
 │         │         └─ time[data-chat=…]
 │         ├─ div[data-chat="list-spacer"]
 │         ├─ div[data-slot="left"] / div[data-slot="right"]
 │         └─ div[data-chat="author-stage"][data-stage="closed"]
 ├─ footer[data-chat="composer"]
 │    ├─ div[data-slot="toolbar"]
 │    ├─ div.composer-shortcut-wrap > div[data-chat="shortcut"]（6 个 button）
 │    │    + div.hidden[data-chat="instruction-bar"] > instruction-back + instruction-scroll > instruction-chip ×31
 │    ├─ div.composer-row
 │    │    ├─ div.assistant-anchor > button[data-chat="assistant"][data-action="assistant"]
 │    │    ├─ div.composer-field
 │    │    │    ├─ textarea[data-chat="input"]  placeholder="快来聊天吧~" maxlength="2000"
 │    │    │    ├─ button[data-chat="model-chip"]
 │    │    │    └─ button[data-chat="send"]   ← 初始带 disabled
 │    │    └─ button > img
```

关键点：
- `[data-chat="message"]` 是 `<article>`，属性 `data-from="ai"|user`、`data-state="done"|streaming`；消息体在 `[data-chat="message-body"]`。
- **`textarea[data-chat="input"]` 的 `maxlength="2000"`**。
- `[data-chat="send"]` 初始 `disabled=""`。
- `[data-chat="author-css"]` 在 `<head>` 里。
- `[data-chat="shortcut"]` 的 6 个按钮：模型设置 / 对话设置 / 选择指令 / 总结剧情 / 新的聊天 / 用户人设。
- 顶部 `header-extra`，底部 `left` / `right` / `toolbar` 是给卡片留的 slot。

### 旧页（无 sdk）

**消息**：
```
uni-view.item.Ai.avatar-body
  uni-view.touch-scope
    uni-view.content.left
      文本（直接是文本节点！）
```
→ 旧页**没有 `.mes_text`**；消息文本直接是 `.content.left`（`.item.Ai` 下）。

**输入区**：
```
uni-view#chat-input-scope.chat-input-scope.has-toolbar
  ├─ uni-image.btn-icon.chat-send-proxy     ← 发送键
  ├─ uni-textarea.chatMsgTextarea
  ├─ uni-view.chat-input-collapsed-row
  │    └─ uni-view.chat-input-collapsed-display
  ├─ uni-view.chat-input-bottom-row
  └─ uni-view.more-options-scope > uni-image.btn-icon
```

**shortcut-btn 文本**：模型设置 / 对话设置 / 选择指令 / 总结剧情 / 新的聊天 / 用户人设

**option-item 文本**：复制 / 删除 / 回溯 / 开启新的故事 / 简转繁 / 繁转简 / 去除异常符号 / 去除异常文字

**iframe**：只有 1 个，`<iframe id="vditorExportIframe" style="width:100%;height:0;border:0">`（vditor 导出用，不是聊天）

**注意**：旧页是 **uni-app 的 `<uni-view>` / `<uni-image>` 自定义标签**，不是普通 `div`。选择器要用 `.item` / `.content.left` / `.chatMsgTextarea` 这些 class，不要用 `div` 打头。

## 13. 世界书 / 总结 / 规则执行（API 层）

### 世界书
```
/api/role/lorebooks/info
/api/role/lorebooks/entry/batch/save
```
- 世界书内容随角色走，挂在角色上（`/api/role/...`）。
- 世界书条目批量保存端点存在；客户端没有 worldbook 字段解析，注入逻辑在服务端（**未证实**，属于推测）。

### 总结（summary）· 10 个端点
```
/api/summary/execute              /api/summary/status
/api/summary/panel                /api/summary/settings/save
/api/summary/anchor/save          /api/summary/anchor/delete
/api/summary/content/edit         /api/summary/content/restore
/api/message/summary/switch       /api/message2/summary/switch
```
字段：`summaryModelId`、`summaryPrompt`、`summaryChars`、`introSummary`、`summaryState`、`summaryAnchorSaveReq`、`summaryAnchorDeleteReq`、`summaryContentEditReq`、`summaryContentRestoreReq`、`summarySettingsSaveReq`、`summaryPanelReq`、`summaryExecuteReq`、`summaryStatusReq`。

### 会话 / 存档
```
/api/conv/extra/info   /api/conv/extra/copy   /api/conv/profile/info
/api/role/conversation/kv/remove   /api/conversation2/list   /api/conversation2/edit
```

### 流式
```
/api/chat2/completions/stream     （新页）
/api/chat/completions             （旧接口）
/api/message/history/page/any     /api/message2/history
/api/message/regenerate           /api/message2/regenerate
/api/message/edit                 /api/message2/edit
```

### 规则执行位置（2026-12-15 更正）
- 客户端 chunk 里**没有** `findRegex` / `regex_scripts` 的运行时代码（只在编辑器 `create.CZTB0d2d.js` 里出现过）。
- ~~结论：正则替换由服务端在下发消息前完成~~ **这条结论撤回**：没有证据。
- 对照绮梦社（hearthroom）官方开源代码：规则**在读者浏览器里跑**（`web/src/lib/regex-rules.ts`：「規則在看的人的瀏覽器裡跑」；沙箱模式在壳的 Worker 里跑，`src/sandbox.ts`）。
- MMD 是否同样在浏览器端执行**未证实**；只能确认客户端没找到实现代码。

## 14. 流式与消息数据（2026-12-14 第三轮实测）

### 旧页：window.postMessage
```json
{"type":"STREAM_MESSAGE","requestId":"req_1797..._16","data":{"message":"<token>"}}
{"type":"STREAM_DONE","requestId":"req_1797..._16"}
```
- 逐 token 发送（每个 token 1~5 字），最后一条 `STREAM_DONE`。
- 拼接所有 `data.message` = 完整 AI 输出。
- 流式开始前先插一条占位消息：
  ```json
  {"sendMessageId":436203518,"replyMessageId":436203519,"id":436203519,
   "roleId":293333,"userId":454851,"conversationId":10631450,"modelId":21,
   "type":1,"direction":2,
   "content":"消息生成中，请勿重复发送消息，两分钟后点击右上角刷新即可。若10分钟仍无消息，可点击“重新生成”",
   "consumption":0,"isValid":1,"createTime":1797273227185}
  ```

### 新页：SDK 事件（`sdk.on`）
```js
sdk.on('message:stream',  m => ...)   // m = {id, role, content}
sdk.on('message:done',    m => ...)
sdk.on('message:new',     m => ...)
sdk.on('message:mount',   m => ...)
sdk.on('message:unmount', m => ...)
```
- `message:stream` 的 `content` 是**累计全文**（不是增量）——最后一次 stream / done 的 content 就是完整输出。
- `id` 形如 `l2`（实时 live）、`h436189919`（历史 history）、`h-1`（开场白）。
- 新页流式**不走 window.postMessage**，所以 hook `window.message` 抓不到，必须 `sdk.on`。

### AI 输出格式（是卡协议，不是平台协议）
两页的模型输出结构一致（`<dream_plot>` 外壳），但状态段因卡而异：

旧卡「夏，鸣蝉，童年」：
```
<dream_plot>
<dream_body>正文…</dream_body>
<dream_after_format>
<GC_UI>
[#姓名=小满#]
[#生命值=100#]
[#金币=兜里三颗弹珠#]
[#当前位置=自家院子、方桌旁#]
[#本段概括=…]
[#选项1=去后院看那箱子#|放下碗筷，往后院棚子走#]
[#选项2=…|…]
</GC_UI>
</dream_after_format>
</dream_plot>
```
新卡「万里方程」：
```
<dream_plot>
<dream_body>正文…</dream_body>
<dream_after_format>
〔选项〕
A｜跟白芷去院务翻柜台上的登记表，和这张对一遍。
B｜留下来把这箱暂存物资清点一遍，看里面到底是些什么。
</dream_after_format>
</dream_plot>
```

**结论**：`<dream_plot>` / `GC_UI` / `[#…#]` / `〔选项〕` 都是**卡作者约定 + 正则渲染**的，平台不解析语义，只把整段文本交给前端。渲染方式 = 正则替换（绮梦社开源实现是浏览器端；MMD 未证实）。

### 初始化数据（新页 bridge）
- 指令列表：`{list:[{id,name,content,sort,...}]}` （用户的快捷指令）
- 存档配额：`{entries:[], used:0, quota:10}`
- 总结面板状态：`{showBubble, execRunning, memoryBlocked}`
- 聊天数据：`{value:{v:2, messages:[{id, from, content, createdAt, type}]}}`
- 消费：`{deductNum:20}`

### 初始化数据（旧页）
- 总结设置：`{enabled, autoEnabled, threshold:8, currentNum, summaryModelId, capacityLimitChars:20000, minRounds:6, maxRounds:10, bubbleRounds:8, remindInterval:5, models:[…]}`
- 总结状态：`{status:"IDLE", reason, timestamp, summaryChars, wordLimit}`
- 历史消息：`{total, content:[{id, roleId, userId, conversationId, modelId, type, direction, content, …}]}`
- 角色：`{id, name, roleDesc, beginning, beginningZh, example, personality, …}`
- 会话列表、生图模型配置
