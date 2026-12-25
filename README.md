# FlorinidaHud-zh (Florinida FR 0.8.1 简体中文 HUD)

通过替换 `FlorinidaHud.renderer`（不修改 `Florinida FR.dll`）为 **Florinida FR 0.8.1** 提供简体中文界面与微软雅黑字体渲染。

- 翻译词表来自 [LTL-GZS/florinida-zh](https://github.com/LTL-GZS/florinida-zh)（1,069+ 条），并补充了 `0.8.1` 新增常用词条。
- 查不到的词条会原样显示英文，不会崩也不会空白。
- 想临时切回英文原版：设置环境变量 `FLORINIDA_ZH=0` 再启动游戏即可。

## 编译步骤（GitHub Actions 云端免费编译）

1. 在 GitHub 新建一个空仓库（例如 `FlorinidaHud-zh`）。
2. 在本目录打开终端执行：
   ```powershell
   git init -b main
   git add .
   git commit -m "Florinida FR 0.8.1 zh-CN HUD"
   git remote add origin https://github.com/<你的用户名>/FlorinidaHud-zh.git
   git push -u origin main
   ```
3. 打开仓库的 **Actions** 页面，等待约 1 分钟构建完成，下载 Artifact **`FlorinidaHud-zh-0.8.1`**。
4. 解压出 `FlorinidaHud.renderer`，覆盖到 `H:\VODKA\mods\FlorinidaHud.renderer` 即可（建议先备份原文件）。
