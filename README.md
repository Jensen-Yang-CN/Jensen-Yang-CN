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

### 🏢 实习经历 · 北京大学武汉人工智能研究院

> **算法实习生** &nbsp;·&nbsp; `2026.08 – 至今` &nbsp;·&nbsp; 武汉

目前在 **北京大学武汉人工智能研究院** 参与大模型工作流落地、多模态检测与推理部署相关工作，主要方向包括：

- 🏥 **医疗大模型工作流（Dify + vLLM + RAG）**：重构多轮智能导诊对话流（替代原生高开销分类器，合并院区/科室提取，引入 `BGE-M3` + `Reranker` 并支持中英文实时切换）；并将《湖北省病历书写规范（2025 版）》拆解为可复用的模块化 JSON Schema，配合并发提取与防幻觉空值裁剪。
- 🌊 **LLM 驱动的自治调参与多模态视觉**：面向航道病害检测搭建「读实验记忆 → 提假设 → 改配置 → 训练评测 → 双门控裁决 / Git 回滚」的 `AutoResearch` 闭环，并开展 `CLIP / SigLIP` 逐框图文匹配微调与对比评测。
- 🎙️ **语音大模型部署与推理调优**：在 `NVIDIA B200` 上基于 `FastAPI / Pydantic`、`asyncio` 限流与 `Docker` 完成 `IndexTTS-2.5` 零样本语音克隆服务化部署，使用 `BF16` 压测定位单卡串行瓶颈并优化 Flow Matching（CFM）采样步数。

---

### 🎓 教育背景与荣誉奖项

- 📘 **武汉工程大学** · 计算机应用技术（硕士） &nbsp;`2025.09 – 2028.06`  
  一等学业奖学金（**学硕综测第 1**） · 2025 届优秀研究生 · 学位课均分 **`91.1 / 100`**（算法分析与设计 `97` · 图像分析与识别 `94` · 软件工程方法学 `93` · 计算机视觉 `90` · 人工智能新技术应用 `89`）
- 💻 **武汉工程大学** · 软件工程（学士） &nbsp;`2021.09 – 2025.06`

#### 🏆 主要竞赛、专利与荣誉

- 🥇 **国家级总决赛三等奖 × 2**
  - 第八届全球校园人工智能算法精英大赛（AI+软件创新）· **全国总决赛三等奖**（单人，`2026.12`，省赛二等奖晋级）
  - 第十四届全国大学生数字媒体科技作品及创意竞赛（《脉安云图》）· **全国总决赛三等奖**（第一顺位，`2026.12`）
- 🥈 **省级及区域赛**
  - 第十六届全国大学生电子商务“创新、创意及创业”挑战赛（三创赛）· **湖北省二等奖**（队长，`2026.07`）
  - 第二十八届中国机器人及人工智能大赛（人工智能创新赛）· **湖北省三等奖**（第一顺位，`2026.06`）
  - 第十七届蓝桥杯全国大学生软件和信息技术大赛（C/C++ 研究生组）· **湖北赛区三等奖**（`2026.05`）
  - 中国高校计算机大赛 · 微信小程序应用开发赛（《旧医速记》）· **东北赛区二等奖**（本科，`2022`）
- 🏅 **专项 / 校级竞赛**
  - 团体程序设计天梯赛 · 普及赛 · **三等奖**（个人证书，`2026.03`）
  - 2025 年全国大学生统计科学与算法编程挑战赛（研究生组算法赛道）· **优秀奖**（`2025.10`）
  - 全国大学生统计建模大赛（2026）· **校赛一等奖**（负责人，《数治光谷》，`2026.05`）
- 📄 **专利与荣誉**：发明专利受理 **1 项**（矿浆输送管道法兰盘渗漏检测方法及系统，`2026.05`） · 2025–2026 年度优秀共青团员 · 2025 光谷马拉松志愿者

---

### 🚀 精选项目经历

