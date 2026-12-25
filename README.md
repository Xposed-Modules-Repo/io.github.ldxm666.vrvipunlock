# VR VIP Unlock

适用于 **VirtualRegion 2.2.3（versionCode 223）** 的永久授权解锁与虚拟环境辅助模块（libxposed API 102）。

完整源码、技术报告与构建说明：
**https://github.com/ldxm666/FUCKVirtualRegion**

---

## 功能说明

- **永久授权解锁**：无需卡密，去除强制授权弹窗，抽屉显示「授权有效 / 有效期：永久有效」，关闭联网更新弹窗。
- **真实定位与虚拟环境生效**：解锁 `system_server` 及电话、蓝牙、GMS 等系统注入端的快照门禁，支持虚拟 GPS 定位（多 Provider 融合，非 Mock 标记）、区域伪装、SIM 信息、虚拟媒体、摇杆/路线模拟与隐藏应用列表。

## 适用范围与前置条件

- 目标版本：**仅适配 VirtualRegion 2.2.3（223）官方原版 APK**。
- 环境要求：Root（KernelSU / Magisk 等）+ LSPosed（支持 libxposed API 102，建议 LSPosed 2.x）。
- 模块包名：`io.github.ldxm666.vrvipunlock`
- **必须与官方 VirtualRegion 模块同时在 LSPosed 中启用**（官方原版 APK 保持原样，无需卸载或重签）。

## 安装与作用域配置（重要）

1. 在 LSPosed 中同时启用本模块（`io.github.ldxm666.vrvipunlock`）和官方 VirtualRegion 模块（`io.github.zhou6514ctrl.virtualregion`）。
2. **两边的作用域都要正确勾选**：
   - 本模块（VR VIP Unlock）作用域勾选：
     - `VirtualRegion`（`io.github.zhou6514ctrl.virtualregion`，**务必勾选，否则主进程不加载**）
     - `android`（系统框架，虚拟定位核心）
     - `system`、`com.android.phone`、蓝牙、GMS（建议全勾）
     - **所有需要虚拟定位/环境的目标 App**
   - 官方 `VirtualRegion` 模块作用域也勾选**所有需要虚拟环境的目标 App**。
3. **重启手机**一次，使 `system_server` 干净加载模块。
4. 打开 VirtualRegion → 左上角抽屉 → 应显示 **「授权有效 · 有效期：永久有效」**。之后正常创建虚拟环境并应用到已勾选作用域的目标 App 即可。

## 边界说明

- 本地授权、定位、SIM/区域、虚拟媒体、摇杆/路线、隐藏应用均可使用。
- 云端功能（环境广场上传/下载、云端基站查询、卡密购买链接拉取）由作者服务器校验租约签名，本地模块无法解锁。
