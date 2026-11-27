# 闻记 Wenji · Windows 试用版

解压即用，30 天完整功能，全程离线可用。只支持 64 位 Windows 10 / 11。

**本次更新**（发布前把这一段换成实际内容）

- 
- 

## 装

1. 下载 `Wenji-Commercial-windows-x64.zip`，解压到任意位置（路径里带中文没问题，别放进只读的目录）。
2. 因为程序没有代码签名，解压前先解除锁定：右键 zip → 属性 → 勾选「解除锁定」→ 确定。或者解压后在文件夹里执行：

   ```powershell
   Get-ChildItem -Recurse | Unblock-File
   ```

3. 运行 `Wenji.exe`。弹出「Windows 已保护你的电脑」时点 **更多信息 → 仍要运行**。
4. 首次启动会让你选模型目录并下载模型（5–12 GB）；急着看界面可以先跳过下载。

## 校验

```powershell
Get-FileHash .\Wenji-Commercial-windows-x64.zip -Algorithm SHA256
```

结果应与本页下方给出的 `sha256` 一字不差。走镜像下载的尤其要核一遍。

## 试用与激活

- 从第一次运行起 30 天，无需注册。侧边栏底部显示剩余天数。
- 到期后点侧边栏 **立即激活**，把弹窗里的设备码（`YOG4-…`）发到 `zhjpanx@126.com`，回你的激活码贴回同一个框即可，离线完成。
- 激活码绑定设备；换机重装请重新申请，数据不会被删。

## 隐私

录音、转写、纪要都在本机完成（转写服务只听 `127.0.0.1`，模型由本机加载），没有统计与崩溃上报；只有首次下载模型会联网（hf-mirror.com / ModelScope）。MCP 默认关闭。

反馈请发邮件到 `zhjpanx@126.com`，并附上「关于我们」里的版本号与 `%APPDATA%\Wenji\logs\main.log`。
