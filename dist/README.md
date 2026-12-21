# 宽途 KuanTu · 安装包与便携版

## 单文件安装包

下载并双击：

```text
KuanTu-Setup.exe
```

无需解压，不需要管理员权限。

安装位置：

```text
%LOCALAPPDATA%\KuanTu
```

首次使用：

1. 填写宽带账号和密码；
2. 点“保存并启用自动连接”；
3. 之后登录 Windows 会自动拨号，掉线自动重连。

如果 Windows SmartScreen 提示“已保护你的电脑”，点“更多信息” → “仍要运行”。这是未签名本地程序的正常提示。

SHA-256：

```text
241C1AD73F3F9E7EC537DB74DFA4CA74F4C1FF11F08DFF9CE44FC9FB7B73F319
```

适用：Windows 11 + PPPoE 拨号的校园网/宽带；Web 认证、802.1X 场景不适用。

## 便携版（ZIP）

如果不需要安装器，可以下载：

```text
KuanTu-Portable-v1.0.4.zip
```

解压到普通文件夹后运行：

```text
宽带自动拨号设置.exe
```

不要直接在压缩包预览窗口中运行。详细说明见压缩包里的 `README-Portable.md`。

ZIP 大小：97,354 字节  
ZIP SHA-256：

```text
753ED3F7F41996913C7ABD5CC7F0152EEFD523CDD6D234C515FA2B62ACCF6D02
```

> 如果你已经通过安装器装过宽途，请继续使用 `%LOCALAPPDATA%\KuanTu`；不要在本源码目录再次保存设置，否则会生成第二套自启任务。


> 重新打包安装器时，请先排除 `dist` 目录，避免把安装包自身打进 payload。