<table>
  <tr>
    <td width="50%" valign="top">
      <p><b>🏥 <a href="https://github.com/Jensen-Yang-CN/Dify-Medical-chatflow">Dify-Medical-chatflow</a></b><br />
      <sub>Dify &middot; Qwen3.8-27B &middot; Qwen3-Omni-30B &middot; BGE-M3</sub></p>
      <p>低延迟医院智能导诊与多轮问诊对话流（44 节点 / 50 连线）。</p>
      <ul>
        <li>以极简低温度路由与“院区|科室”二合一提取替代原生分类器，预处理 <b>2,526 &rarr; 625 tokens（&minus;75.3%）</b></li>
        <li>端到端耗时 <b>5.86s &rarr; 3.17s</b>（峰值提速 3.8&times;），子科室完整召回</li>
        <li>解除多轮话题死锁，支持三轮分支问诊与中英文实时切换</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <p><b>📋 <a href="https://github.com/Jensen-Yang-CN/Dify-modular-emr-workflow">Dify-modular-emr-workflow</a></b><br />
      <sub>Dify &middot; vLLM &middot; JSON Schema &middot; 并行抽取</sub></p>
      <p>面向临床规范的模块化电子病历结构化生成工作流。</p>
      <ul>
        <li>抽象为 <b>19 个可复用模块</b>（9 通用 + 10 专科，726 校验节点）</li>
        <li>解决平台 80k 字符上限与跨科室字段污染，最大单模块体积 <b>&minus;43.3%</b></li>
        <li><code>vLLM</code> 5 路并行迭代 + 递归空值裁剪，稀疏病例耗时 <b>4.19s（&minus;57.8%）</b></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><b>📱 <a href="https://github.com/Jensen-Yang-CN/Mova-AI">Mova-AI</a></b> &nbsp;<sub>🥇 国赛三等奖</sub><br />
      <sub>Kotlin &middot; Compose &middot; FastAPI &middot; Qwen3-0.6B LoRA</sub></p>
      <p>端云协同移动 AI 助手，完整跑通蒸馏数据工程、后训练与真机端侧推理。</p>
      <ul>
        <li>双教师标注 + MinHash 去重（14.7%）+ 子模覆盖（+18.4%），构建 5,500 / 500 数据集</li>
        <li>两轮 LoRA 微调（参数 1.665%），JSON 合法率 <b>86.8% &rarr; 100%</b>（scene 99.6% / intent 97.0% / 槽位 F1 96.3%）</li>
        <li><code>Q4_K_M</code> 量化至 <b>397 MB</b> 跑通 Android JNI 真机推理 + BM25 引用校验知识库</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <p><b>🌊 <a href="https://github.com/Jensen-Yang-CN/Waterway-Bureau">Waterway-Bureau</a></b> &amp; <b><a href="https://github.com/Jensen-Yang-CN/Siglip">Siglip</a></b><br />
      <sub>PyTorch &middot; YOLO &middot; AutoResearch &middot; CLIP / SigLIP</sub></p>
      <p>航道水工结构四类病害检测、自治调参框架与逐框图文匹配微调。</p>
      <ul>
        <li>内置参数白名单、单变量拦截与双门控回滚，完成 <b>113 轮无人值守实验</b></li>
        <li>代理集 <code>0.0906&rarr;0.1415</code>（<code>yolov26s</code>），测试集 <code>0.1157&rarr;0.1545</code>（<code>yolov8n</code>）；788 张均衡重训 mAP50-95 达 <b>0.673（+0.081）</b></li>
        <li>纯代码脱敏开源，配套 <code>Siglip</code> 零样本与微调全对比基准</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><b>🛡️ <a href="https://github.com/Jensen-Yang-CN/ClothingInspection">ClothingInspection</a></b> &amp; <b><a href="https://github.com/Jensen-Yang-CN/Paper">Paper</a></b> &nbsp;<sub>🥈 省二等奖</sub><br />
      <sub>Qwen3.6 &middot; YOLOv11 &middot; Neo4j &middot; Vue 3 &middot; FastAPI</sub></p>
      <p>C-Guard 服装电商多模态风控系统（第十六届“三创赛”省二等奖，队长）。</p>
      <ul>
        <li>Function Calling 多工具编排（4 级意图 + 5 层防幻觉），服务 <b>1,207 次对话</b>、均调 4.4 工具</li>
        <li><code>YOLOv11</code> 六版迭代，单次推理 <b>81.3ms</b>（mAP50 86.5%）</li>
        <li>Neo4j 五维信用图谱 + 通义万象 2.5 Turbo / SHA-256 防伪 + 双知识库原文引用 RAG</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <p><b>🎙️ <a href="https://github.com/Jensen-Yang-CN/IndexTTS_2.5">IndexTTS_2.5</a></b><br />
      <sub>FastAPI &middot; PyTorch BF16 &middot; NVIDIA B200 &middot; Docker</sub></p>
      <p>零样本语音克隆模型的工程化部署与单卡性能实测调优。</p>
      <ul>
        <li>实现 <b>8 个</b>合成与音色管理 REST 接口，配合 <code>asyncio</code> 限流与容器化部署</li>
        <li>BF16 推理（峰值显存 7.7 GB），压测定位单卡串行瓶颈并明确扩容边界</li>
        <li>CFM 采样步数 <b>25 &rarr; 10</b>，单路 RTF <b>0.50 &rarr; 0.42</b>（提速 16%&ndash;24%）</li>
      </ul>
    </td>
  </tr>
</table>

#### 🔧 工程系统与全栈项目

| 项目 | 技术栈 | 简介 |
| :--- | :--- | :--- |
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

### 🧰 技术栈

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,cpp,kotlin,java,js,vue,pytorch,opencv,fastapi,spring,nodejs,mysql,redis,docker,qt,git&perline=8" alt="Tech Stack Icons" />
</p>

| 领域 | 常用技术与工具 |
| :--- | :--- |
| 🤖 **大模型与 Agent** | `Qwen3` · `vLLM` · `Dify` · `Function Calling` · `JSON Schema` · `防幻觉约束` · `Prompt Engineering` |
| 🧬 **后训练与检索** | `LoRA` · `知识蒸馏` · `GGUF / Q4_K_M` · `JNI` · `BGE-M3` · `Reranker` · `BM25` · `RRF` · `Milvus Lite` |
| 👁️ **视觉与多模态** | `PyTorch` · `YOLOv8 / YOLOv11` · `CLIP / SigLIP` · `OpenCV` · `PCL / Eigen / SLAM` · `IndexTTS-2.5` |
| ⚙️ **软件与全栈开发** | `Python` · `C++` · `Kotlin` · `Java` · `Vue 3` · `Cesium` · `FastAPI` · `Spring Boot` · `Netty` · `Neo4j` · `Docker` |

---

<p align="center"><sub>📫 欢迎交流合作：<a href="mailto:1719369817@qq.com">1719369817@qq.com</a> &nbsp;·&nbsp; <a href="https://github.com/Jensen-Yang-CN?tab=repositories">查看全部仓库 &rarr;</a></sub></p>
