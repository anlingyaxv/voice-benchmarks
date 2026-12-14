# Breeze TTS 2 实测基准 · 短剧配音

把 Breeze TTS 2 拿去配竖屏短剧台词时踩到的坑和量出来的数，全部是**本机跑出来的**，不是厂商宣传口径。

如果你也在做 AI 短剧 / 漫剧配音，这几条结论能直接省掉你几天的试错：

- **cfg 2.5 比 4.0 稳得多**——同一角色两句的基频差从 1204.5 Hz 降到 22.8 Hz
- **不要变速**——0.88–1.15x 都会被听出来「不是同一个人」或「像快放」，对齐时长改用压停顿 + 补静音
- **instruction 越细，时长越失控**——删掉「重音/拖拍/顿住」这类技术词，T02 从 8.80s 降到 5.20s
- **重音描述代价极高**——「咬得重」三个字让 0.52s 变成 1.44s（+177%）
- **标点比 instruction 好用**——省略号能把 2.80s 拉到 4.32s，句号几乎无效

完整数据（含测试环境、逐条台词时长、H3 音频节点、YuE2 显存档位）：**[benchmarks/verified-benchmarks.md](benchmarks/verified-benchmarks.md)**

---

## 核心结论速查

### 1. 音色一致性：cfg 是关键

同一角色两句（T08 / T09），三种写法对比：

| 写法 | cfg | 基频差 | 结论 |
| --- | ---: | ---: | --- |
| 纯表演描述（无音色锚点） | 4.0 | 49.0 Hz | 像两个人 |
| 音色锚点 + 表演 | 4.0 | 1204.5 Hz | 音色崩 |
| **音色锚点 + 表演** | **2.5** | **22.8 Hz** | **最稳** |

> 测量方法：`torchaudio.functional.detect_pitch_frequency`，限制 70–400 Hz，取中位数。短音频容易出八度错误，异常值需人工复核。

### 2. 变速一律不用

| 处理 | 听感反馈 |
| --- | --- |
| 0.88–0.92x 减速 | 「和同角色其他句不像一个人」「像慢放」 |
| 1.04–1.15x 加速 | 「有加速感」「吐字过快」 |
| 压停顿 + 补静音 | 「音色统一」「没问题」 |

**音色一致性 > 时长精度。宁可让分镜迁就音频，不要为对齐时长去变速。**

### 3. instruction 要写「肯定式」，别写技术词

| 台词 | 详细 instruction | 简化 instruction | 目标 |
| --- | ---: | ---: | ---: |
| T02 | 8.80s | **5.20s** | 4.5s |
| T07a | 6.32s | 5.04s | 4.0s |
| T10 | 5.36s | 4.56s | 3.0s |

### 4. 标点是最便宜的时长控制器

| 文本 | 时长 |
| --- | ---: |
| 我们明天再讨论这件事。 | 2.80s |
| 我们，明天再讨论这件事。 | 4.08s |
| 我们……明天再讨论这件事。 | 4.32s |

句号无效（1.76s = 原值），省略号最有效。加太多会让朗读生硬。

> 示例句为脱敏替换，时长数字取自原句实测（原句 10 字）。

---

## 复现方法

基频差的计算方式（按你的环境调整采样率与设备）：

```python
import torch, torchaudio
from torchaudio.functional import detect_pitch_frequency

def median_f0(path, sr=24000):
    wav, sr = torchaudio.load(path)
    wav = wav.mean(dim=0, keepdim=True)          # 单声道
    if sr != 24000:
        wav = torchaudio.functional.resample(wav, sr, 24000)
    f0 = detect_pitch_frequency(wav, 24000, freq_low=70, freq_high=400)
    f0 = f0[f0 > 0]                               # 去掉静音帧
    return float(f0.median())
```

拿同一角色两句音频各跑一次，`abs(f0_a - f0_b)` 就是表里的「基频差」。数值突然跳到 1000 Hz 以上基本是八度误判，要回听确认。

---

## 测试环境

| 项 | 值 |
| --- | --- |
| 显卡 | NVIDIA RTX 5070 Ti 16GB（sm_120 / Blackwell） |
| 驱动 | 617.42 |
| 系统 | Windows 11 (10.0.26300) |
| Python | 3.13.11（ComfyUI 内置） |
| PyTorch | 2.9.1+cu130 |
| ComfyUI | 0.47.0 |
| 内存 | 32GB |

模型：`Breeze-TTS-2-int8-hybrid.safetensors`（4.53GB）+ `audio_tokenizer`（0.64GB），`cuda_graphs` 解码，输出 24kHz 单声道 FLAC。

---

## 范围与免责

- 所有数字来自**单机、单版本**，换显卡/换驱动/换模型版本都需要重测。
- 标「待验证」的条目是**接口已确认、效果未验证**，不要当结论用。
- 厂商参数以官方文档为准，这里只记实测偏差。
- Breeze TTS 2 权重为非商用许可，商用需向 RESPIRE 申请授权。

## 许可

本仓库文档采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh) 许可，转载注明来源即可。
