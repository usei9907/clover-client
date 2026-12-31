# 四叶加速 (Clover client)

定制版安卓客户端，基于开源 FlClash（GPL-3.0，https://github.com/concord-net/FlClash）。

本仓库只存定制补丁 `clover.patch` 和构建流程；GitHub Actions 拉取锁定的上游提交、打补丁、构建 ARM64 APK 并发到 Releases。完整对应源码 = 上游仓库该提交 + 本仓库补丁。

定制内容：账号登录同步机场后台（自动拉订阅、默认全局、默认选带国旗节点）、界面只留主页/代理/配置、品牌名与图标、包名 com.clover.accel。

签名：仓库 Secrets 配置 KEYSTORE / KEY_ALIAS / STORE_PASSWORD / KEY_PASSWORD 后出正式签名包；未配置时为 debug 签名测试包（包名带 .dev 后缀）。
