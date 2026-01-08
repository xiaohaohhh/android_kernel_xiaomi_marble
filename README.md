# Xh-kernel for Xiaomi Marble (Redmi Note 12 Turbo / POCO F5)

本项目是基于 Xiaomi Marble 内核源码的二次开发版本，旨在提供更加稳定、纯净且集成高级功能的内核体验。

## 📌 项目来源 (Credits)

本内核源码基于 **Pzqqt** 的开源项目进行修改和优化。
* **原项目地址**: [https://github.com/Pzqqt/android_kernel_xiaomi_marble](https://github.com/Pzqqt/android_kernel_xiaomi_marble)
* **原作者**: [Pzqqt](https://github.com/Pzqqt)

## 🚀 主要特性 (Features)

* **KernelSU 集成**: 默认集成最新版 KernelSU，提供内核级 Root 权限支持（需配合 KernelSU Manager App 使用）。
* **版本管理优化**: 修复了版本号显示逻辑，支持 Git 标签自动同步内核版本。
* **构建系统重构**: 引入全新的 `build_kernel.sh` 脚本，支持全量编译、增量编译、自动打包及发布功能。
* **安装脚本增强**: 修复底包 `anykernel.sh` 逻辑，支持自动解压与安装，解决刷入无效的问题。
* **工具链**: 使用 Neutron-Clang 进行编译，开启 LTO 优化。

## 🛠️ 如何编译 (How to Build)

本项目包含一套自动化的构建脚本。

1.  **环境准备**:
    确保已安装必要的编译依赖 (Ubuntu/Debian)。

2.  **运行构建脚本**:
    ```bash
    ./build_kernel.sh
    ```

3.  **选择模式**:
    * `1. 全量编译`: 推荐用于首次编译或发布版本（会自动刷新版本号和 KSU 配置）。
    * `2. 增量编译`: 用于调试，编译速度快。
    * `3. 仅打包`: 如果已有编译好的 Image，仅重新生成刷机包。
    * `4. 发布新版本`: 自动打 Git 标签并推送到仓库。

## ⚠️ 注意事项

* 刷入后请安装 KernelSU Manager App 以管理 Root 权限。
* 由于未替换 Vendor 模块，WiFi/触摸功能依赖于底包与当前 ROM 的兼容性。

