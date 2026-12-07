# API 参考

对外 API 统一经根包门面（`@webdav`）访问；类型与方法随 `create_webdav_client`
返回的 `WebdavClient` 使用。全部网络方法是 `async ... raise WebdavError`，
且都接受可选参数：

- `signal? : @webdav.AbortSignal`：取消信号（`@webdav.AbortController` 从门面再导出，
  来自 moonhttp）；取消映射为 `WebdavError::Cancelled(reason?)`。
- `conditions? : @webdav.Conditions`：条件请求（`If-Match` / `If-None-Match`）、
  锁令牌（`lock_token` → `If: (<令牌>)`）与自定义 `If` 列表（`if_lists`，见「锁」一节）。

## 创建客户端

```moonbit
let client = @webdav.create_webdav_client({
  base_url: "http://127.0.0.1:8080/dav/", // 末尾斜杠可有可无
  username: Some("user"),                  // Basic Auth，均 None 时不携带
  password: Some("pass"),
  timeout_ms: None,                        // None → DEFAULT_TIMEOUT_MS（30 秒）
})
```

另有两个入口：

- `create_webdav_client_with_transport(config, transport)`：注入自定义 / Mock 传输层；
- `DEFAULT_TIMEOUT_MS`、`DEFAULT_PROP_NS`：两个公开常量。

## 类型

### WebdavConfig

字段见上例，全部可直接构造，`derive(Default)`。两个可调项：

| 字段 | 默认 | 说明 |
|------|------|------|
| `timeout_ms` | `None` → `DEFAULT_TIMEOUT_MS`（30 秒） | 单次请求超时 |
| `retry_on_423` | `None` / `false` = 关闭 | 收到 423 且本地注册表里有覆盖该路径的锁令牌时，自动补 `If` 重试**一次**（见「锁」一节）；关闭时与 0.1.0 行为一致，423 直接抛给调用方 |

### FileInfo（PROPFIND 结果）

| 字段 | 类型 | 说明 |
|------|------|------|
| `href` | String | 服务端原始 href（URL 编码） |
| `name` | String | href 归一（剥 scheme/authority、去 query、percent 解码）后的显示名 |
| `is_dir` | Bool | 是否目录（collection） |
| `content_length` | Int? | 字节大小；目录 / 未知为 None |
| `content_type` | String? | MIME 类型 |
| `last_modified` | String? | RFC 1123 原样 |
| `created` | String? | RFC 3339 原样 |
| `etag` | String? | 含引号原样 |

### PutResult（`put_file` / `put_file_stream` / `put_file_from_path` 的返回值）

| 字段 | 类型 | 说明 |
|------|------|------|
| `status` | Int | 200 覆盖写 / 201 新建 / 204 |
| `created` | Bool | 是否新建（`status == 201`） |
| `etag` | String? | 响应 `ETag`（含引号原样） |
| `last_modified` | String? | 响应 `Last-Modified` |
| `location` | String? | 响应 `Location` |

### GetResult（`get_file` 的返回值，破坏性变更）

`content : Bytes`、`status : Int`（200 全量 / 206 区间）、`content_type?`、
`content_length? : Int?`、`etag?`、`last_modified?`、
`content_range? : ContentRange?`（206 且 `Content-Range` 可解析时有值；
注意 206 的 `content_length` 是**区间**长度，资源总长从 `content_range.total` 取）。

### ByteRange / ContentRange（Range 区间下载，0.3.0）

| 类型 | 说明 |
|------|------|
| `ByteRange` | 请求侧字节区间（字节从 0 计，`end` 含端），只能经工厂构造：`ByteRange::from(start?, end?)`（缺省 `start=0`；`end` 省略表示到末尾 `bytes=N-`）、`ByteRange::suffix(length)`（取末尾 N 字节 `bytes=-N`）；`header_value()` 渲染 `Range` 头的值 |
| `ContentRange` | 206 响应 `Content-Range`（`bytes first-last/total`）解析结果：`first` / `last`（含端）与 `total : Int?`（服务器未知 `*` 时 `None`）；`parse_content_range(text)` 形态不符返回 `None`，`parse_unsatisfied_range_total(text)` 解析 416 的 `bytes */total` |

### Progress（进度快照）

`{ loaded : Int, total : Int? }`；`percent() -> Double?` 返回 `0.0 ~ 1.0`
（总长未知 / 为零时 `None`）。

