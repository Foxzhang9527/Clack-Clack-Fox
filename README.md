# Clack Clack · Fox

一只住在 Windows 桌面上的敲键盘小猫。这里是**下载页**，源码不对外公开。

## 下载

到 [Releases](https://github.com/Foxzhang9527/Clack-Clack-Fox/releases) 取最新版：

| 文件 | 用途 |
|---|---|
| Clack-Clack-*-Windows-x64-Setup.exe | 双击安装，装到当前用户目录，不需要管理员权限 |
| Clack-Clack-*-Portable-Windows-x64.zip | 解压即用，不写注册表 |
| Fox-CodeSigning-Certificate.cer | 可选。导入后运行时不再提示未知发布者 |

## 第一次运行提示“未知发布者”

程序用自签代码签名证书（发布者 Fox）签名，Windows 默认不信任。两种处理方式：

1. 点“更多信息” → “仍要运行”，一次即可；
2. 想彻底不提示：双击 Fox-CodeSigning-Certificate.cer → 安装证书 → 本地计算机 → 受信任的根证书颁发机构 → 完成。

## 使用

- 猫趴在桌面上，你敲键盘它就伸爪去拍键盘
- 右键猫咪：换一只猫、Party Time 打碟、画面大小、设置、显示/隐藏、完全穿透、暂停、重启、退出
- Party Time：放着有鼓点的音乐，键盘被拍飞换成 DJ 台；灯光闪动和猫的动作快慢跟着曲子走
- 只需 Windows 10 / 11 x64，不联网、不要账号

## 说明

若杀毒软件误报（全局键盘钩子这类接口常被启发式规则误判），加入排除项即可。

源码为闭源私有，仅作者本人维护。