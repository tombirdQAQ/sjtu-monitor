## 交我选 1.0.1

修复版本，建议所有 1.0.0 用户升级，原有数据自动沿用。

### 下载

| 平台 | 文件 |
| --- | --- |
| Windows x64 | `JiaoWoXuan-<版本>-windows-x64-setup.exe` |
| Windows ARM64 | `JiaoWoXuan-<版本>-windows-arm64-setup.exe` |
| macOS（Apple Silicon，macOS 14+） | `JiaoWoXuan-<版本>-macos-arm64.dmg` |

`*-store.msixbundle` 仅用于提交 Microsoft Store，请勿直接安装。

### 修复

- 课程目录：适配教务网站新的请求参数，修复教学班的教师、时间、地点全部为空，可选状态未知的问题；网站暂时不返回详情时沿用上次的内容。
- 监控：单门课程的详情请求被拒时不再中断整轮监控。
- Windows：窗口尺寸按显示缩放比例换算，修复高分屏下窗口过窄、课程列表各列被挤压。
- Windows：修复后端重启后可能误报“后端服务未就绪”。
- Windows：最早上传的 1.0.0 安装包启动即崩溃；如果你安装的是该版本，直接安装 1.0.1 覆盖即可。

### 注意

- macOS 版未做 Developer ID 签名与公证，首次打开请右键「打开」，或执行 `xattr -dr com.apple.quarantine /Applications/交我选.app`。
- 本应用面向上海交通大学在校师生，需使用学校分配的 JAccount；非上海交通大学官方产品。
