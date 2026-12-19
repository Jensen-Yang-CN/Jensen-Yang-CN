<!-- Hero Banner (Auto Dark / Light) -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Jensen Yang - LLM Systems and Full-Stack AI Engineer" src="./assets/hero-light.svg" width="100%" />
</picture>

<!-- Key Engineering Metrics (Auto Dark / Light) -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/metrics-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/metrics-light.svg" />
  <img alt="Selected Engineering Metrics" src="./assets/metrics-light.svg" width="100%" />
</picture>

<p align="center">
  <sub>
    <b>Algorithm Intern @ PKU-WIAI</b> &nbsp;&middot;&nbsp;
    M.S. @ WIT &nbsp;&middot;&nbsp;
    Wuhan, China &nbsp;&middot;&nbsp;
    <a href="mailto:1719369817@qq.com">1719369817@qq.com</a> &nbsp;&middot;&nbsp;
    <a href="https://github.com/Jensen-Yang-CN?tab=repositories">All Repositories &rarr;</a>
  </sub>
</p>

---

### About

计算机应用技术硕士（武汉工程大学，学硕综测第 1，软件工程本科），现于 **北京大学武汉人工智能研究院** 担任算法实习生。

聚焦**大模型工程化落地**与**全栈软件开发**——擅长把 LLM 工作流重构、LoRA 后训练与端侧量化、RAG / 防幻觉约束，以及多模态视觉 / 语音模型真正做到低延迟、可评测、可部署。常用语言覆盖 `Python`、`C++`、`Kotlin` 与 `JavaScript / Vue`。

---