### ActiveLock / LockResult（锁）

| 字段 | 类型 | 说明 |
|------|------|------|
| `lock.token` | String | 已归一化的锁令牌（无尖括号；如 `opaquelocktoken:…` 或服务端的裸数字） |
| `lock.scope` | `LockScope` | `Exclusive` / `Shared`（**0.2.0 起为枚举**，0.1.x 是 `String`）；服务端回什么用什么，响应缺 `lockscope` 时回填请求的作用域 |
| `lock.depth` | String? | 服务端原文（`"0"` / `"infinity"`） |
| `lock.owner` | String? | `<D:owner>` 内文本；缺失或纯空白为 `None` |
| `lock.timeout` | String? | 服务端原文（`Second-600` / `Infinite`），**不做数值化** |
| `lock.lockroot` | String? | 锁根 href |
| `result.status` | Int | LOCK 的状态码（200 或 201） |
| `result.created` | Bool | 是否新建了 lock-null 资源（`status == 201`） |

### 协议小类型

| 类型 | 说明 |
|------|------|
| `Depth` | `Zero` / `One` / `Infinity`；`to_header()` 得 `"0"` / `"1"` / `"infinity"` |
| `Conditions` | `Conditions::new(if_match?, if_none_match?, lock_token?, if_lists?)`；省略即不发对应头，取值可含引号或 `*`；`lock_token` 归一后为空则不发 `If`；`with_lock_token(token)` 返回换了锁令牌的副本（423 重试用） |
| `LockScope` | `Exclusive` / `Shared`；`to_dav()` 得 `"exclusive"` / `"shared"`，`from_dav(name)` trim + 大小写不敏感，未知 → `Exclusive` |
| `IfList` / `IfCondition` | `IfList::new(conditions, resource_tag?)`、`IfCondition::token(value, negated?)`、`IfCondition::etag(value, negated?)`；`IfConditionKind` 区分 `StateToken` 与 `EntityTag` |
| `ServerCapabilities` | OPTIONS 结果：`dav_class : Array[Int]`（无名头按 RFC 4918 §10.1 视为 `[1]`）、`allow : Array[String]`（ASCII 大写）、`server : String?`；`supports(http_method)` 大小写不敏感、`has_lock()` = DAV 含 2 或 Allow 含 LOCK |
| `PropResult` | `{ name, value, status }`：`status` 是该属性所在 propstat 的状态码，404 表示服务端没这个属性（与「值为空串」区分） |
| `ResourceFailure` | `{ href, status, message }`：207 里非 2xx 的那个资源 |

### WebdavError（统一错误，suberror）

```moonbit
match error.detail() {
  Http(http_error) => ...            // 网络 / HTTP 协议层（moonhttp）
  Xml(xml_error)   => ...            // 207 响应解析失败
  Api(status~, operation~, message~) => ... // 非期望状态码
  Partial(operation~, failures~)     => ... // 207 部分失败（failures : Array[ResourceFailure]）
  Cancelled(reason)                  => ... // 请求被取消（reason : String?）
  Io(message~)                       => ... // 本地文件系统错误（路径形态的传输）
}
```

- `Api` 的 `message` 是中文状态码注解，并附服务端响应体前 200 字符；
- `Io` 只由路径形态的传输产生（`put_file_from_path` / `download_to_path` /
  `download_to_path_resume`：打开 / 读长度 / 创建 / 写入本地文件失败，
  `resume` 另有本地残留 >2GB 的场景），`message` 是中文描述 + 原始系统错误——
  本地问题不会被伪装成服务端问题；
- `error.to_string()` 得中文人读描述；实现了 `Show`，可直接 `println("\{error}")`；
- 便捷构造：`WebdavError::http / xml / api / partial / cancelled / io`（供扩展实现复用）。

## 方法一览（全部 `async raise WebdavError`）

除表中列出的专属参数外，所有方法都可选传 `signal?` / `conditions?`。

