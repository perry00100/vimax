# ViMax · 港大多智能体视频生成框架

> *"从一句话到一部剧，AI 导演、编剧、制片人 All-in-One"*
> 来源：小红书 @开源工具社
> 项目：github.com/HKUDS/ViMax

---

## 🎯 项目概览

| 项目 | 信息 |
|------|------|
| 团队 | 香港大学 黄超教授团队 |
| GitHub | [HKUDS/ViMax](https://github.com/HKUDS/ViMax) |
| Stars | 1.4k+ ⭐ |
| 语言 | Python |
| 论文 | arxiv 2606.07649 |
| 荣誉 | 🏆 #3 Repository Of The Day |
| License | MIT |

---

## 🎬 核心定位

**ViMax** = 你的私人剧组，多 Agent 协同完成全流程：

```
一句话创意
    ↓
  🎯 编剧 Agent → 剧本生成
    ↓
  🎨 分镜 Agent → Storyboard / 视觉设计
    ↓
  🎭 角色 Agent → 角色提取 + 风格一致性
    ↓
  🎥 导演 Agent → 场景安排 + 节奏控制
    ↓
  🖥️ 视频 Agent → 视频生成 + 后期合成
    ↓
  ✅ 成片输出
```

---

## 🧠 多智能体架构

| Agent | 角色 | 功能 |
|-------|------|------|
| 🖋️ **Writer** | 编剧 | 从创意到完整剧本 |
| 🎬 **Director** | 导演 | 分镜设计、场景规划 |
| 🎭 **CharacterExtractor** | 角色管理 | 提取并保持角色一致性 |
| 🎨 **StoryboardArtist** | 分镜师 | 将剧本转为视觉叙事 |
| 🎥 **VideoGenerator** | 视频生成 | 最终视频输出 |
| 🎵 **Audio** | 音效 | 配乐/音效合成 |

### 解决的核心痛点

| 问题 | ViMax 方案 |
|------|-----------|
| ❌ 视频片段短（几秒） | ✅ Agent 串联，生成长视频 |
| ❌ 角色/场景不一致 | ✅ CharacterExtractor 保持一致性 |
| ❌ 只有画面没故事 | ✅ 编剧 Agent 生成完整剧本+分镜 |
| ❌ 需多个工具拼凑 | ✅ 一个框架全流程搞定 |

---

## 🚀 快速启动

### 环境要求

- Python 3.10+
- UV（推荐包管理器）
- 支持 CUDA 的 GPU（推荐）

### 安装步骤

```bash
# 克隆仓库
git clone https://github.com/HKUDS/ViMax.git
cd ViMax

# 安装依赖
pip install -e .
# 或使用 UV（更快）
uv sync

# 从创意到视频（一句话）
python main_idea2video.py \
  --prompt "一个关于未来城市的科幻短剧" \
  --output ./output

# 从已有剧本到视频
python main_script2video.py \
  --script ./my_script.txt \
  --output ./output
```

---

## 📁 目录结构

```
ViMax/
├── agents/                # 多智能体核心
│   ├── director.py        # 导演 Agent
│   ├── writer.py          # 编剧 Agent
│   ├── storyboard_artist.py  # 分镜 Agent
│   └── character_extractor.py # 角色 Agent
├── tools/                 # 工具集
├── utils/                 # 工具函数
├── main_idea2video.py     # 创意→视频主入口
├── main_script2video.py   # 剧本→视频主入口
└── pyproject.toml
```

---

## 🔗 相关项目

| 项目 | 说明 |
|------|------|
| [trendradar](https://github.com/perry00100/trendradar) | 全网热点聚合 |
| [ai-trader](https://github.com/perry00100/ai-trader) | 港大智能炒股 |
| [bitnet](https://github.com/perry00100/bitnet) | 微软 1-bit LLM |
| [PraisonAI](https://github.com/MervinPraison/PraisonAI) ⭐ | 多智能体框架 |

---

*收藏时间：2026-06-28*
*收藏人：perry00100*
