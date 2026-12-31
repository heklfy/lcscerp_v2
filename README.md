# LCSC ERP V2 · 升级包发布仓库

本仓库**只发布 LCSC ERP V2 的升级包**（含在线更新清单 `manifest.json`），**不包含任何源代码，也不存放 Docker 镜像**。

- 国内镜像：[gitee.com/heklfy/lcscerp_v2](https://gitee.com/heklfy/lcscerp_v2)

## 仓库内容

本仓库 git 代码区只保留这份说明文件；所有升级包通过 **Releases（发行版）** 发布，不进入 git 历史。

每个版本（tag 形如 `v<版本>_bate`，例如 `v2.0.6_bate`）的 Release 包含：

| 文件 | 说明 |
| --- | --- |
| `manifest.json` | 版本号、更新说明、各架构升级包文件名 / sha256 / 大小，供应用在线更新使用 |
| `lcscerp_update_v<版本>_amd64.tar.gz` | x86_64 升级包（`lcerp.bin` + 运行库 + `app/templates` + `app/static`） |
| `lcscerp_update_v<版本>_arm64.tar.gz` | ARM64 升级包 |
| `lcscerp_update_v<版本>_<架构>.tar.gz.sha256` | 对应升级包的 sha256 校验值 |

## 升级包结构

解压后根目录布局与安装目录一致（Docker 容器内为 `/app`，裸机为运行 `lcerp.bin` 所在目录）：

```text
lcerp.bin            # 可执行文件
...                  # 运行时依赖（.so 等）
app/templates/       # 后端模板
app/static/          # 静态资源与前端 SPA 构建产物
```

- 仅包含升级所需文件，不包含后端源码 `.py` 文件（发布流水线构建时会校验并拒绝含源码的包）。
- 不包含 `instance/` 运行数据、数据库与上传文件，更新不会覆盖你的业务数据。

## 在线更新（推荐）

使用管理员账号登录系统，进入 **系统设置 → 在线更新**：

1. **检查更新**：应用会同时查询 Gitee 与 GitHub 两个更新源，自动选择版本较新的一个；同版本不预设优先级，按响应延迟选择更快的源作为主下载源，另一源作为备用镜像，下载失败自动切换。
2. **立即更新**：应用自动完成 下载（实时显示下载进度）→ sha256 校验 → 安全解压并校验包完整性 → 备份旧文件到 `instance/backups/update_before_v<版本>_<时间>/` → 原子替换 → 自动重启。
3. **Docker 部署说明**：更新时替换的是容器内文件，替换后进程退出并由 `restart: unless-stopped` 自动拉起；**重建容器或重新拉取镜像会回到镜像内版本**，如需持久化请挂载 `/app` 目录或改用拉取新镜像的方式更新。
4. 仅正式编译版支持在线更新；开发模式只能检查版本，不能执行替换。

## 手动下载与校验

```bash
# 按服务器架构选择：x86_64 用 amd64，ARM64 用 arm64
curl -L -O https://github.com/heklfy/lcscerp_v2/releases/download/v2.0.6_bate/lcscerp_update_v2.0.6_amd64.tar.gz

# 校验完整性（与 Release 中的 .sha256 或 manifest.json 比对）
sha256sum lcscerp_update_v2.0.6_amd64.tar.gz
```

手动更新（谨慎操作）：先停止服务并备份原安装目录，再解压覆盖到安装目录，最后重新启动服务。推荐优先使用应用内在线更新（自动备份 + 校验）。

## 版本与发布规则

- **标签命名**：`v<版本>_bate`（例如 `v2.0.7_bate`）。
- **发布方式**：由发布流水线（GitHub Actions）自动构建。推送 tag 后，流水线编译 amd64 / arm64 升级包并生成 `manifest.json`，上传到本仓库的 Releases；配置了 `GITEE_TOKEN` 时会同步发布到 Gitee 同名仓库。
- **Gitee 同步与保留策略**：Gitee 侧仅保留最近 5 个版本，更早版本会自动清理（受 Gitee 仓库附件总容量 1GB 限制，单个附件不超过 100MB）；历史版本请从本仓库 GitHub Releases 下载。
- 本仓库只提供升级包，不提供源码或 Docker 镜像；问题可在本仓库 Issue 反馈。