### Selected Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <p><b><a href="https://github.com/Jensen-Yang-CN/Dify-Medical-chatflow">Dify-Medical-chatflow</a></b><br />
      <sub>LLM Workflow &middot; RAG &middot; Latency Optimization</sub></p>
      <p>重构 <b>44 节点 / 50 连线</b>医院智能导诊与多轮问诊流（<code>Qwen3.8-27B</code> / <code>Qwen3-Omni-30B</code> + <code>BGE-M3</code> &amp; Reranker）。以极简低温度路由与“院区|科室”二合一提取替代原生分类器：</p>
      <ul>
        <li>预处理 Token <b>2,526 &rarr; 625（&minus;75.3%）</b></li>
        <li>响应耗时 <b>5.86s &rarr; 3.17s</b>（峰值提速 <b>3.8&times;</b>）</li>
        <li>子科室 <b>100% 召回</b>，支持三轮分支问诊与中英文实时切换</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <p><b><a href="https://github.com/Jensen-Yang-CN/Dify-modular-emr-workflow">Dify-modular-emr-workflow</a></b><br />
      <sub>LLM Engineering &middot; Structured Output &middot; Concurrency</sub></p>
      <p>将《湖北省病历书写规范（2025 版）》抽象为 <b>19 个可复用 JSON Schema 模块</b>（9 通用 + 10 专科，<b>726</b> 个校验节点），接入 <code>vLLM</code> <b>5 路并行迭代</b>与四重防幻觉空值裁剪：</p>
      <ul>
        <li>最大单模块字符数 <b>93.1k &rarr; 52.8k（&minus;43.3%）</b></li>
        <li>解决 Dify 代码节点 80k 字符上限与跨科室字段污染</li>
        <li>稀疏病例耗时降至 <b>4.19s（&minus;57.8%）</b></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><b><a href="https://github.com/Jensen-Yang-CN/Mova-AI">Mova-AI</a></b> &nbsp;<sub>国三</sub><br />
      <sub>Post-Training &middot; LoRA &middot; Edge Deployment</sub></p>
      <p>第八届全球校园 AI 算法精英大赛<b>全国总决赛三等奖</b> · 基于 <code>Kotlin</code> + <code>Compose</code> + <code>FastAPI</code> 的端云协同助手，完整跑通蒸馏数据工程、微调与真机推理：</p>
      <ul>
        <li>双教师标注 + MinHash 去重（14.7%）+ 子模覆盖（+18.4%），构造 5,500 / 500 数据集</li>
        <li><code>Qwen3-0.6B</code> 两轮 LoRA（可训练参数 <b>1.665%</b>），JSON 合法率 <b>86.8% &rarr; 100%</b>，<code>scene</code> 99.6% / <code>intent</code> 97.0% / 槽位 F1 96.3%</li>
        <li><code>Q4_K_M</code> 量化至 <b>397 MB</b> 跑通 Android <b>JNI</b> 真机推理 + BM25 城市知识库引用校验</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <p><b><a href="https://github.com/Jensen-Yang-CN/Waterway-Bureau">Waterway-Bureau</a></b> &amp; <b><a href="https://github.com/Jensen-Yang-CN/Siglip">Siglip</a></b><br />
      <sub>Agentic AutoResearch &middot; Computer Vision</sub></p>
      <p>航道水工病害检测与大模型驱动的自治调参闭环（<b>读记忆 &rarr; 提假设 &rarr; 改配置 &rarr; 训练评测 &rarr; 双门控裁决 / Git 回滚</b>），配合 <code>Siglip</code> 逐框图文匹配微调：</p>
      <ul>
        <li><b>113 轮无人值守实验</b>：代理集 <code>0.0906&rarr;0.1415</code>（<code>yolov26s</code>），测试集 <code>0.1157&rarr;0.1545</code>（<code>yolov8n</code>）</li>
        <li>788 张正负均衡重训达 <b>mAP50-95 0.673（较基线 +0.081）</b></li>
        <li>纯代码脱敏开源，内置参数白名单、单变量拦截与双重门控</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><b><a href="https://github.com/Jensen-Yang-CN/ClothingInspection">ClothingInspection</a></b> &amp; <b><a href="https://github.com/Jensen-Yang-CN/Paper">Paper</a></b> &nbsp;<sub>省二</sub><br />
      <sub>Multimodal Agent &middot; Knowledge Graph &middot; Full-Stack</sub></p>
      <p>第十六届“三创赛” AI 电商赛道<b>省二等奖</b> · C-Guard 服装电商风控系统（<code>Vue 3</code> / <code>FastAPI</code> / <code>Neo4j</code>）：</p>
      <ul>
        <li><code>Qwen 3.6</code> + Function Calling（4 级意图路由 + 5 层防幻觉），累计服务 <b>1,207 次对话</b>，均调 <b>4.4</b> 个工具</li>
        <li><code>YOLOv11</code> 六版迭代，单次推理 <b>81.3ms</b>（mAP50 <b>86.5%</b>，P 89.3%，R 81.3%）</li>
        <li><code>Neo4j</code> 五维动态信用图谱 + 通义万象 2.5 Turbo / SHA-256 防伪底纹 + 双知识库原文引用 RAG</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <p><b><a href="https://github.com/Jensen-Yang-CN/IndexTTS_2.5">IndexTTS_2.5</a></b><br />
      <sub>Inference Optimization &middot; GPU Serving &middot; Docker</sub></p>
      <p>在 <b>NVIDIA B200</b> 上完成零样本语音克隆模型工程化部署与性能调优：</p>
      <ul>
        <li><code>FastAPI</code> / <code>Pydantic</code> 实现 <b>8</b> 个合成与音色管理接口，<code>asyncio</code> 并发限流 + <code>Docker</code> 容器化</li>
        <li>PyTorch <b>BF16</b> 推理（峰值显存 <b>7.7 GB</b>），压测定位单卡串行瓶颈</li>
        <li>Flow Matching (CFM) 步数 <b>25 &rarr; 10</b>，单路 RTF <b>0.50 &rarr; 0.42</b>（提速 <b>16%&ndash;24%</b>）</li>
      </ul>
    </td>
  </tr>
</table>

#### Systems & Applied Engineering

