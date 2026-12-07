# q2316367743/webdav

[![CI](https://github.com/q2316367743/webdav/actions/workflows/ci.yml/badge.svg)](https://github.com/q2316367743/webdav/actions/workflows/ci.yml)

MoonBit WebDAV 客户端：文件上传 / 下载（全量字节、读取流、本地文件路径，流式 + 进度 +
Range 断点续传）、目录、移动 / 复制、锁、PROPFIND / PROPPATCH。基于
[moonhttp](https://mooncakes.io/docs/#/q2316367743/moonhttp/)
与 [Milky2018/xml](https://mooncakes.io/docs/#/Milky2018/xml/) 构建，仅 native 后端。

## 安装

```bash
moon add q2316367743/webdav
```

## 快速上手

```moonbit
async fn main {
  let client = @webdav.create_webdav_client({
    base_url: "http://127.0.0.1:8080/dav/",
    username: Some("user"),
    password: Some("pass"),
    timeout_ms: None,
    retry_on_423: None,
  })
  // 递归建目录（mkdir -p 语义：逐级 MKCOL，父级 / 本级已存在都跳过）
  client.mkdir_all(path="/demo/相册/2024")
  // 上传 · 全量字节（进度按 64 KiB 分块节奏回调；返回值带 ETag 等元数据）
  let put = client.put_file(
    path="/demo/hello.txt",
    data=@utf8.encode("你好，WebDAV！"),
    content_type="text/plain; charset=utf-8",
    conditions=@webdav.Conditions::new(if_none_match="*"), // 仅当不存在时创建
    on_progress=fn(p) { println("上传 (\{p.loaded}/\{p.total})") },
  )
  println("已创建：\{put.created}，ETag：\{put.etag}")
  // 上传 · 本地文件（内部边读边发，内容不整份读进内存）
  ignore(
    client.put_file_from_path(
      path="/demo/big.bin",
      local_path="/Users/me/big.bin",
      content_type="application/octet-stream",
      on_progress=fn(p) { println("上传 big.bin \{p.loaded}/\{p.total}") },
    ),
  )
  // 上传 · 任意读取流（@fs.File / @io.pipe() 读端 / MemoryReader 都能接；
  // 传 content_length 走定长，不传走 chunked）
  // client.put_file_stream(path="/demo/stream.bin", reader=some_reader)
  // 列目录
  let items = client.list(path="/demo")
  for item in items {
    println("\{if item.is_dir { "[目录]" } else { "[文件]" }} \{item.name}")
  }
  // 流式下载 · 分块回调（内存消费）
  client.download_file(
    path="/demo/hello.txt",
    // 逐块处理，如拼 Buffer / 算哈希
    on_chunk=fn(chunk) { ignore(chunk) },
    on_progress=fn(p) { println("下载 \{p.loaded} 字节") },
  )
  // 流式下载 · 直接写本地文件（写盘是 async，客户端内部完成）
  client.download_to_path(path="/demo/big.bin", local_path="/Users/me/big.copy")
  // 断点续传：中断残留的本地文件从断点继续（只拉剩余部分）；
  // 带 ETag 发 If-Range，服务端文件已变时自动回退全文重写
  client.download_to_path_resume(
    path="/demo/big.bin",
    local_path="/Users/me/big.copy",
    etag=put.etag.unwrap_or(""),
  )
  // 区间下载：只取前 8 字节（服务端支持时回 206）
  ignore(
    client.get_file(
      path="/demo/hello.txt",
      range=@webdav.ByteRange::from(end=7),
    ),
  )
}
```

## 功能一览

| 类别 | 方法 |
|------|------|
| 上传 | `put_file`（全量 `Bytes`）、`put_file_stream`（`&@io.Reader`，可选长度）、`put_file_from_path`（本地文件路径）；三者都流式发送、都回 `PutResult` |
| 下载 | `get_file`（全量到内存，回 `GetResult`）、`download_file`（同步分块回调）、`download_to_path`（流式写本地文件）；三者都支持 `range? : ByteRange` 区间下载（服务端接受时 206，`GetResult.content_range` 携带区间与总长） |
| 断点续传 | `download_to_path_resume`：以本地残留为起点发 `Range: bytes=N-`，206 追加 / 200 回退重写 / 416 且已下完视为成功；`etag?` 发 `If-Range` 防服务端文件已变，进度为绝对值，成功返回 = 文件完整 |
| 目录 | `mkdir`（单级）、`mkdir_all`（逐级 `mkdir -p`，已存在跳过）、`list`（可指定 `Depth`）、`list_recursive`（整树）、`stat`（属性）、`exists`（HEAD，不支持时自动回退 PROPFIND） |
| 移动 / 复制 | `move_path`、`copy_path`（覆盖语义 + `Depth`） |
| 自定义属性 | `set_properties`（PROPPATCH，207 的 response / propstat 非 2xx → `Partial`）、`get_properties` / `get_properties_with_status`（按名 PROPFIND，保留 404 状态） |
| 能力探测 | `options`（`DAV` / `Allow` / `Server` → `ServerCapabilities`） |
| 锁 | `lock`（独占 / 共享写锁）、`refresh_lock`（续期）、`unlock`、`get_locks`（`lockdiscovery` 锁发现）、`cleanup_lock_null`（lock-null 空资源收尾）；令牌传给 `Conditions::new(lock_token=…)` 后写操作自动带 `If: (<令牌>)`，`if_lists` 支持多令牌 / `Not` / `[etag]` / 带标签列表 |
| 协议控制 | 所有方法的 `conditions?`（`If-Match` / `If-None-Match` / `lock_token` / `if_lists`）与 `signal?`（`AbortController` 取消）；`WebdavConfig::retry_on_423` 可选开启「423 自动补令牌重试一次」 |

统一错误为 `WebdavError`（`detail()` 区分网络 / XML 解析 / 非期望状态码 /
207 部分失败 / 已取消 / 本地文件六类，`to_string()` 为中文人读描述）；
所有方法为 `async ... raise WebdavError`。

## 已知限制

- `mkdir` 单级创建（父目录不存在得 409）；递归用 `mkdir_all`：逐级 MKCOL，
  405（已存在）跳过，409 先 PROPFIND `Depth:0` 复核再决定跳过或抛出，
  中途失败不回滚已建层级。
- 锁做独占与共享写锁、完整 `If`（多令牌 / `Not` / `[etag]` / 带标签列表）、
  lock-null 清理与可选的 423 自动补令牌重试；`Depth: 1` 的 LOCK 按 RFC 4918
  §9.10.3 本地拦 400，不做 5xx / 断线退避重试，锁注册表只是进程内缓存（不跨进程）；
  锁发现依赖服务端实现 `lockdiscovery`（hacdias/webdav 只回空元素）。
- 路径形态的传输只覆盖单文件；目录镜像 / 同步、push 型（Writer）上传仍是路线图。
- Range / 断点续传只做单区间（无多区间 / multipart），区间端点与进度受 `Int32`
  上限约束（>2GB 资源不支持）；`If-Range` 仅支持 ETag；不带 `etag` 的裸续传在
  服务端文件被整体替换时可能拼出损坏内容。详见
  [docs/06-range-resume.md](docs/06-range-resume.md) 的已知限制。
- 更多缺口与 P1 / P2 路线图见 [docs/03-gap-analysis.md](docs/03-gap-analysis.md)。

## 文档

- [docs/01-architecture.md](docs/01-architecture.md) —— 架构与协议映射
- [docs/02-api.md](docs/02-api.md) —— API 参考
- [docs/03-gap-analysis.md](docs/03-gap-analysis.md) —— 缺口分析与路线图
- [docs/04-ci-cd.md](docs/04-ci-cd.md) —— CI / CD：测试与发布工作流
- [docs/05-lock-extensions.md](docs/05-lock-extensions.md) —— 锁能力扩展：共享锁、`If` 头、lock-null 清理与 423 重试
- [docs/06-range-resume.md](docs/06-range-resume.md) —— Range 区间下载与断点续传
- [docs/07-reuse-boundary.md](docs/07-reuse-boundary.md) —— 与同生态 WebDAV 实现的复用边界及 native 新增职责
- [docs/08-rfc4918-scope.md](docs/08-rfc4918-scope.md) —— RFC 4918 兼容范围与可复现案例

## 开发

```bash
bash src/main/run_tests.sh  # 一键测试：起 WebDAV 服务端 → moon test → 真实全流程 → 关闭并汇总
moon test                   # 仅单元 / 黑盒测试（Mock 传输层，不触网）
moon run src/main           # 单独跑真实全流程演示（环境变量见 src/main/moon.pkg 头注释）
moon info && moon fmt
```

CI（`.github/workflows/ci.yml`）在 push / PR 时跑检查 → 构建 → 单元测试 → 门禁，
并另起 job 用 `run_tests.sh` 跑真实服务端全流程；发布走
`.github/workflows/publish.yml`：改 `moon.mod` 的 `version` → 等 CI 绿 →
建 `vX.Y.Z` 的 Release → 自动发布到 mooncakes.io。
配置与注意事项见 [docs/04-ci-cd.md](docs/04-ci-cd.md)。
