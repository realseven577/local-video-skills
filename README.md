# Local Video & Subtitle Skills (Low-Token + GPU)

一套为 AI Agent（如 Antigravity）设计的**本地、极省 Token、支持 NVIDIA GPU 加速**的视频剪辑与字幕处理 Skills 集合。全程本地执行，不上传视频帧，只在定位水印/硬字幕时抽 1 张带像素刻度的预览图。

## 包含的 Skills

### 1. `local-video-toolkit` — 本地视频剪辑 / 去固定台标 / GPU 声轨分离
- **`info`**：纯文本读取分辨率、帧率、时长与音轨（0 视觉 Token）
- **`preview`**：抽 1 帧并叠加 100px 网格，1 次定位台标坐标
- **`delogo` / `batch-delogo`**：去除固定角落台标（支持 `--corner tl/tr/bl/br` 或精确 `x,y,w,h`），自动检测 `h264_nvenc` 并在驱动不兼容时平滑回退 `libx264`
- **`crop` / `trim` / `mux`**：裁边、无损快切（`-c copy`）、视频轨与分离音轨重新合成
- **`stems`**：调用本地 GPU **Demucs (`htdemucs`)** 极速分离人声与伴奏

### 2. `local-subtitle-editor` — 硬字幕遮盖 / GPU 语音转字幕 / 可编辑样式
- **`preview-bar`**：只抽 1 张底部 20px 刻度条定位原硬字幕位置
- **`mask-hardsub`**：遮盖/模糊画面原有硬字幕（支持 `blur` 高斯模糊条、`delogo` 融合、`box` 半透明黑底条）
- **`transcribe`**：调用本地 GPU **Faster-Whisper (`large-v3-turbo`)** 从纯人声轨生成带时间戳的简体中文 `.srt`（支持自动按字数断句）
- **`style` / `preview-style` / `burn`**：内置 4 套中文样式预设（`cinema_clean`、`bold_yellow`、`black_box`、`douyin_pop`），支持自定义字体/字号/颜色/描边/阴影/背景框/位置/关键词高亮，输出可拖进剪映/PR 编辑的 `.srt` 与 `.ass`，并支持 1 帧静帧样式预览与一键硬烧录

## 安装方法

### 1. 复制 Skills 到全局目录
将本仓库 `skills/` 下的两个文件夹复制到 `~/.gemini/config/skills/`：
```powershell
Copy-Item -Recurse -Force ".\skills\*" "$HOME\.gemini\config\skills\"
```

### 2. 安装本地依赖（Windows + NVIDIA GPU）
```powershell
# 1) 安装 FFmpeg
winget install -e --id Gyan.FFmpeg

# 2) 使用 uv 创建隔离 Python 3.12 虚拟环境并安装 PyTorch CUDA 12.8 + Demucs + Faster-Whisper
pip install --user uv
$venv = "$HOME\.gemini\config\skills\local-video-toolkit\.venv"
python -m uv venv --python 3.12 $venv
python -m uv pip install --python "$venv\Scripts\python.exe" --index-url https://download.pytorch.org/whl/cu128 torch torchaudio
python -m uv pip install --python "$venv\Scripts\python.exe" --no-upgrade demucs soundfile faster-whisper
```

## 目录结构
```text
.
├── README.md
└── skills/
    ├── local-video-toolkit/
    │   ├── SKILL.md
    │   └── scripts/video_tool.py
    └── local-subtitle-editor/
        ├── SKILL.md
        ├── presets/styles.json
        └── scripts/subtitle_tool.py
```
