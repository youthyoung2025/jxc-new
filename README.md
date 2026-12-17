# JXC 进销存系统（脱敏代码包）

当前系统版本为 **2.9.0**。生产领料审核扣原料，生产入库审核只增加成品。领料、退料和入库通过材料领用计划核对。请先阅读[生产单据权限说明](docs/production-permissions-2.8.0.md)，在操作员管理中指定审核员。原有[网页工作区说明](docs/workspace-2.6.3.md)和[表单说明](docs/forms-2.6.2.md)仍然适用。

电脑打开服务首页，手机在同一地址后加 `/m` 打开工作台。Android 配套版本为 0.3.1，单独分发。详见 [手机操作说明](docs/mobile-2.6.0.md) 和 [生产流程升级说明](docs/production-2.7.0.md)。

升级前请备份数据库、应用和配置。业务变更及历史单据处理范围见 [2.5.3 升级说明](docs/workflows-2.5.3.md)。

本包是从现有 JXC 项目整理出的代码包，已移除本地数据库、备份、导入导出临时文件、运行日志和真实环境地址/口令。

## 重要说明

- 本包不包含 `jxc_new/jxc_new.db` 等业务数据文件
- 不包含 `.env`，只保留 `.env.example`
- 部署前请从 `.env.example` 复制生成 `.env`，并设置新的数据库/Redis 密码
- 默认应用账号/初始化数据由程序首次启动时创建，请在生产环境立即修改

## Docker 部署

```bash
cp .env.example .env
# 编辑 .env，至少修改 PG_PASSWORD、REDIS_PASSWORD
docker compose build
docker compose up -d
```

访问：

```text
http://YOUR_SERVER_IP:8899
```

## GitHub 仓库

公开仓库地址为：

```text
https://github.com/youthyoung2025/jxc-new
```

仓库包含服务端 2.9.0 源码、Flutter Android 0.3.1+10 源码和安装包。服务端源码位于项目根目录，客户端源码位于 `jxc_flutter/`，APK 位于 `releases/`。

仓库不包含真实数据库、`.env`、备份、运行日志或服务器凭据。提交代码前请检查这些文件没有被加入版本控制。

## 生产领料

电脑端进入「生产管理 → 生产领料单」，手机端进入「开单 → 生产领料」。两端共用同一张单据，保存后待审核，审核时扣减库存。

## 更新日志

完整更新日志见：

```text
docs/JXC系统更新日志_20261129.md
```

## 安全注意

- 不要提交 `.env`
- 不要提交 `*.db`、`backups/`、`pg/`、导入导出表和日志
- 首次部署后修改默认管理员密码
- APK 当前沿用开发机调试证书，正式对外分发前应更换为正式发布证书
