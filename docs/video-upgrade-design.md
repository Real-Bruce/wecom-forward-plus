# 视频转发升级设计方案（路线 A）

> 状态：已实施（Commit 1 SDK 替换、Commit 2 视频转发均已落地；真机 T3 清单待预发环境执行）
> 目标环境：Dify 1.17.1（自部署，已开通视觉与文件上传），Python 3.12（Docker `python:3.12-slim`）

## 1. 目标

将企业微信依赖从 `wecom-aibot-python-sdk` 1.0.2 升级为 `wecom-aibot-sdk` 1.0.8，
打通 **企微视频接收 → Dify `type:"video"` 上传** 链路。

分两个 commit（依赖替换 / 视频功能），各自同步 README，提交前 `pytest` 全绿。

## 2. 背景调研结论（已核实源码与官方文档）

### 2.1 候选 SDK 对比

| PyPI 包 | 版本 | 导入名 | 接收视频 | 发送视频 | API 兼容现项目 | Python 要求 |
| --- | --- | --- | --- | --- | --- | --- |
| `wecom-aibot-python-sdk`（现用） | 1.0.2 | `aibot` | ❌ | ❌ | — | ≥3.8 |
| `wecom-aibot-sdk-python` | 0.1.7 | `wecom_aibot_sdk` | ❌ | ✅ ≤200MB | 低 | ≥3.10 |
| **`wecom-aibot-sdk`（选定）** | 1.0.8 | `wecom_aibot_sdk` | ✅ `message.video` | ✅ ≤~50MB | 中（3 处适配） | ≥3.10 |
| `wecom-aibot-py-sdk` | 2.0.0 | `aibot` | ✅ | ✅ ≤50MiB | 高（近乎直换） | **≥3.15**（环境门槛，排除） |

选定 `wecom-aibot-sdk` 1.0.8 的理由：原仓库作者的正统续作；接收侧
`MessageType.VIDEO` + `message.video` 事件分发已在源码核实（PyPI README 未提及）；
Python 3.12 可用，不需要升级运行环境。

### 2.2 新包与现用包的 API 差异（适配点）

| 项 | 现用 `aibot` 1.0.2 | 新 `wecom_aibot_sdk` 1.0.8 |
| --- | --- | --- |
| 构造 | `WSClient(WSClientOptions(bot_id=..., secret=...))` | `WSClient(bot_id=..., secret=...)` 关键字参数 |
| `disconnect()` | 同步 | **async** |
| `download_file` 返回 | `tuple[bytes, str \| None]` | **dict** `{"buffer": bytes, "filename": str \| None}` |
| 事件器 | pyee AsyncIOEventEmitter | 自实现监听器（sync/async handler 均可） |
| 被顶替下线 | 无限重连 | `disconnected_event`，**停止自动重连** |

保持不变：帧仍是 dict（`frame.get("body")` 原样可用）、
`reply_stream(frame, stream_id, content, finish=...)` 签名兼容、
`generate_req_id` 照常导出、`connected/disconnected/reconnecting/error` 事件名不变。

新包发送视频能力（本期不用）：`upload_media(bytes, type="video", filename=...)`
→ `media_id`；`reply_media(frame, "video", media_id, video_title=..., video_description=...)`。
上传硬限制 512KB × 最多 100 分片 ≈ 50MB。

### 2.3 Dify 1.17.1 视频上传要求（官方 API 文档核实）

`POST /files/upload`：

- multipart 表单 `file` + `user`；文件归上传 user 所有，后续 chat 请求必须带同一
  user（项目已用 `wx_<account>` 统一，满足）。
