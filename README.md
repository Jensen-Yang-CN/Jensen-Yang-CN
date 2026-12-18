<!-- Custom Animated AI Lab Hero Banner -->
<div align="center">
  <img src="./assets/hero-banner.svg" alt="Jensen Yang AI Lab Hero Banner" width="100%" />
</div>

<br/>

<!-- Custom Animated Terminal Identity Card -->
<div align="center">
  <img src="./assets/whoami-terminal.svg" alt="Jensen Yang Terminal Profile" width="100%" />
</div>

<!-- Custom Animated Research & Engineering KPI HUD -->
<div align="center">
  <img src="./assets/impact-hud.svg" alt="Jensen Yang Core Metrics HUD" width="100%" />
</div>

<br/>

<!-- Contact & Affiliation Bar (No Follow / Profile Views) -->
<div align="center">
  <a href="mailto:1719369817@qq.com">
    <img src="https://img.shields.io/badge/Email-1719369817%40qq.com-0EA5E9?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <img src="https://img.shields.io/badge/PKU--WIAI-Algorithm%20Intern-8B5CF6?style=for-the-badge&logo=openai&logoColor=white" alt="PKU-WIAI" />
  <img src="https://img.shields.io/badge/WIT-M.S.%20Rank%20%231%20(91.1)-10B981?style=for-the-badge&logo=academia&logoColor=white" alt="WIT" />
  <img src="https://img.shields.io/badge/Wuhan-China-EC4899?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location" />
</div>

<br/>

<!-- GitHub Stats & Most Used Languages + Streak -->
<div align="center">
  <img height="170em" src="https://github-readme-stats.vercel.app/api?username=Jensen-Yang-CN&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" alt="Jensen's GitHub Stats" />
  <img height="170em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Jensen-Yang-CN&layout=compact&langs_count=8&theme=tokyonight&hide_border=true" alt="Top Languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=Jensen-Yang-CN&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
</div>

<!-- 启用 Snake 工作流并跑通一次 Actions 生成 output 分支后，可取消下方注释开启贪吃蛇动画：
<div align="center">
  <img src="https://raw.githubusercontent.com/Jensen-Yang-CN/Jensen-Yang-CN/output/github-contribution-grid-snake-dark.svg" alt="Contribution Snake" width="96%" />
</div>
-->

---

## 🛠️ Tech Stack & AI Arsenal

<div align="center">
  <img src="https://skillicons.dev/icons?i=py,cpp,kotlin,js,vue,pytorch,opencv,fastapi,nodejs,mysql,docker,git,linux,qt,androidstudio&perline=8" alt="Tech Stack Icons" />
</div>

<br/>

<div align="center">
  <img src="https://img.shields.io/badge/YOLOv8%20%2F%20YOLOv11-00FFFF?style=flat-square&logo=yolo&logoColor=black" />
  <img src="https://img.shields.io/badge/CLIP%20%2F%20SigLIP-FF6F00?style=flat-square&logo=huggingface&logoColor=white" />
  <img src="https://img.shields.io/badge/Qwen3%20%2F%20LoRA%20%2F%20Q4__K__M-6366F1?style=flat-square" />
  <img src="https://img.shields.io/badge/vLLM%20%2F%20Dify-0EA5E9?style=flat-square" />
  <img src="https://img.shields.io/badge/RAG%20%C2%B7%20Milvus%20%C2%B7%20BM25%20%C2%B7%20RRF-10B981?style=flat-square" />
  <img src="https://img.shields.io/badge/Neo4j%20Knowledge%20Graph-008CC1?style=flat-square&logo=neo4j&logoColor=white" />
  <img src="https://img.shields.io/badge/IndexTTS--2.5%20(BF16%20%2F%20CFM)-EC4899?style=flat-square" />
  <img src="https://img.shields.io/badge/PCL%20%C2%B7%20Eigen%20%C2%B7%20SLAM-F59E0B?style=flat-square" />
</div>

---

## 🏢 Internship · 北京大学武汉人工智能研究院 (PKU-WIAI)

