# ClashBox for HarmonyOS NEXT

ClashBox 是一个运行在 HarmonyOS NEXT 上的代理客户端。这个版本基于 [xiaobaigroup/ClashBox](https://github.com/xiaobaigroup/ClashBox)，沿用了上游的 ArkTS 界面、鸿蒙 VPN 适配和预编译 ARM64 代理核心。

已在华为 Mate 80 Pro（`SGT-AL50`，系统构建 `7.0.0.111`）上验证 ClashBox `1.7.4` 的源码构建、USB 安装、应用启动、系统 VPN 建立和经代理的 HTTP 请求。

## 从源码安装到手机

### 1. 准备环境

- 安装 DevEco Studio 和随附的 HarmonyOS SDK、OHPM、HDC。已验证 DevEco Studio `26.0` 和 SDK API `26`。项目配置的目标 API 为 `20`，最低兼容 API 为 `17`，真机验收范围见上文。
- 准备一台 ARM64 的 HarmonyOS NEXT 手机和一根支持数据传输的 USB 线。打开手机的开发者选项和 USB 调试，连接电脑并在手机上允许调试。
- 如果终端提示找不到 `ohpm` 或 `hdc`，请使用 DevEco Studio 自带的同名工具，或将其目录加入 `PATH`。

### 2. 克隆项目并安装依赖

把下面的 `OWNER/REPO` 换成你要克隆的 GitHub 仓库。构建手机调试包只需初始化 `xb_components` 子模块。

```sh
git clone https://github.com/OWNER/REPO.git clashbox-device
cd clashbox-device
git submodule update --init -- xb_components
ohpm install --all
```

在 DevEco Studio 中打开仓库根目录。应用构建会使用 `proxy_core/libs/arm64-v8a/libflclash.so`。确认这个文件已随源码下载。

### 3. 配置自己的调试签名

1. 在 `AppScope/app.json5` 中把 `bundleName` 改为自己的应用包名。如果已经生成了调试签名，请填写签名绑定的包名。
2. 在 DevEco Studio 的 **File → Project Structure → Project → Signing Configs** 中启用 **Automatically generate signature**。如有提示，登录自己的华为账号并选择已连接的设备。
3. 确认 `build-profile.json5` 中 `default` 产品的 `signingConfig` 对应新生成的签名。DevEco Studio 可能把配置写到 `.sign/sign-config.json5`。如果新配置名为 `default`，该产品的 `signingConfig` 也应为 `default`。

每位开发者应为自己的设备生成调试签名。调试 HAP 的安装受签名配置所授权设备的限制。 [华为自动签名文档](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/ide-signing-auto/)

### 4. 构建和安装

在 DevEco Studio 选择 `default` 产品、`entry` 模块和已连接的手机，点 **Run** 即可构建、安装并启动应用。

也可以在已配置好 DevEco Studio 工具链的终端，从仓库根目录执行以下命令。把最后一行的包名换成你的 `bundleName`。

```sh
hdc list targets -v
hvigorw --no-daemon --mode module -p product=default -p module=entry@default -p buildMode=debug assembleHap
hdc install entry/build/default/outputs/default/entry-default-signed.hap
hdc shell aa start -a EntryAbility -b com.example.clashbox
```

设备列表应显示 `Connected`，安装结果应包含 `install bundle successfully`。 [华为 HDC 命令文档](https://developer.huawei.com/consumer/en/doc/HarmonyOS-Guides/hdc/)

## 在手机上启用代理

1. 打开 ClashBox，在「配置」页添加 Clash YAML 文件或订阅链接。
2. 选中导入的配置，在「代理」页选择可用节点。
3. 点击应用右下角的开关启动代理。系统首次弹出 VPN 授权时，确认允许。
4. 打开浏览器发起请求，通过 ClashBox 的连接记录或流量统计核对是否经过所选节点。

## 常见安装问题

| 现象 | 处理方式 |
| --- | --- |
| HDC 显示 `Unauthorized` | 解锁手机并接受 USB 调试提示，必要时重新插拔数据线。 |
| 编译提示签名 `storeFile` 不存在 | 检查 `default` 产品的签名引用和本机配置是否匹配，在 DevEco Studio 重新生成调试签名。 |
| 生成 HAP 时提示 `bundleName` 不匹配 | 核对 `AppScope/app.json5` 的包名与调试签名绑定的包名，或以当前包名重新生成签名。 |
| 安装提示 `GET_IP_MAC_INFO` 授权失败 | 手机调试适配版已从 `proxy_core/src/main/module.json5` 移除这项受限权限声明。请确认安装的是从该版本重新编译并签名的 HAP。 |

## 源码范围与再分发

仓库包含客户端界面、VPN 适配及部分 Go 桥接代码。手机构建使用上游提交的 `libflclash.so`，这个仓库没有验证能从公开源码完整复现该二进制。

公开仓库前，请确认上游源码、资源和预编译核心的再分发许可。保留上游署名和适用的许可声明。本分支将签名材料留在本机。请勿提交 `.sign/`、私钥库、证书、订阅链接或本地构建产物。