- 文件名不能含 `/` 或 `\`；扩展名不限（部署黑名单
  `UPLOAD_FILE_EXTENSION_BLACKLIST` 默认为空）。
- file 部分**必须声明 MIME 类型**，否则 `415 unsupported_file_type`
  （项目用 `mimetypes.guess_type`，`.mp4 → video/mp4`，满足）。
- 大小按类别限制（默认）：图片 10MB / 音频 50MB / **视频 100MB** / 其他文件 15MB；
  自部署可用 `UPLOAD_VIDEO_FILE_SIZE_LIMIT` 等调整；超限返回
  `413 file_too_large`（message 为空串，以 code 为准，现有 413 映射可复用）。

`POST /chat-messages` 的 `files[]`：

- `type` 枚举 `image / document / audio / video / custom`，视频必须用
  `type: "video"`，不能塞进 document。
- `transfer_method: "local_file"` + `upload_file_id`（项目现有方式）。
- **Agent 应用忽略文件引用，不会处理其内容**——视频理解需 Chatflow/聊天助手类应用。

应用侧前提：文件上传设置中需**勾选视频类型**（与"视觉"是独立开关），
且所选模型支持视频输入；可用 `GET /parameters` 核对
`system_parameters.video_file_size_limit`（默认 100，单位 MB）。

## 3. 实施方案

### Commit 1：SDK 替换 + API 适配（无功能变化）

1. **`pyproject.toml` / `uv.lock`**
   - `wecom-aibot-python-sdk>=1.0.2` → `wecom-aibot-sdk>=1.0.8`
   - `requires-python` 从 `>=3.9` 提到 `>=3.10`（新包硬要求；Docker 镜像不受影响）
   - `uv lock` 重新生成锁文件
2. **`src/wecom_client.py`**（4 处适配 + 1 处新增监听）

   ```python
   # import：WSClientOptions 不再存在
   from wecom_aibot_sdk import WSClient, generate_req_id

   # 构造：关键字参数
   self._client = WSClient(bot_id=..., secret=..., max_reconnect_attempts=-1)

   # _download_media：返回值 tuple → dict
   result = await self._client.download_file(url, aeskey)
   data, filename = result["buffer"], result.get("filename")

   # disconnect：同步 → async
   async def disconnect(self) -> None:
       await self._client.disconnect()
   ```

   - 新增 `event.disconnected_event` 监听 → `logger.error`（新包被顶替下线时
     停止自动重连，必须留痕，否则组静默离线；本期只记日志不做自动恢复）。
   - `_send_reply` / `_route` / `_extract_user` 无需改动。
3. **`src/group_manager.py`**：`_disconnect` 改 `async def`，内部
   `await client.disconnect()`；调用点 `apply()` / `shutdown()` 均已是 async，补 `await`。
4. **`src/main.py`**：`_run_env` 的 finally 中 `client.disconnect()` →
   `await client.disconnect()`。
5. **测试适配**：`tests/test_wecom_client.py` FakeSdkClient、
   `tests/test_group_manager.py` FakeClient（见 §5 T1）。
6. **README.md / README.zh-CN.md**：依赖名与 Python 版本要求。

### Commit 2：视频转发功能

1. **`src/attachment.py`**：`KIND_VIDEO = "video"`。
2. **`src/dify_client.py`**：`MAX_VIDEO_FILE_BYTES = 100 * 1024 * 1024`。
3. **`src/wecom_client.py`**：注册 `message.video` → `_on_video`：

   ```python
   async def _on_video(self, frame) -> None:
       body = frame.get("body") or {}
       video = body.get("video") or {}
       if not video.get("url"):   # body 结构无官方文档，按 file/image 惯例假设
           logger.warning("Video frame without url (group=%s), body keys=%s",
                          self._group_id, sorted(video))   # 只记字段名，不记值
       await self._route_media(frame, [video], KIND_VIDEO, "video.mp4")
   ```

   - 下载失败自动走现有 `FILE_DOWNLOAD_FAILED_REPLY` 路径。
   - fallback 文件名 `video.mp4` 保证 MIME 猜测为 `video/mp4`（Dify 415 防线）。
4. **`src/message_handler.py`**：大小预检改三档映射
   `{image: 10MB, video: 100MB, document: 15MB}`；`files[].type` 已用
   `attachment.kind`，零改动自动生效。
5. **`src/constants.py`**：`FILE_TOO_LARGE_REPLY` 文案加入「视频最大100MB」。
6. **新增测试**（见 §5 T2）。
7. **README.md / README.zh-CN.md**：转发表加视频行、大小限制、错误回复表、
   Dify 前提（应用需勾选视频类型）。

改动面：约 7 个源文件 + 3 个测试文件 + 2 个 README + 锁文件；
无新增模块、无新增环境变量，管理后台/数据库不受影响。

## 4. 风险与待实测项

| # | 风险 | 处置 |
| --- | --- | --- |
| 1 | 视频帧 body 结构无文档，按 `video.{url,aeskey}` 惯例实现 | 失败有友好回复 + 字段名日志，实测一帧即可校正 |
| 2 | SDK 支持 ≠ 企微服务端一定推送 `message.video` | 实测验证；不推送则此功能无流量入口（也无害） |
| 3 | 大视频下载+上传耗时：企微媒体 URL ~5 分钟过期，Dify 侧总超时 300s | 100MB 视频可能踩线；先按现值上线，实测再调 |
| 4 | 被顶替下线不再自动重连（新包行为变化） | Commit 1 加 error 日志；自动恢复列为后续可选 |
| 5 | Dify 应用侧未勾选视频类型 / Agent 应用忽略文件内容 | 部署前提，写入 README |

## 5. 测试方案

沿用现有测试风格：Fake/Stub + pytest-asyncio auto，全部离线可跑。

### T1 单元测试 — Commit 1（SDK 适配回归）

改造现有 Fake（不新增断言，保证原行为不变）：

| 文件 | 改动 | 覆盖 |
| --- | --- | --- |
| `tests/test_wecom_client.py` | `FakeSdkClient.download_file` 返回 dict；`disconnect` 改 async | 全部既有路由/下载用例原样通过 = 适配无回归 |
| `tests/test_group_manager.py` | `FakeClient.disconnect` 改 async | 全部既有 apply/shutdown 用例原样通过 |

新增契约用例（防 SDK API 漂移，离线、不连接）：

```python
async def test_sdk_api_contract():
    import inspect, asyncio
    from wecom_aibot_sdk import WSClient, generate_req_id
    sig = inspect.signature(WSClient.__init__)
    assert "bot_id" in sig.parameters and "secret" in sig.parameters
    assert "max_reconnect_attempts" in sig.parameters
    assert asyncio.iscoroutinefunction(WSClient.disconnect)
    assert callable(generate_req_id)
