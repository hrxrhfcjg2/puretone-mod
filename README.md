# PureTone / MELUNE 自定义版 · 云更新源

基于 [HaydenXue/puretone](https://github.com/HaydenXue/puretone) v2.9.0-beta.2 的自定义构建，GPL-3.0。
原项目 LICENSE 与第三方声明保留在源码中；对应源码为构建所用的修改后源码树。

- **前端热更新**：`update.json` 的 `hot` 块指向 `hot/` 下的新前端包，APP 冷启动自动
  SHA-256 校验并切换生效，不用下载安装 APK。启动失败自动回退内置前端。
- **APK 云更新兜底**：原生层变更时发新 Release APK，APP 内弹窗下载、校验、同签名覆盖安装。
- 不内置第三方插件订阅，不含非公开接口音源插件；合法音源示例为 Audius / Archive CC 的 JSON 描述。