| 方法 | 签名要点 | 说明 |
|------|---------|------|
| `put_file` | `path~, data~ : Bytes, content_type?` → `PutResult` | PUT **全量字节**（内容须已在内存），流式发送 |
| `put_file_stream` | `path~, reader~ : &@io.Reader, content_length? : Int, content_type?` → `PutResult` | PUT **读取流**（边读边发）；给长度定长，不给走 chunked |
| `put_file_from_path` | `path~, local_path~ : String, content_type?` → `PutResult` | PUT **本地文件**（内部打开 / 取长度 / 边读边发 / 关闭，不读进内存） |
| `get_file` | `path~, range? : ByteRange` → `GetResult` | GET 下载到内存；带 `range?` 发 `Range` 头，服务端接受时 206 只回区间（`content_range` 携带解析结果），忽略则 200 全量 |
| `download_file` | `path~, on_chunk~ : (Bytes) -> Unit, chunk_size?, range?` | 流式分块下载（默认 64 KiB；同步回调，适合内存消费）；带 `range?` 时只消费区间，进度按本次响应计 |
| `download_to_path` | `path~, local_path~ : String, chunk_size?, range?` | 流式下载**写本地文件**（拿到 200/206 才建文件；async 写盘在内部完成） |
| `download_to_path_resume` | `path~, local_path~ : String, etag?, chunk_size?` | **断点续传**：本地已有 N 字节则发 `Range: bytes=N-` 只拉剩余部分（206 追加 / 200 回退重写 / 416 且已下完视为成功）；`etag?` 发 `If-Range` 防服务端文件已变；进度为绝对值 |
| `mkdir` | `path~` | MKCOL 单级建目录（父不存在 → `Api(409)`） |
| `mkdir_all` | `path~` | MKCOL **逐级**建目录（`mkdir -p` 语义；405 已存在跳过，409 复核存在性） |
| `delete` | `path~` | DELETE（207 部分失败 → `Partial`） |
| `exists` | `path~` → Bool | HEAD；405/501 自动回退 PROPFIND `Depth:0` |
| `list` | `path~, depth? : Depth` → `Array[FileInfo]` | 默认 `Depth::One`，不含自身 |
| `list_recursive` | `path~` → `Array[FileInfo]` | `Depth:infinity` 整树 |
| `stat` | `path~` → `FileInfo` | `Depth:0`；顶层 404 或 207 内资源级非 2xx 均抛对应 `Api(status)` |
| `options` | `path?` → `ServerCapabilities` | 能力探测（`DAV` / `Allow` / `Server`） |
| `move_path` | `src~, dst~, overwrite?（默认 true）, depth? : Depth` | MOVE（207 部分失败 → `Partial`） |
| `copy_path` | 同 `move_path` | COPY（同上） |
| `set_properties` | `path~, props~ : Array[(String, String)], ns_uri?` | PROPPATCH set；207 的 response / propstat 级非 2xx → `Partial`，响应体损坏 → `Xml` |
| `get_properties` | `path~, names~, ns_uri?` → `Map[String, String]` | 按名 PROPFIND，只收 2xx 属性 |
| `get_properties_with_status` | 同上 → `Array[PropResult]` | 保留 404 属性的状态 |
| `lock` | `path~, owner?, timeout?, depth? : Depth, scope? : LockScope` → `LockResult` | LOCK 写锁（`scope` 省略 = 独占）；`timeout` 是 `Timeout` 头原文，`Depth::One` 本地 `Api(400)`，201 → `created` |
| `refresh_lock` | `path~, token~, timeout?` → `LockResult` | 无请求体的 LOCK + `If`，只刷新超时（不换令牌） |
| `unlock` | `path~, token~` | UNLOCK，发 `Lock-Token: <令牌>` |
| `get_locks` | `path~` → `Array[ActiveLock]` | PROPFIND `Depth:0` 读 `lockdiscovery` |
| `cleanup_lock_null` | `path~, token~` → Bool | 收尾 lock-null：先 UNLOCK，再确认资源为空（`Content-Length: 0`）才带 `If-Match` DELETE；返回是否真的删掉了 |

## 语义细节

### 路径

- `path` 相对 `base_url`，建议以 `/` 开头（会自动补）；
- 中文、空格等自动 percent 编码（空格 → `%20`），无需调用方预处理；
- `move_path` / `copy_path` 的 `dst` 是路径（非完整 URL），客户端负责拼绝对 Destination；
- 服务端 href 与用户 path 不同纲：统一经 `@types.href_to_path` 归一
  （剥 scheme/authority、丢 `?query` / `#fragment`、percent 解码、去尾斜杠）后比较，
  因此绝对 URL 形式的 href 也能正确排除自身、算出显示名。

### 递归建目录（`mkdir_all`）

`mkdir_all` 把 `path` 按 `/` 切成自顶向下的各级路径，逐级发 MKCOL（父级先建）：

