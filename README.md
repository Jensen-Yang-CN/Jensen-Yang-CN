<!-- Hero Banner (Auto Dark / Light) -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Jensen Yang - Algorithm Intern and Full-Stack AI Developer" src="./assets/hero-light.svg" width="100%" />
</picture>

<p align="center">
  <a href="mailto:1719369817@qq.com"><img src="https://img.shields.io/badge/Email-1719369817%40qq.com-0D9488?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/PKU--WIAI-Algorithm%20Intern-2563EB?style=flat-square" alt="PKU-WIAI" />
  <img src="https://img.shields.io/badge/WIT-M.S.%20in%20CS%20(Rank%20%231)-4F46E5?style=flat-square" alt="WIT" />
  <img src="https://img.shields.io/badge/Location-Wuhan%2C%20China-D97706?style=flat-square" alt="Wuhan" />
</p>

---

### 🎯 Current Focus

- **LLM Post-Training & Knowledge Distillation** — 双教师标注蒸馏、LoRA 微调与小模型量化（[`Mova-AI`](https://github.com/Jensen-Yang-CN/Mova-AI)）
- **Efficient Inference, vLLM Serving & Profiling** — `vLLM` 多路并行、GPU 显存 / 延迟压测与并发服务封装（[`IndexTTS_2.5`](https://github.com/Jensen-Yang-CN/IndexTTS_2.5#my-contributions)、[`Dify-modular-emr-workflow`](https://github.com/Jensen-Yang-CN/Dify-modular-emr-workflow)）
- **Reproducible ML Experiments & Evaluation** — 自动化实验闭环、门控回滚与严格对照评测基准（[`Waterway-Bureau`](https://github.com/Jensen-Yang-CN/Waterway-Bureau)、[`Siglip`](https://github.com/Jensen-Yang-CN/Siglip)）

> <sub>🔬 <b>Currently Exploring</b>：面向投机解码在线蒸馏（OPD）的 <code>vLLM</code> 拒绝 token 隐藏状态提取与 <code>Speculators</code> 草稿模型更新开销评测（AIHT2027 · 课题 1.2）。</sub>

---

### 🚀 核心相关项目

<table>
  <tr>
    <td width="50%" valign="top">
      <p><b>📱 <a href="https://github.com/Jensen-Yang-CN/Mova-AI">Mova-AI</a></b> &nbsp;<sub>🥇 国赛三等奖</sub><br />
      <sub>Qwen3-0.6B LoRA &middot; 知识蒸馏 &middot; GGUF Q4_K_M &middot; FastAPI &middot; Kotlin</sub></p>
      <p>端云协同移动 AI 助手，完整跑通<b>蒸馏数据工程、后训练、量化与端侧推理</b>闭环。</p>
      <ul>
        <li>双教师标注 + MinHash 去重（14.7%）+ 子模覆盖（+18.4%），构建 5,500 / 500 评测集</li>
        <li>两轮 LoRA 微调（参数 1.665%），JSON 合法率 <b>86.8% &rarr; 100%</b>（scene 99.6% / intent 97.0% / 槽位 F1 96.3%）</li>
        <li><code>Q4_K_M</code> 量化至 <b>397 MB</b> 跑通 Android JNI 真机推理 + BM25 引用校验知识库</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <p><b>🎙️ <a href="https://github.com/Jensen-Yang-CN/IndexTTS_2.5#my-contributions">IndexTTS_2.5</a></b> &nbsp;<sub><a href="https://github.com/Jensen-Yang-CN/IndexTTS_2.5#my-contributions">My Contributions &rarr;</a></sub><br />
      <sub>FastAPI &middot; PyTorch BF16 &middot; NVIDIA B200 &middot; asyncio &middot; Docker / K8s</sub></p>
      <p>基于上游 <code>index-tts</code> 的<b>推理服务化、GPU 显存 / 延迟压测与采样步数优化</b>。</p>
      <ul>
        <li>适配 <b>8 个</b> REST 接口，引入 <code>asyncio.BoundedSemaphore</code> + HTTP <code>429</code> 并发限流与容器化部署</li>
        <li>B200 <code>BF16</code> 实测峰值显存 <b>7.7 GB</b>；并发 1&rarr;8 压测定位单卡串行瓶颈（QPS ~0.55&ndash;0.91）</li>
        <li>CFM 采样步数 <b>25 &rarr; 10</b>，单路 RTF <b>0.50 &rarr; 0.42（&minus;16%）</b>，并发=1 均值 <b>0.6016 &rarr; 0.4581（&minus;24%）</b></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><b>🌊 <a href="https://github.com/Jensen-Yang-CN/Waterway-Bureau">Waterway-Bureau</a></b> &amp; <b><a href="https://github.com/Jensen-Yang-CN/Siglip">Siglip</a></b><br />
      <sub>PyTorch &middot; AutoResearch &middot; YOLO &middot; CLIP / SigLIP</sub></p>
      <p><b>可复现自动实验框架</b>与多模态模型微调对照评测基准（已脱敏纯代码开源）。</p>
      <ul>
        <li>内置参数白名单、单变量硬拦截与双门控 / Git 回滚，完成 <b>113 轮无人值守实验</b></li>
        <li>代理集 <code>0.0906 &rarr; 0.1415</code>（<code>yolov26s</code>），测试集 <code>0.1157 &rarr; 0.1545</code>（<code>yolov8n</code>）；重训 mAP50-95 达 <b>0.673（+0.081）</b></li>
        <li>配套 <code>Siglip</code> 零样本 / 提示词 / 裁剪 / 整图微调全对比评测脚本</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <p><b>⚡ <a href="https://github.com/Jensen-Yang-CN/Dify-Medical-chatflow">Dify-Medical-chatflow</a></b> &amp; <b><a href="https://github.com/Jensen-Yang-CN/Dify-modular-emr-workflow">Dify-modular-emr-workflow</a></b><br />
      <sub>vLLM &middot; Dify &middot; Qwen3 &middot; BGE-M3 &middot; 并行抽取</sub></p>
      <p>面向生产工作流的 <b><code>vLLM</code> 低延迟路由降耗与多路并发调度</b>实战。</p>
      <ul>
        <li>以极简低温度路由与二合一提取替代原生分类器，预处理 <b>2,526 &rarr; 625 tokens（&minus;75.3%）</b></li>
        <li>端到端耗时 <b>5.86s &rarr; 3.17s</b>（峰值提速 <b>3.8&times;</b>），解除多轮死锁并支持中英文切换</li>
        <li>模块化 JSON Schema（19 模块），<code>vLLM</code> 5 路并行 + 空值裁剪，稀疏病例耗时 <b>4.19s（&minus;57.8%）</b></li>
      </ul>
    </td>
  </tr>
</table>

---

### 🏢 实习经历 · 北京大学武汉人工智能研究院

> **算法实习生** &nbsp;·&nbsp; `2026.08 – 至今` &nbsp;·&nbsp; 武汉

- 🎙️ **推理部署与性能调优**：在共享 `NVIDIA B200` 上基于 `FastAPI / Pydantic`、`asyncio` 限流与 `Docker / K8s` 完成 `IndexTTS-2.5` 服务化，定位单卡串行瓶颈并调优 BF16 与 CFM 步数（单路 RTF 降 16%&ndash;24%）。
- ⚡ **vLLM + RAG 低延迟工作流**：重构多轮智能导诊流（Token `-75.3%`，峰值提速 `3.8×`）与模块化电子病历并发抽取工作流（`vLLM` 5 路并行，稀疏病例耗时 `-57.8%`）。
- 🌊 **自治实验框架与多模态微调**：搭建「读实验记忆 → 提假设 → 改配置 → 训练评测 → 双门控裁决 / Git 回滚」113 轮 `AutoResearch` 闭环及 `CLIP / SigLIP` 逐框图文匹配微调评测。

---

### 🔧 其他竞赛、工程与全栈项目

| 项目 | 技术栈 | 简介 |
| :--- | :--- | :--- |
| 🛡️ [**ClothingInspection**](https://github.com/Jensen-Yang-CN/ClothingInspection) & [**Paper**](https://github.com/Jensen-Yang-CN/Paper) <sub>🥈 省二</sub> | `Qwen3.6` `YOLOv11` `Neo4j` `FastAPI` `Vue 3` | C-Guard 服装电商多模态风控：Function Calling 多工具编排（1,207 次对话、均调 4.4 工具）、YOLOv11（`81.3ms` / mAP50 `86.5%`）、Neo4j 动态信用图谱与原文引用 RAG |
| 🗺️ [**PipePulse-GIS**](https://github.com/Jensen-Yang-CN/PipePulse-GIS) <sub>🥇 国三</sub> | `Vue 3` `Cesium` `Spring Boot` `Netty` | **脉安云图**：尾矿输送管道渗漏在线监测与三维 GIS 运维系统（已脱敏，受理发明专利 1 项），支持 WebSocket 实时告警与 Modbus 模拟联调 |
| 🚢 [**Project_2-3**](https://github.com/Jensen-Yang-CN/Project_2-3) | `C++` `Qt` `PCL` `Eigen` `OpenCV` | 无人船多传感器感知与 DLO SLAM 系统：PCAP 回放、泊位检测、ENU 建图与 UDP `0xFB/0xFC` 实时投递 |
| 📚 [**RAG**](https://github.com/Jensen-Yang-CN/RAG) | `Python` `BM25` `BGE` `RRF` | 中文法律知识库（55,348 条法条 / 309 测试题），基于 `Milvus Lite` 实现混合检索统一评测 |
| 💬 [**yunliuAgent**](https://github.com/Jensen-Yang-CN/yunliuAgent) | `Python` `Vue` `YOLO` `VLM` | 将传统视频检测升级为对话式 AI 智能体，支持在线/离线双模降级与思维链可视化 |

<details>
<summary>📦 更多项目与实验（4 个仓库）</summary>

<br />

- 📈 [**Vital_Traffic_Flow_in_Optics_Valley**](https://github.com/Jensen-Yang-CN/Vital_Traffic_Flow_in_Optics_Valley) (`Python` / `T-GCN`) — 武汉光谷核心区路网微循环韧性评估与级联失效推演（统计建模校赛一等奖）。
- 🏥 [**DRG-DIP**](https://github.com/Jensen-Yang-CN/DRG-DIP) (`Python` / `JavaScript`) — 全国版 CHS-DIP 3.0 与 CHS-DRG 3.0 单病例规则分组与判断路径演示。
- 🏗️ [**OnlyThis**](https://github.com/Jensen-Yang-CN/OnlyThis) (`Vue` / `Node.js` / `MySQL` / `DeepSeek`) — 智能建造工程 AI 微信小程序（施工日志安全审核 + 在线题库）。
- 🌾 [**AI_Help_Farmers**](https://github.com/Jensen-Yang-CN/AI_Help_Farmers) (`uni-app` / `Express` / `MySQL`) — 青禾共耕助农小程序（AI 果蔬识别 + 问答 + 产地直供）。

</details>

---

### 🎓 教育背景与荣誉奖项

- 📘 **武汉工程大学** · 计算机应用技术（硕士） &nbsp;`2025.09 – 2028.06`  
  一等学业奖学金（**学硕综测第 1**） · 2025 届优秀研究生 · 学位课均分 **`91.1 / 100`**（算法分析与设计 `97` · 图像分析与识别 `94` · 软件工程方法学 `93` · 计算机视觉 `90` · 人工智能新技术应用 `89`）
- 💻 **武汉工程大学** · 软件工程（学士） &nbsp;`2021.09 – 2025.06`

<details>
<summary>🏆 查看竞赛、专利与荣誉明细</summary>

<br />

- 🥇 **国家级总决赛三等奖 × 2**
  - 第八届全球校园人工智能算法精英大赛（AI+软件创新）· **全国总决赛三等奖**（单人，`2026.12`，省赛二等奖晋级）
  - 第十四届全国大学生数字媒体科技作品及创意竞赛（《脉安云图》）· **全国总决赛三等奖**（第一顺位，`2026.12`）
- 🥈 **省级及区域赛**
  - 第十六届全国大学生电子商务“创新、创意及创业”挑战赛（三创赛）· **湖北省二等奖**（队长，`2026.07`）
  - 第二十八届中国机器人及人工智能大赛（人工智能创新赛）· **湖北省三等奖**（第一顺位，`2026.06`）
  - 第十七届蓝桥杯全国大学生软件和信息技术大赛（C/C++ 研究生组）· **湖北赛区三等奖**（`2026.05`）
  - 中国高校计算机大赛 · 微信小程序应用开发赛（《旧医速记》）· **东北赛区二等奖**（本科，`2022`）
- 🏅 **专项 / 校级与专利**
  - 团体程序设计天梯赛 · 普及赛 · **三等奖**（个人证书，`2026.03`）
  - 2025 年全国大学生统计科学与算法编程挑战赛（研究生组算法赛道）· **优秀奖**（`2025.10`）
  - 全国大学生统计建模大赛（2026）· **校赛一等奖**（负责人，《数治光谷》，`2026.05`）
  - 发明专利受理 **1 项**（矿浆输送管道法兰盘渗漏检测方法及系统，`2026.05`）

</details>

---

### 🧰 技术栈

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,cpp,kotlin,java,js,vue,pytorch,opencv,fastapi,spring,nodejs,mysql,redis,docker,qt,git&perline=8" alt="Tech Stack Icons" />
</p>

| 领域 | 常用技术与工具 |
| :--- | :--- |
| ⚡ **推理与模型服务** | `vLLM` · `PyTorch BF16` · `FastAPI` · `asyncio` · `Docker / K8s` · `RTF / Latency Profiling` |
| 🧬 **后训练、蒸馏与评测** | `LoRA` · `知识蒸馏` · `GGUF / Q4_K_M` · `MinHash / 子模覆盖` · `CLIP / SigLIP` · `BGE-M3` · `Reranker` |
| 🤖 **Agent 与检索系统** | `Qwen3` · `Dify` · `Function Calling` · `JSON Schema` · `BM25` · `RRF` · `Milvus Lite` · `Neo4j` |
| ⚙️ **视觉与工程开发** | `Python` · `C++` · `Kotlin` · `Java` · `Vue 3` · `YOLOv8 / v11` · `PCL / Eigen / SLAM` · `Spring Boot` · `Netty` |

---

<p align="center"><sub>📫 欢迎交流合作：<a href="mailto:1719369817@qq.com">1719369817@qq.com</a> &nbsp;·&nbsp; <a href="https://github.com/Jensen-Yang-CN?tab=repositories">查看全部仓库 &rarr;</a></sub></p>
