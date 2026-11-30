# QuickShare for TerraMaster TOS

QuickShare  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

QuickShare 是一个自托管文件分享服务，支持浏览器上传下载、断点续传、多用户角色、配额和分享目录。

- 上游项目：https://ihexxa.github.io/quickshare.site/
- Docker 镜像：hexxa/quickshare@sha256:9da35e06
- 项目仓库：https://github.com/waskevin/tnas-app-quickshare

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像按内容摘要固定为 sha256-9da35e06，不使用 latest。

## Docker 运行示例

```bash
docker compose up -d
```

如应用提供 Web UI，请根据上游文档和镜像暴露端口配置 TOS 应用端口映射；不要直接复用系统保留端口。数据目录应映射到 NAS 应用数据目录，以便升级和备份。

## 配置与数据

- WebUI 由容器 8686 提供，TOS 入口映射为宿主 10594→8686；首次登录凭据由 `DEFAULTADMIN`/`DEFAULTADMINPWD` 设置，部署后必须修改。
- `./root:/quickshare/root` 持久化 QuickShare 文件和目录。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 QuickShare 上游项目许可证为准。

## 相关链接

- 上游：https://ihexxa.github.io/quickshare.site/
- 镜像：https://hub.docker.com/r/hexxa/quickshare
- 官方 Docker 示例：https://github.com/ihexxa/quickshare


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
