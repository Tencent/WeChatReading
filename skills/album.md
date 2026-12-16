# album — 有声书/专辑信息

查看一张有声书或听书专辑的资料，以及当前用户对它的收听状态。

## 接口

### `/album/info`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `albumId` | string | 是 | 专辑 ID，可从 `/shelf/sync` 的 `albums[].albumInfo.albumId` 获取；不要用电子书 `bookId` 代替。|

```json
{"api_name":"/album/info","albumId":"<专辑ID>","skill_version":"1.0.7"}
```

API Key 确定当前用户。接口的 `albumInfo` 是专辑资料，`albumInfoExtra` 是该用户的收听状态；两者不要混为一谈。

| 字段 | 说明 |
|------|------|
| `albumInfo.albumId` | 专辑 ID |
| `albumInfo.name` / `authorName` | 专辑名称 / 作者或演播者名称 |
| `albumInfo.cover` / `intro` | 封面 URL / 简介 |
| `albumInfo.trackCount` | 音频集数 |
| `albumInfo.finish` / `finishStatus` | 专辑内容是否已完结 / 展示文案；不是当前用户是否听完 |
| `albumInfo.updateTime` | 专辑更新时间，Unix 秒 |
| `albumInfoExtra.todayListenCnt` / `totalListenCnt` | 专辑整体今日 / 累计收听次数；不是当前用户的收听次数 |
| `albumInfoExtra.trackId` / `trackProgress` | 当前用户最后收听的单集 ID / 该集进度（0–100） |
| `albumInfoExtra.listenTime` | 当前用户对该专辑的累计收听时长，秒 |
| `albumInfoExtra.totalDuration` | 专辑内容总时长；不是用户已收听时长 |
| `albumInfoExtra.secret` | 当前用户是否将该专辑设为私密 |
| `albumInfoExtra.relatedBookIds` | 关联电子书 ID 列表，存在时返回 |

## 使用

1. 已有 `albumId` 时直接查询；从书架选专辑时使用 `albums[].albumInfo.albumId`。
2. 展示专辑资料时取 `albumInfo`；回答“我听了多久、听到哪集”时取 `albumInfoExtra`。
3. `trackProgress` 是最后收听单集的进度，不能当作整张专辑的完成百分比。`finish` / `finishStatus` 描述专辑内容是否完结，也不能当作用户已听完。
4. 缺失字段不补成 0。封面只提供 URL；需要离线图片时，不能把 URL 当成已下载的文件。
