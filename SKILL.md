---
name: video-understanding
description: >
  使用千问视觉模型 (qwen-vl-max) 理解视频内容、提取关键帧、生成视频笔记。
  当用户提供视频链接（URL）并希望理解视频内容、提取关键帧、生成视频笔记、分析视频片段、
  或截取视频画面时，必须使用此 skill。
  触发词包括：视频、视频链接、视频 URL、.mp4、.mov、.avi、.mkv、.webm、
  分析视频、理解视频、视频总结、提取关键帧、视频笔记、截图视频、
  video URL、analyze video、video notes、extract keyframes、video summary。
  用户说"看看这个视频"、"这个视频讲了什么"、"帮我总结这个视频"、
  "把视频的关键帧截出来"、"从 X 分 Y 秒开始看"、"只看 X 到 Y 这一段"、
  "分析这个视频从 2:30 开始"、"截一下这个视频"，都必须使用此 skill。
  即使用户只说"看看这个"但上下文中提供了视频链接，也必须使用此 skill。
  支持直接视频文件 URL 和视频平台链接（B 站、YouTube、抖音等，需安装 yt-dlp）。
  Do NOT use for 纯音频文件、实时直播流、视频生成/创建任务、图片分析（用 image-analyzer）。
---

# 视频理解 — Video Understanding

## 工作方式

调用预部署的 Python 脚本分析视频。脚本使用 OpenCV 提取关键帧（场景变化检测），
然后通过 DashScope 千问视觉模型 (qwen-vl-max) 分析所有帧，生成结构化的视频笔记。

**视频数据不会进入 Claude 上下文，只有文本分析结果会返回。**

## 何时使用

用户提供视频链接（URL）并要求理解、分析、总结视频内容，或提取关键帧时，立即使用。
不要犹豫，不需要额外判断。

即使用户只是提到"看看这个视频"但提供了链接，也必须使用。

## 命令

```bash
python "C:/Users/Linyi/.claude/scripts/analyze_video.py" "<视频URL>" "<输出文件夹>" [选项]
```

**参数：**
- 第一个参数：视频 URL（必填）
- 第二个参数：输出文件夹路径（必填）

**选项：**
- `--start HH:MM:SS` 或 `--start MM:SS` 或 `--start <秒数>`：开始时间
- `--end HH:MM:SS` 或 `--end MM:SS` 或 `--end <秒数>`：结束时间
- `--frames N`：最大提取帧数（默认 30）
- `--threshold F`：场景变化阈值 0.0-1.0（默认 0.4，越低提取越多帧）

## 执行流程

1. **解析用户输入**
   - 提取视频 URL
   - 解析时间区间（如果有）：
     - "从 2:30 开始" → `--start 2:30`
     - "从 1:00 到 5:00" → `--start 1:00 --end 5:00`
     - "前 3 分钟" → `--end 3:00`
     - 用户未指定时间 → 不传 `--start` 和 `--end`
   - 确定输出文件夹（默认在当前目录创建 `video_notes_<timestamp>/`）

2. **运行脚本**
   ```bash
   python "C:/Users/Linyi/.claude/scripts/analyze_video.py" "<视频URL>" "<输出文件夹>" --start <start> --end <end>
   ```

3. **检查结果**
   - 脚本会输出 JSON 元数据到 stdout，包含输出路径和帧信息
   - 错误信息输出到 stderr
   - 检查脚本退出码（0 = 成功）

4. **呈现结果给用户**
   - 告诉用户笔记和截图保存的位置
   - 提供 README.md 的路径，用户可以在 VS Code 中打开查看
   - 简要总结视频内容（基于脚本返回的分析）

## 输出结构

脚本会创建以下文件夹结构：

```
video_notes_<timestamp>/
├── README.md              # 主笔记，包含视频分析和所有关键帧引用
└── frames/                # 关键帧截图
    ├── frame_0001.jpg
    ├── frame_0002.jpg
    └── ...
```

