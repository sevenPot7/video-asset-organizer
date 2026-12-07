# 维护与构建

日常使用见 [README](README.md)，功能变化见 [CHANGELOG](CHANGELOG.md)。以下命令用于完整源码目录。

## 环境与版本

使用 Python 3.11 及当前 requirements-build.txt。应用版本来自 app_info.py；pyproject.toml 自动读取该版本和 requirements.txt，避免依赖声明分叉。Windows 资源、Release 标签及发行文件名须与正式版本一致；APP_BUILD 区分同版本构建，INTERNAL_BUILD 在正式包中为空。

应用标识、数据目录和凭据服务名保持稳定。源码正式模式也读取 %LOCALAPPDATA%\JianyingLiveOrganizer，测试必须使用独立数据目录。

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-build.txt
.\.venv\Scripts\python.exe run_app.py
```

## 检查与测试

```powershell
.\.venv\Scripts\python.exe tests/run_isolated_full_regression.py
```

每个测试模块使用独立进程和临时数据。界面改动还需验证实际 Windows 画面、声音、缩放和窗口外框；离屏几何检查不能证明播放流畅。当前 PySide6 固定为 6.10.3，旧环境不能用于保调音预览构建。

## 构建两个发行包

准备 Inno Setup 编译器和发布密钥，在项目目录执行：

```powershell
.\build_release.ps1 -CompilerPath "C:\Tools\Inno Setup\ISCC.exe"
```

已有符合要求的环境时可指定解释器并跳过安装依赖：

```powershell
.\build_release.ps1 -SkipInstall -PythonPath ".\.pitchbuildenv\Scripts\python.exe" -CompilerPath "C:\Tools\Inno Setup\ISCC.exe"
```

脚本按顺序构建维护辅助程序、主程序、签名 ZIP 和安装版。默认输出到 release/vX.Y-构建号；已有目录会拒绝覆盖，可用 -OutputDirectory 指定项目内的新目录。原 dist、release 中的既有文件和审计报告保留；生成不等于替换本机程序。只需免安装包时使用 -PortableOnly。

完整 ZIP 同时是免安装包和软件内更新包，Setup EXE 使用相同的签名程序内容。发布密钥保存在 Windows 凭据管理器，不得提交或打包；更换构建电脑须安全迁移密钥，不能任意替换既有公钥。发布签名用于包校验，不等同于 Windows 代码签名。

仅修改独立 Markdown 时可重新打包说明；内置帮助、关于或其他窗口文案属于程序内容，须重新编译。发布前对照 README、内置帮助、隐私说明、许可和人工验收清单，避免混入旧入口。历史 CHANGELOG 和回退备份保留当时内容。

## 发布与数据

正式发布流程见 [发布模板](packaging/RELEASE_TEMPLATE.md)。上传对应 ZIP 和 Setup，核对附件名、签名版本及标签后再公开并设为 Latest；备用渠道提供同一构建。更新仓库 README 不会更新下载附件。

软件可后台下载 GitHub 正式版 ZIP，完成校验后由使用者确认安装；安装前保存、备份、退出并重启，失败时回退。构建、本机替换与对外发布是不同操作。

不得把数据库、设置、日志、私人视频、草稿或密钥放入发行包。正式数据与测试数据不能直接互相覆盖。涉及数据变更、迁移或本机替换前先备份；保留一份可用程序回退。第三方许可证随软件保留。
