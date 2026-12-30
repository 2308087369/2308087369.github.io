---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download résumé in Chinese (PDF)]({{ '/files/简历-陈波-2026.pdf' | relative_url }})

## Education (教育背景)

*   **National University of Singapore (NUS)**
    *   Master of Science in Energy Systems
    *   2023 - 2024
    *   *Focus: Renewable Energy, Energy Systems*

*   **Shanghai Jiao Tong University (SJTU)**
    *   Bachelor of Engineering in Biomedical Engineering
    *   2018 - 2022
    *   *Note: Transferred to **Smart Energy Innovation Institute** in 2022 for senior training (Focus: New Energy + AI)*

## Work Experience (工作经历)

### 2025 - Present | Machine Learning Engineer | GCL Group subsidiary (协鑫集团子公司)

*   **Product Manager, Xinzhiyi Electricity Trading Platform (鑫智弈)**. Mapped how traders assess market conditions, submit bids and review trades. Prototyped and built the forecasting, trading, post-trade review and energy network topology pages. [View platform screenshots]({{ '/' | relative_url }}#xinzhiyi)
*   **Algorithm Lead, Guangyuan Virtual Power Plant (VPP)**. Led development of forecasting, dispatch control and bidding algorithms for **more than 20 EV charging stations** and other flexible resources. The bidding algorithms determine bid volumes and prices.
*   **Product Manager and Algorithm Lead, Fujian Virtual Power Plant**. Led the project from requirements analysis through production deployment. Integrated trading center and load management systems to support demand response and spot trading.
    *   Developed and deployed models for day-ahead and real-time prices, wind and solar generation, and customer demand. Adapted the forecasting services to run on domestic servers (信创).
*   Developed short-term and ultra-short-term load forecasts and implemented dispatch strategies coordinating generation, grid operations, demand and storage.
*   Led development of **ChatData** for natural language queries and analysis. Built a meeting transcription and summarization assistant and automated data analysis pipelines.

#### Awards (竞赛获奖)

*   **Second Prize (Team)** · Team Captain · Shanghai “Shuqing Cup” (数擎杯) for Data Development, Utilization and Security Governance, co-organized by Shanghai Data Group.
*   **Third Prize (Provincial)** · Team Captain · “Data Elements ×” Competition, Sichuan Division (“数据要素×”大赛四川分赛).

### 2024 - 2025 | Algorithm Engineer | Trina Solar International Research Center (Singapore)

*   **Insight & Analysis**: Conducted industry trend analysis and defined model development directions based on customer requirements.
*   **Data Engineering**: Managed data collection (PV, wind, load, price) for the Australian market; deployed cloud servers for data transmission; built cross-platform (Win/Linux) data pipelines.
*   **Optimization**: Evaluated performance of various solvers (Cplex, Gurobi, SCIP, GLPK) using Python/Julia.
*   **Modeling**: Developed optimization models using **Pyomo** to provide decision support for energy storage system scheduling.

## Research Experience (科研经历)

*   **Research Assistant** · **SJTU Smart Energy Innovation Institute (Liu Zuming Group)**
    *   2021 - 2024
    *   **Focus**: Photovoltaic power time series prediction using deep learning and spatiotemporal analysis.
    *   **Achievements**: Published research in *Energy and AI* and multiple international conferences.

## Skills (技能专长)

*   **Programming & Tools**: Python, PyTorch, TensorFlow, SQL, Git.
*   **Core Competencies**: Machine Learning, Deep Learning, Time Series Forecasting, Mathematical Optimization, Large Language Models (LLM), Energy System Modeling.

## Patents & Software Copyrights (专利与软著)

*   **一种基于时间维度的电力价格预测方法、装置、设备及存储介质** (CN121120113A)
*   **一种光伏发电功率预测方法及系统** (CN120069194A)
*   **融合时空关系的太阳能光伏发电功率预测方法** (CN118569423A)
*   **超参数自优化及结构自调整的超短期光伏输出预测方法** (CN117454934A)
*   **一种电力负荷预测方法、装置、设备及介质** (Application No. 202610298514.2; Substantive Examination)
*   **一种虚拟电厂资源调度方法、装置、设备及存储介质** (Application No. 202610858814.1; Substantive Examination)
*   **一种充电站柔性负荷调度方法、装置、设备及介质** (Application No. 202610864467.3; Substantive Examination)
*   *And several software copyrights (持有若干软件著作权).*

## Publications (发表论文)

<ul>{% for post in site.publications reversed %}
  {% include archive-single-cv.html %}
{% endfor %}</ul>