| Repository | Stack | Summary |
| :--- | :--- | :--- |
| [**Project_2-3**](https://github.com/Jensen-Yang-CN/Project_2-3) | `C++` `Qt` `PCL` `Eigen` `OpenCV` | 无人船多传感器感知与 DLO SLAM 系统：PCAP 回放、点云可视化、泊位检测、ENU `.slammap` 建图与 UDP `0xFB/0xFC` 实时投递 |
| [**RAG**](https://github.com/Jensen-Yang-CN/RAG) | `Python` `BM25` `BGE` `RRF` | 中文法律检索知识库（55,348 条法条 / 309 测试题），基于 `Milvus Lite` 实现混合检索统一评测 |
| [**yunliuAgent**](https://github.com/Jensen-Yang-CN/yunliuAgent) | `Python` `Vue` `YOLO` `VLM` | 将传统视频检测升级为对话式 AI 智能体平台，含工具抽象层、在线/离线双模自动降级与思维链时间线可视化 |

<details>
<summary><sub>More projects &amp; experiments (4 repositories)</sub></summary>

<br />

- [**Vital_Traffic_Flow_in_Optics_Valley**](https://github.com/Jensen-Yang-CN/Vital_Traffic_Flow_in_Optics_Valley) (`Python` / `T-GCN` / `ST-GNN`) — 武汉光谷核心区路网微循环韧性评估与级联失效推演。
- [**DRG-DIP**](https://github.com/Jensen-Yang-CN/DRG-DIP) (`Python` / `JavaScript`) — 全国版 CHS-DIP 3.0 与 CHS-DRG 3.0 单病例规则分组与判断路径演示系统。
- [**OnlyThis**](https://github.com/Jensen-Yang-CN/OnlyThis) (`Vue` / `Node.js` / `MySQL` / `DeepSeek`) — 中国研究生智能建造创新大赛工程 AI 微信小程序（施工日志安全审核 + 在线题库）。
- [**AI_Help_Farmers**](https://github.com/Jensen-Yang-CN/AI_Help_Farmers) (`uni-app` / `Express` / `MySQL`) — 青禾共耕助农小程序（AI 果蔬识别 + 问答 + 产地直供与价格对比）。

</details>

---

### Experience

**北京大学武汉人工智能研究院（PKU-WIAI）** · 算法实习生 &nbsp;`2026.08 – Present` &nbsp;·&nbsp; Wuhan

- **自治训练与多模态**：搭建 LLM 驱动的 YOLO AutoResearch 闭环（113 轮实验与双门控回滚），并落地 `CLIP / SigLIP` 逐框图文匹配。
- **医疗大模型工作流**：重构医院导诊 `Dify` 对话流（Token `−75.3%`，延迟 `5.86s→3.17s`）与并发病历提取流（`19` 模块 / `726` 节点）。
- **推理服务化与加速**：基于 `B200` + `BF16` + `FastAPI` 完成 `IndexTTS-2.5` 容器化部署与 CFM 调优（RTF `0.50→0.42`）。

---

### Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **LLM & Agents** | `Qwen3` · `vLLM` · `Dify` · `Function Calling` · `JSON Schema` · `Anti-Hallucination` · `Prompting` |
| **Post-Training & RAG** | `LoRA` · `Distillation` · `GGUF / Q4_K_M` · `JNI` · `BGE-M3` · `Reranker` · `BM25` · `RRF` · `Milvus Lite` |
| **Vision & Multimodal** | `PyTorch` · `YOLOv8 / YOLOv11` · `CLIP / SigLIP` · `OpenCV` · `PCL / Eigen / SLAM` · `IndexTTS-2.5` |
| **Software Engineering** | `Python` · `C++` · `Kotlin` · `Vue 3` · `FastAPI` · `Node.js` · `Neo4j` · `MySQL` · `Qt` · `Compose` · `Docker` |

---

### Education & Honors

- **武汉工程大学** · 计算机应用技术（硕士）`2025.09 – 2028.06`
  一等学业奖学金（**学硕综测第 1**）· 2025 届优秀研究生 · 学位课均分 **91.1 / 100**（算法分析与设计 `97` · 图像分析与识别 `94` · 软件工程方法学 `93` · 计算机视觉 `90` · 人工智能新技术应用 `89`）
- **武汉工程大学** · 软件工程（学士）`2021.09 – 2025.06`

**Selected Awards**
- **国家级总决赛三等奖 × 2**：第八届全球校园人工智能算法精英大赛（AI+软件创新） · 第十四届全国大学生数字媒体科技作品及创意竞赛（《脉安云图》第一顺位）
- **省级及程序设计赛**：第十六届全国大学生电子商务“三创赛”（省二，队长） · 第二十八届中国机器人及人工智能大赛（省三，第一顺位） · 第十七届蓝桥杯 C/C++ 研究生组（省三） · 团体程序设计天梯赛·普及赛（三等奖）
- **校级一等奖**：全国大学生统计建模大赛（2026）校赛一等奖

---

<p align="center"><sub>Jensen Yang &middot; Built for clarity, not clutter.</sub></p>
