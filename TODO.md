# TODO

## P0

- [x] build.yml、test.yml 的默认源码 ref 由 master 改为 dev：push 到本仓库 master 会按 app_ref=master 构建并推 `:latest`，而 Ant-Browser 的 master 是不含 MCP/Cloak 的旧版。改好前，推 master 的提交都要带 `[skip ci]`。出处：.github/workflows/build.yml:3-8,20,39，.github/workflows/test.yml:19,31（6bb8779 完成）

## P1

- [ ] 进程监督与健康检查：
  - start.sh 的 PID 1 循环改成 `sleep & wait $!`，让 SIGTERM 立即进入 trap。
  - start-server.sh 末尾改为带退避的监督循环，antctl stop 写停止标记来暂停拉起。
  - Dockerfile 加 HEALTHCHECK：200 和 401 都算活，start-period 要覆盖 4~7 分钟的冷启动。
  - compose 加 stop_grace_period：停应用最多要 10 秒左右，超过 docker 默认宽限会被强杀。
  - 出处：scripts/start.sh:67-70，scripts/start-server.sh:101-104
- [ ] VNC 支持用环境变量设置口令，README 写明对外暴露前要设好。出处：Dockerfile:105
- [ ] relay 开启而 API 鉴权未开时，启动日志告警；支持用环境变量注入 API key（需 Ant-Browser 配合）。出处：Dockerfile:95，Ant-Browser backend/internal/config/config_defaults.go:477-481
- [ ] 启动时的递归 chown/chmod 只在属主或权限不对时做，不递归 profile 数据；先计时确认它是否就是冷启动慢的主因。出处：scripts/start.sh:31-39，scripts/start-server.sh:36
- [ ] 去掉写死的私有值：
  - deploy/migrate-brave.sh 的 API 地址、源/目标目录改为参数或环境变量。
  - deploy/push-core.sh 写死的 ssh 主机别名改为参数。
  - README、deploy/.env.example、deploy/docker-compose.yml 的示例地址，以及 README 示例里的实例名，换成中性值。
  - 出处：deploy/migrate-brave.sh:17-19，deploy/push-core.sh:20,37,53，README.md:91-93,144，deploy/.env.example:8，deploy/docker-compose.yml:49

## P2

- [ ] antbrowser.out 加日志轮转（现在只追加）。出处：scripts/antctl:19,145
- [ ] antctl stop/restart 按真实应用进程终止，确认退出后再报成功（`$!` 拿到的是 dbus-run-session 包装进程）；先复现 restart 前后 PID 不变。出处：scripts/antctl:145-146,188
- [ ] compose 的镜像 tag 参数化（现写死 `:latest`），再写进 README。出处：deploy/docker-compose.yml:5
- [ ] README 补齐：MCP 端点与 `mcp.allowed_hosts`、`/cdp/<实例>/` 入口、开鉴权后请求要带 key（健康检查不带 key 返回 401）、deploy/push-core.sh、arm64 内核示例。
- [ ] 加 deploy/update.sh：pull、up -d 后校验 /api/health 和镜像 label `net.antbrowser.app.revision`，避免「报成功但没换版本」。

## 需你定

- [ ] test.yml（Test Upstream）现存运行记录里没有一次运行，且与 Ant-Browser 侧计划的测试 CI 重复：那边建好后是否删掉本仓库的 test.yml。
