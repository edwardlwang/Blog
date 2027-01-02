---
title: Windows 批量处理音频：WAV 转 FLAC 与文件名批量替换
date: 2027-01-02 23:17:29
tags:
  - Windows
  - PowerShell
  - ffmpeg
  - 音频处理
categories:
  - 工具（Tools）
---

日常整理音频素材时，经常遇到两类需求：一类是把文件名里的 `wav` 批量改成 `flac`，另一类是把整个目录树里的 WAV 音频真正转成 FLAC，并在确认无误后删除源文件。本文整理三条在 Windows PowerShell 下可直接使用的命令，分别对应「重命名预览」「重命名执行」和「递归转换 + 确认删除」。

<!-- more -->

## 一、先搞清楚：改文件名 ≠ 转格式

很多人会把这两件事混在一起：

- **改文件名**：只是把名字里的 `wav` 换成 `flac`，文件内容没变。如果原文件仍是 WAV 音频，播放器可能识别异常。
- **转音频格式**：用 `ffmpeg` 把 WAV 编码为 FLAC，才是真正的格式转换，同时输出文件名自然变成 `.flac`。

下面的命令分别覆盖这两种场景，请按需选用。

## 二、批量重命名：文件名中的 wav → flac

适用场景：文件名里带有 `wav` 字样（如 `mywavfile.wav`、`test_wav_01.wav`），想把名字中的 `wav` 全部替换为 `flac`。

### 1. 先预览，不实际改名

```powershell
Get-ChildItem -File | Where-Object { $_.Name -match 'wav' } | ForEach-Object { "$($_.Name) -> $($_.Name -replace 'wav','flac')" }
```

这条命令只打印「原名 -> 新名」的对应关系，方便确认替换结果是否符合预期。

### 2. 确认后执行重命名

```powershell
Get-ChildItem -File | Where-Object { $_.Name -match 'wav' } | ForEach-Object { $new = $_.Name -replace 'wav','flac'; if ($new -ne $_.Name) { Rename-Item -LiteralPath $_.FullName -NewName $new } }
```

说明：

- `-replace 'wav','flac'` 默认不区分大小写，`WAV` 也会被替换；只想替换小写可改用 `-creplace`。
- `if ($new -ne $_.Name)` 防止文件名没有变化时做无意义的重命名。
- 目标文件名已存在时，`Rename-Item` 会报错而不会覆盖，避免误伤。

> 如果只想改扩展名（`歌曲A.wav` → `歌曲A.flac`，文件名中间的 `wav` 不动），在 CMD 里用 `ren *.wav *.flac` 更简单。

## 三、递归 WAV 转 FLAC，确认后删除源文件

适用场景：当前目录及其所有子目录中存在大量 WAV 文件，需要批量转为 FLAC，并在转换成功后删除原 WAV。

下面这条整合命令会依次完成：**递归转换 → 筛选可安全删除的 WAV → 列出清单 → 等待确认 → 删除**。

```powershell
Get-ChildItem -Recurse -Filter *.wav | ForEach-Object { $flac = $_.FullName -replace '\.wav$', '.flac'; ffmpeg -n -i "$($_.FullName)" "$flac" }; $toDelete = Get-ChildItem -Recurse -Filter *.wav | Where-Object { $flac = $_.FullName -replace '\.wav$', '.flac'; (Test-Path -LiteralPath $flac) -and (Get-Item -LiteralPath $flac).Length -gt 0 }; $toDelete | ForEach-Object { $_.FullName }; $confirm = Read-Host "以上 $($toDelete.Count) 个 wav 将被删除，输入 Y 确认"; if ($confirm -eq 'Y') { $toDelete | ForEach-Object { Remove-Item -LiteralPath $_.FullName }; "已删除" } else { "已取消" }
```

拆解来看，逻辑分四步：

1. **递归转换**：`Get-ChildItem -Recurse -Filter *.wav` 找到所有 WAV，用 `ffmpeg -n` 输出到同目录同名 `.flac`。`-n` 表示目标已存在时跳过，不覆盖。
2. **安全筛选**：只把「对应 `.flac` 存在且大小大于 0」的 WAV 放进待删列表，转换失败或生成空文件的情况不会被误删。
3. **打印清单**：把待删文件完整路径列出来，便于人工核对。
4. **确认删除**：`Read-Host` 读取输入，只有输入 `Y` 才执行 `Remove-Item`，否则取消。

## 四、几个容易踩的坑

### 1. 多行脚本粘贴进终端报错

PowerShell 终端逐行执行时，多行 `if (...) {` 结构容易在还没等到闭合括号时就报语法错误。解决办法：

- 把脚本保存为 `.ps1` 文件，用 `powershell -ExecutionPolicy Bypass -File .\script.ps1` 运行；
- 或者压成一行，用分号 `;` 分隔各语句。

### 2. 中文提示导致脚本解析失败

Windows PowerShell 5.1 读取 **UTF-8 无 BOM** 的 `.ps1` 文件时，会按系统代码页（中文系统为 GBK）解码，中文提示变成乱码后可能「吞掉」引号或括号，报出类似「表达式或语句中包含意外的标记」的错误。

修复方式任选其一：

- 用编辑器把 `.ps1` 另存为 **UTF-8 带 BOM**；
- 在当前窗口先执行 `chcp 65001` 临时切到 UTF-8；
- 直接把脚本里的中文提示改成英文，彻底免疫编码问题。

### 3. `-n` 与覆盖

`ffmpeg -n` 遇到已存在的输出文件会跳过。如果希望强制覆盖，把 `-n` 换成 `-y`。批量处理时建议保留 `-n`，避免重复转换覆盖已有结果。

### 4. 路径含空格

命令里用 `"$($_.FullName)"` 和 `-LiteralPath` 处理带空格或特殊字符的路径，比直接拼接字符串更稳妥。

## 五、小结

| 需求             | 命令要点                                                       |
| ---------------- | -------------------------------------------------------------- |
| 预览文件名替换   | `Get-ChildItem -File` + `-replace 'wav','flac'` 只打印         |
| 执行文件名替换   | 同上 + `Rename-Item -LiteralPath`                              |
| 递归 WAV 转 FLAC | `Get-ChildItem -Recurse -Filter *.wav` + `ffmpeg -n`           |
| 转换后删除源文件 | 筛选有效 `.flac` + 打印清单 + `Read-Host` 确认 + `Remove-Item` |

核心原则只有一条：**删除前一定先列出清单并人工确认，且只删除已成功生成有效目标文件的源文件。**

```

几点说明：

- **front-matter** 里的 `date`、`tags`、`categories` 可按你的博客习惯调整。
- 正文中的 PowerShell 代码没有出现 `{{` 或 `{%`，不会被 Hexo 的 Nunjucks 模板解析误伤，可直接使用。
- 如果博客启用了 `<!-- more -->` 摘要，已放在开头段落之后，首页只显示简介。
- 如果想让代码块带行号或高亮，取决于你用的主题和 `highlight` 配置，无需改内容。
```