**README.md 包含：**
- 视频基本信息（URL、处理区间、帧数）
- 视频主题和内容概述
- 每个关键帧的详细分析（画面内容、叙事作用）
- 关键帧截图（使用相对路径，VS Code 可直接渲染）

## 时间区间处理

用户可能用多种方式指定时间区间，需要自动解析：

**自然语言示例：**
- "从 2:30 开始" → `--start 2:30`（丢弃前 2 分 30 秒）
- "从 1:00 到 5:00" → `--start 1:00 --end 5:00`（只分析这段）
- "前 3 分钟" → `--end 3:00`（只分析前 3 分钟）
- "从 2 分 30 秒到 5 分" → `--start 2:30 --end 5:00`
- "从 90 秒开始" → `--start 90`（支持秒数）

**只指定开始时间：**
如果用户只说"从 X 开始"但没说结束，脚本会处理从 X 到视频结尾的内容。

**不指定时间：**
如果用户没有提到时间，处理整个视频。

## 示例

**示例 1: 分析完整视频**

用户: "帮我分析一下这个视频 https://example.com/video.mp4"

```bash
python "C:/Users/Linyi/.claude/scripts/analyze_video.py" "https://example.com/video.mp4" "./video_notes_20260721_143022"
```

**示例 2: 分析视频片段**

用户: "看看这个视频从 2:30 到 5:00 讲了什么 https://example.com/video.mp4"

```bash
python "C:/Users/Linyi/.claude/scripts/analyze_video.py" "https://example.com/video.mp4" "./video_notes_20260721_143055" --start 2:30 --end 5:00
```

**示例 3: 从某个时间点开始**

用户: "从 1:30 开始分析这个视频 https://bilibili.com/video/BVxxx"

```bash
python "C:/Users/Linyi/.claude/scripts/analyze_video.py" "https://bilibili.com/video/BVxxx" "./video_notes_20260721_143120" --start 1:30
```

**示例 4: 只分析前几分钟**

用户: "帮我总结这个视频的前 5 分钟 https://example.com/lecture.mp4"

```bash
python "C:/Users/Linyi/.claude/scripts/analyze_video.py" "https://example.com/lecture.mp4" "./video_notes_20260721_143145" --end 5:00
```

## 依赖要求

脚本依赖以下 Python 包（应该已安装）：
- `opencv-python` (cv2)：视频处理和关键帧提取
- `httpx`：调用 DashScope API
- `numpy`：图像处理

对于视频平台链接（B 站、YouTube 等），需要安装 `yt-dlp`：
```bash
pip install yt-dlp
```

如果 yt-dlp 不可用，脚本会尝试直接下载视频（仅适用于直接的视频文件 URL）。

## 错误处理

| 错误信息 | 处理方式 |
|---------|---------|
| 无法下载视频 | 检查 URL 是否正确；如果是视频平台，提示用户安装 yt-dlp |
| 无法打开视频 | 视频格式可能不支持，或文件损坏 |
| 未能提取任何关键帧 | 视频可能太短或太简单；尝试降低 `--threshold` |
| API 错误 401 | API Key 无效或过期，提醒用户检查 DASHSCOPE_API_KEY |
| API 错误 429 | 请求过于频繁，等待几秒后重试 |
| 请求超时 | 帧数太多或网络不稳定；减少 `--frames` 或增加 `--timeout` |

## 注意事项

- 输出文件夹使用**绝对路径**或**相对路径**都可以
- 路径中包含空格或中文时，用双引号包裹
- 脚本会输出进度信息到 stderr，最终结果（JSON）输出到 stdout
- README.md 中的图片使用相对路径 `frames/xxx.jpg`，VS Code 可直接渲染
- 默认提取 30 帧；如果视频很长或需要更详细分析，可以增加 `--frames`
- 场景变化阈值默认 0.4；降低阈值（如 0.3）会提取更多帧，升高（如 0.5）会提取更少帧
