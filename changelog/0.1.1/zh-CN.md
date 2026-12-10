# 0.1.1 - 2026-12-10

## 新增

- 模板版本提供保留 `OWNER` 示例身份的源码归档，解压后可运行 `bash scripts/rename.sh <owner> <name>` 创建自己的插件；派生仓库继续发布五平台插件包。

## 变更

- `/hello` 示例集中在 `plugin.go`，直接注册命令并保留问候对象配置与中英词典；简单插件沿用单文件结构（[#3](https://github.com/FlanChanXwO/alonabot-plugin-template/pull/3)）。
- 共用编码规范、贡献校验与六个维护技能统一在模板维护，SDK `@latest` 和配套 CLI 在每次 CI 与发行中解析使用（[#3](https://github.com/FlanChanXwO/alonabot-plugin-template/pull/3)、[#4](https://github.com/FlanChanXwO/alonabot-plugin-template/pull/4)、[#5](https://github.com/FlanChanXwO/alonabot-plugin-template/pull/5)）。
