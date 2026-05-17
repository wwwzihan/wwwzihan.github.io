+++
date = '2026-05-17T15:36:42+08:00'
draft = true
title = 'Qwen-Agent 多模态项目实践路线'
+++

## Note：项目核心思路

这个项目不要去“卷”大模型底层架构，而是做一个能展示 **系统级架构思维 + AI 工具链整合能力** 的多模态 Agent Demo。

项目可以命名为：

> **UAV-Commander Agent：基于多模态 Agent 的无人机视觉感知与决策系统**

核心故事：

```text
用户上传无人机图片/视频 + 输入自然语言指令
        ↓
Qwen3.6-VL / qwen3.6-plus 理解图像和任务，尽量输出目标 bbox
        ↓
Agent 解析结构化 JSON，决定调用哪个工具
        ↓
MixFormer-v2 根据初始 bbox 开始目标追踪
        ↓
如果目标跟丢，截取最后可靠帧
        ↓
NetVLAD 在预建地理图库中检索相似场景
        ↓
Gradio 页面展示追踪结果、跟丢状态和候选位置
```

相关链接：

- [Qwen3.6-VL / qwen3.6-plus 视觉模型文档](https://bailian.console.aliyun.com/cn-beijing/?tab=model#/model-market/detail/qwen3.6-plus?serviceSite=asia-pacific-china)
- [Gradio 快速入门](https://www.gradio.app/guides/quickstart)
- [MixFormer-v2 GitHub](https://github.com/MCG-NJU/MixFormerV2)
- [NetVLAD GitHub](https://github.com/Relja/netvlad)
- [Qwen-Agent GitHub](https://github.com/QwenLM/Qwen-Agent)

一句话总结：

> 用 **[Gradio](https://www.gradio.app/guides/quickstart)** 做界面，用 **[Qwen3.6-VL / qwen3.6-plus API](https://bailian.console.aliyun.com/cn-beijing/?tab=model#/model-market/detail/qwen3.6-plus?serviceSite=asia-pacific-china)** 做大脑，用 **[Function Calling](https://www.alibabacloud.com/help/en/model-studio/qwen-function-calling) / JSON 调度** 做神经，把 **[MixFormer-v2](https://github.com/MCG-NJU/MixFormerV2)** 和 **[NetVLAD](https://github.com/Relja/netvlad)** 接成工具。

第一版不要追求完美，先做 MVP：

```text
图片 + 问题 -> Qwen3.6-VL / qwen3.6-plus 输出 JSON -> Python 解析 -> 调用 fake tracking -> Gradio 显示结果
```

注意事项：

- 不要从零训练大模型。
- 不要一开始啃 Qwen-Agent 源码。
- 不要搞复杂后端，Gradio 足够。
- [Qwen-Agent](https://github.com/QwenLM/Qwen-Agent) 是进阶版，不是第一版必需品。
- 先用假函数模拟 [MixFormer-v2](https://github.com/MCG-NJU/MixFormerV2) 和 [NetVLAD](https://github.com/Relja/netvlad)，流程通了再替换成真实代码。
- NetVLAD 不能凭空输出经纬度，必须提前准备带位置 metadata 的参考图库。

---

## Step 1：跑通 Qwen3.6-VL / qwen3.6-plus 多模态 API

目标：让大模型能看懂本地图片。

怎么做：

1. 注册并登录 **[阿里云百炼](https://bailian.console.aliyun.com/)**。
2. 按文档创建 [API Key](https://help.aliyun.com/zh/model-studio/get-api-key)。
3. 安装官方库：

```bash
pip install dashscope
```

4. 不要把 API Key 写死在代码里，建议使用环境变量。

WSL：

```bash
export DASHSCOPE_API_KEY="你的 API Key"
```

Python 中读取：

```python
import os
api_key = os.getenv("DASHSCOPE_API_KEY")
```

5. 参考 [Qwen Cloud First API Call](https://docs.qwencloud.com/developer-guides/getting-started/first-api-call) 和 [阿里云百炼 qwen3.6-plus 模型页](https://bailian.console.aliyun.com/cn-beijing/?tab=model#/model-market/detail/qwen3.6-plus?serviceSite=asia-pacific-china)，写一个最小脚本。
6. 输入：本地图片 + 一句话问题。
7. 输出：模型对图片的描述。

成功标志：

> 终端能返回类似“图片中有一辆车 / 一个人 / 一架无人机”的回答。

B 站搜索词：

- `阿里云百炼 Qwen3.6-VL / qwen3.6-plus API 调用`
- `Qwen3.6 多模态 API Python`

---

## Step 2：搭建 Gradio 基础界面

目标：做一个简单网页，不再只在终端运行。

怎么做：

1. 安装 [Gradio](https://www.gradio.app/guides/quickstart)：

```bash
pip install gradio
```

2. 页面先放四个组件：

- [`gr.Image`](https://www.gradio.app/main/docs/gradio/image)：上传图片；
- [`gr.Textbox`](https://www.gradio.app/main/docs/gradio/textbox)：输入问题；
- [`gr.Button`](https://www.gradio.app/main/docs/gradio/button)：点击运行；
- [`gr.Textbox`](https://www.gradio.app/main/docs/gradio/textbox) / [`gr.Chatbot`](https://www.gradio.app/main/docs/gradio/chatbot)：显示结果。

3. 先写一个假函数测试界面：

```text
上传任意图片 + 输入任意文字 -> 返回“我收到图片啦”
```

成功标志：

> 浏览器能打开 Gradio 页面，点击按钮后能显示返回文本。

B 站搜索词：

- `Gradio 快速入门教程`
- `Gradio 图片上传`
- `Gradio Chatbot 教程`

推荐 UP 主：

- 林粒粒呀
- 同济子豪兄

---

## Step 3：合体成 VLM 网页应用

目标：把 Step 1 的 [Qwen3.6-VL / qwen3.6-plus API](https://bailian.console.aliyun.com/cn-beijing/?tab=model#/model-market/detail/qwen3.6-plus?serviceSite=asia-pacific-china) 接到 Step 2 的 [Gradio](https://www.gradio.app/guides/quickstart) 页面里。

怎么做：

1. 用户在 Gradio 上传图片并输入问题。
2. Gradio 处理函数接收 `image` 和 `text`。
3. 在处理函数中调用 Qwen3.6-VL / qwen3.6-plus API。
4. 把模型返回结果显示到网页上。

流程：

```text
图片 + 问题
   ↓
Gradio 函数
   ↓
Qwen3.6-VL / qwen3.6-plus API
   ↓
模型回答
   ↓
网页显示
```

成功标志：

> 可以在网页上传图片并提问，模型能在网页中返回图像理解结果。

---

## Step 4：加入结构化输出 / Function Calling 思想

目标：让模型不只是聊天，而是输出可执行指令。

先不用急着上 [Qwen-Agent](https://github.com/QwenLM/Qwen-Agent)，可以先手写 JSON 调度。

建议统一 JSON 格式：

```json
{
  "action": "start_tracking",
  "target": "red SUV",
  "bbox_format": "xyxy",
  "bbox": [120, 80, 260, 210]
}
```

这里必须提前约定 bbox 格式：

```text
xyxy = [x1, y1, x2, y2]
xywh = [x, y, width, height]
```

Qwen3.6-VL / qwen3.6-plus 输出建议统一为 `xyxy`，但很多追踪器需要 `xywh`，所以要写转换函数：

```python
def xyxy_to_xywh(bbox):
    x1, y1, x2, y2 = bbox
    return [x1, y1, x2 - x1, y2 - y1]
```

怎么做：

1. 在 Prompt 中告诉模型：只能按照 JSON 格式输出。
2. 用 Python 解析模型返回的 JSON。
3. 如果 JSON 解析失败，让模型重试，或者提示用户重新输入。
4. 根据 `action` 决定调用哪个函数。
5. 第一版先写假函数：

```python
def fake_start_tracking(bbox):
    return f"已开始追踪，初始框为 {bbox}"


def fake_get_location(image):
    return "目标疑似位于某某区域"
```

JSON 解析要加异常处理：

```python
import json

try:
    command = json.loads(model_output)
except Exception:
    return "模型输出不是合法 JSON，请重新生成。"
```

注意：

- Qwen3.6-VL / qwen3.6-plus 不一定每次都能稳定输出 bbox。
- 如果 bbox 不稳定，第一版可以先手动框选目标。
- 备用方案：[GroundingDINO](https://github.com/IDEA-Research/GroundingDINO) / [YOLO](https://docs.ultralytics.com/tasks/detect/) / [SAM](https://github.com/facebookresearch/segment-anything) 负责检测，Qwen3.6-VL / qwen3.6-plus 负责理解任务。

成功标志：

> 用户输入“追踪红色 SUV”，模型能返回 JSON，程序能解析并调用对应函数。

---

## Step 5：接入 [MixFormer-v2](https://github.com/MCG-NJU/MixFormerV2) 追踪模块

目标：把假的 tracking 函数替换成真实追踪模块。

MixFormer-v2 通常需要的不只是 bbox，还需要：

```text
video_path / frame_sequence
initial_bbox
start_frame_index
```

建议封装成统一函数：

```python
def start_tracking(video_path, init_bbox_xywh, start_frame=0):
    # 调用 MixFormer-v2 推理逻辑
    return tracking_result
```

怎么做：

1. 找到 MixFormer-v2 的 Python 推理代码。
2. 明确它需要的 bbox 格式，一般追踪器常用 `xywh`。
3. 如果 Qwen3.6-VL / qwen3.6-plus 输出的是 `xyxy`，先转换成 `xywh`。
4. 把 `video_path`、`init_bbox_xywh`、`start_frame` 传入追踪函数。
5. 在 Gradio 页面展示追踪状态或结果视频。

还需要定义“跟丢”标准：

```text
当追踪置信度低于阈值，或连续 N 帧没有可靠 bbox，就认为目标丢失。
```

示例逻辑：

```python
if tracking_confidence < 0.3 or lost_frames >= 10:
    status = "lost"
```

成功标志：

> 用户指定目标后，系统能使用初始 bbox 启动视频追踪，并能判断是否跟丢。

---

## Step 6：接入 [NetVLAD](https://github.com/Relja/netvlad) 定位模块

目标：当目标跟丢时，调用 NetVLAD 做图像检索或位置估计。

注意：NetVLAD 不能凭空输出经纬度。它的逻辑应该是：

```text
最后可靠帧 / 跟丢帧
        ↓
NetVLAD 提取图像特征
        ↓
在预建地理图库中检索相似图片
        ↓
读取相似图片的 metadata
        ↓
返回候选地点 / 经纬度估计
```

因此你需要提前准备：

- 一批参考图像；
- 每张参考图像对应的地点信息；
- 可选：经纬度、场景名称、采集时间等 metadata。

建议封装成函数：

```python
def get_location(image_path):
    # 调用 NetVLAD 图像检索逻辑
    # 返回 top-k 相似图像及其 metadata
    return location_result
```

怎么做：

1. 把 NetVLAD 推理代码封装成函数。
2. 先构建一个小型参考图库，不需要一开始很大。
3. 追踪失败时，截取最后可靠帧或跟丢帧。
4. 调用 `get_location(image_path)`。
5. 在 Gradio 页面显示 top-k 候选地点。

成功标志：

> 当追踪模块返回“目标丢失”时，系统能自动调用 NetVLAD，并返回候选位置，而不是凭空生成经纬度。

---

## Step 7：最后再看 [Qwen-Agent](https://github.com/QwenLM/Qwen-Agent)

目标：在手写调度逻辑跑通后，再学习 Qwen-Agent 框架。

怎么做：

1. 克隆 [`QwenLM/Qwen-Agent`](https://github.com/QwenLM/Qwen-Agent)。
2. 只看 `examples` 目录。
3. 重点找工具调用 Demo。
4. 学习如何注册工具。
5. 把自己的函数注册进去：

```text
Track_Target -> 调 MixFormer-v2
Locate_Target -> 调 NetVLAD
```

成功标志：

> 能用 Qwen-Agent 的 Tool 机制替代自己手写的 if/else 调度。

注意：

> 第一版项目可以不依赖 Qwen-Agent，只用手写 JSON 调度；Qwen-Agent 是增强版。

---

## Step 8：录 Demo 和包装简历

目标：把项目变成能展示的作品。

建议分三个版本做：

```text
MVP 版本：
图片 + 文本 -> Qwen3.6-VL / qwen3.6-plus 输出 JSON -> fake tracking

进阶版本：
图片/视频 + 文本 -> Qwen3.6-VL / qwen3.6-plus 输出 bbox -> MixFormer-v2 追踪视频

完整版：
追踪失败 -> NetVLAD 检索相似地点 -> 返回候选位置
```

怎么做：

1. 找一段无人机航拍视频。
2. 在 Gradio 中录制完整流程：
   - 上传图片 / 视频；
   - 输入“追踪某个目标”；
   - VLM 输出目标位置；
   - MixFormer-v2 开始追踪；
   - 跟丢后 NetVLAD 定位；
   - 页面显示结果。
3. 上传 GitHub。
4. README 写清楚：项目背景、架构图、功能、运行方式、Demo 截图。

简历描述可以写：

> 构建了一个面向无人机场景的多模态 Agent 系统，使用 Qwen3.6-VL / qwen3.6-plus 进行自然语言指令理解与视觉目标定位，通过结构化输出 / Function Calling 调度 MixFormer-v2 目标追踪模块与 NetVLAD 图像检索定位模块，并基于 Gradio 搭建可交互 Demo。








