# v2.0.7 数据目录迁移速查

> 旧版数据（`instance/`、`uploads/`、`projects/`）升级到 v2.0.7 后统一归集到 `date/`。多数情况**自动迁移**，本页只讲要做的事和踩坑速查。

## 数据去哪了（对照表）

| 旧位置 | 新位置 |
|---|---|
| `instance/config.json`、`installed.lock`、`backups/` | `date/` 下同名 |
| `instance/*.db`（含 `-wal`/`-shm`） | `date/db/` |
| `app/static/uploads/` | `date/uploads/` |
| `projects/` | `date/projects/` |

## 推荐流程（在线升级）

```yaml
# 1. compose.yaml 同时挂新旧目录（旧的临时保留供迁移读取）
volumes:
  - ./date:/app/date
  - ./instance:/app/instance
  - ./uploads:/app/app/static/uploads
  - ./projects:/app/projects
```

2. `docker compose up -d` → 登录 → 点在线升级 → 自动迁移到 `date/`
3. 验证后删掉 3 行旧挂载，再 `docker compose up -d`

**属主注意**：旧镜像以 root 运行，迁移产物是 root 属主；切换新镜像（appuser）前执行：

```bash
chown -R 1024:100 ./date
```

**跳过在线升级的等价做法**：第 2 步直接 `docker compose pull && docker compose up -d --force-recreate`，新镜像启动时自动迁移，属主天然正确。

## 拉镜像升级（推荐干净部署）

```bash
docker compose pull && docker compose up -d --force-recreate
```

## 数据"消失"了？（容器层救援）

`date/` 未挂载期间迁移的数据在**容器层**，重建容器会丢。救援顺序不能反：

```bash
docker stop <容器名>
docker cp <容器名>:/app/date ./date_rescue
ls -lh ./date_rescue/db/                # .db/-wal/-shm 三件套齐全
chown -R 1024:100 ./date_rescue
mv ./date ./date_old_backup 2>/dev/null
mv ./date_rescue ./date
docker compose pull && docker compose up -d --force-recreate
```

## 坑速查

| 症状 | 原因 → 处理 |
|---|---|
| 永远出安装向导 | compose 残留 `INSTANCE_DIR=/app/instance`（优先级高于 date）→ 删掉；或容器还是旧镜像（不认 date 布局）→ `compose pull` |
| 登录正常但数据为空 | 手动搬了库文件没改配置 → 把 `date/config.json` 的 `database_url` 改成库的实际位置 |
| SQLite 打不开 | 属主不是应用用户 → `chown -R 1024:100 date/` |
| 少了最近的数据 | 只搬了 `.db` 没搬 `-wal`/`-shm` → 三件套必须一起搬 |
| 在线更新后重建容器数据没了 | 数据在容器层（没挂载就升级了）→ 见上面救援流程 |

## 验证

登录页直接出（不是向导）→ 原账号能登 → 器件/库存数量一致 → 图片、手册能打开 → 入库一笔能写入。
