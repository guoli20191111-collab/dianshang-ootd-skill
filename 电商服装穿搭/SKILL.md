---
name: ai-ecommerce-outfit-skill
description: AI 电商服装换装 skill。用户给一张开车基础图 + 一张模特脸参考图 + N 张白底服装图，先换脸再换装，输出 N 张人物穿着每件衣服在车内的效果图。换脸用 facefusion，换装用 Agnes LLM 读图 + text2image。
category: creative
---

# AI 电商服装换装 Skill

## 核心目标

把"开车基础图 + 模特脸 + N 件白底服装图"变成 N 张人物穿着每件衣服在车内的效果图，保持开车场景不变。

## 默认流程

1. **收集素材**：引导用户上传开车基础图、模特脸参考图、N 张白底服装图。
2. **换脸**：本地运行 facefusion，用模特脸替换开车基础图中的人脸。
3. **换装**：对每件服装图，用 Agnes LLM 分析服装特征 → 生成英文 prompt → Agnes text2image 生成换装后图片。
4. **输出**：N 张换装后的效果图。

## 换脸（facefusion）

facefusion 是免费开源的本地换脸工具。

### 安装依赖

```bash
# macOS
brew install ffmpeg
pip install facefusion
```

### 换脸命令

```bash
facefusion --headless \
  --source-files <模特脸参考图> \
  --target-file <开车基础图> \
  --output-file <换脸后图片> \
  --face-selector-model insightface \
  --face-restorer-model codeformer \
  --face-restorer-codeformer-weight 0.5
```

### 换脸提示词（用于 Agnes LLM 读图时）

```
将图2的人物面部特征替换至图1人物上。保持图1的车内场景、构图、光线、角度完全不变。只替换面部特征，包括脸型、五官、发色发型走向也要与图2一致。高细节，真实感。
```

## 换装（Agnes LLM + text2image）

Agnes Image 2.1 Flash 不支持 image-to-image，换装采用间接方案：

### 流程

1. 用 Agnes LLM（agnes-2.0-flash）读取换脸后的图片 + 服装图
2. LLM 分析图片中的人物、场景，以及服装的特征
3. LLM 输出一个详细的英文 text2image prompt，描述"同一个人穿着这件衣服在车内"
4. 用 Agnes text2image 生成换装后图片

### 换装 prompt 模板（给 Agnes LLM 的系统提示词）

```
你是一个专业的服装换装 prompt 生成助手。

输入：一张人物在车内的图片 + 一张服装白底图。

任务：分析两张图片后，生成一个详细的英文 text2image prompt，描述"同一个人穿着第二张图中的衣服在车内的场景"。

要求：
1. 详细描述人物特征（脸型、发型、发色、妆容、神态），保持与图1一致
2. 详细描述服装特征（颜色、材质、领口、袖型、长度、花纹、配饰），必须与图2一致
3. 详细描述车内场景（方向盘位置、座椅、车窗、窗外街景、光线角度），保持与图1一致
4. prompt 要适合 Agnes image generation 模型使用
5. 只输出英文 prompt，不要输出其他内容
```

### Agnes LLM 调用代码

```python
import httpx

api_key = "YOUR_API_KEY"
base_url = "https://apihub.agnes-ai.com/v1"

# 分析图片 + 生成 prompt
resp = client.post(f"{base_url}/chat/completions", json={
    "model": "agnes-2.0-flash",
    "messages": [
        {
            "role": "system",
            "content": "换装 prompt 生成助手系统提示词..."
        },
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "分析这两张图片，生成换装 prompt"},
                {"type": "image_url", "image_url": {"url": face_swapped_image, "detail": "high"}},
                {"type": "image_url", "image_url": {"url": clothing_image, "detail": "high"}},
            ]
        }
    ]
})

prompt = resp.json()["choices"][0]["message"]["content"]

# text2image 生成换装后图片
resp2 = client.post(f"{base_url}/images/generations", json={
    "model": "agnes-image-2.1-flash",
    "prompt": prompt,
    "n": 1,
}, headers={"Authorization": f"Bearer {api_key}", "Content-Type": "application/json"})

outfit_image_url = resp2.json()["data"][0]["url"]
```

## 使用步骤

1. 引导用户上传开车基础图（车内驾驶视角）。
2. 引导用户上传模特脸参考图（正面清晰照片）。
3. 引导用户上传 N 张白底服装图（建议 1-7 张，一张一件衣服）。
4. **换脸**：调用 facefusion 本地命令
   - 输入：开车基础图 + 模特脸参考图
   - 输出：换脸后图片
5. **换装**：对每件服装图
   - 调用 Agnes LLM 分析换脸后图片 + 服装图，生成英文 prompt
   - 调用 Agnes text2image 生成换装后图片
6. 保存所有效果图，文件名格式：`outfit_{序号}.png`

## 注意事项

- 换脸必须先于换装，换脸结果是换装的唯一输入图。
- 每张换装任务独立提交，互不干扰。
- 用户给的衣服图最好白底，结构清楚，AI 更容易识别衣服款式、颜色、材质和轮廓。
- 如果用户给的服装图不是白底，尽量选择人物站姿清楚、衣服没有被遮挡、光线干净的照片。
- 保持车内场景不变：方向盘、座椅、车窗、窗外街景等所有元素都不能改变。
- 换装是间接方案（LLM 读图 → prompt → text2image），不能 100% 保持原图一致性，但效果比纯文字描述好很多。
- facefusion 需要本地运行，确保已安装 ffmpeg 和 facefusion。

## 文件结构

```text
电商服装穿搭/
├── SKILL.md          # 本文件
└── prompts/
    ├── face-swap.txt     # 换脸提示词
    └── outfit-change.txt # 换装 LLM prompt 模板
```

## 未来扩展

- 视频生成：换装后的图片 → 用 Agnes LLM 分析图片生成视频提示词 → 用可灵 O3 生成视频 → 剪映拼接。
- 穿搭文案：基于换装图片生成小红书种草文案 / 朋友圈文案 / 电商详情页描述。
- 支持更多换装场景：不只是开车，也可以是街拍、室内、户外等。