> **算法实习生（Algorithm Intern）** · `2026.08 - Present` · Wuhan, China

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🌊 航道病害检测 & LLM AutoResearch 自治调参</h4>
      <ul>
        <li>构建 <b>「读实验记忆 → 提假设 → 改训练配置 → 训练评测 → 门控裁决与 Git 回滚」</b> 闭环，让大模型依据上轮反馈动态决策 YOLO 超参。</li>
        <li>设计参数白名单、单变量硬拦截、参数族黑名单与双重门控（<code>mAP50-95 增益 ≥ 0.005</code> 且 <code>单类 AP50 跌幅 ≤ 0.05</code>）。</li>
        <li><b>113 轮无人值守实验</b>：<code>yolov26s</code> 代理集 mAP50-95 <code>0.0906 → 0.1415</code>，<code>yolov8n</code> 独立测试集 <code>0.1157 → 0.1545</code>；结合 788 张正负样本重训达 <b>mAP50 <code>0.909</code> / mAP50-95 <code>0.673</code>（+0.081）</b>。</li>
        <li>落地 <b>CLIP / SigLIP</b> 逐框图文匹配与微调（4 类水工缺陷 + 背景拒识）。</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🏥 医疗智能体（Dify + vLLM + RAG）& 病历规范生成</h4>
      <ul>
        <li><b>医院智能导诊重构</b>：多层原生分类器扁平化为六路路由 + 极简 Prompt 低温度 LLM 二合一提取，预处理 Token 降 <b><code>75.3%</code></b>，响应 <b><code>5.86s → 3.17s</code>（峰值提速 3.8×）</b>。</li>
        <li>设计多轮指代消解与“追问-诊断”分支状态机，支持中英文实时切换，子科室 RAG 实现 <b><code>100%</code> 完整召回</b>并集成天气 API。</li>
        <li><b>标准化病历生成工作流</b>：对齐《湖北省病历书写规范（2025版）》11 个一级字段，升级为<b>“5 节点并行 + 代码全量补齐”</b>架构（成人/儿童/新生儿 3 支路合流 <b>23 节点 36 连线</b>），成人常态耗时压降至 <b><code>6.924s</code></b>。</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <h4>🎙️ NVIDIA B200 上 IndexTTS-2.5 零样本语音克隆部署与加速</h4>
      <ul>
        <li><b>应用侧</b>：基于 <code>FastAPI / Pydantic</code> 实现 8 个语音合成与音色管理接口，配合 <code>asyncio</code> 并发限流与 Docker / K8s 容器化部署。</li>
        <li><b>算法侧</b>：PyTorch <code>BF16</code> 推理（峰值显存 <code>7.7GB</code>），压测定位单卡串行瓶颈，将 Flow Matching (CFM) 步数由 <code>25 → 10</code>，单路 RTF 由 <b><code>0.50 → 0.42</code>（提速 16%~24%）</b>。</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🚀 Featured Projects & Open-Source Repositories