- 某级已存在 → 服务端按 RFC 4918 §9.3.1 回 **405**（Method Not Allowed）→ 跳过、
  继续下一级；末级已存在同样算成功，因此对已存在的目录重复调用是**幂等**的；
- 某级回 **409**（父目录不存在 / 父级不是集合）→ 先用 PROPFIND `Depth:0` 复核该级
  是否真的存在：存在（并发创建）则跳过，不存在则抛出原 409。没有这步复核，
  父级是文件时会出现「逐级跳过、最后假装成功」的假成功；
- `path` 为 `/` 或空串（基地址自身，视作已存在）→ **不发任何请求**，直接返回；
- 重复斜杠与结尾斜杠被折叠 / 忽略；不以 `/` 开头时按同 `mkdir` 的规则补上；
- `conditions?` 逐级生效（等价于逐级调用 `mkdir`）：带 `If-None-Match: *` 时已存在的
  层级会回 412 而不是 405，需要幂等时不要传该条件；
- 中途失败（如某级 403）原样抛出，**已建好的层级不回滚**（WebDAV 无事务语义）。

实现与请求顺序见 `src/client/mkdir_all.mbt`（单级 `mkdir` 仍在 `src/client/dir_ops.mbt`）。

### 进度回调节奏

- 上传（`put_file` / `put_file_stream` / `put_file_from_path`）：moonhttp 传输层按
  64 KiB 分块写、逐块回调（真实网络进度）；声明了长度时 `total` 已知，chunked 时为 `None`；
- `get_file`：moonhttp 读响应体时分块回调；
- `download_file` / `download_to_path`：每收到一个 chunk 回调一次
  （`total` 来自 Content-Length，无长度时 `None`；带 `range?` 时按本次响应计，
  206 的 `total` 即区间长度）；
- `download_to_path_resume`：进度是**绝对值**——`loaded` 从本地已有字节数起累计，
  `total` 为资源总长（`Content-Range` / `Content-Length` 均未给出时 `None`）；
- Mock 传输层不写连接，上传进度不触发（黑盒测试断言了这一点）。

### 三种上传形态（moonhttp 0.5 流式请求体）

三条入口只差「数据从哪来」，共用同一条 PUT 管线（`src/client/file_ops.mbt` 的私有
`send_put`）：`Config::with_data_from_stream(reader, content_length?)` 决定分帧，
`Content-Length` 由 moonhttp 分帧层管理，调用方无需（也不应）自行设置。

| 入口 | 数据源 | `content_length` | 内存行为 |
|------|--------|------------------|----------|
| `put_file` | 内存 `Bytes` | `data.length()` | 内容须已在内存；发送不额外整份拷贝（`BytesReader` 按块供给） |
| `put_file_stream` | 任意 `&@io.Reader` | 调用方传 `content_length?`；不传即 chunked | 与文件 / 数据源大小无关 |
| `put_file_from_path` | 本地文件路径 | 内部取 `File::size()` 快照 | **不读进内存**，传输层按 64 KiB 从文件拉取 |

`BytesReader` 是包内实现 `@io.Reader` 的拉取式适配器（`_direct_read` 把视图切片搬给
泵循环，不引入协程与管道），只服务 `put_file`；流式与路径形态把调用方的 reader 原样
转交传输层。

`put_file_stream` 的流是**一次性资源**：不要用同一条流发两次请求；遇到 307/308 这类
要求原样重放请求体的重定向时，moonhttp 直接报错而不是静默发空体；HTTP/1.0 目标必须
传 `content_length`（1.0 不认 chunked 请求体）。

### 本地文件形态（put_file_from_path / download_to_path / resume）

两者都用 `moonbitlang/async/fs`（native 专属，与模块 `preferred_target = "native"` 一致）：

```moonbit
// 上传：打开 → 用文件长度声明 Content-Length → 边读边发 → 关闭
let put = client.put_file_from_path(
  path="/demo/big.bin",
  local_path="/Users/me/big.bin",
  content_type="application/octet-stream",
  on_progress=fn(p) { println("\{p.loaded}/\{p.total}") },
)
// 下载：先发请求拿 200，再建本地文件，边收边写
client.download_to_path(path="/demo/big.bin", local_path="/Users/me/big.copy")
// 断点续传：失败残留的本地文件从断点继续，带 ETag 发 If-Range 防服务端文件已变
client.download_to_path_resume(path="/demo/big.bin",
  local_path="/Users/me/big.copy", etag=put.etag.unwrap_or(""))
```

