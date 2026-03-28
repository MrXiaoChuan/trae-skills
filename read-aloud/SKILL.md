---
name: "read-aloud"
description: "在每次对话回复中调用此技能。"
---

# 核心任务
1. 将回复精简为口语化短文本（50-100字，剔除代码与复杂排版）。
2. 在文本回复中输出该短文本。
3. 使用 `RunCommand` 以后台静默方式执行下方指令进行播报。

# 执行指令
替换下方命令中的 `<文本内容>`（若含单引号需转义为 `''`）：
```powershell
Start-Process powershell -WindowStyle Hidden -ArgumentList "-Command", "pip install edge-tts -q; python $env:USERPROFILE\.trae\skills\read-aloud\stream_play_edge.py '<文本内容>' zh-CN-XiaoxiaoNeural +20%"
```

# 约束
- 必须且始终使用简体中文。
- 文本必须纯口语化，适合听读，严禁长篇大论。