| Project | Stack | Key Highlights & Metrics |
| :--- | :--- | :--- |
| [**Mova-AI**](https://github.com/Jensen-Yang-CN/Mova-AI) 🏆 | `Kotlin` `Compose` `FastAPI` `Qwen3-0.6B` `LoRA` | **第八届全球校园 AI 算法精英大赛全国三等奖** · 双教师标注 + MinHash 去重（14.7%）+ 子模覆盖（+18.4%）构造 5500/500 数据集；LoRA 微调后 JSON 合法率 `86.8% → 100%`（scene `99.6%` / intent `97.0%` / 槽位 F1 `96.3%`）；`Q4_K_M` 量化至 **397MB** 跑通 JNI 端侧真机推理 |
| [**ClothingInspection**](https://github.com/Jensen-Yang-CN/ClothingInspection) / [**Paper**](https://github.com/Jensen-Yang-CN/Paper) 🏆 | `YOLOv11` `Qwen3.6` `Neo4j` `Vue3` `FastAPI` | **第十六届全国大学生电子商务“三创赛”省二等奖** · C-Guard 数智鉴衣官：YOLOv11 微痕检测（`81.3ms`, mAP50 `86.5%`）+ Neo4j 五维动态信用图谱 + 通义万象 2.5 Turbo 与 SHA-256 防伪母版 + 双知识库防幻觉 RAG（服务 `1207` 次对话，平均调度 `4.4` 工具） |
| [**Waterway-Bureau**](https://github.com/Jensen-Yang-CN/Waterway-Bureau) | `PyTorch` `YOLO` `AutoResearch` `LLM` | 水工结构四类病害检测与单卡 LLM 自治调参框架（113 轮实验双门控防注水，代码/数据集/权重/实验日志全开源复现） |
| [**Siglip**](https://github.com/Jensen-Yang-CN/Siglip) | `CLIP` `SigLIP` `Transformers` `vLLM` | YOLO 找框 → SigLIP 逐框判类，含零样本 / 提示词 / 裁剪 / 整图 / 混合全对比评测与微调管线 |
| [**IndexTTS_2.5**](https://github.com/Jensen-Yang-CN/IndexTTS_2.5) | `FastAPI` `PyTorch BF16` `B200` `Docker` | 零样本语音克隆可部署服务与 B200 实测调优（CFM 步数 `25→10`，RTF `0.42`） |
| [**Project_2-3**](https://github.com/Jensen-Yang-CN/Project_2-3) | `C++` `Qt` `PCL` `Eigen` `OpenCV` | 无人船多传感器感知与 SLAM 系统（PCAP 回放、雷达点云可视化、泊位检测、ENU 建图与 UDP `0xFB/0xFC` 实时投递） |
| [**Vital_Traffic_Flow_in_Optics_Valley**](https://github.com/Jensen-Yang-CN/Vital_Traffic_Flow_in_Optics_Valley) | `Python` `T-GCN` `ST-GNN` | 基于时空图神经网络的武汉光谷核心区路网微循环韧性评估与级联失效推演 |
| [**RAG**](https://github.com/Jensen-Yang-CN/RAG) | `Python` `Milvus Lite` `BGE` `BM25` `RRF` | 中文法律 RAG 系统（STARD / LeCoQA），支持 BM25 + BGE 向量 + RRF 混合检索与统一评测 |

<details>
<summary><b>📦 More Full-Stack, Healthcare & Agent Projects (Click to Expand)</b></summary>

<br/>

- [**yunliuAgent**](https://github.com/Jensen-Yang-CN/yunliuAgent) (`Python`)：将传统视频检测系统升级为具备自然语言交互与自主决策能力的 AI 智能体平台（工具抽象层 + 双模推理 + 对话前端）。
- [**DRG-DIP**](https://github.com/Jensen-Yang-CN/DRG-DIP) (`JavaScript`)：全国版 CHS-DIP 3.0 与 CHS-DRG 3.0 单病例分组演示（MDC → ADRG → DRG、CC/MCC 排除与费用规则路径）。
- [**OnlyThis**](https://github.com/Jensen-Yang-CN/OnlyThis) (`Vue` / `Node.js` / `MySQL` / `DeepSeek`)：中国研究生智能建造创新大赛工程 AI 微信小程序（施工日志安全智能审核 + 备考题库）。
- [**AI_Help_Farmers**](https://github.com/Jensen-Yang-CN/AI_Help_Farmers) (`uni-app` / `Express` / `MySQL`)：青禾共耕助农小程序（AI 果蔬识别 + 乡亲问答 + 产地直供商城 + 价格对比）。

</details>

---

## 🏆 Honors, Awards & Education

<div align="center">

| 🎓 Education | 🏅 Academic Highlights |
| :--- | :--- |
| **武汉工程大学** · 计算机应用技术（硕士）<br/>`2025.09 - 2028.06` | 一等学业奖学金（**学硕综测排名第 1**）· 2025 届优秀研究生<br/>学位课均分 **`91.1 / 100`**（算法分析与设计 `97` · 图像分析与识别 `94` · 软件工程方法学 `93` · 计算机视觉 `90`） |
| **武汉工程大学** · 软件工程（学士）<br/>`2021.09 - 2025.06` | 奠定扎实的软件工程全栈架构与算法竞赛基础 |

</div>

<div align="center">
  <img src="https://img.shields.io/badge/团队程序设计天梯赛-全国三等奖-F59E0B?style=for-the-badge" />
  <img src="https://img.shields.io/badge/全球校园AI算法精英大赛-全国三等奖-EF4444?style=for-the-badge" />
  <img src="https://img.shields.io/badge/全国大学生数字媒体科技作品竞赛-全国三等奖-8B5CF6?style=for-the-badge" />
  <br/>
  <img src="https://img.shields.io/badge/全国电子商务“三创赛”AI电商-省级二等奖-10B981?style=for-the-badge" />
  <img src="https://img.shields.io/badge/机器人及人工智能大赛-省级三等奖-3B82F6?style=for-the-badge" />
  <img src="https://img.shields.io/badge/蓝桥杯程序设计大赛-省级三等奖-06B6D4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/统计建模大赛-校赛一等奖-6366F1?style=for-the-badge" />
</div>

---

<!-- Footer Wave -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:06B6D4,55:1E3A8A,100:0F172A&height=110&section=footer&text=Thanks%20for%20visiting!%20%E2%9A%A1%20Crafted%20by%20Jensen%20Yang&fontSize=15&fontColor=E2E8F0&fontAlignY=70" width="100%" />
</div>
