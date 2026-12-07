# 第三方组件声明

本文件不是法律意见。发布包内 `licenses` 目录提供随软件分发的许可证文件与构建信息。

## FFmpeg

发布包包含独立运行的 `ffmpeg.exe` 与 `ffprobe.exe`，来自 Gyan.dev 的
`FFmpeg 9.0.1 essentials_build`。该构建启用了 GPL 组件（包括 libx264），按
GNU General Public License version 3 分发。

- 项目主页：https://ffmpeg.org/
- 构建提供方：https://www.gyan.dev/ffmpeg/builds/
- 对应源码提交：https://github.com/FFmpeg/FFmpeg/commit/bf1b838f2a
- 完整许可证：`licenses/FFmpeg-GPL-3.0.txt`
- 原始构建说明：`licenses/FFmpeg-BUILD-README.txt`

Video Asset Organizer 通过子进程调用独立的 FFmpeg 可执行文件，未将 FFmpeg
库链接进应用程序。

## pyJianYingDraft draft_crypto

`third_party/jianying_crypto/draft_crypto.py` 衍生自 pyJianYingDraft 项目的草稿
兼容模块，并进行了适配。该组件按 Apache License 2.0 使用，不是 MIT License。
完整许可证见 `licenses/pyJianYingDraft-Apache-2.0.txt`。

## 本地草稿读取

本地 V2 草稿读取器由本项目独立实现，格式依据 ReaCut 的公开研究记录：
https://github.com/Xiangyu-CAS/rea-capcut/blob/main/docs/research/DRAFT_FORMAT_ROUND2.md
相关 MIT 声明保留在 `assets/licenses/ReaCut-MIT.txt`。

认证解密使用 PyCryptodome（pycryptodomex，BSD/Public Domain），不分发剪映引擎或旧版安装包。
对应许可证随包保存在 `licenses/Python-packages`。项目：https://www.pycryptodome.org/

## Qt for Python / PySide6

界面使用 Qt for Python（PySide6）。PySide6 可在 LGPLv3、GPLv3 或商业许可下使用；
当前构建使用 PySide6 6.10.3，其 Qt Multimedia 变速保调音功能用于视频预览。
本发布包使用其动态库形式，并保留对应许可证与版权文件。项目主页：
https://doc.qt.io/qtforpython-6/

中文标准菜单与按钮使用随 PySide6 分发的 Qt `qtbase_zh_CN.qm` 翻译文件，随包保留在 `assets/translations` 中，并适用对应 Qt 许可证。

## 其他 Python 依赖

本软件还使用 Python、requests、openpyxl、keyring 及其传递依赖。各组件保留其
原始许可证；正式发布包由干净构建环境生成，不包含开发缓存、用户设置或测试数据。


## pypinyin

标签拼音首字母使用 pypinyin 0.55.0，按 MIT License 分发。项目：https://github.com/mozillazg/python-pinyin 。完整许可证随包保存在 `licenses/Python-packages/pypinyin-0.55.0`；不含剪映安装包或引擎组件。

## Inno Setup

Windows安装程序使用Inno Setup 7.1.1构建，版权属于Jordan Russell、Martijn Laan及相关贡献者。完整许可声明见 `_internal/assets/licenses/Inno-Setup-LICENSE.txt`；安装版包含的软件组件许可与免安装版相同。项目主页：https://jrsoftware.org/inno-setup 。
