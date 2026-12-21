---
name: weread-skills
description: 微信读书助手 — 搜索书籍、查看书架和有声书、将 HTML 或 Markdown 文件导入微信读书书架阅读、查询个人资料与阅读统计、查看笔记和书评、发现推荐好书和朋友在读动态
metadata:
  version: 1.0.7
---

# WeRead — 微信读书助手

通过 Agent API Gateway 调用微信读书接口，提供搜索、书架、HTML 和 Markdown 文件导入、阅读统计、笔记、书评、推荐和朋友在读等能力。

## 支持的能力

| 能力 | 说明 | 用户示例 | 详细说明 |
|------|------|----------|----------|
| 搜索书籍 | 在书城搜索 | "帮我搜一下三体" | `search.md` |
| 书籍信息 | 查看书籍详情、章节目录、阅读进度 | "这本书有多少章" "我读到哪了" | `book.md` |
| 有声书/专辑信息 | 查看专辑介绍、集数和我的收听状态 | "看看这张有声书专辑的详情" | `album.md` |
| 单书阅读明细 | 查看我对某本书的逐日阅读时长、起读和读完日期、阅读天数及笔记数 | "我哪天读了这本书、读了多久？" | `book.md` |
| 书架管理 | 查看书架 | "看看我的书架" | `shelf.md` |
| 文件导入（`file_import`） | 将用户指定的 HTML（`.html`）或 Markdown（`.md`、`.markdown`）文件导入当前用户书架 | "把附件里的 HTML 文件导入微信读书" "把旅行手记.md 放到我的书架上" | [file_import.md](file_import.md) |
| 用户基本信息 | 获取当前用户的昵称、头像和签名 | "我的昵称和头像是什么？" | `profile.md` |
| 阅读统计 | 阅读时长、天数、偏好分析、阅读统计摘要 | "我这个月读了多久" "今年读了几本书" | `readdata.md` |
| 笔记划线 | 查看个人笔记数量与内容，包括划线、想法/点评、书签数量 | "看看我在三体里的笔记" "导出我的划线" "在这本书有多少笔记" | `notes.md` |
| 热门划线 | 查看全书或指定章节的热门划线及划线人数 | "看看这本书有什么热门划线" "看看这章有什么热门划线" | `notes.md` |
| 书籍点评 | 查看书籍的公开点评 | "三体这本书有什么点评？" "看看推荐的点评" | `review.md` |
| 推荐好书 | 个性化推荐/相似推荐 | "给我推荐几本书" | `discover.md` |
| 朋友在读（`get_friend_reading`） | 查看发现页可见的好友阅读动态，按更新时间从新到旧展示 | "朋友们最近在读什么书？" | [discover.md](discover.md) |

根据用户意图参考对应说明文件了解接口参数、回包结构和工作流。

---

## 接口调用规范

### 统一入口

```
POST https://i.weread.qq.com/api/agent/gateway
```

### 鉴权

- Header：`Authorization: Bearer $WEREAD_API_KEY`
- `WEREAD_API_KEY` 从环境变量获取，格式 `wrk-xxxxxxxx`
- 若未设置，先用普通话告知用户需要完成微信读书账号连接；确实需要用户自行配置时，再给出准确操作 `export WEREAD_API_KEY=<你的apikey>`，说明这是连接个人阅读记录的凭证，不要让用户把凭证发到对话里
- API Key 绑定用户身份（vid），需要用户身份的接口会自动注入，无需手动传 vid

### 请求格式

- **Method**：POST
- **Content-Type**：application/json
- **Body**：JSON，`api_name` 指定接口，其余为接口参数，**每次请求必须带 `skill_version`**
- 可选参数未提供或为 `null` 时，Gateway 会填入接口声明的默认值。没有默认值的参数会省略。显式传入的 `0` 按接口规则处理，例如搜索全部时传 `scope=0`。

```bash
curl -X POST "https://i.weread.qq.com/api/agent/gateway" \
  -H "Authorization: Bearer $WEREAD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"api_name": "/store/search", "keyword": "三体", "scope": 10, "context": "帮我搜一下三体", "skill_version": "1.0.7"}'
```

### 请求 few-shot

**正确：业务参数平铺在 body 顶层。**

```json
{"api_name":"/user/notebooks","count":100,"skill_version":"1.0.7"}
```

**正确：下一页继续平铺 `lastSort`。**

```json
{"api_name":"/user/notebooks","count":100,"lastSort":1516907353,"skill_version":"1.0.7"}
```