```

### T2 单元测试 — Commit 2（视频功能）

`tests/test_wecom_client.py` 新增（对齐 `test_on_image_*` 风格）：

| 用例 | 断言 |
| --- | --- |
| `test_on_video_downloads_and_forwards_attachment` | handler 收到 1 个附件，`kind == "video"`，data 为下载内容 |
| `test_on_video_falls_back_name_to_mp4` | 下载无文件名时 `filename == "video.mp4"`（保 MIME） |
| `test_on_video_keeps_server_filename` | 返回文件名（含引号）被清洗保留，如 `demo.mov` |
| `test_on_video_without_url_replies_download_failed` | 无 url → `FILE_DOWNLOAD_FAILED_REPLY`，handler 不被调用 |
| `test_on_video_download_failure_replies_and_skips_handler` | 下载抛异常 → 同上 |
| `test_on_video_empty_content_still_routes` | 视频无文本仍转发（附件非空不跳过） |

`tests/test_message_handler.py` 新增（对齐 `test_image_over_limit_*` 风格）：

| 用例 | 断言 |
| --- | --- |
| `test_video_under_100mb_passes` | 如 20MB 视频（>document 上限）通过预检并上传 |
| `test_video_over_limit_fails_fast` | 100MB+1 → `FILE_TOO_LARGE_REPLY`，Dify 未被调用 |
| `test_video_ref_uses_type_video` | `files[] == {"type":"video","transfer_method":"local_file","upload_file_id":...}` |
| `test_video_only_uses_default_query_and_consistent_user` | 无文本 → `FILE_DEFAULT_QUERY`；上传与 chat 同 `wx_<account>` |
| `test_video_upload_413_maps_to_too_large` | 服务端 413 → 超限文案 |
| `test_reset_keyword_with_video_still_forwards` | 重置词+视频附件不重置、照常转发 |

`tests/test_dify_client.py`：可加 1 个 `mimetypes` 断言 `.mp4 → video/mp4` 防退化。

### T3 真机手动测试清单（预发环境，真实机器人 + Dify 1.17.1）

前置：Dify 应用文件上传设置勾选视频、模型支持视频输入；
用 `GET /parameters` 留档 `video_file_size_limit`。

| # | 场景 | 预期 | 优先级 |
| --- | --- | --- | --- |
| 1 | 发小视频（<10MB .mp4） | Dify 返回视频理解回答；**抓日志确认 video 帧 body 字段名**（风险 1 校正点） | P0 |
| 2 | 发 10~100MB 视频 | 正常转发（验证三档预检不误伤） | P0 |
| 3 | 发 >100MB 视频 | 立即回复超限文案，Dify 无请求 | P0 |
| 4 | 同一用户视频后接文本追问 | `conversation_id` 延续，上下文含视频 | P1 |
| 5 | .mov / .avi 格式 | 正常或友好失败（视 Dify/模型支持），不崩 | P1 |
| 6 | 以"文件"形式发 .mp4 | 仍走 document 15MB 路径（确认"明确不做"边界） | P1 |
| 7 | 图片/文件/图文混排/语音/重置词各发一条 | 与升级前行为一致 | P0 回归 |
| 8 | Dify 应用关闭视频类型后发视频 | 回复「文件上传失败」，进程不崩 | P1 |
| 9 | 管理后台增/删/改组、启停开关 | 热加载正常（database 模式回归） | P0 回归 |
| 10 | 断网 30s 恢复 | 自动重连，消息恢复 | P1 |
| 11 | 同凭据起第二个实例顶替 | 旧实例记 error 日志、不再重连（确认风险 4 行为） | P1 |
| 12 | 接近 100MB 视频压测耗时 | 记录下载+上传总耗时，对照 5 分钟 URL 过期/300s 超时（风险 3 数据） | P2 |
| 13 | `docker compose up -d --build` 后重复 #1/#7 | 容器内 Python 3.12 + 新依赖正常 | P0 |

实测校正回路：#1 若发现 body 字段不是 `video.{url,aeskey}`，按日志中的字段名
修正 `_on_video` 并补一条对应单测，再跑 #1~#4。

### T4 验收标准

1. `pytest` 全绿：既有全部用例 + 新增约 13 个，无 skip。
2. T3 中 P0 全过；P1 失败项须有结论（修复或记入 README 已知限制）。
3. `uv lock --check` 通过，Docker 构建成功。
4. 日志抽查：无任何密钥/URL/aeskey 值泄露（只有字段名）。

## 6. 明确不做（除非另行要求）

- 以"文件"形式发来的视频按扩展名识别为 video（仍走 document 15MB 路径）——后续增强。
- 视频回传企微（`upload_media` / `reply_video`，≤~50MB）——回复仍是纯文本。
- `disconnected_event` 后自动重连/触发 reconcile。
- 本地假 WS 服务器集成测试（SDK 支持 `ws_url` 自定义可模拟，搭建成本高，真机 #1 已覆盖）。
- 100MB 级大文件自动化单测（边界值断言逻辑即可，真机 #2/#12 覆盖真实体积）。

## 7. 实施顺序

Commit 1 → T1 全绿 → Commit 2 → T2 全绿 → 真机 T3 清单 → 按实测校正 → 收尾验收（T4）。