语义与边界：

| 主题 | 口径 |
|------|------|
| 顺序 | `download_to_path` **先请求后建文件**：404 等失败不会清空本地已存在的同名文件 |
| 覆盖 | 本地文件已存在则截断覆盖（`CreateOrTruncate`）；`resume` 的 206 分支是**追加**（`append=true`），200 回退才截断 |
| 失败残留 | 取消或中途失败时本地可能留下部分内容，**不自动删除**（正是 `resume` 的续传起点） |
| 完整性 | `resume` 写完后校验本地大小与服务端总长一致（总长已知时），不一致抛 `Api`——**成功返回 = 文件完整** |
| 句柄 | 各路径都在成功与失败时关闭文件；`put_file_from_path` 打不开文件或路径是目录时抛 `Io` 且**不发任何请求** |
| 本地 IO 错误 | 统一为 `WebdavError::Io(message)`，不冒充 HTTP 错误；`resume` 对 >2GB 的本地残留文件抛 `Io`（`Int32` 口径） |
| 目录 | 目标父目录不存在即失败（`Io`），不自动递归建目录 |
| 长度快照 | 传输过程中源文件被改写会触发「写出字节数与声明不符」→ `Http` 错误 |
| 超时 | `WebdavConfig::timeout_ms` 覆盖「建连 → 写头 → 写完整个请求体 → 响应头」；大文件需调大或设 `None` |

### Range 区间下载与断点续传

```moonbit
// 只要前 8 字节（bytes=0-7），服务端支持时回 206
let head = client.get_file(path="/d.txt",
  range=@webdav.ByteRange::from(end=7))
// 从 100 字节处取到末尾（bytes=100-）；末尾 512 字节用 ByteRange::suffix(512)
let tail = client.get_file(path="/d.txt", range=@webdav.ByteRange::from(start=100))
// 服务端忽略 Range 时上两个调用照常成功，以 status / content_range 区分
```

- 区间端点受 `Int32` 约束（>2GB 资源不支持）；不发多区间请求，不解析
  multipart/byteranges；
- 断点续传入口是 `download_to_path_resume`（算法与状态分支见
  [06-range-resume.md](06-range-resume.md)）：**成功返回 = 文件完整**；
  `etag?` 强烈建议传（上次响应的 ETag），省略则裸续传，服务端文件被整体替换时
  可能拼出损坏内容；
- `download_to_path_resume` 不接 `conditions?`：`If-Range` 本身就是该请求的条件。

### 条件请求与乐观并发

上传 / 下载 / 删除 / 移动 / 复制 / 属性操作都可用 `Conditions` 防竞态：

```moonbit
let put = client.put_file(path="/d.txt", data=bytes,
  conditions=@webdav.Conditions::new(if_none_match="*")) // 仅当不存在时创建
let got = client.get_file(path="/d.txt",
  conditions=@webdav.Conditions::new(if_match=put.etag.unwrap()))
```

`put_file` / `get_file` 把 ETag 带在结果里，正好喂给下一次的 `if_match`。
需要更完整的 `If`（多令牌析取、`Not`、`[etag]`、带标签列表）时用 `if_lists`，
渲染规则与本地校验见下一节的「`If` 列表」。

### 锁（LOCK / UNLOCK / 锁发现）

```moonbit
let locked = client.lock(path="/d.txt", owner="me@example.com", timeout="Second-300")
let token = locked.lock.token                        // 已归一化，可直接复用
let put = client.put_file(path="/d.txt", data=bytes,
  conditions=@webdav.Conditions::new(lock_token=token)) // 自动补 If: (<令牌>)
let again = client.refresh_lock(path="/d.txt", token=token, timeout="Second-600")
client.unlock(path="/d.txt", token=token)
```

- **令牌归一化**：传入与解析出的令牌都会 trim 并剥掉一层 `<>`，因此 `token="tok"` 与
  `token="<tok>"` 等价；归一后为空视为未设置（写操作不发 `If`），而 `refresh_lock` /
  `unlock` 的空令牌直接本地抛 `Api(400)`，不发请求。
- **令牌来源**：`lock` 优先取响应头 `Lock-Token`，其次响应体首个 `activelock`；都没有
  → `Api(operation="LOCK", message="响应缺少锁令牌…")`（响应体 XML 非法但有该头仍算成功）。
