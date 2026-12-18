# 微信读书 Skills

为 AI Agent 提供微信读书能力，支持搜书、查看书架、导入 HTML 或 Markdown 文件、导出笔记、查询阅读统计和浏览朋友在读动态等功能。

## 安装

```bash
npx skills add Tencent/WeChatReading -g
```

## 配置

使用前需要设置微信读书 API Key：

1. 前往 [https://weread.qq.com/r/weread-skills](https://weread.qq.com/r/weread-skills) 获取你的 API Key
2. 设置环境变量：

```bash
export WEREAD_API_KEY=wrk-xxxxxxxx
```

> API Key 绑定用户身份，所有需要用户身份的接口会自动注入，无需手动传入。

## 使用

安装后直接用自然语言与 Agent 对话即可：

```
"帮我搜一下三体"
"我最近哪几天读过三体？"
"这张有声书专辑我听到哪一集了？"
"看看我的书架"
"把附件中的旅行手记.html 导入微信读书书架"
"把读书笔记.md 放到我的微信读书书架上"
"我的微信读书昵称和签名是什么？"
"我这个月读了多久"
"导出我在这本书里的划线"
"给我推荐几本书"
"朋友们最近在读什么书？"
"这本书有什么热门划线"
"三体有什么点评"
```

## 功能

| 能力 | 说明 | 详细文档 |
|------|------|----------|
| 搜索书籍 | 书城搜索，支持电子书/有声书/网文/作者/全文等类型 | [`search.md`](skills/search.md) |
| 书籍信息 | 书籍详情、章节目录、阅读进度 | [`book.md`](skills/book.md) |
| 有声书/专辑信息 | 专辑介绍、集数、收听进度和时长 | [`album.md`](skills/album.md) |
| 单书阅读明细 | 逐日阅读时长、阅读天数、起读和读完日期、笔记数 | [`book.md`](skills/book.md) |
| 书架管理 | 查看书架（电子书 + 有声书 + 文章收藏） | [`shelf.md`](skills/shelf.md) |
| 文件导入 | 把指定的 HTML（`.html`）或 Markdown（`.md`、`.markdown`）附件或本地文件导入微信读书书架阅读 | [`file_import.md`](skills/file_import.md) |
| 用户基本信息 | 当前用户的昵称、头像和签名 | [`profile.md`](skills/profile.md) |
| 笔记划线 | 笔记概览、划线内容、个人想法 | [`notes.md`](skills/notes.md) |
| 热门划线 | 全书或指定章节的热门划线及划线人数 | [`notes.md`](skills/notes.md) |
| 阅读统计 | 阅读时长、天数、排行、偏好分析 | [`readdata.md`](skills/readdata.md) |
| 书籍点评 | 公开点评浏览与筛选 | [`review.md`](skills/review.md) |
| 推荐发现 | 个性化推荐、相似书推荐 | [`discover.md`](skills/discover.md) |
| 朋友在读 | 按更新时间查看发现页可见的好友阅读动态 | [`discover.md`](skills/discover.md) |

## 版本

当前版本：**1.0.7**

每次请求自动携带版本号，服务端会通过 `upgrade_info` 字段提供非阻塞升级提示；当次业务请求和回包不受影响。

## 许可证

[Apache-2.0](./LICENSE) — Copyright © 2026 Tencent
