---
permalink: /
title: "关于我 (About Me)"
excerpt: "Bo Chen's Personal Website"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
xinzhiyi_screens:
  - file: overview.png
    caption: 全域态势 · 系统负荷与新能源出力
    alt: 全国气象预警地图及四川电网负荷、风电和光伏出力曲线
  - file: price-forecast.png
    caption: 预测中心 · 电价预测与实测对比
    alt: 四川实时出清电价、预测中位数和分位区间
  - file: trading.png
    caption: 市场交易 · 分时敞口与市场价格
    alt: 月内滚动交易的分时敞口、成交均价与价格预测区间
  - file: energy-topology.png
    caption: 能源空间拓扑 · 电网与输电通道
    alt: 四川主网的跨区输电通道、500 千伏骨干网与气象预警图层
---

👋 你好！我是 **陈波 (Bo Chen)**。

我在 **协鑫集团 (GCL Group)** 子公司担任 **机器学习工程师**，专注于电力市场预测和虚拟电厂调度。目前担任[「鑫智弈」电力交易平台](#xinzhiyi)的产品经理和[广元市虚拟电厂](#guangyuan-vpp)的算法负责人。

[下载中文简历（PDF）]({{ '/files/简历-陈波-2026.pdf' | relative_url }}) · [English CV]({{ '/cv/' | relative_url }})

## 💼 工作经历 (Work Experience)

### 2025 - 至今 | 机器学习工程师 | 协鑫集团子公司

在协鑫集团，我深度参与了能源数字化与智能化的核心项目，主要职责与成果包括：

*   **⚡ 能源优化调度算法**：
    *   设计并落地了针对源网荷储协同的优化调度策略，提升了系统的经济性与稳定性。
    *   开发了 **虚拟电厂 (VPP)** 相关的调度算法，实现对分布式能源的高效聚合与响应。
*   **📈 时间序列预测**：
    *   研发了高精度的 **电力负荷预测** 模型，支持短期与超短期调度需求。
    *   实现了 **新能源发电功率预测**（光伏、风电），有效降低了新能源波动对电网的冲击。
*   **🤖 AI 应用开发**：
    *   **ChatData 平台**：主导开发了基于大模型的智能数据交互平台，支持自然语言查询与分析业务数据。
    *   **智能会议助手**：开发会议语音识别与纪要生成工具，提升团队协作效率。
    *   **数据分析工具**：构建自动化数据分析流水线，挖掘能源数据的深层价值。

### 2024 - 2025 | 算法工程师 | 新加坡天合光能国际研究中心

在此期间，我主要负责能源数据的处理与优化算法的评估工作：

*   **📊 需求分析与数据工程**：
    *   进行行业技术洞察，结合业务需求确定模型开发方向。
    *   负责澳洲区域光伏、风电、负荷及电价数据的收集与处理，搭建云服务器完成数据传输测试。
    *   构建跨平台 (Windows/Linux) 数据处理流水线，支持机器学习模型的高效训练。
*   **🧮 优化算法与建模**：
    *   评估多种优化求解器 (Cplex, Gurobi, SCIP, GLPK) 在 Python/Julia 环境下的性能表现。
    *   基于 **Pyomo** 框架搭建优化求解模型，为储能系统调度提供科学的决策支持。

## 🚀 代表产品与项目 (Selected Products & Projects)

### 鑫智弈-电力交易平台 | 产品经理
{: #xinzhiyi .product-title}

*   梳理行情研判、交易申报和成交复盘的业务流程，设计交互并输出**产品原型**。
*   开发**预测中心、市场交易、复盘中心和能源空间拓扑**等业务页面，方便交易员对比电价预测区间与实际出清价、查看分时敞口和输电通道分布。

<div class="product-gallery">
  {% for screen in page.xinzhiyi_screens %}
  {% assign src = '/images/products/xinzhiyi/' | append: screen.file | relative_url %}
  <figure>
    <a href="{{ src }}" aria-label="查看原图：{{ screen.caption }}">
      <img src="{{ src }}" alt="{{ screen.alt }}" width="2550" height="1233" loading="lazy">
    </a>
    <figcaption>{{ screen.caption }}</figcaption>
  </figure>
  {% endfor %}
</div>

### 广元市虚拟电厂 | 算法负责人
{: #guangyuan-vpp .product-title}

牵头开发**预测、调度控制和报量报价**三类算法，覆盖广元市 **20 多座充电站**及其他柔性资源，支持虚拟电厂制定调度计划、确定申报电量和报价。

### 福建省某虚拟电厂平台 | 产品经理 & 算法负责人

*   **从零到一交付**：负责平台的产品规划、需求拆解、架构设计、开发协同、测试验收与生产部署，推动虚拟电厂平台从概念走向真实业务运行。
*   **平台对接与数据闭环**：完成交易中心开放平台、负管中心物联管理平台的系统对接，打通资源接入、数据处理、状态监测与可视化展示链路。
*   **业务场景落地**：实现真实可用的虚拟电厂需求响应与现货交易能力，支撑聚合资源参与电力市场业务。
*   **时序预测体系**：负责电力市场日前/实时双市场价格预测、风电与光伏等新能源预测、代理用户负荷预测等任务的算法选型、特征与模型优化、接口封装及工程化部署。
*   **国产化部署**：完成算法服务在信创服务器上的适配、封装与部署，保障模型能力在真实生产环境中的稳定运行。

**关键词**：虚拟电厂（VPP）｜需求响应｜现货交易｜电力市场预测｜风电/光伏预测｜负荷预测｜信创部署

## 🏆 竞赛获奖 (Awards)

*   **团体二等奖**（队长）｜“数擎杯”上海数据开发利用与安全治理职工职业技能竞赛（上海数据集团联合承办）
*   **省级三等奖**（队长）｜“数据要素×”大赛四川分赛

## 🎓 教育背景 (Education)

*   **2023 - 2024** · **新加坡国立大学 (National University of Singapore)**
    *   硕士 (Master of Science) · 能源系统 (Energy Systems) · 可再生能源、能源系统 (Renewable Energy, Energy Systems)
*   **2018 - 2022** · **上海交通大学 (Shanghai Jiao Tong University)**
    *   学士 (Bachelor of Engineering) · 生物医学工程 (Biomedical Engineering) · 2021 年转入 **智慧能源创新学院 (College of Smart Energy)**

## 🔬 科研经历 (Research Experience)

### 2021 - 2024 | 光伏发电功率时间序列预测研究 | 上海交通大学智慧能源创新学院 (刘祖明课题组)
在此期间，我专注于光伏发电功率的高精度预测算法研究，主要成果包括：
*   提出了一种新型的时空关系融合网络 (Spatiotemporal Relation Fused Network)，显著提升了光伏功率预测的准确性。
*   研究成果发表于能源与AI领域知名期刊 **《Energy and AI》**。
*   **大论文题目**：*A novel spatiotemporal relation fused network for solar photovoltaic power forecasting*。
*   多次参与国际会议（EPEE, IET 等），进行口头报告或发表会议论文。

## 📜 学术成果 (Publications)

1.  **A novel spatiotemporal relation fused network for solar photovoltaic power forecasting**
    *   Z Liu, S Li, J Ding, Y Zheng, **B Chen**（第一通讯作者；导师为一作）, Y He
    *   *Energy and AI*, 100676, **2026**
2.  **A novel spatiotemporal relation fused network for solar photovoltaic power prediction**
    *   L Tang, **B Chen**, Z Liu
    *   *IET Conference Proceedings CP934*, 2025 (26), 107-111, **2025**
3.  **High-resolution Photovoltaic Power Prediction based on Dynamic Time Constants Residual Recurrent Neural Network**
    *   **B Chen**, H Jiang, Y Sheng
    *   *2024 4th International Conference on Energy, Power and Electrical Engineering (EPEE)*, **2024**
4.  **Optimal Transition Pathway of Power Systems for Guangdong-Hongkong-Macau Region in China**
    *   Y Zhao, L Tang, **B Chen**, Z Liu
    *   *Energy*, 2965, **2024**

## 💡 发明专利与软著 (Patents & Copyrights)

### 发明专利 (Patents)
1.  **一种基于时间维度的电力价格预测方法、装置、设备及存储介质**
    *   公开号：CN121120113A
2.  **一种光伏发电功率预测方法及系统**
    *   公开号：CN120069194A
3.  **融合时空关系的太阳能光伏发电功率预测方法**
    *   公开号：CN118569423A
4.  **超参数自优化及结构自调整的超短期光伏输出预测方法**
    *   公开号：CN117454934A

### 2026 年新增发明专利（实质审查阶段）
1.  **一种电力负荷预测方法、装置、设备及介质**
    *   申请号：202610298514.2
    *   申请人：公司
    *   发明人：陈波、张俊、蒋先峰（第一发明人：陈波）
    *   状态：实质审查阶段
2.  **一种虚拟电厂资源调度方法、装置、设备及存储介质**
    *   申请号：202610858814.1
    *   申请人：公司
    *   发明人：陈波、张俊、蒋先峰（第一发明人：陈波）
    *   状态：实质审查阶段
3.  **一种充电站柔性负荷调度方法、装置、设备及介质**
    *   申请号：202610864467.3
    *   申请人：公司
    *   发明人：陈波、张俊、蒋先峰（第一发明人：陈波）
    *   状态：实质审查阶段

### 软件著作权 (Software Copyrights)
*   持有若干项软件著作权 (Several Software Copyrights)。

## 💻 开源项目与技术博客 (Open Source & Blog)

我热衷于技术分享与开源社区，以下是我的部分精选项目与文章：

### 🛠️ 精选开源项目 (GitHub)
*   **[Virtual-power-plants (虚拟电厂调度优化系统)](https://github.com/2308087369/Virtual-power-plants)**
    *   一个专注于虚拟电厂优化调度的开源项目。
    *   **核心功能**：包含负荷、光伏、风电数据的生成模块，以及基于优化算法的系统调度求解器。
    *   **技术栈**：Python, Optimization Modeling, Data Generation.

### 📝 技术博客 (CSDN)
我的 CSDN 博客 (**[qq_43743777](https://blog.csdn.net/qq_43743777)**) 主要涵盖以下主题：
*   **强化学习与优化 (RL & Optimization)**：探讨 [优化问题转强化学习 (OPT-TO-RL)](https://blog.csdn.net/qq_43743777/article/details/144215885) 等前沿技术。
*   **虚拟电厂技术**：分享 [虚拟电厂调度优化系统](https://blog.csdn.net/qq_43743777/article/details/150917052) 的设计与实现细节。
*   **Prompt Engineering**：关于 [Prompt 工程架构](https://blog.csdn.net/qq_43743777/article/details/143059366) 的思考与实践。

## 🌐 社交链接 (Social Links)
*   **GitHub**: [github.com/2308087369](https://github.com/2308087369)
*   **CSDN**: [blog.csdn.net/qq_43743777](https://blog.csdn.net/qq_43743777)
*   **知乎**: [Bo Chen](https://www.zhihu.com/people/bo-34-2)

## 📧 联系我 (Contact)
如果你对能源 AI、虚拟电厂或大模型应用感兴趣，欢迎通过邮件与我交流！
*   Email: [bo_chen@u.nus.edu](mailto:bo_chen@u.nus.edu)
