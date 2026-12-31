# 仓库协作规范

流程、授权、验证和 Git 遵循全局协作规范。修改前依次阅读本文件、[项目地图](PROJECT_MAP.md) 和 [README](README.md)，同步更新本次改动涉及的文档。

## 修改原则

- 这是个人 Go 服务基础类库，优先保持 API 简洁、生命周期明确和向后兼容。
- 代码注释、维护文档和面向使用者的说明统一使用简体中文。
- 日志和错误不得包含证书私钥、认证信息、JWT 原文或完整 metadata；Payload Logging 必须按字段选项脱敏。

## 设计约束

- 对外业务能力以 gRPC 服务为准，HTTP API 由 Protobuf 中的 `google.api.http` 注解生成。
- grpc-gateway 必须通过 gRPC ClientConn 调用同一进程的真实 gRPC Server，不使用绕过 interceptor 的直接实现注册方式。
- HTTP 和 gRPC 通过 gmux 共用同一个真实 Listener；HTTP 使用 `runtime.ServeMux`，gRPC 使用 gmux 返回的虚拟 Listener。
- 只有上传、下载或 Webhook 等无法合理映射为 RPC 的接口才使用 `Server.HandlePath` 注册。
- 不暴露底层 `runtime.ServeMux`、`http.Server` 或 `grpc.Server`，服务和 Gateway 注册通过 Options 注入。
- Server 默认 interceptor 顺序为 Request Context、Logging、Payload Logging、JWT Auth、Permission、Protovalidate、Audit、自定义 interceptor、Error Converter、Recovery；Permission 和 Audit 仅在注入对应函数时启用。
- Client 默认使用明文连接，并通过 Option 启用 TLS；默认 interceptor 负责请求上下文透传、Logging 和 Payload Logging。
- `standard.NewContext` 和 `standard.FromContext` 统一管理 Request ID、JWT Claims、调用深度及安全的请求信息；认证原文仅供内部透传。
- JWT 鉴权仅在注入 `jwtx.Parser` 后启用（`WithJWTSecret` 为 HS256 快捷方式）；Health Service 固定跳过鉴权和 Payload Logging，Reflection 默认关闭。
- Listener 非空时优先于 Address。Server 只能启动一次，`Stop` 必须支持重复调用并使用配置的超时完成优雅停止。
- Server 通过 `core/lifex` 注册启动和停止函数，由 `lifex.Init`、`lifex.Wait` 和 `lifex.Shutdown` 统一管理进程生命周期。
- 错误创建、包装和判断统一使用 `core/errx`；错误文本和日志消息使用小写字母开头。
- TLS 证书和私钥通过文件路径或 PEM Option 注入；不得输出私钥内容到代码和日志。

## 验证边界

- 仅对改动文件运行 `gofmt`。确认可离线执行后，用 `golangci-lint run --timeout 5m` 检查，按需用 `go build -mod=readonly ./...` 纯编译。
- `make lint` 和 `make test` 都先执行 `go mod tidy`。仅在获准整理依赖时使用，运行测试还须明确授权。
- `make build` 生成 `bin/server`，`make run` 还会启动示例服务。生成制品、运行服务及访问外部资源须分别获准。
