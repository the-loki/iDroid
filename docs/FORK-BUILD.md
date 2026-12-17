# 在 your-fork 里构建 iDroid APK

## 已配置内容

- 仓库：`the-loki/iDroid`（`tiann/iDroid` 的 fork）
- 分支：`local-build`
- Workflow：`.github/workflows/build-apk.yml`（`Build APK (fork)`）
- Actions 已启用（fork 默认关闭，我已用 API 打开）
- 继承自上游的 9 个 workflow 不会运行（fork 未注册它们），所以不会卡在 `runs-on: xcode-27`

## 触发方式

```bash
# 手动
gh workflow run "Build APK (fork)" --repo the-loki/iDroid --ref local-build

# 或指定 tag（构建官方 v0.9 用于比对）
gh workflow run "Build APK (fork)" --repo the-loki/iDroid --ref local-build -f ref=v0.9
```

推送到 `local-build` 分支也会自动触发。

## 和官方构建的差异（重要）

| 项 | 官方 | 这个 workflow |
|---|---|---|
| Runner | `xcode-27`（自托管/专用，Xcode 27.2） | `macos-26`（托管，Xcode 26.6） |
| iOS/macOS SDK | 27.x | 26.x（自动把 `-miphoneos-version-min=27.0` 降到镜像 SDK 主版本） |
| GPU 硬件渲染 | 有（reims-vgpu + Mesa Turnip） | **无**，CPU 渲染 |
| 签名 | 项目 release key | 每次自动生成 `CN=iDroid debug` |
| 可复现 | — | 不可与官方 APK 逐字节比对（key/工具链不同） |

## 装到手机上

签名与官方不同，**必须先卸载官方版**再装这个：

```bash
adb uninstall dev.idroid.panel
adb install -r iDroid-*.apk
```

## 已知限制

1. **没有 GPU 加速**：iOS 界面走 CPU 绘制，能跑但更慢、更耗电。
2. **guest 部件可能缺失**：如果镜像 SDK 与源码要求的 API 有差异，`build-apk.log` 里会出现
   `build-apk.sh: no ...`，对应功能不可用（无声音/相机/DNS/IPA 安装）。Job Summary 会列出。
3. **固件仍需 App 内下载**：APK 不含 Apple 固件，首次启动会从 Apple CDN 拉 ~10 GB。
4. **debuggable=true**：与官方一致（构建脚本写死），非我能改。

## 想要更贴近官方

- 有自托管 Mac（Xcode 27.2）时，把 `runs-on: macos-26` 改成你的标签，
  并去掉 "Guest parts" 步骤里的 `sed` 降级。
- 要 GPU：加上 `scripts/gpu-sources.sh` + `scripts/build-gpu.sh`，需要 Rust nightly + Mesa 构建，
  时间从 ~20 分钟涨到 ~70 分钟。
