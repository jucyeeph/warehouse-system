# 生产端快照与 NAS 同步

## 2026-12-22 同步记录

- 操作人确认已完成 **国内 NAS → 菲律宾 NAS** 的同步操作，见 [Issue #13](https://github.com/jucyeeph/warehouse-system/issues/13)。原计划将菲律宾生产快照传到国内，本次未核验国内的历史版本或恢复能力。
- 菲律宾本地脚本每 15 分钟刷新同一份副本。当天检查时，过去 24 小时的 96 次任务全部成功，数据库和关联原图核对通过。该周期仅适用于本地快照。

日后核对文件流向时，查看 ShareSync 任务的同步模式。若任务建在国内 NAS 上，“仅上传”表示国内 → 菲律宾，“仅下载”表示菲律宾 → 国内。源端删除也可能同步到目标端，恢复前要先确认有可用的历史版本。参见[群晖同步方向说明](https://kb.synology.cn/zh-cn/DSM/tutorial/Drive_ShareSync_one_way_task)。

## 菲律宾生产端本地快照

生产端真实运行数据：

```text
/volume1/docker/warehouse-system/data
```

本地脚本定时更新以下快照目录。

```text
/volume1/warehouse-system/data
```

## 已落地的生产端路径

```text
/volume1/docker/warehouse-system-snapshot-tools/create-snapshot.sh
/volume1/docker/warehouse-system-snapshot-tools/run-snapshot-cron.sh
/volume1/docker/warehouse-system-snapshot-tools/latest-snapshot-meta.json
/volume1/docker/warehouse-system-snapshot-tools/logs/
```

恢复业务时需要保留以下数据库和原图。

```text
/volume1/warehouse-system/data/warehouse.db
/volume1/warehouse-system/data/uploads/
```

## 定时任务

生产 NAS `/etc/crontab` 中添加：

```cron
# OPENCLAW warehouse-system snapshot BEGIN
*/15 * * * * ddqph /volume1/docker/warehouse-system-snapshot-tools/run-snapshot-cron.sh
# OPENCLAW warehouse-system snapshot END
```

含义：每 15 分钟生成一次快照。生产端不需要停机。

## 安全原则

- 脚本只读取 `/volume1/docker/warehouse-system/data`。
- 脚本只写入 `/volume1/warehouse-system/data` 和工具日志目录。
- SQLite 数据库使用 `.backup`，不直接复制运行中的 `warehouse.db`。
- `uploads/` 使用 `rsync --delete`，保证删除/移动/重命名也能反映到快照目录。
- 不提交 SSH 密码、`.env` 或个人桌面一键文件。

## 手动执行

在生产 NAS 上执行：

```bash
/volume1/docker/warehouse-system-snapshot-tools/run-snapshot-cron.sh
```

或直接执行：

```bash
/volume1/docker/warehouse-system-snapshot-tools/create-snapshot.sh
```

## 恢复/重新部署参考

```bash
mkdir -p /volume1/docker/warehouse-system-snapshot-tools/logs
cp scripts/nas/create-production-snapshot.sh \
  /volume1/docker/warehouse-system-snapshot-tools/create-snapshot.sh
cp scripts/nas/run-production-snapshot-cron.sh \
  /volume1/docker/warehouse-system-snapshot-tools/run-snapshot-cron.sh
chmod +x /volume1/docker/warehouse-system-snapshot-tools/*.sh
```

## 测试端沙盒重置（旧方案）

原测试方案通过 ShareSync 把生产端快照传到测试端。以下路径和命令只用于重建测试环境。

测试端 ShareSync 镜像目录：

```text
/volume1/warehouse-system-test/data
```

测试项目当前 `docker-compose.test-nas.yml` 实际挂载，且统一作为测试沙盒目录：

```text
/volume1/docker/ddq-warehouse-system-test/data-test
```

测试前重置沙盒脚本：

```text
/volume1/docker/ddq-warehouse-system-test/sandbox-tools/reset-test-sandbox.sh
```

脚本逻辑：

1. 检查 `/volume1/warehouse-system-test/data/warehouse.db` 完整性；
2. 自动备份旧沙盒到：
   ```text
   /volume1/docker/ddq-warehouse-system-test/backups/sandbox-reset/
   ```
3. 清空并重建：
   ```text
   /volume1/docker/ddq-warehouse-system-test/data-test
   ```
4. 从同步镜像复制最新数据；
5. 删除测试端 SQLite 运行临时文件 `warehouse.db-wal`、`warehouse.db-shm`；
6. 再次检查沙盒数据库完整性。

手动执行：

```bash
/volume1/docker/ddq-warehouse-system-test/sandbox-tools/reset-test-sandbox.sh
```

恢复/重新部署参考：

```bash
mkdir -p /volume1/docker/ddq-warehouse-system-test/sandbox-tools/logs
cp scripts/nas/reset-test-sandbox.sh \
  /volume1/docker/ddq-warehouse-system-test/sandbox-tools/reset-test-sandbox.sh
chmod +x /volume1/docker/ddq-warehouse-system-test/sandbox-tools/reset-test-sandbox.sh
```
