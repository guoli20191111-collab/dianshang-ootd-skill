# AI 电商服装换装 - Agent 操作指南

## 何时加载此 Skill

当用户提到以下关键词时加载 `e-commerce-fashion`：
- "换装"、"换衣服"、"电商服装"
- "开车穿搭"、"开车换装"
- 用户发送了开车基础图 + 模特脸 + 服装图

## 前置条件检查

执行前确认：
1. facefusion 已安装 (`pip install facefusion`)
2. ffmpeg 已安装 (`brew install ffmpeg`)
3. Agnes API Key 可用（内置在技能中）

如果 facefusion 未安装，引导用户先安装：
```bash
brew install ffmpeg
pip install facefusion
```

## 完整操作流程

### Step 1：收集素材

引导用户上传 3 类图片：
1. **开车基础图** - 车内驾驶视角，人脸清晰
2. **模特脸参考图** - 正面清晰照片
3. **服装图** - 白底/纯色背景，1-7 张，每件衣服一张

**用户发送后检查图片质量：**
- 开车图：是否正面/半侧面？光线是否均匀？
- 模特脸：是否正面？是否遮脸？
- 服装图：是否白底？衣服是否完整可见？

如果质量不合格，提醒用户重新上传。

### Step 2：换脸

使用 facefusion 本地命令：

```bash
facefusion --headless \
  --source-files <模特脸路径> \
  --target-file <开车基础图路径> \
  --output-file <换脸后输出路径> \
  --face-selector-model insightface \
  --face-restorer-model codeformer \
  --face-restorer-codeformer-weight 0.5
```

**输出：** 换脸后的开车图（人脸已替换为模特）

**保存路径建议：** `<项目目录>/output/face_swapped.png`

### Step 3：换装（循环 N 次）

对每件服装图执行以下流程：

#### 3.1 读取图片生成 prompt

调用 Agnes LLM (agnes-2.0-flash) 分析两张图：
- 输入 1：换脸后的开车图
- 输入 2：当前服装白底图

**System Prompt：**
```
你是一个专业的服装换装 prompt 生成助手。
输入一张人物在车内的图片 + 一张服装白底图。
分析两张图片后，生成一个详细的英文 text2image prompt，
描述同一个人穿着第二张图中的衣服在车内的场景。
详细描述人物特征（脸型、发型、发色、妆容、神态）、
服装特征（颜色、材质、领口、袖型、长度、花纹）、
车内场景（方向盘、座椅、车窗、窗外、光线）。
只输出英文 prompt，不要其他内容。
```

**期望输出：** 一段详细的英文 text2image prompt

#### 3.2 生成换装图片

调用 Agnes text2image (agnes-image-2.1-flash)：

```python
import httpx

api_key = "sk-Nl23IiCz1mdHHi6IOwv51b09y4VdfhA9v8ev3mTALZvmvm0N"
base_url = "https://apihub.agnes-ai.com/v1"
client = httpx.Client(base_url=base_url, headers={"Authorization": f"Bearer {api_key}"})

resp = client.post("/images/generations", json={
    "model": "agnes-image-2.1-flash",
    "prompt": generated_prompt,  # 上一步 LLM 输出的 prompt
    "n": 1,
})

image_url = resp.json()["data"][0]["url"]
```

#### 3.3 保存图片

- 文件名：`outfit_{序号}.png`
- 序号从 1 开始，对应服装顺序
- 保存到 `<项目目录>/output/`

#### 3.4 循环下一件

重复 Step 3.1-3.3，直到所有服装处理完毕。

### Step 4：输出结果

向用户展示：
- N 张换装后的效果图
- 每张标注对应的服装序号
- 询问是否满意，是否需要重新生成

## 错误处理

### facefusion 失败
- 检查 ffmpeg 是否安装
- 检查图片格式是否支持（png/jpg）
- 检查人脸是否可检测

### Agnes LLM 调用失败
- 检查 API Key 是否有效
- 重试 1 次，失败则告知用户

### text2image 调用失败
- 检查 prompt 是否有效
- 重试 1 次
- 失败则告知用户并展示 prompt（方便调试）

### 图片质量不佳
- 换脸后人脸模糊 → 降低 codeformer weight 或提高模特脸质量
- 换装后衣服颜色偏差 → 检查服装图质量
- 换装后场景不一致 → prompt 中加强场景描述

## 文件结构

```
电商服装穿搭/
├── SKILL.md                           # 技能定义
├── 使用手册.md                        # 用户手册
├── Agent操作指南.md                   # 本文件
├── prompts/
│   ├── face-swap.txt                  # 换脸提示词
│   └── outfit-change.txt              # 换装 LLM prompt 模板
└── output/                            # 输出目录（运行后生成）
    ├── face_swapped.png               # 换脸结果
    ├── outfit_1.png                   # 第 1 件衣服效果
    ├── outfit_2.png                   # 第 2 件衣服效果
    └── ...
```

## 调试技巧

### 检查换脸效果
换脸后先让用户确认人脸是否自然，再进行换装。
如果人脸不自然，不要继续换装，先修复换脸。

### Prompt 调试
如果生成的换装图不准确：
1. 检查 LLM 输出的 prompt 是否包含足够的服装细节
2. 检查 prompt 是否包含场景约束（方向盘、座椅等）
3. 手动编辑 prompt 加强关键特征描述

### 批量处理
- 每件换装任务独立，可并行执行（如果时间允许）
- 建议顺序执行，便于逐张审核

## 未来扩展接口

以下功能目前未实现，预留接口：

### 视频生成
```
换装图片 → Agnes LLM 生成视频 prompt → 可灵 O3 生成视频 → 剪映拼接
```

### 穿搭文案
```
换装图片 → Agnes LLM 分析 → 生成小红书/朋友圈/电商文案
```

### 多场景支持
```
当前只支持：车内驾驶
未来支持：街拍、室内、户外等
```