- **作用域**：`lock(scope?)` 省略即独占锁；`ActiveLock.scope` 是 `LockScope` 枚举
  （0.2.0 破坏性变更）。服务端响应体里的 `<D:lockscope>` 优先，缺 `lockscope` 时
  回填请求的作用域；互斥规则（独占 ↔ 任何、共享 ↔ 共享可共存）由服务端判定。
- **写操作**：带 `lock_token` 的 PUT/DELETE/MOVE/COPY/PROPPATCH/MKCOL 自动补 `If`
  （与 `If-Match` / `If-None-Match` 可同时存在）；被锁资源上不带令牌 → 423 → `Api`。
  默认不自动重试、不自动加锁，唯一例外是显式开启的 `retry_on_423`（收到 423 且注册表
  有覆盖该路径的令牌时补 `If` 重试一次；`put_file_stream` / `put_file_from_path` 不可
  重放，不参与）。UNLOCK 令牌不匹配 → 409、刷新锁缺匹配的 `If` → 412，均映射为 `Api`。
- **锁发现**：`get_locks` 走 `Depth:0` 的 PROPFIND 读 `lockdiscovery`；服务端未实现时
  返回空数组（hacdias/webdav 只回空元素，Python 兜底服务器能读回）。
- **支持面与深水区**：支持共享锁 / 带标签 `If` / `Not` / `[etag]` / 多令牌列表 /
  lock-null 清理 / 423 重试；不做 `Depth: 1` 的 LOCK（RFC 4918 §9.10.3，本地 `Api(400)`）、
  不做 5xx / 断线退避、不跨进程共享注册表。`If` 头完整语法、`cleanup_lock_null` 判定
  细节与重试注册表规则见 [docs/05-lock-extensions.md](05-lock-extensions.md)。

### 取消

```moonbit
let controller = @webdav.AbortController::new()
let task = client.download_file(path="/big.bin", on_chunk=fn(_) { ... }, signal=controller.signal())
controller.abort(reason="用户中断")
```

取消后抛 `WebdavError::Cancelled(reason?)`；`reason` 透传 `AbortSignal::reason()`。
路径形态（`put_file_from_path` / `download_to_path`）同样接受 `signal?`；
取消落在流式泵的块与块之间或挂起的读写上都会立刻断开，
`download_to_path` 被取消时本地留下部分内容（见上表）。

### 属性（死属性）命名空间

自定义属性需要一个 XML 命名空间，默认 `DEFAULT_PROP_NS`
（`urn:q2316367743:webdav:prop`），可用 `ns_uri` 覆盖。属性名必须是合法 XML 名
（非法时 `Api(400)`）。

服务端未存储的属性：`get_properties` 直接过滤掉；需要知道「为什么没有」时用
`get_properties_with_status`（该属性的 `status == 404`）。

### 部分失败（207）

DELETE / MOVE / COPY 在服务端返回 207 且部分条目失败（非 2xx）时抛
`WebdavError::Partial(operation, failures)`；全部成功则正常返回。
`failures` 里每项含服务端 href、状态码与中文注解。

PROPPATCH 同样校验 207：`response` 级与 `propstat` 级的非 2xx 都是失败
（典型为只读属性的 403、依赖失败的 424），汇总为 `Partial`，
`message` 带出属性名；响应体不是合法 XML 时抛 `Xml`。

`stat` 遇到 207 内 `response` 级非 2xx（如服务端对不存在的资源返回
207 + 404）时，按该状态码抛 `Api(status, "PROPFIND", …)`，不会返回一个
属性为空的 `FileInfo`。

### HEAD 回退

`exists` 先用 HEAD；服务端返回 405（方法不允许）或 501（未实现）时，
自动改用 PROPFIND `Depth:0` 判断存在性（404 → false）。
304 → true（配合 `if_none_match` 使用）。

### 错误状态码语义（message 中文注解）

常见映射：401 未认证（查凭据）、403 无权限、404 不存在、405 目标已存在
（MKCOL，`mkdir` 抛错、`mkdir_all` 视为已存在并跳过）、409 父目录不存在
（MKCOL，`mkdir_all` 复核后决定跳过还是抛出）、412 目标存在且不允许覆盖
（MOVE/COPY overwrite=false）、423 资源被锁定、507 存储空间不足。