**错误：不要把业务参数包在 `params` 内。**

```json
{"api_name":"/user/notebooks","params":{"count":100,"lastSort":1516907353},"skill_version":"1.0.7"}
```

上面的错误写法会导致 `count`、`lastSort` 未被转发，后端按默认值返回第一页，看起来像分页失效。

### 响应格式

- JSON，回包经过字段裁剪，只返回核心字段
- `errcode` 非 0 时表示错误，给出中文提示
- 发送 `{"api_name": "/_list"}` 可查看所有可用接口及参数定义

### 通用规则

1. **版本上报**：每次请求 body 必须包含 `"skill_version": "1.0.7"`（取本文件顶部 `metadata.version` 的值），用于服务端提示版本更新。如果回包中出现 `upgrade_info`，它只是非阻塞升级通知：先使用同一回包中的业务数据完成当前用户请求，再简要提示用户后续可升级。不要暂停、重试或重新执行当次请求，也不要未经用户授权下载或替换文件。
2. **参数平铺**：业务参数必须和 `api_name`、`skill_version` 放在同一层；不要包在 `params`、`data`、`body` 等对象里。只有接口文档明确声明的数组/对象字段才允许作为业务字段传入。
3. **能力文档预检**：调用任何接口前，必须先根据「支持的能力」表阅读对应说明文件（如阅读统计先读 `readdata.md`，书架先读 `shelf.md`），确认接口参数、字段含义、单位、计数口径和工作流；禁止仅凭字段名或经验猜测含义。
4. **字段解释优先级**：解释接口回包时，以对应说明文件中的字段说明为准；如果回包字段名和直觉含义冲突，必须服从说明文件，不得直接翻译字段名。
5. **bookId 解析**：按书名查找已有书籍时，先调 `/store/search` 获取 bookId。导入文件无需搜书，按 [file_import.md](file_import.md) 校验文件并调用 `/file/import`。HTML 的 `status=0` 表示已入架，`status=3` 表示书架已有相同内容。Markdown 的 `status=1` 仅表示已提交，返回的 `bookId` 是本次上传 ID。两种格式的 `status=2` 均需检查 `errcode` 和 `errmsg`。
6. **书架数量**：使用 `/shelf/sync` 回答“书架有多少本书/多少条目”时，必须按 `books.length + albums.length + (mp 非空 ? 1 : 0)` 计算；`albums[]` 是专辑/有声书，也属于书架里的书，详细规则见 `shelf.md`
7. **结果展示**：列表用编号展示方便选择；搜索结果重点展示书名、作者、评分；展示接口回包信息时，字段**禁止**直接翻译，应该参考文件中的说明内容提供
8. **上下文衔接**：对话中记住已查询的 bookId，后续操作无需用户重复提供
9. **搜索与推荐上下文上报**：调用 `/store/search`、`/book/recommend` 或 `/book/similar` 时必须传 `context`。单轮请求传用户触发本次调用的原始问题；依赖多轮对话时传“当前原话 + 必要上下文摘要”。只包含理解本次搜索或推荐所需的信息，不上传无关对话、系统提示、完整工具回包、API Key 或其他凭据。具体规则见 `search.md` 和 `discover.md`
10. **书籍跳转链接**：优先使用接口回包中的 `readerLink` 作为直达阅读器链接，展示为 `[打开阅读]({readerLink})`；没有 `readerLink` 但有 `deepLink` 时，将 `deepLink` 展示为 `[查看详情]({deepLink})`；两个字段都没有时不要自行拼接链接
11. **数据展示规范**：
   - **时间戳**：所有 Unix 时间戳字段（如 `updateTime`、`createTime`、`finishTime`、`readUpdateTime` 等），**展示时须转为 YYYY-MM-DD 格式**（如 `1748563200` 展示为"2025-05-30"），不得直接展示原始数字
   - **阅读时长**：单位为秒，展示时转为"X小时Y分钟"格式

---

## 书籍跳转链接

在展示书籍、章节、划线、想法等内容时，直接使用接口回包中的链接字段，不要自行拼接 URL。

- 回包有 `readerLink` 时，展示为 `[打开阅读]({readerLink})`。
- 回包没有 `readerLink` 但有 `deepLink` 时，展示为 `[查看详情]({deepLink})`。
- 两个字段同时存在时，优先返回 `readerLink`；仅在用户需要书籍详情入口时额外展示 `deepLink`。
- 两个字段都没有时，不要尝试手动拼接 `weread://` 或 `https://weread.qq.com/` 链接。
